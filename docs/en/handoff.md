[Home](../../README.md) · [User guide](README.md) · [简体中文](../zh/handoff.md) · [Download for Mac 0.7.6](https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg)

# Continue a Claude chat in Codex

Spring Books normally shows new releases first. This week there are none. You just worked out a solution with Claude and want Codex to implement it.

> **You**<br>What if there are no new books this week?
>
> **Claude**<br>Show staff picks first. Leave no gap.

## Find the right conversation

1. Open **Projects → Spring Books**. Check **Last activity**. For an earlier conversation, open that specific row under **Chats**.
2. Choose **Switch assistant** and select **Codex**. Read the source on the left and the destination on the right. The line under the button should say “Spring Books, Homepage book order”.

![Claude on the left, Codex selected on the right, and the chat title below the action](../images/0.7.6/en/switch.png)

3. Keep **This chat** for your first transfer. To take more, [change the scope](copy.md). Let Codex finish any active tasks and save your work before choosing **Hand to Codex**. AgentFerry quits and reopens the receiving app.
4. Wait for verification. Look for “1 chat copied to Codex”.

![One chat copied to Codex with the original retained](../images/0.7.6/en/copied.png)

## Two rows have the same title. Which one do I open?

Return to **Projects → Spring Books**. Both rows say “Homepage book order”. The Claude row holds the original. Open the **Codex** row to inspect the copy.

![The same title under Claude and Codex in Spring Books](../images/0.7.6/en/both.png)

Check the last exchange. “Leave no gap” is the detail you wanted to keep.

![The local Codex copy in AgentFerry includes the last question and reply](../images/0.7.6/en/received.png)

Now open the conversation in Codex. Try asking “With no new releases, what goes at the top of the homepage? Leave the code alone for now.” Check the answer before asking for changes. If messages are missing, keep both versions and [check the transfer](checkup.md).

**Seeing “Write the note”?** That option prepares a brief to pass along. It does not put the original conversation in the other assistant. If a reply is in progress, let it finish and check again. Direct copying requires supported, readable local records.

For the reverse trip, start with a Codex conversation and choose Claude. Handle attachments, running processes and source files separately.

---

[Back to the guide](README.md) · [Report an issue](https://github.com/lick201010-lab/agentferry/issues/new/choose)
