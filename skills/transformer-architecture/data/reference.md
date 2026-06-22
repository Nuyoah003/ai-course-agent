# Transformer & LLM Architecture — Reference Data

Quick-reference for teaching. Formulas, analogies, key facts. Designed for agent-assisted instruction.

> **Teaching philosophy**: This is a teacher's cheat sheet, not a textbook. Use these formulas and analogies as anchors. Fill in explanations with your own knowledge. When a student asks something not covered here, answer from your own understanding — the data files are a starting point, not a boundary.

---

## 1. Attention Mechanism {#attention}

**Formula**: `Attention(Q,K,V) = softmax(QK^T / √d_k) · V`

**Q/K/V Roles**: Same input X × three learned matrices (W^Q, W^K, W^V).
- Q (Query): "What am I looking for?"
- K (Key): "What label do I carry for matching?"
- V (Value): "What content do I contribute?"

**Why √d_k?** Without scaling, large d_k → dot products blow up → softmax saturates → gradient ≈ 0. Scaling keeps variance ~1.

**Analogy**: Library search — Q=your query, K=book tags, V=book content, attention=weighted checkout.

**💼 Interview**: Always mention √d_k. "What happens without it?" → gradients vanish, training unstable.

---

## 2. Multi-Head Attention {#multi-head}

Split d_model into h parallel heads (e.g., 512 → 8×64), each independently attends, then concat + project via W^O.

**Why multiple heads?** One head = one type of relationship. Multiple heads can simultaneously capture syntax, coreference, semantics.

**Analogy**: 8 detectives investigate the same crime scene, each with a different specialty. They pool findings via W^O.

**Dimension rule**: d_model = h × d_k (e.g., 512 = 8 × 64). Compute cost ≈ same as single-head because d_k shrinks proportionally.

**💼 Interview**: "Why not one big head?" → Can only learn one attention pattern per layer. Multiple heads = richer representations at same cost.

---

## 3. Feed-Forward Network {#ffn}

**Formula**: `FFN(x) = W₂ · σ(W₁x + b₁) + b₂`

**Design**: d_model → d_ff (4× expansion, e.g., 512→2048) → d_model

**Why expand?** Creates high-dimensional workspace for complex feature transformations. Without FFN's non-linearity, stacked attention layers collapse to single attention (weighted average of weighted average = still weighted average).

**Knowledge storage**: Research shows FFN (67% of layer params) stores factual knowledge. Attention (33%) stores routing patterns.

