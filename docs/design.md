# cflko Architecture and Language Design

> 🌐 **English** | [한국어](design.ko.md)

> **Document Status:** Pre-Implementation Architectural & Normative v0.1 Specification  
> **Target Module:** `github.com/routis819/cflko` (Go)  
> **Milestone Scope:** Normative `v0.1` AST Core + Architectural Blueprints for `v0.2` Multi-Document Contract Templates, `v0.3` Spec IR (`0.1.0`), and `v0.4` Formal Emitters

**cflko** is a Context-Free Language (CFL) subset, deterministic checker, and contract evaluation toolchain for Korean technical specifications. It lets human stakeholders and LLM agents formalize natural Korean agreements into unambiguous **Clause/Block Surface ASTs** (`v0.1`), unify and evaluate **`1..N` Markdown documents against formal Contract Templates** (`v0.2`), lower evaluated contracts into a canonical **Spec IR** (`v0.3`), and generate formal verification or contract-testing artifacts for Lean 4, Quint, and runtime test harnesses (`v0.4`).

This document serves two distinct engineering roles:

1. **Normative v0.1 Implementation Blueprints (Sections 3–6, 9):** Defines exact host-to-island `SourceSpan` coordinate math, fence attributes (`ignore`, `slot`), UTF-8 lexical tokenization with backtick identifiers and canonical single-surface Korean predicates, formal EBNF grammar with reusable Clause AST primitives and dual parser entrypoints, `SymbolEnv`-injected type checking, the `CFL-E*` diagnostic catalog, and the `v0.1` Go package and CLI surface (`cflko check`, `cflko ast`, `cflko extract`).
2. **Architectural Extension Contracts (Sections 1–2, 7–8, 10):** Establishes the 4-stage human-in-the-loop trust model, the `v0.2` multi-document `ContractPackage` unification and **Contract Template Evaluator** (`state-machine/v1`, `glossary/v1`), the `v0.3` evaluated-contract **Typed Spec IR (`0.1.0`)** schema and optional SPPF ambiguity repair, and `v0.4` capability-negotiated formal emitters.

---

## Table of Contents

