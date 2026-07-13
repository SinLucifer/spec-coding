---
name: wmb-finishing-development
description: "在所有功能点完成且通过 spec-review 与 quality-review 后使用，执行：对照 DRAFT_SPEC 与 TECHNICAL_SPEC 进行整体规格漂移检测、调和并归档文档、把确认后的候选知识合并到仓库知识库。前置条件：DRAFT_SPEC.md、TECHNICAL_SPEC.md、feature/*.md 文件均已存在。当用户提到 开发收尾、收尾、规格对齐、规格漂移，或要求检查实现是否与设计文档一致时务必使用本 skill。"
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

- **证据先行**：所有判定（漂移检测、知识强弱信号）都基于实际代码或候选池条目，不凭记忆或推测
- **全部确认**：漂移修正、知识沉淀都必须经用户/开发者确认，不得自行决定
- **不改代码**：本 skill 只修改文档，发现需要代码修改时记录到报告中交由用户决定
- **归档意识**：修正后的文档应准确反映"实际做了什么"，而非"原来计划做什么"

## 执行流程

### 阶段一：规格漂移检测与对齐

#### 1.1 定位设计目录与信息收集

**自动定位**：列出 `docs/design/` 下所有子目录，从中筛选「DRAFT_SPEC.md/DRAFT.md 顶部没有 `**开发状态**: ✅ 已完成` 标记」的目录。

按定位结果分支：
- **唯一命中** → 直接进入信息收集，并向用户告知「本次收尾针对：`docs/design/YYYY-MM-DD-xxx/`，如不正确请指出」
- **多个候选** → 向用户列出候选目录（含目录名和 DRAFT_SPEC 顶部摘要），请其选择
- **0 个候选** → 报告「`docs/design/` 下没有未归档的设计目录，请确认是否完整执行过 subagent-dev，或显式指定要返工归档的路径」并停下

用户也可以在调用本 skill 时直接提供路径，跳过自动定位。

**定位完成后，先做一次 feature 完成度核对**：

列出目标目录下所有 `feature/*.md`，对照 `git log --oneline` 找每个 feature 是否有对应的 `feature(<功能点名>): ...` commit。

- **全部命中** → 直接进入信息收集
- **存在未命中** → 列出未命中的 feature 文件名给用户，并问：「这些 feature 没有找到对应的实施 commit，可能是 subagent-dev 未完成。继续 finishing（接受现状），还是先回 subagent-dev 补完？」按用户回复继续或停止

核对通过后，开始信息收集：

```markdown
**读取规格文档**（使用用户提供的路径）:
- 读取 DRAFT_SPEC.md/DRAFT.md（需求规格）
- 读取 TECHNICAL_SPEC.md/TECHINCAL.md（技术方案）
- 读取所有 feature/*.md（功能点文档）
- 读取 KNOWLEDGE_CANDIDATES.md（如存在）
- 读取 docs/knowledge/README.md（如存在）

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

### 阶段二：知识候选池确认与沉淀

每个需求收尾都必须做一次"是否沉淀"的判断，不因为信号少而整段跳过。判断的产物可能是写入仓库知识库、可能是进入跨需求累积池、也可能是显式标记不沉淀。

累积池 `docs/knowledge/.candidates/pool.md` 是**单一扁平文件**，跨需求累积单次出现的弱信号。文件不存在时**必须使用** `cp` 命令从 [pool_template.md](assets/pool_template.md) 复制创建（先 `mkdir -p docs/knowledge/.candidates/`），不要手写。模板顶部包含字段定义、ID 规则、写入/删除时机等通用约束，**所有维护行为以模板说明为准**，本 SKILL.md 不再重复。该文件是仓库内部缓冲，不参与外部交付。

#### 2.1 候选信号收集

读取并合并三方信号，形成统一的待处理清单：

- 本次 `KNOWLEDGE_CANDIDATES.md` 中"待收尾确认"的条目
- 累积池 `docs/knowledge/.candidates/pool.md` 中的历史弱信号
- 仓库现有知识 `docs/knowledge/README.md`，用于判断重复或冲突

对每条本次候选与 pool.md 做语义比对，命中已有条目的标记为"累积池命中"。本步骤只读不问。

#### 2.2 三分法过滤与强弱信号分流

对汇总后的候选逐条分类：

- **可复用未知**：项目/团队已有稳定答案，但 AI 本次不知道、误判、遗漏或被纠正，且未来同类需求可复用
- **待决策项**：当前没有稳定答案，需要本次需求、产品、业务或开发者做选择 → 不沉淀
- **过程噪声**：普通实现错误、路径错误、lint/test 错误、一次性上下文问题 → 不沉淀

`可复用未知` 内部再按信号强度分流。强信号需满足下面任一条件：

- **重复观察**：本次或跨需求累计被观察 ≥2 次（含 pool.md 命中）
- **普适规则**：单次出现，但内容明显是跨需求可复用的稳定规则。判断要点：
  - ✅ 普适：接口/字段命名约束、跨页面一致的产品默认行为、组件库选型边界、数据结构通用约束、隐私/合规硬性要求
  - ❌ 不普适：具体技术选型理由、单页面交互、与本次需求强绑定的字段定义、个别场景的妥协

不满足以上任一条件的归为弱信号：本次首次出现、pool.md 未命中且不具普适性 → 不进入本次草案，2.4 写入 pool.md 等下次同类信号触发升级。

判断有犹豫时记为弱信号；草案审查阶段如开发者主动指出，再升级也不迟。

过滤结束后，若强信号集合为空，跳过 2.3 草案审查直接进入 2.4，仅做候选池/累积池回写并向用户展示"本次无可沉淀知识，X 条弱信号已并入累积池"。

#### 2.3 知识草案生成与审查

强信号集合非空时，按 [knowledge-draft-template.md](references/knowledge-draft-template.md) 生成 `docs/knowledge/README.md` 的完整改写草案，以整体 diff 形式展示给开发者审查（替代逐条 A/B/C 阻塞确认）。

草案展示模板和硬约束见 [knowledge-draft-template.md](references/knowledge-draft-template.md)。

#### 2.4 写入与累积池更新

开发者审过草案（或确认无强信号）后：

1. 应用反馈生成最终版本，写入 `docs/knowledge/README.md`（文件不存在则先 `# 仓库知识库` 起一行）
   - 固定层级：`##` 是模块、页面或业务域（如 growth_list、袋鼠管家、AI自入驻、财务对账），可酌情加 `###` 子分组
   - 分组名称优先使用开发者已确认的命名；无法判断时用最小可理解范围，不为补齐分组额外打断用户
