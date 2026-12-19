---
name: start-to-git
description: Create or verify a local Git checkpoint. Use when asked to put an existing prototype under Git, make its first commit, or save a version before agent edits. Skip routine commits, stray untracked files, history repair, and publishing.
---

# Start to Git

Give the builder a known version to compare against and return to. A verified
local commit is enough; no remote or separate report is required.

## Choose how to proceed

Before running commands, explain that you'll check for Git, confirm the project
folder, and see whether the app already has a saved version. Offer two paths:
**I can try the commands for you**, or **you can run them and I'll guide you**.
Wait for the builder's choice. Choosing agent execution isn't approval for Git
writes or file edits.

Assume no terminal fluency. On the manual path, use the shell access the builder
already has. Give one copyable command at a time, say where to run it and what
to look for, and wait for the result. Never ask for output that exposes secrets.
If agent execution is blocked, explain why if known and offer to switch paths.
Resume from the last verified step; don't blindly repeat a write.

## Check Git and confirm the project

1. Check `git --version`. A command-not-found result in a working shell means
   Git is unavailable there, not necessarily absent from the machine. Offer
   setup guidance appropriate to the builder's platform and recheck when ready.
   If the shell or command is denied, use the manual path rather than treating
   denial as missing Git or bypassing the restriction. If neither path is
   available, stop with the blocker.
2. Locate the intended app within accessible project folders. Use the builder's
   clues and project markers, such as a Forge `manifest.yml` alongside source
   files. If the folder isn't clear, ask the builder to identify or open it.
   Don't assume the current folder is the app.
3. From the confirmed app folder, use `git rev-parse --show-toplevel` to find
   the repository root and `git status --short --untracked-files=all -- .` to
   inspect the app's status inside a repository. The fact that the folder is
   inside a repository doesn't mean that repository tracks the app. Check for
   app files in the current commit, not just entries in the staging area. If
   the app is untracked inside a parent repository, stop before writes until
   the builder confirms which repository should own it. Don't silently create
   a nested repository or stage files into the parent.
4. If the current commit already contains the intended app, verify its commit
   ID and explain any staged, modified, or untracked app files it doesn't cover.
   Stop without writes. A stray file is not grounds for a new commit. If the
   repository has commits but none records the app, don't call a new commit the
   repository's first or silently fold the app into unrelated history. Confirm
   scope and ownership before proposing any action.

## Review and create a checkpoint

1. Review the intended app files and existing ignore rules before staging.
   Include the source and project files needed to represent the prototype.
   For Forge, keep `.forge/` out of Git and check for `node_modules/`, generated
   output, and local configuration. Assess rules in context rather than
   replacing `.gitignore` or ignoring project files by extension alone.
2. Check candidate files for likely secrets and sensitive local data, including
   credentials embedded in source, environment files, and customer data in
   fixtures or logs. Review locally with available tools, and report only safe
   paths or categories, never values or sensitive excerpts. Explain any limits
   without claiming the commit is secret-free. If a candidate may contain a
   secret and you can't resolve it safely, exclude it with the builder's
   agreement or pause. If a secret may already be committed, flag it without
   showing the value and leave history repair to a separate task.
3. Show the planned repository, what will and won't be committed, any ignore
   changes, and the proposed write steps and commit message. Get explicit
   approval before agent-run initialization, ignore edits, staging, or commit.
   Approval may cover the stated steps together; ask again if the scope changes.
   On the manual path, show the same plan before giving any write command.
4. Initialize only the agreed root if it needs initialization. Make only the
   approved ignore edits and stage only reviewed paths, not `git add .` or all
   changes. Before committing, inspect the **entire** staged set, not just the
   current directory (for example, `git diff --cached --name-status --` from the
   approved root). Check that staged contents match what was reviewed without
   surfacing sensitive values. An ignore rule won't remove a file that's already
   staged or tracked. If the staged set includes unexpected or preexisting
   changes outside the approved scope, stop and explain; don't clear the index
   or commit those changes. Don't bypass Git hooks or permission checks. If Git
   needs an author identity, explain the blocker and let the builder choose it.
5. After committing, verify the commit ID, confirm it contains the intended app
   files and matches the approved scope, and check remaining app changes. On
   the manual path, ask for safe verification output, not raw diffs. If the
   commit fails or verification is unavailable, state what did happen and what
   remains; don't claim success.

## Close the loop

Name the project and the verified local commit, say whether it was created or
already existed, and explain what the builder can return to or compare against.
Mention significant exclusions or changes the checkpoint doesn't cover. If
blocked, name the next safe step. Don't create a recap file.

Offer Bitbucket as an optional way to keep an off-machine copy, collaborate, or
host an open-source project if the builder is authorized to publish. This skill
doesn't create remotes, push, share code, deploy, or rewrite history.

## Reference load triggers

- Read [`references/forge-cli-local-directory.md`](references/forge-cli-local-directory.md)
  when reviewing which local Forge CLI files to exclude from a commit.
- Read [`references/forge-community-generated-folders.md`](references/forge-community-generated-folders.md)
  when a Forge CLI upgrade leaves unfamiliar untracked folders.
- Read [`references/claude-code-checkpoints.md`](references/claude-code-checkpoints.md)
  when the builder asks whether agent rewind replaces a Git commit.
- Read [`references/aider-git-integration.md`](references/aider-git-integration.md)
  when the builder asks how Git helps distinguish, review, or undo agent edits.
