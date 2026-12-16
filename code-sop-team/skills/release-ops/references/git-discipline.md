# Git 提交纪律

适用：任何 commit / push / 合并之前。主理人驱动日常提交；事务官只读核对仓库整洁度并输出差异表。

## 分支命名

| 前缀 | 用途 |
|---|---|
| `feat/*` | 新功能 |
| `fix/*` | 缺陷修复 |
| `chore/*` | 杂务与构建 |
| `docs/*` | 文档 |

- 短生命周期 feature 分支，合并后即删（删本地分支须用户确认）。
- 受保护分支（main / master）须走 PR + review。

## 提交信息

格式 `type(scope): summary`，scope 可选。

```text
<type>[optional scope]: <description>
[optional body]
[optional footer]
```

| type | 用途 | SemVer |
|---|---|---|
| `feat` | 新功能 | MINOR |
| `fix` | 缺陷修复 | PATCH |
| `docs` `style` `refactor` `perf` `test` `build` `ci` `chore` | 非功能面变更 | 通常无版本跃迁 |
| `BREAKING CHANGE:` 页脚或 `type!:` | 破坏性 API / 行为变更 | MAJOR |

- 一提交一逻辑变更。
- 正文解释 **why**，不只 what。
- scope 填受影响模块名，如 `feat(api): …`。

## 提交前检查

- [ ] `git status` —— 无 `.env`、密钥、意外大文件
- [ ] 不 stage 本地工作文件（plan 已在 `.gitignore`）
- [ ] **暂存集清点**：`git diff --cached --name-only` 只含自己的路径——自己前次失败提交留下的 staged 残留与「他人暂存」同样污染本次提交；多会话共仓**禁 `git add -A`**（会静默卷入他人半成品），用显式路径 add — **High**
- [ ] `git diff --stat` —— 范围符合当前任务
- [ ] 任务验收已跑（启用 plan/run 时 `task-verify`）
- [ ] CHANGELOG `[Unreleased]` 已记用户可见变更（若有）
- [ ] message 引用任务 ID，如 `docs(readme): sync summary (DOC-001)`

## 自动提交时机

| 时机 | 动作 |
|---|---|
| 每任务 ✅ | 与标 ✅ 同轮 commit |
| Sprint 收尾 | 同轮 commit |
| `tag-per-commit` 模式 | 同轮再打 tag |

- commit 只含已跟踪的代码 / CHANGELOG / README 等；本地工作文件不进 commit。
- 不 amend 已 push 的 commit（除非用户明确要求）。

## 合并前

- [ ] 本地验收绿
- [ ] 无 WIP commit
- [ ] UI / 功能类 PR 建议先做交付走查；有 Blocker 须写进 PR 描述
- [ ] 多个分支待合并 → 按下方「多分支批量收编」串行处理

## 多分支批量收编（≥2 个分支待合并时）

一次只收一个分支：合并 → 验证 → 汇报 → 再收下一个，不批量并行 merge。

- [ ] **先读懂再合**：逐分支查看其相对目标分支的 diff 与 commit message；CHANGELOG `[Unreleased]` 与实际改动对得上。说不清「改了什么、为什么改」不启动 merge；高风险分支建议先过 code-reviewer 区间复审（混入 / 夹带 / 红基线）
- [ ] **冲突按语义合并**：基于双方改动意图保留各自有效改动；禁止整文件 `checkout --ours` / `--theirs` 草率覆盖一方
- [ ] **冲突判断不了就停**：列出冲突点与双方改动意图，停下问用户，不猜
- [ ] **逐分支合并后验证**：无 `<<<<<<<` / `>>>>>>>` 残留标记；CHANGELOG 条目不重不漏；diff 无第三方内容被意外覆盖；本地验收绿（有 plan 时 `verify`）
- [ ] **串行汇报**：每收完一个分支向用户简要汇报结果与剩余分支，再进入下一个

分支与 worktree 的删除不因批量收编顺手做——仍按「合并后即删须用户确认」与 Sprint 出口 4 选 1。

## lockfile · 远端核查 · 仓库定位（跨项目复盘蒸馏）

- [ ] lockfile（`uv.lock` / `package-lock.json` / `Cargo.lock` 等）**永不手工合并**——手工解 lock 冲突必错：手工合并清单文件（pyproject / package.json 等）取并集 → 删 lock 重新生成 → 提交；lock 冲突是同步常态不是异常 — **Blocker**
- [ ] 远端分支核查必须 `git ls-remote --heads`：本地 fetch refspec 可能只跟踪主分支，`git branch -a` / `for-each-ref` 看不到其余远端分支——「还有没有分支没合」「删分支前核对」以 ls-remote 为准 — **High**
- [ ] 接手仓库第一步定性：**跟上游 or 独立演化**，写进项目记录。跟上游型仓库不做本地版本 bump、不留分叉补丁链，切版本 = 快进到上游 tag，被放弃的本地分支不 cherry-pick 回去；一切改动基于最新上游基线，动工前先同步 — **High**
- [ ] 依赖 pin 放开前先查 **pin 来历**（上游现行基线还是本地历史遗留），不单方面放开上游现行约束；依赖解析通过 ≠ 运行时兼容，升级后回归受影响链路，升级决策记 CHANGELOG 便于对账 — **High**
- [ ] pathspec 部分提交遇钩子拦截（并行暂存在场）的合规流程：`git stash push --staged` 保护并行暂存 → 提交 → `git stash apply --index` 恢复 → 恢复前后 blob 指纹逐字节比对 → drop——**不跳钩子**，指纹核验防半成品丢失 — **High**

## worktree 隔离（可选）

并行任务或功能分支时可用，主 worktree 保持可发布基线。

```bash
git worktree add ../repo-feature-<name> -b feat/<name>
git worktree list
git worktree remove <path>
```

- 清理前验收须绿；`remove` 要求无未提交改动并经用户确认。
- 清理时机与 Sprint 出口 4 选 1 的选择保持一致。

## 禁止

- 对共享 / 默认分支 `git push --force`
- `git reset --hard` · `git clean -fdx`
- `--no-verify` · `--no-gpg-sign`
- 提交密钥或密钥文件

> 来源：Super Cursor /git + 外部多分支合并纪律（2026-12 去语境化吸收，串行收编/语义合并/逐个验证）+ 多项目复盘蒸馏（2026-12：lockfile / ls-remote 盲区 / 上游定性 / stash 部分提交）
