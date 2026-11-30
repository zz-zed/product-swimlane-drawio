# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [0.9.2] - 2026-11-30

### Added

- Add built-in prompts for turning product requirements into editable flow diagrams and summarizing how a business process works from rough notes or a typical case.

### Changed

- Separate CI responsibilities: PRs test Python 3.10 and 3.15, main/manual runs cover 3.10–3.15, and release tags verify the actual extracted package on Python 3.12 instead of repeating the source matrix. Cancel superseded branch/PR checks, bound job runtimes, and update the pinned Actions and discovery runtime.
- Use `release-files.json` as the single reviewed inventory, with derived Skill membership and required entrypoints. Check runtime, plugin, marketplace, changelog, and optional tag version consistency without executing the Skill.
- Add actual archive/extraction verification with the full tests, optional Skill discovery, and before/after inventory and byte-preservation checks.
- Separate package/document contracts from diagram workflow tests, retain installation and reliability checks while allowing editorial wording changes, and read the current runtime version in generic assertions.
- Allow named CLI baseline captures for focused checks while retaining the full-corpus default and complete frozen-baseline regression.

### Compatibility

- New diagrams and patches record producing-tool version 0.9.2. Use the same tool version to apply a patch and compare its result.

## [0.9.1] - 2026-10-27

### Changed

- Compare at most two complete safe routing batches for a v3 decision's cross-lane main continuation and single same-lane downward branch. Prefer readable facing/downward composition before bends and length, retain the baseline on ties, share search budgets, and preserve explicit ports, waypoints, frozen routes, and saved nodes.
- Align a lone unpositioned end to its single same-lane predecessor when the vertical column is clear; explicit slots, anchors, positions, incoming ports/waypoints, and merge terminals remain authoritative.
- Detect remote connector bend contacts, T junctions, and tiny positive overlaps while allowing true shared-node attachments. Saved-file pair checks use reconstructed native paths when supported, so previously saved drawings may report additional strict-validation warnings without any XML changes.

### Tests

- Add neutral mirrored decision-composition, reroute-only preservation, terminal-alignment protection, and topology-aware contact regressions.

### Compatibility

- Preserve command interfaces, semantic schemas, explicit route constraints, and saved-geometry protection. Existing saved diagrams may gain strict-validation warnings from the more complete connector contact checks.
- New output carries the 0.9.1 producing-tool stamp. Patch and compare with the same tool version; XML bytes and file hashes differ from 0.9.0.

## [0.9.0] - 2026-09-14

### Added

- Add opt-in, read-only semantic-context checks to `validate` and `inspect` for explicitly declared patterns on managed v3 diagrams. The context binds to the input bytes and existing semantic-model identity; legacy inputs and unsupported components are refused rather than inferred or migrated.
- Document the seven declared pattern contracts, scope coverage, structured legal exceptions, context resource limits, and the separation between incomplete declarations and detected contradictions.
- Add optional v3 group-contract checks for declared parallel, branch, merge, exception, and support relationships. Group topology coverage, reference-only assessments, and pattern coverage remain separate in the receipt.
- Add opt-in provenance context bundles for declared sources, facts, and field bindings. Bundle readers verify an explicit completion manifest; source declaration coverage and binding validity remain separate from pattern/group gates and external confirmation is reported as declaration-only.
- Add context-aware build, patch, compare, and eligible migration delivery paths with raw context SHA preconditions, no-clobber bundle members, and a final completion manifest. Existing commands without context options retain their defaults.
- Add opt-in `review prepare` and `review record` evidence packages for a managed v3 diagram. They preserve independent strict/export/agent/human states and externally supplied PNG/report declarations without rendering, invoking a model, or modifying the diagram.
- Add opt-in authorized visual-repair plan, candidate, candidate-evidence, and assessment packages. They bind every input by raw digest, consume at most two immutable claims, preserve protected XML and provenance state, and distinguish accepted, rejected, and stopped decisions from process exit status.

### Compatibility

- Keep existing command defaults unchanged when no semantic context, review package, or repair package is requested. New output carries the 0.9.0 producing-tool stamp, so its XML and raw file hash differ from 0.8.0.

## [0.8.0] - 2026-09-09

### Added

