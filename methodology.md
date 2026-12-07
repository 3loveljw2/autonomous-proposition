# 自主命题方法论 · 完整版

> 版本：V1.0 | 2026-08 | 作者：梁霁舟

## 一、核心思想

**人机决策分离**：AI 负责"生成与计算"，人负责"判断与决策"。

AI 出卷的失败模式几乎都源于越权——AI 替学生判断"他需要什么"、替老师决定"难度怎么定"。正确的分工：AI 提供高质量选项和建议，人做最终决策。

## 二、核心铁律（10条）

1. **主动诊断优先**：学生说"我在学xxx"时，必须主动判断需求，不能反问"你要什么"
2. **人机决策分离**：AI 负责生成与计算，学生负责判断与决策
3. **MD 纯粹性**：源文件只写内容，零格式控制代码（零 LaTeX、零 HTML、零分页符、零硬编码表格）
4. **修复同步**：修 PDF 必须同步修 MD 源文件，完整流水线重新执行
5. **先导测试**：每科/每册全量渲染前，先 1 章先导测试通过（5 项检查）
6. **搜索优先**：生成任何知识内容前，必须先联网检索最新教材内容，禁止直接基于训练数据作答
7. **零痕迹交付**：最终交付物中不得出现任何 AI 自对话内容
8. **验证路径优先**：优先使用已验证路径；无验证路径时，才按标准流程执行
9. **用不了就反馈**：任务中遇到工具/路径/方法不可行时，立即停止并反馈——说明"尝试了什么、错在哪、正确做法是什么"，绝不静默降级
10. **经验沉淀**：每次任务交付后，必须沉淀经验档案（详见 distillation.md）

## 三、命题质量五要素

### 1. 考试性质定位
模拟卷 / 仿真卷 / 真题改编 / 单元测 / 专项练——性质决定：
- 难度分布（单元测偏基础，仿真卷贴近高考）
- 题源选择（真题改编 vs 原创）
- 卷面结构（题量、分值、时间）

### 2. 素材三三制
题源按比例配比：教材原题改编 + 真题变式 + 原创题。
- **不复制原题**——改编要改数据/情境/问法
- 教材是地基（学生熟悉），真题是标尺（贴近考法），原创是区分度

### 3. 难度比例基准
按目标区分层，可验证、可调整：
- 基础 : 中档 : 拔高 = 7 : 2 : 1（常规卷）
- 或 6 : 3 : 1（选拔性）
- 每道题标注难度预期，审查时核对分布

### 4. 五层审查
AI 出题后必须过五层：
1. 知识正确性（答案是否真的对）
2. 难度校准（是否符合标注难度）
3. 表述严谨（无歧义、无漏洞）
4. 答案独立验证（脱离出题过程重新推导）
5. 零 AI 痕迹（无自对话、无异常格式）

### 5. 答案键独立验证
答案不能"自己证明自己"——必须独立推导，或用工具交叉验证（如数学用计算器/符号计算复核）。

## 四、全流程 SOP（7 阶段）

```
Phase 0  环境自检：渲染依赖/字体/工具就绪才开工（铁律：环境未确认不开始命题）
Phase 1  需求诊断：主动判断学情 → 给出选项（诊断什么？补基础/备考/巩固）→ 学生选
Phase 2  素材准备：教材/真题/考纲检索 → 三三制配比 → 确定题源清单
Phase 3  命题：对照专家方法论生成题目+答案（每道题标注难度/考点/题源）
Phase 4  审查：五层审查 + 答案独立验证 → 不通过回炉
Phase 5  渲染：MD 纯净源 → PDF（先导测试 → 全量）→ 校验
Phase 6  交付：零 AI 痕迹，可打印，附答案与解析
Phase 7  经验沉淀：追加经验档案 → 满 N 条蒸馏 → 回流技能
```

## 五、失败模式清单（AI 出题常见错误）

| 失败模式 | 表现 | 对策 |
|---|---|---|
| 知识幻觉 | 答案算错/概念错误 | 搜索优先 + 答案独立验证 |
| 难度失控 | 标"基础"实际超纲 | 难度标注 + 审查校准 |
| 复制原题 | 直接抄真题/教材题 | 三三制 + 改编检查 |
| 表述歧义 | 条件不完整/有多个答案 | 表述严谨审查 |
| 越权决策 | AI 替学生定难度/题量 | 人机决策分离铁律 |
| AI 痕迹 | 交付物带自对话 | 零痕迹检查 + 黑名单扫描 |

---

