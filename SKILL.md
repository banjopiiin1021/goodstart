---
name: good-start-skill
description: Scaffold and enforce a docs-first AI native project system when starting or restructuring a vibe-coding project. Use this skill whenever the user asks for a good start to a new AI project, wants to create/init/bootstrap a project, start coding from scratch, add project documentation rules, define CLAUDE.md or AGENTS.md, set up specs/plans/ADR/workflows/tests/logs, or turn a demo chain into a recoverable and verifiable system.
---

# Good Start Skill

Use this skill to force a new project onto a docs-first path before implementation drifts into scattered prompts, hidden assumptions, and untraceable runtime behavior.

The point is not to make the repo document-heavy.
The point is to make the repo truth-heavy.

## Goal

When this skill triggers, Codex should leave behind a reusable project documentation system that covers:

- agent behavior contracts
- requirement and rollout documents
- architecture and decision records
- execution workflows and reusable skills
- test, guide, interface, and log surfaces
- post-change summaries, changelog entries, and bugfix notes
- runtime recovery, observability, and version-governance foundations
- system capability iteration: producer-before-validator, first-draft test, consumption map, and reusable producer patterns

The output should be real files in the repo, not only chat explanations.

When the project is an AI workflow, agent, content-generation chain, report/deck generator, or any system where output quality depends on judgement, the scaffold must also include a system-capability iteration surface. The startup docs should make clear how human product judgement becomes producer-level capability instead of downstream patching.

## Operating Thesis

The core of this skill is not:

- make the AI remember everything
- pass the full repo into every run
- trust the model's confidence as delivery readiness

The core is:

- use indexes to retrieve the minimum necessary context
- use rules to constrain action
- use verification to decide whether something is deliverable
- use summaries and bugfix notes to evolve the system

If the workflow starts acting like a giant memory dump, it has already drifted.

## Trigger Conditions

Use this skill whenever any of the following is true:

- the user wants to start a new project in a vibe-coding or AI-native way
- the user asks for `CLAUDE.md`, `AGENTS.md`, `agent.md`, or equivalent agent contracts
- the user wants a project to be docs-first, contract-first, or spec-first
- the user wants to turn a demo into something recoverable, testable, or runnable
- the user asks for project scaffolding that includes specs, plans, ADRs, workflow docs, tests, guides, logs, or changelogs
- the user asks to standardize how future projects should be started
- the repo already has code, but its prompt/workflow/runtime rules are implicit or scattered

## Default Outcome

Unless the repo already has a stronger convention, create or update a documentation spine with these areas:

- `CLAUDE.md` and `AGENTS.md`
- `specs/` and `plans/`
- `adr/`
- `skills/` and `workflows/`
- `tests/`, `guides/`, and `logs/`
- `summary/`, `changelog/`, and `bugfix-notes/`
- `runtime/runs/` for resumable run snapshots when the project has an executable workflow

If the host environment expects `AGENT.md` or another filename, mirror the same contract there instead of inventing a second policy.

For a real project start, the default startup packet should usually include:

- `specs/000-requirement-clarification.md`
- `specs/001-death-check.md`
- `specs/002-machine-goal.md`
- `specs/003-acceptance.md`
- `plans/000-mvp-scope.md`
- `plans/001-bootstrap-plan.md`
- `adr/0000-first-path-decision.md`
- `workflows/000-sop-breakdown.md`
- `contracts/system/current.yaml` when the repo uses current-truth governance
- `patterns/producer-capability/README.md` when the repo has generation, judgement, ranking, strategy, report, or workflow producers

These files are not decoration.
They are the minimum truth surfaces that stop the project from skipping straight from vague desire to code.

Do not draft these from scratch every time if the repo has no better convention.
Instantiate them from `references/templates/` first, then adapt them to the project.

## Core Rules

### 1. Docs are the project truth surface

Do not treat docs as a later cleanup pass.

Before substantial coding, make the project answer these questions in files:

- what problem is real and viable
- what the system will and will not do
- what inputs and outputs exist
- what counts as success, failure, stop, and manual review
- what the runtime can recover from
- how changes are governed

### 2. No silent downgrade