- Add a conservative `migrate` command and `compare --migration` for supported, same-schema Draw.io files. Migration only repairs absent, derivable pool metadata after raw preservation checks, strict validation, and an independently recomputed comparison.
- Reject unsafe or unsupported native XML before migration, including ambiguous geometry bindings, unmanaged identities, incompatible schemas, malformed protected payloads, and unverified historical baselines unless explicitly accepted for that invocation.

### Changed

- Use atomic no-clobber migration delivery with input SHA binding, source and output alias checks, candidate readback, and a receipt that separately reports commit and temporary-cleanup status.
- Preserve the five existing CLI commands and default writer behavior. The producing-tool stamp changes to 0.8.0, so newly written XML and file hashes differ from v0.7.1.

## [0.7.1] - 2026-09-09

### Changed

- Separate build and patch input validation, deterministic layout calculations, native cell construction, build orchestration, incremental patch operations, and round-trip coordination into focused private modules.
- Split the existing patch sequence into explicit operation stages while preserving record refresh points, saved-route authorization, error ordering, metadata refresh, and delivery receipts.
- Keep the portable CLI focused on file arguments, authorization checks, command dispatch, delivery orchestration, and exception mapping.
- Document the current one-way dependency boundary: compare replays a declared patch on a copy, while patch operations do not depend on compare or delivery gates.

### Tests and evidence

- Add direct boundary and combined-operation coverage for module ownership, isolated loading, refreshed patch records, declared main-path changes, group and missing-edge error priority, and delivery fault injection at the actual production call sites.
- Verify the source tree and an extracted repository archive on Python 3.11 and 3.14, and exercise all five commands from the complete read-only Skill package outside a repository.
- Compare the refactored candidate with v0.7.0 across normal, fixed, patch, saved-file, opaque XML, and serialization-failure cases without normalizing XML bytes.

### Compatibility

- Preserve the five CLI commands, schemas, defaults, diagnostics, exit codes, deterministic geometry, saved manual waypoints, unknown XML payloads, and atomic-write behavior from v0.7.0.
- Keep the complete Skill as the Python 3.10+ standard-library-only distribution unit. The version stamp changes to 0.7.1, so newly written XML and its file hash differ from v0.7.0.
- Do not add migration, multi-page editing, a new solver, automatic visual repair, or a public Python SDK.

## [0.7.0] - 2026-09-08

- Preserve saved routes for label-only patches and require declared reroutes when node/lane edits invalidate them.
- Measure labels from current native geometry, with estimated bounds and explicit unsupported coverage.
- Compare complete managed XML payloads and verify serialized candidates before atomic replacement.
- Separate label, route and saved-route preservation receipts; retain explicit waypoint arrays unless replacement is declared.
- Reject infeasible automatic geometry and unsupported native candidates before scoring, with bounded side/port/path retries and batch label repair. Automatic build and reroute can now refuse a candidate before final validation, including without strict mode; no unsuccessful batch is written. Empty labels no longer hide unsupported native paths.
- Keep saved-file command and severity conventions, while allowing cross-lane automatic returns to omit the former target-lane vertical corridor. Existing v2/v3 saved files can therefore have different warnings or strict results. Same-lane return checks and explicit or saved geometry protections remain.
- Remove target-lane-only detours from cross-lane returns, prefer outward return pairs before mixed-side loops, and, for v3 same-lane downward decision branches whose bottom is not reserved by the main path, prefer the bottom exit.

This release is based on the locally verified candidate and is published with the v0.7.0 tag.

## [0.6.5] - 2026-09-04

### Added

- Add a bounded whole-batch port planner that assigns source and target endpoints together, preserves explicit locks, separates reciprocal corridors, and keeps unrelated solved components stable during route feedback.
- Add calibrated model-perimeter arrowhead-clearance evidence for supported Draw.io 31.3.2 default block-arrow profiles, including explicit `complete`, `partial`, `not_available`, and `not_applicable` coverage states.

### Changed

- Plan all build connectors before XML writeback. During patching, plan only new or rerouted connectors as one batch while treating frozen connector paths and labels as obstacles.
- Let measurable automatic-route failures reject the affected component assignment and try another bounded port pairing without restoring the legacy unsafe fallback.
- Preserve unrelated edge style tokens and geometry children, explicit endpoint locks, and authored waypoint arrays during incremental route updates.

### Tests and evidence

- Add unit and integration coverage for order-independent paired allocation, continuous port capacity, bounded per-component replanning, reciprocal links, explicit waypoint preservation, arrowhead geometry and strict diagnostics.
- Record the calibrated clearance threshold, supported renderer/style profile, tolerance, native Draw.io export evidence, and unavailable-coverage behavior separately from visual and human review.

