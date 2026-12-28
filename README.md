# cflko

**cflko** is a specification language subset, linter, and parser that brings Context-Free Language (CFL) rigor to Korean technical specifications. It bridges the gap between human-readable Korean agreements and deterministic formal verification backends (such as Lean 4, Quint, or future contract-based verifiers).

> **Core Idea:** Let humans and LLM agents brainstorm freely in natural language, formalize the agreed contract into **unambiguous cflko**, verify it deterministically, and compile it to a backend-neutral Spec IR.

---

## Why cflko?

Natural language specifications—especially in Korean—suffer from omission, attachment ambiguity, and vague qualifiers (`적절히`, `빠르게`, `등`). Formal verification languages (Lean 4, TLA+/Quint, etc.), on the other hand, are hard for non-programmers to audit.

`cflko` sits in the middle as a **verifiable, human-auditable contract**:
- **For humans & non-programmers:** Reads like structured Korean, making it possible to review and sign off on requirements without reading proof scripts or code.
- **For LLM agents:** Provides a strict, machine-checkable target. Agents draft `cflko`, receive structured diagnostics from the checker, and iterate until the spec is unambiguous.
- **For engineers:** Parses deterministically into a unique AST and backend-neutral **Spec IR** without coupling the frontend to any single formal verifier.

---

## Workflow

`cflko` is designed around a 4-stage human-in-the-loop pipeline:

1. **Brainstorm:** Discuss requirements and edge cases freely with an LLM agent in natural Korean.
2. **Formalize (`cflko`):** The agent translates the discussion into a `cflko` contract block and runs the deterministic checker until zero syntax, ambiguity, or symbol errors remain.
3. **Review & Approve:** Humans review the **verified `cflko` contract** (plus any new glossary terms introduced). Approve to proceed, or reject specific rule IDs back to Step 1.
4. **Verify & Build:** Emit a typed **Spec IR** from the approved contract to drive formal verification models (e.g., Lean 4, Quint) and/or code generation and contract tests.

---

## v0.1 Scope (Minimum Viable Slice)

To avoid the "writing cost paradox" of full-blown Controlled Natural Languages (CNLs), v0.1 intentionally narrows the scope:

- **Single Container Format (v0.1):** Starts with `FenceExtractor`, parsing only ```` ```cflko ```` fenced blocks inside standard Markdown files. Prose outside these blocks is ignored by the parser.
- **Explicit Identifier Delimiters:** Instead of forcing unnatural Korean particle rules (e.g., fixing all particles to `이`/`은`), identifiers and field names are wrapped in backticks (e.g., `` `timeout` ``, `` `status` ``) to make token boundaries trivial and unambiguous.
- **3 Core Sentence Patterns:**
  1. **Definition (`정의`):** Declare domain states and typed fields.
  2. **Rule (`규칙`):** State transitions and obligations using restricted RFC 2119-style Korean endings (`해야 한다`, `하지 않아야 한다`, `할 수 있다`, `권장한다`).
  3. **Invariant (`불변식`):** Properties that must always hold across valid states.
- **Backend-Agnostic IR First:** v0.1 stops at producing a validated, unique AST/Spec IR (e.g., JSON/JSONC) before attaching specific proof or model-checking emitters.

---

## Example

````markdown
## State Model & Contract

```cflko
용어 정의:
- 상태 `Status`: {`대기`, `실행중`, `중단됨`}
- 필드 `timeout`: 자연수
- 필드 `status`: `Status`

규칙 R1:
만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.

불변식 I1:
`status`가 `중단됨`이면, `timeout`은 30을 초과해야 한다.

```

````

---

## Architecture

```text
[Markdown (.md)]
      │  (Extract ```cflko islands + SourceSpan)
      ▼
[cflko Checker & Parser]  (Go)
      │  1. Forbidden/ambiguous word lint
      │  2. Restricted ending check (RFC 2119 KO)
      │  3. Clause delimiter & symbol resolution
      │  4. Parse uniqueness check (0 = syntax error, >=2 = ambiguity error)
      ▼
[Typed Spec IR]
      │
      ├──▶ LeanEmitter   (Lean 4 structure, Prop, theorem skeleton)
      ├──▶ QuintEmitter  (State machine & invariant checking)
      └──▶ FutureEmitter (Capability-based backend adapters)
```

### Planned Design Principles
- **Container Agnostic Core:** Extractors (`FenceExtractor` now; `TemplateExtractor` and Org-mode later) pass normalized `Island{Scope, Span, Body}` values to the core parser.
- **Explicit Diagnostics:** Ambiguities, undefined symbols, and unsupported backend capabilities fail loudly with `(file, line, rule_code, message)` so both humans and LLM agents can fix them cleanly.
- **Capability Negotiation:** Emitters declare supported features (e.g., `prop`, `contracts`, `state_machine`, `memory_layout`) rather than silently dropping rules.

---

## Roadmap

- [ ] **v0.1:** Markdown extractor, glossary symbol table, 3 core patterns, Go linter/checker, and JSON/JSONC Spec IR output.
- [ ] **v0.2:** Ambiguity detection (unique parse tree verification) and structured diagnostics for LLM repair loops.
- [ ] **v0.3:** Multi-file module namespaces (`imports`/`exports`), template-based contract schema validation (required sections, slots, ID rules), DAG dependency sorting, and incremental hashing.
- [ ] **v0.4:** First formal verification emitter (Lean 4 or Quint) and contract drift detection.

---

## Inspiration & Prior Art

- **Attempto Controlled English (ACE):** Translating restricted natural language into a Discourse Representation Structure (DRS) and formal logic.
- **Grammatical Framework (GF):** Separating abstract syntax (semantics/IR) from concrete syntax (surface language).
- **EARS (Easy Approach to Requirements Syntax):** Keeping human adoption viable by restricting specs to a small set of fixed sentence patterns.

---

## Status

Early design and prototyping phase (Go-based implementation).
