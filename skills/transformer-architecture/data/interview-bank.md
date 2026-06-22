# Interview Question Bank — Transformer & LLM Architecture

Select questions by category and difficulty. Each question has a reference answer.
💼 markers indicate high-frequency real interview questions.

---

## Category 1: Attention Mechanism

### 💼 Q1: Explain the attention mechanism. Walk through the formula.
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: Attention = `softmax(QK^T/√d_k)·V`. Four steps:
1. QK^T: compute similarity between every pair of tokens → n×n score matrix
2. ÷√d_k: scale to prevent softmax saturation (large d_k → large dot products → softmax → one-hot → no gradient)
3. softmax: normalize scores to probabilities (sum to 1 per row)
4. ×V: weighted sum of value vectors → each token absorbs context from all others

### 💼 Q2: Why three separate matrices W^Q, W^K, W^V instead of using X directly?
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐

**Answer**: Different aspects of a token serve different purposes:
- Query: "What relationships am I looking for?"
- Key: "What can others match against me?"
- Value: "What information do I contribute?"

Using three projections lets the model learn specialized representations for each role. If we used X directly, Q=K=V would mean attention is symmetric and can't express asymmetric relationships (e.g., "bank depends on 'river' more than 'river' depends on 'bank'").

### Q3: Why divide by √d_k specifically?
**Level**: Mid | **Frequency**: ⭐⭐⭐⭐

**Answer**: When d_k is large (e.g., 64, 128), the dot product of two random vectors has mean ≈0 and variance ≈d_k. So QK^T entries have standard deviation √d_k. Softmax of values with large magnitude produces near-one-hot outputs (gradient ≈0). Dividing by √d_k normalizes the variance back to ~1, keeping softmax in a well-behaved gradient region.

### Q4: What would happen if you use the same matrix for K and V?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐

**Answer**: K and V serve different purposes — K is for matching (similarity computation), V is for content contribution. Using the same matrix forces the "matchable" representation to be the same as the "contributable" representation, reducing flexibility. In practice, some architectures tie K and V weights for efficiency at a small performance cost.

### Q5: What's the time and memory complexity of scaled dot-product attention?
**Level**: Mid | **Frequency**: ⭐⭐⭐

**Answer**: Time: O(n²·d) — the n×n attention matrix dominates. Memory: O(n²) for the attention matrix. This is the fundamental bottleneck for long sequences (n=128K → 16B attention entries → 32GB in FP16). Solutions: FlashAttention (tiling), sparse attention, linear attention.

### Q6: Why does attention need softmax? Can we use something else?
**Level**: Senior | **Frequency**: ⭐⭐

**Answer**: Softmax provides three essential properties: (1) non-negative weights, (2) sum to 1 (convex combination of values), (3) differentiable and well-studied. Alternatives include: sparsemax (produces sparse distributions), entmax (generalization), linear attention (replace softmax with kernel function). But softmax remains standard due to stability and GPU optimization.

### Q7: Why say "Attention is not interpretable even though we can visualize weights"?
**Level**: Senior | **Frequency**: ⭐⭐

**Answer**: High attention weight ≠ high importance. The model might route information through low-attention paths because Value vectors have large magnitudes. Attention weights only tell us where the model *chose* to look, not what information was actually used. Attention weight analysis (Clark et al., "What Does BERT Look At?") is suggestive but not conclusive.

---

## Category 2: Multi-Head Attention & FFN

### 💼 Q8: Why multi-head attention? Why not one big attention head?
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: One head can only learn one pattern of attention per layer. Multiple heads in parallel can capture different relationships simultaneously (syntax, coreference, semantics). The total compute is roughly the same because each head operates on d_model/h dimensions. It's like having 8 specialists instead of 1 generalist at the same cost.

### Q9: What is the role of W^O in multi-head attention?
**Level**: Mid | **Frequency**: ⭐⭐⭐

**Answer**: After concatenation, head outputs are just stacked — no information has been mixed between heads. W^O (d_model × d_model) learns how to combine and weight information from different heads. Without it, heads would operate in isolation.

### 💼 Q10: What happens if you remove all FFN layers from a Transformer?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐

**Answer**: The model collapses to essentially a single attention layer. Attention is a weighted average (linear operation). Cascading weighted averages is still a weighted average — stacking attention layers without FFN's non-linearity provides no depth benefit. The model loses its ability to learn hierarchical features.

### Q11: Why does FFN expand to 4× d_model?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐

**Answer**: The expansion creates a high-dimensional workspace for complex feature transformations. 4× is an empirical sweet spot: 2× often insufficient capacity, 8× adds memory/compute with diminishing returns. This is a hyperparameter that varies across architectures (some use 8/3× for SwiGLU to keep param count balanced).

### Q12: Why does FFN contain more params than attention?
**Level**: Mid | **Frequency**: ⭐⭐