2. 弱信号写入/更新 `pool.md`：按 [pool_template.md](assets/pool_template.md) 顶部"维护规则"执行（未命中新增、命中 +1、已沉淀删行）。文件不存在时先用 `cp` 从模板创建。
3. 回写本次 `KNOWLEDGE_CANDIDATES.md` 的"收尾确认记录"

候选池是原始信号层，pool.md 是跨需求弱信号缓冲层，README.md 是长期规则层。收尾后本次候选池状态只允许是：已沉淀、不沉淀、已合并、已转弱信号（写入 pool.md）。

### 阶段三：归档与提交

**第一段提交（归档 SPEC 修正与知识沉淀）—— 直接执行**：

```bash
git add docs/design/YYYY-MM-DD-<功能名称>/
# 如本次写入了仓库级知识，再执行：
[ -f docs/knowledge/README.md ] && git add docs/knowledge/README.md
# 如本次更新了累积池（弱信号写入或弱信号升级删除），再执行：
[ -f docs/knowledge/.candidates/pool.md ] && git add docs/knowledge/.candidates/pool.md
git commit -m "docs: <功能名称>开发收尾 - 规格对齐与文档修正
```

**清理 spec 目录前的 typed confirmation**（不可逆操作闸）：

向用户展示：
> 即将删除 `docs/design/YYYY-MM-DD-<功能名称>/`（已 commit 归档，可通过 `git log` 与 `git checkout <hash> -- docs/design/...` 恢复）。
> 请输入 `confirm-delete` 确认执行。

等用户回复 `confirm-delete` 之后，才执行第二段：

```bash
rm -rf docs/design/YYYY-MM-DD-<功能名称>/
git add docs/design/
git commit -m "chore: 清理开发过程中间产物"
```

如果用户回复非 `confirm-delete`（含空回复、其他文本、或要求保留），停在此处，向用户说明「目录未删除，已 commit 归档；如需后续清理，再次运行本 skill 或手动 `rm -rf` 即可」。

**完成提示**（按本次走的路径选择一种）：

本次有强信号沉淀：
> ✅ 开发收尾已全部完成。
>
> 📦 交付产物:
> - ✅ 规格文档已归档并清理
> - ✅ 知识候选池已按确认项处理（沉淀 X / 不沉淀 Y / 转弱信号 Z）

本次仅弱信号、无沉淀：
> ✅ 开发收尾已全部完成。
>
> 📦 交付产物:
> - ✅ 规格文档已归档并清理
> - ⏸️ 本次无强信号，X 条弱信号已写入 `docs/knowledge/.candidates/pool.md`，等下次同类信号触发升级

## 与其他技能的集成

```mermaid
graph LR
    A[wmb-clarifying-requirements] -->|DRAFT_SPEC.md| B[wmb-technical-design]
    B -->|TECHNICAL_SPEC.md + feature/*.md| C[wmb-subagent-driven-development]
    C -->|代码实现完成| D[wmb-finishing-development]
    D -->|归档文档| E[交付完成]
    D -->|确认后的知识增量| F[仓库级知识库]
```

**上游技能**: wmb-subagent-driven-development（提供已完成的代码实现）
**输入文档**: DRAFT_SPEC.md, TECHNICAL_SPEC.md, feature/*.md
**输出产物**: 修正后的规格文档（归档后删除）、按确认项更新的仓库级知识库

## 红线

**禁止：**
- 自动定位出多个候选目录或 0 个候选时仍强行继续（必须停下来让用户选择或排查）
- 自行决定任何漂移项的处理方式（无论 BLOCKING 还是 SUGGESTION，都必须用户确认）
- 使用开放性问题提问（必须提供结构化选项 A/B/C）
- 修改任何实现代码（只改文档）
- 对漂移项做"合理化"推测（如"可能是故意的"）— 必须基于证据判定
- 未经用户审过草案就把候选知识写入仓库级知识库
- 阶段二默认走草案整体审查；逐条 A/B/C 阻塞仅在开发者明确要求时使用
- 在 2.1 候选信号收集和 2.2 三分法过滤阶段向开发者提问（这两步只读不问，问题留到 2.3 草案的冲突项里）
- 把累积池 `pool.md` 直接当作知识写入 README.md（它只是跨需求弱信号缓冲，必须经过强信号判定和草案审查）
- 因为本次候选少就整段跳过阶段二（每个需求收尾都必须做沉淀判断，结果可能是"无强信号、写入弱信号池"，但不是 skip）