1. [Workflow and Trust Model](#1-workflow-and-trust-model)
2. [Layered System Architecture](#2-layered-system-architecture)
3. [Container Extraction and SourceSpan Mapping](#3-container-extraction-and-sourcespan-mapping)
4. [Lexical Model and Forbidden-Word Catalog](#4-lexical-model-and-forbidden-word-catalog)
5. [Formal v0.1 Grammar, Clause AST Primitives, and Korean Modality](#5-formal-v01-grammar-clause-ast-primitives-and-korean-modality)
6. [Per-File Checker Pipeline, Env-Parameterized Types, and Repair Loop](#6-per-file-checker-pipeline-env-parameterized-types-and-repair-loop)
7. [Multi-Document Contract Packages and Template Evaluation](#7-multi-document-contract-packages-and-template-evaluation)
8. [Typed Spec IR Schema and Lowering](#8-typed-spec-ir-schema-and-lowering)
9. [Go Package Layout, CLI Specification, and Parse-Forest Extension](#9-go-package-layout-cli-specification-and-parse-forest-extension)
10. [Formal Verification Emitters and Capability Negotiation](#10-formal-verification-emitters-and-capability-negotiation)

---

## 1. Workflow and Trust Model

Natural Korean prose excels at high-bandwidth domain exploration, yet regularly omits subjects, blurs boolean attachment scope, leaks operational context into section headings, and relies on subjective qualifiers (`적절히`, `빠르게`, `필요 시`). Direct authoring in formal languages such as Lean 4 or Quint eliminates ambiguity at the cost of excluding non-programmer domain reviewers.

`cflko` resolves this tension through a **4-stage human-in-the-loop pipeline** that separates creative LLM synthesis from deterministic AST/template verification and human sign-off.

### Diagram 1: 4-Stage Human-in-the-Loop Workflow and Trust Boundaries

```mermaid
flowchart TD
    subgraph HumanZone["Human Stakeholder Trust Zone"]
        S1["Stage 1: Brainstorm (Unconstrained Natural Korean)"]
        S3{"Stage 3: Review and Approve (Auditable Korean Contract Package)"}
    end

    subgraph CompilerZone["LLM Agent and Deterministic Compiler Zone"]
        S2Draft["Stage 2a: LLM Drafts cflko Contract Islands Across 1..N Docs"]
        S2Check{"Stage 2b: cflko AST Checker (v0.1) and Template Evaluator (v0.2)"}
        S4IR["Stage 4a: Lower Evaluated Contract to Typed Spec IR (v0.3)"]
        S4Emit["Stage 4b: Capability-Checked Emitters (v0.4 Lean 4 / Quint / Tests)"]
    end

    S1 -->|"Domain goals and edge cases"| S2Draft
    S2Draft -->|"Markdown doc or multi-file package"| S2Check
    S2Check -->|"Structured JSON diagnostics (CFL-E0xx..E5xx)"| S2Draft
    S2Check -->|"Zero errors, unique AST, template satisfied"| S3
    S3 -->|"Reject specific clause ID (R1 / I1)"| S1
    S3 -->|"Approve contract package and glossary"| S4IR
    S4IR -->|"Validated Spec IR v0.1.0"| S4Emit
```

### Stage-by-Stage Responsibilities and Trust Boundaries

| Stage | Primary Actor | Input Artifact | Output Artifact | Trust & Determinism Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **1. Brainstorm** | Human + LLM Agent | Informal prompts, issue notes, edge-case questions | Natural Korean discussion prose | **Untrusted & Ambiguous:** Free-form prose outside ```` ```cflko ```` blocks (and blocks marked ```` ```cflko ignore ````) carries zero semantic authority. |
| **2. Formalize** | LLM Agent + `cflko check` / `cflko eval` | Natural Korean agreement | Verified ```` ```cflko ```` blocks in `1..N` Markdown files | **Machine-Verified Syntax, Types & Template Completeness:** Drafts iterate until `cflko check --format json` (`v0.1`) and template evaluation (`v0.2`) return `valid: true`. |
| **3. Review & Approve** | Human Reviewer | Verified Korean `cflko` contract + `용어 정의` diff | Signed-off contract package or clause rejection (`R1`, `I1`) | **Semantic Authority Gate:** Humans audit readable Korean clauses whose AST and template slot bindings are mathematically fixed. |
| **4. Verify & Build** | `cflko ir` (`v0.3`) + Emitters (`v0.4`) | Approved `ContractPackage` | JSON **Spec IR** (`0.1.0`) and formal models | **Deterministic Lowering:** Identical package bytes always produce byte-identical Spec IR and fail loudly on unsupported backend capabilities. |

### Core Trust Invariants

1. **Prose Isolation & Explicit Slot Binding:** Surrounding Markdown narrative helps humans understand motivation, and `# ...` comments or ```` ```cflko ignore ```` counterexample blocks aid documentation, but only active ```` ```cflko ```` blocks and explicit Contract Template bindings enter the AST, evaluator, and Spec IR.
2. **Zero Silent Coercion:** The compiler never guesses missing subjects, operator precedence across mixed `그리고`/`또는` clauses, uninitialized state fields under strict templates, or undeclared state variants. Every violation produces an explicit `CFL-E*` diagnostic mapped to exact host file coordinates.
3. **Canonical Surface Minimalism:** Every semantic operator in v0.1 maps to a single canonical Korean surface pattern (with phonological particle/copula allomorphs treated equivalently), ensuring human Stage 3 reading aligns 1-to-1 with formal semantics.

---

## 2. Layered System Architecture

To prevent premature coupling between **Korean sentence syntax** and **macro-level domain metamodels**, `cflko` separates per-file Clause/Block AST construction (`v0.1`) from multi-document Contract Template Evaluation (`v0.2`) and downstream Spec IR / formal verification emission (`v0.3`–`v0.4`).

### Diagram 2: v0.1–v0.4 5-Layer System Architecture

```mermaid
flowchart TD
    subgraph Layer1["Layer 1: Host Container Extractors (v0.1)"]
        FE["FenceExtractor (Markdown cflko Fences, ignore/slot Attrs, SectionSlug)"]
        OE["OrgExtractor (Future Host Container Adapter)"]
    end

    subgraph Layer2["Layer 2: Per-File cflko Clause and Block AST Core (v0.1)"]
        LEX["Pass 1-2: UTF-8 Lexer, Forbidden-Word & Modality Surface Lint"]
        PAR["Pass 3: Dual-Entrypoint CFG Parser (Island Blocks & Slot Clauses)"]
        TYP["Pass 4: SymbolEnv-Parameterized Type Checker (internal/types)"]
        AST["Validated Per-File Clause / Block AST (cflko ast)"]
    end

    subgraph Layer3["Layer 3: Multi-Document Contract Package & Template Evaluator (v0.2)"]
        PKG["ContractPackage Unifier (1..N Sharded Docs + glossary Imports DAG)"]
        TPL["Contract Template Evaluator (state-machine/v1, glossary/v1, Completeness)"]
        EVL["Concrete Base-Case & Conflict Evaluator (Init satisfies Inv)"]
    end

    subgraph Layer4["Layer 4: Canonical Intermediate Representation (v0.3)"]
        IR["Typed Spec IR (JSON Schema v0.1.0, source_files[], capabilities[])"]
    end

    subgraph Layer5["Layer 5: Capability-Negotiated Backends (v0.4)"]
        NEG["Capability Negotiator (Required Language Caps vs Backend)"]
        LEAN["LeanEmitter (inductive, Init, Step, Prop Theorems)"]
        QUINT["QuintEmitter (action init/step, State Invariants)"]
        TEST["ContractTestEmitter (Property and Runtime Checks)"]
    end

    FE --> LEX
    OE --> LEX
    LEX --> PAR
    PAR --> AST
    AST --> TYP
    AST --> PKG
    PKG --> TPL
    TYP -->|"Scoped SymbolEnv validation"| TPL
    TPL --> EVL
    EVL --> IR
    IR --> NEG
    NEG --> LEAN
    NEG --> QUINT
    NEG --> TEST
```

### Architectural Separation Principles

- **Micro-Grammar vs. Macro-Contract Separation (Layer 2 → Layer 3 Boundary):** `cflko` core (`Layer 2`) stops at building unambiguous Korean Clause/Block ASTs (`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`) and providing `SymbolEnv`-injected type-checking primitives. Macro-structure—required sections, scoped operation parameters, total field initialization, and multi-document assembly—lives in the **Contract Template Evaluator (`Layer 3`)** rather than bloating the Korean CFG or locking `v0.1` into a throwaway flat IR.
- **Physical File vs. Logical Contract Package Decoupling (Layer 3 Unification):** Parsing runs statelessly per `.md` file, whereas Template Evaluation runs over a **`ContractPackage`** unifying `1..N` Markdown documents (plus acyclic `imports` of `glossary/v1` packages). A standalone single-file specification (`spec/worker.md`) is simply the `N = 1` default case.
- **Evaluated Contract → Spec IR (Layer 3 → Layer 4 Boundary):** Because `SpecIR` (`v0.3`) is lowered *after* `ContractPackage` unification and template evaluation, downstream formal backends (`Layer 5`) consume a complete, scope-resolved, base-case-checked contract with multi-file `SourceSpan` provenance intact.

### Milestone Capability Progression (`v0.1`–`v0.4`)

| Milestone | Primary Engineering Goal | Core Packages Delivered | CLI Surface Added |
| :--- | :--- | :--- | :--- |
| **v0.1** | **Per-File `cflko` AST Core & LLM Repair Loop:** Extract ```` ```cflko ```` blocks, enforce canonical Korean grammar/modality, expose block & clause AST entrypoints, run `SymbolEnv`-injected type checks, and emit JSON diagnostics. | `span`, `diag`, `extract`, `token`, `lexer`, `ast`, `parser`, `types`, `checker` | `cflko check`, `cflko ast`, `cflko extract`, `cflko version` |
| **v0.2** | **Multi-Doc `ContractPackage` & Template Evaluator:** Unify `1..N` sharded `.md` files, resolve `glossary/v1` `imports` DAG, enforce `state-machine/v1` slot & total-init completeness (`CFL-E5xx`), and evaluate concrete `Init ⊨ Inv` base cases. | `pkg`, `template`, `eval` | `cflko eval` (and directory package support in `cflko check`) |
| **v0.3** | **Typed Spec IR & Parse-Forest Disambiguation:** Serialize evaluated `ContractPackage` instances into canonical JSON **Spec IR (`0.1.0`)**; optionally upgrade Pass 3 to SPPF chart ambiguity candidate generation (`CFL-E302`). | `ir` (+ SPPF `ParseForest` in `parser`) | `cflko ir` |
| **v0.4** | **Formal Verification & Contract Emitters:** Negotiate language capabilities (`CFL-E601`) and emit Lean 4, Quint, or executable contract tests stamped with multi-file bundle `SHA-256` drift digests. | `emit` (`lean4`, `quint`, `contracts`) | `cflko emit` |

---

## 3. Container Extraction and SourceSpan Mapping

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/span`, `internal/extract`)

Because `cflko` contracts live inside human-oriented Markdown documents—and in `v0.2+` span multiple Markdown files within a `ContractPackage`—every diagnostic (`CFL-E*`, `CFL-W*`), AST node, and `SpecIR` node MUST report positions in its **originating host file's coordinate space**.

### Normative Coordinate and Island Data Structures

Positions use 1-based line numbers, 1-based Unicode code point (UTF-8 rune) columns, and 0-based UTF-8 byte offsets, following half-open `[Start, End)` span semantics:

```go
package span

// Position identifies a single point in a UTF-8 encoded source file.
type Position struct {
    Line   int `json:"line"`   // 1-based line number in host file (>= 1)
    Column int `json:"column"` // 1-based UTF-8 rune index on Line (>= 1)
    Offset int `json:"offset"` // 0-based UTF-8 byte offset in host file (>= 0)
}

// SourceSpan represents a half-open range [Start, End) in a specific host file.
type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

`Extractor` implementations emit normalized `Island` records equipped with a per-line `OffsetTable`, a Unicode-preserving `SectionSlug`, and parsed fence info-string attributes (`Slot` and `Ignore`):

```go
package extract

import (
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/span"
)

// Island is a container-agnostic slice of cflko source extracted from a host file.
type Island struct {
    Index         int             // 0-based ordinal of this cflko block within File
    SectionSlug   string          // Unicode-preserving slug of nearest ATX heading (or "default")
    Slot          string          // Optional explicit fence slot attribute (e.g., slot=init), empty if omitted
    Ignore        bool            // True when opening fence carries "ignore" attribute (skipped by compiler)
    FenceIndent   int             // CommonMark opening fence indentation (0..3 spaces)
    LineHostBytes []int           // Host byte offset where island line i begins (after stripped indent)
    ColStripped   []int           // Leading spaces (0..FenceIndent) stripped on island line i
    Span          span.SourceSpan // Host span covering Body [first body byte, closing fence byte)
    Body          string          // Extracted UTF-8 cflko payload normalized to '\n' line endings
}

// Extractor decouples host document formats from the core cflko compiler.
type Extractor interface {
    Extract(filename string, src []byte) ([]Island, []diag.Diagnostic)
}
```

### `FenceExtractor` State Machine Rules (v0.1)

1. **Opening Fence Recognition, CommonMark §4.5 Guard & Info-String Attributes:**
   - While in `Prose` state, a candidate opening fence line begins with `0..3` ASCII spaces followed by `fenceLen >= 3` identical fence characters (`fenceChar` ∈ {`` ` ``, `~`}) and an optional info string.
   - **CommonMark §4.5 Constraint:** When `fenceChar` is `` ` ``, the info string MUST NOT contain any `` ` `` character. Prose lines beginning with inline code spans (such as ```` ```cflko``` 블록은... ````) are rejected as fences and remain ordinary prose.
   - Let whitespace-delimited tokens of the trimmed info string be `[lang, attr_1, ..., attr_m]`:
     - If `lang == "cflko"`, the extractor parses optional attributes (`ignore` sets `Island.Ignore = true` so counterexample snippets in design docs are excluded from compilation; `slot=<name>` records an explicit `v0.2` template slot target on `Island.Slot`; unknown attributes emit `CFL-E004`), enters `CaptureCflko` state, records `FenceIndent` (`0..3`), and binds `SectionSlug` from the most recent ATX heading (`# ...`).
     - Otherwise (including empty info strings or ```` ````markdown ```` wrappers), the extractor enters `SkipForeignFence` state so inner ```` ```cflko ```` examples of shorter fence length (`< fenceLen`) are skipped as literal text.
2. **Unicode-Preserving `SectionSlug` Normalization:**
   - Heading text is trimmed of leading/trailing `#` characters, ASCII uppercase letters are lowercased, all Unicode letters and digits (`unicode.IsLetter(r) || unicode.IsNumber(r)`, preserving Hangul syllables such as `## 상태 모델 및 계약` → `"상태-모델-및-계약"`) are retained, runs of whitespace or hyphens collapse to a single `-`, other punctuation is stripped, and empty results fall back to `"default"`.
3. **Body Capture, Closing Fence & Zero-Island Semantics:**
   - Inside `CaptureCflko`, up to `FenceIndent` leading spaces (`0x20`) are stripped (`ColStripped[i]`), `\r\n` normalizes to `\n`, and `LineHostBytes[i]` records the exact post-indent byte offset in `src`.
   - `CaptureCflko` closes on `^[ ]{0,3}<fenceChar>{fenceLen,}[ \t]*$`. Reaching `EOF` inside `CaptureCflko` emits `CFL-E001` at the unclosed opening fence line.
   - Any active (`Ignore == false`) island containing zero non-comment tokens emits `CFL-E002`.
   - When a host file contains **zero** active ```` ```cflko ```` islands, `cflko check` emits advisory warning `CFL-W002` (exit `0` by default, exit `1` under `--strict-warnings`), whereas `cflko ast`, `cflko ir`, and `cflko emit` on a single 0-island file emit error `CFL-E002` (exit `1`).

### Diagram 3: `FenceExtractor` Pipeline and `SourceSpan` Host-Coordinate Translation

```mermaid
flowchart LR
    subgraph HostLayer["Host Document Space (Markdown)"]
        MD["Host File (spec/worker.md)"]
        FSM["FenceExtractor FSM (Prose / SkipForeign / CaptureCflko)"]
    end

    subgraph IslandLayer["Island-Local Compiler Space"]
        ISL["Active Island (Body, SectionSlug, Slot, OffsetTable)"]
        CORE["Lexer and Dual-Entrypoint CFG Parser"]
    end

    subgraph OutputLayer["Host-Mapped Compiler Outputs"]
        MAP["SpanMapper.ToHost (Line, Rune Column, UTF-8 Byte)"]
        OUT["Diagnostics, Clause AST, and Downstream Spec IR Spans"]
    end

    MD -->|"Raw UTF-8 bytes"| FSM
    FSM -->|"Unclosed fence (E001) or bad attr (E004)"| OUT
    FSM -->|"Active LF body + per-line offsets"| ISL
    ISL --> CORE
    CORE -->|"Local (relLine, relCol, lineByteDelta)"| MAP
    ISL -->|"OffsetTable lookup"| MAP
    MAP -->|"Exact host SourceSpan"| OUT
```

### Host-Coordinate Translation Formulas

Given an island-local coordinate `(relLine, relCol, lineLocalByteDelta)` where `relLine >= 1` is the 1-based line inside `Island.Body`, `relCol >= 1` is the 1-based UTF-8 rune column inside `Island.Body`, and `lineLocalByteDelta >= 0` is the UTF-8 byte offset from the start of `relLine` in `Island.Body`:

```text
hostLine   = island.Span.Start.Line + (relLine - 1)
hostColumn = island.ColStripped[relLine - 1] + relCol
hostOffset = island.LineHostBytes[relLine - 1] + lineLocalByteDelta
```

Hangul syllables (`가`–`힣`) occupy **3 bytes** in UTF-8 (`len("중단됨") == 9` bytes) while counting as **1 rune column** each (`utf8.RuneCountInString("중단됨") == 3` columns). Keeping `Column` in Unicode runes and `Offset` in UTF-8 bytes satisfies both human editor cursors (`line:column`) and zero-copy byte slicing (`src[start.Offset:end.Offset]`).

### Annotated Line, Column, and Byte Offset Walkthrough

Consider the canonical host file `spec/worker.md` (`538` UTF-8 bytes total, LF line endings, `FenceIndent = 0`):

```text
Host Line | Byte  | Island Line | Host File Content (spec/worker.md)
----------+-------+-------------+-------------------------------------------------------------------------
L01       | 000   | (prose)     | # Worker Timeout Specification
L02       | 031   | (prose)     |
L03       | 032   | (prose)     | Prose outside fenced cflko blocks is ignored by the extractor.
L04       | 095   | (prose)     |
L05       | 096   | (open)      | ```cflko
L06       | 105   | relLine 01  | 용어 정의:
L07       | 120   | relLine 02  | - 상태 `Status`: {`대기`, `실행중`, `중단됨`}
L08       | 176   | relLine 03  | - 필드 `timeout`: 자연수
L09       | 206   | relLine 04  | - 필드 `status`: `Status`
L10       | 234   | relLine 05  |
L11       | 235   | relLine 06  | 초기 상태:
L12       | 250   | relLine 07  | - `status`는 `대기`여야 한다.
L13       | 287   | relLine 08  | - `timeout`은 0이어야 한다.
L14       | 321   | relLine 09  |
L15       | 322   | relLine 10  | 규칙 R1:
L16       | 333   | relLine 11  | 만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.
L17       | 439   | relLine 12  |
L18       | 440   | relLine 13  | 불변식 I1:
L19       | 454   | relLine 14  | 만약 [`status`가 `중단됨`이면], `timeout`은 30을 초과해야 한다.
L20       | 534   | (close)     | ```
```

Applying the translation formulas to `Island[0]` (`SectionSlug = "worker-timeout-specification"`, `Span.Start = {Line: 6, Column: 1, Offset: 105}`, `Span.End = {Line: 20, Column: 1, Offset: 534}`, `len(Body) == 429` bytes):

1. **Enum variant `` `대기` `` in `상태 Status` (`relLine = 2`, host `L07`, `LineHostBytes[1] = 120`):**
   - Prefix `"- 상태 `Status`: {"` has `16` runes (`20` UTF-8 bytes), so `relCol = 17` and `lineLocalByteDelta = 20`.
   - Token `` `대기` `` has `4` runes (`1 + 3 + 3 + 1 = 8` bytes).
   - Translated `Start`: `{Line: 7, Column: 17, Offset: 140}`; `End`: `{Line: 7, Column: 21, Offset: 148}`.
2. **Token `` `timeout` `` in `규칙 R1` (`relLine = 11`, host `L16`, `LineHostBytes[10] = 333`):**
   - Prefix `"만약 ["` has `4` runes (`8` UTF-8 bytes), so `relCol = 5` and `lineLocalByteDelta = 8`.
   - Token `` `timeout` `` spans `9` ASCII runes (`9` bytes).
   - Translated `Start`: `{Line: 16, Column: 5, Offset: 341}`; `End`: `{Line: 16, Column: 14, Offset: 350}`.
3. **Token `` `중단됨` `` in `규칙 R1` (`relLine = 11`, host `L16`, `LineHostBytes[10] = 333`):**
   - Prefix `"만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 "` has `41` runes (`67` UTF-8 bytes), so `relCol = 42` and `lineLocalByteDelta = 67`.
   - Token `` `중단됨` `` spans `5` runes (`11` UTF-8 bytes).
   - Translated `Start`: `{Line: 16, Column: 42, Offset: 400}`; `End`: `{Line: 16, Column: 47, Offset: 411}`.

---

## 4. Lexical Model and Forbidden-Word Catalog

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/token`, `internal/lexer`)

`cflko` eliminates Korean morphological ambiguity at the lexical layer without an NLP morphological analyzer by combining backtick-delimited domain identifiers, phonological particle allomorph equivalence, and a **strict one-canonical-surface-form-per-operator** predicate vocabulary.

### Core Lexical Scanning Rules

1. **Backtick Identifier Isolation (`IDENT`):** Every domain type name, field name, and state enum variant MUST be enclosed in ASCII backticks on a single line (`` `Status` ``, `` `timeout` ``, `` `중단됨` ``). Missing closing backticks emit `CFL-E101`; empty ```` `` ```` tokens emit `CFL-E102`.
2. **Line Comments (`# ...`) and Contextual Newline (`NL`) Continuation:**
   - Outside backticks and string literals, `#` starts a line comment running to the end of the line (excluding `\n`). Comments are discarded by the lexer.
   - Newlines (`\n`) normally emit statement-separating `NL` tokens, **except** that `\n` is suppressed as whitespace whenever:
     1. Current bracket/brace nesting depth (`{...}` or `[...]`) is `> 0` (allowing multi-line state sets and multi-line boolean guards),
     2. The immediately preceding non-comment token is `COMMA` (`,`), `ACT_SET_CONT` (`변경하고`), or `ACT_KEEP_CONT` (`유지하고`) (allowing multi-line rule actions and line breaks after `만약 [ ... ],`), or
     3. No prior token has been emitted in the island yet, or the most recently emitted token is already `NL` (collapsing leading blank or `#` comment-only lines and consecutive blank/comment lines inside or between blocks into a single `NL`).
3. **Signed Integer Literals vs. List Bullets:**
   - `DASH` (`-`) is emitted when `-` is NOT immediately followed by an ASCII digit `[0-9]` (e.g., `- 상태`, `- 필드`, `- `status`는 ...`).
   - `INT_LIT` matches `-?[0-9]+` (optional `-` immediately adjacent to `[0-9]+` with no space, such as `0`, `30`, `-1`, `-100`). Negative literals are valid for `정수` (`Int`) and rejected by type checking (`CFL-E404`) when paired with `자연수` (`Nat`).
4. **Allomorphic Particle & Copula Equivalence and Unquoted Keyword Stem Boundaries:** Immediately trailing Korean postpositions (`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`) and copula suffixes (`이면`/`면`, `이 아니면`/`가 아니면`, `이어야 한다`/`여야 한다`, `이 아니어야 한다`/`가 아니어야 한다`) normalize phonological consonant/vowel allomorph pairs to identical token kinds regardless of preceding Latin or Hangul spelling. Unlike backtick-delimited `IDENT` tokens, unquoted Hangul keyword stems (`시스템`, `참`, `거짓`) attach directly to particles or copula endings without a delimiter (e.g., `시스템은`, `참이면`, `참으로`, `거짓이어야 한다`); the scanner MUST match these stems by prefix whenever immediately followed by whitespace, punctuation, or a valid attached particle/copula suffix rather than greedily slicing maximal `[가-힣]+` runs first.
5. **Canonical Single-Surface Predicate Separation:**
   - Transitive `>` (`초과하면`, `초과해야 한다`, `초과하지 않아야 한다`) takes an accusative `PART_OBJ` (`을`/`를`) operand (`30을 초과하면`).
   - Nominal comparators `>=`, `<=`, `<` (`이상`, `이하`, `미만`) fuse directly with copula endings (`이상이면`, `이상이어야 한다`, `이하여야 한다`, `미만이면`, etc.) and **never** accept `PART_OBJ` (rejecting ungrammatical `*3을 이상이면` and `*30을 미만해야 한다`).
   - Equality and inequality (`==`, `!=`) use copula forms exclusively (`~이면` / `~이 아니면`, `~이어야 한다` / `~이 아니어야 한다`); synonymous forms (`와/과 같-`, `동일-`, `다르-`) are excluded from v0.1.
   - Actions use fixed actor `시스템` with canonical state-update stem `변경` and frame-preservation stem `유지` (`설정`, `거부`, `반환`, `초기화` are excluded from v0.1).

### v0.1 Token Classification Table

| Category | Token Kind | Canonical Surface Forms / Pattern | Semantic Role |
| :--- | :--- | :--- | :--- |
| **Block Headers** | `KW_DEFS`, `KW_INIT`, `KW_RULE`, `KW_INV` | `용어 정의`, `초기 상태`, `규칙`, `불변식` | Labeled top-level block headers |
| **Glossary Keywords** | `KW_STATE`, `KW_FIELD` | `상태`, `필드` | Declaration item discriminators |
| **Control & Actor** | `KW_IF`, `KW_AND`, `KW_OR`, `KW_SYSTEM` | `만약`, `그리고`, `또는`, `시스템` | Conditional introducer, boolean operators, fixed system actor |
| **Primitive Types** | `PRIM_TYPE` | `자연수` (`Nat`), `정수` (`Int`), `불리언` (`Bool`), `문자열` (`String`) | Built-in scalar domain types |
| **Clause ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (e.g., `R1`, `I1`, `SAFE_01`) | Stable human-reviewable rule and invariant identifiers |
| **Domain Identifier** | `IDENT` | `` `[^`\r\n]+` `` (e.g., `` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | User-defined state types, fields, and enum variant literals |
| **Scalar Literals** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | Signed/unsigned integer, boolean, and UTF-8 string constants |
| **Subject / Topic Particles** | `PART_SUBJ`, `PART_TOPIC` | `이` \| `가` (`PART_SUBJ`), `은` \| `는` (`PART_TOPIC`) | Grammatical subject marker |
| **Object & Direction Particles** | `PART_OBJ`, `PART_DIR` | `을` \| `를` (`PART_OBJ`), `으로` \| `로` (`PART_DIR`) | Direct object/threshold marker and transition target-value marker |
| **Conditional Comparators** | `COND_GT`, `COND_NOM_CMP`, `COND_COP_EQ`, `COND_COP_NEQ` | `초과하면` (`>`); `이상이면` (`>=`) \| `이하이면` (`<=`) \| `미만이면` (`<`); `이면` \| `면` (`==`); `이 아니면` \| `가 아니면` (`!=`) | Terminates an atomic condition inside `만약 [ ... ],` |
| **Assertion Predicates** | `ASSERT_GT`, `ASSERT_NOM_CMP`, `ASSERT_COP_EQ`, `ASSERT_COP_NEQ` | `초과해야 한다` / `초과하지 않아야 한다`; `이상이어야 한다` / `이상이 아니어야 한다` / `이하여야 한다` \| `이하이어야 한다` / `이하가 아니어야 한다` / `미만이어야 한다` / `미만이 아니어야 한다`; `이어야 한다` \| `여야 한다`; `이 아니어야 한다` \| `가 아니어야 한다` | Terminates `Assertion` clauses (`MUST` / `MUST_NOT`) |
| **Chained Action Stems** | `ACT_SET_CONT`, `ACT_KEEP_CONT` | `변경하고`, `유지하고` | Connects non-final atomic actions within a single `규칙` |
| **Final Modal Actions** | `ACT_SET_FINAL`, `ACT_KEEP_FINAL` | `변경해야 한다` / `변경하지 않아야 한다` / `변경할 수 있다` / `변경하는 것을 권장한다`; `유지해야 한다` / `유지하지 않아야 한다` / `유지할 수 있다` / `유지하는 것을 권장한다` | Terminates a `규칙` action chain and supplies rule-wide RFC 2119 modality |
| **Punctuation** | `COLON`, `DASH`, `LBRACE`, `RBRACE`, `LBRACK`, `RBRACK`, `COMMA`, `DOT`, `NL` | `:`, `-`, `{`, `}`, `[`, `]`, `,`, `.`, `\n` | Structural block, set, guard, and statement delimiters |

### Forbidden-Word Scanning Priority and Catalog (`CFL-E103`)

To prevent inflected vague words (such as `등이`, `등을`, `외에`) from being misclassified as generic unrecognized tokens (`CFL-E104`), Pass 1 scans non-comment text outside backticks and string literals in two ordered stages before general keyword matching:

1. **Multi-Word Phrase Prefix Match (Longest-First):** Checks multi-word forbidden phrases (`포함하되 이에 국한되지 않고`, `가능한 한`, `필요에 따라`, `상황에 따라`, `일정 시간`, `필요 시`, `잠시 후`) at the current rune offset followed by whitespace or punctuation.
2. **Whitespace-Word (`어절`) Particle-Stripped Stem Match:** For any standalone Hangul word token, strips an optional trailing Korean particle (`은`/`는`, `이`/`가`, `을`/`를`, `으로`/`로`, `와`/`과`, `에`, `에서`, `의`, `도`, `만`) and checks the remaining stem against single-word forbidden entries (`등`, `기타`, `외`, `따위`, `약`, `대략`, `빠르게`, `적절히`, etc.). Any match emits `CFL-E103` over the full word span.

| Lexicon Category | Forbidden Surface Forms | Failure Rationale | Deterministic Rewrite Pattern |
| :--- | :--- | :--- | :--- |
| **Subjective Manner Adverbs** | `적절히`, `적절하게`, `빠르게`, `신속히`, `충분히`, `안전하게`, `정상적으로` | Unverifiable quality judgement with no observable state predicate | Express an explicit state transition or numeric bound on a declared `필드` |
| **Discretionary Escape Hatches** | `가능한 한`, `가급적`, `필요 시`, `필요에 따라`, `상황에 따라`, `예외적으로` | Hides unspecified guard conditions behind human discretion | State the exact trigger in `만약 [ ... ],` or use `~하는 것을 권장한다` (`SHOULD`) |
| **Indeterminate Temporal Phrases** | `잠시 후`, `곧`, `즉시`, `일정 시간`, `나중에`, `주기적으로` | Lacks discrete tick, counter, or duration field reference | Introduce a duration/tick field (e.g., `` `timeout` ``) with an explicit threshold |
| **Open-Ended Enumerators** | `등`, `기타`, `외`, `따위`, `포함하되 이에 국한되지 않고` | Violates closed-world state enumeration required by model checkers | Enumerate every legal variant inside `상태` `{ ... }` |
| **Approximate Quantifiers** | `약`, `대략`, `거의`, `대부분`, `수십`, `수백` | Non-deterministic numeric boundary | Replace with an exact `INT_LIT` and `이상` / `이하` / `초과` / `미만` |

---

## 5. Formal v0.1 Grammar, Clause AST Primitives, and Korean Modality

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/ast`, `internal/parser`)

To allow `cflko` to parse both standalone labeled islands (`v0.1`) and slot-typed Contract Template sections (`v0.2`—such as `## 초기 상태`, `## 사전 조건`, or `## 전이 규칙` where repeating an inner block header is unnecessary), the formal CFG is factored into **four orthogonal Clause AST primitives** (`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`) wrapped by optional labeled top-level blocks.

### Formal v0.1 EBNF Grammar

Notation follows ISO/IEC 14977 conventions (`{ X }` zero or more, `[ X ]` optional, `( X | Y )` alternation, uppercase lexer terminals from Section 4):

```ebnf
(* Entrypoint A: Labeled island blocks (standalone or multi-block fences) *)
spec_island      = { NL } , top_block , { { NL } , top_block } , { NL } ;
top_block        = def_block | init_block | rule_block | invariant_block ;

def_block        = KW_DEFS , COLON , NL , decl_list ;
init_block       = KW_INIT , COLON , NL , bullet_assert_list ;
rule_block       = KW_RULE , CLAUSE_ID , COLON , NL , rule_stmt ;
invariant_block  = KW_INV  , CLAUSE_ID , COLON , NL , assertion_stmt ;

(* Entrypoint B: Slot-composable clause lists (reused by v0.2 Contract Templates) *)
decl_list          = def_item , { def_item } ;
bullet_assert_list = bullet_assertion , { bullet_assertion } ;
assertion_list     = assertion_stmt , { assertion_stmt } ;
rule_list          = rule_stmt , { rule_stmt } ;

(* Primitive 1: Declarations (Decl) *)
def_item         = DASH , ( state_def | field_def ) , NL ;
state_def        = KW_STATE , IDENT , COLON , LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;
field_def        = KW_FIELD , IDENT , COLON , type_ref ;
type_ref         = PRIM_TYPE | IDENT ;

(* Primitive 2: Conditional Guard & Boolean Conditions (CondExpr) *)
cond_guard       = KW_IF , LBRACK , cond_expr , RBRACK ;
cond_expr        = primary_cond | conj_cond | disj_cond ;
primary_cond     = atomic_cond | LBRACK , cond_expr , RBRACK ;
conj_cond        = primary_cond , KW_AND , primary_cond , { KW_AND , primary_cond } ;
disj_cond        = primary_cond , KW_OR  , primary_cond , { KW_OR  , primary_cond } ;

atomic_cond      = IDENT , subj_part , cond_predicate ;
cond_predicate   = value_expr , PART_OBJ , COND_GT
                 | value_expr , COND_NOM_CMP
                 | value_expr , COND_COP_EQ
                 | value_expr , COND_COP_NEQ ;

(* Primitive 3: State / Value Property Assertions (Assertion) *)
bullet_assertion = DASH , prop_clause , DOT , NL ;
assertion_stmt   = [ cond_guard , COMMA ] , prop_clause , DOT , NL ;
prop_clause      = IDENT , subj_part , prop_predicate ;
prop_predicate   = value_expr , PART_OBJ , ASSERT_GT
                 | value_expr , ASSERT_NOM_CMP
                 | value_expr , ASSERT_COP_EQ
                 | value_expr , ASSERT_COP_NEQ ;

(* Primitive 4: Modal Behavioral Action Chains (ModalActionChain) *)
rule_stmt        = [ cond_guard , COMMA ] , actor_subj , action_chain , DOT , NL ;
actor_subj       = KW_SYSTEM , subj_part ;
action_chain     = { cont_action } , final_action ;
cont_action      = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_CONT
                 | IDENT , PART_OBJ , ACT_KEEP_CONT ;
final_action     = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_FINAL
                 | IDENT , PART_OBJ , ACT_KEEP_FINAL ;

(* Atomic value operands and subject/topic particles *)
value_expr       = IDENT | INT_LIT | BOOL_LIT | STR_LIT ;
subj_part        = PART_SUBJ | PART_TOPIC ;
```

### Dual Parser Entrypoints (`internal/parser`)

Exposing both island-block and clause-list entrypoints in `v0.1` ensures `v0.2` Contract Templates compose `cflko` ASTs directly without parser modifications:

```go
package parser

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/extract"
    "github.com/routis819/cflko/internal/token"
)

// ParseIsland parses labeled blocks (용어 정의, 초기 상태, 규칙 <ID>, 불변식 <ID>).
func ParseIsland(isl extract.Island, toks []token.Token) (*ast.IslandAST, []diag.Diagnostic)

// Clause-level entrypoints invoked directly by v0.2 Contract Template slot bindings:
func ParseDecls(isl extract.Island, toks []token.Token) ([]ast.Decl, []diag.Diagnostic)
func ParseAssertions(isl extract.Island, toks []token.Token) ([]ast.Assertion, []diag.Diagnostic)
func ParseRules(isl extract.Island, toks []token.Token) ([]ast.RuleStmt, []diag.Diagnostic)
```

### Key Syntactic and Formal-Semantics Guarantees

1. **Unified Guard Syntax (`만약 [ ... ],`):** Both `rule_stmt` and `assertion_stmt` use `cond_guard` (`만약 [ <cond_expr> ],`) whenever conditional, eliminating rule/invariant guard asymmetry while keeping `NL` suppression inside `[...]` and after `,` ergonomic for multi-line conditions.
2. **Non-Associative Mixed Boolean Grouping:** `cond_expr` separates `conj_cond` (`그리고` chains) from `disj_cond` (`또는` chains). Mixing `그리고` and `또는` at the same bracket level (`[ A 그리고 B 또는 C ]`) has **zero derivations** in v0.1 (`CFL-E301`) and requires explicit `[ [ A 그리고 B ] 또는 C ]` or `[ A 그리고 [ B 또는 C ] ]` grouping.
3. **Atomic Multi-Action Chaining & Rule Modality Semantics:** A single `규칙` with `MUST`, `MAY`, or `SHOULD` modality may chain multiple field updates/preservations (`시스템은 `status`를 `대기`로 변경하고 `timeout`을 0으로 변경해야 한다.`). Combining `변경하고` / `유지하고` chaining with prohibitive `MUST_NOT` (`~하지 않아야 한다`) is **forbidden (`CFL-E205`)** so human Stage 3 reading (`act_1 ∧ ¬act_2`) can never diverge from De Morgan joint negation (`¬(act_1 ∧ act_2)`):

| RFC 2119 Level | AST / IR `modality` | AST / IR `rule_kind` | Canonical Rule Suffix (`변경` / `유지`) | Canonical Assertion Suffix (`초기 상태` / `불변식`) | Formal Verification Semantics |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MUST / SHALL** | `"MUST"` | `"transition"` | `~변경해야 한다` / `~유지해야 한다` | `~초과해야 한다`, `~이상이어야 한다`, `~이하여야 한다`, `~미만이어야 한다`, `~이어야(여야) 한다` | **Deterministic Transition / Invariant:** Enabled guard obligates atomic next-state update `act_1 ∧ ... ∧ act_k`. |
| **MUST NOT / SHALL NOT** | `"MUST_NOT"` | `"prohibition"` | `~변경하지 않아야 한다` / `~유지하지 않아야 한다` | `~초과하지 않아야 한다`, `~이상이 아니어야 한다`, `~이하가 아니어야 한다`, `~미만이 아니어야 한다`, `~이(가) 아니어야 한다` | **Transition Prohibition (Action Invariant):** Single action only (`CFL-E205` if chained). When guard holds, forbids next-state transition satisfying `¬act_1`. |
| **MAY / OPTIONAL** | `"MAY"` | `"transition"` | `~변경할 수 있다` / `~유지할 수 있다` | **Forbidden (`CFL-E202`)** | **Nondeterministic Transition:** Enabled guard permits either executing `act_1 ∧ ... ∧ act_k` or stuttering. |
| **SHOULD / RECOMMENDED** | `"SHOULD"` | `"advisory"` | `~변경하는 것을 권장한다` / `~유지하는 것을 권장한다` | **Forbidden (`CFL-E202`)** | **Advisory Policy:** Recorded for policy linters/contract telemetry; excluded from strict model-checking steps unless opted in. |

### Diagram 4: v0.1 Reusable Clause AST Primitives and Labeled Block Wrappers

```mermaid
flowchart TD
    subgraph Entrypoints["Parser Entrypoints (internal/parser)"]
        EP1["ParseIsland (Labeled Top-Level Blocks)"]
        EP2["ParseDecls / ParseAssertions / ParseRules (v0.2 Slot Entrypoints)"]
    end

    subgraph Primitives["4 Orthogonal Clause AST Primitives (internal/ast)"]
        P_DECL["1. Decl (StateDecl, FieldDecl)"]
        P_COND["2. CondExpr (만약 + Bracketed Boolean Comparison Tree)"]
        P_ASRT["3. Assertion (Optional CondExpr + prop_clause MUST / MUST_NOT)"]
        P_ACT["4. ModalActionChain (Optional CondExpr + 시스템 + 변경/유지 Chain)"]
    end

    EP1 --> P_DECL
    EP1 --> P_ASRT
    EP1 --> P_ACT
    EP2 --> P_DECL
    EP2 --> P_ASRT
    EP2 --> P_ACT
    P_COND -->|"Guards"| P_ASRT
    P_COND -->|"Guards"| P_ACT
```

### Annotated Token-Segmentation and EBNF Derivation Verification

Every statement in the canonical `spec/worker.md` contract derives uniquely (`|trees| == 1`) from `spec_island`:

```text
Block 1 (def_block -> decl_list):
  용어 정의:
  - 상태 `Status`: {`대기`, `실행중`, `중단됨`}       --> def_item -> state_def
  - 필드 `timeout`: 자연수                            --> def_item -> field_def (PRIM_TYPE = Nat)
  - 필드 `status`: `Status`                           --> def_item -> field_def (IDENT = Status)

Block 2 (init_block -> bullet_assert_list):
  초기 상태:
  -  `status`  는     `대기`  여야 한다      .        --> bullet_assertion -> prop_clause (ASSERT_COP_EQ)
  -  `timeout` 은     0       이어야 한다    .        --> bullet_assertion -> prop_clause (ASSERT_COP_EQ)

Block 3 (rule_block: 규칙 R1 -> rule_stmt):
  만약   [  `timeout`  이    30   을   초과하면  ]  ,
  ├───   ─  ─────────  ──    ──   ──   ────────  ─  ─
  KW_IF  [  IDENT      SUBJ  INT  OBJ  COND_GT   ]  COMMA
            └────────── atomic_cond ──────────┘
         └──────────── cond_guard ─────────────┘

  시스템     은     `status`  를    `중단됨`  으로  변경해야 한다   .
  ──────     ──     ────────  ──    ────────  ────  ─────────────   ─
  KW_SYSTEM  TOPIC  IDENT     OBJ   IDENT     DIR   ACT_SET_FINAL   DOT
  └─ actor_subj ─┘  └─────────────── final_action ──────────────┘

Block 4 (invariant_block: 불변식 I1 -> assertion_stmt):
  만약   [  `status`  가    `중단됨`  이면         ]  ,   `timeout`  은     30   을   초과해야 한다  .
  ├───   ─  ────────  ──    ────────  ───────────  ─  ─   ─────────  ──     ──   ──   ─────────────  ─
  KW_IF  [  IDENT     SUBJ  IDENT     COND_COP_EQ  ]  ,   IDENT      TOPIC  INT  OBJ  ASSERT_GT      .
         └────────────── cond_guard ────────────────┘     └────────────── prop_clause ─────────────┘
```

---

## 6. Per-File Checker Pipeline, Env-Parameterized Types, and Repair Loop

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/types`, `internal/checker`, `internal/diag`)

`cflko` runs a **4-pass deterministic checker** ordered strictly from surface tokens to syntax tree construction to `SymbolEnv`-injected semantic validation (`Pass 1 Lexical → Pass 2 Surface Modality/Delimiters → Pass 3 CFG Parse Uniqueness → Pass 4 SymbolEnv Type Check`). Separating `internal/types` as an environment-parameterized library allows `v0.1` to check standalone files using a flat file-level `SymbolEnv` while letting `v0.2`'s Contract Template Evaluator inject hierarchical package/slot scopes without changing a single type-checking rule.

### Diagram 5: 4-Pass Checker and `SymbolEnv`-Injected Type Checking Pipeline

```mermaid
flowchart TD
    IN["Extracted Active Islands (SectionSlug, Slot, OffsetTable, Body)"]

    subgraph SurfacePasses["Token-Level Surface Passes"]
        P1["Pass 1: Lexical, Comments, NL Collapse & Forbidden-Word Lint (CFL-E1xx)"]
        P2["Pass 2: Modality, Period, Bracket & Prohibition-Chain Lint (CFL-E2xx)"]
    end

    subgraph SyntaxSemanticPasses["CFG Syntax and Scoped Type Passes"]
        P3{"Pass 3: Block-Recovering CFG Parser (internal/parser)"}
        ENV["SymbolEnv Provider (v0.1 File Env / v0.2 Template Scoped Env)"]
        P4["Pass 4: Env-Parameterized Symbol & Type Checker (internal/types, CFL-E4xx)"]
    end

    E0["CFL-E301: CFG Syntax Error (trees == 0)"]
    E2["CFL-E302: Structural Ambiguity Error (trees >= 2 in v0.3 SPPF)"]
    OK["Validated AST (v0.1 cflko ast / Ready for v0.2 Template Eval)"]
    OUT["Aggregated Host-Coordinate CheckReport JSON / Text"]

    IN --> P1
    P1 -->|"Tokens + any CFL-E1xx"| P2
    P2 -->|"Tokens + any CFL-E2xx"| P3
    P3 -->|"trees == 0 (block skipped)"| E0
    P3 -->|"trees >= 2"| E2
    P3 -->|"trees == 1 (parsed AST)"| P4
    ENV -->|"Injected *types.SymbolEnv"| P4
    E0 --> OUT
    E2 --> OUT
    P4 -->|"Any E1xx..E4xx recorded"| OUT
    P4 -->|"Zero total errors"| OK
```

### `SymbolEnv`-Parameterized Type Checker API (`internal/types`)

```go
package types

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
)

// SymbolEnv holds scoped state-enum, field, and clause-ID bindings, optionally chained to a parent scope.
type SymbolEnv struct { /* parent *SymbolEnv, types, fields, clauseIDs */ }

func NewSymbolEnv(parent *SymbolEnv) *SymbolEnv

// RegisterDecl inserts a StateDecl or FieldDecl, reporting cross-file/intra-file collisions (CFL-E401).
func RegisterDecl(env *SymbolEnv, d ast.Decl) []diag.Diagnostic

// CheckAssertion & CheckRule validate expressions, type-directed variants, and action chains against env.
func CheckAssertion(env *SymbolEnv, a ast.Assertion) (*ast.TypedAssertion, []diag.Diagnostic)
func CheckRule(env *SymbolEnv, r ast.RuleStmt) (*ast.TypedRule, []diag.Diagnostic)
```

### Pass-by-Pass Execution Contract

1. **Pass 1 — Lexical & Forbidden-Word Lint (`CFL-E1xx`):** Strips `# ...` line comments, applies 3-condition `\n` suppression, scans backtick `IDENT` tokens, signed `INT_LIT` values, and prefix-matched unquoted Hangul stems (`시스템`, `참`, `거짓`), and runs the two-stage forbidden-word matcher (`등이`, `등을`, `외에`, `필요 시` → `CFL-E103`).
2. **Pass 2 — Restricted Modality, Period & Bracket Surface Lint (`CFL-E2xx`):** Verifies balanced `{...}` and `[...]` delimiters (`CFL-E204`), sentence-final periods (`CFL-E203`), valid RFC 2119 Korean modality endings (`CFL-E201`), forbids `MAY`/`SHOULD` inside `초기 상태` and `불변식` (`CFL-E202`), and forbids combining `변경하고`/`유지하고` chaining with `MUST_NOT` endings (`CFL-E205`).
3. **Pass 3 — Block-Recovering CFG Parser (`CFL-E3xx`):**
   - Evaluates each block or slot clause stream against the Section 5 CFG, synchronizing on the next block header on error so independent clauses still enter Pass 4.
   - **`|trees| == 0` (`CFL-E301`):** Syntax error (including missing `만약 [ ... ],` brackets or ungrouped mixed `[ A 그리고 B 또는 C ]` chains).
   - **`|trees| == 1`:** Unique surface AST forwarded to Pass 4 (and serialized directly by `cflko ast`).
   - **`|trees| >= 2` (`CFL-E302`):** Reserved for `v0.3`'s optional Earley/SPPF chart-parser disambiguator over unbracketed drafts.
4. **Pass 4 — `SymbolEnv` Symbol Resolution & Type Check (`CFL-E4xx`):**
   - **Scoped Symbol Registration (`CFL-E401`):** Enforces uniqueness of type names, field names, and `CLAUSE_ID`s across the active `SymbolEnv` (populating `Diagnostic.Related` when a collision spans two files in `v0.2`), uniqueness of variant names within each `상태` declaration, and disjointness between variant names and declared `필드`/`상태` names. **Distinct `상태` types MAY share common variant names** (e.g., `` `대기` `` in both `TaskStatus` and `PaymentStatus`).
   - **Field Resolution (`CFL-E402`) and Precedence-Ordered Variant Resolution (`CFL-E404` → `CFL-E403`):** Every LHS subject and action target MUST resolve to a declared `필드` (`CFL-E402`). When a `필드` has `상태` type `T`, Pass 4 checks declared `필드` names in `SymbolEnv` first: if a right-hand `IDENT` names a `필드` of a different type (e.g., `` `status`가 `timeout`이면 ``), it emits type mismatch `CFL-E404`; only when the right-hand `IDENT` is not a declared `필드` does it check `T`'s variants (emitting `CFL-E403` if absent).
   - **Operator & Domain Type Checking (`CFL-E404`):** Numeric comparators (`초과`, `이상`, `이하`, `미만`) require compatible `Nat` or `Int` operands, and negative `INT_LIT` values (`< 0`) are rejected for `Nat`.
   - **Atomic Multi-Action Disjointness (`CFL-E405`):** Each target `필드` MAY appear at most once in a single `규칙`'s `action_chain`.

### Normative `CFL-E*` / `CFL-W*` Diagnostic Code Catalog

| Code | Pass / Milestone | Default Severity | Summary & Trigger Condition |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | Extract (`v0.1`) | `error` | Unclosed ```` ```cflko ```` fenced code block reaching `EOF` in host document. |
| `CFL-E002` | Extract (`v0.1`) | `error` | Empty active `cflko` island (`0` non-comment tokens), or `0` active islands for `cflko ast` / `ir` / `emit`. |
| `CFL-W002` | Extract (`v0.1`) | `warning` | Host Markdown file contains `0` active `cflko` islands during `cflko check` (exit `0` unless `--strict-warnings`). |
| `CFL-E003` | Extract (`v0.1`) | `error` | Invalid UTF-8 byte sequence or disallowed ASCII control character inside island. |
| `CFL-E004` | Extract (`v0.1`) | `error` | Unknown ```` ```cflko ```` fence info-string attribute (only `ignore` and `slot=<name>` are permitted). |
| `CFL-E101` | Pass 1 (`v0.1`) | `error` | Unterminated backtick identifier or string literal before end of line. |
| `CFL-E102` | Pass 1 (`v0.1`) | `error` | Empty backtick identifier (```` `` ````). |
| `CFL-E103` | Pass 1 (`v0.1`) | `error` | Forbidden vague, discretionary, or open-ended qualifier detected (`적절히`, `빠르게`, `등이`, `필요 시`, etc.). |
| `CFL-E104` | Pass 1 (`v0.1`) | `error` | Unrecognized token, non-canonical synonym (`설정`, `같으면`, `동일해야`), or bare unquoted identifier. |
| `CFL-E201` | Pass 2 (`v0.1`) | `error` | Statement ends with a non-RFC-2119 verb phrase (e.g., plain declarative `변경한다`). |
| `CFL-E202` | Pass 2 (`v0.1`) | `error` | Assertion (`초기 상태` / `불변식`) uses permissive/advisory modality (`~할 수 있다` or `~하는 것을 권장한다`). |
| `CFL-E203` | Pass 2 (`v0.1`) | `error` | Missing sentence-final period (`.`) terminating an assertion or `규칙` statement. |
| `CFL-E204` | Pass 2 (`v0.1`) | `error` | Unbalanced `{` / `}` or `[` / `]` delimiter inside an island. |
| `CFL-E205` | Pass 2 (`v0.1`) | `error` | Multi-action chaining (`변경하고` / `유지하고`) combined with prohibitive `MUST_NOT` ending (`~하지 않아야 한다`). |
| `CFL-E301` | Pass 3 (`v0.1`) | `error` | Syntax error (`0` valid CFG derivations), including missing `만약 [ ... ],` or ungrouped mixed `그리고`/`또는`. |
| `CFL-E302` | Pass 3 (`v0.3`) | `error` | Structural ambiguity error (`>= 2` CFG parse trees in generalized SPPF mode); populates `candidates`. |
| `CFL-E401` | Pass 4 (`v0.1`) | `error` | Duplicate type, field, or `CLAUSE_ID` (across file or `v0.2` package); duplicate variant; or variant/field collision. |
| `CFL-E402` | Pass 4 (`v0.1`) | `error` | Reference to an undeclared `필드` or `상태` type in the active `SymbolEnv`. |
| `CFL-E403` | Pass 4 (`v0.1`) | `error` | Undeclared enum variant for the target/subject field's declared `상태` type. |
| `CFL-E404` | Pass 4 (`v0.1`) | `error` | Type mismatch (e.g., numeric comparator on `Status` enum, mismatched field types, or negative `INT_LIT` on `Nat`). |
| `CFL-E405` | Pass 4 (`v0.1`) | `error` | Duplicate target `필드` modified or kept more than once in a single `규칙` atomic action chain. |
| `CFL-E501` | Package (`v0.2`) | `error` | Invalid package manifest/frontmatter, unknown template ID, or cyclic cross-package `imports` dependency. |
| `CFL-E502` | Template (`v0.2`) | `error` | Missing required template slot across unified `ContractPackage`, or disallowed AST clause/modality in slot. |
| `CFL-E503` | Template (`v0.2`) | `error` | Template completeness violation (e.g., uninitialized or conflicting duplicate `필드` constraint in `초기 상태`). |
| `CFL-E504` | Eval (`v0.2`) | `error` | Base-case or rule consistency failure (`초기 상태` violates an `불변식`, or contradictory `MUST` rules share an identical guard). |
| `CFL-E601` | Emitter (`v0.4`) | `error` | Target formal verification emitter lacks a language capability required by the `SpecIR` contract. |

### Structured Diagnostic Envelope Schema

`cflko check --format json` and `cflko eval --format json` ALWAYS emit a `CheckReport` JSON envelope (including an optional `related` span array for `v0.2` multi-file collision reporting):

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
    Candidates []string        `json:"candidates,omitempty"` // Populated by CFL-E301 / CFL-E302
    Related    []RelatedSpan   `json:"related,omitempty"`    // Cross-file collision provenance (v0.2+)
}

type CheckReport struct {
    Valid       bool         `json:"valid"`
    Diagnostics []Diagnostic `json:"diagnostics"`
}
```

Example JSON payload emitted when an LLM draft mistakenly writes `만약 [`timeout`이 30을 초과하면], 시스템은 빠르게 `status`를 `중단됨`으로 변경한다.` on line 16 of `spec/worker.md`:

```json
{
  "valid": false,
  "diagnostics": [
    {
      "file": "spec/worker.md",
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 16, "column": 32, "offset": 388 },
        "end": { "line": 16, "column": 35, "offset": 397 }
      },
      "rule_code": "CFL-E103",
      "severity": "error",
      "clause_id": "R1",
      "message": "Forbidden vague qualifier '빠르게' is not deterministically verifiable.",
      "hint": "Remove '빠르게' or express a concrete numeric bound on a declared field inside 만약 [ ... ],."
    },
    {
      "file": "spec/worker.md",
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 16, "column": 54, "offset": 428 },
        "end": { "line": 16, "column": 58, "offset": 440 }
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
    A->>C: "Stage 2: Validate draft Markdown file or ContractPackage"
    loop "Until valid == true"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "Patch exact host SourceSpan guided by rule_code and hint"
        A->>C: "Re-run deterministic validation"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "Stage 3: Present verified Korean cflko contract and glossary diff"
    alt "Human rejects clause R1 or I1"
        H-->>A: "Feedback on rejected clause ID"
        A->>C: "Revise contract and re-enter verification loop"
    else "Human approves contract"
        H->>IR: "Stage 4: Lower evaluated ContractPackage to JSON Spec IR"
        IR-->>H: "Deterministic Spec IR v0.1.0 artifact"
    end
```

---

## 7. Multi-Document Contract Packages and Template Evaluation

> **Specification Tier:** Architectural Blueprint for `v0.2` (`internal/pkg`, `internal/template`, `internal/eval`) — Prerequisite to `v0.3` Spec IR

In production systems, specifications rarely live in a single flat Markdown file: large state machines are sharded across multiple topical documents (`00-model.md`, `01-checkout.md`, `02-refund.md`, `99-invariants.md`), while shared domain vocabularies live in standalone glossary files (`common/glossary.md`) containing zero transitions. Furthermore, lowering loose `cflko` islands directly to formal verification IR without first enforcing macro-level **contract completeness** (such as total field initialization) produces under-constrained models whose inductive proofs fail at step 0.

`v0.2` solves both problems by separating **per-file AST parsing (`v0.1`)** from **package-level Contract Template Evaluation (`v0.2`)**, modeled after Go packages and CUE unification.

### Diagram 7: Multi-Document `ContractPackage` Unification and Template Evaluation (`v0.2`)

```mermaid
flowchart TD
    subgraph SharedPkg["Shared Glossary Package (template: glossary/v1)"]
        G1["common/glossary.md (Exported 상태 & 필드 ASTs)"]
    end

    subgraph ShardedPkg["Sharded Service ContractPackage (template: state-machine/v1)"]
        F1["00-model.md (용어 정의 & 초기 상태 AST)"]
        F2["01-checkout.md (결제 규칙 R1..R4 AST)"]
        F3["02-refund.md (환불 규칙 R5..R7 AST)"]
        F4["99-invariants.md (전역 불변식 I1..I3 AST)"]
    end

    UNI["Deterministic Slot Unifier (Lexicographical Path Order)"]
    EVAL["Contract Template Evaluator (internal/template + internal/eval)"]
    BND["Evaluated ContractInstance (Ready for v0.3 Spec IR Lowering)"]
    DIAG["Cross-File Diagnostics (CFL-E401..E504 with RelatedSpan)"]

    G1 -->|"Acyclic imports DAG (root SymbolEnv)"| EVAL
    F1 --> UNI
    F2 --> UNI
    F3 --> UNI
    F4 --> UNI
    UNI -->|"Unified Slot Tree (definitions, init, rules, invariants)"| EVAL
    EVAL -->|"Missing slot, uninitialized field, or Init violates Inv"| DIAG
    EVAL -->|"All template & base-case constraints satisfied"| BND
```

### Intra-Contract Sharding vs. Cross-Contract `imports`

1. **Logical `ContractPackage` (`1..N` Sharded Documents = One Contract Instance):**
   - A `ContractPackage` groups `1..N` Markdown documents belonging to the same contract—discovered either from a directory (`cflko eval ./specs/order/` with optional `contract.yaml` or YAML Frontmatter `contract: order`, `template: state-machine/v1`) or from a single standalone `.md` file (`N = 1`, defaulting to `contract: "main"`, `template: "state-machine/v1"`).
   - Each participating `.md` file is parsed independently by `v0.1` (`extract` → `lexer` → `parser`), preserving its own `SourceSpan.File` on every AST node.
   - **Deterministic Slot Unification:** Participating files are sorted lexicographically by normalized relative path. Blocks (or fence `slot=<name>` islands) merge into the target template's named slots:
     - *Set-union slots* (`definitions`, `rules`, `invariants`): Concatenate declarations in sorted file order. Any duplicate type name, field name, or `CLAUSE_ID` across two files fails with `CFL-E401`, attaching the first file's location in `Diagnostic.Related`.
     - *Total-constraint slots* (`init`): Merge across all shards first, then verify global completeness (`CFL-E503`) across the unified package's declared `필드` set—so `01-checkout.md` need not repeat `초기 상태` already supplied in `00-model.md`.
2. **Cross-Contract Composition (`imports` + `glossary/v1` Template):**
   - Documents defining shared domain types (`common/glossary.md`) declare `template: glossary/v1`, which validates `definitions` (`상태` / `필드` schemas) without requiring `init` or `rules`.
   - Downstream `ContractPackage`s declare `imports` resolved over an acyclic package DAG (`CFL-E501` on cycles, cached by `SHA-256` digest), populating a parent `*types.SymbolEnv` before evaluating package-local slots.

### Built-In Contract Templates and Evaluation Rules

To prevent an `N templates × M backends` combinatorial explosion, `cflko` ships curated, formally grounded built-in templates whose slots map directly to mathematical verification roles:

| Template ID | Milestone | Permitted / Required Slots | Scoped Evaluation & Completeness Guarantees |
| :--- | :--- | :--- | :--- |
| `state-machine/v1` | **v0.2** (Default) | **Required:** `definitions` (`>= 1` `필드`), `init` (complete under strict eval), `rules` or `invariants` (`>= 1` clause) | 1. Scopes package `definitions` (+ imported glossaries) into `SymbolEnv`.<br/>2. **Completeness (`CFL-E503`):** Every declared `필드` MUST be constrained in `init` without contradictory duplicate equality assignments.<br/>3. **Base-Case & Conflict Eval (`CFL-E504`):** Concrete initial states are evaluated in Go (`internal/eval`) against all `invariants` (`Init ⊨ Inv`), and `MUST` rules with structurally identical guards and conflicting updates to the same `필드` are rejected. |
| `glossary/v1` | **v0.2** | **Required:** `definitions` (`>= 1` `상태` or `필드`)<br/>**Forbidden:** `init`, `rules`, `invariants` (`CFL-E502`) | Validates shared domain vocabulary packages intended to be imported by one or more downstream contracts. |
| `func-contract/v1` | **Future (`v0.3+`)** | `inputs` (`Decl`), `outputs` (`Decl`), `preconditions` (`Assertion`), `postconditions` (`Assertion`) | Demonstrates template-driven hierarchical `SymbolEnv`: `preconditions` bind only `inputs` (referencing `outputs` emits `CFL-E402`), whereas `postconditions` bind `inputs ∪ outputs`. |

### Core `ContractPackage` and `TemplateEvaluator` Go Interfaces (`v0.2`)

```go
package template

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/types"
)

