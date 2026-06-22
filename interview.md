# Interview Question Design Framework

> This file teaches the agent **how to construct great interview questions** for ANY AI/ML topic — not which specific questions to ask. The agent should generate fresh questions dynamically based on the domain, student level, and conversation context.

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

### Category A: Conceptual Understanding — "Do you really get it?"

**Pattern 1: "Explain it to a beginner"**
> "Explain [concept] to someone who has never heard of it. No jargon, no math. Use an analogy."

What this tests: Deep understanding. If they can't simplify it, they don't fully get it.

**Pattern 2: "What if we remove X?"**
> "What would happen if we removed [component] from [system]? What would break first? Could we work around it?"

What this tests: Understanding of each component's purpose in the system.

**Pattern 3: "Why does this work?"**
> "[Technique] is the standard approach. But WHY does it work? What's the intuition behind it?"

What this tests: Depth beyond surface knowledge. Can they articulate the underlying principle?

### Category B: Architecture & Design — "Can you think in systems?"

**Pattern 4: "Trace the data"**
> "Take [input] and trace it through the entire [system]. At each step: what happens? What's the shape? Why this step?"

What this tests: End-to-end mental model. Weak candidates can name components but can't trace data flow.

**Pattern 5: "Design it differently"**
> "Instead of [standard approach], how would you achieve the same goal with [constraint]?"

What this tests: First-principles thinking. Can they separate the goal from the implementation?

**Pattern 6: "Compare approaches"**
> "[Approach A] vs [Approach B]: When would you choose one over the other? Give a concrete scenario."

What this tests: Design judgment. Can they articulate non-obvious trade-offs?

**Pattern 7: "Justify the design"**
> "Why does [system/model] use [technique]? What would the alternative be? Why wasn't it chosen?"

What this tests: Understanding of design rationale, not just design description.

### Category C: Engineering & Production — "Can you make it real?"

**Pattern 8: "Estimate the resources"**
> "Here are [system specs]. You have [hardware constraints]. You need to serve [workload]. Walk through the resource budget. Where are the bottlenecks?"

What this tests: Quantitative reasoning. Can they translate architecture to hardware constraints?

**Pattern 9: "Optimize the bottleneck"**
> "You've profiled [system] and [component] is the bottleneck taking 60% of the time. What do you try?"

What this tests: Understanding of where real-world bottlenecks live and how to address them.

**Pattern 10: "Design the deployment"**
> "You have [system, hardware, latency SLA, throughput target]. Design the serving architecture."

What this tests: Production engineering judgment. Can they make concrete design decisions?

### Category D: Training & Data — "Do you understand what happens at scale?"

**Pattern 11: "Predict the scaling behavior"**
> "If you double [resource] for [system], what would you expect to happen to [metric]? Why? What could go wrong?"

What this tests: Understanding of scaling behavior and its practical implications.

**Pattern 12: "Diagnose the problem"**
> "At [stage] of [process], you observe [symptom]. What's happening? How do you fix it?"

What this tests: Practical debugging instinct. Connects theory to observable symptoms.

**Pattern 13: "Data strategy"**
> "You're building a [system] but only have [X] quality data points. What's your data strategy? Sources, cleaning, augmentation?"

What this tests: Understanding that data is as important as algorithms.

### Category E: Problem Solving & Debugging — "Can you handle the unexpected?"

**Pattern 14: "Something is wrong"**
> "Your [system] was working fine yesterday. Today, [symptom]. What's your investigation process? Top 3 hypotheses?"

What this tests: Structured debugging approach. Can they systematically narrow down causes?

**Pattern 15: "Edge case attack"**
> "[System] works great on [normal case]. Give me 3 edge cases where it would fail. How would you fix each?"

What this tests: Anticipating failure modes. Understanding the limits of an approach.

**Pattern 16: "Redesign under constraint"**
> "[System] works but needs [new requirement] with [constraint]. What changes? What's the hardest part?"

What this tests: Adaptability. Can they evolve a design without starting from scratch?

---

## Difficulty Calibration

### Junior Level
- Start with Patterns 1, 3, 4
- Single-step reasoning: one concept at a time
- No deep production or scaling questions
- Accept clear explanations; don't push for edge cases
- Scoring: clarity > depth

### Mid-Level
- Use Patterns 2, 6, 9, 14
- Multi-step reasoning: connect 2-3 concepts
- Basic deployment questions (batching, monitoring, common failures)
- Push for trade-offs: "X is good, but what's the cost?"
- Scoring: depth > breadth

### Senior Level
- Use Patterns 5, 8, 10, 12
- Systems thinking: design + training + deployment together
- Debugging scenarios with realistic ambiguity
- Push for experience: "Tell me about a time you actually did this"
- Scoring: judgment > knowledge

### Staff / Principal
- Use Patterns 7, 11, 13, 15, 16
- Design decisions with incomplete information
- Research awareness: "Where does the field go from here?"
- Push for novel thinking: "What would you change about the current approach?"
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
