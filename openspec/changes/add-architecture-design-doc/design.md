# Design

## Context

`cflko` is currently in its pre-implementation specification phase, containing `README.md`, `LICENSE`, and `.gitignore` with no Go packages yet (see `proposal.md - Why`). `README.md` establishes core architectural invariants that the technical design document must honor and formalize:

- **Container-agnostic core**: Host-document extractors (`FenceExtractor` in v0.1 for Markdown ```` ```cflko ```` blocks) emit normalized `Island{SectionSlug, Span, Body}` records so the core parser knows nothing about Markdown.
- **Explicit identifier delimiters**: Domain identifiers and state literals are enclosed in backticks (e.g., `` `timeout` ``, `` `중단됨` ``), decoupling token segmentation from Korean morphological analysis.
- **Restricted v0.1 language slice**: Four core constructs (`용어 정의`, `초기 상태`, `규칙`, `불변식`) using canonical single-surface Korean predicates, RFC 2119-style Korean modality endings (`~해야 한다`/`~이어야 한다`, `~하지 않아야 한다`/`~이 아니어야 한다`, `~할 수 있다`, `~하는 것을 권장한다`), atomic multi-action chaining (`변경하고`/`유지하고` on non-prohibitive rules), and mandatory `만약 [ ... ],` conditional guards.
- **Deterministic checker & backend-neutral Spec IR**: Multi-stage validation ordered as lexical/forbidden-word lint → ending/bracket surface lint → CFG parse uniqueness → AST symbol/type check, yielding structured `(file, span, rule_code, message)` JSON diagnostics and lowering into a typed JSON Spec IR (`v0.1.0`) consumed later by capability-negotiated formal emitters (`LeanEmitter`, `QuintEmitter`).

The repository is hosted on GitHub (`github.com/routis819/cflko`), which natively renders fenced ```` ```mermaid ```` diagrams in Markdown with automatic light/dark theme adaptation and interactive zoom/pan controls.

## Goals / Non-Goals

**Goals:**
- Produce a single, cohesive English technical design reference (`docs/design.md`) with authentic Korean `cflko` examples that bridges end-to-end architecture (v0.1–v0.4) and implementation-ready v0.1 specifications.
- Accompany every major subsystem with a clear, self-contained inline ```` ```mermaid ```` diagram (eight diagrams across workflow, layered architecture, island extraction, grammar/tokens, checker/ambiguity detection, diagnostic repair loop, Spec IR schema, and v0.3–v0.4 extensions), paired with annotated code callout blocks where line/column or token-boundary precision is required.
- Define concrete v0.1 implementation contracts (EBNF grammar, lexical rules, Go package & interface boundaries, diagnostic code taxonomy, JSON Spec IR v0.1 schema, CLI flags/exit codes) directly usable as blueprints for upcoming Go implementation changes.
- Enforce strict GitHub-compatible Mermaid syntax rules so every diagram renders without parser errors across web and local previewers.

**Non-Goals:**
- Implementing Go packages (`go.mod`, `cmd/cflko`, `internal/*`) or executable tooling in this change.
- Freezing internal v0.2–v0.4 wire details (such as Lean 4 proof tactic templates or multi-file lockfile internals) beyond their architectural boundaries and Go interface contracts.
- Maintaining external binary/XML diagram assets (`docs/assets/*.svg`) or requiring local diagram compiler toolchains (D2, Graphviz, PlantUML, Java/Chromium) to build or update documentation.

## Decisions

### 1. Inline Fenced Mermaid Diagrams Paired with Annotated Code Callouts

- **Decision**: Author all eight visual diagrams as inline ```` ```mermaid ```` blocks directly inside `docs/design.md`, and pair coordinate- or token-sensitive diagrams (Island `SourceSpan` mapping and Korean backtick+particle segmentation) with aligned, line-numbered code/offset callout blocks.
- **Rationale**: Inline Mermaid renders natively on GitHub with automatic dark/light theme adaptation, adds zero build dependencies, avoids OS-dependent CJK font-width box clipping in hand-crafted SVGs, and produces clean, reviewable text diffs whenever grammar rules or Spec IR fields evolve during implementation.
- **Alternatives considered**:
  - *Hand-authored standalone SVG files (`docs/assets/*.svg`)*: Rejected due to high manual coordinate-recalculation overhead when the spec evolves and CJK glyph-width overflow risks across platforms.
  - *Compiled diagram DSLs (D2, Graphviz `dot`, PlantUML → SVG)*: Rejected because none are currently installed in the workspace and all require an extra compile-and-commit step (plus JVM/Graphviz dependencies for PlantUML).

### 2. GitHub-Safe Mermaid Syntax and Label Quoting Conventions

- **Decision**: Constrain all Mermaid blocks in `docs/design.md` to:
  1. Standard, universally supported diagram types: `flowchart TD` / `flowchart LR`, `sequenceDiagram`, and `classDiagram`.
  2. Mandatory double-quoted node and subgraph labels whenever text contains parentheses, square/curly brackets, colons, backticks, comparison operators, or Korean Hangul characters (e.g., `check["Pass 4: Parse Forest (0 / 1 / >=2)"]`).
  3. Zero raw HTML tags (`<br/>`, `<b>`, `<span>`) inside Mermaid labels, using plain newline/concise phrasing instead, and shallow `subgraph` nesting (at most 2 levels).
- **Rationale**: Unquoted punctuation (`()`, `[]`, `:`) and raw HTML tags inside labels are the primary causes of Mermaid parser failures on GitHub. Strict structural rules allow deterministic linting without requiring a headless browser in the verification loop.
- **Alternatives considered**:
  - *Custom `%%{init: ...}%%` theme overrides and HTML-formatted labels*: Rejected because custom colors frequently clash with GitHub's automatic dark/light theme switching and HTML labels vary across sanitizer versions.

### 3. Two-Tier Specification Depth in `docs/design.md`

- **Decision**: Organize `docs/design.md` into ten structured sections with two explicit levels of specification rigor:
  - **Normative v0.1 Implementation Blueprints** (Sections 3–8): Container extraction (with CommonMark §4.5 backtick info-string guard, Unicode `SectionSlug`, and 0-island CLI semantics) & `SourceSpan` coordinate math, Lexical model (`#` comments, contextual `NL` continuation, signed `Int` literals, multi-word + particle-stripped forbidden-word catalog), Formal EBNF grammar for `용어 정의` / `초기 상태` / `규칙` / `불변식` with canonical single-surface predicates + RFC 2119 Korean modality table, 4-pass checker pipeline (`E1xx` lexical → `E2xx` modality/brackets → `E3xx` CFG parse uniqueness → `E4xx` AST symbols/type-directed variants/types), Typed JSON Spec IR v0.1 schema (`init`, `rule_kind`, `actions[]`) with full end-to-end lowering example, and Go package layout + `cflko` CLI specification.
  - **Architectural Extension Contracts** (Sections 1–2, 9–10): 4-stage human/LLM workflow & trust model, v0.2 Earley/chart parse-forest uniqueness check (`|trees| == 0` vs. `1` vs. `>= 2`), v0.3 multi-file module DAG (`imports`/`exports`) & template slot validation, and v0.4 `Emitter` capability negotiation interface (`LeanEmitter`, `QuintEmitter`).
- **Rationale**: Matches the agreed scope—providing immediate, ambiguity-free engineering specs for v0.1 while ensuring v0.1 data structures (`SourceSpan`, `AST`, `SpecIR`, `Diagnostic`) already carry the hooks required by v0.2–v0.4.
- **Alternatives considered**:
  - *Splitting into multiple small Markdown files under `docs/`*: Rejected in favor of a single unified `docs/design.md` with a navigable Table of Contents so cross-references between grammar rules, diagnostics, and Spec IR nodes remain in one place.

### 4. Canonical Single-Surface Predicates, Grammatical-Role Particles, and Mandatory `만약 [ ... ],` Guards in v0.1

- **Decision**: Specify in the lexical and grammar design that:
  - Backtick-delimited tokens (`` `ident` ``) are parsed as atomic `IDENT` tokens, and immediately trailing Korean particles (`은`/`는`, `이`/`가`, `을`/`를`, `으로`/`로`) are lexed as grammatical role markers (`PART_TOPIC`, `PART_SUBJ`, `PART_OBJ`, `PART_DIR`) where phonological allomorph pairs map to the same syntactic terminal.
  - Surface predicates enforce a strict one-canonical-form-per-operator policy: copula suffixes (`~이면`/`~면`, `~이 아니면`/`~가 아니면`, `~이어야 한다`/`~여야 한다`, `~이 아니어야 한다`/`~가 아니어야 한다`) for equality/inequality; transitive `~을/를 초과` for `>` and nominal-copula `이상`/`이하`/`미만` (without `을`/`를`) for `>=`/`<=`/`<`; fixed actor `시스템` with `변경` (set) and `유지` (keep) actions chainable via `변경하고`/`유지하고`.
  - Both `규칙` and `불변식` require `만약 [ <cond_expr> ],` whenever a conditional guard/antecedent is present, and require nested `[ ... ]` whenever `그리고` and `또는` are mixed, reserving unbracketed ambiguity enumeration (`|trees| >= 2`) for v0.2's chart parser.
- **Rationale**: Eliminates Korean conjugation ungrammaticalities (`3을 이상이면`, `같해야 한다`, `변경권장한다`) and rule/invariant guard asymmetries while keeping the v0.1 grammar strictly context-free, LL/LR-deterministic, and directly lowerable to Lean 4 / Quint inductive state machines.
- **Alternatives considered**:
  - *Phonological Hangul/English batchim enforcement*: Rejected because inferring Korean final-consonant pronunciation for arbitrary ASCII identifiers (e.g., `` `timeout` `` vs. `` `status` `` vs. `` `id_2` ``) adds fragile heuristics with zero semantic value.

## Risks / Trade-offs

- **[Mermaid syntax failures from unescaped punctuation or backticks in labels]** → Double-quote all node/subgraph labels containing punctuation or Korean characters, avoid backticks/HTML inside Mermaid node strings, and run an automated fence/syntax lint check over all ```` ```mermaid ```` blocks during verification.
- **[Less pixel-level layout precision than raw SVG for byte/line offsets and token boundaries]** → Supplement Mermaid Diagrams 3 (`SourceSpan` translation) and 4 (token/grammar structure) with aligned, line-numbered code callout blocks directly below each diagram.
- **[Spec drift once v0.1 Go implementation begins]** → Assign stable identifiers to grammar rules, diagnostic codes, and Spec IR `"schema_version": "0.1.0"` so subsequent OpenSpec capability specs reference them directly and keep `docs/design.md` aligned.
