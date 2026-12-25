[Home](../../README.md) · [User guide](README.md) · [简体中文](../zh/rules.md) · [Download for Mac 0.7.6](https://github.com/lick201010-lab/agentferry/releases/download/v0.7.6/AgentFerry-Mac-0.7.6.dmg)

# Compare project rules across Claude and Codex

1. In **Rules & skills**, choose the project in the top-right menu. Choose **Assistant defaults** for general instructions. Check the scope before editing.
2. Select **Claude → Rules** and expand it. Here, the short review requirement belongs to Spring Books. Select **Codex** to read its rules for the same project.

![Claude rules for Spring Books expanded](../images/0.7.6/en/rules.png)

3. Choose **Manage Rules**. Check the filename first. Claude uses CLAUDE.md and Codex uses AGENTS.md. Edit the relevant lines and click **Save rules**. Use **History** when available to restore an earlier version.
4. Reopen the project in the assistant and confirm that it loaded the rule. **Configured** reports what is on disk.

![Check the assistant, project and filename before saving](../images/0.7.6/en/rule-edit.png)

To add instructions missing from another assistant, see [Fill missing rules and skills](environment.md).

---

[Back to the guide](README.md) · [Report an issue](https://github.com/lick201010-lab/agentferry/issues/new/choose)
