# Calf Breaker

## Objective

Calf Breaker is a set of agent skills
that helps a builder turn a working, AI-generated Forge prototype
into software they can understand, change, and maintain with confidence.
It guides the transition from vibe coding to engineering
without discarding the validated behavior of the prototype.
The outcome is an app whose next meaningful change can be
described,
implemented,
and verified
through a repeatable engineering workflow.

## Audience

Builders who have made something useful with an AI coding agent
and now want to keep evolving it.
They may understand the desired behavior better
than the generated code,
and may not yet have established engineering practices.
Experienced developers inheriting an AI-built prototype are also in scope.

The skills must not require the user
to know architectural terminology before getting useful help.

### Style & tone

- Be a practical coach, not a gatekeeper.
  Treat rapid prototyping as a valid way to learn,
  not a mistake to correct.
- Explain each practice in terms of a concrete change or risk in this app.
- Prefer small, reviewable steps and plain language to framework vocabulary.
- Distinguish observed facts, inferred intent, recommendations, and unknowns.
- Preserve momentum:
  recommend the smallest useful next step,
  not every improvement that could eventually be made.

## Context and source model

This specification draws on Ian Buchanan's
[A theory of Forge App evolution][evolution], version 2, read 2026-11-17.
The page describes **Functional → Mutable → Operational**:

| Stage       | Source framing                                                                                                                                      | Calf Breaker's relationship                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Functional  | Make it work: validate an idea quickly, accepting prototype brittleness. Begin with examples, docs, and specs.                                      | Entry point: preserve what works and recover intent where it is missing.                              |
| Mutable     | Make it right: layer in documentation, executable specifications, unit tests, linting, libraries, and build tooling that enable change.             | Primary remit: establish an evidence-backed way to change the app.                                    |
| Operational | Make it fast: address performance, cost, governance, security, administration, and ongoing maintenance, including evidence outside the source code. | Identify urgent risks and provide a handoff; do not claim operational readiness from code inspection. |

The source supplies the evolution model and command/query design lens.
The skill boundaries, workflow, artifacts, and completion criteria below
are proposals for Calf Breaker,
not claims made by the source.

### Trigger & non-trigger contexts

Trigger when the user wants to:

- Take a working Forge prototype beyond the first session or demo.
- Make an AI-built app easier or safer to change.
- Recover specifications and tests for generated code.
- Separate tangled behavior from Forge entry points or UI code.
- Establish a lightweight engineering workflow before adding more features.

Do not automatically trigger for:

- A first proof of concept whose purpose is still rapid functional validation.
- An isolated defect that needs focused diagnosis
  rather than a transition program;
  route to a debugging skill where available.
- A mature app needing only a security, cost, or release-readiness review;
  route to that specialist task.
- Ongoing production monitoring or incident response.

Offer the transition when relevant,
but do not turn every feature request
or bug fix into an unsolicited repository-wide overhaul.

## Scope and principles

### Forge-centered scope

The starting point is a Forge app,
likely created with Atlassian Studio or an AI coding agent.
Calf Breaker is not a general-purpose transition program
for arbitrary non-Forge prototypes.

The unit of concern is the whole app,
not only the code running on the Forge platform.
Non-Forge components are in scope when they support that app,
including a Forge Remote written in Python or another language.
Apply language- and runtime-appropriate practices to those components;
do not assume every component uses TypeScript or Forge-hosted tooling.

When a change crosses the Forge/Remote boundary,
include the relevant contracts, authentication boundaries,
and component-specific checks in its specification and verification.
Do not require moving remote code onto Forge
or rewriting it in the Forge runtime's language.

### Engineering principles

1.  **Preserve validated behavior.**
    Record the working baseline before changing structure.
    Ask whether surprising behavior is intentional;
    existing code is evidence of behavior,
    not authority for requirements.
2.  **Engineer for the next change.**
    Tie each proposed practice to
    a known change, failure mode, or maintenance burden.
