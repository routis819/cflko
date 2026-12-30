# cflko Architecture and Language Design

> 🌐 **English** | [한국어](design.ko.md)

> **Document Status:** Pre-Implementation Architectural & Normative v0.1 Specification  
> **Target Module:** `github.com/routis819/cflko` (Go)  
> **Milestone Scope:** Normative `v0.1` Unbound Surface AST Core + Architectural Blueprints for `v0.2` `cflko/base` Prelude & Multi-File Contract Templates, `v0.3` Spec IR (`0.1.0`), and `v0.4` Formal Emitters

**cflko** is a Context-Free Language (CFL) subset, template-neutral Surface AST parser, and contract template evaluation toolchain for Korean technical specifications authored in dedicated `.cflko` source files. Much as Scheme separates its syntactic `read` phase from the `(scheme base)` standard library (`define`, `let`, `set!`, `>`, `>=`) and downstream domain macros—or as Elixir and Rhombus parse block/call structures into an **Unbound Surface AST** before binding core and domain forms—`cflko` parses `.cflko` Korean clauses into a deterministic **Unbound Surface AST** (`v0.1`), preempts universal types, mathematical comparisons, declarations, and state-mutation primitives in the **`cflko/base` Prelude & `SymbolEnv` Type Checker** before evaluating domain forms (`초기 상태`, `규칙`, `시스템`) across multi-file shards in the **Contract Template Evaluator** (`v0.2`), lowers evaluated contracts into a canonical **Spec IR** (`v0.3`), and emits formal verification models or contract tests (`v0.4`).

This document serves two distinct engineering roles:

1. **Normative v0.1 Implementation Blueprints (Sections 3–6, 9):** Defines UTF-8 `.cflko` source validation and single-pass `SourceSpan` coordinate tracking (`CFL-E001`–`CFL-E002`), lexical tokenization with backtick operand isolation, closed regular `하다`/copula inflectional suffix splitting over open `ast.Symbol` stems, formal template-neutral EBNF grammar (`BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`), deterministic JSON output schemas (`ast`, `check`), and the `v0.1` 3-pass surface checker (`CFL-E0xx`–`CFL-E3xx`).
2. **Architectural Extension Contracts (Sections 1–2, 7–8, 10):** Establishes the 4-stage human-in-the-loop trust model, `v0.2` `cflko/base` prelude preemption & `SymbolEnv` type checking (`CFL-E4xx`) feeding branching Domain Contract Templates (`contract.yaml`, `glossary/v1`, `state-machine/v1`, `CFL-E5xx`), `v0.3` monomorphized JSON **Spec IR (`0.1.0`)** and orthogonal SPPF ambiguity repair, and `v0.4` capability-negotiated formal emitters with implicit frame conditions and `--check` drift verification.

---

## Table of Contents

