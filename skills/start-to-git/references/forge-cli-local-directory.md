---
okf_version: "0.2.0"
type: Source Summary
title: "Forge CLI local directory and source control"
description: "Explains why the CLI-managed .forge directory must stay out of Git."
sources:
  - id: forge-cli-local-directory
    resource: "https://developer.atlassian.com/platform/forge/cli-reference/"
    title: "Forge CLI overview"
    author: "org:Atlassian"
generated:
  by: agent:rovo
  at: "2026-12-19T15:10:23Z"
---

## Guidance

Atlassian says not to commit `.forge/`. The Forge CLI can create this directory
in the app root for tunneling, packaging inspection, and other local work. It
can contain generated code, cache data, resolved app configuration, and
credentials or authentication tokens. The contents can vary by CLI version and
features used.

Before the first commit, check whether `.gitignore` already excludes `.forge/`
and propose adding the rule if needed. Verify the proposed commit excludes the
directory without printing its contents or sensitive values. Do not remove
local files just to keep them out of Git.

An ignore rule does not untrack files or remove them from history. If credentials
may already have been committed, flag the concern without revealing values and
refer the builder to credential rotation or revocation and separate remediation.
History repair is not part of `start-to-git`.
