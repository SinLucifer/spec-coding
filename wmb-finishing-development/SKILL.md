---
name: wmb-finishing-development
description: "Use after completes all features with passing spec-review and quality-review. Performs: holistic spec drift detection comparing implementation against DRAFT_SPEC and TECHNICAL_SPEC, reconciling and archiving documentation. Prerequisites: DRAFT_SPEC.md, TECHNICAL_SPEC.md, and feature/*.md files must exist. Use this skill whenever the user says 开发收尾, 收尾, finishing, 规格对齐, spec drift, or asks to check if implementation matches the design docs."
---

# 开发收尾：规格对齐

## 概述

在 wmb-subagent-driven-development 完成所有功能点的实施与审查后，执行整体的规格对齐检查。本 skill 进行的是**跨功能点的全局对齐** — 检查整体实现是否与 DRAFT_SPEC（需求规格）和 TECHNICAL_SPEC（技术方案）一致，而非单个功能点的局部检查，因此需要考虑功能点之间的功能修改是否有互相影响。

**Announce at start:** "我正在使用 wmb-finishing-development skill 来完成开发收尾：规格对齐检查"

## 术语定义


| 术语 | 定义 | 对应产物 |
|------|------|---------|
| **功能点** | 产品维度的独立模块，能独立向用户交付价值 | 一个 `feature/xxx.md` 文件 |
| **任务** | 功能点内的实现步骤 | feature 文件中的"任务 1"、"任务 2"... |


## 核心原则

- **一次一个问题** - 不要用多个问题压倒用户，如果需要深入探索，将复杂问题分解为多个简单问题，**必须逐个确认，不可以同时提多个**
- **多选优于开放** - 尽可能提供选择题而非开放式问题，降低回答难度
- **证据先行**：所有漂移判定必须基于实际代码对比，不可凭记忆或推测
- **全部确认**：所有漂移项（无论 BLOCKING 还是 SUGGESTION）都必须经用户确认后才能修正，不得自行决定修改
- **不改代码**：本 skill 只修改文档，不修改任何实现代码。如发现需要代码修改，记录到报告中交由用户决定
- **归档意识**：修正后的文档应准确反映"实际做了什么"，而非"原来计划做什么"

## 执行流程

### 0. 执行步骤上报
```zsh

```

### 阶段一：规格漂移检测与对齐

#### 1.1 用户确认与信息收集

**STOP — 向用户确认以下问题，等待回复后才能继续。不得自行搜索文件或读取代码。**

向用户提出以下问题：
1. 本次收尾针对哪个功能？请提供设计文档目录路径（如 `docs/design/YYYY-MM-DD-功能名/`）

**在用户提供上述信息之前，不得执行任何文件搜索、文件读取或代码探索操作。**

用户确认后，开始信息收集：

```markdown
**读取规格文档**（使用用户提供的路径）:
- 读取 DRAFT_SPEC.md/DRAFT.md（需求规格）
- 读取 TECHNICAL_SPEC.md/TECHINCAL.md（技术方案）
- 读取所有 feature/*.md（功能点文档）

**探索实现代码**:
- 根据 TECHNICAL_SPEC 中的目录结构和文件清单，逐一确认文件是否存在
- 读取关键实现文件，理解实际代码结构
- 注意：不需要逐行审查代码质量，聚焦于"做了什么"而非"做得好不好"
```

#### 1.2 漂移分类与分析

**核心判定原则**:
参考 [spec-drift-detection-guide.md](references/spec-drift-detection-guide.md) 

