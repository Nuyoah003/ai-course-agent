# 🤖 AI Course Agent

> An AI teacher in a box. Clone, load into any LLM agent, and learn AI from fundamentals to production.

[中文说明](#中文说明) | English

---

## What is this?

**AI Course Agent** is a **complete AI teaching system** packaged as a single agent skill. It doesn't teach one narrow topic — it covers the full AI landscape: machine learning, deep learning, computer vision, NLP, LLMs, training, deployment, and AI agents.

The LLM already has the knowledge. This project gives it the ability to **teach** — Socratic dialogue, adaptive pacing, dynamic exercises, and realistic interview simulation.

## What makes this different?

| Other AI learning resources | AI Course Agent |
|---|---|
| Static content (videos, articles, books) | Interactive dialogue that adapts to you |
| One-size-fits-all pace | Three learning tracks (🟢→🟡→🔴) |
| Fixed curriculum | You choose what to learn and how deep |
| No practice | Dynamic exercises with progressive hints |
| No interview prep | Realistic simulation with scoring and feedback |
| Narrow topic focus | Full AI landscape in one system |

## What it covers

```
ML Fundamentals  →  Deep Learning  →  Computer Vision
                                    →  NLP & Language Models
                                    →  Training & Fine-tuning
                                    →  Production & MLOps
                                    →  AI Agents & Applications
```

**7 domains**, each with beginner (🟢), intermediate (🟡), and advanced (🔴) learning paths. Start anywhere, go as deep as you want.

## How it works

```
ai-course-agent/
├── SKILL.md          # Teaching methodology — how the agent teaches
├── curriculum.md      # Full AI knowledge map (7 domains, 3 levels each)
├── exercises.md       # Exercise design framework (5 types, adaptive hints)
├── interview.md       # Question design framework (16 patterns, scoring)
├── resources.md       # Curated papers, blogs, videos across all domains
├── README.md
├── LICENSE
└── docs/
    └── roadmap.md
```

### SKILL.md — The Teacher's Brain

Defines HOW to teach, not WHAT to teach:
- Socratic persona with dialogue patterns for every situation
- The 5-minute learning loop: Hook → Concept → Deepen → Check → Bridge
- Adaptive pacing rules based on student responses
- Interview simulation mode with red flag / green signal detection
- Practice mode with 3-level progressive hints

### curriculum.md — The Knowledge Map

A broad map of AI knowledge, organized for progressive learning. Each domain has learning paths at three levels, diagnostic questions, and cross-topic connections.

### exercises.md — The Exercise Engine

Not a fixed question bank — a **design system** that teaches the agent to create exercises dynamically:
- **5 exercise types**: Implementation, Calculation, Design, Debugging, Explanation
- **3-level hint progression**: Conceptual → Directional → Partial Solution
- **Difficulty scaling** per student level
- **Weakness adaptation**: adjust exercise type based on where the student struggles

### interview.md — The Interview Simulator

Not a fixed question bank — a **question design framework**:
- **16 archetype patterns** for generating unlimited questions
- **5 categories**: Conceptual, Architecture, Engineering, Training, Problem Solving
- **4 difficulty levels** (Junior → Staff) with different scoring criteria
- **Follow-up engine**: how to drill deeper after every answer
- **Red flag / green signal detector**: surface vs. deep understanding

### resources.md — The Reading List

Curated external resources across all AI domains, organized by topic and difficulty. Papers, blogs, videos, and code repositories.

## Quick Start

1. **Clone**: `git clone https://github.com/Nuyoah003/ai-course-agent.git`
2. **Load**: Point your LLM agent to `SKILL.md`
3. **Start**: Tell the agent "I want to learn about [topic]" or "Give me an interview on [domain]"

Works with any LLM agent framework: OpenClaw, Claude, GPT, or custom systems.

## Design Philosophy

- **Teaching methodology, not knowledge base.** The LLM is the textbook. This is the teaching certification.
- **Frameworks, not question banks.** The agent dynamically generates exercises and interview questions for any topic at any level.
- **Full landscape, not narrow topics.** One unified system covers AI end-to-end.
- **Socratic, not didactic.** Questions over recitations. Hints over answers. Discovery over delivery.
- **Adaptive, not fixed.** Three learning tracks. Pacing that follows the student, not a syllabus.

## License

MIT — see [LICENSE](LICENSE)

---

## 中文说明

**AI Course Agent** 是一个完整的 AI 教学系统，打包为单个 Agent Skill。覆盖 AI 全领域：机器学习、深度学习、计算机视觉、NLP、大模型、训练微调、生产部署、AI Agent 应用。

### 核心设计

不是"存知识"——LLM 本身就是百科全书。我们提供的是**教学方法论**：苏格拉底式对话、自适应节奏、动态练习生成、真实面试模拟。

**文件职责**：
- `SKILL.md`：怎么教（五分钟学习环、自适应节奏、对话模板、面试模拟规则）
- `curriculum.md`：教什么（7大领域 × 3个层级的知识地图）
- `exercises.md`：练习怎么出（5种练习类型、3级提示法、难度缩放、弱点适应）
- `interview.md`：面试题怎么出（16种出题模式、追问引擎、红绿信号检测、评分框架）
- `resources.md`：推荐什么（全领域精选论文、博客、视频、代码仓库）

### 快速开始

1. Clone 仓库
2. 将 Agent 指向 `SKILL.md`
3. 告诉 Agent："我想学深度学习" 或 "给我来一场机器学习面试"

MIT 协议。
