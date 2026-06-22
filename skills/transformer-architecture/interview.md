# Interview Question Design Framework

> This file teaches the agent **how to construct great interview questions** for any Transformer topic — not which specific questions to ask. The agent should generate fresh questions dynamically based on the topic, student level, and conversation context.

---

## What Makes a Good Interview Question?

A good question tests **understanding**, not **memorization**. If the student can recite the formula but can't explain why each piece exists, they don't understand it.

### ✗ Bad (tests memorization)
- "What is the formula for attention?"
- "List the advantages of RoPE."
- "How many heads does the original Transformer have?"

### ✓ Good (tests understanding)
- "Why divide by √d_k? What observable problem would you see during training if this step were removed?"
- "You're asked to extend a 2K context model to 32K. The model uses sinusoidal position encoding. What's your approach and why?"
- "Design the attention mechanism differently: what if we removed the softmax entirely? What would break?"

### Design Principles

1. **Probe the "why", not the "what".** Every question should force the candidate to reveal their mental model.
2. **Create a mini scenario.** "You're the engineer responsible for..." forces systems thinking.
3. **Ask about failure modes.** Understanding what breaks reveals deeper knowledge than understanding what works.
4. **Require comparison.** "Compare X to Y" forces the candidate to articulate trade-offs, not just recite facts.
5. **Open with the concrete, drill to the abstract.** Start with a code scenario, end with architectural reasoning.

---

## Question Archetypes by Category

Use these patterns to generate questions for ANY topic in the curriculum. Never ask the same question twice — remix the archetypes.

### Category A: Fundamentals — "Do you really understand it?"

**Pattern 1: "Explain it to a beginner"**
> "Explain [concept] to someone who has never heard of it. No jargon, no math. Use an analogy."

What this tests: Deep understanding. If they can't simplify it, they don't fully get it.

**Pattern 2: "What if we remove X?"**
> "What would happen if we removed [component] from [architecture]? What would break first? Could we work around it?"

What this tests: Understanding of each component's purpose in the system.

**Pattern 3: "Design it differently"**
> "Instead of [standard approach], how would you achieve the same goal with [constraint]?"

What this tests: First-principles thinking. Can they separate the goal from the implementation?

**Pattern 4: "What does the number mean?"**
> "A model has d_model=4096, h=32. What does this tell you? Walk me through the computation that connects these numbers."

What this tests: Can they reason about hyperparameters, not just name them?

### Category B: Architecture — "Can you think in systems?"

**Pattern 5: "Trace the data"**
> "Take a single token 'hello' and trace its path through [architecture]. At each step: what's the shape? What operation is applied? Why?"

What this tests: End-to-end mental model. Weak candidates can name components but can't trace data.

**Pattern 6: "Debug the training"**
> "You're training a Transformer and the loss curve looks like [describe anomaly]. What are your top 3 hypotheses? How would you test each?"

What this tests: Practical debugging instinct. Connects theory to observable symptoms.

**Pattern 7: "Compare architectures"**
> "[Architecture A] vs [Architecture B]: When would you choose one over the other? Give a concrete scenario."

What this tests: Design judgment. Can they articulate non-obvious trade-offs?

**Pattern 8: "Justify every design choice"**
> "Why does [model] use [technique]? What would the alternative be? Why didn't they choose it?"

What this tests: Understanding of design rationale, not just design description.

### Category C: Inference & Systems — "Can you make it work in production?"

**Pattern 9: "Calculate the memory"**
> "Here are [model specs]. You have [hardware specs]. You need to serve [workload]. Walk me through the memory budget. Where are the bottlenecks? What optimizations would you apply?"

What this tests: Quantitative reasoning. Can they translate architecture to hardware constraints?

**Pattern 10: "Optimize the bottleneck"**
> "You've profiled inference and [component] is the bottleneck taking 60% of the time. What do you try?"

What this tests: Understanding of where real-world bottlenecks live and how to address them.

**Pattern 11: "Design the serving system"**
> "You have [model, hardware, latency SLA, throughput target]. Design the serving architecture. Be specific about batching, quantization, parallelism."

What this tests: Production engineering judgment. Can they make concrete design decisions?

### Category D: Training & Scale — "Do you understand what happens at scale?"

**Pattern 12: "Predict the scaling behavior"**
> "If you double [resource] for [model], what would you expect to happen to [metric]? Why? What could go wrong?"

