# Design

## Context

`cflko` is in its pre-implementation specification phase (`README.md`, `LICENSE`, `.gitignore`). Through architectural review, three foundational design principles shape the specification:

1. **Decouple Micro-Syntax (`cflko` Clause AST) from Macro-Structure (Contract Templates):**
   - `cflko` core (`v0.1`) focuses strictly on extracting ```` ```cflko ```` islands from a Markdown file, enforcing unambiguous Korean lexical/CFG syntax, building reusable **Clause/Block Surface ASTs** (`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`), and providing `SymbolEnv`-parameterized type-checking primitives (`internal/types`) plus JSON diagnostics (`cflko check --format json`, `cflko ast`).
   - Macro-level contract structure—which slots are required, how operation/section scopes bind symbols, whether all state fields are initialized, and whether initial states satisfy invariants—is evaluated *after* AST construction by a **Contract Template Evaluator (`v0.2`)** rather than hardcoded into a premature v0.1 IR or a pre-lexer regex extractor.
2. **Decouple Physical Markdown Files from Logical Contract Packages (`1..N` Document Unification):**
   - Real specifications frequently split one logical contract across multiple files (e.g., `00-model.md`, `01-checkout.md`, `99-invariants.md`) or factor shared domain vocabulary into standalone glossary documents (`common/glossary.md`).
   - Modeling evaluation around a **`ContractPackage`** (`1..N` files unified deterministically in lexicographical path order, where a single-file spec is simply `N = 1`) handles intra-contract document splitting cleanly, while dedicated templates (`glossary/v1`, `state-machine/v1`) and acyclic package `imports` handle cross-contract sharing.
3. **Derive Canonical `SpecIR` (`v0.3`) from Evaluated Contract Packages:**
   - Delaying `SpecIR` serialization until after Contract Template Evaluation ensures `SpecIR` (`template`, `source_files[]`, `types`, `fields`, `init`, `rules`, `invariants`) captures the complete, evaluated contract semantics required by `v0.4` formal emitters (`LeanEmitter`, `QuintEmitter`, `ContractTestEmitter`) without throwaway IR rewrites.

## Goals / Non-Goals

**Goals:**
- Author a single, self-contained English technical specification (`docs/design.md`) with authentic Korean `cflko` examples covering both normative `v0.1` implementation blueprints and `v0.2`–`v0.4` architectural contracts.
- Include eight GitHub-compatible inline ```` ```mermaid ```` diagrams (`flowchart`, `sequenceDiagram`, `classDiagram`) paired with byte-exact `SourceSpan` and Korean token-segmentation walkthroughs.
- Specify reusable clause-level parser entrypoints (`ParseIsland`, `ParseDecls`, `ParseAssertions`, `ParseRules`) and `SymbolEnv`-injected type checking in `v0.1` so `v0.2` multi-document Contract Templates plug in with zero parser refactoring.
- Align `README.md` with the `v0.1` (AST & diagnostics) → `v0.2` (Multi-doc Contract Packages & Template Evaluator) → `v0.3` (Spec IR & SPPF ambiguity candidates) → `v0.4` (Formal Emitters) roadmap.

**Non-Goals:**
- Implementing Go packages (`go.mod`, `cmd/cflko`, `internal/*`) in this documentation change.
- Allowing arbitrary user-scripted template DSLs in `v0.2` (ship built-in formal templates `state-machine/v1` and `glossary/v1` first to prevent `N templates × M backends` combinatorial explosion).
- Maintaining external compiled `.svg` diagram assets.

## Decisions

### 1. Phased Roadmap: `AST Core (v0.1)` → `Contract Package & Template Evaluator (v0.2)` → `Spec IR (v0.3)` → `Formal Emitters (v0.4)`

- **Decision**: Scope `v0.1` to per-file extraction, lexical/modality linting, dual-entrypoint CFG AST parsing, `SymbolEnv`-injected type checking, `cflko check --format json`, and `cflko ast`. Place multi-file `ContractPackage` unification and Contract Template Evaluation in `v0.2`, canonical `SpecIR` lowering (plus optional SPPF ambiguity disambiguation) in `v0.3`, and capability-negotiated formal emitters in `v0.4`.
- **Rationale**: Freezing `SpecIR` before defining Contract Templates risks an immediate breaking rewrite once multi-file packages, scoped operations, and completeness rules arrive. Building `AST → Template Evaluation → SpecIR` mirrors the true semantic dependency order while delivering the LLM self-repair loop immediately in `v0.1`.

### 2. Dual-Entrypoint Clause AST and `SymbolEnv`-Injected Type Checker in `v0.1`

- **Decision**: Factor `internal/ast` around four composable primitives (`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`), expose both labeled-block (`ParseIsland`) and slot-clause (`ParseDecls`, `ParseAssertions`, `ParseRules`) entrypoints on `internal/parser`, and pass an explicit `*types.SymbolEnv` into `internal/types` rather than embedding a global symbol table in the parser.
- **Rationale**: Allows `v0.1` standalone files to validate with a default file-wide `SymbolEnv` while letting `v0.2`'s `TemplateEvaluator` construct hierarchical `SymbolEnv` scopes across multi-file packages and imported glossaries without modifying `v0.1` packages.

### 3. Go-Package / CUE-Style Unification for Multi-Document Contracts (`v0.2`)

- **Decision**: Separate **intra-contract document splitting** (multiple `.md` files in a `ContractPackage` merging their slot ASTs in lexicographical path order before template evaluation, reporting dual-file `SourceSpan` diagnostics on symbol/ID collisions) from **cross-contract symbol sharing** (`imports` of packages validated against `glossary/v1`).
- **Rationale**: Directly solves the failure mode where splitting one large contract into `00-model.md`, `01-rules.md`, and `99-invariants.md` would fail per-file template slot checks, while treating a single `.md` file as an `N = 1` `ContractPackage` with zero configuration overhead.

### 4. Canonical Single-Surface Korean Predicates and GitHub-Safe Mermaid Conventions

- **Decision**: Preserve backtick identifier isolation, 3-rule contextual `NL` suppression (including standalone `#` comment collapsing), transitive `초과` (`을`/`를`) vs. nominal-copula `이상`/`이하`/`미만` separation, uniform `만약 [ ... ],` guards, `CFL-E205` prohibition of `MUST_NOT` multi-action chaining, and double-quoted HTML-free Mermaid labels.
- **Rationale**: Guarantees 1-to-1 correspondence between human-audited Stage 3 Korean sentences and formal verification semantics while keeping all diagrams natively renderable on GitHub.

## Risks / Trade-offs

- **[Template × Backend proliferation]** → Restrict `v0.2` to curated built-in templates (`state-machine/v1`, `glossary/v1`; later `func-contract/v1`) whose slots map deterministically to formal verification roles (`State`, `Init`, `Pre`, `Step`, `Inv`).
- **[Cross-file ambiguity when a single Markdown file contains counterexamples]** → Support `ignore` and `slot=<name>` attributes on ```` ```cflko ```` opening fence info strings in `v0.1` (`FenceExtractor`) so illustrative counterexamples are cleanly excluded from package unification.
