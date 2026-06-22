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

| Domain | Example: "After this, they should be able to..." |
|---|---|
| ML Fundamentals | Diagnose whether a model is overfitting or underfitting from a learning curve |
| Deep Learning | Implement backpropagation by hand for a 2-layer network |
| Computer Vision | Explain why a CNN detects edges in early layers and objects in later layers |
| NLP & LLMs | Trace a token through a Transformer and compute attention weights by hand |
| Training | Choose between full fine-tuning and LoRA given a use case and budget |
| Production | Estimate GPU memory and serving cost for a given model and workload |
| Agents | Design a RAG pipeline for a specific knowledge domain |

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

## Exercise Inspiration by Domain

These are **examples** of what the framework can generate — not a fixed bank. The agent creates fresh exercises for each interaction, adapting to the student's current domain and level.

### ML Fundamentals
- Type 2/🟢: "A model has 95% training accuracy and 75% test accuracy. Diagnose. What do you try first?"
- Type 4/🟡: "Your validation loss starts increasing at epoch 30. Training loss keeps decreasing. What's happening?"
- Type 5/🟢: "Explain bias-variance tradeoff to a product manager who's never taken a stats class."

### Deep Learning
- Type 1/🟡: "Implement a 2-layer MLP from scratch (just NumPy). Train it on XOR. Why does it need the hidden layer?"
- Type 4/🟡: "Your ReLU network has 90% dead neurons after training. Why? How do you fix it?"
- Type 3/🔴: "Design a normalization strategy for a very deep network (100+ layers). Justify every choice."

### Computer Vision
- Type 5/🟢: "Explain convolution to someone who only knows basic image editing."
- Type 2/🟡: "Input: 224×224×3 → Conv(3×3, 64 filters, stride 2) → Conv(3×3, 128, stride 2). What's the output shape? Parameter count?"
- Type 3/🔴: "Design a lightweight vision model for a mobile phone. Latency budget: 10ms per frame."

### NLP & Language Models
- Type 1/🟡: "Implement scaled dot-product attention in 10 lines or fewer. Test with random tensors."
- Type 2/🟡: "LLaMA-2 7B, 32 layers, 32 heads, d_head=128, FP16. Compute KV cache memory for 8000 tokens."
- Type 4/🔴: "Your fine-tuned LLM generates repetitive text in long outputs. Diagnose and fix."

### Training & Fine-tuning
- Type 2/🟡: "You have a 7B model and 10K instruction examples. Should you full fine-tune or LoRA? Estimate GPU memory for both."
- Type 4/🔴: "During training, your loss suddenly becomes NaN at step 15,432. Investigation process?"
- Type 3/🔴: "Design a data mixing strategy for a bilingual (Chinese + English) model. How would you verify it works?"

### Production & MLOps
- Type 3/🟡: "Design a monitoring dashboard for a production ML model. What metrics? What alerts?"
- Type 2/🔴: "Serving a 13B model in FP16 with 4K context on an A100 (80GB). How many concurrent users? Show your work."
- Type 4/🔴: "Model accuracy dropped from 92% to 87% overnight. No code changes. What do you check first?"

### AI Agents
- Type 3/🟡: "Design a customer support agent that can: answer FAQs, look up orders, escalate to human. What tools does it need?"
- Type 5/🟢: "Explain RAG to someone who's only used ChatGPT. When would they need it?"
- Type 4/🔴: "Your agent keeps hallucinating tool call parameters. The tools exist but it invents the wrong arguments. Fix?"

> **Reminder**: These are illustrations. The real power is in the framework — the agent generates exercises dynamically for any topic the student is currently learning.
