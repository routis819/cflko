# Proposal

## Why

`cflko` requires an implementation-grade architectural and language specification before Go development begins. Treating `.cflko` as a dedicated source artifact (rather than embedding specification islands inside Markdown fences) eliminates container-extraction complexity while keeping prose rationale cleanly separated from formal semantics. Within `.cflko` files, the architecture separates **template-neutral Korean Unbound Surface AST parsing (`v0.1`)**—where domain form names (`용어 정의`, `초기 상태`, `규칙`, `불변식`, `상태`, `필드`), type symbols (`자연수`), role subjects (`시스템`), and regular `하다` verb / relation stems (`변경`, `유지`, `초과`, `이상`) parse as unreserved `ast.Symbol` identifiers—from **Contract Template form binding, `SymbolEnv` type checking, and multi-file `ContractPackage` evaluation (`v0.2`)**, **Typed Spec IR serialization (`v0.3`)**, and **formal verification emitters (`v0.4`)**.

## What Changes

- Author a unified English specification at `docs/design.md` (paired with a synchronized Korean specification at `docs/design.ko.md`) with eight inline GitHub-compatible ```` ```mermaid ```` diagrams:
  1. **4-Stage Workflow Pipeline** (`flowchart`): Brainstorm → Formalize `.cflko` (Unbound Surface AST & Template Eval) → Review & Approve → Lower to Spec IR & Emitters.
  2. **4-Layer System Architecture** (`flowchart`): Template-neutral `.cflko` Unbound Surface AST core (`v0.1`) → multi-file `ContractPackage`, Form Binder & Template Evaluator (`v0.2`) → canonical Typed Spec IR (`v0.3`) → capability-negotiated formal emitters (`v0.4`).
  3. **Direct `.cflko` Source Loading & UTF-8 `SourceSpan` Tracking** (`flowchart` + byte-verified `spec/worker.cflko` offset walkthrough): UTF-8, BOM, and control-character validation (`CFL-E001`), empty-file detection (`CFL-E002`), and zero-copy CRLF-aware 1:1 coordinate tracking.
  4. **v0.1 Unbound Surface Grammar & Inflectional Spine** (`flowchart` + Korean token segmentation): Backtick operand isolation, `#` comments + 3-rule `NL` collapsing, signed `Int` literals, grammatical-role particles, closed regular `하다`/copula modal suffixes (including `~한다`/`~이다` declarative catch tokens for `CFL-E201`), and flat `FileAST` (`BlockNode` / `DeclNode` / `ClauseNode` / `CondExpr`) JSON schema.
  5. **v0.1 3-Pass Surface Checker vs. v0.2 Form & Type Evaluation Flow** (`flowchart`): Pass 1 (`CFL-E1xx` lexical & forbidden words) → Pass 2 (`CFL-E2xx` modality, declarative catch, period, bracket & `MUST_NOT` chaining lint) → Pass 3 (`CFL-E3xx` CFG parse uniqueness → Unbound Surface AST) → `v0.2` Pass 4 (`CFL-E4xx`–`CFL-E5xx` Template Form Binding, `SymbolEnv` type checking, completeness & base-case evaluation).
  6. **Diagnostic Payload & LLM Self-Repair Loop** (`sequenceDiagram`): Deterministic `CheckReport` JSON (`valid`, `diagnostics` with cross-file `related` spans).
  7. **Multi-File `ContractPackage`, Form Binding & Template Evaluation (`v0.2`)** (`flowchart`): Explicit `contract.yaml` package detection, `1..N` `*.cflko` shard unification, `glossary/v1` `imports` DAG, form/verb valency binding in `state-machine/v1`, concrete equality `init` completeness (`CFL-E503`), and Go `Init ⊨ Inv` & guard-conflict evaluation (`CFL-E504`).
  8. **Typed Spec IR Schema (`v0.3`) & Formal Emitters (`v0.4`)** (`classDiagram`): Evaluated-contract lowering (including `glossary/v1` imported `TypeDecl` monomorphization), implicit frame preservation (`s'.f = s.f`), capability negotiation (`CFL-E601`), and `cflko emit --check` drift verification.
- Synchronize `README.md` and `README.ko.md` with the standalone `.cflko` 4-layer architecture and `v0.1`–`v0.4` roadmap.

## Capabilities

### New Capabilities

None (`skip_specs: true` — architectural and normative design documentation only).

## Impact

- **Documentation**: Establishes `docs/design.md`, `docs/design.ko.md`, `README.md`, and `README.ko.md` as the coherent baseline for phased implementation issues.
- **Code & Dependencies**: No Go source code or external dependencies introduced in this change.
