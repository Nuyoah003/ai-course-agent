# 🤖 AI Course Agent

> Production-ready teaching skills for AI agents — transform expert knowledge into interactive learning experiences.

[中文说明](#中文说明) | English

---

## What is this?

**AI Course Agent** is a collection of **agent-loadable teaching skills** covering AI and machine learning topics. Each skill turns an agent into an interactive teacher that can:

- 📖 **Teach** concepts with adaptive explanations based on student level
- 🎯 **Quiz** students with graded exercises and instant feedback
- 🔍 **Answer** follow-up questions with deep contextual understanding
- 💼 **Prepare** students for real-world interviews with curated question banks
- 📚 **Recommend** external resources (papers, blogs, videos) for deeper learning

## Why this project?

Learning AI from static materials is frustrating. A student reading about Transformers can't ask "why does dividing by √d_k stabilize training?" and get an instant, context-aware answer. AI Course Agent bridges this gap by packaging expert knowledge into agent-executable teaching skills.

| Static Learning | AI Course Agent |
|---|---|
| Read-only materials | Interactive dialogue |
| One-size-fits-all pace | Adaptive to student level |
| Limited Q&A | 24/7 instant deep-dive |
| No interview prep | Built-in question banks |
| No resource curation | Curated reading lists |

## Project Structure

Each skill is a self-contained knowledge domain — not tied to any specific course or curriculum.

```
ai-course-agent/
├── README.md
├── LICENSE                            # MIT
├── docs/
│   └── roadmap.md                     # Development roadmap
├── skills/
│   └── transformer-architecture/       # Transformer & LLM Architecture
│       ├── SKILL.md                    # Agent teaching rules & content map
│       └── data/
│           ├── reference.md            # Formulas, analogies, key facts
│           ├── interview-bank.md       # Curated Q&A by category & difficulty
│           ├── exercises.md            # Hands-on exercises with solutions
│           └── resources.md            # Papers, blogs, videos, code repos
```

## Available Skills

### Transformer & LLM Architecture
> From attention mechanism to production LLM serving.

| Topic | Coverage |
|---|---|
| Attention Mechanism | Q/K/V roles, scaled dot-product, √d_k scaling |
| Multi-Head Attention | Head splitting, W^O projection, GQA & MQA |
| Feed-Forward Network | Dimension expansion, activation functions, knowledge storage |
| Positional Encoding | Sinusoidal, learned, RoPE, ALiBi, extrapolation |
| Encoder-Decoder | Cross-Attention, BERT vs GPT vs T5 evolution |
| GPT & Decoder-Only | Causal Mask, next-token prediction, BPE tokenization |
| KV Cache & Inference | Acceleration, PagedAttention, memory cost analysis |
| Modern LLM Design | RoPE, RMSNorm, SwiGLU, Pre-Norm, GQA |
| Scaling Law & MoE | Chinchilla law, data scaling, MoE routing, DeepSeek case |
| Attention Optimization | FlashAttention, sparse attention, linear attention |
| Production Serving | Quantization, continuous batching, speculative decoding |

**Data files**: 10+ teaching topics · 32 interview Q&A · 3 exercises · 30+ external resources

## Current Status

### Phase 1 ✅
- [x] Transformer & LLM Architecture skill (lightweight, agent-first design)
- [x] 10+ teaching topics with formulas, analogies, and interview flags
- [x] 32 curated interview Q&A across 6 categories (Junior→Staff)
- [x] 3 hands-on exercises with detailed solutions
- [x] Curated external resources (papers, blogs, videos, code repos)

### Phase 2 (Planned)
- [ ] LLM Training Methods (Pretraining, SFT, RLHF, DPO)
- [ ] Computer Vision Foundations (CNN, ViT, diffusion models)
- [ ] Deep Learning Fundamentals (backprop, optimization, regularization)
- [ ] Sequential Models (RNN, LSTM, GRU, state-space models)
- [ ] Prompt Engineering & LLM Applications
- [ ] AI Agent Systems (tool use, planning, multi-agent)

### Phase 3 (Planned)
- [ ] Interactive quiz engine with adaptive difficulty
- [ ] Student progress tracking
- [ ] Multi-agent teaching pipeline

## Quick Start

### For Agent Developers

1. Clone the repo
2. Point your agent to any `SKILL.md` in `skills/<domain>/`
3. The agent loads the skill and can immediately teach that topic

### For Learners

1. Browse `data/reference.md` for formulas, analogies, and key facts
2. Check `data/interview-bank.md` for real-world interview prep
3. Explore `data/resources.md` for curated papers, blogs, and videos
4. Try the exercises in `data/exercises.md`

## Design Philosophy

- **Lightweight references, not textbooks.** The agent teaches from its own knowledge. Data files provide formulas, analogies, and precise facts — structured for quick lookup.
- **Knowledge-domain organization.** Skills are organized by topic, not by course day or curriculum. Each skill stands alone.
- **Practical, not academic.** Every concept connects to real engineering: why it matters, what breaks, how it's used in production.
- **Interview-ready.** Core concepts are flagged for common interview questions with reference answers.

## Compatibility

Designed for any LLM agent framework that supports skill/prompt loading:
- [OpenClaw](https://github.com/openclaw/openclaw)
- [Claude](https://claude.ai) / [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [OpenAI GPT](https://platform.openai.com)
- Any custom agent system

## License

MIT — see [LICENSE](LICENSE)

## Contributing

Contributions welcome! If you have expertise in an AI domain and want to create a teaching skill, please open an issue to discuss.

---

## 中文说明

**AI Course Agent** 是一个 AI 教学技能集合，将专业知识转化为 Agent 可执行的互动教学技能。

每个技能是一个独立的知识域，Agent 加载后可以：

- 📖 根据学生水平自适应讲解概念
- 🎯 用分级练习题测试并提供即时反馈
- 🔍 深入回答追问
- 💼 用精选面试题库帮助学生准备面试
- 📚 推荐外部学习资源（论文、博客、视频）

### 当前进度

Phase 1 完成：Transformer 与 LLM 架构技能已构建，包含 10+ 教学主题、32 道分类面试题、3 个动手练习和精选外部资源。

### 快速开始

1. Clone 仓库
2. 将 Agent 指向 `skills/transformer-architecture/SKILL.md`
3. Agent 加载技能后即可开始教学

### 协议

MIT
