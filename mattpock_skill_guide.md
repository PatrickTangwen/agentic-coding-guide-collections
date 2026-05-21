# Matt Pocock Skills 完整软件开发流程使用指南

> 适用场景：你想用 `mattpocock/skills` 这一组 Claude Code / agent skills，从需求澄清、PRD、任务拆分、TDD 开发到架构复盘，完成一套相对完整的软件开发流程。

仓库地址：<https://github.com/mattpocock/skills>

---

## 0. Skill 名称对应关系

你提到的几个 skill，在当前仓库里名称大致对应如下：

| 你提到的名称 | 当前仓库中对应的 skill | 作用 |
|---|---|---|
| `grill-with-doc` | `/grill-with-docs` | 追问需求、澄清上下文、沉淀项目文档 |
| `write-a-prd` | `/to-prd` | 把讨论内容整理成 PRD |
| `prd-to-issues` | `/to-issues` | 把 PRD 拆成可执行 issues |
| `tdd` | `/tdd` | 按 TDD 流程实现具体 issue |
| `improve-my-codebase` | `/improve-codebase-architecture` | 阶段性检查和改进代码库架构 |

---

## 1. 总体使用顺序

推荐完整流程如下：

```text
0. /setup-matt-pocock-skills
   ↓
1. /grill-with-docs
   ↓
2. /to-prd
   ↓
3. /to-issues
   ↓
4. /tdd
   ↓
5. /improve-codebase-architecture
   ↺ 必要时回到 /grill-with-docs 或 /to-issues
```

一句话概括：

```text
先问清楚 → 再写 PRD → 再拆 issue → 再 TDD 实现 → 再架构复盘
```

---

## 2. `/setup-matt-pocock-skills`：初始化项目配置

### 什么时候用

在一个新 repo 中第一次使用这套 skills 前，建议先跑一次。

### 它是干嘛的

它负责初始化当前项目使用 skills 所需的配置，例如：

- PRD 应该写到哪里；
- issues 应该创建到哪里；
- 使用 GitHub、Linear，还是本地文件；
- `CONTEXT.md` / ADR 文档放在哪里；
- 哪些 label 代表 `ready-for-agent` 等状态。

### 推荐用法

```text
/setup-matt-pocock-skills
```

### 关键意义

这一步不是直接做功能，而是让后续 skills 知道当前项目的工程工作流、文档位置和 issue 管理方式。

---

## 3. `/grill-with-docs`：需求澄清与项目上下文沉淀

### 什么时候用

当你只有一个模糊想法，或者准备新增/修改一个功能时，先用这个。

例如：

```text
/grill-with-docs
我想给现有项目加一个用户邀请功能，支持邮箱邀请、过期时间、重复邀请处理。
```

### 它是干嘛的

它会持续追问你的需求，直到需求边界、异常情况、术语、业务规则和实现约束比较清楚。

它通常会做这些事：

- 阅读项目里的 `CONTEXT.md`；
- 阅读已有 ADR；
- 检查你说的需求和现有代码是否冲突；
- 追问模糊点；
- 更新项目领域语言；
- 必要时补充架构决策记录。

### 它的产出

通常不是代码，而是：

- 更明确的需求；
- 更清楚的功能边界；
- 已确认的领域术语；
- 对 `CONTEXT.md` 的补充；
- 必要的 ADR；
- 后续 PRD 的输入材料。

### 关键意义

避免 agent 一上来就写代码，结果理解错需求、边界或项目上下文。

---

## 4. `/to-prd`：把讨论内容整理成 PRD

### 什么时候用

当 `/grill-with-docs` 已经把需求问得比较清楚后，用它把讨论内容固化成 PRD。

### 推荐用法

```text
/to-prd
基于刚才 grill 出来的结论，写成一个 PRD。
```

或者直接：

```text
/to-prd
```

### 它是干嘛的

它会基于当前对话、代码库、项目文档和已有决策，把需求整理成产品/工程规格。

PRD 通常会包括：

