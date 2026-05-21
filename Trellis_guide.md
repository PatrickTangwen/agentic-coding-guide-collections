# 已有项目接入 Trellis 使用指南（Claude Code 版）

> 适用场景：你已经有一个开发到一半的项目，现在想把 Trellis 接入进去，让 Claude Code 后续能基于项目规范、任务 PRD、检查流程和工作日志持续开发。  
> 参考官方文档：Trellis “Install & First Task”  
> https://docs.trytrellis.app/start/install-and-first-task  
> 版本记录：2026-05-19

---

## 0. 核心结论

已有项目接入 Trellis，不应该一上来就让 AI 开发新功能。

正确顺序是：

```text
已有项目
→ 新建 git 分支
→ 安装并初始化 Trellis
→ 查看 Trellis 写入了哪些文件
→ 让 Claude Code 反向阅读现有项目
→ 补全 .trellis/spec/ 的最小可用规范
→ 用一个小任务跑通 Trellis 流程
→ 再用于中大型开发任务
```

Trellis 的价值不只是多几个 slash command，而是把 AI coding 的上下文落到项目文件里：

```text
.trellis/spec/       长期项目规范
.trellis/tasks/      每个任务的 PRD、上下文、检查文件
.trellis/workspace/  个人工作日志和跨会话记忆
.trellis/workflow.md AI 应该如何推进任务
```

---

## 1. Trellis 在已有项目里负责什么

Trellis 可以理解成一个 AI coding 工作流框架。

它主要解决这些问题：

| 问题 | Trellis 的做法 |
|---|---|
| AI 每次新会话都忘记项目规则 | 把长期规则写入 `.trellis/spec/` |
| 任务做着做着上下文乱掉 | 每个任务有独立目录和 `prd.md` |
| AI 实现后不自检 | 通过 check 阶段对照 spec、diff、lint、typecheck、test 检查 |
| 换会话后接不上 | 通过 `.trellis/workspace/<name>/journal-N.md` 记录工作 |
| 多个平台规则不统一 | `.trellis/` 是平台无关核心，Claude Code / Cursor / Codex 等只是外层适配 |

对于已有项目，最重要的是第一步：**把现有项目事实整理成 `.trellis/spec/`**。

---

## 2. 前置要求

官方文档要求：

```bash
node -v       # Node.js >= 18
python3 --version  # Python >= 3.9
```

安装 Trellis：

```bash
npm install -g @mindfoldhq/trellis
```

检查版本：

```bash
trellis --version
```

---

## 3. 在已有项目中初始化 Trellis

### 3.1 新建分支

不要直接在主分支上初始化。

```bash
cd your-project
git checkout -b chore/add-trellis
git status
```

确保没有未提交的重要业务改动。如果已有改动，建议先 commit 或 stash。

---

### 3.2 初始化 Trellis

如果你主要用 Claude Code：

```bash
trellis init -u zhouyou --claude
```

如果你同时用 Claude Code 和 Cursor：

```bash
trellis init -u zhouyou --claude --cursor
```

如果你想让 Trellis 自动检测平台，也可以：

```bash
trellis init -u zhouyou
```

其中 `zhouyou` 是 developer identity。Trellis 会创建类似：

```text
.trellis/workspace/zhouyou/
```

这个 workspace 用来保存你的个人工作日志。

---

## 4. 初始化后会生成什么

以 Claude Code 为例，Trellis 会写入类似结构：

```text
your-project/
├── .trellis/
│   ├── .developer
│   ├── .version
│   ├── workflow.md
│   ├── config.yaml
│   ├── spec/
│   ├── tasks/
│   ├── workspace/
│   └── scripts/
│
├── .claude/
│   ├── settings.json
│   ├── commands/trellis/
│   │   ├── continue.md
│   │   ├── finish-work.md
│   │   └── start.md
│   ├── agents/
│   ├── skills/
│   └── hooks/
│
└── .agents/
    └── skills/
```

不同平台会生成不同外层目录，但核心永远是 `.trellis/`。

初始化后先检查：

```bash
git status
```

建议先看一下 Trellis 写入了哪些文件：

```bash
find .trellis -maxdepth 3 -type f | sort
find .claude -maxdepth 3 -type f | sort
```

---

## 5. 第一次接入时，不要马上开发

已有项目的关键步骤是：

