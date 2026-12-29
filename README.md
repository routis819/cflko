# cflko

> 🌐 **English** | [한국어](README.ko.md)

**cflko** is a Korean specification language subset, deterministic AST checker, and contract template evaluator that brings Context-Free Language (CFL) rigor to Korean technical specifications. It bridges the gap between human-readable Korean agreements—across single files or multi-document specification packages—and deterministic formal verification backends (such as Lean 4, Quint, and contract test generators).

> **Core Idea:** Let humans and LLM agents brainstorm freely in natural Korean, formalize clauses into **unambiguous `cflko` ASTs**, evaluate `1..N` documents against a **Contract Template** for completeness and consistency, and compile evaluated contracts into a backend-neutral **Spec IR**.

---

## Why cflko?

Natural language specifications—especially in Korean—suffer from omission, boolean attachment ambiguity, context leakage into section headings, and vague qualifiers (`적절히`, `빠르게`, `등`). Formal verification languages (Lean 4, TLA+/Quint), on the other hand, are hard for non-programmers to audit.

`cflko` sits in the middle as a **verifiable, human-auditable contract**:
- **For humans & non-programmers:** Reads like structured Korean, making it possible to review and sign off on requirements without reading proof scripts or code.
- **For LLM agents:** Provides a strict, machine-checkable target with structured JSON diagnostics (`--format json`) for fast self-repair loops.
- **For engineers:** Separates **per-file Korean Clause AST parsing (`v0.1`)** from **multi-document Contract Template evaluation (`v0.2`)** and **Typed Spec IR / formal emitters (`v0.3`–`v0.4`)**, preventing language bloat while supporting multi-file engineering specs.

---

## Workflow

`cflko` is designed around a 4-stage human-in-the-loop pipeline:

1. **Brainstorm:** Discuss requirements and edge cases freely with an LLM agent in natural Korean.
2. **Formalize (`cflko` AST & Template Check):** The agent drafts ```` ```cflko ```` blocks inside Markdown (a single file or a multi-file contract package) and iterates with `cflko check --format json` / `cflko eval` until zero syntax, type, or template completeness errors remain.
3. **Review & Approve:** Humans audit the **verified Korean contract** (plus any new glossary terms). Approve to proceed, or reject specific clause IDs (`R1`, `I1`) back to Step 1.
4. **Lower & Verify:** Serialize the evaluated contract into canonical **Spec IR** (`v0.3`) to drive formal verification models (Lean 4, Quint) and contract tests (`v0.4`).

---

## v0.1 Scope (Core Clause/Block AST & Checker)

To avoid both the "writing cost paradox" of full-blown Controlled Natural Languages (CNLs) and premature IR lock-in, **v0.1 focuses strictly on the per-file `cflko` AST parser, `SymbolEnv`-parameterized type checker, and JSON diagnostic loop**:

- **Markdown `FenceExtractor`:** Extracts ```` ```cflko ```` blocks (with CommonMark §4.5 guards, `ignore` / `slot=<name>` attributes, Unicode `SectionSlug`, and exact UTF-8 `SourceSpan` host coordinates). Prose outside active fences is ignored.
- **Explicit Backtick Identifiers:** Domain types, fields, and enum variants are wrapped in backticks (`` `timeout` ``, `` `Status` ``, `` `중단됨` ``), decoupling tokenization from Korean morphological analyzers (NLP).
- **4 Composable Clause/Block Constructs & Canonical Single-Surface Forms:**
  1. **Definition (`용어 정의`):** Finite domain state enums (`상태`) and typed fields (`필드`).
  2. **Initial State (`초기 상태`):** Base-case state assertions (`- `status`는 `대기`여야 한다.`).
  3. **Rule (`규칙`):** Atomic state transitions (`변경`) and frame preservations (`유지`)—chainable on non-prohibitive rules via `변경하고` / `유지하고`—using RFC 2119 Korean endings (`~해야 한다`, `~하지 않아야 한다`, `~할 수 있다`, `~하는 것을 권장한다`) and `만약 [ ... ],` guards.
  4. **Invariant (`불변식`):** Universal properties across reachable states, using uniform `만약 [ ... ],` conditional guards when guarded.
- **Template-Ready Dual Entrypoints:** Exposes both block-labeled (`ParseIsland`) and clause-list (`ParseDecls`, `ParseAssertions`, `ParseRules`) AST entrypoints plus an environment-injected type checker (`internal/types`) ready for `v0.2` Contract Templates.

---

## Example

````markdown
## State Model & Contract

