# Track Workflow

Track Workflow is a standalone Codex plugin that packages the staged track-entry workflow built around `b1-track-workflow-orchestrator`.

For stronger competitor analysis in stages such as `b1-competitive-landscape-mapper`, it is recommended to install [Agent Reach](https://github.com/Panniantong/Agent-Reach) and configure XiaoHongShu access ahead of time. Without it, XiaoHongShu and some social-channel signals may be unavailable or treated as lower-confidence evidence.

## 中文说明

`Track Workflow` 是一个面向赛道进入决策的 Codex 插件。它不是从一个产品点子直接往下做 PRD，而是先回答更上游的问题：这个赛道值不值得进入、当前市场结构如何、哪里存在结构性机会、团队凭什么能切进去、第一步应该从哪个 wedge 切入，以及最终应该落到什么样的 entry MVP。

这套插件适合以下场景：

- 你想系统性评估一个赛道是否值得进入，而不是只凭直觉判断
- 你已经看到了某个市场机会，但还没有明确的切入点
- 你需要从赛道分析、竞争格局、切口选择一路推进到首个 MVP 范围
- 你希望把每一步判断都沉淀为结构化文档，而不是停留在口头讨论

### 使用前建议

为了更好完成 `competitive-landscape-mapper` 这类竞品分析阶段，建议额外安装 [`Agent Reach`](https://github.com/Panniantong/Agent-Reach)，并提前完成小红书相关配置。

原因很简单：

- 该阶段会优先使用官网、应用商店和社交渠道信号来判断竞品结构
- 如果已经配置好 `Agent Reach`，可以更稳定地补充小红书品牌搜索、内容讨论和搜索污染度等信号
- 如果未安装或未配置，小红书与部分社交证据会降级为弱证据或不可用，竞品分析的完整度会受影响

### 角色与分工

这套 workflow 里主要有三类角色：

- `Product Manager`
  负责给出问题背景、补充材料、确认阶段输出，并在每个阶段结束时决定是 `go`、`revise` 还是 `stop`
- `b1-track-workflow-orchestrator`
  作为控制平面，负责初始化 `docs/track-workflow/`、读取状态文件、判断当前阶段、说明本阶段输入输出，并在每一阶段结束后更新状态并强制停下等待确认
- `Stage Skills`
  负责完成具体分析任务，每个阶段只做自己该做的判断，不越权跳到后续阶段

### 工作流程

整个 workflow 分为 9 个阶段：

1. `b1-market-thesis-scanner`
   先判断这个赛道是否值得研究，核心是赛道定义、why now、成熟度、结构性驱动因素。
2. `b1-competitive-landscape-mapper`
   梳理竞争格局，明确主要玩家、品类层次、定位分层和价值链结构。
3. `b1-gap-opportunity-framer`
   从市场现状里识别弱供给、弱满足或结构性空档，形成可进入的机会列表。
4. `b1-wedge-selector`
   从多个 gap 中选择一个最适合切入的 wedge，而不是同时追多个方向。
5. `b1-why-us-reviewer`
   审查团队为什么能在这个 wedge 里赢，避免“市场有机会，但不是我们来做”的误判。
6. `b1-segment-research-planner`
   为已选 wedge 设计验证研究，包括筛选标准、访谈提纲、记录模板和结果模板。
7. `b1-segment-evidence-reviewer`
   审核研究结果是否足够支撑进入该 wedge，重点看迁移信号、反证和关键假设是否被验证。
8. `b1-business-model-and-gtm-reviewer`
   评估 acquisition、retention、monetization 和 distribution 风险，确认它是否不仅是一个好产品点子，还是一个能跑通的生意。
9. `b1-entry-mvp-planner`
   把通过验证的 wedge 收敛成第一版 entry MVP，定义目标用户、核心场景、must-have、non-goals 和首轮实验计划。

### 产出物

插件会把所有工作流文件写到 `docs/track-workflow/` 下，主要包括：

- `00-workflow-status.md`
  工作流状态文件，记录当前阶段、整体状态、下一推荐阶段和回滚目标
- `01-...md` 到 `09-...md`
  每个阶段各自的结构化 Markdown 输出
- `summaries/*.yaml`
  每个阶段的摘要文件，便于后续阶段读取
- `research/`
  在研究阶段生成的筛选表、访谈提纲、笔记模板和结果模板

### 如何使用

最常见的使用方式如下：

1. 安装 plugin 并启用它
2. 在 Codex 中调用 `b1-track-workflow-orchestrator`
3. 用一句话或几段话说明你要研究的赛道
4. 让 orchestrator 初始化或恢复 `docs/track-workflow/`
5. 按阶段推进，每个阶段结束后人工决定下一步是 `go`、`revise` 还是 `stop`
6. 最终在 `09-entry-mvp-planner.md` 中得到首个 entry MVP 的范围定义

推荐的启动方式示例：

- “用 `b1-track-workflow-orchestrator` 帮我启动一个新的赛道进入 workflow，研究 AI 塔罗赛道。”
- “继续当前的 track workflow，并告诉我下一阶段应该做什么。”
- “检查 `docs/track-workflow/` 的当前状态，判断是否该进入 wedge 选择。”

### 与其他工作流的区别

`Track Workflow` 关注的是“先选赛道，再选切口，再定义 entry MVP”。

它和 `0-1 project start` 的区别是：

- `Track Workflow` 从赛道进入问题出发，输出写入 `docs/track-workflow/`
- `0-1 project start` 从具体产品机会出发，输出写入 `docs/product-workflow/`

如果你当前面对的问题是“这个市场值不值得进、从哪一刀切进去”，用 `Track Workflow`。
如果你已经有了比较明确的产品方向，想从机会定义推进到 MVP，应该用 `0-1 project start`。

## What It Includes

- `b1-track-workflow-orchestrator` as the control-plane skill
- nine stage skills for track scanning, wedge selection, validation, GTM review, and entry MVP planning
- copied `agents/` and `references/` folders for each packaged skill
- plugin manifest, assets, and legal docs for local installation

## Included Skills

- `b1-track-workflow-orchestrator`
- `b1-market-thesis-scanner`
- `b1-competitive-landscape-mapper`
- `b1-gap-opportunity-framer`
- `b1-wedge-selector`
- `b1-why-us-reviewer`
- `b1-segment-research-planner`
- `b1-segment-evidence-reviewer`
- `b1-business-model-and-gtm-reviewer`
- `b1-entry-mvp-planner`

## Workflow Stages

1. Market thesis scan
2. Competitive landscape mapping
3. Gap opportunity framing
4. Wedge selection
5. Why-us review
6. Segment research planning
7. Segment evidence review
8. Business model and GTM review
9. Entry MVP planning

## Workspace Output

This plugin writes workflow artifacts under `docs/track-workflow/`, including:

- `00-workflow-status.md`
- one Markdown file per stage
- YAML summaries per stage
- research artifacts under `docs/track-workflow/research/` for the segment research stage

## Install Or Reuse

1. Place this folder where Codex can load local plugins.
2. Install the plugin.
3. Invoke `b1-track-workflow-orchestrator` to start or resume the workflow.

## Note

This plugin packages the track-entry workflow only. It is separate from the `0-1 project start` workflow that writes to `docs/product-workflow/`.