## [0.6.1] - 2026-09-03

### Changed

- Split diagram validation into ordered collectors and a read-only coordinator in a private validation module.
- Separate sizing, port allocation, label placement, routing policy and route selection from XML adaptation. Keep allocator and routing context explicit per operation, with no new planner or cache.
- Document the complete Skill package and the CLI's remaining input validation, layout, build, patch, inspect and compare responsibilities.

### Tests and evidence

- Add direct validator and routing boundary checks, including raw value defaults, candidate ordering, explicit waypoints and failure-state preservation.
- Verify all private modules across isolated checkouts and reject missing files, unexpected modules, symlinks and published caches. Pass `-B` explicitly to child Python commands.
- Validate source and actual extracted packages, retaining the frozen CLI contract and extending only its valid producing-stamp allowlist to 0.6.1.

### Compatibility

- Preserve the five CLI commands, schemas, diagnostics, routing decisions, defaults and patch authorization rules. The version stamp changes to 0.6.1, so newly written XML and its file hash differ from 0.6.0.
- Keep patch and comparison on the same tool version. Reviewing a patch already completed by an older version can still fail solely because replay writes the current producing stamp; do not ignore pool differences or waive a failed comparison.
- The complete Skill remains Python 3.10+ and standard-library-only. No new rendering, migration or visual-review API is introduced.

## [0.6.0] - 2026-09-02

### Changed

- Extract shared contracts, pure geometry, Draw.io document adaptation and managed semantic metadata into four private modules inside the Skill; keep layout, routing, validation and patch/compare orchestration in the existing CLI entrypoint.
- Make the complete Skill directory the distribution unit. The existing Python 3.10+ command path and standard-library-only runtime remain unchanged; copying the entry script alone is no longer supported.
- Route Skill guidance by new, update and read-only tasks; document command-specific compatibility, compare acceptance, safe stopping conditions and separate preview/visual-review evidence.

### Tests and evidence

- Add dependency, atomic-write, metadata, path-loading and installation checks, including Skill-only, minimal Codex plugin, symlink, non-repository and read-only layouts.
- Keep exact release inventories and reject missing/unknown modules, tracked or exported nested caches, symlinks and private payloads.
- Retain the frozen CLI baseline and extend only the explicit valid-stamp allowlist to 0.6.0, including wrong-value/type/artifact mutation checks.

### Compatibility

- Preserve the five CLI commands, schema/model-hash versions, diagnostics, routing and patch authorization rules against a same-version reference derived from the original single-file runtime with only its tool-version constant changed. Audit original-version upgrade differences separately; do not claim unconditional cross-version receipt equality.
- Retain an existing limitation: 0.6.0 `compare --changes` may reject a valid patch already completed by 0.5.1 solely because replay uses the current producing stamp. Use the same version for a new patch and comparison. Do not waive failed comparisons, ignore pool attributes or rewrite historical stamps; read-only review never authorizes automatic patching or rebuilding.
- No migration, doctor, renderer or visual-review API is added. Raw `visual_review` remains `not_available`; actual installation, preview export and human review require separate evidence.

## [0.5.1] - 2026-09-02

### Fixed

- Check the actual Skill release inventory rather than decoding ignored local caches as text. Tracked caches, unexpected packaged files and polluted exports still fail.
- Validate phase Z-order within each parent, accepting Draw.io's depth-first XML serialization while still rejecting phase backgrounds above sibling content.
- Preserve unknown cells' relative sibling paint order during phase normalization. If safe layering conflicts with those anchors, refuse the candidate instead of crossing them.
- Detect sibling paint-order differences and complete unmanaged-cell subtree changes in `compare`, including changes previously hidden by a declared label patch.

### Tests and evidence

- Freeze v1/v2/v3 CLI, diagnostics, hashes, atomic-output and patch/compare baselines, with exact repeat-build and unordered-input checks.
- Add a small fictional combination corpus that separates strict passes, a known request/response/retry routing conflict, and explicit-port rejection.
- Add timeout-bounded same-topology timing, memory and label-overlap probes, plus separate editor and visual evidence contracts.

### Compatibility

