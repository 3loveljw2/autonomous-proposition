# 自主命题方法论 · Autonomous Proposition

[![Docs Check](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml/badge.svg)](https://github.com/3loveljw2/autonomous-proposition/actions/workflows/docs-check.yml)

一套让 AI 独立完成出卷的流程规范：需求诊断、素材检索、命题、多层审查、渲染检查、交付、经验蒸馏。

## 解决什么问题

- 直接让 AI 出卷：不查教材、不查考纲、难度全平；答案由出题的同一次推理给出，等于自己证明自己。
- 渲染出的成品可能与源文件不一致（答案泄漏进题本、化学式在换行处断裂、缺字形），检查只做在源文件上查不出来。
- 每次出卷的经验不沉淀，下一份卷子重复同样的错。

## 原理

**核心规则：人机决策分离。**

| 谁 | 负责 |
|---|---|
| AI | 生成、计算、检索、渲染、经验沉淀 |
| 人 | 判断、决策、难度选择、方案确认 |

AI 返回选项与代价，不替人做决定。

**命题质量五要素**

1. 考试性质定位：模拟卷 / 仿真卷 / 真题改编 / 单元测——性质决定难度与题源。
2. 素材三三制：教材改编 + 真题变式 + 原创，不复制原题。
3. 难度比例基准：基础 / 中档 / 拔高按目标分层（如 7:2:1），可验证。
4. 多层审查：知识正确性、难度校准、表述严谨、答案独立验证、零 AI 痕迹。
5. 答案键独立验证：答案不由出题过程确认，单独重推。

**全流程**

```
Phase 0  环境自检   —— 渲染依赖 / 字体 / 工具就绪
Phase 1  需求诊断   —— 判断学情，给出选项
Phase 2  素材准备   —— 教材 / 真题 / 考纲检索（检索优先，不用训练数据硬编）
Phase 3  命题       —— 按规范生成题目 + 答案
Phase 4  审查       —— 多层审查 + 答案独立验证
Phase 5  渲染       —— 纯净 MD 源 → PDF / Word，先导测试通过再全量
Phase 6  交付       —— 可打印，无 AI 自对话痕迹
Phase 7  经验沉淀   —— 追一条经验 → 满 N 条蒸馏 → 回流技能
```

**经验蒸馏**

```
每次任务 → 记录一条经验（问题 / 正确路径 / 错误路径）
    ↓ 满 N 条
蒸馏 → 提炼共性 → 合并进方法论 → 技能版本 +1 → 下一次直接用
```

经验只追加不覆盖；旧版本归档，新版本生效。

**零痕迹交付**：成品与源文件不出现 AI 自对话内容；源文件不含硬编码格式；改渲染必须同步改源文件并重跑全流程。

## 目录

```
autonomous-proposition/
├── README.md              # 本文件
├── methodology.md         # 方法论完整版
├── distillation.md        # 经验蒸馏机制
├── examples/
│   └── workflow.md        # 一次完整出卷的流程示例
└── LICENSE                # MITNC-1.0
```

---

## English

A process specification for AI-generated exam papers: needs diagnosis, material retrieval, proposition, multi-layer review, rendering checks, delivery, and experience distillation.

**Core rule — human–AI decision separation**: AI generates, computes, retrieves, renders and records; the human judges, decides, sets difficulty and confirms plans.

**Five quality elements**: exam-nature positioning (mock / simulation / adapted past paper / unit test); material three-thirds (textbook-adapted + past-exam variations + original, never copied verbatim); a verifiable difficulty ratio (e.g. 7:2:1); multi-layer review (correctness, difficulty calibration, phrasing, independent answer verification, zero AI traces); answer keys re-derived independently of the generation pass.

**Loop**: Phase 0 environment check → 1 needs diagnosis → 2 material retrieval (search first, never hard-code from training data) → 3 generation → 4 review + independent answer verification → 5 render (pure Markdown source → PDF, pilot test before full run) → 6 delivery → 7 experience log; at N entries, distill into the skill and increment its version.

Docs: [methodology.md](methodology.md) · [distillation.md](distillation.md) · [examples/workflow.md](examples/workflow.md)

## License

[MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC.

**License note (changed 2026-12-22):** MITNC-1.0 is a source-available MIT-style license that excludes Anthropic, PBC and its affiliates; it is **not** OSI-approved open source (GitHub lists it as "Other"). Commits, tags and releases published before 2026-12-22 remain under their original license.
