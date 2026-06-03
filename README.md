# goodstart

> A good start is not a prettier folder tree. It is a project that knows how not to lie to itself.

`good-start-skill` is a Codex skill for starting or restructuring AI-native projects before they drift into scattered prompts, hidden assumptions, one-off scripts, and "it worked once" demos.

It is built for vibe-coding projects that want to survive contact with reality:

- changing requirements
- unclear product shape
- LLM output drift
- forgotten decisions
- side paths that become production by accident
- fallback that quietly swaps the brain
- context windows filled with history instead of the minimum useful truth

The skill makes Codex leave behind a docs-first project system: contracts, specs, plans, ADRs, workflows, tests, logs, summaries, runtime manifests, and templates for producer-level capability iteration.

Not paperwork. Truth surfaces.

## Why This Exists

Many AI projects start like this:

```text
idea -> prompt -> script -> demo -> another prompt -> another script -> oops, nobody knows what is current
```

The demo may be impressive. The project is fragile.

`good-start-skill` tries to move the first hour of a project from:

```text
write code now, explain later
```

to:

```text
clarify the goal
-> run a death check
-> translate the idea into a machine task
-> define acceptance
-> choose one first path
-> create the truth surfaces
-> then implement
```

The point is not to make the repo document-heavy.
The point is to make it recoverable.

## What A "Good Start" Means

A good start answers these questions in files, not just in chat:

- What problem is real enough to build for?
- Who uses the system, and what do they do with its output?
- What is in scope for the first version?
- What is explicitly out of scope?
- What inputs and outputs exist?
- What counts as success, failure, manual review, and stop?
- What is the single official entrypoint?
- What runtime manifest proves a run is real?
- What fallback is allowed, and what fallback is forbidden?
- What tests prevent the system from drifting back?
- Where do bugfix lessons, summaries, and contract changes go?

If those answers live only in the conversation, the next session starts dumber than the last one.

## The Startup Gate

Before architecture debates, this skill pushes a startup gate:

1. Requirement clarification
2. Death check
3. Machine-goal translation
4. SOP-level breakdown
5. Acceptance definition
6. MVP narrowing
7. First-path decision

This keeps the project from jumping straight from a fuzzy desire into code.

The bundled templates include:

```text
references/templates/
├── specs-000-requirement-clarification.template.md
├── specs-001-death-check.template.md
├── specs-002-machine-goal.template.md
├── specs-003-acceptance.template.md
├── plans-000-mvp-scope.template.md
├── adr-0000-first-path-decision.template.md
└── workflows-000-sop-breakdown.template.md
```

## The Runtime Spine

For serious AI-native projects, the skill also makes the project define:

- single official entrypoint
- runtime manifest
- contract assertion
- fallback boundary
- golden or smoke regression
- state snapshots and resumability
- observability and logs
- current truth plus change history
- insert-then-compress memory handling

The failure mode it tries to prevent is subtle:

```text
debug path works
production path still reads old rules
report says success
runtime has no manifest
next run quietly uses stale context
```

No manifest, no real run.

## Anti-Patch System Capability

`good-start-skill` now includes a system-capability iteration layer inspired by real failures in AI report/deck generation systems.

New AI projects often do this:

```text
bad output -> validator -> repair -> fallback -> UI hide -> still bad next time
```

So the scaffold includes templates for producer-level iteration:

```text
contracts/system/current.yaml
patterns/producer-capability/README.md
```

These enforce ideas like:

- capture the human judgement standard
- locate the first generation point
- classify feedback as preference, quality, contract, capability, or danger
- separate case fixes from method upgrades
- change the producer before the validator
- remove or bound masking fallback
- expose only the smallest human decision object in UI
- draft a node-role hypothesis when product shape is unclear
- classify multi-round feedback as union, evolution, constrain, replace, reversal, exception, experiment, or deprecate
- prove downstream consumption and old-path closure