- Strict validation no longer mistakes depth-first editor serialization for unsafe phase layering. Actual layer, visibility and interaction checks remain enforced. No routing, semantic-hash or patch-permission changes; generated files only update the tool-version stamp. Arrowhead clearance and structured visual repair remain design-only.
- `compare` adds optional `changed_sibling_order`, `unexpected_sibling_order`, and `unexpected_unmanaged_cells` evidence when applicable. Unexpected changes make `preserved` false and CLI exit 1; unchanged receipts retain their existing shape. Cross-parent XML serialization alone is not a paint-order change. Non-strict patching still does not make unmanaged content a strict-quality deliverable.

## [0.5.0] - 2026-08-31

### Added

- Add versioned semantic-model hashes and `managed`, `recoverable`, and `unsafe` artifact states for detecting undeclared semantic drift without treating local geometry or style edits as corruption.
- Add input SHA-256 baselines for inspection and patching, plus an explicit reviewed `--accept-model-drift` path for intentional direct semantic edits.
- Add integrity diagnostics for semantic-hash mismatches, unsupported schema composition, unmanaged vertices, and unsupported hash versions.
- Add stable `before` / `after` lane insertion, lane label and width updates, and dependency-safe lane deletion to semantic patches.
- Add v3 `slot` and note `anchor` placement for patch-added nodes, including bounded lane expansion when a right-side placement needs more space.
- Add explicit group patch operations needed to reconcile group membership when nodes or lanes are removed.

### Changed

- Refresh managed metadata after build and patch, and include input integrity evidence in patch receipts.
- Require incremental updates to bind to the exact file inspected before the patch.
- Separate requested semantic changes from dependent lane shifts and automatic edge reroutes in patch receipts.
- Require explicit incident-edge rerouting when a patch changes a node type.

### Fixed

- Prevent `compare` from treating every pool-level semantic change as declared merely because a patch file was supplied; only integrity metadata refreshes are ignored automatically.
- Return structured integrity diagnostics for malformed nested managed metadata instead of generic input or internal errors.
- Detect disagreement between the managed group model and mirrored node group membership.
- Prevent the test-only dynamic module loader from writing Python bytecode into the packaged Skill directory during CI.

### Tests

- Add regressions for geometry-safe hashing, reviewed semantic rebaselining, required and changed-input rejection, legacy metadata upgrades, malformed schema composition, nested metadata, group mirrors, undeclared pool changes, and unmanaged vertices.
- Add a regression proving that loading the tool module leaves the Skill directory unchanged when the test suite runs without `-B`.
- Add regressions for lane insertion, lane resizing, safe lane deletion, group dependencies, v3 slot and anchor placement, node-type reroute guards, exact waypoint preservation, and impact-aware compare receipts.

## [0.4.1] - 2026-08-31

### Added

- Add opt-in `--strict` delivery gates to `build` and `patch`; warnings now stop the command before the requested output is written.
- Add stable `internal/unexpected` JSON diagnostics for unanticipated failures without exposing implementation details.

### Changed

- Make the Skill, bilingual README commands, and fictional example use strict build and patch delivery by default.
- Report `strict_mode` and `quality_gate_passed` on successful build and patch operations.
- Clarify that v3 behavior patterns and groups are currently validated, preserved semantic metadata rather than active pattern-specific layout grammars.
- Document the bounded non-global solver, the current single-file standard-library implementation, and the single-page diagram scope.

### Fixed

- Replace the constant manual-waypoint success flag with a patch-time measurement and an explicit checked-waypoint count; report `null` when no pre-existing explicit waypoints apply.
- Reject v3-only layout, slot, anchor, flow-role, and outcome fields from v2 specifications consistently in both the declarative JSON Schema and runtime validation.

### Tests

- Add regressions for strict build and patch atomicity, unexpected-error envelopes, manual-waypoint receipts, and JSON Schema/runtime field conformance.
- Add representative v2/v3 acceptance and rejection cases that exercise the declarative Schema and the actual CLI without adding a runtime or test dependency.

## [0.4.0] - 2026-08-31

### Added

- Add a complete fictional request-review example with its prompt, semantic specification, compact same-lane rework loop, exported preview, and deterministic local Draw.io rebuild instructions.
- Add architecture and design-principles documentation for the semantic, deterministic, editable, incremental, and validated workflow.
- Add Process IR v3 with behavior patterns, layout profiles, lane-local slots, semantic groups, note anchors, flow roles, stable multi-outcome IDs, and phase-rail presentation.
- Add anonymous reference benchmarking and v3 layout-contract documentation without publishing private labels or business topology.

