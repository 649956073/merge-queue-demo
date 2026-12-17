# GitHub Merge Queue 演示

这个仓库用三条目标分支展示 GitHub 原生合并队列。PR 入队后，GitHub 会生成用于验证待合入变更的临时分支，并按队列规则处理合入。队列按目标分支划分，因此同一个仓库可以同时有多个队列。

## 演示案例

| 场景 | 目标分支 | 标题前缀 | 演示 PR |
| --- | --- | --- | --- |
| 单条 PR | [dev 队列](https://github.com/649956073/merge-queue-demo/queue/dev) | `[dev]` | [#1](https://github.com/649956073/merge-queue-demo/pull/1) |
| 多条 PR | [demo-multi 队列](https://github.com/649956073/merge-queue-demo/queue/demo-multi) | `[demo-multi]` | [#2](https://github.com/649956073/merge-queue-demo/pull/2)、[#3](https://github.com/649956073/merge-queue-demo/pull/3) |

| 三条 PR 等待必需检查 | [demo-triple 队列](https://github.com/649956073/merge-queue-demo/queue/demo-triple) | `[demo-triple]` | [#4](https://github.com/649956073/merge-queue-demo/pull/4)、[#5](https://github.com/649956073/merge-queue-demo/pull/5)、[#6](https://github.com/649956073/merge-queue-demo/pull/6) |

截图记录了真实入队时的页面。早期演示的 #1 已出队并保留开放状态，#2 和 #3 已关闭，均未合入。新演示的 #4、#5、#6 入队后等待队列提交的必需检查。检查一直未上报时，超时后 PR 会出队，因此实时页面可能与截图不同。

## 在 GitHub 上怎么配置

1. 打开仓库 **Settings → Rulesets → Rulesets → New ruleset → New branch ruleset**。
2. 将 **Enforcement status** 设为 **Active**。
3. 在 **Target branches → Add target** 选择 **Include default branch**，覆盖本仓库的 `dev`。再通过 **Include by pattern** 精确加入 `demo-multi`。
4. 勾选 **Require merge queue**，展开 **Show additional settings** 配置下表中的参数。
5. 保存规则。在符合条件的 PR 底部选择 **Merge when ready → Confirm merge when ready**。入队后可通过合并区的 **merge queue** 链接打开对应目标分支的队列。

两条生效的规则集分别是 [dev merge queue demo](https://github.com/649956073/merge-queue-demo/settings/rules/29761460) 和 [demo-triple 合并队列](https://github.com/649956073/merge-queue-demo/settings/rules/29765821)。创建后者时，在 **Target branches** 精确加入 `demo-triple`，同时勾选 **Require status checks to pass**，在 **Add checks** 添加 `demo-triple / 队列验证`。

| 设置 | `dev`、`demo-multi` | `demo-triple` |
| --- | --- | --- |
| 合并方式 | Merge | Merge |
| 构建并发 | 5 | 5 |
| 最小 / 最大合入批次 | 5 / 5 条 PR | 5 / 5 条 PR |
| 等待达到最小批次的时间 | 360 分钟 | 360 分钟 |
| 必需检查响应超时 | 60 分钟 | 360 分钟 |
| 只合并通过检查的 PR | 开启 | 开启 |
| Require status checks to pass | 未开启 | `demo-triple / 队列验证` |

最小批次用于延长观察窗口。等待时间到期后，GitHub 可以合入小于最小批次的合格 PR。演示时如需避免自动合入，应在到期前从队列移除 PR。

仓库保留了 [Actions 演示工作流](.github/workflows/merge-queue.yml)，配置了 `pull_request` 和 `merge_group` 触发。组织的 Actions 策略拦截了该工作流。为展示等待检查，给 #4、#5、#6 的 PR 源提交分别上报了演示通过状态，让它们可以入队，队列生成的临时提交没有收到通过状态。[GitHub Merge Queue 配置文档](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)

## 现场截图

### dev：队列中有 1 条 PR

![dev 队列中的 PR #1](docs/screenshots/single.jpg)

### demo-multi：队列中有 2 条 PR

![demo-multi 队列中的 PR #2 和 #3](docs/screenshots/multi.jpg)

### 两条队列同时存在

分支列表中，`gh-readonly-queue/dev/…` 与 `gh-readonly-queue/demo-multi/…` 分别对应两个目标分支的临时验证分支。

![分支列表中的两组临时验证分支](docs/screenshots/branches.jpg)

### demo-triple：3 条 PR 等待必需检查

在已登录的桌面 Chrome 中截取。#4、#5、#6 同时列在 `demo-triple` 队列中，状态均为 **Waiting for required checks**。

![demo-triple 队列中三条 PR 等待必需检查](docs/screenshots/triple.jpg)

如需对照按代码依赖拆分评审的流程，参见 [Stacked PR 演示](https://github.com/649956073/stacked-pr-demo#readme)。