```text
先让 Claude Code 理解现有项目
再生成或修正 .trellis/spec/
最后才开始做任务
```

### 5.1 推荐给 Claude Code 的 onboarding prompt

在 Claude Code 里输入：

```text
这是一个已经开发了一部分的既有项目，现在刚接入 Trellis。

请先不要修改任何业务代码。

你的任务是阅读现有项目结构、README、依赖配置、主要源码目录、测试配置、脚本入口和已有开发约定，然后补全 .trellis/spec/ 下的最小可用项目规范。

要求：
1. 只写从当前代码中能观察出来的规则，不要凭空设计新架构。
2. 把规则写具体，例如目录职责、命名约定、测试命令、数据流、错误处理、依赖边界。
3. 不要写“保持简洁”“遵循最佳实践”这种空泛原则。
4. 如果某些规则目前不统一，要标注为 current inconsistency，不要强行美化。
5. 输出前先列出你读取了哪些关键文件。
6. 完成后列出你新增或修改了哪些 .trellis/spec/ 文件，以及每个文件的作用。
```

这一步的目标不是让 AI “规划未来架构”，而是让 AI 把现有代码事实整理成可复用的项目规范。

---

## 6. `.trellis/spec/` 应该怎么写

差的 spec：

```text
代码应当清晰、模块化、易维护。
```

这种规则太空，AI 无法执行。

好的 spec：

```text
新增 CLI 参数时，必须同步更新：
1. 参数解析位置；
2. README 或 docs 中的运行示例；
3. 对应测试；
4. 默认配置说明。

新增实验脚本必须支持：
- --input
- --output
- --seed
- --dry-run

所有实验输出目录必须包含：
- config.json
- run_manifest.json
- metrics_summary.json
- logs/
```

好的 spec 有三个特征：

```text
具体
可检查
能约束后续代码修改
```

---

## 7. 适合已有项目的 spec 类型

你可以让 Claude Code 优先补这些文件：

```text
.trellis/spec/guides/project-overview.md
.trellis/spec/guides/directory-structure.md
.trellis/spec/guides/testing-and-validation.md
.trellis/spec/guides/dependency-rules.md
.trellis/spec/guides/error-handling.md
.trellis/spec/guides/logging-and-output.md
```

如果是前端项目，可以补：

```text
.trellis/spec/frontend/component-guidelines.md
.trellis/spec/frontend/state-management.md
.trellis/spec/frontend/style-system.md
```

如果是后端项目，可以补：

```text
.trellis/spec/backend/api-conventions.md
.trellis/spec/backend/database-conventions.md
.trellis/spec/backend/auth-and-permissions.md
```

如果是实验 / 研究代码，可以补：

```text
.trellis/spec/research/experiment-outputs.md
.trellis/spec/research/config-and-seed.md
.trellis/spec/research/evaluation-protocol.md
.trellis/spec/research/data-processing.md
```

---

## 8. spec bootstrap 后建议单独提交

当 `.trellis/spec/` 初步整理完成后，先查看 diff：

```bash
git diff
```

确认无误后提交：

```bash
git add .trellis .claude .agents
git commit -m "chore: bootstrap Trellis workflow and specs"
```

如果你也初始化了 Cursor，则加入 `.cursor`：

```bash
git add .trellis .claude .cursor .agents
git commit -m "chore: bootstrap Trellis workflow and specs"
```

注意：实际 add 哪些目录取决于你初始化的平台。

---

## 9. 用一个小任务测试 Trellis 流程

第一次不要选大任务。建议选：

```text
小 bugfix
补一个参数
增加一个测试
修正文档
给已有脚本加 --dry-run
```

### 9.1 创建任务，但先不要写代码

给 Claude Code：

```text
使用 Trellis 工作流完成一个小任务：给 xxx 脚本增加 --dry-run 参数。

请先创建 task 和 prd.md，不要直接修改业务代码。
prd.md 需要包含：
1. 背景；
2. 目标；
3. 非目标；
4. 具体需求；
5. 验收标准；
6. 需要参考的 .trellis/spec/ 文件。
写完 prd.md 后停下来等我确认。
```

Trellis 会创建类似：

```text
.trellis/tasks/MM-DD-task-name/
├── task.json
├── prd.md
├── info.md
├── implement.jsonl
├── check.jsonl
└── research.jsonl
```

你重点检查：

