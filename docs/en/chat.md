[Overview](../../README.md) · [User guide](README.md) · [简体中文](../zh/chat.md)

# Send a handoff from chat

[Connect both assistants](connect.md) on **the same Mac under the same macOS user**. Project names can differ. This example starts in Claude and ends in Codex. The reverse works too.

## Preview in the original Claude chat

> Use AgentFerry to prepare a handoff of Spring Books to Codex. Include progress, the next task and the rules to keep. Preview only. Do not send.

If the preview is right, ask Claude to start the handoff. Check the project, recipient and contents in the local confirmation window. A waiting status means the summary is available for pickup.

## Start a new chat in Codex

> Use AgentFerry to pick up my last project. Repeat the next step and wait for my approval before making changes.

One pending summary is claimed directly. If there are several, choose by name, source and time. You can type “Pick up the second one” if the list is not clickable. Check what Codex received.

![Built-in Spring Bookshop example with progress and a handoff button](../images/en/demo.png)

## More controls in the card

- Open a project to see its current chat and progress. Check whether the count refers to checklist items or completed conversations.
- Use **…** to switch projects, choose a chat or inspect a repository. Try “Show just my branch and the names of changed files.” With confirmation, the assistant can create a local branch at the current commit. It does not switch, merge, commit or push.
- Under **Other tools**, compare global rules, toggle skills or run a backup with existing settings. Review the destination and scope before copying a chat. Upload works with the current Claude account and an encrypted sync folder. Use the desktop app to download. Action previews expire after two minutes. Preview again if needed.
- If your client cannot embed the card, ask “Open the AgentFerry panel in a local window” or use the desktop app.

## How long does a handoff last?

A summary can be claimed once and expires after 24 hours. The sender can withdraw it before pickup. If the result is unclear, check the confirmation window and refresh the status before sending again.

Only the approved summary crosses over. Files, full chat history and later changes stay separate. Pending summaries are stored locally in plain text. A different account in the destination assistant under the same macOS user may also claim them. Expired records are cleared on the next access. Leave out credentials and customer data. Withdrawing cannot erase content already saved by a chat platform.

---

[← Connect Claude Desktop and Codex](connect.md) · [User guide](README.md) · [Keep your chats when switching Claude accounts →](accounts.md)
