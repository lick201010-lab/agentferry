<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" width="56" alt="AgentFerry">
  </picture>
</p>

<h1 align="center">AgentFerry</h1>

<h3 align="center">Hit your Claude limit? Continue in Codex.</h3>

<p align="center">Bring a local Claude chat into Codex, or take a Codex conversation back to Claude.</p>

<p align="center">
  <a href="https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg"><strong>Download Mac 0.7.6 ↓</strong></a> ·
  <a href="docs/en/start.md">Install</a> ·
  <a href="docs/en/README.md">Guide</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center"><sub>Apple silicon · macOS 13+ · Signed and notarized · <a href="https://downloads.agentferry.app/AgentFerry-Mac-0.7.6.dmg">Mirror on agentferry.app</a></sub></p>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/0.7.6/en/switch.png">
  <img src="docs/images/0.7.6/en/demo.webp" width="100%" alt="Open Spring Books in AgentFerry, select Codex, then copy and verify a Claude chat">
</picture>

<p align="center"><sub>11s demo · wait shortened</sub> · <a href="docs/en/handoff.md">Step-by-step guide →</a></p>

## Did the last detail make it?

You’re building the homepage for Spring Books. You and Claude have finally settled on a layout. Then you think of one last question.

> **You**<br>What if there are no new books this week?
>
> **Claude**<br>Show staff picks first. Leave no gap.

You hit your Claude limit just as you’re ready to build. How much of that conversation will you have to explain to Codex?

In AgentFerry, open **Spring Books → Switch assistant** and choose **Codex**. Look for “Homepage book order” under the button. Let any active Codex tasks finish, then click **Hand to Codex**. AgentFerry quits and reopens Codex.

![Spring Books lists Homepage book order under Claude and Codex. The last reply still says to put staff picks first and leave no gap.](docs/images/0.7.6/en/both.png)

Open the **Codex** row and look for “Leave no gap.” Once you see it, your next message can be this short.

> **You**<br>Let’s do that. Add a test for a week with no new releases, too.

[Read the copied chat](docs/en/handoff.md) · [Take more than one conversation](docs/en/copy.md) · [Undo a copy](docs/en/undo.md)

Free includes **three direct chat copies per month**. Direct copying starts with the latest supported chat. If you see “Write the note”, that option prepares a brief. Handle active tasks, attachments and source files separately.

## Where did you leave off?

On first launch, click **Find my projects**. Home shows earlier chats that may need restoring, or your most recent project. If you’re sticking with Claude, click **Continue in Claude**.

![Home with recent work and options for switching accounts, assistants and computers](docs/images/0.7.6/en/home.png)

### New Claude account. Where’s yesterday’s work?

Sign in to your new account in Claude, then open **Home → Switch account**. Check the earlier account and date on the left and the receiving account on the right. Click the project name below the button to see what’s included.

Let Claude finish replying before you choose **Restore to this account**. If any chats cannot be verified, keep the originals and backups. A local scan cannot recover chats that exist only on the web.

[Recover earlier chats](docs/en/accounts.md) · [Check that the last few messages arrived](docs/en/checkup.md)

### Your code made it to the new Mac. What about the chats?

Choose **Switch computer → Old computer**, select your chats and set a file password. Take the package and your project folders to the new Mac. Choose **Switch computer → New computer** to import. **A chat package does not contain your source files.**

[What to do on each Mac](docs/en/package.md) · [Use your cloud drive for recurring Claude transfers](docs/en/cloud.md)

### “Spring Books” and “Homepage redesign” are the same project

Open Spring Books in **Projects** and choose **Group related chats**. If only one chat in the other project belongs to the bookstore, expand it and select just that chat. Leave everything else where it is.

| Bring related work together | Clear out clutter |
| --- | --- |
| [![Select individual chats inside a project](docs/images/0.7.6/en/group.png)](docs/en/projects.md) | [![Three categories to review before removing anything](docs/images/0.7.6/en/clean.png)](docs/en/clean.md) |
| [Group projects](docs/en/projects.md) to view them together. Use [Switch assistant](docs/en/handoff.md) to copy a transcript. | [Clean up](docs/en/clean.md) suggests duplicates, empty chats and unanswered messages. You choose what goes. Project files stay put. |

## How often do you have to say “Keep reviews under 120 words”?

Save it as a **project rule** for Spring Books so the limit stays out of your other projects. Choose the project under **Rules & skills**, then switch between Claude and Codex to see which assistant still needs that instruction.

![Spring Books with the 120-word review rule expanded for Claude](docs/images/0.7.6/en/rules.png)

- **An instruction that should stick**, like the word limit, belongs in [Rules](docs/en/rules.md). [Check what the other assistant is missing](docs/en/environment.md).
- **A workflow you repeat**, like reading a synopsis, picking a highlight and drafting a review, belongs in [Skills](docs/en/skills.md).
- **A line you’ll want again**, like “Recommend three books. Give one reason for each,” makes a useful [prompt](docs/en/prompts.md).

These are local settings. Open the project in the assistant and ask for a sample review to check that the rule took effect.

## Quick links

- **Find your work**　[Search chats](docs/en/find.md) · [Find an assistant](docs/en/agents.md) · [Remaining quota](docs/en/usage.md) · [Pass a brief in chat](docs/en/chat.md)
- **Before and after a change**　[Back up and restore](docs/en/backup.md) · [Undo](docs/en/undo.md) · [FAQ](docs/en/faq.md)
- **Account and help**　[Sign in and update](docs/en/settings.md) · [Plans](https://agentferry.app/pricing) · [Privacy](https://agentferry.app/privacy-en) · [Report an issue](https://github.com/lick201010-lab/agentferry/issues/new/choose)

[**Download for Mac 0.7.6**](https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg) · [Illustrated guide](docs/en/README.md) · [Checksum and release notes](CHANGELOG.md) · [Website](https://agentferry.app/)

Windows has an [early preview](https://downloads.agentferry.app/AgentFerry-Windows.zip) with different features and screens. AgentFerry is closed source. GitHub’s automatic Source code archives contain public documentation and cannot install the app.

<sub>Recorded in an isolated Mac 0.7.6 demo with fictional projects, accounts and messages. The demo simulates quitting and reopening assistants.</sub>
