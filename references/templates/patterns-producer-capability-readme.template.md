# Producer Capability Patterns

This directory records reusable producer-level implementation patterns.

It exists to prevent product-quality iteration from becoming validator, repair, fallback, UI, or meta patching.

## Required Rule

Every meaningful capability change must pass the first-draft test:

```text
Would this change alter the official path's first draft or first meaningful decision?
```

If no, the change is a guardrail or surface patch, not the capability upgrade.

## Consumption Map Template

```text
problem symptom:
judgement standard:
iteration relationship:
alignment artifact:
root-cause layer:
capability source:
official entrypoint:
first forced act / first generation point:
first decision entrypoint:
producer to change:
runtime artifact:
downstream consumer:
guardrail that remains:
official-path proof:
```

## Pattern: Compiler -> Writer

Use when the output reads like raw internal reasoning, system assets, or a generic report.

```text
source materials
-> input compiler
-> judgement / argument plan
-> writer brief
-> final writer
-> validator as guardrail
```

Minimum artifacts:

- `compiled_input.json`
- `argument_plan.json`
- `writer_brief.json`
- `final_output`
- `runtime_manifest.json`

## Pattern: Reader Profile -> Argument Plan -> Final Output

Use when the work needs to become a product for a real reader.

```text
target_reader
-> reader_job_to_be_done
-> confusion_risks
-> argument_plan
-> final_output
```

The writer must consume the reader profile before writing the first section.

## Pattern: Domain Diagnosis -> Transfer

Use when the system jumps directly from available assets to a recommendation.

```text
domain_or_brand_pain_mining
-> communication_or_task_insight_probe
-> counter_evidence_check
-> channel_or_capability_transfer
-> selected_solution
```

Do not let transfer happen before diagnosis.

## Pattern: Old Path Closure Test

```text
given stale artifact or old route exists
when the official entrypoint runs
then the new producer artifact is generated or consumed
and the old path is ignored, demoted, or read-only
```

## Guardrail Boundary

Validators, repairs, fallback, metadata, UI display, and report polish are allowed only after the producer path is correct or for hard boundaries:

- wrong project/source
- schema or interface poison
- irreversible external delivery
- data loss/state corruption
- security/privacy/legal/compliance risk
- zero evidence presented as complete evidence

## Pattern: Author -> Packet Compiler -> Renderer

Use when one model is overloaded with writing, extracting, mapping, judging, and formatting.

```text
author
-> packet_compiler
-> renderer
-> validator as boundary guard
```

Rules:

- The author writes the human-facing argument or strategy.
- The packet compiler turns the author output and domain ontology into controls, mappings, requests, and handoffs.
- The renderer assembles the approved structure and must not invent missing strategy.
- The validator guards schema, business boundaries, and source truth.

## Pattern: Ontology Before Controls

Use when controls are messy because upstream did not separate business entities.

```text
source terms
-> ontology classification
-> typed packet fields
-> UI controls
```

Define boundaries such as capability, product, play, project, touchpoint, case, resource slot, and resource package.

## Pattern: Rich Packet -> Minimal Decision Surface

Use when product screens expose too many backend fields, buttons, routes, or machine options.

```text
rich typed packet
-> user decision object
-> one revision note
-> confirm / request changes
-> version comparison when needed
```

The backend may preserve full structure.
The UI should expose only the smallest object the human must decide on.

## Pattern: Fallback Shadow Audit

Use when a producer-level repair appears complete but old behavior keeps returning through another layer.

Audit:

- writer fallback
- runner repair
- normalizer defaults
- local fill-ins
- frontend handoff builders
- cached stale artifacts
- display filters

Test shape:

```text
given producer omits a required capability artifact
when official entrypoint and UI handoff run
then no downstream layer silently recreates the missing meaning
and the runtime reports the real producer failure or bounded degradation
```

Fallback may preserve delivery format.
Fallback must not create the missing strategy, slogan, route, resource mapping, or product judgement.

## Pattern: Node Role Contract

Use when the user is reacting to product shape but has not explicitly defined who the node serves.

```yaml
node_role_contract:
  node_id: ""
  user: "internal planner | sales | designer | operator | downstream model | final client"
  job: ""
  default_visible:
    - ""
  backstage_only:
    - ""
  forbidden:
    - ""
  upstream_boundary:
    - ""
  downstream_reads:
    - consumer: ""
      reads: "edited_visible_output | compiled_packet | runtime_artifact"
```

After confirmation, bind producer prompt, packet schema, UI surface, and tests to this contract.

## Pattern: Iteration Delta Ledger

Use when feedback arrives across several rounds and the team risks treating every new correction as rollback.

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

Default to `union`, `evolution`, or `constrain` unless the user explicitly asks to undo.
If a rule is replaced, name the old rule and add a no-read/no-use check for the old path.

## Pattern: Alignment Record

Use when a conversation resolves an important judgement that future runs must not rediscover from scratch.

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

If it affects runtime, memory alone is not enough.
Name the runtime consumer and proof path.
