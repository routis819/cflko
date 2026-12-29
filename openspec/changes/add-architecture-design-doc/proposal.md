# Proposal

## Why

`cflko` outlines its core motivation and 4-stage human-in-the-loop workflow in `README.md`, but requires an implementation-grade architectural and language specification before writing Go code. In particular, real-world engineering specifications often span multiple Markdown documents and require structured contract completeness guarantees before lowering to formal verification IR. Separating **per-file `cflko` Clause/Block AST parsing (`v0.1`)** from **multi-document `ContractPackage` unification & Contract Template evaluation (`v0.2`)** and **downstream Typed Spec IR serialization (`v0.3`) / Formal Emitters (`v0.4`)** prevents premature IR coupling while keeping `cflko` core minimal and reusable.

## What Changes

- Author a unified English design document at `docs/design.md` (with authentic Korean `cflko` contract examples) establishing the v0.1–v0.4 layered architecture and normative v0.1 implementation blueprints.
- Embed eight inline, GitHub-compatible ```` ```mermaid ```` diagrams directly inside `docs/design.md` (paired with byte-verified host-to-island coordinate and Korean token-segmentation callouts):
  1. **4-Stage Workflow Pipeline** (`flowchart`): Brainstorm → Formalize (`cflko` AST & Template Check) → Review & Approve → Lower to Spec IR & Emitters.
  2. **5-Layer System Architecture** (`flowchart`): Host container extractors → per-file `cflko` Clause/Block AST core (`v0.1`) → multi-document `ContractPackage` & Template Evaluator (`v0.2`) → canonical Typed Spec IR (`v0.3`) → capability-negotiated formal emitters (`v0.4`).
  3. **Island Extraction & `SourceSpan` Mapping** (`flowchart` + byte-verified offset walkthrough): `FenceExtractor` mechanics (CommonMark §4.5 backtick guard, optional `ignore` / `slot=<name>` fence attributes, 0-island CLI handling, Unicode `SectionSlug`, and host coordinate translation).
  4. **v0.1 Grammar & Reusable Clause AST Structure** (`flowchart` + annotated Korean token segmentation): Backtick identifiers, `#` comments with 3-rule contextual `NL` collapsing, signed `Int` literals, unquoted Hangul stem boundary scanning, canonical single-surface comparators/actions, `만약 [ ... ],` guards, RFC 2119 Korean modality table (`CFL-E205` single-action prohibition), and dual parser entrypoints (`ParseIsland` and clause-level `ParseDecls`/`ParseAssertions`/`ParseRules`).
  5. **4-Pass Per-File Checker & `SymbolEnv`-Injected Type Checking** (`flowchart`): Pass 1 (`CFL-E1xx` lexical & forbidden words) → Pass 2 (`CFL-E2xx` modality, period, bracket & `MUST_NOT` chaining lint) → Pass 3 (`CFL-E3xx` block-recovering CFG parse uniqueness) → Pass 4 (`CFL-E4xx` `SymbolEnv`-parameterized symbol & type checker).
  6. **Diagnostic Payload & LLM Self-Repair Loop** (`sequenceDiagram`): Deterministic `CheckReport` JSON (`valid`, `diagnostics`) driving automated LLM span repair.
  7. **Multi-Document `ContractPackage` & Contract Template Evaluation (`v0.2`)** (`flowchart`): Unifying `1..N` Markdown files into a logical `ContractPackage` (intra-contract sharding) alongside cross-package `imports` (e.g., `glossary/v1`), evaluating slot conformance, scoped `SymbolEnv` bindings, total-initialization completeness (`CFL-E503`), and base-case `Init ⊨ Inv` evaluation (`CFL-E504`).
  8. **Typed Spec IR Schema (`v0.3`) & Capability-Negotiated Emitters (`v0.4`)** (`classDiagram`): Lowering an evaluated `ContractPackage` (`template`, `source_files[]`, `init`, `rules` with `rule_kind` and `actions[]`, `invariants`) to canonical JSON Spec IR and negotiating language capabilities (`LeanEmitter`, `QuintEmitter`, `ContractTestEmitter`).
- Synchronize `README.md` with the revised 4-milestone strategy (`v0.1` AST parser & JSON diagnostics → `v0.2` multi-document Contract Package & Template Evaluator → `v0.3` Typed Spec IR & parse-forest ambiguity candidates → `v0.4` formal emitters) and link `docs/design.md`.

## Capabilities

### New Capabilities

None (`skip_specs: true` — architectural and normative design documentation only; runtime Go capabilities will follow in phased implementation changes).

## Impact

- **Documentation**: Establishes `docs/design.md` and synchronized `README.md` as the authoritative baseline for phased GitHub implementation issues.
- **Code & Dependencies**: No Go source code or external dependencies added in this documentation change.
