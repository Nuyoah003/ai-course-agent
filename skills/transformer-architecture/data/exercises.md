# Exercises — Transformer & LLM Architecture

---

## Exercise 1: Hand-Code a Causal Mask

**Level**: Junior→Mid | **Topic**: GPT, Attention

### Task
For a sequence of length n=4, write the Causal Mask matrix. Then trace through what happens when this mask is applied before softmax in self-attention.

### Step-by-Step

1. Write the mask as a 4×4 matrix. Use 0 for allowed attention, `-inf` for blocked.
2. Suppose the raw attention scores (QK^T/√d_k) are:
```
[[3.2, 1.5, 0.8, 2.1],
 [2.0, 4.5, 3.1, 1.2],
 [1.1, 2.3, 5.0, 4.2],
 [0.5, 1.8, 3.3, 6.7]]
```
3. Apply the mask (masked entries → `-inf`).
4. Apply softmax row-wise to the masked scores.
5. Verify: position 2 can attend to positions _, position 3 can attend to positions _.

### Solution

1. Causal Mask:
```
[[   0, -inf, -inf, -inf],
 [   0,    0, -inf, -inf],
 [   0,    0,    0, -inf],
 [   0,    0,    0,    0]]
```

2. Apply mask:
```
[[ 3.2, -inf, -inf, -inf],
 [ 2.0,  4.5, -inf, -inf],
 [ 1.1,  2.3,  5.0, -inf],
 [ 0.5,  1.8,  3.3,  6.7]]
```

3. Softmax per row:
```
Row 0: softmax([3.2])           → [1.0,  0,     0,     0   ]
Row 1: softmax([2.0, 4.5])      → [0.076, 0.924, 0,     0   ]
Row 2: softmax([1.1, 2.3, 3.2]) → [0.028, 0.118, 0.854, 0   ]
Row 3: softmax([0.5, 1.8, 3.3, 6.7]) → [~0.002, ~0.007, ~0.031, ~0.960]
```

4. Verification:
- Position 2 attends to positions {0, 1, 2}
- Position 3 attends to positions {0, 1, 2, 3}

**Key insight**: Position i can always attend to itself (diagonal is 0). During training, this mask prevents every position from cheating by looking at future tokens. During inference, future tokens literally don't exist.

---

## Exercise 2: KV Cache Memory Simulation

**Level**: Mid→Senior | **Topic**: Inference optimization

### Task
Simulate the memory cost of KV Cache for serving a LLaMA-7B model at different concurrency levels.

### Given
- LLaMA-7B: 32 layers, d_model=4096, FP16 (2 bytes per value)
- KV Cache formula: `2 × num_layers × d_model × seq_len × 2bytes`
- GPU memory: 80GB (A100)

### Questions

1. How much KV Cache memory for one request at 4K context?
2. How many concurrent 4K requests can fit in 80GB GPU memory (KV Cache only, ignoring model weights)?
3. What happens at 8K context? 32K context?
4. If you want to serve 100 concurrent 4K requests, how many A100s do you need for KV Cache alone?

### Solution

1. **One request at 4K**: 
`2 × 32 × 4096 × 4096 × 2 = 2,147,483,648 bytes ≈ 2.0 GB`

2. **Concurrent 4K requests on 80GB**:
`80 / 2.0 = 40 requests`

3. **At 8K context**: `2 × 32 × 4096 × 8192 × 2 = 4.0 GB` per request → 20 concurrent
**At 32K context**: `2 × 32 × 4096 × 32768 × 2 = 16.0 GB` per request → 5 concurrent

4. **100 concurrent at 4K**: `100 × 2.0 = 200 GB → 3 A100s` for KV Cache alone

**Engineering takeaway**: KV Cache is the dominant memory consumer at high concurrency or long context. This is why:
- PagedAttention (vLLM) matters — reduces waste from fragmentation
- Multi-Query Attention (MQA) / Grouped-Query Attention (GQA) reduces K,V heads
- Quantization (INT8 KV Cache) cuts memory in half
- Prefix caching reuses KV blocks across requests with shared prompts

---

## Exercise 3: Trace GPT Generation Pipeline End-to-End

**Level**: Mid | **Topic**: Full Pipeline

### Task
Walk through what happens when GPT generates the next token "cat" given input "The".

### Pipeline Steps (fill in)

1. Tokenize: `"The"` → token ID `[464]` (example)
2. Embedding lookup: token ID → embedding vector (d_model)
3. Add positional encoding (position 0)
4. For each of N Transformer layers:
   a. Masked Self-Attention (with causal mask)
   b. Add & Norm (residual connection)
   c. FFN
   d. Add & Norm
5. LM Head: final hidden state → logits over vocabulary
6. Sampling: logits → ... → token ID `[3797]` (example for "cat")
7. Detokenize: token ID `[3797]` → "cat"
8. For next token: append "cat" to input, reuse K,V from steps 1-4 via KV Cache, repeat from step 2

### Key questions
- Why does step 4's Self-Attention use a Causal Mask even though there's only one token? → Future-proof: same computation graph for training and inference. At position 0, the mask is trivial (just [0]) but the code path doesn't change.
- At what step does the model "know" what the next token should be? → After step 5 (LM Head), the logits encode the model's prediction. Everything before that is feature computation and transformation.