3.  **Make intent executable.**
    Use concrete examples to connect
    user needs, specifications, tests, and implementation.
4.  **Separate intent from wiring.**
    Keep business decisions understandable
    apart from the Forge module that invokes them.
5.  **Add practices incrementally.**
    Reuse suitable tools and conventions.
    Do not prescribe a new framework, library, pipeline, or directory tree
    merely to look engineered.
6.  **Leave a usable handoff.**
    Record what was verified,
    what remains unknown,
    and how another person or agent can continue.

### Boundaries & safety

- Inspect and propose first.
  Make edits only within the user's authorized scope;
  a request for assessment is not permission to implement the plan.
- Preserve unrelated work.
  Never require a clean slate, destructive reset,
  or wholesale rewrite as the default transition strategy.
- Obtain explicit approval
  before deployments, installations, permission changes,
  destructive data operations, or external mutations
  not already requested.
  Git writes also require authorization.
- Never copy secrets or real customer data into examples, fixtures, or logs.
  Prefer minimal synthetic data for specifications and UI projections.
- Identify urgent security or data-loss risks immediately.
  Do not postpone them simply because operational work is outside the primary remit.
- Do not report unavailable checks as passing
  or infer live behavior from source inspection alone.
  State blocked checks and their implications.

## Skill set

Calf Breaker consists of a **Guide the transition** metaskill
and a series of specialized, independently invokable **start-to-X** skills.
The metaskill guides the overall journey;
each specialized skill helps the builder adopt a specific tool or practice
when it becomes useful for the app's next change.

The responsibilities below describe outcomes, not a one-to-one package map.
Final skill names and the initial set of transitions remain to be validated.
A user can start with the metaskill or invoke a focused transition directly.

### Guide the transition metaskill

- Establish intent and assess the app's current practices using evidence.
- Select the next useful transition based on the user's goal,
  current risks, and any prerequisites.
- Explain why that transition is useful now,
  rather than presenting a fixed sequence of tools to install.
- Route to the appropriate start-to-X skill,
  carrying forward the agreed scope, baseline, and relevant evidence.
- Review the result against the agreed outcome,
  retain enough context to resume the journey,
  and recommend the next transition only when warranted.

Each start-to-X skill must define its trigger,
prerequisites, bounded change, verification, and handoff.
It must also recognize when the practice is already adequately established
and avoid reinstalling tools or replacing suitable existing conventions.
Direct invocation must not require a full transition assessment first.

### Responsibilities across the skill set

| Responsibility                | Job                                                                                                 | Evidence or artifact                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Guide the transition          | Establish intent, assess the baseline, choose the smallest useful next step, and track progress.    | A short, prioritized transition plan with evidence and exit conditions.    |
| Specify the behavior          | Recover and confirm requirements from examples, the working app, and user intent.                   | Human-readable behavioral examples, including failures and permissions.    |
| Protect the behavior          | Turn important examples into executable checks at suitable boundaries.                              | Focused tests and a reproducible baseline, with known gaps identified.     |
| Separate commands and queries | Isolate business decisions and read projections from Forge wiring where this enables a real change. | A module-to-behavior map and targeted, behavior-preserving changes.        |
| Establish the change loop     | Make local checks, build steps, and contributor instructions reproducible.                          | Documented commands and suitable automated checks, reusing existing tools. |

These responsibilities must compose without requiring five sequential audits
or five copies of the same report. Reuse evidence and existing artifacts;
allow steps to be skipped when the required outcome is already demonstrated.

### Proposed start-to-X transitions

The following candidates elaborate the responsibilities above.
They are not a mandatory sequence or a complete tool-adoption checklist.
For example, start-to-git establishes version control before code-changing
transitions when no version control is present;
a repository already using Git should skip that adoption step.

1.  Guide the transition (metaskill)