If the primary path fails, investigate the cause first.
Do not quietly replace a real system path with a cosmetic demo path unless the user explicitly accepts the tradeoff.

### 3. Human-in-the-loop belongs in operator SOP, not AI pause instructions

Do not write `等待确认` or `请审批后继续` into the AI contract as a blocking instruction.

Convert human checkpoints into output requirements such as:

- `runtime_manifest`
- `change_patch_proposal`
- `conflict_check_result`
- `golden_test_report`

The AI produces artifacts.
The human decides when to review them.

### 4. One current truth, explicit change records

Do not let old prompt rules, validator rules, and workflow variants coexist without a declared current version.

If the project needs versioned contracts, use a `current` truth surface plus explicit change records.
See `references/change_governance.md`.

### 5. Verification is part of the scaffold

Do not stop at directory creation.
Every documentation scaffold must also define:

- how runtime success is identified
- how golden or smoke checks are run
- where logs and run manifests are stored
- how a failed step is resumed or replayed

### 6. Context should be loaded minimally, not hoarded globally

Do not design the system around "the AI remembers the whole project".

Instead, split knowledge into:

- stable index surfaces
- retrievable working context
- runtime evidence
- post-run compressed learnings

The model should see the smallest context that still lets it act correctly.
See `references/context_loading_and_compression.md`.

### 7. Startup comes before architecture

Do not start with workflow diagrams, stack debates, or code generation if the project has not yet passed:

- requirement clarification
- death check
- machine-goal translation
- SOP breakdown
- acceptance definition
- MVP scope narrowing
- first-path decision

See `references/startup_gate_design.md`.

### 8. Product judgement must become producer capability

Do not let future iteration become:

- human reports a symptom
- AI adds a validator, repair, fallback, UI hide, or report polish
- the official producer keeps making the same first decision

For AI-native projects, add a system-capability iteration contract early.
Use `references/system_capability_iteration.md`, and when no stronger repo convention exists, instantiate:

- `references/templates/contracts-system-current.template.yaml`
- `references/templates/patterns-producer-capability-readme.template.md`

The startup scaffold should define:

- how to classify feedback as bug, path fork, producer quality gap, contract conflict, input layer error, reader task error, or product shape shift
- how to locate the first decision entrypoint
- how to test whether the first draft or first meaningful decision changed
- how validators, repairs, fallback, metadata, and UI remain guardrails rather than the main brain

## Working Sequence

Follow this order by default.
Do not jump straight to code unless the user explicitly wants a throwaway spike.

The default loop should converge toward:

1. requirement intake
2. requirement analysis
3. context loading
4. AI implementation
5. automatic verification
6. deployment or release
7. documentation write-back

If a project cannot explain how it moves through those seven stages, it is not yet an AI-native system. 

Before that loop begins, it should normally pass this startup gate:

1. clarify the requirement with high-information prompts
2. run the death check
3. translate the goal into a machine task
4. break the work into SOP-level steps
5. define acceptance
6. narrow MVP scope
7. choose one recommended first technical path

Do not compress these into one vague “planning” note.

### Step -1: Clarify the requirement first

Do not let the project begin from a fuzzy request if the ambiguity is structural.

Use prompt-driven structured questioning to increase information density.
The goal is not to ask more questions.
The goal is to ask the minimum questions that change project viability or scope.

Write the result into `specs/000-requirement-clarification.md`.
See `references/startup_gate_design.md`.
If the repo does not already have a stronger format, start from `references/templates/specs-000-requirement-clarification.template.md`.

### Step 0: Run the startup gate

After the requirement is clarified, produce these gates before discussing implementation shape:

- death check
- machine-goal translation
- SOP breakdown
- acceptance
- MVP scope
- first-path decision

These should become real files, not just chat conclusions.
Prefer instantiating the matching templates under `references/templates/`.

### Step 1: Do the startup reality check

Before scaffolding anything large, write down:

- the gap between demo and usable system
- the likely external dependencies
- whether the user can actually run this as an individual or team
- the smallest closed-loop MVP
- the top stop conditions

This stage should also lock in the fixed foundations described in `references/runtime_foundations.md`.

### Step 2: Write the behavior contract

Create `CLAUDE.md` and `AGENTS.md` first.

