[Overview](../../README.md) · [User guide](README.md) · [简体中文](../zh/environment.md)

# Copy rules and skills between assistants

**Applying settings across assistants requires Pro access.** You can [compare project rules](rules.md) first.

To keep your working conventions when changing assistants, open **Agents → Sync rules & skills**. This changes the receiving assistant’s configuration. To transfer conversations, use [Copy chats](copy.md).

1. Select the source on the left and the destination on the right. Try one familiar skill first.
2. Open the list. Review **Rules file** and **Skills**, clearing unwanted items. Here the global rule will be appended to the existing `AGENTS.md`. A duplicate skill is marked **Already in target**.
3. Read the total and destination. When ready, click **Copy to Codex**. AgentFerry backs up before copying.
4. Inspect the additions under [Rules](rules.md) and [Skills](skills.md). Later edits on one side do not propagate automatically.

![One global rule and one skill will be copied from Claude to Codex. An existing skill is identified separately.](../images/en/environment.png)

**Only need a project-specific instruction?** Compare the project files first. Adding those instructions to global rules would affect unrelated projects.

---

[← Save prompts and turn them into a skill](prompts.md) · [User guide](README.md) · [Back up and restore selected items →](backup.md)