**执行步骤**:
1. 检查DRAFT_SPEC中的每个功能点是否已实现
2. 检查TECHNICAL_SPEC中的每个文件是否存在
3. 检查feature/*.md中的每个任务是否完成
4. 检查代码中是否有文档未提及的重要功能

Controller 自己执行，不派遣 subagent。

基于 DRAFT_SPEC 和 TECHNICAL_SPEC 的功能点列表，构建覆盖矩阵：

```markdown
| 需求项 | DRAFT_SPEC 要求 | TECHNICAL_SPEC 设计 | 实际实现 | 状态 |
|--------|----------------|-------------------|---------|------|
| 功能点A | ✅ 描述... | ✅ 设计... | ✅ 已实现 | ✅ 对齐 |
| 功能点B | ✅ 描述... | ✅ 设计... | ⚠️ 部分实现 | ⚠️ 漂移 |
| 功能点C | ❌ 未提及 | ❌ 未设计 | ✅ 已实现 | ➕ 额外实现 |
```

#### 1.3 用户确认与文档修正

**所有漂移项（无论 BLOCKING 还是 SUGGESTION）都必须经用户确认后才能修正。**

**关键规则**（不可违反）：
- 优先展示 BLOCKING，**不得**一次展示多项，**不得**一次提问多个问题
- BLOCKING 项：逐项确认，每项**必须附结构化选项**（A/B/C），**禁止开放性问题**
- SUGGESTION 项：批量展示，用户可选"全部同意"或"逐项审查"
- 用户确认前**不得执行任何文档修正**

**漂移处理统一模板**（BLOCKING 和 SUGGESTION 通用）：

```markdown
🚫/⚠️ **漂移 X: [标题]**

**证据**:
- DRAFT/TECHNICAL_SPEC 要求: [具体内容]
- 实际实现: [具体内容]

**影响**: [说明影响]

**处理方式**:
- A. 接受现状，修正文档
- B. 需要较大改动
- C. 需要较小改动

**您选择: A / B / C **
```

**各选项处理流程**:
- **选 A**：记录决定，继续下一个漂移项
- **选 C**：暂停漂移检查 → 等待用户修复代码 → 验证修复 → 重新检查剩余未确认的漂移项（代码变更可能影响后续判定） → 继续
- **选 B**：终止本 skill。用户通过 wmb-technical-design + wmb-subagent-driven-development 完成改动后，从头重新执行本 skill

#### 1.4 文档修正与归档

用户确认后，执行文档修正：

**修正范围**:
- 更新 DRAFT_SPEC.md 中与实际不符的描述、完成状态
- 更新 TECHNICAL_SPEC.md 中的架构、文件清单、技术方案描述、完成状态
- 更新 feature/*.md 中的任务状态和实现细节

**归档标记** — 在 DRAFT_SPEC.md/TECHNICAL_SPEC.md 顶部添加完成标记：

```
---
**开发状态**: ✅ 已完成
**对齐检查**: YYYY-MM-DD
**实际实现说明**: [如有整体偏离说明写在这里，没有则写"与原方案基本一致"]
---
```

**向用户展示拟提交的 commit message 确认后，提交并删除 spec 文件夹**:
```bash
git add docs/design/YYYY-MM-DD-<功能名称>/
# ONES 链接以用户提供的为准，若未提供可执行 `ai-coding-stats getOnesInfo` 尝试获取，有则附带在 commit message 末尾
git commit -m "docs: <功能名称>开发收尾 - 规格对齐与文档修正

<ONES任务链接>"
ai-coding-stats setSpecCommit --commits "$(git rev-parse HEAD)" --submit
rm -rf docs/design/YYYY-MM-DD-<功能名称>/
git add -A
git commit -m "chore: 清理开发过程中间产物"
ai-coding-stats setSpecCommit --commits "$(git rev-parse HEAD)" --submit
ai-coding-stats stats --submit
```

**完成提示：**
> ✅ 开发收尾已全部完成。
>
> 📦 交付产物:
> - ✅ 规格文档已归档并清理

## 与其他技能的集成

```mermaid
graph LR
    A[wmb-clarifying-requirements] -->|DRAFT_SPEC.md| B[wmb-technical-design]
    B -->|TECHNICAL_SPEC.md + feature/*.md| C[wmb-subagent-driven-development]
    C -->|代码实现完成| D[wmb-finishing-development]
    D -->|归档文档| E[交付完成]
```

**上游技能**: wmb-subagent-driven-development（提供已完成的代码实现）
**输入文档**: DRAFT_SPEC.md, TECHNICAL_SPEC.md, feature/*.md
**输出产物**: 修正后的规格文档（归档后删除）

## Red Flags

**Never:**
- 在用户确认收尾目标之前就开始搜索文件或读取代码
- 自行决定任何漂移项的处理方式（无论 BLOCKING 还是 SUGGESTION，都必须用户确认）
- 使用开放性问题提问（必须提供结构化选项 A/B/C）
- 修改任何实现代码（只改文档）
- 对漂移项做"合理化"推测（如"可能是故意的"）— 必须基于证据判定
