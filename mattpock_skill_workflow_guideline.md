# Matt Pocock Skills + Codex 协作 Workflow Guideline

> 适用场景：在一个**已有代码仓库**中，先用 Claude Code / Matt Pocock skills 做需求澄清、PRD、任务拆分和交接，再让 Codex 按 issue 逐步实现。

---

## 1. 总体原则

这个 workflow 的核心思想是：

```text
Claude / skills 负责：理解项目、澄清需求、沉淀文档、拆分任务、生成交接上下文。
Codex 负责：基于明确 issue，按 TDD 小步实现。
```

不要让 Codex 直接根据一大段 handoff 或 PRD 自由执行完整计划。更稳的方式是：

```text
handoff = 给 Codex 理解上下文
issue   = 给 Codex 限定本次任务边界
tdd     = 给 Codex 规定执行方式
```

也就是说：

```text
一个 Codex 任务，只执行一个 issue。
一个 issue 内部，按 TDD 一次只做一个行为。
```

---

## 2. 推荐主流程

在已有 repo 中，推荐顺序如下：

```text
/setup-matt-pocock-skills
→ /grill-with-docs
→ /to-prd
→ /to-issues
→ /handoff for Codex
→ Codex: implement Issue 1 with TDD
→ Review / test / commit
→ Codex: implement Issue 2 with TDD
→ Review / test / commit
→ ...
```

### 每一步职责

| 步骤 | 作用 |
|---|---|
| `/setup-matt-pocock-skills` | 初始化当前 repo 的 skill 工作约定，包括 issue tracker、label、文档路径、ADR、上下文文件等。 |
| `/grill-with-docs` | 基于已有代码、文档、ADR 追问需求边界，避免 agent 凭空发挥。 |
| `/to-prd` | 把澄清后的需求固化为 PRD，包括 problem、solution、implementation decisions、testing decisions、out of scope。 |
| `/to-issues` | 把 PRD 拆成多个可独立执行的 vertical slice issue。 |
| `/handoff` | 生成给下一个 agent 接手的上下文交接文档。 |
| Codex + TDD | 每次只实现一个 issue，按测试驱动方式推进。 |

---

## 3. 为什么 PRD 后最好还要 `/to-issues`

`/to-issues` 不是重复 PRD，而是把 PRD 变成 Codex 更容易执行的任务单元。

PRD 通常描述的是整体目标，而 issue 应该描述的是：

```text
1. 本次具体要实现什么
2. 不实现什么
3. 验收标准是什么
4. 需要哪些测试
5. 是否依赖其他 issue
6. 完成后如何确认
```

如果跳过 `/to-issues`，Codex 直接读 PRD 或 handoff，很容易出现：

```text
1. 一次性改太多
2. 顺手做了无关重构
3. 混入后续 issue 的内容
4. 测试范围不清楚
5. 完成边界不明确
6. 修改旧逻辑但没有意识到破坏了行为
```

所以对于中大型任务，建议始终使用：

```text
/to-prd → /to-issues → /handoff → Codex 单 issue 执行
```

---

## 4. 什么情况下可以跳过 `/to-issues`

如果任务非常小，可以跳过 `/to-issues`，例如：

```text
1. 一个小 bug fix
2. 一个函数行为错误
3. 一个 CLI 参数问题
4. 一个路径配置问题
5. 一个非常局部的测试失败
```

但即使跳过 `/to-issues`，也要在给 Codex 的 prompt 中手动补齐一个 mini issue：

```text
目标：
范围：
不做什么：
验收标准：
测试要求：
完成后输出：
```

也就是说：

```text
可以跳过 /to-issues，但不能跳过“任务边界”。
```

---

## 5. `/handoff` 的正确使用时机

`/handoff` 的作用是给另一个 agent 接手当前上下文。

更稳的使用时机是：

```text
/setup-matt-pocock-skills
→ /grill-with-docs
→ /to-prd
→ /to-issues
→ /handoff
```

也就是：**最好在 PRD 和 issues 都生成之后再 handoff 给 Codex。**

如果在 `/to-prd` 或 `/to-issues` 之前就生成了 handoff，那么这个 handoff 只能算早期上下文快照，不应该再作为 Codex 的主输入。

---

## 6. 旧 handoff 是否还需要保留

如果最早的 handoff 是在 `/to-issues` 之前生成的，建议：

```text
保留，但归档。
不要再作为 Codex 的主输入。
```

原因是旧 handoff 缺少后续产生的：

```text
1. 最新 PRD
2. issue 拆分
3. acceptance criteria
4. testing decisions
5. issue 之间的依赖关系
6. 当前应该执行哪个 issue
```