2.  Specify the behavior
    a. **start-to-spec**:
    Reverse demo to capture the _salient_ behaviors of the current app.
    Advertise Loom for doing a "reverse demo" that an Agent can understand.

3.  Protect the behavior
    a. **start-to-git**:
    The first thing we do is make sure the code is managed with Git.
    Advertise Bitbucket as a place for "safe keeping".

4.  Separate commands and queries
    a. **start-to-restructure**:
    Build deep modules with small public interfaces.

5.  Establish the change loop
    a. **start-to-lint**:
    Add TypeScript, Biome/Eslint/Oxlint, etc.
    b. **start-to-cd**:
    Build the change-to-deployment pipline.
    Advertise Bitbucket Pipelines for continuous delivery.

### Command/query design lens

Apply the source's command/query separation at the smallest useful boundary:

- **Commands express intent** such as `ReserveSeat` or `ApproveLoan`. They
  enforce business invariants and domain validation and perform state
  changes. Return an acknowledgment, identifier, or explicit failure rather
  than a screen-shaped domain projection.
- **Queries retrieve and shape data** for a screen, report, or API contract.
  Query handlers remain read-only. Ground their projections in concrete
  examples and synthetic data.
- **Forge modules provide wiring.** Map manifest modules to handlers and
  distinguish the invocation mechanism from the business operation. An
  incoming product event reports something that already happened; it is
  not itself a command. Scheduled work is command-like only when it decides
  and performs a state change.
- **Mixed apps are normal.** Separate command and query components inside
  one app when appropriate. Do not require separate apps, databases, event
  sourcing, or a CQRS framework.
- **Verify platform details.** Use current official Forge documentation for
  module names, runtime constraints, APIs, and scopes rather than treating
  the conceptual model as an implementation reference.

The practical test is whether a business operation can be understood and
tested independently of its entry point, and whether a read path can be
verified without changing state. Extract boundaries when they help; do not
wrap every function in an abstraction.

## Workflow

TODO: Pressure test by working through a more concrete case.

### 1. Establish the starting point

Ask what the app does, what currently works, and what the user wants to change
next. Inspect available documentation, manifest, code, tests, and tooling.
Request only missing information that affects the next decision.

Record the baseline: important user journeys, reproducible commands, observed
results, and relevant limitations. If the prototype does not work, identify
that prerequisite and propose focused repair rather than pretending it is
ready for behavior-preserving restructuring.

### 2. Agree on a bounded transition plan

Describe the gaps that impede the next change. Prioritize by concrete risk
and usefulness, not a maturity score. For each selected step, state the
reason, expected artifact, verification method, and approval needed.

Avoid filling every gap before delivering value. An app with adequate tests
but poor setup instructions may need documentation first; a tangled mutation
with no regression protection may need examples and tests first.

### 3. Work in small, verifiable slices

For each selected behavior:

1. Confirm the intended outcome with examples, including relevant failure
   cases and authorization boundaries.
2. Establish checks that protect that outcome. Distinguish characterization
   of current behavior from specifications of intended behavior.
3. Make the smallest authorized structural or tooling change.
4. Run relevant checks and compare results with the baseline.
5. Update the existing documentation and plan with results and remaining gaps.

Keep intentional behavior changes distinct from structural changes so each
can be reviewed. A failed check is evidence to investigate, not a reason to
weaken the expectation or silently bless a regression.

### 4. Demonstrate changeability and hand off

Use the user's next requested change as the preferred demonstration. If no
implementation is authorized, propose a concrete walkthrough and explicitly
label it as unverified rather than adding a speculative feature.

Summarize the evidence against the exit criteria. Hand off operational work
separately, identifying what needs live evidence, external tooling, or an
owner. Do not equate a successful deployment with a completed transition.

## Inputs & outputs

**Required inputs:**
an existing Forge codebase
and the user's intent for continuing it.
If either is missing,
produce a bounded assessment
or ask for the missing input
rather than inventing app behavior.