```text
prd.md
implement.jsonl
check.jsonl
```

---

## 10. `/trellis:continue` 怎么用

`/trellis:continue` 的作用是：

```text
根据当前 active task 的状态，继续推进下一步。
```

它不是普通的“继续聊天”，而是让 Trellis 根据 `.trellis/workflow.md` 和当前任务状态判断下一步该做什么。

常见场景：

| 当前状态 | 输入 |
|---|---|
| PRD 写完了，准备实现 | `/trellis:continue` |
| 实现写完了，准备检查 | `/trellis:continue` |
| 检查阶段发现问题，修复后继续 | `/trellis:continue` |
| AI 卡住了，不知道下一步 | `/trellis:continue` |
| 新会话里想接上 active task | `/trellis:continue` |

Claude Code 中直接输入：

```text
/trellis:continue
```

Trellis 通常会按官方流程推进：

```text
Plan
→ Execute
→ Check
→ Update Spec
→ Finish
```

更细一点：

```text
Plan:
- 创建 task directory
- 通过 brainstorm 明确需求
- 写 prd.md
- 准备 implement.jsonl / check.jsonl

Execute:
- trellis-implement 根据 prd.md 和 implement context 写代码
- 不自动 commit

Check:
- trellis-check 对照 spec 和 diff 检查
- 运行 lint / typecheck / test
- 能修复的问题会尝试自修

Finish:
- 最终检查
- 必要时更新 .trellis/spec/
- 提醒你运行 /trellis:finish-work
```

---

## 11. `/trellis:finish-work` 怎么用

`/trellis:finish-work` 的作用是：

```text
结束当前工作回合，写入 workspace journal；如果任务完成，则归档 task。
```

推荐使用时机：

```text
代码已经完成
验收标准已经满足
测试已经跑过
git commit 已经完成
```

推荐顺序：

```bash
git status
# 手动检查 diff

# 跑项目测试
npm test
# 或
pytest
# 或
make test

git add .
git commit -m "feat: add dry-run mode"
```

然后在 Claude Code 里输入：

```text
/trellis:finish-work
```

它会把本轮工作写入：

```text
.trellis/workspace/<your-name>/journal-N.md
```

如果任务已经完成，也会归档到：

```text
.trellis/tasks/archive/
```

### 注意

不要把 `/trellis:finish-work` 当成普通保存进度。

普通推进用：

```text
/trellis:continue
```

真正结束本轮工作才用：

```text
/trellis:finish-work
```

---

## 12. 日常使用模板

### 12.1 做一个新功能

```text
使用 Trellis 工作流实现 xxx 功能。

请先进入 Plan 阶段，创建 task 和 prd.md。
不要直接写代码。
prd.md 必须包含：
- 背景
- 目标
- 非目标
- 用户可见行为
- 技术约束
- 验收标准
- 需要参考的 .trellis/spec/ 文件
写完后停下来等我确认。
```

确认 PRD 后：

```text
/trellis:continue
```

实现完成后继续检查：

```text
/trellis:continue
```

测试和 commit 后：

```text
/trellis:finish-work
```

---

### 12.2 修复一个 bug

```text
使用 Trellis 工作流修复 bug：xxx。

请先分析复现路径和可能影响范围，创建 task 和 prd.md。
不要直接改代码。
prd.md 里要包含：
- bug 现象
- 预期行为
- 可能影响文件
- 修复边界
- 回归测试要求
- 验收标准
```

然后：

```text
/trellis:continue
```

---

### 12.3 重构已有模块

重构更容易失控，建议 prompt 写得更严格：

```text
使用 Trellis 工作流重构 xxx 模块。

请先创建 task 和 prd.md，不要直接改代码。
这次重构要求：
1. 不改变外部行为；
2. 不改变现有 CLI/API 参数；
3. 保留现有测试通过；
4. 如果需要新增测试，先列入验收标准；
5. 每一步必须对照 .trellis/spec/；
6. prd.md 写完后停下来等我确认。
```

---

## 13. 已有项目接入时最容易犯的错

### 错误 1：初始化后直接开发

错误做法：

```text
trellis init 之后马上让 AI 写大功能
```

正确做法：

```text
先 bootstrap .trellis/spec/
再用小任务跑通流程
最后再做复杂任务
```

---

### 错误 2：spec 写成口号

错误：

```text
保持代码整洁。
```

