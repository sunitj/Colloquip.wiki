# Deliberation Engine

## Overview

The `EmergentDeliberationEngine` is the core orchestration loop of Colloquip. It coordinates agents, the observer, the energy calculator, and the LLM to produce emergent scientific discourse. Rather than following a fixed script, the engine lets complex deliberation behavior emerge from simple rules -- agents self-select when to speak, phases are detected from conversation metrics, and deliberations terminate when productive energy decays.

## Engine Initialization

```python
class EmergentDeliberationEngine:
    def __init__(
        self,
        agents: Dict[str, BaseDeliberationAgent],
        observer: ObserverAgent,
        energy_calculator: EnergyCalculator,
        llm: LLMInterface,
        max_turns: int = 30,
        min_posts: int = 12,
        cost_tracker=None,
        session_id=None,
    )
```

| Parameter | Description |
|-----------|-------------|
| `agents` | Map of agent ID to agent instance. Each agent carries a persona, phase mandates, and domain keywords. |
| `observer` | Detects the current deliberation phase from conversation metrics. |
| `energy_calculator` | Computes a scalar energy score that governs termination. |
| `llm` | LLM interface (Anthropic Claude for production, MockLLM for tests). |
| `max_turns` | Hard cap on the number of main-loop iterations (default 30). |
| `min_posts` | Minimum posts before convergence checks kick in (default 12). |
| `cost_tracker` | Optional tracker for token usage and API costs. |
| `session_id` | UUID tying this engine run to a database session. |

## The Deliberation Loop

### Phase 1: Seed Phase

All agents produce initial posts about the hypothesis concurrently. This ensures every perspective is represented from the start. After seeding, an initial energy update is calculated.

During seeding, each agent receives the raw hypothesis and generates a post reflecting its persona's perspective -- the biologist frames it in terms of mechanisms, the regulatory expert raises compliance concerns, the red-team agent probes for weaknesses, and so on. Concurrency here means no agent's seed post is influenced by another's; they all respond to the hypothesis in isolation.

### Phase 2: Main Loop (repeats up to max_turns)

Each turn proceeds through the following steps:

1. **Observer detects phase**: Calculates `ConversationMetrics` from recent posts, then detects the current phase using rule-based thresholds combined with hysteresis to prevent rapid oscillation.

2. **Termination check**: The energy calculator checks three conditions:
   - Low energy (< 0.2) sustained for 3 or more consecutive rounds
   - Maximum posts reached (hard cap of 50)
   - Declining energy with full participation (all agents have spoken but energy is still falling)

3. **Trigger evaluation**: For each agent, the `TriggerEvaluator` applies 6 core rules (plus 3 additional red-team rules) against recent posts and the current phase. Only triggered agents respond in this turn. This is the mechanism by which agents self-select -- there are no fixed turns.

4. **Post generation**: Triggered agents generate posts concurrently via the LLM. Each post includes:
   - Content (the actual response text)
   - Stance (support, oppose, neutral, question)
   - Citations
   - Key claims
   - Questions raised
   - Connections to prior posts
   - Novelty score

5. **Energy update**: Energy is recalculated from the updated post history. If any post has a novelty score greater than 0.7, an energy injection of +0.2 is applied, extending the deliberation.

6. **Events yielded**: Each post, phase change, and energy update is yielded as an async iterator event for SSE/WebSocket streaming to connected clients.

### Phase 3: Synthesis

When a termination condition triggers:

- The phase is set to `SYNTHESIS`
- A `ConsensusMap` is generated containing: summary, agreements, disagreements, minority positions, serendipitous connections, and final agent stances
- The synthesis is extracted into institutional memory for future deliberations to build upon

## Event Streaming

The engine is an async generator (`AsyncIterator[Union[Post, PhaseSignal, EnergyUpdate, ConsensusMap]]`). Events are consumed by two streaming interfaces:

- **SSE endpoint** (`POST /api/deliberations/{id}/start`): Server-Sent Events for HTTP clients. Each event is serialized as JSON and pushed over a long-lived HTTP connection.
- **WebSocket** (`WS /ws/deliberations/{session_id}`): Real-time bidirectional communication, allowing clients to also inject human interventions mid-deliberation.

### Event Types

| Event Type | Payload | Description |
|------------|---------|-------------|
| `post` | Full post object | New agent post with content, stance, citations, novelty score |
| `phase_change` | Phase, metrics, confidence | Phase transition detected by the observer |
| `energy_update` | Energy value + component breakdown | Energy score with novelty, disagreement, questions, staleness components |
| `session_complete` | ConsensusMap | Final synthesis with agreements, disagreements, minority positions |
| `done` | -- | Stream finished, client can close connection |

