# 自主命题方法论 · Autonomous Proposition

[![Docs Check](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml/badge.svg)](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml)

> 让 AI 独立完成高质量出卷的完整体系。

一套经真实高考备考场景验证的 AI 出卷方法论：从需求诊断、素材检索、命题规范、渲染交付到经验蒸馏的**全流程闭环**。核心思想：**人机决策分离**——AI 负责"生成与计算"，人负责"判断与决策"。

![badge](https://img.shields.io/badge/场景-教育AI-brightgreen) ![badge](https://img.shields.io/badge/核心-人机决策分离-blue) ![badge](https://img.shields.io/badge/机制-经验蒸馏-orange)

---

## 快速上手（核心思想 30 秒）

```text
学生说"我在学xxx，帮我出卷"
    │
① 主动诊断    ── 判断真实需求（补基础？备考？错题巩固？），不反问
② 素材检索    ── 先搜教材/真题/考纲（禁止凭训练数据硬编）
③ 命题规范    ── 对照专家命题方法论：考试性质定位/素材三三制/难度比例基准
④ 渲染交付    ── 源文件纯净（MD），渲染零格式控制，输出可打印试卷
⑤ 经验蒸馏    ── 每次任务沉淀一条经验，满 N 条触发蒸馏 → 技能自我进化
```

---

## 一、人机决策分离（核心铁律）

| 谁 | 负责什么 |
|---|---|
| **AI** | 生成、计算、检索、渲染、经验沉淀 |
| **人（学生）** | 判断、决策、难度选择、方案确认 |

> AI 提供选项和建议，最终选择权永远在人。这不是效率妥协，是**质量保障**——AI 判断学情会偏差，人最懂自己要什么。

## 二、命题质量五要素（专家方法论蒸馏）

1. **考试性质定位**：模拟卷/仿真卷/真题改编/单元测——性质决定难度与题源
2. **素材三三制**：教材原题改编 + 真题变式 + 原创题，比例合理，不复制原题
3. **难度比例基准**：基础/中档/拔高按目标区分层（如 7:2:1），可验证
4. **五层审查**：AI 出题后必须过五层检查（知识正确性/难度校准/表述严谨/答案独立验证/零 AI 痕迹）
5. **答案键独立验证**：答案不依赖出题过程的自我确认，独立推导验证

## 三、全流程闭环（AI 出卷 SOP）

```
Phase 0  环境自检     —— 渲染依赖/字体/工具就绪才开工
Phase 1  需求诊断     —— 主动判断学情，给出选项
Phase 2  素材准备     —— 教材/真题/考纲检索（搜索优先，禁训练数据硬编）
Phase 3  命题         —— 对照专家方法论，生成题目+答案
Phase 4  审查         —— 五层审查 + 答案独立验证
Phase 5  渲染         —— MD 纯净源 → PDF/Word，先导测试通过再全量
Phase 6  交付         —— 零 AI 痕迹，可打印
Phase 7  经验沉淀     —— 追加经验档案 → 满 N 条蒸馏 → 回流技能
```

## 四、经验蒸馏机制（技能自我进化）

这是本体系区别于"一次性出题工具"的关键——**技能会越用越强**：

```
每次任务 → 记录一条经验（什么问题/怎么解决/正确路径）
    ↓ 满 N 条
触发蒸馏 → 提炼共性规律 → 合并进方法论 → 技能版本 +1
    ↓
技能库更新 → 下次任务直接用蒸馏后的版本
```

- 经验只追加不覆盖（历史可回溯）
- 蒸馏产物按领域更新对应技能
- 旧版本归档，新版本生效

## 五、零痕迹交付（AI 出题的诚信底线）

- 交付物中不得出现任何 AI 自对话痕迹
- 源文件纯净：零 LaTeX 控制、零硬编码格式
- 修复同步：改渲染必同步改源文件，全流水线重跑

---

## 目录

```
autonomous-proposition/
├── README.md              # 本文件
├── methodology.md         # 方法论完整版（铁律/流程/质量标准）
├── distillation.md        # 经验蒸馏机制详解
├── examples/
│   └── workflow.md        # 一次完整出卷的流程示例
└── LICENSE                # CC BY 4.0
```

---

## 谁适合用

- **教育 AI 开发者**：给产品加"自主出题"能力
- **学习工具使用者**：用 AI 出针对性练习卷
- **出卷系统研究者**：人机协作命题的模式参考

---

⭐ 如果这套方法论对你有用，点个 star。

## License

[CC BY 4.0](LICENSE)

---

# Autonomous Proposition · 自主命题方法论 (English Version)

[![Docs Check](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml/badge.svg)](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml)

> A complete system for letting AI independently produce high-quality exam papers.

A methodology for AI paper generation validated in real gaokao (Chinese college entrance exam) prep: a full closed loop from needs diagnosis, material retrieval, and expert proposition norms to rendering, delivery, and experience distillation. Core idea: **human–AI decision separation** — AI handles "generation and computation"; humans handle "judgment and decision."

![badge](https://img.shields.io/badge/scenario-EducationAI-brightgreen) ![badge](https://img.shields.io/badge/core-HumanAI-DecisionSeparation-blue) ![badge](https://img.shields.io/badge/mechanism-ExperienceDistillation-orange)

---

## Quick Start (core idea in 30 seconds)

```text
Student: "I'm studying X — make me a paper"
    │
① Proactive diagnosis  — judge the real need (remediate? prep? error review?), no clarifying-question loops
② Material retrieval   — search textbooks / past exams / syllabi first (never hard-code from training data)
③ Proposition norms    — against expert methodology: exam-nature positioning / material three-thirds system / difficulty-ratio baseline
④ Rendering & delivery — pure MD source, zero format control, printable paper out
⑤ Experience distillation — one lesson logged per task; at N entries, distill → the skill evolves itself
```

---

## 1. Human–AI Decision Separation (the core iron law)

| Who | Responsible for |
|---|---|
| **AI** | Generating, computing, retrieving, rendering, distilling experience |
| **Human (student)** | Judging, deciding, choosing difficulty, confirming plans |

AI offers options and suggestions; the final choice is always human. This is not an efficiency compromise — it's **quality assurance**: AI misjudges student situations; nobody knows what you need better than you.

## 2. The Five Quality Elements (distilled from expert methodology)

1. **Exam-nature positioning**: mock / simulation / past-exam adaptation / unit test — nature determines difficulty and question sources.
2. **Material three-thirds system**: textbook-adapted + past-exam variations + original questions, in a sane ratio; never copy original questions.
3. **Difficulty-ratio baseline**: foundational/intermediate/advanced layered by goal (e.g., 7:2:1), verifiable.
4. **Five-layer review**: after generating, every paper passes five checks: knowledge correctness / difficulty calibration / rigorous phrasing / independent answer verification / zero AI traces.
5. **Independent answer-key verification**: answers are independently re-derived, never self-confirmed by the generation process.

## 3. Full-Loop SOP

```
Phase 0  Environment self-check  — rendering deps/fonts/tools ready before starting
Phase 1  Needs diagnosis         — proactively assess learning state, offer options
Phase 2  Material prep           — textbook/past-exam/syllabus retrieval (search first; never hard-code)
Phase 3  Proposition              — against expert methodology, generate questions + answers
Phase 4  Review                   — five-layer review + independent answer verification
Phase 5  Rendering                — pure MD source → PDF/Word; pilot test before full run
Phase 6  Delivery                 — zero AI traces, printable
Phase 7  Experience distillation  — append to experience archive → distill at N entries → backflow into skill
```

## 4. Experience Distillation (the self-evolving skill)

The key difference from a one-shot question generator: **skills evolve**.

```
Every task → one experience logged (what went wrong / how solved / correct path)
    ↓ at N entries
Trigger distillation → extract common patterns → merge into methodology → skill v+1
    ↓
Skill library updates → next task uses the distilled version
```

- Experiences append-only (history stays reviewable)
- Distillation products update the matching domain skill
- Old versions archived, new versions live

## 5. Zero-Trace Delivery (the integrity baseline)

- No AI self-conversation traces in any deliverable
- Pure source files: zero LaTeX control, zero hard-coded formatting
- Fix-sync: fix the renderer, re-sync the source, re-run the whole pipeline

---

## Who it's for

- **Edtech developers**: adding autonomous question generation to your product
- **Learners**: targeted practice papers from AI
- **Researchers**: a reference pattern for human–AI collaborative propositioning

---

⭐ Star it if the methodology helps.

## License

[CC BY 4.0](LICENSE)