type ContractPackage struct {
    Name        string         // Logical contract/module identifier (default "main")
    TemplateID  string         // Built-in template ID (default "state-machine/v1")
    Imports     []string       // Imported glossary/package paths
    SourceFiles []string       // Lexicographically sorted participating host .md paths
    Files       []*ast.FileAST // Per-file parsed Clause/Block ASTs from v0.1
}

type EvaluatedContract struct {
    Package  *ContractPackage
    RootEnv  *types.SymbolEnv
    Types    []*ast.StateDecl
    Fields   []*ast.FieldDecl
    Init     []*ast.TypedAssertion
    Rules    []*ast.TypedRule
    Invs     []*ast.TypedAssertion
}

type Evaluator interface {
    Evaluate(pkg *ContractPackage, imports map[string]*EvaluatedContract) (*EvaluatedContract, []diag.Diagnostic)
}
```

---

## 8. Typed Spec IR Schema and Lowering

> **Specification Tier:** Architectural & Schema Blueprint for `v0.3` (`internal/ir`, `"schema_version": "0.1.0"`)

Once `v0.2`'s `TemplateEvaluator` produces a zero-error `*template.EvaluatedContract`, `v0.3`'s `internal/ir` lowers it deterministically into a backend-neutral JSON **Spec IR** (`"schema_version": "0.1.0"`). Because lowering consumes `EvaluatedContract` rather than raw single-file islands, `SpecIR` records both `"template"` and `"source_files"` (`string[]`), while every entity's `SourceSpan.File` points back to the exact participating `.md` shard.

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
        +string section_slug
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
        +string section_slug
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

1. **Primitive Type Normalization:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"` (`"kind": "primitive"`); user `상태` types lower to `"kind": "named"`.
2. **Predicate & Polarity Lowering (`Expr`):**
   - `초과하면` / `초과해야 한다` → `binary` `">"`
   - `이상이면` / `이상이어야 한다` → `binary` `">="`
   - `이하이면` / `이하여야 한다` / `이하이어야 한다` → `binary` `"<="`
   - `미만이면` / `미만이어야 한다` → `binary` `"<"`
   - `이면` / `면` / `이어야 한다` / `여야 한다` → `binary` `"=="`
   - `이 아니면` / `가 아니면` / `이 아니어야 한다` / `가 아니어야 한다` → `binary` `"!="`
   - Negative numeric assertions (`초과하지 않아야 한다`, `이상이 아니어야 한다`, `이하가 아니어야 한다`, `미만이 아니어야 한다`) lower to `"kind": "unary", "op": "not"` wrapping the corresponding positive `binary` comparison (`">"`, `">="`, `"<="`, `"<"`).
   - Boolean connectives: `그리고` → `binary` `"and"`, `또는` → `binary` `"or"`.
   - Scalar literals lower with dedicated typed fields: `int_lit` (`int_val`), `bool_lit` (`bool_val`: `참` → `true`, `거짓` → `false`), `str_lit` (`str_val`), `enum_lit` (`type_name`, `variant`), `field_ref` (`name`, `resolved_type`).
   - **No Double Negation on Invariants:** Because `InvariantDecl.consequent` already encodes the complete assertion polarity (`"!="` or `unary` `"not"`), downstream verifiers and code generators MUST evaluate `antecedent => consequent` directly and MUST NOT apply an additional logical negation when `InvariantDecl.modality == "MUST_NOT"` (preserved solely as surface-modality provenance).
