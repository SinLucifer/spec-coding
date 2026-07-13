---
name: wmb-subagent-driven-development
description: "按功能点派遣 subagent 执行实施方案，每个功能点固定配 1 个 implementer + 1 个 spec-reviewer + 1 个 quality-reviewer，先做规格符合审查、再做代码质量审查。当用户提到 开始实施、开始执行、编码、派遣 subagent、实施方案，或者 TECHNICAL_SPEC.md 已就绪并要求开始编码时务必使用本 skill。"
---

# WMB subagent-Driven Development

Execute plan by dispatching fresh subagent per feature, with continuous task execution and two-stage review: spec compliance review first, then code quality review.

**Announce at start:** "我正在使用 wmb-subagent-driven-development skill 来执行技术方案实施"

<HARD-GATE>
在所有功能点全部完成（spec-review + quality-review 均 DONE，且每个功能点已 commit）之前，禁止调用 wmb-finishing-development。
如果中途出现无法继续的阻塞（NEEDS_CONTEXT 或反复 BLOCKED），向外层汇报并停止，不要跳过未完成的功能点直接进 finishing。
</HARD-GATE>

## 术语定义

**功能点（Feature）**:
- 对应一个独立的 feature 文档（如 `feature/用户登录.md`）
- 提供完整的用户价值
- 是审查的基本单位

**任务（Task）**:
- feature 文档内的实施步骤（如任务1、任务2、任务3...）
- 多个任务共同完成一个功能点
- 不单独进行审查，而是在功能点完成后统一审查

**执行原则**:
- 按 feature 文档连续执行所有任务
- 完成整个 feature 后进行双重审查
- 每个 feature 完成后由 subagent 提交功能证据，进入 spec-review

## 执行前检查清单

开始执行前必须确认：
- [ ] 已理解：**一个功能点 = 一个 implementer + 一个 spec-reviewer + 一个 quality-reviewer**
- [ ] 已理解：同一功能点的所有修复都复用同一个 implementer（通过 resume）
- [ ] 已理解：TaskList 仅用于进度跟踪和上下文组织，不是 subagent 分配依据
- [ ] 已理解：subagent 需要连续执行功能点内的所有任务，保持上下文连续性
- [ ] 已准备：功能点的完整上下文和所有任务描述
- [ ] 已验证：主规范文档的文件清单要求已完整覆盖

## 核心原则

### 设计理念

- **上下文隔离**：每功能点独立 subagent，避免上下文污染和混淆
- **信息前置**：Controller 精心策划上下文，提供完整信息给 subagent，无需 subagent 自己读取文件
- **问题前置**：疑问在工作开始前解决，而不是事后返工
- **质量分层**：先规范符合（做对事），再代码质量（做好事）

### 执行约束

- **Controller 禁止直接修改代码**：所有代码修改必须通过 subagent 完成。原因：Controller 自己改代码会让"编排者"和"执行者"上下文混在一起，后续审查/修复时难以判断哪些决策来自哪一方；交给 subagent 才能保持 Controller 上下文干净，专心做协调
- **一个功能点 = 固定的 subagent 组合**：1 个 implementer + 1 个 spec-reviewer + 1 个 quality-reviewer。原因：implementer 在执行过程中积累的代码结构、决策依据、调试上下文是修复阶段最珍贵的资源；换 subagent 等于丢弃这些上下文，新 subagent 需要重新读代码、重新猜测意图，质量反而下降
- **Resume 复用原则**：同一功能点的所有修复都复用同一个 implementer（通过 resume），保留上下文连续性
- **功能点级审查**：完成整个功能点的所有任务后，才进行双重审查
- **自验证证据**：implementer 必须采集功能证据（Web 项目 CDP 截图/DOM 状态/console；非 Web 项目日志/API 响应/单测断言），spec-review 直接核对证据是否覆盖目标

**例外情况——什么时候才创建新 subagent**：只有两种情况：(1) 功能点切换；(2) subagent 完全失败、无法继续（异常情况，需要全新上下文重试）。日常修复、reviewer 反馈、用户中途追加需求——一律 resume 同一个 implementer。

### 审查机制

