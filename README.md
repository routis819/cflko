# cflko

> 🌐 **English** | [한국어](README.ko.md)

**cflko** is a Korean specification language subset, template-neutral Surface AST parser, and contract template evaluator that brings Context-Free Language (CFL) rigor to Korean technical specifications authored in dedicated `.cflko` files. It bridges the gap between human-readable Korean agreements—across single `.cflko` files or multi-file specification packages—and deterministic formal verification backends (such as Lean 4, Quint, and contract test generators).

> **Core Idea:** Let humans and LLM agents brainstorm freely in natural Korean, formalize clauses in standalone `.cflko` files parsed into a **template-neutral Unbound Surface AST** (`v0.1`), bind universal types, comparisons, declarations (`define`), and mutations (`set!`) in the **`cflko/base` prelude** before evaluating `1..N` `.cflko` shards against a **Contract Template** (`v0.2`), and compile evaluated contracts into a backend-neutral **Spec IR** (`v0.3`) for formal verifiers (`v0.4`).

---

## Why cflko?

Natural language specifications—especially in Korean—suffer from omission, boolean attachment ambiguity, implicit context leakage from surrounding prose, and vague qualifiers (`적절히`, `빠르게`, `등`). Formal verification languages (Lean 4, TLA+/Quint), on the other hand, are hard for non-programmers to audit.

`cflko` sits in the middle as a **verifiable, human-auditable contract**:
- **For humans & non-programmers:** Reads like structured Korean in clean `.cflko` files, making it possible to review and sign off on requirements without reading proof scripts or code.
- **For LLM agents:** Provides a strict, machine-checkable target with structured JSON diagnostics (`--format json`) mapped 1:1 to `.cflko` file coordinates for fast self-repair loops.
- **For engineers:** Follows Scheme's 3-tier progression (`read` → `(scheme base)` → domain macros), separating **Korean structural syntax (`v0.1` Unbound Surface AST)** from the **preempted `cflko/base` standard vocabulary** and **branching multi-file Contract Templates (`v0.2`)** so new contract templates reuse core types/relations/definitions automatically without modifying the Korean lexer or parser.

---

## Workflow

`cflko` is designed around a 4-stage human-in-the-loop pipeline:

1. **Brainstorm:** Discuss requirements and edge cases freely with an LLM agent in natural Korean (chat, issues, or companion `.md` rationale documents).
2. **Formalize (`cflko` AST & Template Eval):** The agent drafts standalone `.cflko` files (a single file or a multi-file `ContractPackage` directory with `contract.yaml`) and iterates with `cflko check --format json` (`v0.1` syntax/modality) and `cflko eval --format json` (`v0.2` template/types/completeness) until zero errors remain.
3. **Review & Approve:** Humans audit the **verified Korean `.cflko` contract** (plus any glossary diffs). Approve to proceed, or reject specific clause IDs (`R1`, `I1`) back to Step 1.
4. **Lower & Verify:** Serialize the evaluated contract into canonical **Spec IR** (`v0.3`) to drive formal verification models (Lean 4, Quint) and contract tests (`v0.4`).

---

## v0.1 Scope (Template-Neutral Unbound Surface AST & Surface Linter)

To avoid both the "writing cost paradox" of full-blown Controlled Natural Languages (CNLs) and premature coupling to a single domain template, **v0.1 operates directly on UTF-8 `.cflko` files, fixes only Korean's structural spine ("Korean's parentheses"), and produces an Unbound Surface AST**:

- **First-Class `.cflko` Source Files:** Compiles dedicated `.cflko` files directly (with `# ...` line comments and CRLF-aware 1:1 UTF-8 `SourceSpan` tracking), keeping informal `.md` prose separated from formal semantics.
- **Backtick Operand Isolation:** Domain variable and variant operands are wrapped in backticks (`` `timeout` ``, `` `Status` ``, `` `중단됨` ``), eliminating Hangul morphological boundary ambiguity (such as `길`+`이면` vs. `길이`+`면` = `길이면`) without an NLP POS tagger.
- **Closed Grammatical Spine, Open Form Symbols (`ast.Symbol`):**
  - Core syntax fixes punctuation (`:`, `-`, `{}`, `[]`, `,`, `.`), logical guards (`만약 [ ... ],`, `그리고`, `또는`), grammatical-role particles (`은/는/이/가`, `을/를`, `으로/로`), regular `하다`-verb and `이다/아니다`-copula modal suffixes (`~해야 한다`, `~하지 않아야 한다`, `~할 수 있다`, `~하는 것을 권장한다`, `~하고`, `~하면`, `~이면`), and the forbidden vague-word catalog (`적절히`, `빠르게`, `등`).
  - Block headers (`용어 정의`, `초기 상태`, `규칙`, `불변식`), declaration tags (`상태`, `열거형`, `필드`), type names (`자연수`), role subjects (`시스템`), and verb/relation stems (`변경`, `유지`, `초과`, `이상`) parse as unreserved **`ast.Symbol`** identifiers in `v0.1`. In `v0.2`, universal primitives (`자연수`, `초과`, `이상`, `용어 정의`, `상태`/`열거형`, `필드`, `변경`, `유지`, `불변식`) are preempted once by the **`cflko/base` prelude**, while template-specific structures (`초기 상태`, `규칙`, `시스템`) bind in branching **Contract Templates** (`glossary/v1`, `state-machine/v1`, ...).

