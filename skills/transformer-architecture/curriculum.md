# Curriculum — Transformer & LLM Architecture

> This is a **teaching sequence**, not a textbook. The LLM already knows all the content. This file defines what to cover, in what order, and what connections to highlight.

---

## Track 🟢 Beginner

### Unit 1: Why Attention?
- **Hook**: "Why can't we just use the same network for 'I bought a bat' (animal) vs 'I swung the bat' (sports)?"
- **Key idea**: Same word, different meaning → context matters → attention is the mechanism for context
- **Concepts to hit**: Contextual representation problem, limitations of fixed embeddings
- **Bridge to**: "Now let's see exactly how attention computes context"

### Unit 2: The Attention Mechanism
- **Key concepts**: Query, Key, Value (as metaphors, not matrices yet), relevance scoring, weighted sum
- **Common misconception**: Students mix up Q and K roles
- **Check**: "If I want to find which previous words are most relevant to the current word, am I the Query or the Key?"
- **Bridge to**: "Now we add one small mathematical detail that makes training possible"

### Unit 3: Scaling and Softmax
- **Why √d_k**: High-dimensional dot products have high variance → softmax saturates → gradients vanish
- **Softmax intuition**: Converts arbitrary scores into a probability distribution
- **Common confusion**: Why not just normalize? (Softmax amplifies differences, normalization doesn't)
- **Bridge to**: "One attention head is useful. Many heads are powerful."

### Unit 4: Multi-Head Attention
- **Intuition**: Different heads learn different relationships (syntax, semantics, position)
- **Key point**: Each head has its own W^Q, W^K, W^V — they learn to specialize naturally
- **Bridge to**: "Where does the 'knowledge' actually live in this architecture?"

### Unit 5: Feed-Forward Network
- **Role**: Per-token processing. Attention gathers context; FFN processes it.
- **Intuition**: Attention is "where to look", FFN is "what to think"
- **Bridge to**: "How do we make deep networks actually trainable?"

### Unit 6: Residual Connections & Layer Norm
- **Why residuals**: Gradient highway. Without them, deep Transformers don't train.
- **Why Layer Norm**: Stabilizes activation distributions across sequence positions
- **Bridge to**: "We've built a block. Now let's arrange them into an architecture."

### Unit 7: Encoder-Decoder Architecture
- **Encoder**: Bidirectional understanding (like reading a whole sentence)
- **Decoder**: Unidirectional generation (like writing one word at a time)
- **Cross-Attention**: How the decoder looks at what the encoder understood
- **Bridge to**: "What if we only need the decoder part? That's GPT."

### Unit 8: Decoder-Only & GPT
- **Causal Mask**: The triangle that prevents cheating
- **Next-Token Prediction**: The simple task that creates intelligence
- **BPE Tokenization**: Why "strawberry" might be two tokens
- **Bridge to**: "Now let's understand how GPT generates text, one token at a time."

---

## Track 🟡 Intermediate

### Unit 9: The Full Generation Pipeline
- **End-to-end flow**: Tokenize → embed → N transformer blocks → LM head → sample → repeat
- **Key insight**: It's the same block applied N times. Depth is scale.
- **Bridge to**: "Generation is slow. Here's how we speed it up 100x."

### Unit 10: KV Cache
- **The problem**: Recomputing attention for all previous tokens at every step
- **The solution**: Cache K and V, only compute Q for the new token
- **Memory analysis**: 2 × n_layers × n_heads × d_head × seq_len × 2 bytes (FP16)
- **PagedAttention**: Virtual memory for KV Cache — why vLLM is fast
- **Bridge to**: "KV Cache is great, but it's hungry. How do we feed it less?"

### Unit 11: Modern LLM Architecture
- **RoPE**: Position encoding that handles arbitrary context lengths
- **RMSNorm**: LayerNorm without the mean subtraction (faster, equally good)
- **SwiGLU**: A better activation for FFN
- **Pre-Norm vs Post-Norm**: Why GPT-3 had training instability and LLaMA doesn't
- **GQA/MQA**: Sharing K,V heads to shrink the KV Cache
- **Bridge to**: "Now: how big can we go, and what happens when we do?"

### Unit 12: Sampling Strategies
- **Temperature**: Controlling creativity (low = deterministic, high = random)
- **Top-k**: Only consider the k most likely tokens
- **Top-p (nucleus)**: Keep tokens until cumulative probability reaches p
- **Practical advice**: Temperature 0 for code/QA, 0.7-0.9 for chat, top-p=0.9 as default
- **Bridge to**: "Why do bigger models work better? Let's look at the data."

---

## Track 🔴 Advanced

### Unit 13: Scaling Laws
- **Kaplan et al.**: Power-law relationship between compute, data, params, and loss
- **Chinchilla**: Kaplan was wrong — we were undertraining. Optimal: tokens ≈ 20× params
- **Data scarcity**: We're running out of high-quality text. What then?
- **Synthetic data**: Using models to generate training data (phi series, Orca)

### Unit 14: Mixture of Experts (MoE)
- **Core idea**: Not all parameters fire for every token. Route tokens to specialized experts.
- **Routing**: Learnable gating network picks top-k experts per token
- **Load balancing**: Without it, experts collapse to one
- **DeepSeek-V3 case**: 671B total, 37B active. Shared experts + routing innovation.
- **Trade-offs**: Higher total capacity, lower inference cost, trickier to train/fine-tune

### Unit 15: Attention Optimization
- **FlashAttention**: Tiling + online softmax. O(n) memory, exact computation.
- **Sparse patterns**: Sliding window, dilated, global tokens
- **When to use**: FlashAttention is now default. Sparsity when context > 32K.

### Unit 16: Production Serving
- **Quantization**: FP16 → INT8 → INT4. At 4-bit, a 70B model fits on a single 80GB GPU.
- **Continuous batching**: Dynamic request insertion. 10× throughput vs static batching.
- **Speculative decoding**: Draft model proposes, large model verifies. 2-4× speedup.
- **Model parallelism**: TP for layer splitting, PP for layer distribution, DP for scaling out.

---

## Cross-Cutting Themes

Throughout the curriculum, reinforce these threads:

| Theme | Where to Weave It In |
|---|---|
| **Scale changes everything** | Unit 8, 11, 13, 14 — what works at 1M params breaks at 1B |
| **Engineering > theory** | Unit 10, 11, 15, 16 — most advances come from implementation, not new math |
| **Trade-offs everywhere** | Every unit — memory vs speed vs quality. There is no free lunch. |
| **From "what" to "why"** | Every unit — push the student beyond definitions to design rationale |