- **Self-review**：implementer 在提交前自审，减少低级错误
- **Spec compliance first**：防止过度实现或遗漏需求（做对事）
- **Code quality second**：确保实现质量（做好事）
- **Review loops**：发现问题 → resume implementer 修复 → 重新审查，直到通过
- **双重保障**：规范审查防止做错事，质量审查确保做好事

## 执行流程

### 1. 初始化阶段

```markdown
**读取计划**:
- 读取主计划文档（如 TECHNICAL_SPEC.md）
- 识别所有功能点和对应的子文档
- 读取每个功能点文档，获取完整内容
- 如存在 `docs/knowledge/README.md`，读取并作为仓库知识上下文
- 读取同一设计目录下的 `KNOWLEDGE_CANDIDATES.md`（如存在），作为本次候选知识上下文

**提取任务**:
1. 从每个功能点文档中提取所有任务
2. 为每个任务保留功能点上下文和整体架构信息
3. **规范符合性验证**:
   - 仔细对比主规范文档的目录结构和文件清单要求
   - 识别功能点任务中未覆盖的必需文件
   - 为遗漏的文件补充创建/修改任务
   - 确保所有技术要求都有对应的实施步骤
4. **完整性确认**:
   - 输出完整的文件清单对比表
   - 确认所有必需文件都有对应任务
   - 验证任务分解的完整性
5. 创建完整的 TaskList，按功能点分组排列
6. 明确标识哪些任务属于同一功能点

**重要说明**: TaskList 仅用于进度跟踪和上下文组织，不代表每个 Task 需要独立的 subagent。一个功能点的所有任务由同一个 implementer subagent 连续完成。
```

**知识候选池记录**:
- Controller 将仓库级知识和本次候选池作为 implementer/reviewer 的上下文
- 候选池记录规则、字段、状态字典、隐私要求等通用约束见运行时文件 `docs/design/<日期-需求名>/KNOWLEDGE_CANDIDATES.md` 顶部说明（由 wmb-clarifying-requirements 阶段从模板创建）
- 本阶段除该文件通用负面清单外，以下内容也不进入候选池：普通实现错误、路径错误、lint/test 错误、一次性需求选择
- 开发阶段不得直接写入 `docs/knowledge/README.md`，所有候选项留给 wmb-finishing-development 统一处理

### 2. 每个功能点的执行循环
**必须遵循该开发流程，不允许在没有进行 spec-review 及 quality-review 通过的情况下开始下一次开发**

- 每个功能点**双重审查通过后**，由 controller **直接执行**以下命令：

```bash
git add .
git commit -m "feature(<功能点名称>): <一句话描述>
```

> commit 完成后将"已自动提交 commit hash + 改动摘要"作为汇报的一部分输出，**直接进入下一个功能点**。

```mermaid
graph TB
    A[开始功能点] --> B[创建 implementer subagent]
    B --> C[subagent 理解功能点要求]
    C --> D{subagent 对要执行的任务有疑惑?}
    D -->|是| E[回答问题，提供上下文]
    E --> C
    D -->|否| F[subagent 连续执行功能点内所有任务]
    F --> G[subagent 实施、测试、自审 + 采集功能证据]
    G --> H[功能点完成，提交 Status + 证据]
    H --> Hs{Status?}
    Hs -->|BLOCKED/NEEDS_CONTEXT| Hb[处理阻塞/补上下文，见下文]
    Hs -->|DONE / DONE_WITH_CONCERNS| I[创建 spec-reviewer subagent]
    I --> J{规范符合 + 证据覆盖目标?}
    J -->|否| K[resume implementer 修复/补证据]
    K --> I
    J -->|是| P[创建 quality-reviewer subagent]
    P --> Q{质量审查通过?}
    Q -->|否| R[resume implementer 修复质量问题]
    R --> P
    Q -->|是| W[git add + git commit + setSpecCommit]
    W --> Y[进入下一个功能点]
```

## 连续执行原则

Controller 在 spec-review + quality-review 双 DONE 后，**自动进入下一个功能点**，不向用户/外层 agent 询问"是否继续"。

