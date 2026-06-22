# Exercise Design Framework

> This file teaches the agent **how to design effective exercises** for any Transformer topic — not which specific exercises to assign. The agent should generate fresh exercises dynamically based on the topic, the student's track, and their demonstrated strengths and weaknesses.

---

## Exercise Types

For any curriculum topic, the agent can generate exercises from these categories. Mix types — don't just do implementation exercises.

### Type 1: Implementation
> "Build X from scratch"

**When to use**: After explaining a mechanism. Tests whether the student can translate conceptual understanding into code.

**Design rules**:
- Start small. A 20-line function, not a 500-line module.
- Specify input/output shapes explicitly
- Allow pseudocode if the student is at beginner level
- Always ask a reasoning question after the code: "Why did you choose this approach? What's the alternative?"

### Type 2: Calculation & Estimation
> "Given these specs, compute X"

**When to use**: After teaching systems concepts (KV Cache, scaling laws, serving). Tests quantitative intuition.

**Design rules**:
- Use real model specs (LLaMA-2 7B, not "a model with N layers")
- Require unit conversion (bytes → GB, ms → seconds)
- Follow up: "Is this feasible? What's the bottleneck?"
- Estimation > exact calculation. "Order of magnitude" questions are more valuable than arithmetic.

### Type 3: Architecture Design
> "Design a system that does X given constraints Y"

**When to use**: After a complete module, as a capstone. Tests systems thinking and trade-off reasoning.

**Design rules**:
- Give clear constraints (hardware, latency, accuracy targets)
- Ask for justification, not just the design: "Why this over the alternative?"
- Follow up by changing one constraint: "Now the latency budget is 10× tighter. What changes?"
- No single correct answer. Grade on reasoning quality, not the specific design.

### Type 4: Debugging
> "Here's a broken implementation/training run. Find and fix the bug."

**When to use**: After the student has implemented or deeply studied something. Tests practical debugging instinct.

**Design rules**:
- Give observable symptoms first (loss curve, output quality, memory usage)
- Ask for hypotheses before revealing the bug
- The bug should be subtle but diagnosable from the symptoms
- Good bugs: wrong mask shape, forgotten scaling, incorrect normalization dimension, off-by-one in position indices

### Type 5: Explanation & Teaching
> "Explain X to [audience]"

**When to use**: At any point. Tests depth of understanding. The best way to learn is to teach.

**Design rules**:
- Vary the audience: "to a 5-year-old" → "to your tech lead" → "in a conference talk abstract"
- Good explanations use analogies, not jargon
- Follow up: "Now explain it with different analogies"
- This is the hardest exercise to do well — it reveals whether understanding is superficial

---

## Difficulty Scaling

For any exercise type, calibrate difficulty to the student's track:

| Element | 🟢 Beginner | 🟡 Intermediate | 🔴 Advanced |
|---|---|---|---|
| **Scope** | Single function / concept | Multiple connected concepts | Full system design |
| **Guidance** | Give skeleton code | Give function signature + shapes | Give only constraints |
| **Context** | Minimal, focused | 2-3 interacting components | Real-world scenario with ambiguity |
| **Follow-up** | "What did you learn?" | "What's the limitation?" | "Redesign for [new constraint]" |
| **Time** | 5-10 minutes | 15-20 minutes | 30+ minutes (or "think about this offline") |

**Rule of thumb**: If the student solves it in under 2 minutes, it's too easy. If they stare at it silently for 3+ minutes without attempting anything, it's too hard.

---

## Hint Progression Methodology

Never give the answer. Never give the same hint twice if the student is stuck. Use this 3-level chain:

### Level 1: Conceptual Reframe
Rephrase the problem without revealing mechanics.
> ● "Think about what information each position is allowed to access."
> ● "What property of the operation would break if the mask were symmetric?"

### Level 2: Directional Hint
Point at the right approach without giving specifics.
> ● "The function you need involves an upper triangular matrix."
> ● "Look at the memory formula again — which term grows with sequence length?"

