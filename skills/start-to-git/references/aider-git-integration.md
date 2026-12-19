---
okf_version: "0.2.0"
type: Source Summary
title: "Aider Git integration and reviewable changes"
description: "Shows how separate Git commits make agent changes easier to review and undo."
sources:
  - id: aider-git-integration
    resource: "https://aider.chat/docs/git.html"
    title: "Git integration"
    author: "org:Aider"
generated:
  by: agent:rovo
  at: "2026-12-19T15:10:23Z"
---

## Guidance

Aider's documentation explains that Git history helps builders review or undo
agent edits and manage a series of changes on a branch. Aider can record
preexisting edits separately from its own changes, making it easier to tell
which work came from the builder and which came from the agent.

For `start-to-git`, use this as an example of why it helps to record a known
baseline before agent edits. Aider's automatic commits are product-specific;
they do not justify staging or committing without the builder's approval.
