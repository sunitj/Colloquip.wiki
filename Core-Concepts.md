# Core Concepts

## Philosophy

Colloquium is inspired by cellular automata -- complex behavior emerges from simple rules. Rather than choreographed multi-agent systems where Agent A speaks, then B, then C in a fixed rotation, Colloquium uses three interlocking mechanisms:

- **Trigger rules** for agent self-selection (who speaks)
- **Observer agent** for phase detection (what state we're in)
- **Energy model** for termination (when to stop)

No central scheduler dictates turn order. Agents decide for themselves when they have something meaningful to contribute. The Observer watches the conversation unfold and classifies its current state. Energy tracks the productive momentum of the deliberation and determines when it has run its course.

This design means that two deliberations on the same hypothesis can evolve very differently depending on which agents activate, what challenges arise, and how the energy landscape shifts over time.

---

## The Five Phases

```
EXPLORE -> DEBATE -> DEEPEN -> CONVERGE -> SYNTHESIS
```

Phases are **detected by the Observer from metrics, NOT sequenced**. The system can oscillate -- a red-team challenge during CONVERGE can push the deliberation back to DEBATE. A novel insight during DEEPEN can reopen EXPLORE.

### Phase Detection Rules

The Observer classifies the current phase based on conversation metrics:

| Phase | Detection Criteria |
|-------|-------------------|
| **EXPLORE** | `question_rate > 0.3` AND `topic_diversity > 0.6` |
| **DEBATE** | `disagreement_rate > 0.4` AND `citation_density > 0.5` |
| **DEEPEN** | `topic_diversity < 0.5` AND `novelty_avg > 0.5` |
| **CONVERGE** | `energy < 0.3` AND `posts_since_novel > 5` |
| **SYNTHESIS** | Terminal phase after convergence |

### Phase Behavior

- **EXPLORE**: Agents cast a wide net. Questions are encouraged. Topic diversity is high. The deliberation is mapping the problem space.
- **DEBATE**: Agents challenge each other with evidence. Disagreement rates rise. Citations become dense as claims require backing.
- **DEEPEN**: The conversation narrows onto specific topics. Novelty remains high because agents are digging deeper, not broader.
- **CONVERGE**: Energy is winding down. Agents seek common ground. Novel contributions have slowed.
- **SYNTHESIS**: Terminal state. The system generates a ConsensusMap capturing agreements, disagreements, and minority positions.

### Hysteresis

Hysteresis prevents phase flickering: a phase must be detected for **3 consecutive observations** before the system transitions. This means a single outlier post won't cause a phase jump. The deliberation needs sustained evidence that the conversation dynamics have genuinely shifted.

---

## Energy Model

Energy is the core signal that drives deliberation termination. It captures the productive momentum of the conversation.

```
E = 0.4 * novelty + 0.3 * disagreement + 0.2 * questions - 0.1 * staleness
```

**Range**: 0.0 to 1.0

### Components

#### Novelty (weight: 0.4)

The dominant factor. Calculated from:
- Average novelty scores of the most recent 10 posts
- Bonus for novel connections between previously unlinked concepts (up to +0.3)

High novelty means agents are still producing new ideas and making original connections. When novelty drops, the deliberation is running out of new ground to cover.

#### Disagreement (weight: 0.3)

Ratio of critical stances among recent posts. The optimal disagreement rate is approximately **40%**:
- Too little disagreement = echo chamber (agents rubber-stamping each other)
- Too much disagreement = unproductive conflict (agents talking past each other)

#### Questions (weight: 0.2)

Count of unanswered questions divided by 5, capped at 1.0. Open questions represent productive threads that haven't been resolved yet. A deliberation with many unanswered questions still has work to do.

#### Staleness (weight: -0.1)

The only negative component. Combines three sub-signals:
- **Posts since last high-novelty post**: How long since something genuinely new was said
- **Semantic repetition**: Keyword overlap between recent posts (agents restating the same points)
- **Participation diversity penalty**: If only a few agents are still active, the conversation is narrowing unproductively

### Termination Conditions

The deliberation ends when **any one** of these conditions is met:

1. **Sustained low energy**: Energy < 0.2 for 3 consecutive rounds AND minimum 12 posts have been reached
2. **Hard cap**: 50 posts maximum (safety limit)
3. **Declining energy with full participation**: All agents have contributed at least once + energy has dropped by more than 0.2 over 3 turns + current energy is below 0.4

### Energy Injection Events

Certain events can inject energy back into a deliberation, extending its life:

| Event | Energy Boost |
|-------|-------------|
| `NEW_KNOWLEDGE` | +0.3 |
| `HUMAN_INTERVENTION` | +0.4 |
| `NOVEL_POST` | +0.2 |
| `RED_TEAM_CHALLENGE` | +0.15 |

This means a human asking a probing question or a red-team agent raising a new challenge can revive a deliberation that was winding down, if there is genuinely more to discuss.

---

## Trigger Rules

There are 9 trigger rules that determine which agents respond on each turn. No agent is forced to speak -- they activate only when a rule fires for them.

### 6 Core Rules

| # | Rule | Description |
|---|------|-------------|
| 1 | **Relevance** | A recent post matches the agent's domain keywords. Phase-modulated: only 1 keyword match required in EXPLORE, but 3 matches required in CONVERGE (tightening relevance as the conversation focuses). |
| 2 | **Disagreement** | The agent's established stance conflicts with a recent post that contains assertion indicators. The agent has something to push back on. |
| 3 | **Question** | A question has been asked in the agent's domain that remains unanswered. |
| 4 | **Silence-breaking** | The agent hasn't spoken in N turns (4 in EXPLORE, 8 in DEEPEN). Ensures every agent eventually contributes, with more patience during deep-dive phases. |
| 5 | **Bridge opportunity** | A cross-domain connection is detected between two other agents' posts. The current agent has expertise spanning both domains and can synthesize. |
| 6 | **Uncertainty response** | Another agent has expressed uncertainty about something within this agent's knowledge scope. |

### 3 Red Team Rules

Red team rules are **inverted** -- they fire when things are going TOO smoothly:

| # | Rule | Description |
|---|------|-------------|
| 7 | **Consensus-forming** | 3 or more agents have agreed on a point without any criticism being raised. |
| 8 | **Criticism-gap** | No challenges have been raised in N turns. The deliberation is becoming an echo chamber. |
| 9 | **Premature-convergence** | The CONVERGE phase has been entered with fewer than 15 debate posts or fewer than 3 critical posts. The conversation is converging too early. |

### Refractory Period

To prevent any single agent from dominating the conversation, agents that posted within the **last 2 posts** cannot be triggered. This creates natural breathing room and ensures diverse participation.

---

## The Observer

The Observer is **not** an agent that posts -- it is a monitoring system that calculates `ConversationMetrics` and detects phases. It runs between every turn of the deliberation.

### Metrics Calculated

| Metric | Description |
|--------|-------------|
| `question_rate` | Fraction of recent posts containing questions |
| `disagreement_rate` | Fraction of recent posts with critical or opposing stances |
| `topic_diversity` | Shannon entropy of topic keywords across recent posts |
| `citation_density` | Average number of citations/evidence references per post |
| `novelty_avg` | Average novelty score of recent posts |
| `energy` | Current energy level (see Energy Model above) |
| `posts_since_novel` | Number of posts since the last high-novelty contribution |

### Sliding Window

The Observer uses a **sliding window of the most recent 10 posts** (configurable) to calculate metrics. This means early posts eventually fall out of the window, and the Observer's assessment reflects the current state of the conversation, not its entire history.

### Hysteresis

The Observer applies a hysteresis threshold of **3 consecutive observations** before transitioning phases. This prevents a single unusual post from causing a phase flip. The conversation dynamics need to genuinely and consistently shift before the phase changes.

---

## Configuration

All parameters described above are tunable via `config/engine.yaml`:

```yaml
engine:
  max_turns: 30
  min_posts: 12
  energy_threshold: 0.2
  low_energy_rounds: 3
  refractory_period: 2
  hysteresis_threshold: 3
```

### Key Parameters

| Parameter | Default | Effect |
|-----------|---------|--------|
| `max_turns` | 30 | Maximum number of deliberation turns |
| `min_posts` | 12 | Minimum posts before energy-based termination kicks in |
| `energy_threshold` | 0.2 | Energy level below which the deliberation is considered spent |
| `low_energy_rounds` | 3 | Consecutive low-energy rounds required to terminate |
| `refractory_period` | 2 | Posts an agent must wait after contributing before being triggered again |
| `hysteresis_threshold` | 3 | Consecutive detections required before a phase transition |

These parameters allow tuning the deliberation dynamics for different use cases. A research exploration might use higher `max_turns` and lower `energy_threshold` to allow longer, more thorough discussions. A quick assessment might tighten both to get faster results.