- Problem Statement；
- Goal / Non-goal；
- User Stories；
- Proposed Solution；
- Implementation Decisions；
- Testing Decisions；
- Out of Scope；
- Open Questions。

### 它的产出

- 一份 PRD；
- 可能是 GitHub issue、Linear issue 或本地 markdown 文档；
- 后续 `/to-issues` 的输入。

### 关键意义

把“我们聊明白了什么”变成“可以执行和验收的规格”。

---

## 5. `/to-issues`：把 PRD 拆成可执行任务

### 什么时候用

当 PRD 已经比较完整后，用它把 PRD 拆成多个 issue。

### 推荐用法

```text
/to-issues
把这个 PRD 拆成可以交给 agent 实现的 GitHub issues。
```

### 它是干嘛的

它会把 PRD 拆成多个 vertical slice，也就是“薄而完整的端到端切片”。

不要拆成这种横向任务：

```text
- 先建数据库
- 再写 API
- 再写 UI
- 再写测试
```

更推荐拆成这种纵向任务：

```text
- 用户可以创建邀请
- 用户可以查看邀请状态
- 用户可以撤销邀请
- 过期邀请不能再被接受
```

每个 issue 应该尽量：

- 能独立开发；
- 能独立测试；
- 能独立验收；
- 有清楚的 acceptance criteria；
- 标明依赖关系；
- 标明是否需要人工确认。

### 它的产出

多个 implementation issues，每个 issue 通常包括：

- 要实现什么；
- 验收标准；
- 依赖关系；
- 测试要求；
- 是否适合 agent 自动完成；
- 是否需要人工介入。

### 关键意义

把一个大需求拆成 agent 能逐个完成的小任务，降低失控风险。

---

## 6. `/tdd`：按 issue 进行测试驱动开发

### 什么时候用

当你已经有一个明确 issue，要开始实际写代码时，用 `/tdd`。

### 推荐用法

```text
/tdd
实现 issue #12。严格按 red-green-refactor，先确认 public interface 和要测试的核心行为。
```

### 它是干嘛的

它会按照 TDD 的节奏推进开发：

```text
1. 确认要改的 public interface
2. 确认要测试的核心行为
3. 先写一个失败测试
4. 写最小实现让测试通过
5. 再写下一个失败测试
6. 再写实现
7. 所有行为覆盖后再 refactor
```

### 它的重点

它更关注 public behavior，而不是测试私有实现细节。

例如，不应该优先测试：

```text
- 某个内部 helper 是否被调用
- 某个私有函数内部怎么写
```

而应该测试：

```text
- 用户输入什么；
- 系统应该返回什么；
- 错误情况如何处理；
- 状态是否正确变化；
- 外部行为是否符合 PRD。
```

### 它的产出

- 测试用例；
- 最小可运行实现；
- 通过测试的功能代码；
- 必要的重构。

### 关键意义

让 agent 每一步都有验证反馈，而不是一次性生成大量不可控代码。

---

## 7. `/improve-codebase-architecture`：阶段性架构复盘

### 什么时候用

不是每个 issue 都要用。通常在以下情况使用：

- 完成了一批 issues；
- 代码开始变乱；
- 模块边界变模糊；
- 测试开始难写；
- 出现大量重复逻辑；
- agent 写出来的代码能跑，但结构不好；
- 准备进入下一阶段开发前。

### 推荐用法

```text
/improve-codebase-architecture
检查最近新增的邀请功能相关代码，看看有没有架构变差、模块过浅、测试边界不清楚的问题。
```

### 它是干嘛的

它会检查代码库架构，例如：

- 是否存在 shallow modules；
- 模块边界是否清楚；
- 是否有不必要的耦合；
- 领域概念是否分散；
- 测试是否依赖过多实现细节；
- 哪些模块可以 deepen；
- 哪些接口可以稳定下来；
- 哪些实现细节应该被封装。

### 它的产出

通常是一份 architecture review，包括：

- 当前问题；
- 影响范围；
- 推荐优先级；
- before / after 结构；
- 哪些地方值得重构；
- 哪些地方不建议现在动。

### 关键意义

