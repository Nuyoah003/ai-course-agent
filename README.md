# 🤖 AI Course Agent

> Turn your AI course PPTs into an interactive teaching system that agents can independently deliver.

[中文说明](#中文说明) | English

---

## What is this?

**AI Course Agent** is an open-source project that transforms traditional AI/ML course materials (slides, lecture notes, exercises) into **Agent-deliverable teaching skills**. Instead of static PDFs or video recordings, students get a personalized, interactive learning experience powered by LLM agents.

Each course day becomes a **Skill module** that an AI agent can load to:

- 📖 **Teach** concepts with adaptive explanations based on student level
- 🎯 **Quiz** students with graded exercises and instant feedback
- 🔍 **Answer** follow-up questions with deep contextual understanding
- 💼 **Prepare** students for real-world interviews with curated question banks
- 📚 **Recommend** external resources (papers, blogs, videos) for deeper learning

## Why this project?

Traditional AI education has a gap: **course materials are static, but learning is dynamic**. A student watching a 2-hour lecture on Transformers can't ask "why does dividing by √d_k stabilize training?" and get an instant, context-aware answer. AI Course Agent bridges this gap.

| Traditional Course | AI Course Agent |
|---|---|
| Static PPT/PDF | Interactive dialogue |
| One-size-fits-all pace | Adaptive to student level |
| Limited Q&A (office hours) | 24/7 instant deep-dive |
| No interview prep | Built-in question bank |
| No external resource curation | Curated reading lists |

## Project Structure

> Design principle: **Lightweight references, not textbooks.** The agent teaches from its own knowledge. Data files provide formulas, analogies, and precise facts — not long prose.

```
ai-course-agent/
├── README.md                          # This file
├── LICENSE                            # MIT
├── docs/
│   └── roadmap.md                     # Project roadmap & phases
├── skills/
│   └── transformer-day6/              # Day 6: Transformer & Modern LLM Architecture
│       ├── SKILL.md                   # Lightweight skill rules & content map
│       └── data/
│           ├── reference.md           # Formulas, analogies, key facts (all topics)
│           ├── interview-bank.md      # 32 curated Q&A by category & difficulty
│           ├── exercises.md           # Hands-on exercises with solutions
│           └── resources.md           # Papers, blogs, videos, code repos
```

## Current Status

### Phase 1 ✅ (In Progress)

- [x] Extract Day 6 Transformer PPT content (88 slides, 82 pages of lecture notes)
- [x] Design project structure
- [x] Write README
- [x] Build Transformer Day 6 skill module (lightweight, 4 data files)
- [x] 10 teaching topics with formulas, analogies, and interview flags
- [x] 32 curated interview Q&A across 6 categories (Junior→Staff)
- [x] 3 hands-on exercises with detailed solutions
- [x] Curated external resources (papers, blogs, videos, code repos)

### Phase 2 (Planned)

- [ ] Extract remaining 8 course days (Day 1-5, 7-9)
- [ ] Build skill modules for each day
- [ ] Create a unified skill registry

### Phase 3 (Planned)

- [ ] Interactive quiz engine
- [ ] Progress tracking
- [ ] Multi-agent teaching pipeline

## Quick Start

### For Agent Developers

1. Clone the repo
2. Point your agent to any `SKILL.md` in `skills/<day>/`
3. The agent loads the skill and can immediately teach that topic

### For Learners

1. Browse `data/reference.md` for formulas and analogies
2. Check `data/interview-bank.md` for real-world interview prep (32 Q&A)
3. Explore `data/resources.md` for papers, blogs, and videos
4. Try the exercises in `data/exercises.md`

## Compatibility

Designed for use with any LLM agent framework that supports skill/prompt loading:
- [OpenClaw](https://github.com/openclaw/openclaw)
- [Claude](https://claude.ai) / [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [OpenAI GPT](https://platform.openai.com)
- Any custom agent system

## License

MIT — see [LICENSE](LICENSE)

## Contributing

Contributions welcome! If you have AI course materials and want to convert them into interactive teaching skills, please open an issue to discuss.

---

## 中文说明

**AI Course Agent** 是一个开源项目，将传统AI/ML课程材料（PPT、讲稿笔记、练习题）转化为 **Agent可交付的教学技能**。学生不再面对静态PDF或录播视频，而是获得由LLM Agent驱动的个性化、互动式学习体验。

每一天的课程变成一个 **Skill模块**，AI Agent加载后可以：

- 📖 根据学生水平自适应讲解概念
- 🎯 用分级练习题测试并提供即时反馈
- 🔍 深入回答追问
- 💼 用精选面试题库帮助学生准备面试
- 📚 推荐外部学习资源（论文、博客、视频）

### 当前进度

Phase 1 完成：第六天Transformer课程Skill模块已构建完成，包含10个教学主题、32道分类面试题、3个动手练习和精选外部资源推荐。采用轻量设计——Agent靠自身知识教学，数据文件仅提供公式/类比/精确事实。

### 快速开始

1. Clone仓库
2. 将Agent指向 `skills/transformer-day6/SKILL.md`
3. Agent加载技能后即可开始教学

### 协议

MIT
