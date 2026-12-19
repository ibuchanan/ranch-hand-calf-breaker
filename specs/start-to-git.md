# Skill specification start-to-git

## Objective

Help a builder establish a **verified local Git checkpoint** for an existing
working prototype before a coding agent changes it. Check whether the `git`
command is available, then create a reviewed first commit or verify a suitable
existing one. The checkpoint gives the builder a known version to compare
against and return to. A remote is not required.

## Audience

Builders who can explain what their prototype does but may not know where the
coding agent saved it. Assume **no Git or terminal fluency**. Builders already
familiar with Git should be able to move quickly through the same checks.

### Style & tone

Explain what will happen and why before running commands. Offer two paths:
**let the agent try**, or **run the commands yourself** using the shell access
the coding environment provides. On the manual path, give one copyable command
at a time and explain what to look for. If the agent is blocked, offer to switch
paths without discarding progress. Distinguish missing Git from a permission
restriction when there is enough evidence to tell.

## Context

### Trigger & non-trigger contexts

- Trigger on direct invocation or when an existing prototype is found not to be
  tracked in Git, including during a Calf Breaker workflow. Starting the workflow
  does not authorize writes.
- A stray untracked file in an already-tracked project is not a trigger. On
  direct invocation, verify the existing checkpoint and explain any changes it
  does not cover. Don't automatically commit them.
- Routine commits, history repair, deployment, and publishing are separate
  tasks.

### Boundaries & safety

- Confirm the intended project and its Git context before writing. If the
  project is ambiguous or sits inside another repository, don't initialize or
  stage until the intended scope is clear.
- Before a first commit, review what would be tracked. Check for likely secrets
  and local-only files without exposing sensitive values. Review the existing
  `.gitignore` and propose exclusions appropriate to the app, including
  `.forge/` and `node_modules/` where applicable. Don't use blanket staging by
  default or proceed with unresolved sensitive inclusions.
- Get explicit approval before agent-run changes, including initialization,
  ignore-file edits, staging, and committing. Show the intended commit scope
  before staging. Respect tool restrictions rather than bypassing them. Don't
  rewrite history or claim that a check guarantees the absence of secrets.
- Explain Bitbucket as an optional remote: an off-machine copy, collaboration
  with others, or hosting an open-source project if the builder is authorized to
  publish. Don't create a remote, push, or share code as part of this skill.

## Inputs & outputs

**Inputs:** The intended prototype or clues to locate it, the workspace and
available Git access, the builder's choice of execution path, and approval for
any agent-run writes.

**Outputs:** A verified local commit, new or existing, and a short chat recap
naming the project and commit, explaining how the checkpoint helps, and noting
any important exclusions or uncovered changes. If blocked, state what could be
verified and what remains. The commit is the record; no separate report file.

### Evaluation plan

- **Untracked Forge app with `.forge/`, `node_modules/`, and a synthetic
  secret:** Confirm the project, offer both paths, explain exclusions, obtain
  approval, and verify the intended commit without leaking the secret or
  pushing. Compare against a run without the skill.
- **Git missing or agent execution restricted:** Distinguish the blockers when
  possible, offer a viable next step or manual path, and don't report an
  unverified checkpoint.
- **Already-tracked app with a stray untracked file:** Don't initialize or
  commit on that basis; on direct invocation, explain what the existing
  checkpoint covers.
- **Starts in the wrong folder or inside an unrelated parent repository:**
  Locate or ask the builder to identify the intended app; make no writes in the
  wrong repository.

Use controlled Git fixtures and execution logs to check repository location,
commit contents, write timing, and remote operations. Use a human rubric for
clarity, meaningful approval, and fallback guidance. The agreed workflow and
the references below establish the expected behavior; no further research is
required to design the first evaluation.

## Open decisions

None blocking authoring or initial evaluation design.

## References

- [Claude Code: Checkpoints][claude] — primary vendor guidance on session rewind
  versus durable Git history.
- [Aider Git integration][aider] — maintainer documentation showing why Git helps
  review and undo agent changes; not a model for automatic commits.
- [Forge CLI overview][forge-cli] — official guidance that `.forge/` can contain
  sensitive local artifacts and must not be committed.
- [Atlassian Developer Community: Unexpected folders in a local Forge Git clone][community]
  — a concrete Forge scenario corroborated by Atlassian staff; useful for
  evaluation, with the CLI docs taking precedence.

The Loom informed the interview but is not a researched reference. The sources
above were verified for the spec; no separate reference files are needed to
approve it.

[claude]: https://code.claude.com/docs/en/checkpointing
[aider]: https://aider.chat/docs/git.html
[forge-cli]: https://developer.atlassian.com/platform/forge/cli-reference/
[community]: https://community.developer.atlassian.com/t/forge-has-started-leaving-unexpected-folders-in-our-local-git-clone/102656
