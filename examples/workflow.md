# 一次完整出卷的流程示例

> 场景：学生说"我在学导数，帮我出一套巩固卷"

## Phase 0 环境自检
- ✅ 渲染依赖就绪（reportlab/字体）
- ✅ 题库索引可用
- → 开工

## Phase 1 需求诊断
AI 主动给选项（不反问）：
- A. 单元巩固卷（基础 70%）：适合刚学完导数基础
- B. 拔高模拟卷（基础 60%）：适合考前冲刺
- C. 错题专项：学生提供错题清单
→ 学生选 A

## Phase 2 素材准备
- 检索教材导数章节 → 挑 3 道概念题（改编）
- 检索近年真题 → 挑 3 道导数变式（改数据/情境）
- 原创 4 道（不同考点组合）
- 配比：教材3 : 真题3 : 原创4（三三制）

## Phase 3 命题
- 10 题，每题标注：考点/难度（基础/中档/拔高）/题源（改编自/原创）
- 答案 + 解析独立书写

## Phase 4 审查
1. 知识正确性：逐题重算 ✅
2. 难度校准：基础7题/中档2题/拔高1题（7:2:1）✅
3. 表述严谨：无歧义 ✅
4. 答案独立验证：用符号计算复核 ✅
5. 零 AI 痕迹：扫描无自对话 ✅

## Phase 5 渲染
- MD 源 → 先导测试（第1题渲染检查 5 项）✅ → 全量渲染 → PDF 校验

## Phase 6 交付
- 试卷 PDF + 答案 PDF，可打印，无 AI 痕迹

## Phase 7 经验沉淀
- 追加经验 1 条：本次发现"导数图像题渲染时公式间距过大"→ 正确路径记录
- 档案 10/10 → 触发蒸馏 → 方法论 V1.0 → V1.1


## 实证产物

- [sample-paper.md](sample-paper.md)（中文版 / Chinese）
- [sample-paper.en.md](sample-paper.en.md)：English version of the sample paper (for international readers)
：高一物理·力学基础单元测试（脱敏示例卷）——含细目表/五层审查/人机决策分离记录，演示"方法论 → 成品卷"的完整产物形态。

---

# End-to-End Workflow Example (English Version)

> Scenario: a student says "I'm studying derivatives — make me a consolidation paper."

## Phase 0 · Environment self-check
- ✅ Rendering dependencies ready (reportlab/fonts)
- ✅ Question-bank index available
- → Begin

## Phase 1 · Needs diagnosis
The AI proactively offers options (no clarifying-question loops):
- A. Unit consolidation paper (70% foundational): for students who just finished derivative basics
- B. Advanced mock paper (60% foundational): for pre-exam sprint
- C. Error-targeted paper: the student provides an error list
→ Student chooses A

## Phase 2 · Material prep
- Retrieve the textbook derivatives chapter → pick 3 concept questions (adapted)
- Retrieve recent past-exam papers → pick 3 derivative variations (changed data/scenarios)
- 4 original questions (different topic combinations)
- Ratio: textbook 3 : past-exam 3 : original 4 (three-thirds system)

## Phase 3 · Proposition
- 10 questions, each labeled: topic / difficulty (foundational/intermediate/advanced) / source (adapted from / original)
- Answers + explanations written independently

## Phase 4 · Review
1. Knowledge correctness: recompute every question ✅
2. Difficulty calibration: 7 foundational / 2 intermediate / 1 advanced (7:2:1) ✅
3. Rigorous phrasing: no ambiguity ✅
4. Independent answer verification: cross-checked with symbolic computation ✅
5. Zero AI traces: scan finds no self-conversation ✅

## Phase 5 · Rendering
- MD source → pilot test (question 1 rendered, 5 checks) ✅ → full-volume rendering → PDF validation

## Phase 6 · Delivery
- Paper PDF + answer PDF, printable, no AI traces

## Phase 7 · Experience distillation
- Append 1 experience entry: "derivative graph questions render with oversized formula spacing" → correct path recorded
- Archive 10/10 → distillation triggers → methodology V1.0 → V1.1

## Delivered artifacts

- [sample-paper.md](sample-paper.md) (Chinese version)
- [sample-paper.en.md](sample-paper.en.md): English version of the sample paper (for international readers)
: a desensitized Grade-10 physics · mechanics unit test — including the specification table, five-layer review record, and human–AI decision-separation log, demonstrating the complete "methodology → finished paper" artifact.