They should define:

- behavior precedence
- preferred language and tone
- permission boundaries
- tool and network assumptions
- non-goals
- validation standard
- no-silent-downgrade rule
- escalation and stop conditions

If one file is global and one is project-local, say that explicitly.

### Step 3: Write specs and plans

Create the requirement and rollout docs next.

At minimum, document:

- objective
- target users or operators
- scope and out-of-scope
- input/output contract
- success, failure, manual-review, and stop conditions
- MVP boundary
- phased implementation plan
- open risks and dependency risks

Prefer `specs/` for what the system must do, and `plans/` for how the work will be executed.

### Step 4: Record ADRs

Create `adr/` for decisions that should not live only in chat or code diffs.

Typical ADR topics:

- repo layout
- entrypoint strategy
- workflow shape
- model/provider abstraction
- storage strategy
- observability stack
- retry/fallback policy
- testing strategy
- RAG and memory architecture
- MCP and A2A adoption decisions

Each ADR should include context, decision, consequences, and rejection of obvious alternatives.

### Step 5: Define skills and workflows

Use `skills/` and `workflows/` to describe execution.

Document:

- investigation flow
- implementation flow
- validation flow
- release or PR flow
- repair flow

A workflow node should do one job.
Do not combine generation, judging, and repair into one vague step.

### Step 6: Define tests, guides, and logs together

Do not wait until the end to decide how the system is verified.

Create or update:

- `tests/` for golden, smoke, interface, and boundary checks
- `guides/` for operator runbooks and recovery guides
- `logs/` for runtime log expectations, trace policy, and alert policy

If the project has executable runs, also define `runtime/runs/{run_id}.json` snapshots and what intermediate artifacts must be preserved.

### Step 7: Close the loop with summaries and change notes

Make post-change learning part of the system:

- `summary/` for iteration summaries and current-state snapshots
- `changelog/` for externally meaningful changes
- `bugfix-notes/` for trigger, root cause, fix, and validation evidence

Do not bury important lessons in chat history.

### Step 8: Write back compressed knowledge

After implementation, verification, or production incidents, update the project truth surface.

Write back:

- current state summaries
- validated bugfix notes
- contract changes
- compressed memory/index updates when the project uses a memory layer

Do not treat write-back as optional cleanup.
Without write-back, the next run starts dumber than the last one.

## Required Foundations Before Real Automation

Every serious AI-native project should explicitly address these dimensions early:

- demo vs usable system gap
- error recovery
- state management and resumability
- observability
- workflow orchestration
- single entrypoint and runtime manifest
- fallback boundary
- golden sample regression
- indexed minimal-context loading
- insert-then-compress memory handling
- system capability iteration and producer-before-validator proof

Use `references/runtime_foundations.md` for the baseline contract.

## Output Contract

When using this skill, the default deliverable is:

1. a proposed or applied doc tree
2. the actual created or updated files
3. a startup-gate report that says `go`, `no-go`, or `redefine`
4. a short rationale for why each top-level doc area exists
5. a verification note describing what was checked
6. any remaining gaps that were deliberately left out

Do not output only a folder tree with empty claims that the project is now "standardized".

## File and Folder Guidance

Use `references/doc_system_map.md` to decide where each kind of truth should live.

If the repo already has equivalent directories, extend them instead of creating duplicates with different names.

## Change Governance

If the project is likely to accumulate prompt/workflow/validator drift, adopt the current-plus-changes model in `references/change_governance.md`.

The governing rule is simple:

- if it is not in the current truth surface, it does not exist for runtime

## Anti-Patterns

Avoid these defaults:

- writing code first and promising docs later
- leaving agent behavior only in chat
- mixing human SOP with AI pause commands
- multiple entrypoints with different behavior
- keeping old and new prompt rules alive at the same time
- claiming "fixed" without a manifest, run trace, or test result
- creating many empty doc folders with no file-level intent

## Practical Bias

Prefer a minimal but strong scaffold:

- fewer docs, each with a sharp contract
- stronger runtime and validation rules
- explicit non-goals
- evidence of resumability and observability

This skill is not a paperwork generator.
It is a truth-surface generator for AI-native software work.