推荐文件组织：

```text
docs/handoffs/
  2026-xx-xx-pre-prd-handoff.md       # 旧 handoff，仅归档
  2026-xx-xx-post-issues-handoff.md   # 新 handoff，给 Codex 使用
```

可以在旧 handoff 顶部加上：

```md
# Superseded Handoff

This handoff was created before the PRD and issue breakdown.
Do not use it as the implementation source of truth.
Use the latest post-issues handoff instead.
```

如果旧 handoff 里确实有重要上下文，建议把关键信息迁移到：

```text
1. PRD
2. CONTEXT.md
3. ADR
4. 最新 handoff
5. 对应 issue 的 acceptance criteria
```

不要让 Codex 同时读多个互相可能冲突的 handoff。

---

## 7. Codex 如何执行 Issue 1

Codex 不应该被要求“根据 handoff 开始执行完整计划”。

更稳的方式是：

```text
Read the latest handoff, the PRD, and Issue 1.
Implement ONLY Issue 1 using TDD.
```

给 Codex 的输入建议包含：

```text
1. 最新 handoff 路径
2. PRD 路径
3. 当前 issue 的完整内容
4. TDD 执行要求
5. 范围限制
6. 测试与验收要求
```

---

## 8. Codex 执行 Issue 1 的 Prompt 模板

```text
You are working in this existing repo. Read the handoff document first, then read the referenced PRD and the specific implementation issue below.

Your task is to implement ONLY this issue. Do not implement later issues, do not do broad cleanup, and do not change unrelated architecture.

Execution rules:
1. Use TDD.
2. First inspect the existing tests and public interfaces.
3. Propose the minimal public behavior to test.
4. Add ONE failing test for the first behavior.
5. Implement the minimal code needed to pass it.
6. Repeat one behavior at a time.
7. Do not test private implementation details.
8. Do not mock internal collaborators unless the existing test style clearly requires it.
9. Never refactor while tests are failing.
10. After green, do only small local refactors needed for clarity.

Inputs:
- Handoff: <path-to-latest-handoff.md>
- PRD: <path-or-url-to-prd>
- Issue to implement: <issue-number-or-issue-body>

Scope control:
- Only implement this issue.
- Preserve existing behavior unless the issue explicitly changes it.
- Do not modify core logic outside the touched path unless required by the acceptance criteria.
- If you discover a necessary follow-up, write it down instead of implementing it.

Before editing:
- Summarize your understanding of the issue.
- List the public behaviors you will test.
- Identify the test files or test style you will follow.

After implementation:
- Show the tests added or changed.
- Show the commands you ran.
- Summarize files changed.
- Confirm each acceptance criterion is satisfied.
- List any follow-up issues separately.
```

---

## 9. Issue 1 完成后，Codex 如何继续执行 Issue 2

不要让 Codex 自动从 Issue 1 顺手做到 Issue 2。

正确方式是：

```text
Issue 1 完成
→ 跑测试
→ 人工 review diff
→ commit 或保存干净状态
→ 新开一个 Codex 任务
→ 只喂 Issue 2
```

Issue 2 的输入应该是：

```text
1. 当前最新 repo 状态
2. 最新 handoff
3. PRD
4. Issue 2 的完整内容
5. Issue 1 的完成摘要，必要时提供
```

如果 Issue 2 依赖 Issue 1，可以在 prompt 里明确：

```text
Issue 1 is already implemented in the current working tree.
Treat it as existing behavior.
Do not rewrite it unless Issue 2 cannot work without a small integration change.
```

---

## 10. Codex 执行 Issue 2 的 Prompt 模板

```text
Read the latest handoff, the PRD, and Issue 2.

Implement ONLY Issue 2 using TDD.
Use the current repo state as the source of truth.
Issue 1 is already implemented in the current working tree. Treat it as existing behavior.

Do not rewrite Issue 1 unless Issue 2 cannot work without a small integration change.
Do not implement Issue 3 or later issues.
Do not do broad cleanup or unrelated refactoring.

Before editing:
- Summarize Issue 2.
- List the public behaviors you will test.
- Identify any existing Issue 1 behavior you depend on.
- Identify the test files or test style you will follow.

During implementation:
- Add one failing test at a time.
- Implement the minimal code needed to pass.
- Repeat behavior by behavior.
- Refactor only after tests are green.

After implementation:
- Show tests added or changed.
- Show commands run.
- Summarize files changed.
- Confirm each acceptance criterion.
- List follow-up issues separately.
```

---

## 11. 是否每个 issue 都要重新 `/handoff`

不一定。

### 不需要重新 handoff 的情况

