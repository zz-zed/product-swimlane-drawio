# product-swimlane-drawio

[English](README.md) | [简体中文](README.zh-CN.md)

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-compatible-5B5BD6.svg)](https://agentskills.io/)
[![Claude Plugin](https://img.shields.io/badge/Claude-Plugin%20Marketplace-D97757.svg)](https://code.claude.com/docs/en/plugin-marketplaces)
[![Codex Plugin](https://img.shields.io/badge/Codex-Plugin%20Marketplace-111827.svg)](https://developers.openai.com/codex/)

![product-swimlane-drawio overview](docs/illustrations/product-swimlane-readme/overview-en.png)

**Editable product swimlanes that survive the next revision.**

`product-swimlane-drawio` turns a confirmed product or business process into a native `.drawio` file. The agent handles semantics; a deterministic local engine handles layout, routing, validation, and safe incremental updates. Your latest locally saved Draw.io file remains the canonical source.

**Semantic → Deterministic → Editable → Incremental → Validated**

Generation requires neither Draw.io MCP nor the Draw.io application. Draw.io Desktop or diagrams.net is only needed when you want to visually edit or export the result.

**Quick navigation:** [Why this exists](#why-this-exists) · [Example](#see-it-in-action) · [Quick start](#30-second-quick-start) · [Install](#install) · [Use](#ask-an-agent) · [Incremental editing](#edit--inspect--patch) · [Semantic checks](#declared-semantic-checks) · [Declared provenance](#declared-provenance) · [Visual review evidence](#visual-review-evidence) · [Authorized visual repair](#authorized-visual-repair) · [Conservative migration](#conservative-metadata-migration) · [Validation](#validation-and-reliability) · [Scope](#supported-scope)

## Why this exists

A language model is good at understanding owners, order, decisions, and returns. It is less reliable when asked to invent every coordinate and connector waypoint directly in Draw.io XML.

| Direct AI-generated XML | `product-swimlane-drawio` |
|---|---|
| Semantics and geometry are mixed in one fragile output | The process is first captured as a strict semantic model |
| Layout and routes vary between generations | A deterministic engine rebuilds the same input consistently |
| Manual edits are easily discarded | Stable IDs and geometry-aware patches preserve compatible local edits |
| A file opening successfully is treated as proof | Strict diagnostics and visual review are reported separately |

The result is built for the common product workflow: **AI creates the first 80%, a person adjusts it locally, and later revisions preserve the work already done.**

## What you get

- **Editable:** native, uncompressed `.drawio`; full-height vertical lanes; local drag-and-drop editing.
- **Reliable:** confirmed main path; deterministic layout; orthogonal routing; separate return and retry channels; phase bands.
- **Maintainable:** stable semantic IDs; `inspect`, `patch`, and `compare`; geometry-preserving defaults; safe lane and node changes. The conservative migration interface adds an explicit path for eligible old managed diagrams.
- **Verifiable:** strict schema; structured diagnostics; routing and label checks; atomic output receipts with SHA-256.

## See it in action

![Request review example](examples/request-review/preview.png)

The fictional [request review example](examples/request-review/) uses the v3 `approval-loop` pattern with four lanes, one decision, a compact rework loop, long-form spacing, and a phase rail. It includes the [prompt](examples/request-review/prompt.md), [semantic specification](examples/request-review/process.json), and exported [preview](examples/request-review/preview.png).

The semantic specification deterministically generates a native editable `.drawio` file locally and passes strict validation with zero warnings. Generated `.drawio` files stay outside the repository; the committed PNG is the GitHub-ready preview.

## 30-second quick start

Install the Skill:

```bash
npx skills add zz-zed/product-swimlane-drawio
```

Pick an opening, then paste a requirement or describe a typical case.

- **Draw a product flow** — “Use $product-swimlane-drawio to turn the requirement below into an editable product flow diagram. Walk me through what the user does, how the system responds, and what happens for each outcome. Once I confirm the flow, create the Draw.io file.”
- **Understand how a business process works** — “Use $product-swimlane-drawio to help me put this process into words. I'll describe one typical case. Give me a few lines showing how it starts, who does what next, and how it ends so I can fill in anything I missed.”

You can stop with the written summary. If you need a diagram later, ask “Draw the flow we just worked through.”

## Install

All installation paths use the same canonical Skill under `skills/product-swimlane-drawio`. Python 3.10+ is required at runtime; Node.js is needed only when installing with `npx skills`. The complete Skill directory is the runtime unit: do not copy only the CLI script, because its adjacent private modules are required. No pip installation or `PYTHONPATH` setup is needed.

### Manual installation

#### Agent Skills

```bash
npx skills add zz-zed/product-swimlane-drawio
```

The installer detects compatible agents and asks where to install. Add `-g` for a shared user-level installation. The repository contains one Skill, so no `--skill` argument is needed.

#### Claude Code Plugin Marketplace

Run inside Claude Code:

```text
/plugin marketplace add zz-zed/product-swimlane-drawio
/plugin install product-swimlane-drawio@product-swimlane-drawio
```

#### Codex Plugin Marketplace

```bash
codex plugin marketplace add zz-zed/product-swimlane-drawio
codex plugin add product-swimlane-drawio@product-swimlane-drawio
```

### Agent-assisted installation

Tell Codex, Claude Code, or another Agent Skills-compatible coding agent:

> Please install `product-swimlane-drawio` from `github.com/zz-zed/product-swimlane-drawio`. Prefer this agent's native Plugin Marketplace; otherwise use `npx skills`.

The agent may ask for the installation scope and permission before running commands.

### Verify installation

Use `npx skills list` for a project installation or `npx skills list -g` for a user-level installation. Marketplace installations can be checked with `claude plugin list` or `codex plugin list`.

## Ask an agent

For a new process:

```text
Use product-swimlane-drawio to turn this process into an editable Draw.io swimlane.
Confirm the participants, normal path, decisions, exception paths, and completion state first.
After I approve, build, strictly validate, export a preview, and report visual-review status separately.
```

For an existing compatible diagram:

```text
Use product-swimlane-drawio to update this .drawio file.
Treat the latest saved file as canonical. Preserve unrelated geometry and manual waypoints.
Apply only the requested semantic changes, then strictly validate and compare the result.
```

## How it works

```text
Natural-language process
        ↓ confirm semantics
Versioned JSON model
        ↓ deterministic build
Native editable .drawio
        ↓ strict validation + preview
Local human editing
        ↓ inspect latest file
Geometry-preserving semantic patch
```

![Create and update workflows](docs/illustrations/product-swimlane-readme/create-update.png)

The engine supports a confirmed top-to-bottom main path, decisions, cross-lane calls, returns, retries, same-rank interactions, and optional horizontal phases. It plans mutable connector ports as one bounded batch, routes the main path first, and keeps exceptional traffic visually distinct where geometry allows.

## Edit → inspect → patch

Local editing is part of the design, not an escape hatch.

1. Open the generated `.drawio` in Draw.io Desktop or diagrams.net.
2. Adjust wording, node positions, lane sizes, or connectors and save the file.
3. Give the latest saved file back to the agent.
4. The agent runs `inspect`, checks the artifact state, binds the patch to the reported input SHA-256, prepares the smallest semantic patch, preserves unrelated geometry, validates, and compares the result.

Safe patching depends on semantic metadata, a matching semantic-model hash, stable IDs, and the exact inspected input file. A patch can insert, resize, rename, or safely remove lanes, and v3 patch-added nodes can use lane-local slots and note anchors without rebuilding the diagram. Dependent lane shifts, label updates, label moves and route changes are reported separately. Label-only updates preserve saved ports and points, including editor changes still marked automatic; invalidated saved paths need an explicit reroute request. Reviewed direct semantic edits can establish a new baseline explicitly; malformed or manually created `.drawio` files may require migration or a controlled rebuild. Explicit manual waypoints are never silently simplified, and `reroute: true` alone does not replace them. Native label geometry is measured from the saved file; unsupported styles are reported as unavailable and fail strict validation. Managed XML extensions and opaque whitespace are included in preservation checks.

Automatic build and explicit reroute reject infeasible or unsupported native candidates before final validation, including without `--strict`; an empty label does not hide an unsupported path. Saved-file commands and diagnostic severity conventions remain, but a saved v2 or v3 automatic cross-lane return no longer needs a vertical corridor inside the target lane, so its warnings or strict result can change. Same-lane return checks and explicit or saved geometry remain protected. A v3 decision with a cross-lane main continuation and one same-lane downward sibling can compare a second complete safe batch with a facing continuation and a bottom branch; the baseline wins ties. Saved connector-pair validation uses supported reconstructed native paths and rejects remote bend/T contacts and tiny overlaps, allowing only true shared-node attachments. In v3 only, a same-lane downward decision branch prefers a bottom exit when that bottom is not reserved by the main path; explicit ports still win.

Use the same tool version for a patch and its comparison. In 0.6.0, reviewing a patch already completed by 0.5.1 may fail solely because its producing-tool stamp differs; this does not mean the diagram was damaged. Editing a supported old input with the current tool and comparing with that same version is the normal workflow. A failed comparison is not waived, and read-only review must not rewrite stamps or automatically patch/rebuild files. See the [compatibility matrix](skills/product-swimlane-drawio/references/schema.md#compatibility).

## Declared semantic checks

For a managed v3 diagram, an agent can validate explicitly declared process patterns and group relationships with a separate context file. This is an opt-in, read-only check; it does not infer business facts from labels or layout, change the diagram, or repair a failed relationship.

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  validate --input process.drawio --context pattern-context.json --strict

python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  inspect --input process.drawio --context pattern-context.json
```

The current contract checks declared `linear`, `approval-loop`, `request-response`, `fork-join`, `fan-in`, `lifecycle`, and `custom` scopes, plus opt-in v3 group contracts for `parallel`, `branch`, `merge`, `exception`, and `support`. A branch outcome may trigger multiple declared actions; the checker does not infer that every other decision outcome belongs to the group. A missing declaration is reported as incomplete; a contradiction is reported as failed. Existing commands without `--context` retain their normal behavior. Start with the fictional [semantic context examples](examples/semantic-context/) and read the [semantic context contract](skills/product-swimlane-drawio/references/semantic-context.md) before creating a context file.

## Declared provenance

An explicit context bundle can also record fictional or real-world source
assertions, facts, and bindings to node, edge, or decision-scoped outcome
fields. It is a local declaration ledger: the engine does not open a source
reference, fetch a URL, read private source material, verify an external digest,
authenticate `asserted_by`, or establish that a confirmed statement is true.

The provenance `source_gate` is separate from semantic pattern/group checks.
It distinguishes a fact's declared status from whether its field binding is
current. Coverage of every object means at least one supported field is bound;
it does not mean every field is covered. A semantic patch that changes a bound
field or a source version/digest records affected evidence as stale. A proven
geometry-only rebind can bind new diagram bytes without inventing confirmation.

Build, provenance-aware patch, and eligible provenance-aware migration write a
new directory containing fixed `diagram.drawio` and `context.json` members;
`completion.json` is written last and makes the bundle readable. The members
are immutable but not a joint atomic write. Read a provenance context only with
its explicit completion manifest, and use context-aware `compare` to prove
record preservation across an update. See the neutral [provenance bundle
example](examples/provenance/) and the full [provenance contract](skills/product-swimlane-drawio/references/provenance.md).

## Visual review evidence

`review prepare` creates an immutable snapshot of a managed v3 diagram and its
optional context. `review record` then binds externally supplied export and
review evidence to that exact snapshot in a separate immutable package. Neither
command changes the diagram or context, runs an exporter, invokes a model,
reads a URL, or creates a repair candidate.

The package distinguishes strict validation, preview export, agent image review,
and human review. A successful export is not proof that anyone viewed the
image, and a format-valid record can honestly retain a failed or unavailable
review. The record validates a bounded PNG subset, bytes, references, and an
optional native-coordinate-to-pixel calibration; those checks do not establish
that the image came from the diagram or that pixels were understood.

Both operations write only a new directory and make it complete with a final
manifest. Review suggestions remain observations and do not authorize changes.
Read the [visual review evidence contract](skills/product-swimlane-drawio/references/visual-review.md) before preparing evidence.

## Authorized visual repair

For an explicitly authorized edge-label or automatic-route issue, the Skill can
create a bounded candidate from immutable prepared and record packages, then
bind fresh candidate evidence and assess it against protected XML, strict and
semantic checks, source preservation, declared review coverage, and native
before/after metrics. It never changes the original diagram, and a report
suggestion or `automatic` marker never grants authorization. A completed
assessment distinguishes `accepted`, `rejected`, and `stopped`; its exit code
alone is not an acceptance signal.

Source assertions remain declarations throughout this workflow. An incomplete
source gate can be preserved for a geometry-only candidate, but a pending,
unresolved, stale, or merely declared fact does not become confirmed. See the
self-contained [visual-repair contract](skills/product-swimlane-drawio/references/visual-repair.md).

## Conservative metadata migration

This integrated candidate interface is not a formal release. It covers an older **managed, single-page** diagram whose process identity and same-schema semantics already exist, but whose metadata has a narrow, provable omission. It is not an importer, a schema upgrade, an identity-adoption tool, or a way to repair a diagram by guessing from layout or labels. The established `build`, `inspect`, `patch`, `validate`, and default `compare` contracts remain unchanged.

Start read-only. A dry run neither writes XML nor creates an output directory or candidate file:

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  migrate --input old.drawio --dry-run
```

The receipt records the input SHA-256, existing managed state, classification, reasons, same-schema semantic summary, exact planned changes, strict-validation evidence, and whether this invocation can write. The five migration classifications concern metadata eligibility, not a quality pass:

| Classification | Meaning |
|---|---|
| `not-needed` | Nothing eligible needs repair. No output copy is created, even when the producing stamp is old or absent. |
| `automatic` | A valid stored hash permits uniquely filling an absent derived lane order and/or hash-rule version. |
| `confirmation-required` | The historical hash is absent but all other required raw facts are valid. The user must explicitly accept the current semantic model as a new baseline for that one invocation. |
| `unsafe` | Existing hash drift, unsupported hash/schema rule, empty or invalid metadata, or missing/contradictory core facts prevents a repair. |
| `unsupported` | The drawing, raw XML payload, or required semantic adoption is outside this conservative scope. |

An acceptance flag never overrides `unsafe` or `unsupported`, and a dry run does not authorize a later write. An eligible repair requires a new output path, the SHA you reviewed, and—only for the missing-hash classification—the narrow acceptance flag:

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  migrate --input old.drawio --output migrated.drawio \
  --expected-input-sha256 "<sha256-from-dry-run-or-inspect>" \
  --accept-unverified-baseline
```

There is no migration `--force`, in-place overwrite, non-strict mode, target-schema conversion, or model-drift acceptance alias. The candidate rejects input/output aliases and an existing destination; it rechecks the input before atomic, no-clobber delivery. It writes only after projected and serialized strict validation, exact preservation checks, and an independently recomputed migration comparison. A successful `not-needed` result remains `written: false`; a strict failure is not turned into delivery by the classification.

At most four attributes on the identified pool may differ, and only when their individual conditions hold: an absent `data-lane-order`, absent `data-model-hash-version`, an accepted absent `data-model-hash`, and `data-tool-version` when another allowed repair actually occurs. This is an exact change plan—not an allowlist for arbitrary pool differences. All process semantics, geometry, routes, unknown XML payload, text/tails, and sibling order remain protected.

Verify a delivered migration independently; this mode is mutually exclusive with patch changes and never writes:

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  compare --before old.drawio --after migrated.drawio --migration
```

`compare --migration` recomputes the before-plan and rejects an incorrect target value, wrong cell, missing or extra field, or any semantic, geometry, XML-payload, text, or order change. A passing migration comparison proves preservation within this rule; it does not prove a user accepted a missing-hash baseline, nor does it replace strict validation.

Historical-source reconstruction and reproducible neutral mutations can establish format rules, but they are not evidence that a real historical missing-field artifact is compatible. Historical editor saves, current editor saves, exports, Agent visual review, and human acceptance are separate evidence. In particular, a real historical missing-field original remains unverified until such an artifact is tested.

## Validation and reliability

Strict validation checks the semantic model, main-path continuity, decisions, retries, phases, fixed-aspect nodes, text fit, ports, lane-boundary clearance, node crossings, short segments, excessive bends, hairpins, reciprocal ambiguity, supported arrowhead terminal-run clearance, label placement, connector overlap, and phase Z-order. Arrowhead coverage can be `partial` or `not_available` for unsupported styles or shapes; that is incomplete evidence, not an inferred pass.

![Validation and visual review provide separate evidence](docs/illustrations/product-swimlane-readme/quality-gate.png)

Automated validation and visual review are different evidence:

| Review capability | What it supports | Required disclosure |
|---|---|---|
| Text-only agent | Structural and routing confidence from strict validation | Report model visual review as `not_available` |
| Multimodal agent | Additional inspection for clipping, collisions, hidden arrows, and excessive detours | Report validation, preview export, and visual review separately |
| Multimodal agent plus human review | Recommended before important publication or operational use | Review the final exported preview and retain the editable source |

This project does **not** claim a measured accuracy percentage for model-produced diagrams. A successful preview export is not proof that a model inspected the image, and multimodal review can still miss defects.

## Supported scope

| Supported | Not a goal |
|---|---|
| Editable product and business vertical swimlanes | General-purpose diagram generation |
| Roles or systems as lanes | Strict BPMN conformance |
| Main paths, decisions, branches, returns, and retries | UML, C4, ERD, network, or infrastructure topology |
| New diagrams and safe updates to compatible diagrams | Free-form presentation graphics |

## Architecture and design principles

Read [Architecture](docs/architecture.md) for the component and data-flow model, and [Design principles](docs/design-principles.md) for the decisions that keep semantic generation, deterministic rendering, local editing, and validation separate. Maintainers can continue with [Process IR v3](docs/PROCESS_IR_V3.md), the [Layout contract](docs/LAYOUT_CONTRACT_V3.md), the [Round-trip contract](docs/ROUND_TRIP_CONTRACT.md), and the [Benchmark plan](docs/BENCHMARK_PLAN.md).

## Use the local tool directly

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  build --spec process.json --output process.drawio --strict

python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  validate --input process.drawio --strict

python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  inspect --input process.drawio
```

Patch and compare:

```bash
python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  patch --input process.drawio --expected-input-sha256 "<sha256-from-inspect>" --changes changes.json --output process-updated.drawio --strict

python3 skills/product-swimlane-drawio/scripts/drawio_swimlane.py \
  compare --before process.drawio --after process-updated.drawio --changes changes.json
```

For migration commands and receipt, see [conservative migration](#conservative-metadata-migration) and the [semantic schema and patch contract](skills/product-swimlane-drawio/references/schema.md#conservative-metadata-migration).

See the [semantic schema and patch contract](skills/product-swimlane-drawio/references/schema.md).

## Security and privacy

The Skill runs local scripts with the invoking agent's permissions. Review the Skill and scripts before installation. The published Skill package contains no user data, organization names, proprietary terminology, generated diagrams, or domain-specific sample flows. Task artifacts belong outside the Skill directory.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## License

Released under the [MIT License](LICENSE). Draw.io and diagrams.net are third-party products; this project is not affiliated with or endorsed by their maintainers.
