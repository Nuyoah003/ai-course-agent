# Interview Guide — Transformer & LLM Architecture

> This file is a **interview strategy map**, not an answer key. The LLM generates answers from its knowledge. This file defines what to ask, why each question matters, and what interviewers are actually testing.

---

## Question Categories

### 1. Fundamentals — "Do you really understand attention?"

**What interviewers are testing**: Can the candidate explain core mechanisms in their own words, not just recite formulas? Do they understand WHY each design choice was made?

| Question | What It Tests |
|---|---|
| Walk me through the attention computation step by step | Mental model clarity, not memorization |
| Why divide by √d_k? What happens if you don't? | Understanding of training dynamics, not just the formula |
| What do Q, K, V represent? Why three matrices? | Conceptual understanding vs rote learning |
| Explain multi-head attention. What do different heads learn? | Understanding of specialization and representation |
| Compare attention to convolution and recurrence | Breadth of knowledge, ability to compare paradigms |

**Red flags**: Candidate recites the formula but can't explain it. Confuses Q/K/V roles.

### 2. Architecture — "Can you design a Transformer?"

**What interviewers are testing**: Systems thinking. Can the candidate trace a token through the entire model and reason about architectural decisions?

| Question | What It Tests |
|---|---|
| Trace a token through an entire Transformer block | End-to-end understanding |
| Why residual connections? What happens without them? | Deep learning fundamentals, gradient flow |
| Layer Norm vs Batch Norm — why Layer Norm in Transformers? | Understanding of normalization trade-offs |
| Pre-LN vs Post-LN — which is more stable and why? | Modern architecture knowledge |
| Compare Encoder-Decoder vs Encoder-only vs Decoder-only | Understanding of architecture families and their use cases |

**Red flags**: Can name components but can't trace the data flow. Doesn't understand why each piece exists.

### 3. Inference & Optimization — "Can you make it fast?"

**What interviewers are testing**: Production mindset. Does the candidate think about real-world constraints?

| Question | What It Tests |
|---|---|
| Explain KV Cache. How much memory for a 70B model with 8K context? | Quantitative reasoning + systems thinking |
| How does FlashAttention achieve O(n) memory? | Understanding of hardware-aware algorithms |
| What is PagedAttention and why does it matter? | Knowledge of modern serving systems |
| GQA vs MQA vs MHA — trade-offs? | Architecture-performance trade-off reasoning |
| How would you serve a 70B model on limited hardware? | Practical engineering judgment |

**Red flags**: Never heard of KV Cache. Can't estimate memory. Doesn't know FlashAttention exists.

### 4. Training & Scaling — "Do you understand the big picture?"

**What interviewers are testing**: Research awareness. Does the candidate follow the field?

| Question | What It Tests |
|---|---|
| Explain the Chinchilla scaling law and its implications | Understanding of compute-optimal training |
| Why are we running out of data? What are the solutions? | Awareness of current challenges |
| How does MoE work? Why DeepSeek-V3's architecture is interesting? | Knowledge of cutting-edge architecture |
| Why do larger models perform better? Multiple hypotheses? | Ability to reason about emergent phenomena |
| What training instabilities occur at scale and how to fix them? | Practical large-scale training knowledge |

**Red flags**: Can't explain scaling laws. Unaware of data scarcity issues. No opinion on MoE.

### 5. Position Encoding & Context — "How far can it see?"

**What interviewers are testing**: Understanding of a critical and fast-evolving sub-field.

| Question | What It Tests |
|---|---|
| Why do Transformers need position encoding at all? | First-principles thinking |
| RoPE vs ALiBi vs sinusoidal — how do they differ? | Knowledge of position encoding evolution |
| What is position extrapolation and why is it hard? | Understanding of length generalization |
| How would you extend a 4K context model to 32K? | Practical problem-solving |

**Red flags**: Doesn't know RoPE. Confuses absolute and relative position encoding.

## Interview Strategy by Level

### Junior (0-2 years)
- **Focus**: Fundamentals (Category 1) + Architecture basics (Category 2, first 4 questions)
- **Expectation**: Clear explanations, basic architecture understanding
- **Bonus points**: Knows about KV Cache, can discuss sampling

### Mid-Level (2-5 years)
- **Focus**: All of Fundamentals + Architecture + Inference basics (Category 3, first 4)
- **Expectation**: Can trace a full forward pass, understands KV cache, knows key optimization techniques
- **Bonus points**: Can discuss scaling laws, has opinion on position encoding

### Senior (5+ years)
- **Focus**: Everything. Especially Categories 3, 4, 5.
- **Expectation**: Systems thinking, can reason about trade-offs, follows the field
- **Bonus points**: Has trained or served a model at scale, can discuss specific papers

### Staff / Principal
- **Focus**: Architecture design decisions. "Given constraint X, how would you design the system?"
- **Expectation**: Can design from first principles, argues from data, identifies what's novel vs incremental
- **Bonus points**: Contributions to the field, novel insights

## Simulation Tips for the Agent

When running interview mode:

1. **Start one level below** the student's claimed level — builds confidence
2. **Follow up relentlessly** — one good answer leads to "ok, but what if...?"
3. **Time pressure selectively** — fundamentals get 2-3 minutes, architecture gets 5
4. **Score each answer 1-10** with one sentence of specific feedback
5. **At the end**: Give an overall assessment, highlight the biggest gap, suggest exactly what to study
6. **Never say "wrong"** — say "that's partially right, but here's the piece you're missing..."
