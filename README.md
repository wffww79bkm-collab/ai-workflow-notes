# AI Workflow Notes

Practical notes, tested fixes, and lessons learned from working with AI tools.

## 2026-12-31 — Restoring missing Codex thread tools in Dot on Windows

### Problem

Dot could no longer access native Codex thread tools, even though the tools still worked in an ordinary local Codex conversation.

### What worked on my PC

1. Open Windows **Settings**.
2. Go to **Apps → Installed apps**.
3. Search for **ChatGPT**.
4. Open **Advanced options**.
5. Scroll down to the **Reset** section and click **Repair**.

**Important: Click Repair, not Reset.**

### Result

After the repair, the native Codex thread tools were available again. Reading local threads and sending a message to an existing local thread worked successfully. No reinstall was needed.

This is a fix that worked on my machine, not a confirmed universal cause or solution.

Related discussion: [openai/codex #50982](https://github.com/openai/codex/issues/50982#issuecomment-8234161063).
