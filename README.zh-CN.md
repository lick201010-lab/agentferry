<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" width="56" alt="AgentFerry">
  </picture>
</p>

<h1 align="center">AgentFerry</h1>

<h3 align="center">Claude 额度用完了？换 Codex 接着聊。</h3>

<p align="center">把刚才的本地对话带到 Codex，原文保留。也能从 Codex 带回 Claude。</p>

<p align="center">
  <a href="https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg"><strong>下载 Mac 版 0.7.6 ↓</strong></a> ·
  <a href="docs/zh/start.md">安装图解</a> ·
  <a href="docs/zh/README.md">使用手册</a> ·
  <a href="README.md">English</a>
</p>

<p align="center"><sub>Apple 芯片 · macOS 13 及以上 · 已签名并通过 Apple 公证 · <a href="https://downloads.agentferry.app/AgentFerry-Mac-0.7.6.dmg">官网备用下载</a></sub></p>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/0.7.6/zh/switch.png">
  <img src="docs/images/0.7.6/zh/demo.webp" width="100%" alt="在 AgentFerry 打开春日书店，选中 Codex，复制并核对一段 Claude 对话">
</picture>

<p align="center"><sub>春日书店 · 11 秒演示，等待已缩短</sub>　<a href="docs/zh/handoff.md">逐步看图解 →</a></p>

## 换了助手，它还记得最后那句吗？

你在给「春日书店」做首页。和 Claude 聊了半天，终于定好书单顺序。最后还多问了一句。

> **你**<br>这周没上新，怎么办？
>
> **Claude**<br>把店长推荐放到第一位，不留空白。

正要动手，Claude 的额度用完了。现在打开 Codex，怎么让它也知道这个例外？

在 AgentFerry 里打开 **春日书店 → 换个助手**，选 **Codex**。看一眼按钮下方的「首页书单排序」，确认就是刚才那段。等 Codex 手头的任务结束，再点 **交给 Codex**。它会先退出，再重新打开。

![春日书店项目中，Claude 和 Codex 各有一份首页书单排序，最后一句仍是没上新时把店长推荐放在第一位](docs/images/0.7.6/zh/both.png)

现在点开标着 **Codex** 的那一行。找到「不留空白」那句话，就能接着说了。

> **你**<br>就按刚才的来。顺便给没上新的那周补个测试。

[看看复制过去的原文](docs/zh/handoff.md) · [想多带几段？自己选范围](docs/zh/copy.md) · [想撤回这次复制？](docs/zh/undo.md)

免费版每月可直接复制 **3 段**。支持直接复制时，默认带最近一段。若看到「整理交接说明」，这次带过去的是摘要。运行中的任务、附件和项目源码需要另行处理。

## 今天打开 AgentFerry，是想接着做哪件事？

第一次打开，点 **查找我的项目**。以后回来，首页会优先提示可以找回的旧对话，平时则显示最近的项目。想原地接着聊，点 **在 Claude 继续** 就行。

![首页最近项目与换账号、换助手、换电脑三个入口](docs/images/0.7.6/zh/home.png)

### 换了 Claude 账号，昨天的对话去哪了？

先在 Claude 登录新账号，回到 **首页 → 换账号**。左边看旧账号和日期，右边看要接收的账号。拿不准时，点按钮下方的项目名，看看是哪几段。

等 Claude 回复结束，再点 **恢复到当前账号**。如果有对话没核对完整，先保留旧记录和备份。如果聊天只存在网页上，AgentFerry 就没法从这台 Mac 找回它。

[按图找回旧对话](docs/zh/accounts.md) · [怎么确认没漏掉最后几句？](docs/zh/checkup.md)

### 刚换了电脑，源代码拷过来了，对话呢？

在旧 Mac 点 **换电脑 → 旧电脑**，选好范围，给对话包设个密码。把它和项目文件夹一起带到新 Mac，再选 **换电脑 → 新电脑** 导入。**对话包不含项目源码。**

[两台电脑各点哪里](docs/zh/package.md) · [两台 Mac 经常轮着用？用自己的云盘传 Claude 对话](docs/zh/cloud.md)

### 一个叫「春日书店」，一个叫「首页改版」，其实是同一件事

在 **项目** 里打开「春日书店」，点 **合并同一项目的记录**。如果另一个项目里只有一段和书店有关，展开它，只勾那一段。其他聊天还留在原来的项目里。

| 想把相关的放在一起 | 想把没用的清出去 |
| --- | --- |
| [![展开项目，挑选其中的对话](docs/images/0.7.6/zh/group.png)](docs/zh/projects.md) | [![整理页列出三类候选记录](docs/images/0.7.6/zh/clean.png)](docs/zh/clean.md) |
| [合并项目](docs/zh/projects.md)方便一起看。要把正文带给对方，再用[换助手](docs/zh/handoff.md)。 | [整理](docs/zh/clean.md)会列出疑似重复、空白或未回复的对话。你勾选后才移除，项目文件保留。 |

## 「每条书评不超过 120 字」，还得每次都说吗？

把这句话写进「春日书店」的**项目规则**，就不用让其他项目也跟着限字数。先在 **规则与技能** 里选项目，再切换 Claude 和 Codex，看看谁的规则里还缺这一句。

![春日书店的 Claude 规则，展开后可见每条书评不超过 120 字](docs/images/0.7.6/zh/rules.png)

- **希望它一直记住的要求**，比如字数上限，放进[规则](docs/zh/rules.md)。[看看另一位助手缺什么](docs/zh/environment.md)。
- **希望它反复照着做的一套步骤**，比如读简介、提炼亮点、写短评，去[技能](docs/zh/skills.md)里管理。
- **偶尔想再用的一句话**，比如「推荐三本书，每本写一句推荐理由」，存成[提示词](docs/zh/prompts.md)。

这里显示的是本机配置。改完后，在助手里打开项目，试写一条书评，看看要求有没有生效。

## 常用入口

- **找到上次的工作**　[搜索对话](docs/zh/find.md) · [查看助手归属](docs/zh/agents.md) · [剩余额度](docs/zh/usage.md) · [在聊天框交接](docs/zh/chat.md)
- **动手前后**　[备份与恢复](docs/zh/backup.md) · [撤销操作](docs/zh/undo.md) · [常见问题](docs/zh/faq.md)
- **账号和帮助**　[登录与更新](docs/zh/settings.md) · [方案与价格](https://agentferry.app/pricing) · [隐私说明](https://agentferry.app/privacy) · [反馈问题](https://github.com/lick201010-lab/agentferry/issues/new/choose)

[**下载 Mac 版 0.7.6**](https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg) · [完整图文手册](docs/zh/README.md) · [校验值与更新记录](CHANGELOG.md) · [官网](https://agentferry.app/)

Windows 仅有[早期预览版](https://downloads.agentferry.app/AgentFerry-Windows.zip)，界面和功能与 Mac 版不同。AgentFerry 是闭源软件，GitHub 自动生成的 Source code 压缩包只含公开资料，不能安装应用。

<sub>图文和录屏来自 Mac 版 0.7.6 的隔离演示环境。项目、账号和对话均为虚构，退出和重开助手由演示环境模拟。</sub>