如果 Issue 1 很小，repo 状态清楚，Codex 的输出也清楚，那么 Issue 2 可以直接基于：

```text
1. 原最新 handoff
2. PRD
3. Issue 2
4. 当前 git diff 或 commit
5. Issue 1 完成摘要
```

### 建议重新 handoff 的情况

如果 Issue 1 改动较大，或者出现新的设计决策、测试策略、路径变化，就建议重新生成 handoff：

```text
/handoff "Continue from completed Issue 1 and implement Issue 2 next"
```

新的 handoff 应该说明：

```text
1. Issue 1 已完成
2. 关键改动是什么
3. 测试状态如何
4. 当前下一个任务是 Issue 2
5. 哪些旧信息已经 superseded
```

---

## 12. Review 和 Commit 节奏

推荐每个 issue 完成后都做一次明确的 review：

```text
1. 查看 git diff
2. 检查是否只改了本 issue 范围内的内容
3. 跑对应测试
4. 跑必要的回归测试
5. 检查 acceptance criteria
6. 记录 follow-up issues
7. commit 当前 issue
```

推荐节奏：

```text
Issue 1 → test → review → commit
Issue 2 → test → review → commit
Issue 3 → test → review → commit
```

不要多个 issue 混在一个巨大 diff 里，否则很难定位问题。

---

## 13. 不推荐的做法

### 不推荐 1：直接让 Codex 根据 handoff 执行完整计划

```text
Read the handoff and implement the plan.
```

问题：范围太大，容易乱改。

---

### 不推荐 2：同时喂旧 handoff、新 handoff、PRD、所有 issues

```text
Read old handoff, new handoff, PRD, and all issues, then start coding.
```

问题：上下文可能冲突，Codex 可能按旧计划执行。

---

### 不推荐 3：让 Codex 自动继续下一个 issue

```text
Now continue to the next issue.
```

问题：Issue 边界不清楚，容易顺手做过多内容。

---

### 不推荐 4：一个 Codex 任务实现多个 issues

```text
Implement Issue 1, Issue 2, and Issue 3.
```

问题：diff 过大，测试和 review 都不稳定。

---

## 14. 推荐文件结构

可以考虑在 repo 中保持如下结构：

```text
docs/
  prd/
    feature-name-prd.md

  issues/
    issue-001.md
    issue-002.md
    issue-003.md

  handoffs/
    2026-xx-xx-pre-prd-handoff.md
    2026-xx-xx-post-issues-handoff.md
    2026-xx-xx-after-issue-001-handoff.md

  adr/
    0001-some-decision.md

CONTEXT.md
AGENTS.md 或 CLAUDE.md
```

其中：

```text
PRD         = 需求与设计主文档
issues      = 可执行任务切片
handoffs    = agent 交接文档
ADR         = 重要架构决策
CONTEXT.md  = 项目术语与上下文
AGENTS.md / CLAUDE.md = agent 操作规范
```

---

## 15. 针对已有项目的最佳实践

已有项目里最重要的是避免 agent 忽略现有结构。

所以在 `/grill-with-docs` 和 `/to-prd` 阶段，要让 Claude 优先读取：

```text
1. 当前代码结构
2. 已有测试
3. CONTEXT.md
4. ADR
5. AGENTS.md / CLAUDE.md
6. 相关历史 issue 或 PR
```

不要让 agent 只根据自然语言需求直接设计方案。

对于已有项目，PRD 和 issue 中都要明确：

```text
1. 哪些行为必须保持不变
2. 哪些模块可以改
3. 哪些模块不能动
4. 哪些测试必须通过
5. 哪些内容明确 out of scope
```

---

## 16. 最终推荐执行模板

完整推荐版本：

```text
# Claude Code 阶段
/setup-matt-pocock-skills
/grill-with-docs
/to-prd
/to-issues
/handoff for Codex

# Codex 阶段：Issue 1
Read latest handoff + PRD + Issue 1
Implement ONLY Issue 1 with TDD
Run tests
Report diff / tests / acceptance criteria

# 人工阶段
Review diff
Run/confirm tests
Commit Issue 1

# Codex 阶段：Issue 2
Read latest handoff + PRD + Issue 2
Treat Issue 1 as existing behavior
Implement ONLY Issue 2 with TDD
Run tests
Report diff / tests / acceptance criteria

# 重复直到所有 issues 完成
```

---

## 17. 一句话总结

```text
不要让 Codex 根据 handoff 自由执行整个计划。
要让 Claude 先把 PRD 拆成 issues，再让 Codex 一次只实现一个 issue，并且每个 issue 内部严格按 TDD 小步推进。
```