## Energy Injection

External events can boost energy mid-deliberation, preventing premature termination when new information arrives:

| Source | Boost | When |
|--------|-------|------|
| `NEW_KNOWLEDGE` | +0.3 | New paper discovered in knowledge base |
| `HUMAN_INTERVENTION` | +0.4 | Human injects question or data |
| `NOVEL_POST` | +0.2 | Post with novelty > 0.7 |
| `RED_TEAM_CHALLENGE` | +0.15 | Red-team agent fires |

Energy injections are additive and applied immediately to the current energy score. A human intervention provides the largest boost, reflecting the high signal value of direct expert input.

## Termination State Machine

```
ACTIVE (energy > 0.3)
  |
  | energy < 0.2
  v
LOW_ENERGY_1
  |
  | energy < 0.2 (consecutive)
  v
LOW_ENERGY_2
  |
  | energy < 0.2 (consecutive)
  v
TERMINATE -> SYNTHESIS
```

**Guards:**
- Minimum 12 posts before convergence checks begin. This ensures the deliberation has enough substance before the system considers winding down.
- Maximum 50 posts as a hard cap. Even with continuous energy injections, the deliberation will terminate at this point.

The three-round low-energy requirement prevents premature termination from a single quiet turn. If energy recovers above 0.2 at any point in the sequence, the counter resets.

## ConsensusMap Structure

```python
ConsensusMap:
    session_id: str
    summary: str              # Overall synthesis narrative
    agreements: List[str]     # Points of convergence
    disagreements: List[str]  # Unresolved tensions
    minority_positions: List[str]  # Dissenting views worth preserving
    serendipity_connections: List[str]  # Cross-domain discoveries
    final_stances: Dict[str, str]  # agent_id -> final stance
```

The `ConsensusMap` is not a simple majority-rules vote. It explicitly preserves disagreements and minority positions, recognizing that in scientific discourse, dissent often carries important signal. Serendipity connections capture unexpected cross-domain insights that emerged during deliberation.

## Configuration (config/engine.yaml)

```yaml
engine:
  max_turns: 30
  min_posts: 12
  energy_threshold: 0.2
  low_energy_rounds: 3
  refractory_period: 2
  hysteresis_threshold: 2
  phase_max_tokens:
    explore: 1024
    debate: 1280
    deepen: 1024
    converge: 768
    synthesis: 2048

observer:
  hysteresis_threshold: 2
  window_size: 5
  min_posts_before_converge: 8
  observation_frequency: 0.5

energy:
  window: 10
  weights:
    novelty: 0.4
    disagreement: 0.3
    questions: 0.2
    staleness: -0.1
  min_posts: 12
  max_posts: 50
  injection:
    new_knowledge: 0.3
    human_intervention: 0.4
    novel_post: 0.2
    red_team_challenge: 0.15
```

### Configuration Parameters

| Parameter | Description |
|-----------|-------------|
| `max_turns` | Maximum main-loop iterations before forced termination |
| `min_posts` | Posts required before convergence checks activate |
| `energy_threshold` | Energy level below which the system considers low-energy state |
| `low_energy_rounds` | Consecutive low-energy rounds needed to trigger termination |
| `refractory_period` | Minimum turns an agent must wait between consecutive posts |
| `hysteresis_threshold` | Consecutive detections required before the observer commits to a phase transition |
| `phase_max_tokens.explore` | Max API tokens for agent responses during EXPLORE phase (default 1024) |
| `phase_max_tokens.debate` | Max API tokens for agent responses during DEBATE phase (default 1280) |
| `phase_max_tokens.deepen` | Max API tokens for agent responses during DEEPEN phase (default 1024) |
| `phase_max_tokens.converge` | Max API tokens for agent responses during CONVERGE phase (default 768) |
| `phase_max_tokens.synthesis` | Max API tokens for synthesis generation (default 2048) |
| `observer.window_size` | Number of recent posts used for observer metric calculations |
| `observer.min_posts_before_converge` | Minimum posts before the observer allows CONVERGE phase |
| `observer.observation_frequency` | Fraction of turns on which the observer runs (0.5 = every other turn) |
| `energy.window` | Number of recent posts used for energy calculations |
| `energy.weights` | Relative importance of each energy component |

## Thread Deliberation View

![Thread deliberation with posts, energy gauge, and phase timeline](images/thread-deliberation.png)