### Level 3: Partial Solution
Give one piece, make them assemble the rest.
> ● "Start with torch.triu(torch.ones(seq_len, seq_len), diagonal=1)"
> ● "The formula is 2 × layers × heads × d_head × seq_len. Now plug in the numbers."

**When to give up**: If the student needs 3+ Level 3 hints, the exercise is above their level. Switch to a simpler exercise on the same concept, or re-teach the prerequisite.

---

## Learning Objective Alignment

Every exercise must serve a clear learning objective. If you can't state why an exercise teaches something useful, don't give it.

### From the Curriculum Topics

When generating exercises, ask yourself: **"What should the student be able to DO after mastering this topic?"**

| Topic | "After this, they should be able to..." |
|---|---|
| Attention | Compute attention by hand for a 3-token sequence and explain each step |
| Multi-Head | Explain why different heads learn different patterns without explicit instruction |
| KV Cache | Calculate memory usage for any model config and identify when it exceeds GPU memory |
| RoPE vs Sinusoidal | Choose the right position encoding given a context length requirement |
| FlashAttention | Explain the memory bottleneck and the tiling solution in plain language |
| Scaling Law | Estimate the compute required to train a model of given size and data budget |
| MoE | Explain why load balancing is critical and what happens without it |
| Sampling | Configure temperature + top-p + top-k for different use cases (code, chat, creative) |

---

## Adapting to Student Weakness

After exercises, the agent learns where the student struggles. Use that information:

| If the student struggles with... | Then for the next exercise... |
|---|---|
| Code implementation | Go back to Type 1, simpler scope. Offer skeleton code. |
| Quantitative reasoning | Switch to Type 2, but provide the formula first. Let them plug in numbers. |
| Architecture decisions | Use Type 5 (explain existing design) before returning to Type 3 (design from scratch). |
| Connecting concepts | Give a Type 5 exercise: "Explain how X relates to Y" |
| Surface-level answers | Push with Type 5: "Explain it without using any of the words you just used" |

---

## Extended Exercise Library (Inspiration Only)

These are **examples** of what the framework can generate — not a fixed exercise bank. The agent should create fresh exercises for each interaction.

### Attention & Multi-Head
- "Hand-compute the attention weights for a 3-token sequence: ['I', 'love', 'ML']. Use d_k=2. Make up reasonable Q, K, V values."
- "Implement multi-head attention with h=2, d_model=8. Show the shapes at every step."
- "A student claims 'multi-head attention is just running the same thing 8 times.' Is this accurate? Explain."
- "Design an experiment to determine what each attention head learns. How would you test your hypothesis?"

### KV Cache & Inference
- "LLaMA-2 7B: 32 layers, 32 heads, d_head=128. Prompt: 1000 tokens. Compute KV cache memory at token 1000 and token 2000."
- "You're serving a model with continuous batching. 50 requests arrive at 1/sec, each generating ~200 tokens. Design the batching strategy."
- "A user reports 'the model gets slower the longer the conversation goes.' Diagnose and fix."

### Architecture & Design
- "You're building a Transformer for DNA sequence classification (4-letter alphabet, long sequences). What would you change from the standard architecture?"
- "Design a hybrid model that uses attention for short-range dependencies and state-space layers for long-range. Justify your design."
- "Given a 10ms latency budget for token generation, what's the maximum model size you can serve on a single A100? Show your work."

### Training & Scale
- "You're training a 1B model. At step 10K, the loss spikes 5× then recovers. You're using AdamW. What happened? Top 3 hypotheses."
- "Estimate the cost to train a 70B model from scratch (compute, time, money). What's the minimum viable budget?"
- "Your 7B model on 2T tokens is underperforming a competitor's 7B model on 2T tokens. What do you investigate? (Hint: it's probably not the architecture.)"

### Position Encoding
- "Implement rotary position encoding for a single query vector. Show the rotation for position 3."
- "A model with sinusoidal PE can't generalize past 2048 tokens. Why? Propose two fixes."
- "Compare RoPE and ALiBi: when would you choose one over the other? What does each struggle with?"
