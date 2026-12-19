---
okf_version: "0.2.0"
type: Source Summary
title: "Claude Code rewind and Git checkpoints"
description: "Distinguishes agent session recovery from durable Git history."
sources:
  - id: claude-code-checkpoints
    resource: "https://code.claude.com/docs/en/checkpointing"
    title: "Checkpointing"
    author: "org:Anthropic"
generated:
  by: agent:rovo
  at: "2026-12-19T15:10:23Z"
---

## Guidance

Anthropic describes Claude Code checkpoints as quick, session-level recovery,
not a substitute for version control. Rewind does not track files modified only
by shell commands. That limitation describes Claude Code, not every agent.

For `start-to-git`, explain that a local commit records the selected project
files in Git history, independently of the coding-agent session. It gives the
builder a known version to compare against and return to. It does not cover
files or external state that were never committed, and it is not an off-machine
backup.