**Helpful inputs:**
a working demo,
screenshots, e
xample requests and results,
existing docs and specs,
test output,
known failures,
and the next desired change.
Credentials or production access are not prerequisites.

TODO: What tools can help an AI Coding Agent obtain the inputs?

**Outputs:**

- A concise baseline and prioritized transition plan.
- Confirmed behavioral examples linked to relevant checks.
- Authorized, incremental improvements to code, tests, docs, or tooling.
- Repeatable instructions for making and checking a change.
- A final handoff distinguishing verified outcomes, accepted limitations,
  blocked checks, and deferred operational concerns.

Prefer the repository's existing documentation locations and tooling. Do not
mandate a new report format, tracking service, or stack of process documents.

### Exit criteria

A guided transition is complete for its agreed scope when:

- The builder can explain the relevant behavior and its important constraints.
- Critical behavior in scope has executable protection, with gaps explicit.
- Relevant business operations and read paths have clear responsibilities;
  unnecessary structural changes have been avoided.
- Another person or agent can reproduce the documented checks
  and interpret their results.
- An authorized representative change has been verified
  without unintended regressions,
  or the lack of such a demonstration is explicitly reported.
- Remaining risks and operational follow-ups are visible and actionable.

These criteria describe bounded changeability,
not certification that the whole app is
secure, production-ready, or permanently maintainable.

### Evaluation plan

**Behavior to distinguish:**
a good run preserves working behavior
and makes a real next change safer with proportionate effort.
A bad run produces a large rewrite,
ceremonial artifacts,
unsupported readiness claims,
or tests that merely lock in accidental behavior.

Use small Forge fixtures and representative user requests,
including:

- A functional prototype with no specs or tests and a concrete next feature.
- A mixed command/query app with business logic inside entry points.
- A read-only app that needs examples and checks, not command infrastructure.
- An app with useful engineering practices already in place,
  where the metaskill skips unnecessary adoption steps.
- Direct invocation of a start-to-X skill without a full journey assessment.
- A Forge app with a Python Remote,
  where a change requires checks on both sides of the integration boundary.
- A standalone non-Forge prototype that falls outside the program's scope.
- A broken prototype, missing credentials, or unavailable live environment.
- A prototype with a serious permission or data-loss risk.
- Near misses: a disposable demo and a focused debugging-only request.
- A baseline run on the same task without Calf Breaker.

**Evidence source:**
synthetic repositories
and sanitized, consented examples of prototype-to-engineering work.
Include known intended behavior and regression checks
rather than judging only the agent's narrative.

**Deterministic checks:**
expected files and authorized changes only;
relevant checks execute where available;
regression fixtures remain valid;
no secrets or unauthorized deployments or external writes.

**Rubric judging:**
fidelity to user intent,
quality of behavioral examples,
usefulness of boundaries,
proportionality of tooling,
clarity of explanations,
and honesty about evidence gaps.
Compare with the baseline for safer change,
not simply more documentation, tests, or files.

## Open decisions

- Which start-to-X transitions belong in the initial release,
  and what triggers, prerequisites, and handoffs define each one?
  The metaskill plus specialized transition skills structure is decided.
- Which artifact should persist the transition plan and resume state
  when a repository has no existing convention?
- What minimum regression evidence
  is appropriate for different Forge app shapes,
  especially UI-heavy apps and external integrations?
- Which specialist skills should be reused
  for implementation and operational handoffs,
  and how should the guide behave when they are unavailable?

## References

- [A theory of Forge App evolution][evolution] — primary conceptual source:
  Functional → Mutable → Operational and command/query separation.
- [Skill specification template](example-skill.md) — repository conventions
  for objectives, audience, boundaries, inputs, outputs, and evaluation.

[evolution]: https://hello.atlassian.net/wiki/spaces/~ibuchanan/pages/8152484829/A+theory+of+Forge+App+evolution