### Changed

- Reposition the project around editable product and business vertical swimlanes that remain maintainable after local Draw.io edits.
- Refresh Claude and Codex marketplace metadata for the `0.4.0` release while continuing to let the Claude marketplace own the plugin manifest version.
- Compile new diagrams through the v3 intent-first layout path while preserving v1 and v2 compatibility.
- Prefer centered semantic ports, straight same-rank handoffs, main-axis terminal outcomes, separated retry corridors, and source-adjacent labels for automatic return routes.
- Present the public request-review example as a v3 `approval-loop` with long-form spacing and a phase navigation rail.

### Fixed

- Preserve Process IR v3 metadata when a patch replaces `main_path` instead of silently downgrading the diagram to schema v2.
- Keep phase-rail styling byte-stable during unrelated patches so `compare` does not report undeclared phase changes.

### Documentation

- Rebuild both READMEs around a 30-second quick start, product proof, direct-XML comparison, the edit-inspect-patch loop, explicit scope boundaries, and separate multimodal reliability disclosures.
- Keep only final image assets in the README illustration directory.
- Keep generated `.drawio` files and illustration-production artifacts outside Git while retaining curated PNG assets for GitHub documentation and fictional examples.

### Tests

- Add release regressions for the complete example, deterministic byte-for-byte rebuilding, strict validation, final-only illustration assets, bilingual product positioning, architecture documents, and `0.4.0` marketplace metadata.
- Add v3 regressions for fork/join slots, request/response separation, multi-outcome decisions, horizontal decision handoffs, straight terminal branches, phase rails, profile spacing, adaptive lane axes, long retries, source-adjacent retry labels, and preservation of legacy diagrams.
- Add a v3 local-edit → inspect → patch → compare regression covering unrelated manual geometry, groups, anchors, phase rails, outcomes, flow roles, and schema-version preservation.
- Rebuild the public example twice in temporary storage during release tests so deterministic `.drawio` output is verified without committing generated diagram files.

## [0.3.1] - 2026-08-28

### Changed

- Let the Claude marketplace own the Claude plugin version by omitting `version` from `.claude-plugin/plugin.json`; retain explicit `0.3.1` versions in the Claude marketplace entry and Codex plugin manifest.

### Tests

- Update manifest consistency coverage for marketplace-managed Claude versions.

## [0.3.0] - 2026-08-28

### Added

- Add repository-local Claude Code and Codex plugin manifests and marketplace catalogs for native marketplace installation.
- Keep Claude Code, Codex, and `npx skills` installations on the same canonical `skills/product-swimlane-drawio` implementation.

### Documentation

- Document native Claude Code and Codex Plugin Marketplace installation alongside the existing Agent Skills installation path.

### Tests

- Add manifest consistency coverage and verify that both plugin ecosystems resolve the repository's single canonical Skill source.

## [0.2.2] - 2026-08-17

### Added

- Add strict diagnostics for short internal segments, unnecessary bends, hairpins, near-parallel crowding, reciprocal ambiguity, main-path zigzags, and edge-label carrier or overlap failures.
- Add QA receipt fields for main-path bends, short segments, label conflicts, reciprocal ambiguities, manual-waypoint preservation, and independent visual-review availability.
- Detect connectors manually redrawn in Draw.io without semantic IDs, expose their recoverable endpoints through `inspect`, and distinguish metadata loss from a genuinely missing connection.

### Changed

- Route confirmed main-path edges before branches and returns, keeping same-lane decision continuations bottom-to-top instead of producing right-side hooks.
- Allocate endpoint ports jointly, reserve separation around return ports, and score multiple automatic orthogonal candidates using geometry, channel, reciprocal, and label-clearance costs.
- Place automatic edge labels on clear carrier segments and adapt rank spacing, decision width, lane width, and return-channel geometry for dense multilingual flows.
- Recompute automatic label placement when an edge label changes while preserving explicit waypoint geometry.
- Prefer centered ports for adjacent-rank cross-lane flow, retain the compact 96 px grid when labels fit, and reflow automatic labels after every route has been established.

### Fixed

- Keep phase bands behind lanes, nodes, and connectors; make phase-bearing lane bodies transparent and phase cells non-interactive so generated diagrams remain locally editable.
- Remove sub-16-pixel automatic doglegs caused by independently chosen offsets and fixed endpoint jetties.
- Keep forward and retry or return paths in distinguishable channels without borrowing unrelated lanes when target-lane space can be expanded.
- Preserve sufficient port-offset precision in Draw.io XML so aligned routes remain orthogonal after serialization and reinspection.