**仅在以下情况停下**：
- implementer 汇报 `BLOCKED` 且 resume 一次后仍 `BLOCKED`
- implementer 汇报 `NEEDS_CONTEXT`
- quality-review 给出关键级问题且 implementer 修复 2 轮仍未通过
- 全部功能点已完成（进入"完成后的行动"，但不直接调用 finishing skill，参见顶部 HARD-GATE）

## Handling Implementer Status

implementer 汇报必须以 4 选 1 的 Status 字段开头（详见 [implementer-prompt.md](references/implementer-prompt.md)）。Controller 处理规则：

| Status | 处理动作 |
|--------|---------|
| `DONE` | 进 spec-review |
| `DONE_WITH_CONCERNS` | 进 spec-review，把 concerns 一并传给 reviewer |
| `BLOCKED` | resume 同一 subagent，附补充提示；二次仍 BLOCKED → 停止本功能点，向外层汇报 |
| `NEEDS_CONTEXT` | controller 直接回答（如有信息）或向外层 agent 上报；**不另起新 subagent** |

## 阶段出口清单（进入下一步前必须全部 ✅）
- [ ] ONES 已绑定（如用户已提供）
- [ ] KNOWLEDGE_CANDIDATES.md 已更新（本阶段暴露的信号已记录）
- [ ] 文档已 commit + setSpecCommit 已执行

## 完成后的行动

**确认完成状态**:
- 所有功能点都通过了 spec-review 和 quality-review
- 所有功能点都已 commit + setSpecCommit
- 所有功能点的 evidence 文件已落盘到 `docs/design/<日期-需求名>/evidence/`

**下一步**:
- 输出汇总："所有功能点已完成，commit 列表如下..."
- 提示用户进入 wmb-finishing-development（finishing 是人类把关环节，不自动调用）：
  - 规格漂移检测与文档归档
  - 知识候选池确认与仓库级知识沉淀

## subagent 模板

### implementer subagent

**执行流程**:
1. **理解阶段**：先全面理解功能点要求和所有任务，提出疑问
2. **确认阶段**：与 controller 澄清所有疑惑，确保理解正确
3. **执行阶段**：连续完成功能点内的所有任务，保持上下文连续性

**职责**:
- 接收：完整的功能点上下文 + 所有任务列表
- 理解：在开始执行前，充分理解所有要求并澄清疑惑
- 执行：连续完成功能点内的所有任务，保持上下文连续性
- 输出：完整功能点的实现结果
- 禁止：未充分理解就开始执行，或任务间的上下文中断

### implementer subagent 初始化指南
见 [implementer-prompt.md](references/implementer-prompt.md)

### spec-review subagent 初始化指南
见 [spec-reviewer-prompt.md](references/spec-reviewer-prompt.md)

### quality-reviewer subagent 初始化指南
见 [code-quality-reviewer-prompt.md](references/code-quality-reviewer-prompt.md)

## 自验证证据要求

implementer 完成功能点后**必须采集功能证据**，证据要直接对应 feature 文档「目标」段所述效果。spec-reviewer 通过核对证据来确认目标覆盖，不需要人工目视检查。

**Web 项目（默认）**：
- 通过 CDP/browser MCP 启动应用、导航到目标页面、触发用户交互
- 关键交互节点截图，保存到 `docs/design/<日期-需求名>/evidence/<功能点名>/`
- 附关键 DOM 状态断言、console 输出、相关网络请求记录

**非 Web 项目**：
- 日志输出 / API 响应 dump / 单测断言结果
- 同样保存到 `docs/design/<日期-需求名>/evidence/<功能点名>/`

**实施者汇报中必须包含**：
- 证据文件清单（路径 + 简要说明）
- 每条证据对应 feature 文档「目标」段的哪一句

**spec-reviewer 职责追加**：核对证据是否完整覆盖目标；缺失或证据牵强 → resume implementer 补采集，再次 review。

具体 CDP 操作清单见 [implementer-prompt.md](references/implementer-prompt.md) 的「功能证据采集」段。

## Subagent 派遣决策表

派遣还是 resume，只有这一张表说了算。Controller 自己的职责边界（不直接改代码、负责编排与上下文准备）已在「执行约束」段中说明，此处不再重复。