防止 agent 快速堆代码，把项目逐渐变成难维护的结构。

---

## 8. 推荐的真实工作流

假设你要在已有项目里做一个新功能，例如“用户邀请系统”，可以这样走。

### 第一步：澄清需求

```text
/grill-with-docs
我想加一个用户邀请系统。管理员可以通过邮箱邀请用户，邀请链接有过期时间，用户接受邀请后加入组织。
```

目标：

```text
把需求、边界、异常情况问清楚。
```

---

### 第二步：生成 PRD

```text
/to-prd
基于刚才讨论的用户邀请系统，写成 PRD。
```

目标：

```text
把讨论内容固化成产品/工程规格。
```

---

### 第三步：拆成 issues

```text
/to-issues
把这个 PRD 拆成适合 agent 实现的 vertical slice issues。
```

目标：

```text
把大功能拆成多个小任务。
```

可能拆成：

```text
Issue 1：管理员可以创建邀请
Issue 2：用户可以通过邀请链接加入组织
Issue 3：过期邀请不能被接受
Issue 4：管理员可以撤销邀请
Issue 5：邀请列表可以显示状态
```

---

### 第四步：逐个 issue TDD 实现

```text
/tdd
实现 issue #1。先写测试，再写最小实现。
```

然后继续：

```text
/tdd
实现 issue #2。沿用已有测试风格，继续 red-green-refactor。
```

目标：

```text
每个 issue 都通过测试驱动实现。
```

---

### 第五步：架构复盘

```text
/improve-codebase-architecture
检查邀请系统相关代码的模块边界、测试边界和重复逻辑。
```

目标：

```text
在功能完成后整理结构，避免技术债堆积。
```

---

## 9. 每个 skill 的使用位置总结

| 阶段 | 使用 skill | 主要目标 | 是否写代码 |
|---|---|---|---|
| 初始化 | `/setup-matt-pocock-skills` | 配置当前 repo 的工作流 | 否 |
| 需求澄清 | `/grill-with-docs` | 把需求问清楚，更新项目上下文 | 否 |
| 规格沉淀 | `/to-prd` | 生成 PRD | 否 |
| 任务拆分 | `/to-issues` | 拆成可执行 issues | 否 |
| 实现 | `/tdd` | 按测试驱动实现 issue | 是 |
| 架构复盘 | `/improve-codebase-architecture` | 检查和改进代码结构 | 可能会改 |

---

## 10. 最推荐的使用原则

### 原则一：不要跳过 `/grill-with-docs`

如果需求不清楚，后面 PRD、issues、代码都会偏。

### 原则二：不要让 `/tdd` 一次实现整个 PRD

更好的方式是：

```text
一个 issue → 一轮 /tdd
```

而不是：

```text
整个 PRD → 一轮 /tdd
```

### 原则三：issues 要按 vertical slice 拆

每个 issue 最好都是一个可验证的用户行为，而不是纯技术层任务。

### 原则四：架构复盘要阶段性做

不要等项目彻底乱了再重构。比较合适的节奏是：

```text
完成 3-5 个 issues 后，跑一次 /improve-codebase-architecture
```

### 原则五：文档和代码要同步

`CONTEXT.md`、ADR、PRD、issues、测试应该相互支撑：

```text
CONTEXT.md / ADR
    ↓
PRD
    ↓
Issues
    ↓
Tests
    ↓
Code
    ↓
Architecture Review
```

---

## 11. 最终总结

这几个 skill 的核心分工是：

```text
/grill-with-docs
= 把需求问清楚，并沉淀项目语言和决策。

/to-prd
= 把需求整理成 PRD。

/to-issues
= 把 PRD 拆成可执行、可验收的小任务。

/tdd
= 按测试驱动实现每个小任务。

/improve-codebase-architecture
= 阶段性检查架构，防止代码库变乱。
```

最稳的完整流程是：

```text
/setup-matt-pocock-skills
→ /grill-with-docs
→ /to-prd
→ /to-issues
→ /tdd
→ /improve-codebase-architecture
```
