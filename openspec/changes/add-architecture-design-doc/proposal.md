# Proposal

## Why

`cflko` requires an implementation-grade architectural and language specification before Go development begins. Treating `.cflko` as a dedicated source artifact eliminates Markdown container-extraction complexity while keeping prose rationale cleanly separated from formal semantics. Within `.cflko` files, the architecture follows Scheme's three-tier progression (`read` → `(scheme base)` → domain macros/DSLs): **`v0.1` template-neutral Korean Unbound Surface AST parsing** over unreserved `ast.Symbol` identifiers, **`v0.2` `cflko/base` prelude preemption & `SymbolEnv` type checking** (`자연수`, `초과`, `이상`, `용어 정의`, `상태`/`열거형`, `필드`, `변경`, `유지`, `불변식`) feeding **branching multi-file Domain Contract Templates** (`glossary/v1`, `state-machine/v1`, and future templates), **`v0.3` Typed Spec IR serialization**, and **`v0.4` formal verification emitters**.

## What Changes

- Author a unified English specification at `docs/design.md` (paired with a synchronized Korean specification at `docs/design.ko.md`) with eight inline GitHub-compatible ```` ```mermaid ```` diagrams:
  1. **4-Stage Workflow Pipeline** (`flowchart`): Brainstorm → Formalize `.cflko` (Unbound Surface AST, `cflko/base` & Template Eval) → Review & Approve → Lower to Spec IR & Emitters.
  2. **4-Layer System Architecture** (`flowchart`): Template-neutral `.cflko` Unbound Surface AST core (`v0.1`) → multi-file `ContractPackage`, `cflko/base` Prelude & branching Contract Template Evaluator (`v0.2`) → canonical Typed Spec IR (`v0.3`) → capability-negotiated formal emitters (`v0.4`).
  3. **Direct `.cflko` Source Loading & UTF-8 `SourceSpan` Tracking** (`flowchart` + byte-verified `spec/worker.cflko` offset walkthrough): UTF-8, BOM, and control-character validation (`CFL-E001`), empty-file detection (`CFL-E002`), and zero-copy CRLF-aware 1:1 coordinate tracking.
  4. **v0.1 Unbound Surface Grammar & Inflectional Spine** (`flowchart` + Korean token segmentation): Backtick operand isolation, `#` comments + 3-rule `NL` collapsing, signed `Int` literals, grammatical-role particles, closed regular `하다`/copula modal suffixes (including `~한다`/`~이다` declarative catch tokens for `CFL-E201`), and flat `FileAST` (`BlockNode` / `DeclNode` / `ClauseNode` / `CondExpr`) JSON schema.
  5. **v0.1 3-Pass Surface Checker vs. v0.2 `cflko/base` & Template Evaluation Flow** (`flowchart`): Pass 1 (`CFL-E1xx`) → Pass 2 (`CFL-E2xx`) → Pass 3 (`CFL-E3xx` → Unbound Surface AST) → `v0.2` Pass 4a (`cflko/base` Prelude & `SymbolEnv` type check, `CFL-E4xx`) → Pass 4b (Domain Template block/effect schema & completeness/base-case eval, `CFL-E202`, `CFL-E5xx`).
  6. **Diagnostic Payload & LLM Self-Repair Loop** (`sequenceDiagram`): Deterministic `CheckReport` JSON (`valid`, `diagnostics` with cross-file `related` spans).
  7. **Multi-File `ContractPackage`, `cflko/base` Prelude & Branching Template Evaluation (`v0.2`)** (`flowchart`): Explicit `contract.yaml` package detection, `1..N` `*.cflko` shard unification, `glossary/v1` `imports` DAG, non-shadowable `cflko/base` vocabulary vs. `state-machine/v1` / `glossary/v1` template branches, concrete equality `init` completeness (`CFL-E503`), and Go `Init ⊨ Inv` & guard-conflict evaluation (`CFL-E504`).
  8. **Typed Spec IR Schema (`v0.3`) & Formal Emitters (`v0.4`)** (`classDiagram`): Evaluated-contract lowering (including `glossary/v1` imported `TypeDecl` monomorphization), implicit frame preservation (`s'.f = s.f`), capability negotiation (`CFL-E601`), and `cflko emit --check` drift verification.
- Synchronize `README.md` and `README.ko.md` with the standalone `.cflko` 4-layer architecture, `cflko/base` prelude, and `v0.1`–`v0.4` roadmap.

## Capabilities

### New Capabilities

None (`skip_specs: true` — architectural and normative design documentation only).

## Impact

- **Documentation**: Establishes `docs/design.md`, `docs/design.ko.md`, `README.md`, and `README.ko.md` as the coherent baseline for phased implementation issues.
- **Code & Dependencies**: No Go source code or external dependencies introduced in this change.