**Activation evolution**: ReLU → GELU → SwiGLU (see #modern)

**Analogy**: Attention = information router (who talks to whom). FFN = information processor (what each token does with that info).

**💼 Interview**: "What happens without FFN?" → Model becomes mathematically equivalent to a single attention layer. No depth advantage.

---

## 4. Positional Encoding {#position}

**Problem**: Attention is permutation-invariant. "Dog bites man" = "Man bites dog" to attention without position info.

**4 Methods**:

| Method | Params | Extrapolates? | Used By |
|---|---|---|---|
| Sinusoidal (sin/cos) | 0 | Yes (theory) | Original Transformer |
| Learned (embedding table) | max_len × d | **No** (hard crash) | GPT-2, BERT |
| RoPE (rotation) | 0 | **Yes** (practice) | LLaMA, Qwen, DeepSeek |
| ALiBi (linear bias) | 0 | **Yes** | BLOOM |

**RoPE details**:
- Split Q/K into d/2 pairs, rotate each pair by m·θᵢ in 2D space
- θᵢ = 10000^(-2i/d) — high dimensions rotate slowly, low dimensions rotate fast
- When Q_m · K_n is computed, rotations combine → depends on (n-m) = relative position
- **No aliasing**: slowest dimension needs ~100K+ tokens to complete one rotation

**Analogy**: 256 clocks running at different speeds. Each position = specific combination of clock angles. Combined "barcode" is unique across practical sequence lengths.

**The "ink mixing" problem**: Sinusoidal/learned add PE to embeddings (can't un-mix). RoPE applies rotation to Q/K directly (clean separation).

**💼 Interview**: "Why RoPE in all modern LLMs?" → No table → extrapolates; relative position via rotation math; no embedding pollution. "What's wrong with learned PE?" → hard-capped at training length, crashes on position N+1.

---

## 5. Encoder-Decoder Architecture {#enc-dec}

**Encoder**: Bidirectional self-attention + FFN, N layers. Builds context-rich representation of input.
**Decoder**: Masked self-attention + Cross-Attention + FFN, N layers. Generates autoregressively.
**Cross-Attention**: Q from Decoder, K/V from Encoder. "Based on what you understood (Encoder), what should I generate next (Decoder)?"

**Three branches**:

| Branch | Model | Attention | Best For |
|---|---|---|---|
| Encoder-only | BERT | Bidirectional | Understanding (classification, NER) |
| Enc-Dec | T5, BART | Bidirectional + Cross | Translation, summarization |
| Decoder-only | GPT | Causal (masked) | Generation, dialogue (everything at scale) |

**Why Decoder-only won?** At scale, next-token prediction learns universal patterns. Simpler architecture, no Cross-Attention overhead. GPT-3 proved this at 175B.

**💼 Interview**: "BERT vs GPT?" → BERT=bilateral understanding, GPT=autoregressive generation. "Why can't BERT generate?" → No decoder, training objective is fill-in-the-blank not next-token.

---

## 6. GPT Architecture {#gpt}

**Decoder-only**: Removes Encoder + Cross-Attention. Each block = Masked Self-Attention + FFN + Add&Norm.

**Causal Mask**: Upper-triangular `-inf`. Position i sees positions ≤ i only.
```
[[0, -inf, -inf, -inf],
 [0,    0, -inf, -inf],
 [0,    0,    0, -inf],
 [0,    0,    0,    0]]
```

**Training**: Parallel — all positions compute simultaneously (mask prevents cheating). Loss = cross-entropy across all positions.
**Inference**: Sequential — generate 1 token, append to input, repeat. O(n²) total cost without KV Cache.

**BPE Tokenization**: Common words stay whole, rare words split into subwords. GPT-2 vocab size = 50,257.

**💼 Interview**: "Why Causal Mask?" → Training feeds full sequence but must prevent position i from seeing position i+1. Otherwise model cheats during training and fails at inference when future tokens don't exist.

---

## 7. KV Cache {#kv-cache}

**Problem**: Without cache, generating token t requires re-computing K,V for all previous t-1 tokens. Total cost O(n²).

**Solution**: Cache K,V from previous steps. New token only computes its own K,V; Q attends to all cached K. Cost per step: O(1). Total: O(n).

**Why not cache Q?** Only the current token's Q is needed for attention. Historical Q are never reused in causal attention.

**PagedAttention** (vLLM, 2023): Applies OS-style paging to KV Cache — splits cache into fixed-size blocks, maps them non-contiguously. Solves memory fragmentation and overallocation.

**Cost**: 2 × num_layers × d_model × context_length × precision_bytes per request.
Example: LLaMA-7B at 4K context ≈ 2 × 32 × 4096 × 4096 × 2 = ~2GB per request.

**💼 Interview**: "Why KV Cache doesn't work for training?" → Training processes all positions in parallel (one forward pass). No cache needed because all K,V are computed simultaneously. Cache only benefits autoregressive inference.

---

## 8. Modern LLM Improvements {#modern}

**RoPE**: See Positional Encoding section.

**RMSNorm**: LayerNorm without mean subtraction. Only divides by RMS. ~50% faster, used in LLaMA.

**Pre-Norm**: Apply Norm *before* sublayer (not after). Gradient flows better through residual connection. All modern LLMs use Pre-Norm.

**SwiGLU**: `SwiGLU(x) = Swish(x·W₁) ⊙ (x·W₂)`, then project via W₃.
- Gated activation — one path provides weights, other provides signal
- Outperforms ReLU/GELU at same param count
- More params (3 matrices vs 2) but better quality-per-param

**💼 Interview**: "Most important architectural changes from original Transformer to LLaMA?" → Pre-Norm, RoPE, SwiGLU, RMSNorm.

---

## 9. Scaling Law & MoE {#scaling-moe}

**Scaling Law** (Kaplan et al., 2020): Loss ∝ N^(-α) + D^(-β) + C^(-γ). Larger model + more data = predictably lower loss.

**Chinchilla Law** (DeepMind, 2022): N and D should scale 1:1. Earlier models were under-trained. Led to "small model, big data" era (LLaMA 7B trained on 1T+ tokens).

**Data scarcity**: Quality human text exhaustible by 2026. Solutions: synthetic data (GPT-4 generates training data for GPT-5), RLHF/RLAIF (self-play without new data).

**MoE (Mixture of Experts)**:
- Total parameters huge (e.g., DeepSeek-V3: 671B)
- Per-token only activates k experts (e.g., k=2 out of many) → active params much smaller (37B)
- Router (gate network) decides which experts handle each token
- **Load balancing**: Auxiliary loss punishes routing imbalance
- **DeepSeek innovation**: Shared Expert (always active) + Routed Experts → avoids routing chaos

**Analogy**: Company — Router = front desk manager, Experts = specialist departments. A math question wakes only the math department, not the poetry department.

**DeepSeek story**: US chip sanctions → couldn't buy H100s → forced architectural innovation (MoE) → beat OpenAI's Dense models at fraction of compute cost. "Constraints breed innovation."

**💼 Interview**: "MoE advantages?" → More total capacity at near-constant compute cost. "MoE challenges?" → Load balancing, communication overhead in distributed training, router instability.

---

## 10. Sampling & Full Pipeline {#sampling}

**Sampling methods**:
- **Greedy**: Always pick max probability → deterministic but repetitive
- **Temperature**: `softmax(logits/T)`. T<1 → sharper (cautious), T>1 → flatter (creative)
- **Top-k**: Keep only top-k tokens, renormalize
- **Top-p** (Nucleus): Keep tokens until cumulative probability reaches p (e.g., 0.9)
- **Pipeline**: logits → Temperature → Top-p filter → renormalize → sample → output token

**Full GPT inference pipeline**:
1. Tokenize input → token IDs
2. Embedding + Positional Encoding → vectors
3. N× [Masked Self-Attention + FFN + Add&Norm]
4. LM Head (d_model → vocab_size) → logits
5. Sampling → next token
6. Append token, repeat from step 2 (with KV Cache)

**💼 Interview**: "Temperature vs Top-p?" → Temperature reshapes distribution (global). Top-p truncates distribution (local). Modern models chain both: Temperature first, then Top-p filter.

---

## 11. Attention Optimization {#attention-opt}

### Why optimize attention? O(n²) is the bottleneck.

For a 128K token sequence, the attention matrix has 16 billion entries. In FP16, that's 32 GB — for one layer, one head. No GPU can handle this naively.

### FlashAttention (Tri Dao, 2022)

**Core insight**: The attention matrix (n×n) is never materialized in HBM. Instead:
1. **Tiling**: Split Q, K, V into blocks that fit in SRAM
2. **Online softmax**: Compute softmax incrementally across tiles without storing the full matrix
3. **Recomputation**: Recompute attention in backward pass instead of storing it

**Result**: O(n²) memory → O(n). Exact attention, no approximation. 2-4× speedup. Used by GPT-4, LLaMA, and virtually all modern implementations.

### Sparse Attention

Don't compute all n² pairs. Patterns:
- **Local sliding window**: Each token attends to ±w neighbors (e.g., Mistral 7B uses window size 4096)
- **Dilated sliding window**: Spaced-out local attention (Longformer)
- **Global tokens**: A few tokens attend to/from everything (BigBird, Longformer)
- **Combination**: Sparse + dense for special tokens (Mistral: sliding window + global for layer-norm)

### Linear / Kernel Attention

Replace `softmax(QK^T)` with `φ(Q)·φ(K)^T` where φ is a kernel function.
- Using associativity: `φ(Q)·(φ(K)^T·V)` → compute K^T·V first (d×d), then multiply by Q → O(n·d²) instead of O(n²·d)
- When d << n, significant speedup
- Trade-off: loses the "sharp" attention distribution that softmax provides
- Used in: Performer, Linear Transformer, RWKV (RNN-style)

### Grouped-Query Attention (GQA) & Multi-Query Attention (MQA)

| Type | Q heads | K,V heads | Memory (relative) | Quality |
|---|---|---|---|---|
| MHA | h | h | 100% | Best |
| GQA | h | g (g < h) | g/h | Very close to MHA |
| MQA | h | 1 | 1/h | Small degradation |

**Why GQA is popular**: LLaMA-2 70B uses GQA with g=8. Cuts KV Cache by 8× while retaining ~99% of MHA quality. Almost all production models use GQA now.

**💼 Interview**: "FlashAttention — how does it save memory?" → Never materializes the full n×n attention matrix. Uses tiling + online softmax to compute exact attention in SRAM, block by block. Forward: O(n) memory. Backward: recomputes attention instead of storing.

---

## 12. Production Serving & Optimization {#serving}

### Quantization

Reduce model precision to save memory and increase throughput.

| Method | Bits | How | Quality Impact |
|---|---|---|---|
| FP16 | 16 | Half precision throughout | None (training uses FP16/BF16) |
| INT8 | 8 | Quantize weights ± activations | <0.5% loss |
| INT4 (GPTQ, AWQ) | 4 | Group-wise quantization + calibration | 1-3% loss |
| NF4 (QLoRA) | 4 | Non-uniform quantization (normal dist) | ~1% loss |

**INT8 KV Cache**: Quantize cached K,V to INT8. Cuts KV Cache memory in half. Quality impact near zero because KV values are not as sensitive as weights.

### Continuous Batching

Traditional: wait for all requests in a batch to finish → start next batch. Problem: one long generation blocks short ones.

**Continuous (in-flight) batching** (vLLM, TGI): dynamically add/remove requests from the batch. As soon as one request finishes, a new one joins. GPU utilization stays near 100%.

### Speculative Decoding

Use a small "draft model" (e.g., 0.5B params) to quickly generate k candidate tokens. Then the large model verifies all k in one forward pass. Accept correct tokens, discard + regenerate from the first mismatch.

**Why it works**: Verification of k tokens takes the same time as generating 1 (one forward pass). If acceptance rate is 80% with k=5, you get ~4 free tokens per step → ~4× speedup without quality loss.

### Model Parallelism Strategies

| Strategy | How | Best For |
|---|---|---|
| Data Parallelism | Copy model to each GPU, split batch | Small models, many GPUs |
| Tensor Parallelism | Split individual layers across GPUs | Single large model on multi-GPU |
| Pipeline Parallelism | Different layers on different GPUs | Very deep models |
| Expert Parallelism | Different experts on different GPUs | MoE models |
| FSDP / ZeRO | Shard optimizer states, gradients, params | Distributed training |

**💼 Interview**: "How do you serve a 70B model on a single 80GB GPU?" → 4-bit quantization (17.5GB model) + INT8 KV Cache + continuous batching + PagedAttention. With 8K context and moderate concurrency, feasible on one A100."
