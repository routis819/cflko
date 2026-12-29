# Proposal

## Why

`cflko` currently outlines its high-level motivation, 4-stage human-in-the-loop workflow, and roadmap in `README.md`, but lacks an implementation-grade architectural and language design reference. Authoring a comprehensive, Mermaid-illustrated design document before writing Go code establishes unambiguous contracts for lexical boundaries, v0.1 Context-Free Grammar rules, deterministic diagnostics, Spec IR schema, and v0.2–v0.4 extension seams while staying trivially maintainable in Git and natively rendered on GitHub.

## What Changes

- Author a unified English design document at `docs/design.md` (using Korean `cflko` contract examples consistent with `README.md`) covering both the end-to-end v0.1–v0.4 architecture and concrete v0.1 implementation specifications.
- Embed eight inline, GitHub-compatible ```` ```mermaid ```` diagrams directly inside `docs/design.md` (paired with annotated line/token callout blocks where character-level precision is needed):
  1. **4-Stage Workflow Pipeline** (`flowchart` / `sequenceDiagram`): Brainstorm → Formalize → Review & Approve → Verify & Build human/LLM workflow and trust boundaries.
  2. **Layered System Architecture** (`flowchart` with `subgraph` layers): Container extractors → core lexer/checker/parser → typed Spec IR → capability-negotiated formal verification emitters across v0.1–v0.4.
  3. **Island Extraction & `SourceSpan` Mapping** (`flowchart` + annotated host-to-island line/column offset block): Markdown ```` ```cflko ```` `FenceExtractor` mechanics (including CommonMark §4.5 backtick info-string guard and 0-island CLI handling), `SectionSlug` preservation, and coordinate translation back to host document positions.
  4. **v0.1 Grammar & Token Structure** (`flowchart` + annotated Korean token boundary block): Backtick-delimited identifiers, `#` line comments, multiline `NL` continuation rules, Korean particle role tokens, canonical single-surface comparators/copulas, mandatory `만약 [ ... ],` conditional guards, RFC 2119 Korean modality endings, and the four core constructs (`용어 정의`, `초기 상태`, `규칙`, `불변식`).
  5. **4-Pass Checker & Parse Uniqueness Flow** (`flowchart`): Multi-pass validation ordered cleanly as Pass 1 (lexical & forbidden-word lint, `CFL-E1xx`) → Pass 2 (restricted ending, modality & bracket lint, `CFL-E2xx`) → Pass 3 (block-recovering CFG parse-forest cardinality check `0` / `1` / `>=2`, `CFL-E3xx`) → Pass 4 (AST symbol resolution, type-directed enum variant resolution, type check & duplicate field update check, `CFL-E4xx`).
  6. **Diagnostic Payload & LLM Self-Repair Loop** (`sequenceDiagram`): Structured JSON check output (`valid`, `diagnostics` with `file`, `span`, `rule_code`, `severity`, `message`, `hint`, `candidates`) and deterministic LLM self-repair loop.
  7. **Typed Spec IR v0.1 Schema** (`classDiagram`): Backend-neutral JSON Spec IR entities (`SpecIR` with `init`, `TypeDecl`, `FieldDecl`, `RuleDecl` with `rule_kind` and atomic `actions[]`, `Action` `set`/`keep` union, `InvariantDecl`, `Expr`, `SourceSpan`) and AST-to-IR lowering.
  8. **Extensions Roadmap (v0.3–v0.4)** (`flowchart` + capability matrix table): Multi-file module DAG / template slot validation and `Emitter` capability negotiation separating language capabilities (`state_enums`, `numeric_cmp`, `state_machine`, `invariants`, `modal_may`, `modal_should`, `unbounded_string`) from target backend output roles (`LeanEmitter`, `QuintEmitter`, `ContractTestEmitter`).
- Define v0.1 implementation details in `docs/design.md`: target Go package layout, formal EBNF grammar, forbidden/vague qualifier lexicon, diagnostic code catalog, JSON Spec IR schema with complete lowering examples, and `cflko` CLI command surface.
- Link `docs/design.md` from `README.md` so readers can navigate directly from the project overview to the full technical specification.

## Capabilities

### New Capabilities

None (`skip_specs: true` — this change introduces architectural and technical design documentation only, with no runtime behavior changes; system capabilities will be added when the v0.1 Go implementation is proposed).

### Modified Capabilities

None.

## Impact

- **Documentation**: Adds `docs/design.md` as a self-contained single-file reference with inline Mermaid diagrams (no external `.svg` assets or diagram compilation tools required); adds a documentation link in `README.md`.
- **Code & Dependencies**: No Go source code, build artifacts, or external dependencies are introduced in this change.
- **Downstream Planning**: Establishes the canonical grammar, diagnostic codes, Go package boundaries, and JSON Spec IR v0.1 schema that subsequent implementation changes will build against.
