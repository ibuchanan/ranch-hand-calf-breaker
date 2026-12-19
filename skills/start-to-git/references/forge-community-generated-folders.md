---
okf_version: "0.2.0"
type: Source Summary
title: "Forge Community example: generated local folders"
description: "Shows how a Forge upgrade surfaced ephemeral directories in Git status."
sources:
  - id: forge-community-generated-folders
    resource: "https://community.developer.atlassian.com/t/forge-has-started-leaving-unexpected-folders-in-our-local-git-clone/102656"
    title: "Forge has started leaving unexpected folders in our local git clone"
    last_modified: "2026-10-12"
    author: "human:scottohara"
  - id: forge-community-staff-follow-up
    resource: "https://community.developer.atlassian.com/t/forge-has-started-leaving-unexpected-folders-in-our-local-git-clone/102656/5"
    title: "Atlassian staff follow-up on Forge tunnel output"
    last_modified: "2026-10-12"
    author: "human:HeyJoe"
generated:
  by: agent:rovo
  at: "2026-12-19T15:10:23Z"
---

## Community example

A developer reported unexpected untracked directories after upgrading Forge
packages. Atlassian staff confirmed that the reported local artifacts were
short-lived and should stay out of source control. The October 2026 follow-up
said that the CLI release consolidated tunnel-related output under `.forge/`.

Use the thread as an example of why an unfamiliar untracked directory should be
reviewed rather than automatically staged. The older directory locations are
historical context, not a universal ignore list. For the current rule, use the
[Forge CLI reference summary](forge-cli-local-directory.md), which takes
precedence over the discussion.
