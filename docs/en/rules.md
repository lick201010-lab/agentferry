[Overview](../../README.md) · [User guide](README.md) · [简体中文](../zh/rules.md)

# Compare CLAUDE.md and AGENTS.md

You can view and edit individual rule files for free. **Appending project rules across assistants requires Pro access.**

Spring Books requires a regression test for every coupon change. Claude has the instruction in its project file. Codex is missing it. Decide whether both assistants should follow it.

1. Open **Agents → Rules**. Scroll to **Projects**, find Spring Books and click **Compare** next to **The two files differ**.
2. Read the source and the proposed destination. This instruction comes from `CLAUDE.md` and would go into Codex’s `AGENTS.md`.
3. To share it, select **Append to Codex**, check the wording and count, then click **Append 1 rule**. For an intentional difference, choose **Keep separate**.
4. Compare again and inspect the project file. If you use Git, review the diff for duplicate or contradictory instructions before committing.

![The project comparison shows a coupon test rule from Claude and a choice to append it to Codex](../images/en/compare.png)

## One folder or every project?

Files under **Projects** apply to the corresponding folder. **Review additions** and **Rule files** at the top concern global instructions. Keep bookstore-specific requirements in the bookstore folder.

## Restore a previous version

Open the rule file and check **Versions** in the editor. Save any recent edits you want to keep, then choose **Restore** next to the right timestamp. Check the contents again. If `CLAUDE.md` only points to `AGENTS.md`, use **Open AGENTS.md** to inspect the shared instructions.

## Convert a rule file

Choose **Convert rules**, select a supported direction such as Cursor → Claude Code, then choose the file and read the preview. Conversion handles always-on rules and leaves the original unchanged. Review conditional instructions separately.

![The rule converter shows the direction and a file picker](../images/en/convert.png)

---

[← Read limits and set alerts](usage.md) · [User guide](README.md) · [Review and install missing skills →](skills.md)