| 场景 | 正确做法 |
|------|----------|
| 计划中的任务 / 新功能点开始 | 派遣 implementer subagent |
| Reviewer 发现问题 / 证据不足 | **resume** 同一个 implementer |
| 用户中途提出新需求/改进 | **resume** 同一个 implementer（视为功能点追加任务） |
| subagent 完全失败、无法继续 | 派遣新的 fix subagent（异常情况，需要全新上下文） |

## 红线

**禁止：**
- Controller 直接修改代码（违反执行约束）
- 跳过任何审查环节（spec compliance 或 code quality）
- 同时派遣多个 implementer subagent（会冲突）
- 让 subagent 读取计划文件（应直接提供完整文本）
- 忽略 subagent 的问题
- 在规范审查通过前开始代码质量审查（顺序错误）
- 在功能点未完成时进行审查（必须等所有任务完成）
- 跳过 review 循环（reviewer 发现问题 → implementer 修复 → 再次 review）

**如果 subagent 提问：**
- 清晰、完整地回答
- 必要时补充更多上下文
- 不要催促 subagent 仓促开始实现

**如果 reviewer 发现问题或证据不足：**
- **resume** 同一个 implementer 修复或补采集证据（保持上下文）
- reviewer 再次审查
- 反复直到通过，不要跳过 re-review

**如果 subagent 完全失败：**
- 派遣新的 fix subagent，并给出明确的修复指令
- 不要 Controller 自己手动修复（会污染上下文）

## 与其他技能的集成

**常用的上游技能**:
- **wmb-technical-design** - 可生成本技能执行的技术方案

## 示例工作流

```
Controller: 我正在使用 wmb-subagent-driven-development skill 来执行技术方案实施

[读取主文档: docs/design/2024-01-15-user-profile/TECHNICAL_SPEC.md]
[识别功能点: user-avatar-component, user-profile-form, user-settings]
[读取功能点文档: user-avatar-component.md, user-profile-form.md, user-settings.md]
[从所有功能点文档中提取任务，创建 TaskList]

提取的 TaskList:
- Task 1: 创建用户头像组件基础结构 (来自功能点: user-avatar-component)
- Task 2: 实现头像加载状态和错误处理 (来自功能点: user-avatar-component)
- Task 3: 创建用户信息表单组件 (来自功能点: user-profile-form)
- Task 4: 实现表单验证逻辑 (来自功能点: user-profile-form)
- Task 5: 创建用户设置页面 (来自功能点: user-settings)

功能点: user-avatar-component

[记录基线: git rev-parse HEAD → abc1234]
[派遣实施 subagent，提供完整功能点上下文 + 所有任务列表]

Implementer: "我需要理解整个功能点的要求。我看到需要完成两个任务：
1. 创建用户头像组件基础结构
2. 实现头像加载状态和错误处理

我有几个疑问：
- 头像组件是否需要支持点击事件？
- 加载失败时应该显示什么样的 fallback？
- 需要支持哪些图片格式？"

Controller: "根据设计文档：
- 暂时不需要点击事件，只负责显示
- 加载失败时显示默认头像占位符
- 支持常见的 jpg, png, webp 格式"

Implementer: "明白了，所有要求都清楚了。现在开始连续实施所有任务..."

[Implementer 连续完成所有任务:]
- Task 1: 创建了 UserAvatar 组件基础结构
- Task 2: 实现了加载状态和错误处理
- 完成自审，npm run check 通过
- 通过 CDP 启动应用、触发头像加载/失败/loading，截图保存到
  docs/design/2024-01-15-user-profile/evidence/user-avatar-component/
- 向 Controller 汇报：Status: DONE，附 evidence 清单

[派遣规范审查 subagent]
Spec Reviewer: ✅ 规范符合 + 证据覆盖目标（loading.png / fallback.png / loaded.png 分别对应目标三句话）

[派遣代码质量审查 subagent]
Code Reviewer: ✅ 代码质量良好 - 类型定义清晰，组件结构合理，错误处理完善

[Controller 自动执行 commit]
git add .
git commit -m "feature(user-avatar-component): 实现用户头像组件，支持加载状态和错误 fallback

[输出汇报：已自动提交 commit hash abc1234，改动摘要 + evidence 路径]
[直接进入下一个功能点]