3. **Rule Kind & Action Union Lowering:**
   - `RuleDecl.rule_kind` derives deterministically from `modality`: `"MUST"` and `"MAY"` → `"transition"`, `"MUST_NOT"` → `"prohibition"` (always `len(actions) == 1` per `CFL-E205`, forbidding transitions matching `actions[0]`), `"SHOULD"` → `"advisory"`.
   - `변경하고` / `변경...` lowers to `Action{"kind": "set", "target_field": ..., "value": ...}`; `유지하고` / `유지...` lowers to `Action{"kind": "keep", "target_field": ...}` (omitting `value`).
4. **Language Capabilities Derivation (`required_capabilities`):** Computed strictly from semantic features exercised by the evaluated contract (`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`), sorted lexicographically.
5. **Deterministic Multi-File & Non-Null Array Serialization:** `source_files` lists participating host files in lexicographical order, declarations follow unified file-then-line declaration order, UTF-8 Hangul remains unescaped (`SetEscapeHTML(false)`), and every top-level `SpecIR` slice (`source_files`, `required_capabilities`, `types`, `fields`, `init`, `rules`, `invariants`) serializes as `[]`—never `null`—when empty.

### Complete Lowered JSON Spec IR Example (`N = 1` Default Package `spec/worker.md`)

Evaluating `spec/worker.md` (Section 3) as a single-file `state-machine/v1` `ContractPackage` and lowering to JSON Spec IR produces:

