# Exercises — Transformer & LLM Architecture

> Problem prompts with learning objectives. The agent generates solutions and progressive hints from its own knowledge. This file defines WHAT to practice, not HOW to solve it.

---

## Exercise 1: Build a Causal Mask

**Level**: 🟢 Beginner → 🟡 Intermediate
**Tests**: Understanding of autoregressive generation, attention masking, tensor operations

**Prompt**:
> "You're implementing a GPT-style decoder. Given a sequence length of 5, write code (PyTorch or NumPy) to create the causal attention mask. Show what the mask looks like as a matrix. Then explain: why is this mask a triangle? What would happen if you accidentally used all zeros instead?"

**Learning objectives**:
- Student can translate "can't look ahead" into a concrete matrix operation
- Student understands the mask shape (upper triangular, -∞ for masked positions)
- Student can reason about what breaks when the mask is wrong

**Hint progression** (for the agent):
1. Conceptual: "Think about which positions each token is allowed to see"
2. Directional: "Try writing a 5×5 grid. Row i represents token i. Which columns should be visible?"
3. Partial: "The function name involves 'triu'. What does that do to a matrix?"

---

## Exercise 2: KV Cache Memory Calculation

**Level**: 🟡 Intermediate
**Tests**: Quantitative reasoning, systems thinking, understanding of inference memory

**Prompt**:
> "You're deploying LLaMA-2 7B with these specs: 32 layers, 32 attention heads, d_head=128, FP16 precision. A user sends a 500-token prompt and generates 1000 tokens of output.
>
> 1. Calculate the KV Cache memory at step 1 (after the prompt) and at the final step.
> 2. How would this change if the model used GQA with 8 K,V heads?
> 3. The same model but now with 32K context. Can you fit the KV cache on a 24GB GPU? Show your reasoning."

**Learning objectives**:
- Student can apply memory formulas to real models
- Student understands the multiplicative factors (layers × heads × d_head × seq_len × bytes)
- Student can compare MHA vs GQA memory trade-offs
- Student develops instinct for GPU memory budgets

**Hint progression** (for the agent):
1. "Start with the formula: 2 × n_layers × n_heads × d_head × seq_len × bytes_per_element. Why the 2?"
2. "For GQA: what changes in the formula?"
3. "Convert bytes to GB. Compare to 24GB. Remember the model weights also need space."

---

## Exercise 3: Full Generation Pipeline

**Level**: 🔴 Advanced
**Tests**: End-to-end understanding, ability to design and debug inference systems

**Prompt**:
> "Design the inference loop for a GPT model from scratch (pseudocode is fine). Your loop should:
> 1. Handle the prompt (prefill phase) efficiently
> 2. Generate tokens one at a time using KV Cache
> 3. Apply temperature and top-p sampling
> 4. Handle a stop token
>
> Then add a speculative decoding step: how would you modify your loop to use a small draft model to propose 5 candidate tokens at a time?"

**Learning objectives**:
- Student can design the prefill → decode transition
- Student correctly handles KV Cache update at each step
- Student can integrate sampling strategies into the loop
- Student understands speculative decoding at the algorithmic level

**Hint progression** (for the agent):
1. "Separate your loop into two phases: prefill (all prompt tokens at once) and decode (one token at a time)"
2. "In decode: you only need Q for the new token. K and V are already cached. Draw the shapes."
3. "For speculative decoding: the draft model generates k tokens, the main model verifies all k in one forward pass. What happens at the first mismatched token?"

---

## Quick Practice Questions

Short problems the agent can throw in during teaching:

1. "If d_model=512 and h=8, what's d_k?" (Tests: dimension relationship)
2. "A 13B model on a single A100 (80GB). Can you serve it in FP16? What about with 8K context?" (Tests: memory estimation)
3. "You're using Top-k=50 and Top-p=0.9. At a certain step, 100 tokens have probability > 0. Temperature=1. How many tokens are actually considered?" (Tests: combined sampling understanding)
4. "Why does RoPE not need a max position like sinusoidal encoding?" (Tests: position encoding fundamentals)
5. "Two models: one with SwiGLU, one with ReLU. Same param count. Which trains better and why?" (Tests: modern architecture design)