---

## Example (`spec/worker.cflko`)

```cflko
# Worker timeout state-machine contract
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

---

## Architecture

> **Full Technical Specification:** See [Architecture and Language Design (`docs/design.md`)](docs/design.md) for the full Mermaid-illustrated 4-layer architecture, UTF-8 `SourceSpan` coordinate math, formal v0.1 Unbound Surface EBNF grammar, `CFL-E*` diagnostic catalog, `v0.2` multi-file `ContractPackage` & Form/Template Evaluator, `v0.3` JSON Spec IR schema, and `v0.4` emitter contracts.

```text
[1..N Specification Files (*.cflko)]
      │  (Direct UTF-8 source validation + 1:1 SourceSpan tracking)
      ▼
[cflko Unbound Surface AST Core]  (v0.1, Go)
      │  1. Lexical, # comment, suffix split & forbidden-word lint (CFL-E1xx)
      │  2. RFC 2119 KO modality, declarative catch & bracket lint (CFL-E2xx)
      │  3. Template-neutral CFG parser -> Unbound Surface AST (CFL-E3xx)
      ▼
[ContractPackage, cflko/base Prelude & Template Evaluator]  (v0.2)
      │  • Unify 1..N *.cflko shards (contract.yaml) + glossary/v1 imports
      │  • Preempt cflko/base types (자연수..), relations (초과/이상..), define & set! (CFL-E4xx)
      │  • Branch into Contract Template (glossary/v1 | state-machine/v1 | ...) & Init ⊨ Inv eval (CFL-E5xx)
      ▼
[Typed Spec IR (JSON v0.1.0, Monomorphized Types)]  (v0.3)
      │
      ├──▶ LeanEmitter         (v0.4: Lean 4 inductive, Init, Step + frame cond, theorems)
      ├──▶ QuintEmitter        (v0.4: State machine init/step + frame cond & invariants)
      └──▶ ContractTestEmitter (v0.4: Capability-negotiated runtime/property adapters)
```

---

## Roadmap

- [ ] **v0.1 (Unbound Surface AST & Surface Linter):** UTF-8 `.cflko` source loader (`CFL-E001`–`CFL-E002`), regular suffix-splitting Korean lexer & forbidden-word linter, template-neutral CFG Surface AST parser (`FileAST`, `BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`), and CLI (`cflko ast`, syntax-level `cflko check --format json`, `cflko version`).
- [ ] **v0.2 (`cflko/base` Prelude, `SymbolEnv` Type Checker & Multi-File Contract Templates):** Preempted `cflko/base` vocabulary & `SymbolEnv` type checker, `1..N` `.cflko` file `ContractPackage` unification (`contract.yaml`), acyclic `imports` DAG, branching Contract Templates (`glossary/v1`, `state-machine/v1`), total concrete `init` completeness, and Go `Init ⊨ Inv` base-case evaluator (`cflko eval`).
- [ ] **v0.3 (Typed Spec IR & Orthogonal SPPF Ambiguity Repair):** Self-contained JSON **Spec IR (`0.1.0`)** lowering with imported `glossary/v1` type monomorphization (`cflko ir`), plus optional SPPF chart-parser ambiguity candidate generation (`CFL-E302`).
- [ ] **v0.4 (Formal Verification Emitters & Drift Check):** Capability-negotiated formal emitters (`LeanEmitter`, `QuintEmitter`, `ContractTestEmitter`) with implicit frame preservation and `cflko emit --check` multi-file `SHA-256` drift detection.

---

## Inspiration & Prior Art

- **Attempto Controlled English (ACE) & EARS:** Controlled natural language patterns that remain auditable by domain stakeholders.
- **Grammatical Framework (GF), Elixir Quoted AST & Rhombus Shrubbery:** Separating unbound surface syntax trees from special-form binding and domain semantics.
- **CUE & Go Packages:** Unifying multi-file declarations into a single logical package evaluated against structural schemas.

---

## Status

Early design and prototyping phase (Go-based implementation).