### Tests

- Expand standard-library unittest coverage to 48 cases, including same-lane decisions, centered adjacent-lane flow, paired forward and retry paths, same-rank long labels, phase crossings and Z-order, phase visibility, patch-time phase insertion, custom lane-style preservation, narrow-lane expansion, explicit-waypoint diagnostics, reciprocal ambiguity, main-path zigzags, global label conflicts, manually redrawn connector detection, patch geometry stability, and legacy v2 compatibility.

## [0.2.1] - 2026-08-12

### Changed

- Refresh the English and Chinese README introductions with language-specific project infographics and focused workflow and quality-gate illustrations.
- Clarify that generation does not require Draw.io MCP and document the latest fixed-aspect and node-height diagnostics.
- Separate quick terminal installation from agent-assisted installation in both README versions, keeping the recommended command minimal and advanced scope flags optional.

### Fixed

- Keep start and end nodes circular when only one size dimension is provided, and reject conflicting fixed-aspect dimensions.
- Keep solid end nodes unlabeled and diagnose non-empty end labels.
- Auto-size multiline process nodes from estimated text lines and warn about excessive explicit height.
- Simplify safe automatic forward routes from a decision side exit to a top-entry target instead of retaining short staircase doglegs.
- Keep automatic back and retry trunks inside the historical target lane gutter when space permits, and diagnose fallback routes that borrow unrelated lanes.
- Expand narrow automatic-layout target lanes before routing so returns and retries have a safe internal side gutter, then recenter nodes and recompute downstream geometry.
- Preserve explicit manual waypoints while removing duplicate or collinear points only from automatically generated routes.

## [0.2.0] - 2026-08-12

### Added

- Add a strict, versioned v2 JSON Schema with explicit `main_path` and optional horizontal phases.
- Add structured diagnostics with stable codes, subjects, evidence, and supported fixes.
- Add `inspect` output for compatible semantic metadata, geometry, ports, waypoints, and validation.
- Add explicit node, edge, and phase deletion with incident-edge and main-path safety checks.
- Add atomic build and patch output receipts with byte counts and SHA-256 digests.

### Changed

- Reject unknown specification and patch fields while retaining legacy v0.1.x input compatibility.
- Automatically reroute only invalid incident edges after an authorized node geometry update.
- Preserve valid manual waypoints and unrelated semantic-cell geometry during incremental updates.
- Refuse to replace an existing output unless `--force` is supplied.
- Extend strict validation to main-path continuity, reachability, decision outcomes, retry direction, phase ranges, and multilingual text-fit risk.

### Tests

- Expand neutral regression coverage for Schema v2, structured errors, inspection, safe deletion, atomic output protection, text-fit diagnostics, and geometry-aware edge repair.

## [0.1.1] - 2026-08-11

### Changed

- Keep automatically generated vertical connector corridors at least 16 pixels away from internal lane boundaries.
- Re-run strict validation after a diagram is opened, edited, moved, or saved in Draw.io.
- Separate strict validation, preview export, and model visual review in handoff reporting.

### Documentation

- Document the relative reliability and limits of text-only, multimodal, and human-reviewed output without claiming an unmeasured accuracy rate.

### Tests

- Add neutral regressions for safe lane-boundary clearance and near-boundary validation.

## [0.1.0] - 2026-08-11

### Added

- Natural-language structure confirmation before file generation.
- Native, uncompressed, editable Draw.io output.
- Full-height vertical swimlanes with global process ranks.
- Semantic routing for forward paths, lateral interactions, returns, and retries.
- Decision branch hints and explicit port or waypoint overrides.
- Stable semantic IDs for incremental diagram updates.
- Node and edge patching with geometry-preserving defaults.
- Before-and-after comparison against declared changes.
- Strict structural and routing-quality validation.
- Agent Skills-compatible packaging for Codex, Claude Code, and compatible tools.
- English and Simplified Chinese README documentation, with English as the default.

[Unreleased]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.9.2...HEAD
[0.9.2]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.6.5...v0.7.0
[0.6.5]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.6.1...v0.6.5
[0.6.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/zz-zed/product-swimlane-drawio/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/zz-zed/product-swimlane-drawio/releases/tag/v0.1.0