正确：

```text
新增数据处理脚本必须支持 --dry-run。
--dry-run 模式不得写入输出文件，只打印将执行的操作。
```

---

### 错误 3：把业务代码路径塞进 implement.jsonl

Trellis 的 implement/check JSONL 更适合放 spec / research 上下文，而不是强行把待修改代码路径提前塞进去。

代码文件应该在实现阶段由 AI 根据 PRD 和项目结构自己读取。

---

### 错误 4：没有人工审 PRD

Trellis 的 Plan 阶段很重要。PRD 写错，后面实现大概率也会偏。

每次至少检查：

```text
目标是否准确
非目标是否明确
验收标准是否可测试
有没有引入不必要的新依赖
有没有违背现有项目结构
```

---

### 错误 5：没有 commit 就 finish-work

建议先：

```bash
git add .
git commit -m "..."
```

再：

```text
/trellis:finish-work
```

这样 journal 里更容易记录本轮工作的实际 commit。

---

## 14. 一套推荐的完整流程

```bash
# 1. 进入已有项目
cd your-project

# 2. 新建分支
git checkout -b chore/add-trellis

# 3. 安装 Trellis
npm install -g @mindfoldhq/trellis

# 4. 初始化 Claude Code 支持
trellis init -u zhouyou --claude

# 5. 查看新增文件
git status
find .trellis -maxdepth 3 -type f | sort
```

然后在 Claude Code 中：

```text
这是一个已有项目，刚接入 Trellis。
请先不要修改业务代码。
请阅读项目结构和关键文件，帮我把 .trellis/spec/ 补成最小可用版本。
规则必须来自当前代码事实，不能凭空设计。
完成后列出你新增/修改了哪些 spec 文件，以及每个 spec 的作用。
```

确认 spec 后：

```bash
git diff
git add .trellis .claude .agents
git commit -m "chore: bootstrap Trellis workflow and specs"
```

然后测试一个小任务：

```text
使用 Trellis 工作流完成一个小任务：xxx。
请先创建 task 和 prd.md，不要直接改代码。
```

确认 PRD 后：

```text
/trellis:continue
```

实现与检查完成后：

```bash
git status
# run tests
git add .
git commit -m "..."
```

最后：

```text
/trellis:finish-work
```

---

## 15. 简化记忆版

```text
第一次接入：
init → bootstrap specs → 小任务验证 → commit

日常开发：
描述任务 → 审 prd.md → /trellis:continue → 测试 → commit → /trellis:finish-work
```

两个命令的区别：

```text
/trellis:continue
= 不知道下一步该干嘛，就让 Trellis 按 workflow 继续推进。

/trellis:finish-work
= 本轮任务已经完成并提交，用来记录 journal 和归档任务。
```

---

## 16. 适合你的使用建议

对于已有研究项目、实验代码项目、AI coding 项目，建议优先把这些规则写进 `.trellis/spec/`：

```text
实验输出目录规范
配置文件和随机种子规范
数据路径不得硬编码
新增脚本必须支持 dry-run
LLM API 调用必须限制 max_tokens
LLM 输出必须做格式校验
评测结果必须保存 manifest
大规模改动前必须先写 PRD
```

这些规则比“代码要优雅”更有价值，因为它们能直接约束 Claude Code 后续行为。

---

## 17. 官方流程对应关系

本文档中的流程对应官方 Trellis “Install & First Task” 页面中的几个核心点：

```text
Installation:
npm install -g @mindfoldhq/trellis

Init:
trellis init -u your-name --claude

Basic Flow:
Describe task → AI follows workflow.md through Plan → Execute → Finish
If flow looks done or stuck → /trellis:continue

Directory Structure:
.trellis/spec/
.trellis/tasks/
.trellis/workspace/
.trellis/scripts/
.claude/commands/trellis/

Finishing Session:
/trellis:finish-work
→ append journal
→ update workspace index
→ archive task if done
```

---

## 18. 最后建议

已有项目接入 Trellis 的关键不是“装上”，而是让它形成三层约束：

```text
长期规则：.trellis/spec/
单次任务：.trellis/tasks/<task>/prd.md
跨会话记忆：.trellis/workspace/<name>/journal-N.md
```

只要这三层维护好，Claude Code 后续开发会稳定很多；否则 Trellis 只会变成一套多余的目录和命令。