1. [Workflow and Trust Model](#1-workflow-and-trust-model)
2. [Layered System Architecture](#2-layered-system-architecture)
3. [Source Loading and UTF-8 SourceSpan Mapping](#3-source-loading-and-utf-8-sourcespan-mapping)
4. [Lexical Model and Forbidden-Word Catalog](#4-lexical-model-and-forbidden-word-catalog)
5. [Formal v0.1 Unbound Surface Grammar and Korean Modality](#5-formal-v01-unbound-surface-grammar-and-korean-modality)
6. [Surface Checker Pipeline, Diagnostics, and Repair Loop](#6-surface-checker-pipeline-diagnostics-and-repair-loop)
7. [Multi-File Contract Packages, Base Prelude, and Template Evaluation](#7-multi-file-contract-packages-base-prelude-and-template-evaluation)
8. [Typed Spec IR Schema and Lowering](#8-typed-spec-ir-schema-and-lowering)
9. [Go Package Layout, CLI Specification, and Parse-Forest Extension](#9-go-package-layout-cli-specification-and-parse-forest-extension)
10. [Formal Verification Emitters and Capability Negotiation](#10-formal-verification-emitters-and-capability-negotiation)

---

## 1. Workflow and Trust Model

Natural Korean prose excels at high-bandwidth domain exploration, yet regularly omits subjects, blurs boolean attachment scope, leaks implicit assumptions into surrounding paragraphs or section headings, and relies on subjective qualifiers (`적절히`, `빠르게`, `필요 시`). Direct authoring in formal languages such as Lean 4 or Quint eliminates ambiguity at the cost of excluding non-programmer domain reviewers.

`cflko` resolves this tension through a **4-stage human-in-the-loop pipeline** that separates creative LLM synthesis and informal Markdown notes from deterministic `.cflko` AST/template verification and human sign-off.

### Diagram 1: 4-Stage Human-in-the-Loop Workflow and Trust Boundaries

```mermaid
flowchart TD
    subgraph HumanZone["Human Stakeholder Trust Zone"]
        S1["Stage 1: Brainstorm (Unconstrained Natural Korean)"]
        S3{"Stage 3: Review and Approve (Auditable Korean .cflko Contract)"}
    end

    subgraph CompilerZone["LLM Agent and Deterministic Compiler Zone"]
        S2Draft["Stage 2a: LLM Drafts 1..N .cflko Files in ContractPackage"]
        S2Check{"Stage 2b: v0.1 Surface AST Check & v0.2 Template Form Eval"}
        S4IR["Stage 4a: Lower Evaluated Contract to Typed Spec IR (v0.3)"]
        S4Emit["Stage 4b: Capability-Checked Emitters (v0.4 Lean 4 / Quint / Tests)"]
    end

    S1 -->|"Domain goals and edge cases"| S2Draft
    S2Draft -->|"Standalone .cflko file or multi-file package"| S2Check
    S2Check -->|"Structured JSON diagnostics (CFL-E0xx..E5xx)"| S2Draft
    S2Check -->|"Zero errors, unique AST, template satisfied"| S3
    S3 -->|"Reject specific clause ID (R1 / I1)"| S1
    S3 -->|"Approve contract package and glossary"| S4IR
    S4IR -->|"Validated Spec IR v0.1.0"| S4Emit
```

### Stage-by-Stage Responsibilities and Trust Boundaries

| Stage | Primary Actor | Input Artifact | Output Artifact | Trust & Determinism Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **1. Brainstorm** | Human + LLM Agent | Informal prompts, issue notes, companion `.md` rationale docs | Natural Korean discussion prose | **Untrusted & Ambiguous:** Free-form conversation and external `.md` prose carry zero compiler authority. |
| **2. Formalize** | LLM Agent + `cflko check` / `cflko eval` | Natural Korean agreement | Verified `*.cflko` files (`1..N` shards + optional `contract.yaml`) | **Machine-Verified Syntax, Forms & Completeness:** Drafts iterate until `cflko check --format json` (`v0.1` syntax) and `cflko eval --format json` (`v0.2` template/types) return `valid: true`. |
| **3. Review & Approve** | Human Reviewer | Verified Korean `.cflko` contract + glossary diff | Signed-off contract package or clause rejection (`R1`, `I1`) | **Semantic Authority Gate:** Humans audit readable Korean `.cflko` clauses whose Surface AST and template form bindings are mathematically fixed. |
| **4. Verify & Build** | `cflko ir` (`v0.3`) + Emitters (`v0.4`) | Approved `ContractPackage` | JSON **Spec IR** (`0.1.0`) and formal models | **Deterministic Lowering:** Identical `.cflko` package bytes always produce byte-identical Spec IR and fail loudly on unsupported backend capabilities. |

### Core Trust Invariants

1. **First-Class `.cflko` Source Artifacts:** Just as `.go`, `.cue`, or `.lean` files separate executable definitions from `.md` design prose, `cflko` compiles dedicated `.cflko` files (with `# ...` line comments for inline notes). Companion `.md` documents may explain background rationale or link to `.cflko` files, ensuring surrounding prose and Markdown headings can never leak implicit state into formal semantics.
2. **Zero Silent Coercion:** The compiler never guesses missing subjects, operator precedence across mixed `그리고`/`또는` clauses, unknown template form names, uninitialized state fields, or undeclared state variants. Every violation produces an explicit `CFL-E*` diagnostic mapped to exact `.cflko` file coordinates.
3. **Closed Grammatical Spine, Preempted `cflko/base` Prelude, and Open Domain Templates:** `cflko` fixes Korean's logical delimiters, particles, and RFC 2119 modal suffixes once in `v0.1`, preempts universal types, mathematical comparisons, declarations (`define`), and state-mutation primitives (`set!`) in `v0.2`'s immutable `cflko/base` prelude, and delegates contract section layouts, domain verbs/actors, and completeness obligations to branching `v0.2` Contract Templates.

---

## 2. Layered System Architecture

If `v0.1` hardcoded domain keywords such as `초기 상태`, `규칙`, `사전 조건`, or `반환` directly into its lexer and CFG, adding a new Contract Template would require modifying the core Korean lexer and parser every time. Conversely, if every Contract Template had to redefine universal concepts such as `자연수` (`Nat`), `초과` (`>`), `이상` (`>=`), `용어 정의` (`define`), or `변경` (`set!`), templates would duplicate type-checking logic and risk assigning divergent meanings to standard Korean mathematical and structural terms.

`cflko` resolves both problems across four clean layers aligned 1:1 with milestones `v0.1`–`v0.4`: **Layer 1 (`v0.1`)** parses `.cflko` files into a **template-neutral Unbound Surface AST** over unreserved `ast.Symbol` identifiers; **Layer 2 (`v0.2`)** unifies `1..N` `.cflko` shards into a `ContractPackage`, binds universal primitives and types through the immutable **`cflko/base` Prelude & `SymbolEnv` Type Checker**, and then branches into the active **Domain Contract Template** (`glossary/v1`, `state-machine/v1`, or future templates such as `api-contract/v1`).

### Diagram 2: v0.1–v0.4 4-Layer System Architecture

```mermaid
flowchart TD
    subgraph Layer1["Layer 1: Template-Neutral Unbound Surface AST Core (v0.1)"]
        SRC["UTF-8 .cflko Source Loader & Direct SourceSpan Tracker (CFL-E0xx)"]
        LEX["Pass 1: UTF-8 Lexer, Inflectional Suffix Splitter & Forbidden-Word Lint"]
        MODL["Pass 2: RFC 2119 Modality, Declarative Catch & Delimiter Lint"]
        PAR["Pass 3: Template-Neutral CFG Parser (Block, Decl, SOV Clause, CondExpr)"]
        UAST["Unbound Surface AST Over ast.Symbol (cflko ast)"]
    end

    subgraph Layer2["Layer 2: ContractPackage, cflko/base Prelude & Template Evaluator (v0.2)"]
        PKG["ContractPackage Loader & Unifier (contract.yaml, 1..N .cflko Shards, Imports DAG)"]
        BASE["cflko/base Prelude & SymbolEnv Type Checker (Types, Relations, define/set!)"]
        TMPL["Domain Contract Templates (glossary/v1 | state-machine/v1 | Future Templates)"]
        EVAL["Completeness & Concrete Base-Case Evaluator (Init satisfies Inv)"]
    end

    subgraph Layer3["Layer 3: Canonical Intermediate Representation (v0.3)"]
        IR["Typed Spec IR (JSON v0.1.0, Monomorphized Types, source_files[])"]
    end

    subgraph Layer4["Layer 4: Capability-Negotiated Backends (v0.4)"]
        NEG["Capability Negotiator & SHA-256 Drift Verifier (--check)"]
        LEAN["LeanEmitter (inductive, Init, Step + Frame Cond, Theorems)"]
        QUINT["QuintEmitter (action init/step + Frame Cond, Invariants)"]
        TEST["ContractTestEmitter (Property and Runtime Checks)"]
    end

    SRC --> LEX
    LEX --> MODL
    MODL --> PAR
    PAR --> UAST
    UAST --> PKG
    PKG --> BASE
    BASE --> TMPL
    TMPL --> EVAL
    EVAL --> IR
    IR --> NEG
    NEG --> LEAN
    NEG --> QUINT
    NEG --> TEST
```

### Architectural Separation Principles

- **3-Stage Binding Progression (`Unbound Surface AST` → `cflko/base` Prelude → Domain Contract Template):** Inspired by Scheme's separation of `read`, `(scheme base)`, and domain macros (and Elixir's Quoted AST), Layer 1 treats `"용어 정의"`, `"초기 상태"`, `"규칙"`, `"불변식"`, `"상태"`, `"열거형"`, `"필드"`, `"자연수"`, `"시스템"`, `"변경"`, `"유지"`, `"초과"`, and `"이상"` uniformly as `ast.Symbol` values. At Layer 2, **`cflko/base`** preempts universal primitive types (`자연수`, `정수`, `불리언`, `문자열`), mathematical comparisons (`초과`, `이상`, `이하`, `미만`), core ontology forms (`용어 정의`, `상태`/`열거형`, `필드`), core state-mutation primitives (`변경`, `유지`), and standard pure-assertion invariants (`불변식`) with a strict **No-Shadowing Invariant**, after which the selected **Domain Contract Template** binds template-specific section forms (`초기 상태`, `규칙`), effect permissions, actors (`시스템`), and completeness rules.
- **Why Operands Keep Backticks while Structural Tags Do Not:** In operand positions, unquoted Korean nouns create genuine morphological ambiguity before copula suffixes—for example, standard Korean **`길이면`** splits both as **`길` ("path", consonant-final) + `이면`** and as **`길이` ("length", vowel-final) + `면`**. Wrapping domain operands in backticks (`` `길`이면 `` vs. `` `길이`면 ``) eliminates operand boundary ambiguity completely, whereas block headers (`... :`), declaration tags (``- <tag> `name`:``), and regular `하다`-verb stems (`<stem> + 해야 한다`) are delimited by punctuation or closed inflectional endings with zero ambiguity.
- **Physical `.cflko` File vs. Logical `ContractPackage` Decoupling (Layer 2):** Surface AST parsing runs statelessly per `.cflko` file (`v0.1`), while `cflko/base` `SymbolEnv` construction and Template Evaluation run over a `ContractPackage` unifying `1..N` sharded `.cflko` files (`v0.2`).

### Milestone Capability Progression (`v0.1`–`v0.4`)

| Milestone | Primary Engineering Goal | Core Packages Delivered | CLI Surface Added |
| :--- | :--- | :--- | :--- |
| **v0.1** | **Unbound Surface AST Core & Surface Linter:** Validate UTF-8 `.cflko` source files, split regular `하다`/copula suffixes, flag forbidden words & non-modal endings (`CFL-E0xx`–`CFL-E3xx`), and emit Unbound Surface AST & JSON diagnostics. | `span`, `diag`, `token`, `lexer`, `ast`, `parser`, `checker` | `cflko check`, `cflko ast`, `cflko version` |
| **v0.2** | **`cflko/base` Prelude, `SymbolEnv` Type Checker & Multi-File Contract Templates:** Unify `1..N` `.cflko` shards via `contract.yaml`, resolve `glossary/v1` `imports`, bind `cflko/base` types/relations/forms (`CFL-E4xx`), and evaluate `state-machine/v1` blocks, total `init`, & `Init ⊨ Inv` (`CFL-E5xx`). | `types`, `pkg`, `template`, `eval` | `cflko eval` (and package-aware `cflko check`) |
| **v0.3** | **Typed Spec IR & Orthogonal SPPF Disambiguation:** Lower evaluated contracts (inlining imported `glossary/v1` types) into canonical JSON **Spec IR (`0.1.0`)**; optionally add SPPF chart ambiguity repair (`CFL-E302`). | `ir` (+ optional SPPF `ParseForest` in `parser`) | `cflko ir` |
| **v0.4** | **Formal Emitters, Frame Conditions & Drift Check:** Negotiate capabilities (`CFL-E601`), enforce implicit frame preservation (`s'.f = s.f`), verify `SHA-256` drift (`--check`), and emit Lean 4 / Quint / contract tests. | `emit` (`lean4`, `quint`, `contracts`) | `cflko emit` |

---

## 3. Source Loading and UTF-8 SourceSpan Mapping

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/span`)

Because `cflko` operates directly on dedicated `.cflko` source files rather than fenced blocks embedded inside Markdown containers, **every diagnostic (`CFL-E*`), Surface AST node, and downstream `SpecIR` node maps 1:1 to raw `.cflko` file coordinates** without any intermediate offset table or fence indentation stripping.

### Normative Coordinate Data Structures

Positions use 1-based line numbers, 1-based Unicode code point (UTF-8 rune) columns, and 0-based UTF-8 byte offsets in the `.cflko` file, following half-open `[Start, End)` span semantics:

```go
package span

type Position struct {
    Line   int `json:"line"`   // 1-based line number in .cflko file (>= 1)
    Column int `json:"column"` // 1-based UTF-8 rune index on Line (>= 1)
    Offset int `json:"offset"` // 0-based UTF-8 byte offset in .cflko file (>= 0)
}

type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

### `.cflko` UTF-8 Source Validation and Coordinate Tracking Rules (`v0.1`)

1. **UTF-8 Integrity, BOM Rejection & Control-Character Guard (`CFL-E001`):**
   - Source files MUST be valid UTF-8 without a leading byte-order mark (`U+FEFF`, `0xEF 0xBB 0xBF`). Invalid UTF-8 byte sequences, leading UTF-8 BOMs, bare `\r` bytes not immediately followed by `\n`, and disallowed ASCII control bytes (`0x00`–`0x08`, `0x0B`–`0x0C`, `0x0E`–`0x1F`, `0x7F`) emit `CFL-E001` at the exact offending byte offset.
   - Horizontal tab (`\t`, `0x09`), LF (`\n`, `0x0A`), and CRLF (`\r\n`, `0x0D 0x0A`) are permitted whitespace.
2. **Zero-Copy CRLF-Aware Offset Preservation:**
   - The scanner MUST NOT pre-normalize `\r\n` to `\n` in a mutated byte buffer prior to tokenization, because doing so would shift subsequent `Position.Offset` byte indices relative to the on-disk `.cflko` file.
   - Instead, the cursor scans `src []byte` directly starting at `{Line: 1, Column: 1, Offset: 0}`:
     - On `\n`, advance `Offset += 1`, `Line += 1`, `Column = 1`.
     - On `\r\n`, emit a single logical line break while advancing `Offset += 2`, `Line += 1`, `Column = 1`.
     - On any other decoded UTF-8 rune of byte width `w` (`1`–`4`), advance `Offset += w`, `Column += 1`.
3. **Non-Empty Specification Invariant (`CFL-E002`):**
   - A `.cflko` source file containing zero non-comment tokens (only whitespace and/or `# ...` comments) emits `CFL-E002`.

### Diagram 3: Direct `.cflko` UTF-8 Source Validation and `SourceSpan` Tracking

```mermaid
flowchart LR
    subgraph SourceLayer["Standalone .cflko Source File"]
        FILE["Raw File Bytes (spec/worker.cflko)"]
        VAL["UTF-8, BOM & Control-Byte Validator (internal/span)"]
    end

    subgraph CompilerLayer["Single-Pass Coordinate & Compiler Pipeline"]
        CUR["CRLF-Aware Cursor (Line, UTF-8 Rune Column, Byte Offset)"]
        CORE["Suffix-Splitting Lexer and Unbound Surface Parser"]
    end

    subgraph OutputLayer["1:1 File-Coordinate Outputs"]
        OUT["Diagnostics, Unbound Surface AST, and Spec IR Spans"]
    end

    FILE -->|"Raw UTF-8 bytes"| VAL
    VAL -->|"Invalid UTF-8 / BOM / control byte (E001)"| OUT
    VAL -->|"Validated byte slice"| CUR
    CUR -->|"Exact Position{Line, Column, Offset}"| CORE
    CORE -->|"Empty file (E002) or 1:1 SourceSpan"| OUT
```

### Annotated Line, Column, and Byte Offset Walkthrough (`spec/worker.cflko`)

Consider the canonical specification file `spec/worker.cflko` (`429` UTF-8 bytes total, `14` lines, LF line endings):

```text
Line | Byte  | .cflko File Content (spec/worker.cflko)
-----+-------+-------------------------------------------------------------------------
L01  | 000   | 용어 정의:
L02  | 015   | - 상태 `Status`: {`대기`, `실행중`, `중단됨`}
L03  | 071   | - 필드 `timeout`: 자연수
L04  | 101   | - 필드 `status`: `Status`
L05  | 129   |
L06  | 130   | 초기 상태:
L07  | 145   | - `status`는 `대기`여야 한다.
L08  | 182   | - `timeout`은 0이어야 한다.
L09  | 216   |
L10  | 217   | 규칙 R1:
L11  | 228   | 만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.
L12  | 334   |
L13  | 335   | 불변식 I1:
L14  | 349   | 만약 [`status`가 `중단됨`이면], `timeout`은 30을 초과해야 한다.
```

Because Korean Hangul syllables occupy `3` UTF-8 bytes per `1` Unicode rune while ASCII characters occupy `1` byte per `1` rune, `Column` and `Offset` track distinct indices directly on `spec/worker.cflko`:

1. **Enum variant `` `대기` `` (`L02`, line start byte `15`):** Prefix ``"- 상태 `Status`: {"`` (`16` runes, `20` bytes) → `Start = {Line: 2, Column: 17, Offset: 35}`, `End = {Line: 2, Column: 21, Offset: 43}` (`8` bytes: `2` backticks + `2 × 3` Hangul bytes).
2. **Token `` `timeout` `` in `규칙 R1` (`L11`, line start byte `228`):** Prefix `"만약 ["` (`4` runes, `8` bytes) → `Start = {Line: 11, Column: 5, Offset: 236}`, `End = {Line: 11, Column: 14, Offset: 245}`.
3. **Token `` `중단됨` `` in `규칙 R1` (`L11`, line start byte `228`):** Prefix ``"만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 "`` (`41` runes, `67` bytes) → `Start = {Line: 11, Column: 42, Offset: 295}`, `End = {Line: 11, Column: 47, Offset: 306}`.

---

## 4. Lexical Model and Forbidden-Word Catalog

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/token`, `internal/lexer`)

`cflko` achieves morphology-analyzer-free Korean tokenization **without hardcoding domain template keywords** by relying on a key property of Korean grammar: unlike native Korean adjectives (`같다`, `다르다`, `크다`), **Sino-Korean/nominal `하다` verbs (`<Stem> + 하-`) and `이다/아니다` copulas exhibit zero stem irregularity**. Splitting a closed table of inflectional/modal suffixes yields clean open `SYMBOL` stems (`변경`, `유지`, `초과`, `반환`, `거부`, `이상`, `이하`, `미만`) deterministically.

### Core Lexical Scanning Rules

1. **Backtick Operand Identifier Isolation (`IDENT`):** Domain type names, field names, and enum variant operands MUST be enclosed in single-line ASCII backticks (`` `Status` ``, `` `timeout` ``, `` `중단됨` ``). Unterminated backticks emit `CFL-E101`; empty ```` `` ```` tokens emit `CFL-E102`.
2. **Line Comments (`# ...`) and 3-Condition Newline (`NL`) Collapsing:**
   - Outside backticks and string literals, `#` starts a comment to end-of-line (discarded before `\n` or `\r\n`).
   - A line break emits `NL` **except** when suppressed under any of three conditions:
     1. Current `{...}` or `[...]` nesting depth is `> 0`,
     2. Immediately preceding non-comment token is `COMMA` (`,`) or `V_CONT` (`<Stem>하고`), or
     3. No prior token has been emitted in the `.cflko` file yet, or the most recently emitted token is already `NL` (collapsing leading/consecutive blank lines and standalone `#` comment lines).
3. **Signed Integer Literals vs. List Bullets:**
   - `DASH` (`-`) is emitted when `-` is NOT immediately followed by `[0-9]`; `INT_LIT` matches `-?[0-9]+`.
4. **Closed Inflectional & Modal Suffix Splitting (Solving `CFL-E104` vs. `CFL-E201`):**
   - **Attached Postpositions & Copulas (Immediately Following `IDENT`, `INT_LIT`, `BOOL_LIT`, or `STR_LIT`):** Matched longest-first:
     - Negative copula modals/conditionals: `이 아니어야 한다` | `가 아니어야 한다` (`COP_MOD_NEG`, `MUST_NOT`), `이 아니면` | `가 아니면` (`COP_COND_NEG`), `이 아니다` | `가 아니다` (`COP_DECL` → triggers Pass 2 `CFL-E201`).
     - Positive copula modals/conditionals: `이어야 한다` | `여야 한다` (`COP_MOD_POS`, `MUST`), `일 수 있다` (`COP_MOD_MAY`, `MAY`), `이면` | `면` (`COP_COND_POS`), `이다` (`COP_DECL` → triggers Pass 2 `CFL-E201`).
     - Grammatical-role particles: `으로` | `로` (`PART_DIR`), `이` | `가` (`PART_SUBJ`), `은` | `는` (`PART_TOPIC`), `을` | `를` (`PART_OBJ`), `와` | `과` (`PART_COM`).
   - **Standalone Inflected Predicate Phrases (Non-Empty Hangul `<Stem>` + Closed Suffix):**
     - **Context-Guided `AfterValueExpr` Priority (Preventing Noun Collisions & `이하면` Ambiguity):** In the Section 5 EBNF, a standalone Hangul phrase immediately following an unattached `value_expr` token (`IDENT`, `INT_LIT`, `BOOL_LIT`, or `STR_LIT` with no trailing particle) occurs **exclusively** in the nominal-copula relation slot (`value_expr , NOM_*`), whereas `V_*` verbal predicates always follow a grammatical particle (`PART_*`) and type/header `SYMBOL`s follow `BOF`/`NL`/`DASH`/`COLON`/`SYMBOL`. Therefore:
       1. **When immediately preceded by a `value_expr` token (`AfterValueExpr`):** Match the closed **`NOM_*` nominal-copula suffix table** longest-first *before* `V_*` verbal suffixes: `<Stem>(이|가) 아니어야 한다` (`NOM_MOD_NEG`), `<Stem>(이어야|여야) 한다` (`NOM_MOD_POS`), `<Stem>일 수 있다` (`NOM_MOD_MAY`), `<Stem>(이|가) 아니면` (`NOM_COND_NEG`), `<Stem>(이면|면)` (`NOM_COND_POS` — cleanly lexing `30 이하면` as `Stem: "이하"` rather than `V_COND` `"이" + "하면"`), and `<Stem>(이|가) 아니다` | `<Stem>이다` (`NOM_DECL` → triggers Pass 2 `CFL-E201`, e.g., `30 이상이다` / `30 이상이 아니다`).
       2. **In all other positions:** Match verbal modal, declarative-catch, continuation, and conditional endings longest-first—`<Stem>해야 한다` (`V_MOD_MUST`), `<Stem>하지 않아야 한다` (`V_MOD_MUST_NOT`), `<Stem>할 수 있다` (`V_MOD_MAY`), `<Stem>하는 것을 권장한다` (`V_MOD_SHOULD`), **non-modal declarative catch** `<Stem>한다` (`V_DECL` → Pass 2 `CFL-E201`), `<Stem>하고` (`V_CONT`), `<Stem>하면` (`V_COND`)—followed by unambiguous multi-word `NOM_*` phrases (`<Stem>(이|가) 아니어야 한다`, `<Stem>(이어야|여야) 한다`, `<Stem>일 수 있다`, `<Stem>(이|가) 아니면`, `<Stem>(이|가) 아니다`) and `<Stem>이면` (`NOM_COND_POS`). Keeping single-word `<Stem>이다` and `<Stem>면` active only in `AfterValueExpr` prevents loanword or Sino-Korean nouns in headers and declarations (such as ``- 필드 `sensor`: 라이다`` or ``- 필드 `view`: 화면``) from suffering false suffix splits.
5. **Unreserved Structural `SYMBOL`s and Role Subjects:**
   - Boolean literals `참` / `거짓` match `BOOL_LIT` (when followed by whitespace, punctuation, or an attached particle/copula suffix), and logical keywords `만약` (`KW_IF`), `그리고` (`KW_AND`), `또는` (`KW_OR`) match exact standalone words.
   - Any other standalone Hangul word (after passing the forbidden-word filter below) lexes as an unreserved `SYMBOL` (e.g., `용어`, `정의`, `초기`, `상태`, `규칙`, `불변식`, `필드`, `자연수`). When an unquoted Hangul word outside header/declaration contexts ends in `은`/`는`/`이`/`가` in subject position (e.g., `시스템은`, `서버는`), the scanner splits `<RoleSymbol> + PART_TOPIC/PART_SUBJ` (`SYMBOL("시스템")` + `PART_TOPIC("은")`); bare unquoted words in operand positions where `value_expr` or `:` is expected fail cleanly in Pass 3 (`CFL-E301` with a hint to wrap domain identifiers in backticks).

### v0.1 Token Classification Table (Template-Neutral Core)

| Category | Token Kind | Surface Forms / Pattern | Payload / Role |
| :--- | :--- | :--- | :--- |
| **Logical Framing** | `KW_IF`, `KW_AND`, `KW_OR` | `만약`, `그리고`, `또는` | Core conditional & boolean operators |
| **Clause ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (`R1`, `I1`, `SAFE_01`) | Optional uppercase clause identifier in block headers |
| **Operand Identifier** | `IDENT` | `` `[^`\r\n]+` `` (`` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | Backtick-isolated domain type, field, or variant operand |
| **Structural Symbol** | `SYMBOL` | Unquoted Hangul word (`용어`, `정의`, `필드`, `자연수`, `시스템`) | Unbound form tag, type symbol, or role subject |
| **Scalar Literals** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | Signed integer, boolean, and UTF-8 string constants |
| **Role Particles** | `PART_SUBJ`, `PART_TOPIC`, `PART_OBJ`, `PART_DIR`, `PART_COM` | `이`\|`가`, `은`\|`는`, `을`\|`를`, `으로`\|`로`, `와`\|`과` | Grammatical case markers governing SOV argument slots |
| **Verbal Inflections** | `V_COND`, `V_CONT`, `V_MOD_MUST`, `V_MOD_MUST_NOT`, `V_MOD_MAY`, `V_MOD_SHOULD`, `V_DECL` | `<Stem>하면`, `<Stem>하고`, `<Stem>해야 한다`, `<Stem>하지 않아야 한다`, `<Stem>할 수 있다`, `<Stem>하는 것을 권장한다`, `<Stem>한다` | Carries extracted `Stem` (`변경`, `유지`, `초과`, `반환`, ...) + modality |
| **Nominal-Copula Inflections** | `NOM_COND_POS`, `NOM_COND_NEG`, `NOM_MOD_POS`, `NOM_MOD_NEG`, `NOM_MOD_MAY`, `NOM_DECL` | `<Stem>(이면\|면)`, `<Stem>(이\|가) 아니면`, `<Stem>(이어야\|여야) 한다`, `<Stem>(이\|가) 아니어야 한다`, `<Stem>일 수 있다`, `<Stem>이다`\|`<Stem>(이\|가) 아니다` | Carries extracted relation `Stem` (`이상`, `이하`, `미만`, ...) + modality/polarity |
| **Attached Copulas** | `COP_COND_POS`, `COP_COND_NEG`, `COP_MOD_POS`, `COP_MOD_NEG`, `COP_MOD_MAY`, `COP_DECL` | `이면`\|`면`, `(이\|가) 아니면`, `(이어야\|여야) 한다`, `(이\|가) 아니어야 한다`, `일 수 있다`, `이다`\|`(이\|가) 아니다` | Copula endings attached directly to preceding `value_expr` |
| **Punctuation** | `COLON`, `DASH`, `LBRACE`, `RBRACE`, `LBRACK`, `RBRACK`, `COMMA`, `DOT`, `NL` | `:`, `-`, `{`, `}`, `[`, `]`, `,`, `.`, `\n` | Structural block, set, guard, and statement delimiters |

### Forbidden-Word Scanning Priority and Catalog (`CFL-E103`)

Pass 1 scans non-comment text outside backticks and string literals in two ordered stages before `SYMBOL` or inflectional suffix matching:

1. **Multi-Word Phrase Prefix Match (Longest-First):** Matches `포함하되 이에 국한되지 않고`, `가능한 한`, `필요에 따라`, `상황에 따라`, `일정 시간`, `필요 시`, `잠시 후` at word boundaries.
2. **Whitespace-Word (`어절`) Particle-Stripped Stem Match:** Strips optional trailing particles (`은`/`는`, `이`/`가`, `을`/`를`, `으로`/`로`, `와`/`과`, `에`, `에서`, `의`, `도`, `만`) and checks the stem against single-word forbidden qualifiers (`적절히`, `적절하게`, `빠르게`, `신속히`, `충분히`, `안전하게`, `정상적으로`, `가급적`, `예외적으로`, `곧`, `즉시`, `나중에`, `주기적으로`, `등`, `기타`, `외`, `따위`, `약`, `대략`, `거의`, `대부분`, `수십`, `수백`), emitting `CFL-E103`.

---

## 5. Formal v0.1 Unbound Surface Grammar and Korean Modality

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/ast`, `internal/parser`)

Because block tags, declaration tags, type names, role subjects, and verb/relation stems are all represented as `SYMBOL`-carrying tokens, the entire `v0.1` `.cflko` language collapses into **one compact, template-neutral Context-Free Grammar** parsed through a single `ParseFile` entrypoint.

### Formal v0.1 Unbound Surface EBNF Grammar

```ebnf
(* Unified .cflko file entrypoint: accepts labeled blocks and/or direct top-level items *)
spec_file        = { NL } , file_item , { { NL } , file_item } , { NL } ;
file_item        = block_node | body_item ;

(* 1. Generic Labeled Block: e.g. "용어 정의:", "초기 상태:", "규칙 R1:", "사전 조건 P1:" *)
block_node       = symbol_phrase , [ CLAUSE_ID | IDENT ] , COLON , NL ,
                   body_item , { body_item } ;
symbol_phrase    = SYMBOL , { SYMBOL } ;
body_item        = decl_item | bullet_clause | clause_stmt ;

(* 2. Generic Declaration Item: e.g. "- 상태 `Status`: {...}", "- 필드 `timeout`: 자연수" *)
decl_item        = DASH , symbol_phrase , IDENT , COLON , decl_spec , NL ;
decl_spec        = set_spec | IDENT | symbol_phrase | scalar_lit ;
set_spec         = LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;

(* 3. Unified Korean SOV Clause (covers assertions, invariants, transitions, obligations) *)
bullet_clause    = DASH , clause_core , DOT , NL ;
clause_stmt      = clause_core , DOT , NL ;
clause_core      = [ cond_guard , COMMA ] , subject_ref , pred_chain ;

subject_ref      = ( IDENT | SYMBOL ) , subj_part ;
subj_part        = PART_SUBJ | PART_TOPIC ;

pred_chain       = { cont_pred , [ subject_ref ] } , final_pred ;
cont_pred        = verbal_args , V_CONT ;
final_pred       = verbal_args , ( V_MOD_MUST | V_MOD_MUST_NOT | V_MOD_MAY | V_MOD_SHOULD | V_DECL )
                 | value_expr  , ( NOM_MOD_POS | NOM_MOD_NEG | NOM_MOD_MAY | NOM_DECL )
                 | value_expr  , ( COP_MOD_POS | COP_MOD_NEG | COP_MOD_MAY | COP_DECL ) ;

verbal_args      = [ value_expr , PART_OBJ ] , [ value_expr , PART_COM ] , [ value_expr , PART_DIR ] ;

(* 4. Conditional Guard & Non-Associative Boolean Condition Tree *)
cond_guard       = KW_IF , LBRACK , cond_expr , RBRACK ;
cond_expr        = primary_cond | conj_cond | disj_cond ;
primary_cond     = atomic_cond | LBRACK , cond_expr , RBRACK ;
conj_cond        = primary_cond , KW_AND , primary_cond , { KW_AND , primary_cond } ;
disj_cond        = primary_cond , KW_OR  , primary_cond , { KW_OR  , primary_cond } ;

atomic_cond      = subject_ref , cond_predicate ;
cond_predicate   = verbal_args , V_COND
                 | value_expr  , ( NOM_COND_POS | NOM_COND_NEG )
                 | value_expr  , ( COP_COND_POS | COP_COND_NEG ) ;

value_expr       = IDENT | scalar_lit ;
scalar_lit       = INT_LIT | BOOL_LIT | STR_LIT ;
```

### Deterministic LL(k) Disambiguation Proof

1. **`block_node` vs. `decl_item` vs. `bullet_clause` vs. `clause_stmt`:**
   - Lines starting with `DASH` (`-`) are either `decl_item` (contains `COLON` `:` before `NL`, no trailing `DOT`) or `bullet_clause` (starts with `KW_IF` or `(IDENT|SYMBOL) + subj_part`, ends with `DOT`).
   - Lines not starting with `DASH` are either `block_node` (starts with `SYMBOL`, contains `COLON` + `NL`, and has no `subj_part`) or `clause_stmt` (starts with `KW_IF` or `(IDENT|SYMBOL) + subj_part` and ends with `DOT`).
   - Because `COLON` never occurs in `clause_core` and `subj_part` never occurs in `block_node` headers, every top-level and block-internal item parses deterministically (`|trees| == 1`).
2. **Non-Associative Mixed Boolean Grouping:** `[ A 그리고 B 또는 C ]` has zero derivations (`CFL-E301`), requiring explicit `[ [ A 그리고 B ] 또는 C ]` or `[ A 그리고 [ B 또는 C ] ]` nesting.
3. **Single-Action Prohibition Invariant (`CFL-E205`):** Chaining one or more `cont_pred` (`~하고`) clauses into a `V_MOD_MUST_NOT` (`~하지 않아야 한다`) final predicate is rejected in Pass 2 (`CFL-E205`), preventing human Stage 3 reading (`act_1 ∧ ¬act_2`) from diverging from De Morgan joint negation (`¬(act_1 ∧ act_2)`).

### Diagram 4: v0.1 Template-Neutral Unbound Surface AST Nodes (`internal/ast`)

```mermaid
flowchart TD
    FILE["FileAST (schema_version, file, items[], span)"]
    BLK["BlockNode (tag: Symbol, id: optional, items[])"]
    DCL["DeclNode (tag: Symbol, name: Ident, spec: SetSpec | TypeSym | Lit)"]
    CLS["ClauseNode (bullet: bool, guard: optional CondExpr, subject, predicates[], modality)"]
    CND["CondExpr (And | Or | AtomicCond over VerbStem / RelStem / Copula)"]

    FILE --> BLK
    FILE --> DCL
    FILE --> CLS
    BLK --> DCL
    BLK --> CLS
    CND -->|"Optional 만약 [...] guard"| CLS
```

### Normative `cflko ast` JSON Output Schema (`v0.1`)

`cflko ast <file.cflko>` serializes `*ast.FileAST` deterministically as a flat top-level list of items (guaranteeing non-null `[]` slices):

```go
package ast

import "github.com/routis819/cflko/internal/span"

type FileAST struct {
    SchemaVersion string          `json:"schema_version"` // "0.1.0"
    File          string          `json:"file"`
    Items         []ItemNode      `json:"items"`          // BlockNode | DeclNode | ClauseNode (tagged by "kind")
    Span          span.SourceSpan `json:"span"`
}
```

Each `ItemNode` carries `"kind": "block" | "decl" | "clause"`, preserving unquoted form names as raw strings (`"tag": "용어 정의"`, `"tag": "상태"`, `"stem": "변경"`, `"stem": "초과"`).

---

## 6. Surface Checker Pipeline, Diagnostics, and Repair Loop

> **Specification Tier:** Normative `v0.1` Surface Pipeline (`Passes 1–3`) + `v0.2`–`v0.4` Unified Diagnostic Catalog

In `v0.1`, `cflko check` runs **source validation plus Passes 1–3** (UTF-8/control-byte & non-empty validation, lexical/forbidden-word/suffix scanning, RFC 2119 modality & declarative catch linting, and Unbound Surface CFG parsing) per `.cflko` file. Once `v0.2` adds `internal/types` (`cflko/base` prelude) and `internal/template`, `cflko eval` (and package-aware `cflko check`) runs **Pass 4a (`cflko/base` Prelude & `SymbolEnv` Type Check)** followed by **Pass 4b (Domain Contract Template Schema, Completeness & Base-Case Evaluation)** using the identical `CheckReport` JSON envelope.

### Diagram 5: `v0.1` Surface AST Passes (1–3) Feeding `v0.2` `cflko/base` & Template Evaluation (Pass 4)

```mermaid
flowchart TD
    IN["Validated UTF-8 .cflko Source Bytes (CFL-E001..E002)"]

    subgraph V01Surface["v0.1 Template-Neutral Surface Checker (Passes 1-3)"]
        P1["Pass 1: Lexer, # Comments, NL Collapse, Suffix Split & Forbidden Words (E1xx)"]
        P2["Pass 2: Modality, V_DECL/NOM_DECL/COP_DECL Catch, Period, Brackets & E205 Lint (E2xx)"]
        P3{"Pass 3: Block-Recovering Unbound Surface CFG Parser (E3xx)"}
    end

    subgraph V02Eval["v0.2 cflko/base Prelude & Contract Template Evaluator (Pass 4)"]
        P4A["Pass 4a: cflko/base Prelude Binding & SymbolEnv Type Check (E4xx)"]
        P4B["Pass 4b: Domain Template Block/Effect Gate & Completeness/Eval (E202, E5xx)"]
    end

    UAST["Unbound Surface AST (FileAST / cflko ast)"]
    OUT["Aggregated File-Coordinate CheckReport JSON / Text"]

    IN --> P1
    P1 -->|"Tokens + any CFL-E1xx"| P2
    P2 -->|"Tokens + any CFL-E2xx"| P3
    P3 -->|"trees == 0 or >= 2"| OUT
    P3 -->|"trees == 1"| UAST
    UAST --> P4A
    P4A --> P4B
    P4B --> OUT
```

### Normative `CFL-E*` Diagnostic Code Catalog

| Code | Stage / Milestone | Severity | Summary & Trigger Condition |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | Source (`v0.1`) | `error` | Invalid UTF-8 byte sequence, leading UTF-8 BOM, bare `\r`, or disallowed ASCII control character in `.cflko` file. |
| `CFL-E002` | Source (`v0.1`) | `error` | Empty `.cflko` file (`0` non-comment tokens), or `ContractPackage` directory containing `0` `*.cflko` files. |
| `CFL-E101` | Pass 1 (`v0.1`) | `error` | Unterminated backtick identifier or string literal before end of line. |
| `CFL-E102` | Pass 1 (`v0.1`) | `error` | Empty backtick identifier (```` `` ````). |
| `CFL-E103` | Pass 1 (`v0.1`) | `error` | Forbidden vague, discretionary, or open-ended qualifier detected (`적절히`, `빠르게`, `등이`, `필요 시`, etc.). |
| `CFL-E104` | Pass 1 (`v0.1`) | `error` | Unrecognized token character or malformed numeric/punctuation sequence. |
| `CFL-E201` | Pass 2 (`v0.1`) | `error` | Clause ends with non-modal declarative token (`V_DECL` `<Stem>한다`, `NOM_DECL` `<Stem>이다`/`<Stem>(이\|가) 아니다`, or `COP_DECL` `~이다`/`~아니다`). |
| `CFL-E202` | Pass 4b (`v0.2`) | `error` | Pure assertion block (`불변식` in `cflko/base`, or `초기 상태` in `state-machine/v1`) uses permissive/advisory modality (`MAY` or `SHOULD`). |
| `CFL-E203` | Pass 2 (`v0.1`) | `error` | Missing sentence-final period (`.`) terminating a clause statement. |
| `CFL-E204` | Pass 2 (`v0.1`) | `error` | Unbalanced `{` / `}` or `[` / `]` delimiter inside a `.cflko` file. |
| `CFL-E205` | Pass 2 (`v0.1`) | `error` | Multi-predicate chaining (`~하고`) combined with prohibitive `MUST_NOT` ending (`~하지 않아야 한다`). |
| `CFL-E301` | Pass 3 (`v0.1`) | `error` | Unbound Surface CFG syntax error (`0` derivations), including unquoted operands, missing `만약 [...]`, or ungrouped mixed `그리고`/`또는`. |
| `CFL-E302` | Pass 3 (`v0.3-ext`) | `error` | Structural ambiguity (`>= 2` parse trees in generalized SPPF draft mode); populates `candidates`. |
| `CFL-E401` | Pass 4a (`v0.2`) | `error` | Duplicate type, field, or `CLAUSE_ID` (with `related` span on cross-file collisions); duplicate variant; variant/field collision; or shadowing of a `cflko/base` reserved symbol. |
| `CFL-E402` | Pass 4a (`v0.2`) | `error` | Undeclared `필드`, `상태`/`열거형` type, primitive type symbol, or role subject in the active `SymbolEnv`. |
| `CFL-E403` | Pass 4a (`v0.2`) | `error` | Undeclared enum variant for the target/subject field's declared `상태`/`열거형` type. |
| `CFL-E404` | Pass 4a (`v0.2`) | `error` | Type or `cflko/base` / template verb-valency mismatch (e.g., numeric relation on enum, field type mismatch, negative `Int` on `Nat`, or missing `으로/로` argument on `변경`). |
| `CFL-E405` | Pass 4a (`v0.2`) | `error` | Duplicate target `필드` modified or kept more than once in a single atomic predicate chain. |
| `CFL-E501` | Package (`v0.2`) | `error` | Missing or invalid `contract.yaml` metadata, unknown template ID, or cyclic cross-package `imports`. |
| `CFL-E502` | Pass 4b (`v0.2`) | `error` | Unknown/disallowed block or declaration tag (`용어정의` typo, `불변식` in `glossary/v1`), top-level item outside a block, `Mutate`-effect verb (`변경`/`유지`) inside a `PureAssert` block, unbound verb (`설정`), or missing `CLAUSE_ID`. |
| `CFL-E503` | Template (`v0.2`) | `error` | Template completeness violation (`초기 상태` missing concrete literal equality binding for a declared `필드`, or duplicate initialization). |
| `CFL-E504` | Eval (`v0.2`) | `error` | Base-case or rule consistency failure (concrete `초기 상태` violates an `불변식`, or `MUST` rules with canonical-equal guards conflict). |
| `CFL-E601` | Emitter (`v0.4`) | `error` | Target formal verification emitter lacks a language capability required by the `SpecIR` contract. |

### Structured Diagnostic Envelope Schema

```go
package diag

import "github.com/routis819/cflko/internal/span"

type Severity string

const (
    SeverityError   Severity = "error"
    SeverityWarning Severity = "warning"
)

type RelatedSpan struct {
    Span    span.SourceSpan `json:"span"`
    Message string          `json:"message"`
}

type Diagnostic struct {
    File       string          `json:"file"`
    Span       span.SourceSpan `json:"span"`
    RuleCode   string          `json:"rule_code"`
    Severity   Severity        `json:"severity"`
    ClauseID   string          `json:"clause_id,omitempty"`
    Message    string          `json:"message"`
    Hint       string          `json:"hint,omitempty"`
    Candidates []string        `json:"candidates,omitempty"`
    Related    []RelatedSpan   `json:"related,omitempty"`
}

type CheckReport struct {
    Valid       bool         `json:"valid"`
    Diagnostics []Diagnostic `json:"diagnostics"` // Always non-null ([] when valid)
}
```

Example JSON payload emitted when an LLM draft mistakenly writes ``만약 [`timeout`이 30을 초과하면], 시스템은 빠르게 `status`를 `중단됨`으로 변경한다.`` on line 11 of `spec/worker.cflko` (`변경한다` is lexed as `V_DECL{Stem: "변경"}` in Pass 1 and reported as `CFL-E201` in Pass 2):

```json
{
  "valid": false,
  "diagnostics": [
    {
      "file": "spec/worker.cflko",
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 11, "column": 32, "offset": 283 },
        "end": { "line": 11, "column": 35, "offset": 292 }
      },
      "rule_code": "CFL-E103",
      "severity": "error",
      "clause_id": "R1",
      "message": "Forbidden vague qualifier '빠르게' is not deterministically verifiable.",
      "hint": "Remove '빠르게' or express a concrete numeric bound on a declared field inside 만약 [ ... ],."
    },
    {
      "file": "spec/worker.cflko",
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 11, "column": 54, "offset": 323 },
        "end": { "line": 11, "column": 58, "offset": 335 }
      },
      "rule_code": "CFL-E201",
      "severity": "error",
      "clause_id": "R1",
      "message": "Statement ends with non-modal declarative verb '변경한다'.",
      "hint": "Use a canonical RFC 2119 Korean ending: '변경해야 한다', '변경하지 않아야 한다', '변경할 수 있다', or '변경하는 것을 권장한다'."
    }
  ]
}
```

### Diagram 6: Deterministic LLM Self-Repair Loop

```mermaid
sequenceDiagram
    participant H as "Human Stakeholder"
    participant A as "LLM Specification Agent"
    participant C as "cflko check / eval --format json"
    participant IR as "cflko ir (v0.3 Spec IR)"

    H->>A: "Stage 1: Agree on domain requirements in natural Korean"
    A->>C: "Stage 2: Validate draft .cflko file or ContractPackage"
    loop "Until valid == true"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "Patch exact .cflko SourceSpan guided by rule_code and hint"
        A->>C: "Re-run deterministic validation"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "Stage 3: Present verified Korean .cflko contract and glossary diff"
    alt "Human rejects clause R1 or I1"
        H-->>A: "Feedback on rejected clause ID"
        A->>C: "Revise .cflko contract and re-enter verification loop"
    else "Human approves contract"
        H->>IR: "Stage 4: Lower evaluated ContractPackage to JSON Spec IR"
        IR-->>H: "Deterministic Spec IR v0.1.0 artifact"
    end
```

---

## 7. Multi-File Contract Packages, Base Prelude, and Template Evaluation

> **Specification Tier:** Architectural Blueprint for `v0.2` (`internal/types`, `internal/pkg`, `internal/template`, `internal/eval`)

`v0.2` turns Unbound Surface ASTs from `1..N` `.cflko` files into a fully type-checked, completeness-verified **`EvaluatedContract`**. Rather than forcing every Contract Template to define primitive types, mathematical relations, symbol declarations, and state mutation from scratch, `v0.2` splits symbol binding into two clean tiers—analogous to Scheme's `(scheme base)` standard library feeding domain-specific macros:

1. **`cflko/base` Preempted Prelude (`internal/types`):** Globally binds universal primitive types (`자연수`, `정수`, `불리언`, `문자열`), comparison predicates (`초과`, `이상`, `이하`, `미만`), core ontology forms (`용어 정의`, `상태`/`열거형`, `필드`), core state-mutation primitives (`변경`, `유지`), and standard pure-assertion invariants (`불변식 <CLAUSE_ID>:`) with **immutable, non-shadowable semantics**.
2. **Branching Domain Contract Templates (`internal/template` + `internal/eval`):** Inherit `cflko/base` automatically and layer domain-specific section layouts, per-block effect permissions (`PureAssert` vs. `Mutate`), actor roles, domain verbs, and completeness/consistency checks (`glossary/v1`, `state-machine/v1`, and future templates such as `api-contract/v1`).

### Diagram 7: Multi-File `ContractPackage`, `cflko/base` Prelude, and Branching Templates (`v0.2`)

```mermaid
flowchart TD
    subgraph SharedPkg["Shared Glossary Package (common/contract.yaml: glossary/v1)"]
        G1["common/glossary.cflko (Unbound Surface AST)"]
    end

    subgraph ShardedPkg["Sharded Service ContractPackage (contract.yaml: state-machine/v1)"]
        F1["00-model.cflko (Surface AST: 용어 정의 & 초기 상태)"]
        F2["01-checkout.cflko (Surface AST: 규칙 R1..R4)"]
        F3["02-refund.cflko (Surface AST: 규칙 R5..R7)"]
        F4["99-invariants.cflko (Surface AST: 불변식 I1..I3)"]
    end

    UNI["Package Loader & Lexicographical Shard Unifier (internal/pkg)"]
    BASE["cflko/base Prelude & SymbolEnv Type Checker (internal/types)"]
    T_GLOS["glossary/v1 Template (Definitions Only)"]
    T_SM["state-machine/v1 Template (초기 상태, 규칙, 시스템)"]
    T_API["Future api-contract/v1 Template (입력/출력, 사전/사후 조건)"]
    EVAL["Completeness & Concrete Base-Case Evaluator (internal/eval)"]
    BND["EvaluatedContract (Ready for v0.3 Spec IR Lowering)"]

    G1 -->|"Acyclic imports DAG"| BASE
    F1 --> UNI
    F2 --> UNI
    F3 --> UNI
    F4 --> UNI
    UNI --> BASE
    BASE --> T_GLOS
    BASE --> T_SM
    BASE -.->|"Future branch"| T_API
    T_GLOS --> BND
    T_SM --> EVAL
    EVAL --> BND
```

### Package Discovery, Zero-Dependency `contract.yaml` Grammar, and Directory Disambiguation

1. **Distinguishing a Multi-File `ContractPackage` Directory from Plain `.cflko` Folders:**
   - A directory `<dir>` is treated as a unified multi-file `ContractPackage` **if and only if** `<dir>/contract.yaml` exists. When present, `internal/pkg` loads all `*.cflko` files directly inside `<dir>` in deterministic **UTF-8 lexicographical filename order** (`00-model.cflko`, `01-checkout.cflko`, ...) and merges them into one package (`0` `*.cflko` files in `<dir>` emits `CFL-E002`).
   - When `cflko check <dir>` runs on a plain directory lacking `contract.yaml` (such as `testdata/valid/`), it recursively discovers `*.cflko` files (skipping hidden `.` directories) and checks each `.cflko` file **independently** as a standalone `N = 1` unit—preventing false cross-file symbol collisions. Running `cflko eval <dir>`, `cflko ir <dir>`, or `cflko emit ... <dir>` on a directory without `contract.yaml` emits `CFL-E501`.
   - Single-file invocations (`cflko eval spec/worker.cflko`) wrap that `.cflko` file as an `N = 1` `ContractPackage` defaulting to `contract: "main"` and `template: "state-machine/v1"` (overridable via `--template <id>`).
2. **Zero-Dependency `contract.yaml` Metadata Subset:**
   - To preserve zero third-party runtime dependencies, `internal/pkg` parses a strict, deterministic line-oriented `contract.yaml` subset supporting `contract: <string>`, `template: <string>`, and `imports:` (either inline `[path1, path2]` or `- path` list items, plus `#` comments). Import paths resolve relative to the importing `contract.yaml` directory over an acyclic DAG (`CFL-E501` on cycles, cached via `SHA-256`).

### `cflko/base` Preempted Vocabulary vs. Domain Contract Template Scope

Every Contract Template inherits `cflko/base` and **MUST NOT shadow or redefine** any `cflko/base` symbol with conflicting semantics or particle valency (`CFL-E401`):

| Tier & Role | Preempted / Bound Vocabulary | Fixed Semantics, Valency & Effect Rule |
| :--- | :--- | :--- |
| **`cflko/base` Primitive Types** *(Global, immutable)* | `자연수` (`Nat`, $\ge 0$), `정수` (`Int`), `불리언` (`Bool`), `문자열` (`String`) | Pre-populated in `types.NewBaseEnv()`; available to all templates without re-declaration. |
| **`cflko/base` Relational Predicates** *(Global, `EffectPureAssert`)* | Verbal: `초과` (`>`, `[Obj]`)<br/>Nominal: `이상` (`>=`), `이하` (`<=`), `미만` (`<`)<br/>*(+ attached copulas `==`, `!=`)* | Numeric domain (`Nat`/`Int`) and particle valency fixed once in `internal/types`, unifying `CondExpr` and assertion type checking across all templates (`CFL-E404`). |
| **`cflko/base` Ontology Core** *(Scheme `define` equivalent)* | Block: `용어 정의`<br/>Decl tags: `상태`, `열거형`, `필드` | Builds `*types.SymbolEnv` (`열거형` is a domain-neutral finite-set `{...}` synonym for `상태` so non-state-machine templates read naturally). Distinct enums MAY share variant names; RHS `IDENT` resolves declared `필드`s (`CFL-E404`) before LHS enum variants (`CFL-E403`). |
| **`cflko/base` Mutation Core** *(Scheme `set!` equivalent, `EffectMutate`)* | `변경` (`[Obj: Field, Dir: Value]` → `set`),<br/>`유지` (`[Obj: Field]` → `keep`) | Valency, field-value type compatibility (`CFL-E404`), and single-clause target disjointness (`CFL-E405`) are preempted in `cflko/base`; each template gates *which blocks permit `EffectMutate`* (`CFL-E502`). |
| **`cflko/base` Standard Invariant Form** *(Selectable block, `EffectPureAssert`)* | `불변식 <CLAUSE_ID>:` | Preempts pure-assertion semantics (requires uppercase `CLAUSE_ID`, forbids `MAY`/`SHOULD` `CFL-E202`, `~하고` chaining, and `EffectMutate` verbs `CFL-E502`); templates configure whether `불변식` is allowed/required. |
| **Domain Template Vocabulary** *(Per-template branch)* | **`glossary/v1`:** `용어 정의` only (`불변식` & `EffectMutate` disallowed)<br/>**`state-machine/v1`:** adds `초기 상태`, `규칙 <CLAUSE_ID>:`, default actor `시스템`<br/>*(Future **`api-contract/v1`**: adds `- 입력`/`- 출력`, `사전/사후 조건`, `반환`)* | Defines template-specific blocks, per-block effect gates, actor roles, domain verbs, and completeness/consistency obligations (`CFL-E502`–`CFL-E504`). |

### Two-Stage Semantic Validation (`cflko/base` → `state-machine/v1` & `glossary/v1`)

1. **Pass 4a — `cflko/base` Binding & `SymbolEnv` Type Checking (`internal/types`, `CFL-E401`–`CFL-E405`):**
   - Loads imported `glossary/v1` symbols into a parent `*types.SymbolEnv` rooted at `types.NewBaseEnv()`, then registers the package's `용어 정의` declarations (`상태`/`열거형` requiring `SetSpec`, `필드` requiring a valid `TypeRef`, rejecting duplicate names or `cflko/base` shadowing via `CFL-E401`).
   - Type-checks all `CondExpr` guards, `cflko/base` comparisons (`초과`, `이상`, `이하`, `미만`, copulas `==`/`!=`), and `cflko/base` mutation predicates (`변경`, `유지`), tagging each predicate with its semantic effect (`EffectPureAssert` vs. `EffectMutate`) and verifying single-chain target `필드` disjointness (`CFL-E405`).
2. **Pass 4b — Domain Template Block/Effect Gate & Completeness Evaluation (`internal/template` + `internal/eval`, `CFL-E202`, `CFL-E502`–`CFL-E504`):**
   - **Block & Effect Gate (`CFL-E502`, `CFL-E202`):** Rejects top-level items outside a recognized `BlockNode` and unknown/disallowed block tags (with edit-distance hints on typos like `"용어정의"`). Enforces uppercase `CLAUSE_ID` (`R1`, `I1`) on `"규칙"` and `"불변식"`, rejects `MAY`/`SHOULD` (`CFL-E202`) and `EffectMutate` verbs (`변경`/`유지`, `CFL-E502`) inside `EffectPureAssert` blocks (`"초기 상태"`, `"불변식"`), and binds `state-machine/v1`'s `"규칙"` actor role `"시스템"` (`CFL-E402` on unknown actor, `CFL-E502` on unbound verb stems such as `"설정"`).
   - **Total Concrete Initialization (`CFL-E503`):** Across all unified `.cflko` shards of a `state-machine/v1` package, `초기 상태` MUST constrain **every** declared `필드` exactly once via a **concrete literal equality assertion** (positive `COP_MOD_POS` `==` against a scalar/enum literal).
   - **Decidable `Init ⊨ Inv` & Guard-Conflict Evaluation (`CFL-E504`):** Evaluates every `불변식` over the unique concrete initial state valuation $\sigma_0$ in O(1) without an SMT solver (`Init ⊨ Inv`), and normalizes `CondExpr` trees (flattening associative `그리고`/`또는` chains and sorting commutative children canonically) to reject `MUST` rules with equivalent guards that assign conflicting values to the same `필드`.

---

## 8. Typed Spec IR Schema and Lowering

> **Specification Tier:** Architectural & Schema Blueprint for `v0.3` (`internal/ir`, `"schema_version": "0.1.0"`)

`v0.3` lowers a validated `*template.EvaluatedContract` into a **self-contained, monomorphized JSON Spec IR (`0.1.0`)**.

### Diagram 8: Typed Spec IR Entity Schema (`v0.3`)

```mermaid
classDiagram
    class SpecIR {
        +string schema_version
        +string template
        +string module
        +string[] source_files
        +string[] required_capabilities
        +TypeDecl[] types
        +FieldDecl[] fields
        +Expr[] init
        +RuleDecl[] rules
        +InvariantDecl[] invariants
    }

    class TypeDecl {
        +string name
        +string kind
        +VariantDecl[] variants
        +SourceSpan span
    }

    class VariantDecl {
        +string name
        +SourceSpan span
    }

    class FieldDecl {
        +string name
        +TypeRef type_ref
        +SourceSpan span
    }

    class TypeRef {
        +string kind
        +string name
    }

    class RuleDecl {
        +string id
        +string modality
        +string rule_kind
        +string actor
        +Expr guard
        +Action[] actions
        +SourceSpan span
    }

    class Action {
        +string kind
        +string target_field
        +Expr value
        +SourceSpan span
    }

    class InvariantDecl {
        +string id
        +string modality
        +Expr antecedent
        +Expr consequent
        +SourceSpan span
    }

    class Expr {
        +string kind
        +string op
        +string name
        +string resolved_type
        +string type_name
        +string variant
        +int int_val
        +bool bool_val
        +string str_val
        +Expr operand
        +Expr left
        +Expr right
        +SourceSpan span
    }

    class SourceSpan {
        +string file
        +Position start
        +Position end
    }

    SpecIR *-- "0..*" TypeDecl : "types"
    TypeDecl *-- "1..*" VariantDecl : "variants"
    SpecIR *-- "0..*" FieldDecl : "fields"
    FieldDecl *-- "1" TypeRef : "type_ref"
    SpecIR *-- "0..*" Expr : "init"
    SpecIR *-- "0..*" RuleDecl : "rules"
    RuleDecl *-- "0..1" Expr : "guard"
    RuleDecl *-- "1..*" Action : "actions"
    Action *-- "0..1" Expr : "value"
    SpecIR *-- "0..*" InvariantDecl : "invariants"
    InvariantDecl *-- "0..1" Expr : "antecedent"
    InvariantDecl *-- "1" Expr : "consequent"
    RuleDecl *-- "1" SourceSpan : "span"
    InvariantDecl *-- "1" SourceSpan : "span"
```

### Canonical Evaluated-Contract-to-IR Lowering Rules

1. **Imported `glossary/v1` Type Monomorphization:** Any `상태` or `열거형` enum imported from a `glossary/v1` package and referenced by the contract's `fields` is inlined into `SpecIR.types` as `kind: "state_enum"` (retaining its originating `.cflko` glossary file in `TypeDecl.span.file`, and including all contributing glossary and shard `.cflko` paths in lexicographically sorted `SpecIR.source_files[]`) so downstream verifiers consume a single self-contained IR artifact.
2. **Primitive Type & Operator Normalization:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"`; `초과` → `">"`, `이상` → `">="`, `이하` → `"<="`, `미만` → `"<"`, positive copula → `"=="`, negative copula → `"!="`, negative numeric conditions and assertions (`NOM_COND_NEG` / `NOM_MOD_NEG`) → `unary` `"not"` wrapping positive `binary` comparison, `그리고` → `"and"`, `또는` → `"or"`.
3. **No Double Negation on Invariants:** `InvariantDecl.consequent` encodes the full assertion polarity (`"!="` or `unary` `"not"`); emitters MUST evaluate `antecedent => consequent` directly without applying a second negation when `modality == "MUST_NOT"`.
4. **Rule Kind, Action Union & Language Capabilities:** `"MUST"`/`"MAY"` → `rule_kind: "transition"`, `"MUST_NOT"` → `"prohibition"` (`len(actions) == 1`), `"SHOULD"` → `"advisory"`; `"변경"` → `Action{kind: "set"}`, `"유지"` → `Action{kind: "keep"}`; `required_capabilities` sorts exercised tags (`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`), and empty top-level slices serialize as `[]` (never `null`).

### Complete Lowered JSON Spec IR Example (`spec/worker.cflko`)

```json
{
  "schema_version": "0.1.0",
  "template": "state-machine/v1",
  "module": "main",
  "source_files": [
    "spec/worker.cflko"
  ],
  "required_capabilities": [
    "invariants",
    "numeric_cmp",
    "state_enums",
    "state_machine"
  ],
  "types": [
    {
      "name": "Status",
      "kind": "state_enum",
      "variants": [
        {
          "name": "대기",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 2, "column": 17, "offset": 35 },
            "end": { "line": 2, "column": 21, "offset": 43 }
          }
        },
        {
          "name": "실행중",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 2, "column": 23, "offset": 45 },
            "end": { "line": 2, "column": 28, "offset": 56 }
          }
        },
        {
          "name": "중단됨",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 2, "column": 30, "offset": 58 },
            "end": { "line": 2, "column": 35, "offset": 69 }
          }
        }
      ],
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 2, "column": 1, "offset": 15 },
        "end": { "line": 2, "column": 36, "offset": 70 }
      }
    }
  ],
  "fields": [
    {
      "name": "timeout",
      "type_ref": {
        "kind": "primitive",
        "name": "Nat"
      },
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 3, "column": 1, "offset": 71 },
        "end": { "line": 3, "column": 20, "offset": 100 }
      }
    },
    {
      "name": "status",
      "type_ref": {
        "kind": "named",
        "name": "Status"
      },
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 4, "column": 1, "offset": 101 },
        "end": { "line": 4, "column": 24, "offset": 128 }
      }
    }
  ],
  "init": [
    {
      "kind": "binary",
      "op": "==",
      "left": {
        "kind": "field_ref",
        "name": "status",
        "resolved_type": "Status",
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 7, "column": 3, "offset": 147 },
          "end": { "line": 7, "column": 11, "offset": 155 }
        }
      },
      "right": {
        "kind": "enum_lit",
        "type_name": "Status",
        "variant": "대기",
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 7, "column": 13, "offset": 159 },
          "end": { "line": 7, "column": 17, "offset": 167 }
        }
      },
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 7, "column": 3, "offset": 147 },
        "end": { "line": 7, "column": 22, "offset": 180 }
      }
    },
    {
      "kind": "binary",
      "op": "==",
      "left": {
        "kind": "field_ref",
        "name": "timeout",
        "resolved_type": "Nat",
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 8, "column": 3, "offset": 184 },
          "end": { "line": 8, "column": 12, "offset": 193 }
        }
      },
      "right": {
        "kind": "int_lit",
        "int_val": 0,
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 8, "column": 14, "offset": 197 },
          "end": { "line": 8, "column": 15, "offset": 198 }
        }
      },
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 8, "column": 3, "offset": 184 },
        "end": { "line": 8, "column": 21, "offset": 214 }
      }
    }
  ],
  "rules": [
    {
      "id": "R1",
      "modality": "MUST",
      "rule_kind": "transition",
      "actor": "system",
      "guard": {
        "kind": "binary",
        "op": ">",
        "left": {
          "kind": "field_ref",
          "name": "timeout",
          "resolved_type": "Nat",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 11, "column": 5, "offset": 236 },
            "end": { "line": 11, "column": 14, "offset": 245 }
          }
        },
        "right": {
          "kind": "int_lit",
          "int_val": 30,
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 11, "column": 16, "offset": 249 },
            "end": { "line": 11, "column": 18, "offset": 251 }
          }
        },
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 11, "column": 5, "offset": 236 },
          "end": { "line": 11, "column": 24, "offset": 267 }
        }
      },
      "actions": [
        {
          "kind": "set",
          "target_field": "status",
          "value": {
            "kind": "enum_lit",
            "type_name": "Status",
            "variant": "중단됨",
            "span": {
              "file": "spec/worker.cflko",
              "start": { "line": 11, "column": 42, "offset": 295 },
              "end": { "line": 11, "column": 47, "offset": 306 }
            }
          },
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 11, "column": 32, "offset": 283 },
            "end": { "line": 11, "column": 57, "offset": 332 }
          }
        }
      ],
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 10, "column": 1, "offset": 217 },
        "end": { "line": 11, "column": 58, "offset": 333 }
      }
    }
  ],
  "invariants": [
    {
      "id": "I1",
      "modality": "MUST",
      "antecedent": {
        "kind": "binary",
        "op": "==",
        "left": {
          "kind": "field_ref",
          "name": "status",
          "resolved_type": "Status",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 14, "column": 5, "offset": 357 },
            "end": { "line": 14, "column": 13, "offset": 365 }
          }
        },
        "right": {
          "kind": "enum_lit",
          "type_name": "Status",
          "variant": "중단됨",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 14, "column": 15, "offset": 369 },
            "end": { "line": 14, "column": 20, "offset": 380 }
          }
        },
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 14, "column": 5, "offset": 357 },
          "end": { "line": 14, "column": 22, "offset": 386 }
        }
      },
      "consequent": {
        "kind": "binary",
        "op": ">",
        "left": {
          "kind": "field_ref",
          "name": "timeout",
          "resolved_type": "Nat",
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 14, "column": 25, "offset": 389 },
            "end": { "line": 14, "column": 34, "offset": 398 }
          }
        },
        "right": {
          "kind": "int_lit",
          "int_val": 30,
          "span": {
            "file": "spec/worker.cflko",
            "start": { "line": 14, "column": 36, "offset": 402 },
            "end": { "line": 14, "column": 38, "offset": 404 }
          }
        },
        "span": {
          "file": "spec/worker.cflko",
          "start": { "line": 14, "column": 25, "offset": 389 },
          "end": { "line": 14, "column": 47, "offset": 427 }
        }
      },
      "span": {
        "file": "spec/worker.cflko",
        "start": { "line": 13, "column": 1, "offset": 335 },
        "end": { "line": 14, "column": 48, "offset": 428 }
      }
    }
  ]
}
```

---

## 9. Go Package Layout, CLI Specification, and Parse-Forest Extension

> **Specification Tier:** Normative `v0.1` Go Layout & CLI Blueprint + `v0.2`–`v0.4` Package Seams

The Go implementation targets Go `1.24+` with **zero runtime third-party dependencies** across `v0.1`–`v0.3`.

### Target Repository and Go Package Layout

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI entrypoint, subcommand routing, exit-code dispatch
├── internal/
│   ├── span/                # [v0.1] Position, SourceSpan, UTF-8/BOM/control-byte & CRLF cursor
│   ├── diag/                # [v0.1] Diagnostic, RelatedSpan, CheckReport, text/JSON formatters
│   ├── token/               # [v0.1] Template-neutral Token Kind enum, suffix tables, forbidden lexicon
│   ├── lexer/               # [v0.1] UTF-8 scanner, # comments, 3-rule NL collapse, suffix splitter
│   ├── ast/                 # [v0.1] Unbound Surface AST (FileAST, BlockNode, DeclNode, ClauseNode, Symbol)
│   ├── parser/              # [v0.1] Pass 2 surface linter & Pass 3 CFG parser; [v0.3-ext] SPPF ParseForest
│   ├── checker/             # [v0.1] Single-.cflko-file Passes 1-3 surface checker orchestrator
│   ├── types/               # [v0.2] cflko/base prelude (BaseEnv, types, relations, define/set!) & SymbolEnv checker
│   ├── pkg/                 # [v0.2] ContractPackage loader (contract.yaml, *.cflko shards) & imports DAG
│   ├── template/            # [v0.2] Domain Contract Templates over cflko/base (glossary/v1, state-machine/v1)
│   ├── eval/                # [v0.2] Concrete Go evaluator (Init satisfies Inv & canonical guard conflicts)
│   ├── ir/                  # [v0.3] EvaluatedContract -> monomorphized SpecIR v0.1.0 JSON lowering
│   └── emit/                # [v0.4] Capability negotiator, SHA-256 drift checker, formal Emitters
├── docs/
│   ├── design.md            # Unified English architectural and technical specification
│   └── design.ko.md         # Korean translation of the architectural and technical specification
├── testdata/
│   ├── valid/               # Golden .cflko Unbound Surface AST (v0.1) & ContractPackage (v0.2) fixtures
│   └── invalid/             # Golden .cflko CFL-E0xx..E5xx diagnostic test fixtures
├── go.mod
├── README.md
└── README.ko.md
```

**Package Dependency Acyclicity Rule:** Dependencies flow strictly downward:
`span` → `diag` → `token` → `lexer` → `ast` → `parser` → `checker` → `types` → `pkg` → `template` → `eval` → `ir` → `emit` → `cmd/cflko`.

### `cflko` CLI Command Surface Across Milestones

| Subcommand | Milestone | Synopsis & Key Flags | Primary Consumers |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | Runs source validation and Passes 1–3 over `.cflko` files or directories (`v0.2` adds Pass 4 template evaluation automatically when `<path>` contains `contract.yaml` or `--template` is set).<br/>Flags: `--format text\|json`, `--strict-warnings`, `--max-errors <n>` | LLM syntax self-repair loop, CI lint gates |
| `cflko ast [flags] <file.cflko>` | **v0.1** | Validates `<file.cflko>`, runs Passes 1–3, and writes deterministic `FileAST` JSON (`0.1.0`).<br/>Flags: `-o, --output <file>`, `--compact` | Surface AST golden tests, template tooling |
| `cflko version` | **v0.1** | Prints `cflko` binary version and supported Surface AST / Spec IR schema versions. | Tooling & CI environment checks |
| `cflko eval [flags] <file-or-pkg-dir>` | **v0.2** | Loads a single `.cflko` file or `contract.yaml` `ContractPackage` directory (+ `imports`), binds Contract Template forms/verbs, runs `SymbolEnv` type checking, and verifies total `init` & `Init ⊨ Inv`.<br/>Flags: `--template <id>`, `--format text\|json`, `--strict-warnings` | Stage 2/3 contract verification gate |
| `cflko ir [flags] <file-or-pkg-dir>` | **v0.3** | Runs full `cflko eval` pipeline; on `0` errors, writes monomorphized JSON **Spec IR (`0.1.0`)**.<br/>Flags: `-o, --output <file>`, `--compact` | Downstream verification tools, v0.4 emitters |
| `cflko emit --target <backend> [flags] <file-or-pkg-dir>` | **v0.4** | Lowers to `SpecIR`, negotiates capabilities, and writes backend artifacts (or verifies existing artifacts have zero drift when `--check` is set).<br/>Flags: `--target <lean4\|quint\|contracts>`, `-o, --out-dir <dir>`, `--allow-advisory`, `--check` | Formal verification and CI drift pipelines |

### Exit-Code Contract and Orthogonal SPPF Extension (`v0.3-ext`)

- Exit codes: `0` (valid, or `--check` drift-free), `1` (`CFL-E0xx`–`CFL-E5xx` specification/template error, strict warning, or `--check` drift mismatch), `2` (CLI usage / file I/O error), `3` (`CFL-E601` backend capability mismatch).
- **Orthogonal SPPF Disambiguation (`v0.3-ext`):** An optional generalized Earley/SPPF chart mode over a relaxed draft grammar (`relaxed_cond` allowing unbracketed mixed `그리고`/`또는` and unbracketed `만약 <cond>,`, capped at `<= 8` canonical candidates) emits `CFL-E302` without blocking `v0.3` `SpecIR` or `v0.4` emitters.

---

## 10. Formal Verification Emitters and Capability Negotiation

> **Specification Tier:** Architectural Extension Contract (`v0.4`, `internal/emit`)

### Implicit Frame Condition and Backend Semantics

1. **Implicit Frame Preservation (`s'.f = s.f`):** In `state-machine/v1`, any declared state `필드` `f` NOT updated by an `Action{kind: "set", target_field: f}` inside a transition rule's `actions[]` implicitly retains its pre-state value (`s'.f = s.f`). Explicit `유지` (`Action{kind: "keep"}`) documents deliberate frame preservation and enables pure stuttering rules while compiling to the identical frame equality `s'.f = s.f`—preventing both unassigned-variable errors in Quint (`f' = f`) and unconstrained post-state jumps in Lean 4 (`Step s s'`).
2. **Multi-File Drift Verification (`cflko emit --check`):** Every emitted artifact includes a deterministic header comment recording the `SHA-256` digest over all sorted `SpecIR.source_files[]` `.cflko` contents. Passing `--check` re-runs emission in memory and compares both digest headers and byte contents against `--out-dir`, exiting `1` if any `.cflko` shard drifted.

### Normative `Emitter` Interface and Capability Matrix

```go
package emit

import (
    "context"

    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/ir"
)

type Capability string

const (
    CapStateEnums      Capability = "state_enums"
    CapNumericCmp      Capability = "numeric_cmp"
    CapStateMachine    Capability = "state_machine"
    CapInvariants      Capability = "invariants"
    CapModalMay        Capability = "modal_may"
    CapModalShould     Capability = "modal_should"
    CapUnboundedString Capability = "unbounded_string"
)

type Artifact struct {
    RelPath string
    Content []byte
}

type Emitter interface {
    Name() string
    Capabilities() []Capability
    Emit(ctx context.Context, spec *ir.SpecIR) ([]Artifact, []diag.Diagnostic)
}
```

| Language Capability | Triggering Construct | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` / `열거형` `{ ... }` enum declaration | Supported (`inductive`) | Supported (sum / variant type) | Supported (typed enum constants) |
| `numeric_cmp` | `자연수` / `정수` fields & comparisons | Supported (`Nat` / `Int` predicates) | Supported (`int` + `Nat >= 0` guard) | Supported (numeric assertions) |
| `state_machine` | `초기 상태`, `규칙` (`transition` & `prohibition`) | Supported (`Init`, `Step` + frame, `ActionInv`) | Supported (`action init`, `action step` + frame) | Supported (transition runner & prohibition checks) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | Supported (`def Inv : State → Prop` + theorems) | Supported (`val inv : bool` state invariant) | Supported (post-transition assertion hook) |
| `modal_may` | `규칙` ending in `~할 수 있다` (`MAY`) | Supported (relational `Step` disjunction) | Supported (`any` nondeterministic choice) | Supported (permissive post-state validator) |
| `modal_should` | `규칙` ending in `~하는 것을 권장한다` (`SHOULD`) | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | Supported (non-fatal telemetry / warning hook) |
| `unbounded_string` | `문자열` (`String`) field declaration | Supported (`String`) | **Rejected (`CFL-E601`)** *(unless finite bound configured)* | Supported (arbitrary `string` values) |
