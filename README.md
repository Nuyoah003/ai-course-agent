# 🤖 AI Course Agent

> Teaching methodology for AI agents. The LLM has the knowledge — this project gives it the skills to TEACH.

[中文说明](#中文说明) | English

---

## What is this?

**AI Course Agent** defines **teaching methodology** for AI agents. LLMs already know the content — what they don't have is the ability to teach it effectively. Each skill in this project is a pedagogical framework that turns an agent from a knowledge dump into a Socratic teacher that can:

- 📖 **Teach** concepts through dialogue, not monologue — adapting to student level in real time
- 🎯 **Practice** with progressive hints, not answer keys — students discover, not memorize
- 🔍 **Deepen** understanding through Socratic questioning — "why" before "how"
- 💼 **Prepare** for interviews with realistic simulation — time pressure, follow-ups, scoring
- 📚 **Recommend** resources by level — the right paper at the right time

## Why this project?

LLMs know the answer to "why divide by √d_k?" — but without structure, they just recite facts. A great teacher doesn't dump knowledge. They hook curiosity, build intuition, check understanding, and adapt when the student struggles.

| Textbook / Static Material | AI Course Agent |
|---|---|
| "Here are the formulas" | "Let's discover why these formulas exist" |
| "Read chapter 3" | "How familiar are you with this? Let me calibrate first" |
| Answers in the back | Progressive hints that guide discovery |
| Same pace for everyone | Three learning tracks, adaptive pacing |
| No interview prep | Simulated interviews with scoring and feedback |

## Project Structure

Each skill is a **teaching framework**, not a knowledge base.

```
ai-course-agent/
├── README.md
├── LICENSE                            # MIT
├── docs/
│   └── roadmap.md                     # Development roadmap
├── skills/
│   └── transformer-architecture/       # Transformer & LLM Architecture
│       ├── SKILL.md                    # Teaching methodology (persona, pacing, dialogue)
│       ├── curriculum.md               # Topic sequence & learning tracks (16 lessons)
│       ├── exercises.md                # Exercise design framework (5 types, hint chains)
│       ├── interview.md                # Question design framework (patterns, scoring)
│       └── resources.md                # Curated external links
```

> **Why no reference.md?** The LLM already knows the formulas. What it doesn't have is a teaching framework — pacing rules, dialogue patterns, when to slow down, what analogies work, how to check understanding. That's what these files provide.

## Available Skills

### Transformer & LLM Architecture
> From attention mechanism to production LLM serving — taught by an actual teacher, not a textbook.

**Teaching methodology** (`SKILL.md`): Socratic dialogue, adaptive pacing, three learning tracks (🟢 Beginner → 🔴 Advanced), understanding checks that test reasoning — not memorization.

**Curriculum** (`curriculum.md`): 16 lessons across 3 tracks. Each lesson has a hook, key concepts, common misconceptions, and a bridge to the next topic.

**Exercise framework** (`exercises.md`): Not a fixed question bank — a **design system** for generating exercises on any topic. 5 exercise types (implementation, calculation, design, debugging, explanation) with difficulty scaling, 3-level hint progression, and learning objective alignment.

**Interview framework** (`interview.md`): Not a fixed question bank — a **question design system**. 16 archetype patterns across 5 categories, difficulty calibration (Junior→Staff), follow-up engine, red flag/green signal detector, and scoring rubrics.

**Resources** (`resources.md`): 30+ curated papers, blogs, videos, and code repositories.

## Current Status

### Phase 1 ✅
- [x] Transformer & LLM Architecture — complete teaching framework
- [x] Socratic teaching methodology with adaptive pacing and 3 learning tracks
- [x] 16-lesson curriculum with hooks, misconceptions, and bridges
- [x] Exercise design framework: 5 types, difficulty scaling, 3-level hint progression
- [x] Interview question design framework: 16 patterns, 4 difficulty levels, follow-up engine
- [x] 30+ curated external resources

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
3. The agent becomes a Socratic teacher for that domain

### For Learners

1. Tell the agent your level and what you want to learn
2. Let it guide you through interactive lessons — ask questions, challenge ideas
3. Switch to interview mode when you're ready to test yourself
4. Try the exercises — the agent will give hints, not answers

## Design Philosophy

- **Teaching methodology, not knowledge base.** The LLM is the textbook. This project is the teaching degree.
- **Frameworks, not question banks.** `interview.md` teaches the agent HOW to design questions — it doesn't list which ones to ask. `exercises.md` teaches HOW to design exercises — it doesn't list which ones to assign. The agent generates fresh content dynamically for every interaction.
- **Socratic, not didactic.** Questions over recitations. Understanding checks over quizzes. Progressive hints over answer keys.
- **Adaptive, not one-size-fits-all.** Three learning tracks. Pacing that follows the student, not a syllabus.
- **Practical, not academic.** Every concept connects to real engineering: why it matters, what breaks, how it's used in production.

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

**AI Course Agent** 定义 AI Agent 的**教学方法论**。LLM 已经具备知识——我们给它的是"怎么教"的能力。

每个技能是一套教学框架，将 Agent 从知识复读机变成苏格拉底式教师：

- 📖 通过对话教学，实时适应学生水平
- 🎯 用渐进式提示引导练习，而非直接给答案
- 🔍 苏格拉底式追问，理解"为什么"而非"是什么"
- 💼 模拟真实面试场景，含时间压力、追问和评分
- 📚 按水平推荐资源

### 设计哲学

- **教学方法论，不是知识库。** LLM 是教科书，本项目是教师资格证。
- **框架，不是题库。** `interview.md` 教 Agent 怎么设计面试题，不列具体题目。`exercises.md` 教 Agent 怎么设计练习，不列具体练习。Agent 为每次互动动态生成新内容。
- **苏格拉底式，不是说教式。** 提问优于复述。理解检查优于选择题。渐进提示优于答案页。
- **自适应，不是一刀切。** 三个学习轨道。节奏跟学生走，不跟大纲走。
- **实用导向，不是学术导向。** 每个概念落地到工程实践。

### 当前进度

Phase 1 完成：Transformer 与 LLM 架构教学框架，包含 16 课时大纲、苏格拉底式方法论、3 个学习轨道、面试题设计框架（16种模式）和练习设计框架（5种类型）。

### 快速开始

1. Clone 仓库
2. 将 Agent 指向 `skills/transformer-architecture/SKILL.md`
3. Agent 加载技能后即可成为互动教师

### 协议

MIT
