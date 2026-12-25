# AgentFerry · Release notes / 更新记录

[English guide](docs/en/README.md) · [中文手册](docs/zh/README.md) · [Releases](https://github.com/lick201010-lab/agentferry/releases)

## 0.7.6 · 2026-12-24

[Download for Mac · 下载 Mac 版 0.7.6](https://downloads.agentferry.app/AgentFerry-Mac-0.7.6.dmg) · Apple silicon · macOS 13+

- Check which Claude account will receive a restore. The app reports chats it cannot verify.
- Switch assistants with the most recent conversation or choose a wider scope. Free includes three direct chat copies per month.
- Find quota in the sidebar. Review cleanup candidates before removing them.

- 换 Claude 账号前核对接收方，未核对完整的记录会单独提示。
- 换助手默认带最近一段对话，也可以调整范围。免费版每月可直接复制 3 段。
- 侧栏可查看剩余额度。整理时先核对候选记录，再决定移除哪些。

**AgentFerry-Mac-0.7.6.dmg** · SHA-256

~~~text
23144cdc8989a10af5303b76a231802028b897749c34794dc86e1da9217d5719
~~~

## 0.7.2 · 2026-12-14

[Download for Mac · 下载 Mac 版](https://downloads.agentferry.app/AgentFerry-Mac-0.7.2.dmg) · Apple silicon · macOS 13+

The installer is signed and notarized. Use the DMG link above. GitHub’s automatic Source code archives contain the public guides and images.

安装包已签名并通过 Apple 公证。请用上面的 DMG 链接安装。GitHub 自动生成的 Source code 压缩包里是公开文档和图片等内容。

**AgentFerry-Mac-0.7.2.dmg** · SHA-256

```text
c27b2ab12b14b2612fdfd2d88686f159c66485b3a3da0aa5f2a548655de1cc93
```

- Home shows your latest project and the assistant that can continue it. Switching accounts, copying chats and moving computers have separate entry points.
- Connect Claude Desktop and Codex from Agents. Supported chat clients can show project progress and handoff previews. Changes require local approval.
- Long email addresses stay clear of the progress ring during account transfers.
- Fixed backup retention when multiple backups finish in the same second.

- 首页直接显示最近的项目和接手的助手。换账号、复制对话和换电脑各有独立入口。
- 在「助手」里按需连接 Claude Desktop 和 Codex。在支持面板的聊天窗口可以查看项目进度、预览交接。写入操作仍需本人在本机确认。
- 换账号时，长邮箱不再与同步进度圈重叠。
- 修复同一秒连续备份时可能提前清理较新备份的问题。

[Hand off in chat](docs/en/chat.md) · [聊天交接](docs/zh/chat.md) · [Backup](docs/en/backup.md) · [备份与恢复](docs/zh/backup.md)

## 0.7.1 · 2026-12-12

- The trial feedback link shows when you can claim seven more days. Dismissing the reminder keeps it from reopening on startup.
- 试用开始后就能查看「反馈再领 7 天」的开放时间。主动关闭提醒后，启动时不再弹出。

## 0.7.0 · 2026-12-12

- Distinguish projects with the same name and retry only failed copies. Review skill permissions before replacing a version and restore the previous version from Undo history.
- Edit rule differences, retry incomplete security scans and reach more controls in narrow windows.
- 搬家可区分同名项目，重试只处理失败项。替换技能前检查权限，撤销可恢复旧版。
- 支持手动编辑规则差异、重新扫描未完成的安全检查。优化窄窗口和深色模式下的操作。

[Earlier releases / 更早版本](https://github.com/lick201010-lab/agentferry/releases)