**Answer**: FFN stores factual knowledge and language patterns (content). Attention stores routing patterns (connections). Research shows FFN's W₁ acts as a key-matching layer and W₂ as a value-retrieval layer. The 67/33 split (FFN/Attention by params) reflects that storing knowledge requires more capacity than storing routing decisions.

---

## Category 3: Positional Encoding

### 💼 Q13: Why do we need positional encoding? What if we skip it?
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: Attention is permutation-invariant — it sees input as a bag of tokens. Without position info, "dog bites man" and "man bites dog" produce identical attention patterns. Positional encoding injects order information so the model can distinguish sequence positions.

### 💼 Q14: Explain RoPE and why it's used in modern LLMs.
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: RoPE encodes position by rotating Q and K vectors in 2D subspaces using a rotation matrix. Each dimension pair (i, i+1) rotates at frequency θᵢ = 10000^(-2i/d). Key properties:
1. When rotated Q at position m dots with rotated K at position n, the result depends on (n-m) — relative position
2. No embedding table → naturally extrapolates to unseen sequence lengths
3. Rotation applied to Q/K, not added to input → no "information mixing" problem
4. Used by LLaMA, Qwen, DeepSeek, Mistral — virtually all frontier LLMs

### Q15: What's the fatal flaw of learned positional encoding?
**Level**: Mid | **Frequency**: ⭐⭐⭐

**Answer**: It's a fixed-size embedding table. If trained with max_len=512, position 513 causes `IndexError: index out of range`. You must expand the table and retrain the entire model to support longer sequences. This is why no modern long-context LLM uses learned PE.

### 💼 Q16: Why do sinusoidal/RoPE use multiple frequencies?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐

**Answer**: Different frequencies distinguish position at different scales. High-frequency dimensions change rapidly (distinguish nearby positions — "am I position 5 or 6?"). Low-frequency dimensions change slowly (track long-range position — "am I in the first or second half?"). Together they create a unique "barcode" for each position, similar to how a binary counter uses bits of increasing period.

---

## Category 4: Transformer Architecture (BERT vs GPT vs T5)

### 💼 Q17: Compare BERT, GPT, and T5.
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**:
- **BERT** (Encoder-only): Bidirectional attention, Masked LM training. Best for understanding tasks (classification, NER, QA). *Cannot generate naturally.*
- **GPT** (Decoder-only): Causal attention, next-token prediction. Best for open-ended generation, dialogue. At scale, can do everything.
- **T5** (Encoder-Decoder): Bidirectional Encoder + Causal Decoder + Cross-Attention. Text-to-text framework. Best for conditional generation (translation, summarization).

### 💼 Q18: Why did Decoder-only (GPT) become the dominant architecture?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐

**Answer**: Three reasons:
1. **Simplicity**: One architecture, no Cross-Attention. Easier to scale and parallelize.
2. **Universality**: Next-token prediction is a surprisingly general objective. At scale (GPT-3, 175B), Decoder-only matches or beats specialized architectures on all tasks.
3. **Natural generation**: The training objective (autoregressive) exactly matches the inference behavior — no train-inference mismatch.

### Q19: What's the difference between Self-Attention and Cross-Attention?
**Level**: Mid | **Frequency**: ⭐⭐⭐