What this tests: Understanding of scaling laws and their practical implications.

**Pattern 13: "Diagnose the instability"**
> "At step [N] of training, you observe [symptom]. What's happening? How do you fix it without restarting from scratch?"

What this tests: Large-scale training experience. Connects theory to real failure modes.

**Pattern 14: "Data strategy"**
> "You're training a [type] model but only have [X] high-quality tokens. What's your data strategy? Be specific about sources, filtering, and mixing ratios."

What this tests: Understanding that data is as important as architecture at scale.

### Category E: Position Encoding & Context — "How far can it see?"

**Pattern 15: "Extrapolate the context"**
> "The model was trained on [X]K context. You need to deploy it at [Y]K. What's your approach? What are the risks?"

What this tests: Understanding of position encoding mechanisms and their limitations.

**Pattern 16: "Why position matters"**
> "If you removed position encoding entirely from a Transformer, what task would it still perform perfectly? What task would break completely? Why?"

What this tests: Fundamental understanding of why Transformers need position information.

---

## Difficulty Calibration

### Junior Level
- Start with Patterns 1, 4, 5
- Single-step reasoning: one concept at a time
- No production or scaling questions
- Accept clear explanations; don't push for edge cases
- Scoring: clarity > depth

### Mid-Level
- Use Patterns 2, 7, 9, 11
- Multi-step reasoning: connect 2-3 concepts
- Basic inference questions (KV cache, batching, sampling)
- Push for trade-offs: "X is good, but what's the cost?"
- Scoring: depth > breadth

### Senior Level
- Use Patterns 3, 6, 10, 13
- Systems thinking: architecture + training + serving together
- Debugging scenarios with realistic ambiguity
- Push for production experience: "Tell me about a time you actually did this"
- Scoring: judgment > knowledge

### Staff / Principal
- Use Patterns 8, 12, 14, 15
- Design decisions with incomplete information
- Research awareness: "Where does the field go from here?"
- Push for novel thinking: "What would you change about the Transformer?"
- Scoring: insight > experience

---

## The Follow-Up Engine

A single good answer is just the beginning. The real interview happens in the follow-up.

### Follow-Up Patterns

| After a correct answer... | Follow up with... |
|---|---|
| Student explains a concept | "Great. Now what's the limitation of that approach?" |
| Student gives the textbook answer | "That's the standard answer. When would it be WRONG?" |
| Student mentions a specific technique | "How would you implement that? Walk me through the code." |
| Student compares two approaches | "What's a scenario where the 'worse' approach would actually be better?" |
| Student solves a problem | "Now add this constraint. Does your solution still work?" |

### The Red Flag Detector

If the student does any of these, the agent should note it and probe deeper:

| Red Flag | What to Do |
|---|---|
| Recites a formula but can't explain it | "Forget the formula. In your own words, what is this computing?" |
| Uses jargon without definition | "You mentioned [term]. Define it for me as if I'm new to the field." |
| Gives a perfect answer, too fast | "That's exactly right. Now: under what conditions is this WRONG?" |
| Can't connect concepts | Redirect: "Let's take a step back. How does [concept A] relate to [concept B]?" |
| Blames "the hardware" or "scaling" vaguely | "Be specific. What hardware? What would you measure to prove it?" |

### Green Signals (recognize and encourage)

- Student says "it depends" and explains why
- Student draws analogies to other systems/fields
- Student admits uncertainty and reasons through it
- Student questions the premise: "Before I answer, I think the assumption is wrong because..."
- Student connects a concept to a real bug they hit

---

## Scoring Framework

After each answer, give: **Score (1-10) + one specific sentence of feedback + what to study.**

| Score | Meaning |
|---|---|
| 1-3 | Fundamental gap. Doesn't understand the concept at all. |
| 4-6 | Partial understanding. Gets the surface, misses the "why." |
| 7-8 | Solid understanding. Can explain and apply. Minor gaps. |
| 9-10 | Deep understanding. Can teach it, critique it, extend it. |

**Feedback formula**: "[What was correct] + [What was missing/wrong] + [Specifically what to review]"

✗ "Good answer but could be better." (Useless)
✓ "You correctly identified that KV Cache avoids recomputation. What you missed is the memory cost analysis — for a 70B model at 8K context, it's ~28GB. Review the memory formula: 2 × layers × heads × d_head × seq_len × 2 bytes."