This is where `good-start-skill` connects with [Patch to PowerUp](https://github.com/banjopiiin1021/PatchtoPowerUp): `good-start-skill` installs the anti-patch contract at project birth; Patch to PowerUp is the working method used during later iteration.

## Node Role Hypothesis

One of the most useful project-start moves is not asking:

> What do you want this node to do?

That question is too large.

Instead, the AI should propose a small, refutable node contract:

```yaml
user: "internal planner | sales | designer | operator | downstream model | final client"
job: "what this user does with the output"
default_visible:
  - "what the human should read, edit, choose, or approve"
backstage_only:
  - "paths, prompts, IDs, raw fields, asset plans, debug traces"
forbidden:
  - "what this node should no longer decide, expose, or regenerate"
downstream_reads:
  - consumer: "next node"
    reads: "edited_visible_output | compiled_packet | runtime_artifact"
```

Then the human only has to correct the wrong slot.

That is how vague dissatisfaction becomes a product contract.

## Iteration Delta Checklist

New feedback should not automatically roll back the previous decision.

Many useful product conversations move like this:

```text
first round: find the direction
second round: add a missing boundary
third round: narrow what should be visible
fourth round: deprecate the old fallback
```

That is not chaos.
That is accumulated product knowledge, if the project records the relationship between rounds.

The scaffold therefore includes an iteration delta pattern:

```yaml
iteration_delta:
  new_feedback: ""
  current_contract_touched: ""
  relationship: "union | evolution | constrain | replace | reversal | exception | experiment | deprecate"
  keep:
    - ""
  add:
    - ""
  change:
    - ""
  remove_or_deprecate:
    - ""
  official_proof_needed:
    - ""
```

The default is not rollback.
If the user did not explicitly ask to undo, start by checking whether the new feedback is `union`, `evolution`, or `constrain`.

## Alignment As Artifact

Some of the most important project decisions happen in small alignment moments:

```text
声音流广告是触点。
场景营销是策略方法。
Strategy 必须先定场景策略，声音流只能作为执行触点。
```

If that only lives in chat, the next session does not have a runtime rule.

So the scaffold includes an alignment record:

```yaml
alignment_record:
  aligned_at: ""
  alignment: ""
  trigger_context: ""
  correct_judgement: ""
  enters: "current_contract | proposed_change | knowledge_current | prompt_compiler | schema | pattern_library | memory_note"
  owner_contract_or_doc: ""
  runtime_consumer:
    - ""
  proof_or_test:
    - ""
```

The rule:

- stable runtime invariant -> active `current` contract
- business ontology boundary -> current knowledge source plus prompt/input consumer
- product shape decision -> node contract and UI/producer tests
- unproven method -> proposed change or dated alignment note with promotion criteria
- one-off preference -> feedback memory, not hard contract

Chat memory is not enough for anything that should change runtime behavior.

## Repository Layout

```text
goodstart/
├── SKILL.md
├── INSTALL.md
├── README.md
├── evals/
│   └── evals.json
├── examples/
│   └── project_doc_tree.md
└── references/
    ├── change_governance.md
    ├── context_loading_and_compression.md
    ├── doc_system_map.md
    ├── runtime_foundations.md
    ├── startup_gate_design.md
    ├── system_capability_iteration.md
    └── templates/
```

## Installation

Clone the repository and copy it into your Codex skills directory:

```bash
git clone https://github.com/banjopiiin1021/goodstart.git
mkdir -p ~/.codex/skills/good-start-skill
cp -R goodstart/* ~/.codex/skills/good-start-skill/
```

Start a new Codex session after installing.

## When To Use It

Use this skill when:

- starting a new AI-native project
- turning a demo into a recoverable system
- adding `AGENTS.md`, `CLAUDE.md`, specs, plans, ADRs, workflows, tests, or logs
- setting up a repo that should not depend on memory alone
- standardizing how future projects should begin
- retrofitting a messy repo with a current truth model
- building an LLM workflow where output quality depends on judgement

## What It Should Produce

A good run of this skill should produce or propose:

- behavior contract
- startup gate docs
- MVP plan
- first-path ADR
- workflow breakdown
- runtime foundations
- tests and logs surface
- summary/changelog/bugfix note locations
- current truth and change governance if needed
- producer capability patterns for future iteration

It should not produce only a folder tree and a cheerful claim that the project is now organized.

## A Small Example

Weak start:

```text
Let's build the report generator. First, create app.py.
```

Good start:

```text
Before code, define:
- who reads the report
- what decision the report supports
- what source evidence is required
- what counts as invalid output
- what the first runnable loop is
- what manifest proves a run happened
- which fallback is allowed
- which old paths are forbidden
```

Then code.

## Philosophy

Most AI projects do not fail because nobody wrote enough code.

They fail because the project never stabilized its truth surfaces:

- what is current
- what is archived
- what is a preference
- what is a contract
- what is a runtime fact
- what is a temporary workaround
- what is a capability

`good-start-skill` is a small attempt to make the first version honest enough that later versions can actually improve.

Start less shiny. Start more true.