```cflko
용어 정의:
- 상태 `Status`: {`대기`, `실행중`, `중단됨`}
- 필드 `timeout`: 자연수
- 필드 `status`: `Status`

초기 상태:
- `status`는 `대기`여야 한다.
- `timeout`은 0이어야 한다.

규칙 R1:
만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.

불변식 I1:
만약 [`status`가 `중단됨`이면], `timeout`은 30을 초과해야 한다.
```

````

---

## Architecture

> **Full Technical Specification:** See [Architecture and Language Design (`docs/design.md`)](docs/design.md) for the full Mermaid-illustrated 5-layer architecture, `SourceSpan` coordinate math, formal v0.1 EBNF grammar, `CFL-E*` diagnostic catalog, `v0.2` multi-document `ContractPackage` & Template Evaluator, `v0.3` JSON Spec IR schema, and `v0.4` emitter contracts.

```text
[1..N Markdown Files (.md)]
      │  (Per-file FenceExtractor: active ```cflko islands + SourceSpan)
      ▼
[cflko Core AST Parser & Checker]  (v0.1, Go)
      │  1. Lexical, # comment & forbidden-word lint (CFL-E1xx)
      │  2. Restricted ending, bracket & prohibition-chain lint (CFL-E2xx)
      │  3. Dual-entrypoint CFG parse uniqueness -> Clause/Block AST (CFL-E3xx)
      │  4. SymbolEnv-parameterized symbol & type check (CFL-E4xx)
      ▼
[ContractPackage Unifier & Template Evaluator]  (v0.2)
      │  • Unify 1..N sharded docs + acyclic glossary/v1 imports
      │  • Validate template slots & total-init completeness (state-machine/v1, CFL-E5xx)
      │  • Evaluate concrete base case (Init satisfies Inv) & rule conflicts
      ▼
[Typed Spec IR (JSON v0.1.0)]  (v0.3)
      │
      ├──▶ LeanEmitter         (v0.4: Lean 4 inductive, Init, Step, theorem skeleton)
      ├──▶ QuintEmitter        (v0.4: State machine init/step & invariant checking)
      └──▶ ContractTestEmitter (v0.4: Capability-negotiated runtime/property adapters)
```

### Design Principles
- **Micro-Syntax vs. Macro-Template Separation:** `cflko` core builds unambiguous Korean Clause ASTs; Contract Templates enforce macro-level slot schemas, scoped symbol environments, and completeness *after* AST parsing.
- **Multi-Document Native (`ContractPackage`):** Splitting one large specification across multiple `.md` shards unifies deterministically at the package layer (like Go/CUE packages), while a single `.md` file works with zero configuration (`N = 1`).
- **Explicit Diagnostics & Capability Negotiation:** Ambiguities, uninitialized fields, cross-file symbol collisions, and unsupported backend capabilities (`state_enums`, `numeric_cmp`, `state_machine`, `invariants`, `modal_may`, `unbounded_string`) fail loudly with exact `(file, span, rule_code, message, hint)` reports.

---

## Roadmap

- [ ] **v0.1 (Core AST & Diagnostics):** Markdown `FenceExtractor`, canonical Korean lexer & forbidden-word linter, dual-entrypoint CFG Clause/Block AST parser, `SymbolEnv`-parameterized type checker, and CLI (`cflko check --format json`, `cflko ast`, `cflko extract`).
- [ ] **v0.2 (Multi-Doc Contract Packages & Template Evaluator):** `1..N` file `ContractPackage` unification, acyclic `imports` DAG, built-in Contract Templates (`state-machine/v1`, `glossary/v1`), total-initialization completeness checks, and concrete Go `Init ⊨ Inv` base-case evaluator (`cflko eval`).
- [ ] **v0.3 (Typed Spec IR & Parse-Forest Disambiguation):** Canonical JSON **Spec IR (`0.1.0`)** lowering from evaluated `ContractPackage`s (`cflko ir`), plus generalized SPPF chart-parser ambiguity candidate generation (`>= 2` trees) for unbracketed drafts.
- [ ] **v0.4 (Formal Verification & Contract Emitters):** Capability-negotiated backend emitters (`LeanEmitter`, `QuintEmitter`, `ContractTestEmitter`) and multi-file `SHA-256` contract drift detection (`cflko emit`).

---

## Inspiration & Prior Art

- **Attempto Controlled English (ACE):** Translating restricted natural language into a formal representation.
- **Grammatical Framework (GF):** Separating abstract syntax (semantics/IR) from concrete syntax (surface language).
- **EARS (Easy Approach to Requirements Syntax):** Keeping human adoption viable via a small set of canonical sentence patterns.
- **CUE & Go Packages:** Unifying multi-file declarations into a single logical package evaluated against structural schemas.

---

## Status

Early design and prototyping phase (Go-based implementation).