**Answer**: Self-Attention: Q, K, V all come from the same sequence (tokens attend to each other within one sequence). Cross-Attention: Q comes from the Decoder, K and V come from the Encoder (Decoder queries the Encoder's understanding of the source).

### Q20: In the original Transformer, why does the Decoder need both a Causal Mask AND Cross-Attention?
**Level**: Senior | **Frequency**: ⭐⭐

**Answer**: Causal Mask ensures the Decoder can't peek at future target tokens (autoregressive constraint). Cross-Attention lets the Decoder query the Encoder's understanding of the *source* sequence. They serve different purposes: Causal Mask = don't cheat on the target; Cross-Attention = use the source.

---

## Category 5: GPT & Generation

### 💼 Q21: What is the Causal Mask and why is it necessary?
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: A lower-triangular matrix (diagonal and below = 0, above = -inf). Applied before softmax in self-attention during training. Ensures position i can only attend to positions ≤ i. Critical because: (1) during training, it prevents the model from cheating by looking at future tokens; (2) during inference, future tokens don't exist, so the mask matches real generation behavior.

### 💼 Q22: Explain KV Cache. Why speed up inference but not training?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐⭐

**Answer**: During autoregressive generation, token t+1 needs attention over tokens 1..t+1. Without cache: recompute K,V for tokens 1..t each step → O(n²) total. With cache: store K,V from previous steps, only compute K,V for the new token → O(n) total.

Training doesn't benefit because all tokens are processed in one parallel forward pass — all K,V are computed simultaneously. The cache only saves recomputation during sequential generation.

### Q23: Why cache K and V but not Q?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐

**Answer**: At step t+1, only the new token's Q is needed for computing attention scores (Q_{t+1} · K_{1..t+1}). Historical tokens' Q vectors (Q_1, Q_2, ..., Q_t) are never used again in causal attention because the query is always from the current position. Caching Q would waste memory.

### 💼 Q24: Compare greedy decoding, temperature sampling, top-k, and top-p.
**Level**: Mid | **Frequency**: ⭐⭐⭐⭐

**Answer**:
- **Greedy**: Always pick max probability. Deterministic, can be repetitive.
- **Temperature**: Reshape distribution (t<1 sharper, t>1 flatter). Before softmax: `logits/T`.
- **Top-k**: Keep only top-k tokens, zero out the rest, renormalize. Fixed cutoff.
- **Top-p** (Nucleus): Keep tokens until cumulative probability ≥ p. Adaptive cutoff — narrow for confident predictions, broad for uncertain ones.

Modern pipeline: Temperature → Top-p → sample.

### Q25: What is BPE and why do modern LLMs use subword tokenization?
**Level**: Junior→Mid | **Frequency**: ⭐⭐⭐

**Answer**: Byte-Pair Encoding — iteratively merges the most frequent character pairs to build a vocabulary of common subwords. Benefits: handles open vocabulary (unseen words split into known subwords), balances vocab size and coverage, works across languages. GPT-2 uses a vocab of 50,257 BPE tokens.

---

## Category 6: Modern LLM Engineering

### 💼 Q26: Compare RoPE and ALiBi for position encoding.
**Level**: Senior | **Frequency**: ⭐⭐⭐

**Answer**: RoPE encodes position via rotation in 2D subspaces — inductive bias via the attention computation itself. ALiBi adds a simple linear penalty: `score += m·(i-j)`. RoPE is more expressive (learned through rotation), ALiBi is simpler (zero parameters). RoPE dominates in practice (LLaMA, Qwen, DeepSeek all use it), but ALiBi shows that even a naive bias can extrapolate.

### 💼 Q27: Explain MoE. What are its advantages and challenges?
**Level**: Senior | **Frequency**: ⭐⭐⭐⭐

**Answer**: Mixture of Experts — model has many "expert" sub-networks but only activates k per token (e.g., DeepSeek-V3: 671B total, 37B active). Router (gate network) decides which experts handle each token.

Advantages: Massive total capacity at near-constant per-token compute. Challenges: load balancing (auxiliary loss punishes imbalance), communication overhead (experts on different GPUs must exchange tokens), training instability.

### Q28: Why did DeepSeek choose MoE?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐

**Answer**: US chip export controls limited access to H100 GPUs. MoE architecture allows building a 671B-parameter model while only activating 37B per token — competitive with dense models at a fraction of the compute budget. "Constraints forced architectural innovation." DeepSeek also introduced Shared Experts (always active) + Routed Experts to reduce routing instability.

### 💼 Q29: What is Scaling Law? What did Chinchilla correct?
**Level**: Mid→Senior | **Frequency**: ⭐⭐⭐⭐

**Answer**: Loss follows a power-law relationship with model size (N), data size (D), and compute (C). Kaplan (OpenAI, 2020) found Loss ∝ N^(-0.076) + D^(-0.095). Chinchilla (DeepMind, 2022) corrected this: N and D should scale ~1:1 for optimal compute efficiency. Most pre-Chinchilla models were over-parameterized and under-trained. This led to the "small model, massive data" era (LLaMA 7B on 1T+ tokens).

### Q30: Why is data quality more important than data quantity for LLMs?
**Level**: Mid | **Frequency**: ⭐⭐⭐

**Answer**: "Garbage in, garbage out." Training on low-quality data (duplicate content, spam, errors) causes overfitting to noise, reduces generalization, and wastes compute. Modern data pipelines: deduplication (MinHash), quality filtering (perplexity-based classifiers), domain weighting (curriculum learning). High-quality synthetic data from stronger models is increasingly used to supplement scarce human data.

### Q31: Compare Pre-Norm vs Post-Norm.
**Level**: Senior | **Frequency**: ⭐⭐

**Answer**: Post-Norm (original Transformer): `x + Sublayer(Norm(x))`. Pre-Norm (modern): `Norm(x + Sublayer(x))`. Pre-Norm provides cleaner gradient flow through the residual connection, enabling larger learning rates and more stable training of deep models. All modern LLMs use Pre-Norm.

### Q32: What is PagedAttention and why does it matter?
**Level**: Senior | **Frequency**: ⭐⭐⭐

**Answer**: From the vLLM project (Berkeley, 2023). Applies OS virtual memory paging to KV Cache: splits cache into fixed-size blocks, maps them non-contiguously. Solves memory fragmentation (like internal fragmentation in malloc) and enables memory sharing across requests (same prompt prefix → shared cached blocks). Critical for production LLM serving with high concurrency.
