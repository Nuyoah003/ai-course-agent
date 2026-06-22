# External Learning Resources — Transformer & LLM Architecture

Curated by topic and difficulty. 📄=paper, 📝=blog, 🎥=video, 💻=code.

---

## Foundational Papers (Must-Read)

| # | Paper | Year | Why Read |
|---|---|---|---|
| 📄 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | 2017 | The original Transformer paper. Read at least once. |
| 📄 | [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805) | 2018 | Encoder-only, MLM pretraining, revolutionized NLP. |
| 📄 | [Language Models are Unsupervised Multitask Learners (GPT-2)](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) | 2019 | Decoder-only scaling begins. |
| 📄 | [Language Models are Few-Shot Learners (GPT-3)](https://arxiv.org/abs/2005.14165) | 2020 | 175B model, in-context learning, the scaling era. |
| 📄 | [Training Compute-Optimal Large Language Models (Chinchilla)](https://arxiv.org/abs/2203.15556) | 2022 | 1:1 N-D scaling, corrected Kaplan's law. |
| 📄 | [LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971) | 2023 | RoPE, SwiGLU, RMSNorm — the modern recipe. |
| 📄 | [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864) | 2021 | The RoPE paper. |
| 📄 | [Efficient Memory Management for Large Language Model Serving with PagedAttention (vLLM)](https://arxiv.org/abs/2309.06180) | 2023 | PagedAttention, production KV Cache optimization. |

## Deep Dive Papers

| # | Paper | Topic |
|---|---|---|
| 📄 | [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) | Kaplan scaling law (OpenAI) |
| 📄 | [What Does BERT Look At?](https://arxiv.org/abs/1906.04341) | Attention head analysis |
| 📄 | [FlashAttention: Fast and Memory-Efficient Exact Attention](https://arxiv.org/abs/2205.14135) | O(n²) attention made practical |
| 📄 | [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) | MoE at scale, Shared Experts |
| 📄 | [Mixture-of-Experts with Expert Choice Routing](https://arxiv.org/abs/2202.09368) | MoE routing |
| 📄 | [Gaussian Error Linear Units (GELU)](https://arxiv.org/abs/1606.08415) | GELU activation paper |
| 📄 | [ALiBi: Train Short, Test Long](https://arxiv.org/abs/2108.12409) | Simple linear bias for extrapolation |

---

## Best Blog Posts & Tutorials

### Attention & Transformer (Beginner-Friendly)

| # | Link | Author | Why Good |
|---|---|---|---|
| 📝 | [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Jay Alammar | Best visual introduction. Start here. |
| 📝 | [The Annotated Transformer](https://nlp.seas.harvard.edu/2018/04/03/attention.html) | Harvard NLP | Code-along with the paper. |
| 📝 | [Attention? Attention!](https://lilianweng.github.io/posts/2018-06-24-attention/) | Lilian Weng | Comprehensive attention survey. |
| 📝 | [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/) | Jay Alammar | Visual walkthrough of GPT-2 internals. |

### Advanced / Modern

| # | Link | Author | Why Good |
|---|---|---|---|
| 📝 | [Understanding LLaMA](https://magazine.sebastianraschka.com/p/understanding-large-language-models) | Sebastian Raschka | LLaMA architecture deep dive. |
| 📝 | [Rotary Positional Embeddings — A Detailed Look](https://blog.eleuther.ai/rotary-embeddings/) | EleutherAI | RoPE math explained well. |
| 📝 | [How PagedAttention Works](https://blog.vllm.ai/2023/06/20/vllm.html) | vLLM Team | KV Cache paging explained. |
| 📝 | [Mixture of Experts Explained](https://huggingface.co/blog/moe) | Hugging Face | MoE with diagrams and code. |
| 📝 | [A Guide to Sampling Methods for LLMs](https://huggingface.co/blog/how-to-generate) | Hugging Face | Temperature, top-k, top-p, beam search. |

---

## Video Lectures

| # | Link | Presenter | Duration | Best For |
|---|---|---|---|---|
| 🎥 | [CS224N: Transformers](https://www.youtube.com/watch?v=ptuGllU5SQQ) | Stanford | ~80 min | University-level intro |
| 🎥 | [Andrej Karpathy: Let's Build GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Andrej Karpathy | ~2 hrs | **Best hands-on**. Code along. |
| 🎥 | [Andrej Karpathy: Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | Andrej Karpathy | ~1 hr | High-level LLM overview |
| 🎥 | [State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A) | Andrej Karpathy (Microsoft Build) | ~40 min | GPT training pipeline from scratch |
| 🎥 | [FlashAttention Talk](https://www.youtube.com/watch?v=gMOBKwq4cxg) | Tri Dao | ~30 min | Attention optimization deep dive |
| 🎥 | [DeepSeek-V3 Architecture Explained](https://www.youtube.com/results?search_query=deepseek+v3+architecture) | Various | Varies | MoE at the frontier |

---

## Code Repositories to Study

| # | Repo | What to Look At |
|---|---|---|
| 💻 | [nanoGPT](https://github.com/karpathy/nanoGPT) | Minimal GPT implementation. ~300 lines of core. Start here. |
| 💻 | [minGPT](https://github.com/karpathy/minGPT) | Educational GPT in PyTorch. |
| 💻 | [llama.c](https://github.com/karpathy/llama2.c) | LLaMA-2 inference in pure C. See how RoPE, RMSNorm, SwiGLU are implemented. |
| 💻 | [x-transformers](https://github.com/lucidrains/x-transformers) | Modern Transformer building blocks. |
| 💻 | [vLLM](https://github.com/vllm-project/vllm) | Production KV Cache with PagedAttention. |
| 💻 | [Transformers (HuggingFace)](https://github.com/huggingface/transformers) | Production implementations of GPT, BERT, LLaMA, etc. |

---

## Learning Paths

### 🟢 Beginner (0-3 months ML experience)
1. 📝 [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — build mental model
2. 🎥 [Karpathy: Let's Build GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY) — code along
3. 💻 [nanoGPT](https://github.com/karpathy/nanoGPT) — read and run the code
4. 📄 Skim [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

### 🟡 Intermediate (3-12 months)
1. 📄 Read BERT + GPT-2 + GPT-3 papers
2. 📝 [Understanding LLaMA](https://magazine.sebastianraschka.com/p/understanding-large-language-models)
3. 🎥 FlashAttention talk
4. 💻 Study HuggingFace GPT-2 implementation

### 🔴 Advanced (1+ year)
1. 📄 Chinchilla + Scaling Laws + DeepSeek-V3
2. 📄 RoPE + ALiBi papers
3. 💻 Read vLLM source code (PagedAttention)
4. 📝 Keep up with new papers on arXiv

---

## Interview Prep Specific

- **LeetCode-style for ML**: [ML Interview Questions](https://github.com/alirezadir/machine-learning-interview-enlightener)
- **LLM-specific**: [Awesome LLM Interview](https://github.com/ninehills/ninehills.github.io/issues/91)
- **System Design for ML**: "Design a GPT inference service" — understand KV Cache, batching, PagedAttention, quantization