```json
{
  "schema_version": "0.1.0",
  "template": "state-machine/v1",
  "module": "main",
  "source_files": [
    "spec/worker.md"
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
            "file": "spec/worker.md",
            "start": { "line": 7, "column": 17, "offset": 140 },
            "end": { "line": 7, "column": 21, "offset": 148 }
          }
        },
        {
          "name": "실행중",
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 7, "column": 23, "offset": 150 },
            "end": { "line": 7, "column": 28, "offset": 161 }
          }
        },
        {
          "name": "중단됨",
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 7, "column": 30, "offset": 163 },
            "end": { "line": 7, "column": 35, "offset": 174 }
          }
        }
      ],
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 7, "column": 1, "offset": 120 },
        "end": { "line": 7, "column": 36, "offset": 175 }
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
        "file": "spec/worker.md",
        "start": { "line": 8, "column": 1, "offset": 176 },
        "end": { "line": 8, "column": 20, "offset": 205 }
      }
    },
    {
      "name": "status",
      "type_ref": {
        "kind": "named",
        "name": "Status"
      },
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 9, "column": 1, "offset": 206 },
        "end": { "line": 9, "column": 24, "offset": 233 }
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
          "file": "spec/worker.md",
          "start": { "line": 12, "column": 3, "offset": 252 },
          "end": { "line": 12, "column": 11, "offset": 260 }
        }
      },
      "right": {
        "kind": "enum_lit",
        "type_name": "Status",
        "variant": "대기",
        "span": {
          "file": "spec/worker.md",
          "start": { "line": 12, "column": 13, "offset": 264 },
          "end": { "line": 12, "column": 17, "offset": 272 }
        }
      },
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 12, "column": 3, "offset": 252 },
        "end": { "line": 12, "column": 22, "offset": 285 }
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
          "file": "spec/worker.md",
          "start": { "line": 13, "column": 3, "offset": 289 },
          "end": { "line": 13, "column": 12, "offset": 298 }
        }
      },
      "right": {
        "kind": "int_lit",
        "int_val": 0,
        "span": {
          "file": "spec/worker.md",
          "start": { "line": 13, "column": 14, "offset": 302 },
          "end": { "line": 13, "column": 15, "offset": 303 }
        }
      },
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 13, "column": 3, "offset": 289 },
        "end": { "line": 13, "column": 21, "offset": 319 }
      }
    }
  ],
  "rules": [
    {
      "id": "R1",
      "section_slug": "worker-timeout-specification",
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
            "file": "spec/worker.md",
            "start": { "line": 16, "column": 5, "offset": 341 },
            "end": { "line": 16, "column": 14, "offset": 350 }
          }
        },
        "right": {
          "kind": "int_lit",
          "int_val": 30,
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 16, "column": 16, "offset": 354 },
            "end": { "line": 16, "column": 18, "offset": 356 }
          }
        },
        "span": {
          "file": "spec/worker.md",
          "start": { "line": 16, "column": 5, "offset": 341 },
          "end": { "line": 16, "column": 24, "offset": 372 }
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
              "file": "spec/worker.md",
              "start": { "line": 16, "column": 42, "offset": 400 },
              "end": { "line": 16, "column": 47, "offset": 411 }
            }
          },
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 16, "column": 32, "offset": 388 },
            "end": { "line": 16, "column": 57, "offset": 437 }
          }
        }
      ],
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 15, "column": 1, "offset": 322 },
        "end": { "line": 16, "column": 58, "offset": 438 }
      }
    }
  ],
  "invariants": [
    {
      "id": "I1",
      "section_slug": "worker-timeout-specification",
      "modality": "MUST",
      "antecedent": {
        "kind": "binary",
        "op": "==",
        "left": {
          "kind": "field_ref",
          "name": "status",
          "resolved_type": "Status",
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 19, "column": 5, "offset": 462 },
            "end": { "line": 19, "column": 13, "offset": 470 }
          }
        },
        "right": {
          "kind": "enum_lit",
          "type_name": "Status",
          "variant": "중단됨",
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 19, "column": 15, "offset": 474 },
            "end": { "line": 19, "column": 20, "offset": 485 }
          }
        },
        "span": {
          "file": "spec/worker.md",
          "start": { "line": 19, "column": 5, "offset": 462 },
          "end": { "line": 19, "column": 22, "offset": 491 }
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
            "file": "spec/worker.md",
            "start": { "line": 19, "column": 25, "offset": 494 },
            "end": { "line": 19, "column": 34, "offset": 503 }
          }
        },
        "right": {
          "kind": "int_lit",
          "int_val": 30,
          "span": {
            "file": "spec/worker.md",
            "start": { "line": 19, "column": 36, "offset": 507 },
            "end": { "line": 19, "column": 38, "offset": 509 }
          }
        },
        "span": {
          "file": "spec/worker.md",
          "start": { "line": 19, "column": 25, "offset": 494 },
          "end": { "line": 19, "column": 47, "offset": 532 }
        }
      },
      "span": {
        "file": "spec/worker.md",
        "start": { "line": 18, "column": 1, "offset": 440 },
        "end": { "line": 19, "column": 48, "offset": 533 }
      }
    }
  ]
}
```

