<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
    <img src="assets/mark-light.svg" width="64" alt="AgentFerry">
  </picture>
</p>

<h1 align="center">AgentFerry</h1>

<p align="center"><strong>Pick up in Codex where Claude left off</strong></p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="docs/en/README.md">User guide</a> ·
  <a href="docs/en/faq.md">FAQ</a> ·
  <a href="CHANGELOG.md">What's new</a>
</p>

<p align="center">
  <a href="https://downloads.agentferry.app/AgentFerry-Mac-0.7.2.dmg"><strong>Download for Mac · 0.7.2</strong></a>
  &nbsp; · &nbsp;
  <a href="https://agentferry.app/">Website</a>
</p>

AgentFerry groups chats from your coding assistants by project on your Mac. Reopen the original conversation, or choose another assistant and preview what it will receive.

![Spring Books on Home with the latest Claude chat and a Hand off to Codex button](docs/images/en/home.png)

## From Claude to Codex

Claude added coupons to the Spring Books checkout. You want Codex to test what happens when a coupon expires.

1. Open the project and select the Claude conversation **Add coupons to checkout**.
2. Choose Codex and preview the handoff. To explore with sample data, try **Agents → Connect assistants → Try example**.
3. Review the note and send the prompt in Codex. You can group both conversations in the same project.

<img src="docs/images/en/review.png" width="404" alt="The handoff preview shows that checkout accepts coupons and the expiry test is still open">

[Follow the desktop walkthrough](docs/en/handoff.md) · [Hand off from inside a chat](docs/en/chat.md)

## Pick a task

| I want to… | How to do it |
|---|---|
| Get started | [Install](docs/en/start.md) · [Group chats by project](docs/en/projects.md) · [Find a conversation](docs/en/find.md) |
| Check remaining usage | [See my assistants](docs/en/agents.md) · [Read limits and calibrate](docs/en/usage.md) |
| Use the project panel in chat | [Connect Claude Desktop and Codex](docs/en/connect.md) · [Hand off and inspect a repository](docs/en/chat.md) |
| Keep chat history | [Switch Claude accounts](docs/en/accounts.md) · [Copy chats](docs/en/copy.md) |
| Move to another computer | [Use a sync package](docs/en/package.md) · [Use my cloud drive](docs/en/cloud.md) |
| Share project instructions | [Compare CLAUDE.md and AGENTS.md](docs/en/rules.md) · [Copy rules and skills](docs/en/environment.md) |
| Reuse a workflow | [Manage skills](docs/en/skills.md) · [Save prompts and build a skill](docs/en/prompts.md) |
| Check and recover data | [Checkup](docs/en/checkup.md) · [Backup and restore](docs/en/backup.md) · [Undo history](docs/en/undo.md) |
| Sign in, try Pro or update | [Account and settings](docs/en/settings.md) · [Plans](https://agentferry.app/pricing) |

## Availability and data

- **Mac** requires Apple silicon and macOS 13 or later. The installer is signed and has passed Apple notarization. [Verify the installer and version](CHANGELOG.md).
- **Windows** is in testing. Check [Releases](https://github.com/lick201010-lab/agentferry/releases) for availability.
- **Data** comes from local records in supported assistants. Handoffs, chat copies and cloud transfers include different material. Connected chat providers may process tool results. Back up source files separately. [Privacy policy](https://agentferry.app/privacy-en)
- **Screenshots** show 0.7.2 with fictional data. Pro handoff screens come from a test setup of the same version. Features vary by assistant. Desktop handoff requires Pro access.

[User guide](docs/en/README.md) · [FAQ](docs/en/faq.md) · [Report an issue](https://github.com/lick201010-lab/agentferry/issues/new/choose)

<sub>AgentFerry is closed-source. This repository contains public guides, release notes and the issue tracker. GitHub’s automatic Source code archives cannot install the app. Names and logos belong to their respective owners.</sub>
