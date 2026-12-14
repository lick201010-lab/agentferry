<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" width="64" alt="AgentFerry">
  </picture>
</p>

<h1 align="center">AgentFerry</h1>

<p align="center"><strong>同一个项目，从 Claude 交给 Codex</strong></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="docs/zh/README.md">使用手册</a> ·
  <a href="docs/zh/faq.md">常见问题</a> ·
  <a href="CHANGELOG.md">更新记录</a>
</p>

<p align="center">
  <a href="https://downloads.agentferry.app/AgentFerry-Mac-0.7.2.dmg"><strong>下载 Mac 版 0.7.2</strong></a>
  &nbsp; · &nbsp;
  <a href="https://agentferry.app/">官网</a>
</p>

AgentFerry 把不同编程助手的对话按项目放在一起。你可以回到原来的对话，也可以选另一位助手，先看它会收到什么，再决定是否交接。

![春日书店项目首页，最近的 Claude 对话可以交给 Codex](docs/images/zh/home.png)

## 从 Claude 换到 Codex

假设你在做「春日书店」。Claude 已经给结账页加了优惠券，接下来你想让 Codex 补一条过期测试。

1. 打开项目，选中 Claude 的「给结账页增加优惠券」。
2. 点 **交给别的助手**，选 Codex，预览进度和下一步。只想体验的话，打开 **助手 → 连接助手 → 试用示例**。
3. 核对说明后，在 Codex 里确认发送。两个助手的对话可以归到同一个项目里。

<img src="docs/images/zh/review.png" width="404" alt="交接预览显示已接入优惠券，还差一条过期测试">

[看完整交接教程](docs/zh/handoff.md) · [在 Claude 和 Codex 的聊天框里交接](docs/zh/chat.md)

## 按你要做的事找教程

| 我想做什么 | 操作说明 |
|---|---|
| 第一次打开 AgentFerry | [安装](docs/zh/start.md) · [把对话归到项目](docs/zh/projects.md) · [找回之前的对话](docs/zh/find.md) |
| 查看各助手的剩余额度 | [助手列表](docs/zh/agents.md) · [查看额度和校准](docs/zh/usage.md) |
| 在聊天里打开项目面板 | [连接 Claude Desktop 和 Codex](docs/zh/connect.md) · [交接和查看仓库](docs/zh/chat.md) |
| 把已有的对话带过去 | [换 Claude 账号](docs/zh/accounts.md) · [复制到另一位助手](docs/zh/copy.md) |
| 换电脑 | [使用同步包](docs/zh/package.md) · [用自己的云盘](docs/zh/cloud.md) |
| 让助手遵守相同的项目要求 | [对比 CLAUDE.md 和 AGENTS.md](docs/zh/rules.md) · [同步规则与技能](docs/zh/environment.md) |
| 复用常用的工作步骤 | [管理技能](docs/zh/skills.md) · [保存提示词、组成技能](docs/zh/prompts.md) |
| 检查数据或恢复内容 | [体检](docs/zh/checkup.md) · [自动备份与恢复](docs/zh/backup.md) · [撤销记录](docs/zh/undo.md) |
| 登录、试用或更新 | [账号与设置](docs/zh/settings.md) · [会员方案](https://agentferry.app/pricing) |

## 下载与数据说明

- **Mac** 需要 Apple 芯片和 macOS 13 或更高版本。安装包已签名并通过 Apple 公证。[核对安装包和版本](CHANGELOG.md)。
- **Windows** 版仍在测试。请以[正式发布页](https://github.com/lick201010-lab/agentferry/releases)为准。
- **数据** 来自受支持助手在本机保存的记录。交接摘要、复制记录和云盘同步的范围不同。使用聊天连接时，助手服务可能处理工具返回的信息。项目源码请单独备份。[隐私说明](https://agentferry.app/privacy)
- **配图** 使用 0.7.2 的真实界面和虚构数据，专业版交接画面取自同版测试环境。不同助手支持的操作不同，桌面交接需要专业版权益。

[中文使用手册](docs/zh/README.md) · [常见问题](docs/zh/faq.md) · [反馈问题](https://github.com/lick201010-lab/agentferry/issues/new/choose)

<sub>AgentFerry 为闭源软件。这里公开的是产品说明、教程、版本记录和问题反馈。GitHub 自动生成的 Source code 压缩包无法安装应用。相关名称与标志归各自所有者所有。</sub>
