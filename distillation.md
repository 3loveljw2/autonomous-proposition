# 经验蒸馏机制详解

> 让"出卷技能"越用越强——这是本体系区别于一次性工具的核心机制。

## 一、为什么需要蒸馏

AI 出卷的每次任务都会遇到新问题（某个题型渲染出错、某科难度校准偏差、某个工具路径失效）。如果这些经验散落，下次还会踩同样的坑；如果全部堆在一起，会越来越乱。

**蒸馏 = 把零散经验提炼成可复用的方法论，回流到技能本身。**

## 二、闭环流程

```
每次任务完成
    │
    ├─ ① 写经验档案（追加一条）：
    │     【问题】遇到了什么
    │     【正确路径】怎么解决的
    │     【错误路径】踩了什么坑（成对记录）
    │
    ▼
经验档案积累（每任务 1 条）
    │
    ├─ ② 满 N 条触发蒸馏（如 10 条）：
    │     读全部档案 → 提炼共性规律 → 分类
    │     （操作类→进SOP / 质量类→进审查清单 / 工具类→进环境文档）
    │
    ▼
蒸馏产物
    │
    ├─ ③ 合并进方法论：技能版本 +1（V1.0 → V1.1）
    │     完整版进技能库 + 版本号，旧版归档
    │
    ▼
技能更新
    │
    └─ ④ 下次任务直接用蒸馏后的版本 → 新的经验继续累积
```

## 三、三条原则

1. **只追加不覆盖**：经验档案是流水账，只增加，不删旧记录（历史可回溯）
2. **正确/错误成对记录**：光记"怎么做对"不够，还要记"怎么做错"——错误路径是防再犯的关键
3. **产物分流**：蒸馏出的经验按性质进不同地方（操作类→SOP、质量类→审查标准、工具类→环境文档），不堆在一个文件

## 四、效果

- 技能每蒸馏一轮，就"变强"一档：审查更严、踩坑更少、交付更快
- 10 轮蒸馏后，技能积累的是**真实踩坑经验**而非理论——这是最大的护城河

## 五、与开源的关系

本仓库开源的"蒸馏机制"是框架——任何人用它，都能让**自己的**出卷系统越用越强，而不需要复制任何人的私有经验数据。

---

# Experience Distillation Mechanism, in Detail (English Version)

> Make the "paper-generation skill" stronger with every use — the core mechanism distinguishing this system from a one-shot tool.

## 1. Why distillation is needed

Every AI paper-generation task encounters new problems (a question type renders wrong, a subject's difficulty calibration is off, a tool path fails). If these experiences scatter, the same pits get stepped in next time; if they're all piled together, things get messier and messier.

**Distillation = refining scattered experiences into reusable methodology, flowing back into the skill itself.**

## 2. The closed loop

```
Task completed
    │
    ├─ ① Write an experience entry (append one):
    │     [Problem] what was encountered
    │     [Correct path] how it was solved
    │     [Wrong path] what pit was stepped in (recorded as a pair)
    │
    ▼
Experience archive grows (1 entry per task)
    │
    ├─ ② At N entries, distillation triggers (e.g., 10):
    │     read all entries → extract common patterns → classify
    │     (operational → into SOP / quality → into review checklist / tooling → into environment docs)
    │
    ▼
Distillation products
    │
    ├─ ③ Merge into the methodology: skill version +1 (V1.0 → V1.1)
    │     full version goes into the skill library + version number; old version archived
    │
    ▼
Skill updated
    │
    └─ ④ The next task uses the distilled version → new experiences keep accumulating
```

## 3. Three principles

1. **Append-only**: the experience archive is a running log — add, never delete (history stays reviewable).
2. **Correct/wrong paths recorded as pairs**: recording only "how to do it right" isn't enough — you must also record "how it was done wrong"; the wrong path is the key to preventing repeats.
3. **Products routed by nature**: distilled experience goes to different homes by nature (operational → SOP, quality → review standards, tooling → environment docs) instead of piling into one file.

## 4. Effect

- Each distillation round, the skill gets a notch "stronger": stricter review, fewer pits, faster delivery.
- After 10 rounds of distillation, what the skill has accumulated is **real pit-stepping experience**, not theory — that's the deepest moat.

## 5. Relationship to open source

What this repository open-sources is the distillation *framework* — anyone using it can make their *own* paper-generation system stronger with use, without copying anyone's private experience data.