---

## 9. Go Package Layout, CLI Specification, and Parse-Forest Extension

> **Specification Tier:** Normative `v0.1` Go Layout & CLI Blueprint + `v0.2`–`v0.4` Package Seams

The Go implementation targets Go `1.24+` with **zero runtime third-party dependencies** in the `v0.1` core AST pipeline (`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `types` → `checker`), keeping builds hermetic, fast, and trivially embeddable in CI and agent sandboxes.

### Target Repository and Go Package Layout

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI entrypoint, subcommand routing, exit-code dispatch
├── internal/
│   ├── span/                # [v0.1] Position, SourceSpan, per-line OffsetTable coordinate math
│   ├── diag/                # [v0.1] Diagnostic, RelatedSpan, CheckReport, CFL-E*/W* formatters
│   ├── extract/             # [v0.1] Island (SectionSlug, Slot, Ignore), FenceExtractor
│   ├── token/               # [v0.1] Token Kind enum, canonical predicate tables, forbidden lexicon
│   ├── lexer/               # [v0.1] UTF-8 scanner, # comments, 3-rule NL collapse, suffix splitter
│   ├── ast/                 # [v0.1] Reusable Clause AST nodes (Decl, CondExpr, Assertion, RuleStmt)
│   ├── parser/              # [v0.1] Dual-entrypoint CFG parser; [v0.3] SPPF ParseForest chart parser
│   ├── types/               # [v0.1] SymbolEnv-parameterized symbol & expression/action type checker
│   ├── checker/             # [v0.1] Single-file 4-pass orchestrator wrapping extract..types
│   ├── pkg/                 # [v0.2] Multi-file ContractPackage loader, frontmatter/manifest, imports DAG
│   ├── template/            # [v0.2] Contract Template schemas (state-machine/v1, glossary/v1) & unifier
│   ├── eval/                # [v0.2] Concrete Go AST evaluator (Init satisfies Inv & rule conflict checks)
│   ├── ir/                  # [v0.3] EvaluatedContract -> SpecIR v0.1.0 lowering & deterministic JSON
│   └── emit/                # [v0.4] Language Capability negotiator & formal backend Emitters
├── docs/
│   ├── design.md            # Unified English architectural and technical specification
│   └── design.ko.md         # Korean translation of the architectural and technical specification
├── testdata/
│   ├── valid/               # Golden single-file AST (v0.1) & multi-file package (v0.2) fixtures
│   └── invalid/             # Golden CFL-E0xx..E5xx diagnostic test fixtures
├── go.mod
├── README.md
└── README.ko.md
```

**Package Dependency Acyclicity Rule:** Dependencies flow strictly downward:
`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `types` → `checker` → `pkg` → `template` → `eval` → `ir` → `emit` → `cmd/cflko`. Lower packages MUST NEVER import higher packages.

### `cflko` CLI Command Surface Across Milestones

| Subcommand | Milestone | Synopsis & Key Flags | Primary Consumers |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | Runs Passes 1–4 over `.md` files (with default file-level `SymbolEnv` in `v0.1`, upgrading automatically to `ContractPackage` directory awareness in `v0.2`).<br/>Flags: `--format text\|json` (default `text`), `--strict-warnings`, `--max-errors <n>` | LLM self-repair loop (`--format json`), CI PR gates, human authors |
| `cflko ast [flags] <path>` | **v0.1** | Runs `extract` + Passes 1–3 (and optional `--typed` Pass 4) on `<path>` and dumps the deterministic Clause/Block AST as JSON.<br/>Flags: `-o, --output <file>`, `--typed` | Parser verification, AST golden tests, template tooling |
| `cflko extract [flags] <path>` | **v0.1** | Dumps extracted `Island` metadata (`SectionSlug`, `Slot`, `Ignore`, `OffsetTable`) as JSON for debugging container spans. | Extractor debugging, editor integration tests |
| `cflko version` | **v0.1** | Prints `cflko` binary version and supported grammar / schema versions. | Tooling & CI environment checks |
| `cflko eval [flags] <file-or-dir>` | **v0.2** | Loads a `1..N` file `ContractPackage` (+ `imports`), evaluates conformance & completeness against the target Contract Template, and runs base-case `Init ⊨ Inv` checks.<br/>Flags: `--template <id>`, `--format text\|json` | Multi-file contract verification, Stage 3 sign-off gate |
| `cflko ir [flags] <file-or-dir>` | **v0.3** | Runs full `cflko eval` pipeline; on `0` errors, writes canonical JSON **Spec IR (`0.1.0`)**.<br/>Flags: `-o, --output <file>` (default `stdout`), `--compact` | Downstream verification tools, v0.4 emitters |
| `cflko emit --target <backend> [flags] <file-or-dir>` | **v0.4** | Lowers evaluated `ContractPackage` to `SpecIR`, negotiates backend language capabilities, and invokes `Emitter` (`lean4`, `quint`, `contracts`).<br/>Flags: `--target <name>`, `-o, --out-dir <dir>`, `--allow-advisory` | Formal verification and contract test pipelines |

### Standard Stream and Deterministic Exit-Code Contract

- When `--format json` is passed to `cflko check` or `cflko eval`, `stdout` ALWAYS receives a valid `CheckReport` JSON object `{"valid": bool, "diagnostics": [...]}` even when specification errors occur.
- Process exit codes remain stable across milestones:

| Exit Code | Meaning | Trigger Conditions |
| :--- | :--- | :--- |
| `0` | **Success** | All active `cflko` islands and template checks passed (`0` errors; 0-island prose files allowed in `cflko check` with `CFL-W002` unless `--strict-warnings`). |
| `1` | **Specification or Template Error** | One or more `CFL-E0xx` through `CFL-E5xx` errors occurred (or `CFL-W*` warnings under `--strict-warnings`). |
| `2` | **CLI Usage or Host I/O Error** | Invalid CLI flags, unreadable/missing file path, or directory traversal failure before extraction. |
| `3` | **Backend Capability Mismatch (`v0.4`)** | `SpecIR` is valid, but the requested `--target` emitter lacks one or more `required_capabilities` (`CFL-E601`). |

### Orthogonal Ergonomic Extension: SPPF Ambiguity Repair (`v0.3`)

Because `v0.1` already guarantees a unique AST via explicit `[ ... ]` grouping (`CFL-E301`), upgrading `internal/parser` to an Earley/SPPF chart parser over unbracketed drafts (`ParseForest.Cardinality() >= 2` → `CFL-E302` with bracketed `Diagnostic.Candidates`, e.g., `(A ∧ B) ∨ C` vs. `A ∧ (B ∨ C)`) is completely orthogonal to `ContractPackage` evaluation and `SpecIR` lowering.

---

## 10. Formal Verification Emitters and Capability Negotiation

> **Specification Tier:** Architectural Extension Contract (`v0.4`, `internal/emit`)

Different formal verification and testing backends target distinct verification roles—**Lean 4** generates inductive types, state structures, `Init` predicates, and deductive preservation proof obligations (`Init s → Inv s` and `Inv s ∧ Step s s' → Inv s'`); **Quint** explores finite-state transition systems (`action init`, `action step`, state/action invariants); and **contract test emitters** synthesize runtime assertions and property-based transition checks.

To prevent silently dropping specification semantics that a target backend cannot faithfully model, `v0.4` separates **Backend Target Role** (`--target lean4 | quint | contracts`) from **SpecIR Language Capability Negotiation** (`spec.RequiredCapabilities ⊆ emitter.Capabilities()`).

### Normative `Emitter` and Language `Capability` Go Interfaces

```go
package emit

import (
    "context"

    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/ir"
)

// Capability names a language/model semantic feature exercised by an evaluated SpecIR contract.
type Capability string

const (
    CapStateEnums      Capability = "state_enums"      // 상태 finite enum types and variants
    CapNumericCmp      Capability = "numeric_cmp"      // Nat / Int relational bounds (>, >=, <, <=)
    CapStateMachine    Capability = "state_machine"    // 초기 상태 + 규칙 transitions/prohibitions (MUST / MUST_NOT)
    CapInvariants      Capability = "invariants"       // 불변식 universal state properties
    CapModalMay        Capability = "modal_may"        // Nondeterministic permissive transitions (할 수 있다)
    CapModalShould     Capability = "modal_should"     // Advisory policy rules (하는 것을 권장한다)
    CapUnboundedString Capability = "unbounded_string" // 문자열 (String) fields requiring infinite-domain handling
)

// Artifact represents a generated formal model or test source file.
type Artifact struct {
    RelPath string // Relative path under --out-dir (e.g., "WorkerTimeout.lean")
    Content []byte // Deterministic UTF-8 generated source stamped with multi-file SHA-256 drift digest
}

// Emitter translates a validated SpecIR contract into target-specific verification artifacts.
type Emitter interface {
    Name() string
    Capabilities() []Capability
    Emit(ctx context.Context, spec *ir.SpecIR) ([]Artifact, []diag.Diagnostic)
}
```

### Capability Negotiation Matrix

Before invoking `Emitter.Emit`, the `Negotiate` gate computes `missing = spec.RequiredCapabilities \ emitter.Capabilities()`. If `len(missing) > 0`, compilation aborts with **exit code `3`** and emits `CFL-E601` pointing to the exact originating file `SourceSpan` (`FieldDecl`, `RuleDecl`, or `InvariantDecl`) requiring an unsupported capability:

| Language Capability | Triggering `cflko` Construct | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` `{ ... }` enum declaration | Supported (`inductive`) | Supported (sum / variant type) | Supported (typed enum constants) |
| `numeric_cmp` | `자연수` / `정수` fields & comparisons | Supported (`Nat` / `Int` predicates) | Supported (`int` + `Nat >= 0` guard) | Supported (numeric assertions) |
| `state_machine` | `초기 상태`, `규칙` (`transition` & `prohibition`) | Supported (`Init`, `Step`, `ActionInv` + theorem skeletons) | Supported (`action init`, `action step`, transition guards) | Supported (state-transition runner & prohibition checks) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | Supported (`def Inv : State → Prop` + preservation obligations) | Supported (`val inv : bool` state invariant) | Supported (post-transition assertion hook) |
| `modal_may` | `규칙` ending in `~할 수 있다` (`MAY`) | Supported (relational `Step` disjunction) | Supported (`any` nondeterministic choice) | Supported (permissive post-state validator) |
| `modal_should` | `규칙` ending in `~하는 것을 권장한다` (`SHOULD`) | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | Supported (non-fatal telemetry / warning hook) |
| `unbounded_string` | `문자열` (`String`) field declaration | Supported (`String`) | **Rejected (`CFL-E601`)** *(unless finite domain bound configured)* | Supported (arbitrary `string` values) |