# Autonomous Proposition Methodology · Complete Version (English)

> Version: V1.0 | 2026-08 | Author: Liang JiZhou

## 1. Core Idea

**Human–AI decision separation**: AI handles "generation and computation"; humans handle "judgment and decision."

Nearly every failure mode of AI paper generation comes from overreach — the AI deciding for the student "what he needs," or deciding for the teacher "what the difficulty should be." The correct division: AI provides high-quality options and suggestions; humans make the final decisions.

## 2. Ten Iron Laws

1. **Proactive diagnosis first**: when a student says "I'm studying X," the AI must proactively judge the need — it may not ask back "what do you want?"
2. **Human–AI decision separation**: AI generates and computes; the student judges and decides.
3. **MD purity**: source files contain only content — zero format-control code (no LaTeX, no HTML, no page breaks, no hard-coded tables).
4. **Fix-sync**: fixing the PDF requires fixing the MD source in sync; the full pipeline re-runs.
5. **Pilot test**: before full-volume rendering of each subject/volume, one chapter must pass a pilot test (5 checks).
6. **Search first**: before generating any knowledge content, search online for the latest textbook material; answering directly from training data is forbidden.
7. **Zero-trace delivery**: no AI self-conversation content may appear in final deliverables.
8. **Verified-path priority**: prefer verified paths; only when none exists, execute the standard flow.
9. **Blocked means report**: if a tool/path/method fails mid-task, stop immediately and report — what was tried, what went wrong, the correct approach — never silently degrade.
10. **Experience distillation**: after every delivered task, an experience entry must be archived (see distillation.md).

## 3. The Five Quality Elements

### 1. Exam-nature positioning
Mock / simulation / past-exam adaptation / unit test / targeted practice — nature determines:
- Difficulty distribution (unit tests lean foundational; simulations track the gaokao)
- Question sources (adapted past exams vs. original)
- Paper structure (question count, points, time)

### 2. Material three-thirds system
Question sources mixed by ratio: textbook adaptations + past-exam variations + original questions.
- **Never copy original questions** — adaptations must change data/scenario/phrasing.
- Textbooks are the foundation (students know them), past exams are the yardstick (closest to the real exam style), originals provide discrimination.

### 3. Difficulty-ratio baseline
Layered by goal, verifiable and adjustable:
- Foundational : intermediate : advanced = 7:2:1 (regular papers)
- Or 6:3:1 (selective/admission-oriented)
- Every question carries an expected-difficulty label, checked during review.

### 4. Five-layer review
After generation, every paper passes five checks:
1. Knowledge correctness (is the answer actually right?)
2. Difficulty calibration (does it match the labeled difficulty?)
3. Rigorous phrasing (no ambiguity, no loopholes)
4. Independent answer verification (re-derived detached from the generation process)
5. Zero AI traces (no self-conversation, no abnormal formatting)

### 5. Independent answer-key verification
Answers must never "prove themselves" — they must be independently re-derived or cross-verified with tools (e.g., calculator / symbolic computation for math).

## 4. Full-Loop SOP (7 phases)

```
Phase 0  Environment self-check: rendering deps/fonts/tools ready (never start before the environment is confirmed)
Phase 1  Needs diagnosis: proactively assess → offer options (what's the goal? remediate / prep / consolidate) → student chooses
Phase 2  Material prep: retrieve textbooks/past exams/syllabi → three-thirds mix → finalize the question-source list
Phase 3  Proposition: generate questions + answers against expert methodology (each labeled with difficulty/topic/source)
Phase 4  Review: five-layer review + independent answer verification → rework if failed
Phase 5  Rendering: pure MD source → PDF (pilot test → full volume) → validate
Phase 6  Delivery: zero AI traces, printable, with answers and explanations
Phase 7  Experience distillation: append experience archive → distill at N entries → backflow into skill
```

## 5. Failure-Mode Checklist (common AI paper-generation errors)

| Failure mode | Symptom | Countermeasure |
|---|---|---|
| Knowledge hallucination | Wrong answer / wrong concept | Search first + independent answer verification |
| Difficulty drift | Labeled "foundational" but actually beyond syllabus | Difficulty labels + review calibration |
| Copied questions | Directly copied past-exam/textbook questions | Three-thirds system + adaptation check |
| Ambiguous phrasing | Incomplete conditions / multiple answers | Rigorous-phrasing review |
| Overreach | AI deciding difficulty/volume for the student | Decision-separation iron law |
| AI traces | Deliverables contain self-conversation | Zero-trace check + blacklist scan |
