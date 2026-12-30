# cflko Architecture and Language Design

> 🌐 **English** | [한국어](design.ko.md)

> **Document Status:** Pre-Implementation Architectural & Normative v0.1 Specification  
> **Target Module:** `github.com/routis819/cflko` (Go)  
> **Milestone Scope:** Normative `v0.1` Unbound Surface AST Core + Architectural Blueprints for `v0.2` Form Binding & Multi-Document Contract Templates, `v0.3` Spec IR (`0.1.0`), and `v0.4` Formal Emitters

**cflko** is a Context-Free Language (CFL) subset, template-neutral Surface AST parser, and contract template evaluation toolchain for Korean technical specifications. Much as Lisp/Scheme separate the syntactic reader from special-form expansion—or as Elixir and Rhombus parse block/call structures into an **Unbound Surface AST** before binding `def` or domain forms—`cflko` parses Korean technical sentences into a deterministic **Unbound Surface AST** (`v0.1`), binds domain forms (`용어 정의`, `초기 상태`, `규칙`, `불변식`), types, and multi-document slots inside the **Contract Template Evaluator** (`v0.2`), lowers evaluated contracts into a canonical **Spec IR** (`v0.3`), and emits formal verification models or contract tests (`v0.4`).

This document serves two distinct engineering roles:

1. **Normative v0.1 Implementation Blueprints (Sections 3–6, 9):** Defines exact host-to-island `SourceSpan` coordinate math, fence attributes (`ignore`, `slot`), UTF-8 lexical tokenization with backtick operand isolation, closed regular `하다`/copula inflectional suffix splitting over open `ast.Symbol` stems, formal template-neutral EBNF grammar (`BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`), deterministic JSON output schemas (`extract`, `ast`, `check`), and the `v0.1` 3-pass surface checker (`CFL-E0xx..E3xx`).
2. **Architectural Extension Contracts (Sections 1–2, 7–8, 10):** Establishes the 4-stage human-in-the-loop trust model, `v0.2` Contract Template special-form/verb-valency binding, `SymbolEnv` type checking (`CFL-E4xx`), and multi-document `ContractPackage` evaluation (`state-machine/v1`, `glossary/v1`, `CFL-E5xx`), `v0.3` monomorphized JSON **Spec IR (`0.1.0`)** and orthogonal SPPF ambiguity repair, and `v0.4` capability-negotiated formal emitters with implicit frame conditions and `--check` drift verification.

---

## Table of Contents

1. [Workflow and Trust Model](#1-workflow-and-trust-model)
2. [Layered System Architecture](#2-layered-system-architecture)
3. [Container Extraction and SourceSpan Mapping](#3-container-extraction-and-sourcespan-mapping)
4. [Lexical Model and Forbidden-Word Catalog](#4-lexical-model-and-forbidden-word-catalog)
5. [Formal v0.1 Unbound Surface Grammar and Korean Modality](#5-formal-v01-unbound-surface-grammar-and-korean-modality)
6. [Surface Checker Pipeline, Diagnostics, and Repair Loop](#6-surface-checker-pipeline-diagnostics-and-repair-loop)
7. [Multi-Document Contract Packages, Form Binding, and Template Evaluation](#7-multi-document-contract-packages-form-binding-and-template-evaluation)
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
        S2Draft["Stage 2a: LLM Drafts cflko Islands Across 1..N Docs"]
        S2Check{"Stage 2b: v0.1 Surface AST Check & v0.2 Template Form Eval"}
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
| **2. Formalize** | LLM Agent + `cflko check` / `cflko eval` | Natural Korean agreement | Verified ```` ```cflko ```` blocks in `1..N` Markdown files | **Machine-Verified Syntax, Forms & Completeness:** Drafts iterate until `cflko check --format json` (`v0.1` syntax) and `cflko eval --format json` (`v0.2` template/types) return `valid: true`. |
| **3. Review & Approve** | Human Reviewer | Verified Korean `cflko` contract + glossary diff | Signed-off contract package or clause rejection (`R1`, `I1`) | **Semantic Authority Gate:** Humans audit readable Korean clauses whose Surface AST and template form bindings are mathematically fixed. |
| **4. Verify & Build** | `cflko ir` (`v0.3`) + Emitters (`v0.4`) | Approved `ContractPackage` | JSON **Spec IR** (`0.1.0`) and formal models | **Deterministic Lowering:** Identical package bytes always produce byte-identical Spec IR and fail loudly on unsupported backend capabilities. |

### Core Trust Invariants

1. **Prose Isolation & Explicit Slot Binding:** Surrounding Markdown narrative helps humans understand motivation, and `# ...` comments or ```` ```cflko ignore ```` counterexample blocks aid documentation, but only active ```` ```cflko ```` blocks and explicit Contract Template bindings enter the Surface AST, evaluator, and Spec IR.
2. **Zero Silent Coercion:** The compiler never guesses missing subjects, operator precedence across mixed `그리고`/`또는` clauses, unknown template form names, uninitialized state fields, or undeclared state variants. Every violation produces an explicit `CFL-E*` diagnostic mapped to exact host file coordinates.
3. **Open Domain Forms Over a Closed Grammatical Spine:** `cflko` fixes Korean's logical delimiters, particles, and RFC 2119 modal suffixes once in `v0.1`, while delegating domain block names, declaration kinds, primitive types, and verb vocabularies to explicit `v0.2` Contract Templates.

---

## 2. Layered System Architecture

If `v0.1` hardcoded domain keywords such as `용어 정의`, `초기 상태`, `규칙`, `불변식`, `상태`, `필드`, or `변경` directly into its lexer and CFG, adding a new Contract Template (for example, an API pre/postcondition template with `사전 조건:`, `사후 조건:`, `- 입력`, and `~반환해야 한다`) would require modifying the core Korean lexer and parser every time.

`cflko` enforces the Open-Closed Principle across five decoupled layers: **Layer 2 (`v0.1`)** parses Korean clauses into a **template-neutral Unbound Surface AST** where form tags, type names, role subjects, and verb stems are unreserved `ast.Symbol` identifiers; **Layer 3 (`v0.2`)** unifies `1..N` documents into a `ContractPackage` and evaluates those symbols against a **Contract Template's form, valency, `SymbolEnv` type, and completeness rules**.

### Diagram 2: v0.1–v0.4 5-Layer System Architecture

```mermaid
flowchart TD
    subgraph Layer1["Layer 1: Host Container Extractors (v0.1)"]
        FE["FenceExtractor (Markdown cflko Fences, ignore/slot Attrs, SectionSlug)"]
        OE["OrgExtractor (Future Host Container Adapter)"]
    end

    subgraph Layer2["Layer 2: Template-Neutral Unbound Surface AST Core (v0.1)"]
        LEX["Pass 1: UTF-8 Lexer, Inflectional Suffix Splitter & Forbidden-Word Lint"]
        MODL["Pass 2: RFC 2119 Modality, Declarative Catch & Delimiter Lint"]
        PAR["Pass 3: Template-Neutral CFG Parser (Block, Decl, SOV Clause, CondExpr)"]
        UAST["Unbound Surface AST Over ast.Symbol (cflko ast)"]
    end

    subgraph Layer3["Layer 3: ContractPackage, Form Binder & Template Evaluator (v0.2)"]
        PKG["ContractPackage Loader & Unifier (1..N Shards + glossary Imports DAG)"]
        FORM["Template Form & Verb-Valency Binder (state-machine/v1, glossary/v1)"]
        TYP["SymbolEnv Type Checker & Concrete Base-Case Evaluator (Init satisfies Inv)"]
    end

    subgraph Layer4["Layer 4: Canonical Intermediate Representation (v0.3)"]
        IR["Typed Spec IR (JSON v0.1.0, Monomorphized Types, source_files[])"]
    end

    subgraph Layer5["Layer 5: Capability-Negotiated Backends (v0.4)"]
        NEG["Capability Negotiator & SHA-256 Drift Verifier (--check)"]
        LEAN["LeanEmitter (inductive, Init, Step + Frame Cond, Theorems)"]
        QUINT["QuintEmitter (action init/step + Frame Cond, Invariants)"]
        TEST["ContractTestEmitter (Property and Runtime Checks)"]
    end

    FE --> LEX
    OE --> LEX
    LEX --> MODL
    MODL --> PAR
    PAR --> UAST
    UAST --> PKG
    PKG --> FORM
    FORM --> TYP
    TYP --> IR
    IR --> NEG
    NEG --> LEAN
    NEG --> QUINT
    NEG --> TEST
```

### Architectural Separation Principles

- **Unbound Surface AST vs. Special-Form Binding (Layer 2 → Layer 3 Boundary):** We use the compiler term **Unbound Surface AST** (analogous to Elixir's Quoted AST or Rhombus's Shrubbery rather than Lisp's homoiconic `datum`). At Layer 2, `"용어 정의"`, `"초기 상태"`, `"규칙"`, `"불변식"`, `"상태"`, `"필드"`, `"자연수"`, `"시스템"`, `"변경"`, `"유지"`, `"초과"`, and `"이상"` are plain `ast.Symbol` values occupying structurally delimited positions. Layer 3 binds them against the active Contract Template's vocabulary and builds the `SymbolEnv`.
- **Why Operands Keep Backticks while Structural Tags Do Not:** In operand positions, unquoted Korean nouns create genuine morphological ambiguity before copula suffixes—for example, standard Korean **`길이면`** splits both as **`길` ("path", consonant-final) + `이면`** and as **`길이` ("length", vowel-final) + `면`**. Wrapping domain operands in backticks (`` `길`이면 `` vs. `` `길이`면 ``) eliminates operand boundary ambiguity completely, whereas block headers (`... :`), declaration tags (`- <tag> `name`:`), and regular `하다`-verb stems (`<stem> + 해야 한다`) are delimited by punctuation or closed inflectional endings with zero ambiguity.
- **Physical File vs. Logical `ContractPackage` Decoupling (Layer 3):** Surface AST parsing runs statelessly per `.md` file (`v0.1`), while Template Evaluation runs over a `ContractPackage` unifying `1..N` sharded `.md` files (`v0.2`).

### Milestone Capability Progression (`v0.1`–`v0.4`)

| Milestone | Primary Engineering Goal | Core Packages Delivered | CLI Surface Added |
| :--- | :--- | :--- | :--- |
| **v0.1** | **Unbound Surface AST Core & Surface Linter:** Extract ```` ```cflko ```` blocks, split regular `하다`/copula suffixes, flag forbidden words & non-modal endings (`CFL-E0xx..E3xx`), and emit Unbound Surface AST & JSON diagnostics. | `span`, `diag`, `extract`, `token`, `lexer`, `ast`, `parser`, `checker` | `cflko check`, `cflko ast`, `cflko extract`, `cflko version` |
| **v0.2** | **Form Binding, `SymbolEnv` Type Checker & Multi-Doc Contract Templates:** Unify `1..N` package shards, resolve `glossary/v1` `imports`, bind `state-machine/v1` forms/verbs, run `SymbolEnv` type checks (`CFL-E4xx`), and verify total `init` & `Init ⊨ Inv` (`CFL-E5xx`). | `types`, `pkg`, `template`, `eval` | `cflko eval` (and package-aware `cflko check`) |
| **v0.3** | **Typed Spec IR & Orthogonal SPPF Disambiguation:** Lower evaluated contracts (inlining imported `glossary/v1` types) into canonical JSON **Spec IR (`0.1.0`)**; optionally add SPPF chart ambiguity repair (`CFL-E302`). | `ir` (+ optional SPPF `ParseForest` in `parser`) | `cflko ir` |
| **v0.4** | **Formal Emitters, Frame Conditions & Drift Check:** Negotiate capabilities (`CFL-E601`), enforce implicit frame preservation (`s'.f = s.f`), verify `SHA-256` drift (`--check`), and emit Lean 4 / Quint / contract tests. | `emit` (`lean4`, `quint`, `contracts`) | `cflko emit` |

---

## 3. Container Extraction and SourceSpan Mapping

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/span`, `internal/extract`)

Every diagnostic (`CFL-E*`, `CFL-W*`), Surface AST node, and downstream `SpecIR` node MUST report positions in its **originating host file's coordinate space**.

### Normative Coordinate and Island Data Structures

Positions use 1-based line numbers, 1-based Unicode code point (UTF-8 rune) columns, and 0-based UTF-8 byte offsets, following half-open `[Start, End)` span semantics:

```go
package span

type Position struct {
    Line   int `json:"line"`   // 1-based line number in host file (>= 1)
    Column int `json:"column"` // 1-based UTF-8 rune index on Line (>= 1)
    Offset int `json:"offset"` // 0-based UTF-8 byte offset in host file (>= 0)
}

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

type Island struct {
    Index         int             `json:"index"`           // 0-based ordinal of this cflko block within File
    SectionSlug   string          `json:"section_slug"`    // Unicode-preserving slug of nearest ATX heading (or "default")
    Slot          string          `json:"slot,omitempty"`  // Optional fence slot=<name> attribute for v0.2 templates
    Ignore        bool            `json:"ignore"`          // True when opening fence carries "ignore" attribute
    FenceIndent   int             `json:"fence_indent"`    // CommonMark opening fence indentation (0..3 spaces)
    LineHostBytes []int           `json:"line_host_bytes"` // Host byte offset where island line i begins
    ColStripped   []int           `json:"col_stripped"`    // Leading spaces (0..FenceIndent) stripped on line i
    Span          span.SourceSpan `json:"span"`            // Host span covering Body [first body byte, closing fence byte)
    Body          string          `json:"body"`            // Extracted UTF-8 payload normalized to '\n' line endings
}

// ExtractReport is the deterministic JSON schema emitted by `cflko extract <path>`.
type ExtractReport struct {
    File    string   `json:"file"`
    Islands []Island `json:"islands"` // Always non-null ([] when empty)
}

type Extractor interface {
    Extract(filename string, src []byte) ([]Island, []diag.Diagnostic)
}
```

### `FenceExtractor` State Machine Rules (v0.1)

1. **Opening Fence Recognition, CommonMark §4.5 Guard & Info-String Attributes:**
   - While in `Prose` state, a candidate opening fence line begins with `0..3` ASCII spaces followed by `fenceLen >= 3` identical fence characters (`fenceChar` ∈ {`` ` ``, `~`}) and an optional info string.
   - **CommonMark §4.5 Constraint:** When `fenceChar` is `` ` ``, the info string MUST NOT contain any `` ` `` character (preventing prose lines starting with ```` ```cflko``` ```` inline code spans from opening fences).
   - Let whitespace-delimited tokens of the trimmed info string be `[lang, attr_1, ..., attr_m]`:
     - If `lang == "cflko"`, parse optional attributes (`ignore` sets `Island.Ignore = true`; `slot=<name>` with non-empty `[A-Za-z0-9_-]+` sets `Island.Slot`; any other attribute emits `CFL-E004`), enter `CaptureCflko`, record `FenceIndent` (`0..3`), and set `SectionSlug` from the most recent ATX heading (`# ...`).
     - Otherwise (including empty info strings or ```` ````markdown ```` wrappers), enter `SkipForeignFence` so inner ```` ```cflko ```` examples of shorter fence length (`< fenceLen`) are skipped as literal text.
2. **Unicode-Preserving `SectionSlug` Normalization:**
   - Trim leading/trailing `#`, lowercase ASCII uppercase letters, retain all Unicode letters and digits (`unicode.IsLetter(r) || unicode.IsNumber(r)`, e.g., `## 상태 모델 및 계약` → `"상태-모델-및-계약"`), collapse whitespace/hyphen runs to a single `-`, strip other punctuation, and fall back to `"default"` if empty.
3. **Body Capture, Closing Fence & Zero-Island Semantics:**
   - Strip up to `FenceIndent` leading spaces (`ColStripped[i]`), normalize `\r\n` to `\n`, and record post-indent byte offsets in `LineHostBytes[i]`.
   - Close `CaptureCflko` on `^[ ]{0,3}<fenceChar>{fenceLen,}[ \t]*$`; reaching `EOF` unclosed emits `CFL-E001`.
   - Any active (`Ignore == false`) island containing zero non-comment tokens emits `CFL-E002`.
   - When a host file contains **zero** active `cflko` islands, `cflko check` emits warning `CFL-W002` (exit `0` unless `--strict-warnings`), whereas single-file `cflko ast`, `cflko eval`, `cflko ir`, and `cflko emit` emit error `CFL-E002` (exit `1`).

### Diagram 3: `FenceExtractor` Pipeline and `SourceSpan` Host-Coordinate Translation

```mermaid
flowchart LR
    subgraph HostLayer["Host Document Space (Markdown)"]
        MD["Host File (spec/worker.md)"]
        FSM["FenceExtractor FSM (Prose / SkipForeign / CaptureCflko)"]
    end

    subgraph IslandLayer["Island-Local Compiler Space"]
        ISL["Active Island (Body, SectionSlug, Slot, OffsetTable)"]
        CORE["Suffix-Splitting Lexer and Unbound Surface Parser"]
    end

    subgraph OutputLayer["Host-Mapped Compiler Outputs"]
        MAP["SpanMapper.ToHost (Line, Rune Column, UTF-8 Byte)"]
        OUT["Diagnostics, Unbound Surface AST, and Spec IR Spans"]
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

Given an island-local coordinate `(relLine, relCol, lineLocalByteDelta)` (`relLine >= 1`, `relCol >= 1` in UTF-8 runes, `lineLocalByteDelta >= 0` in UTF-8 bytes from start of `relLine`):

```text
hostLine   = island.Span.Start.Line + (relLine - 1)
hostColumn = island.ColStripped[relLine - 1] + relCol
hostOffset = island.LineHostBytes[relLine - 1] + lineLocalByteDelta
```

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

1. **Enum variant `` `대기` `` (`relLine = 2`, host `L07`, `LineHostBytes[1] = 120`):** Prefix `"- 상태 `Status`: {"` (`16` runes, `20` bytes) → `Start = {Line: 7, Column: 17, Offset: 140}`, `End = {Line: 7, Column: 21, Offset: 148}`.
2. **Token `` `timeout` `` in `규칙 R1` (`relLine = 11`, host `L16`, `LineHostBytes[10] = 333`):** Prefix `"만약 ["` (`4` runes, `8` bytes) → `Start = {Line: 16, Column: 5, Offset: 341}`, `End = {Line: 16, Column: 14, Offset: 350}`.
3. **Token `` `중단됨` `` in `규칙 R1` (`relLine = 11`, host `L16`, `LineHostBytes[10] = 333`):** Prefix `"만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 "` (`41` runes, `67` bytes) → `Start = {Line: 16, Column: 42, Offset: 400}`, `End = {Line: 16, Column: 47, Offset: 411}`.

---

## 4. Lexical Model and Forbidden-Word Catalog

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/token`, `internal/lexer`)

`cflko` achieves morphology-analyzer-free Korean tokenization **without hardcoding domain template keywords** by relying on a key property of Korean grammar: unlike native Korean adjectives (`같다`, `다르다`, `크다`), **Sino-Korean/nominal `하다` verbs (`<Stem> + 하-`) and `이다/아니다` copulas exhibit zero stem irregularity**. Splitting a closed table of inflectional/modal suffixes yields clean open `SYMBOL` stems (`변경`, `유지`, `초과`, `반환`, `거부`, `이상`, `이하`, `미만`) deterministically.

### Core Lexical Scanning Rules

1. **Backtick Operand Identifier Isolation (`IDENT`):** Domain type names, field names, and enum variant operands MUST be enclosed in single-line ASCII backticks (`` `Status` ``, `` `timeout` ``, `` `중단됨` ``). Unterminated backticks emit `CFL-E101`; empty ```` `` ```` tokens emit `CFL-E102`.
2. **Line Comments (`# ...`) and 3-Condition Newline (`NL`) Collapsing:**
   - Outside backticks and string literals, `#` starts a comment to end-of-line (discarded before `\n`).
   - `\n` emits `NL` **except** when suppressed under any of three conditions:
     1. Current `{...}` or `[...]` nesting depth is `> 0`,
     2. Immediately preceding non-comment token is `COMMA` (`,`) or `V_CONT` (`<Stem>하고`), or
     3. No prior token has been emitted in the island yet, or the most recently emitted token is already `NL` (collapsing leading/consecutive blank lines and standalone `#` comment lines).
3. **Signed Integer Literals vs. List Bullets:**
   - `DASH` (`-`) is emitted when `-` is NOT immediately followed by `[0-9]`; `INT_LIT` matches `-?[0-9]+`.
4. **Closed Inflectional & Modal Suffix Splitting (Solving `CFL-E104` vs. `CFL-E201`):**
   - **Attached Postpositions & Copulas (Immediately Following `IDENT`, `INT_LIT`, `BOOL_LIT`, or `STR_LIT`):** Matched longest-first:
     - Negative copula modals/conditionals: `이 아니어야 한다` | `가 아니어야 한다` (`COP_MOD_NEG`, `MUST_NOT`), `이 아니면` | `가 아니면` (`COP_COND_NEG`), `이 아니다` | `가 아니다` (`COP_DECL` → triggers Pass 2 `CFL-E201`).
     - Positive copula modals/conditionals: `이어야 한다` | `여야 한다` (`COP_MOD_POS`, `MUST`), `일 수 있다` (`COP_MOD_MAY`, `MAY`), `이면` | `면` (`COP_COND_POS`), `이다` (`COP_DECL` → triggers Pass 2 `CFL-E201`).
     - Grammatical-role particles: `으로` | `로` (`PART_DIR`), `이` | `가` (`PART_SUBJ`), `은` | `는` (`PART_TOPIC`), `을` | `를` (`PART_OBJ`), `와` | `과` (`PART_COM`).
   - **Standalone Inflected Predicate Phrases (Non-Empty Hangul `<Stem>` + Closed Suffix):** Matched longest-first before falling back to plain `SYMBOL`:
     - Verbal modal endings: `<Stem>해야 한다` (`V_MOD_MUST`), `<Stem>하지 않아야 한다` (`V_MOD_MUST_NOT`), `<Stem>할 수 있다` (`V_MOD_MAY`), `<Stem>하는 것을 권장한다` (`V_MOD_SHOULD`), and **non-modal declarative catch** `<Stem>한다` (`V_DECL`, carrying `Stem` so Pass 2 deterministically reports `CFL-E201` on `변경한다`, `반환한다`, etc. instead of Pass 1 `CFL-E104`!).
     - Verbal continuation & conditional endings: `<Stem>하고` (`V_CONT`), `<Stem>하면` (`V_COND`).
     - Nominal-copula relation phrases (non-empty `<Stem>` such as `이상`, `이하`, `미만`): `<Stem>이 아니어야 한다` | `<Stem>가 아니어야 한다` (`NOM_MOD_NEG`), `<Stem>이어야 한다` | `<Stem>여야 한다` (`NOM_MOD_POS`), `<Stem>이면` (`NOM_COND`).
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
| **Nominal-Copula Inflections** | `NOM_COND`, `NOM_MOD_POS`, `NOM_MOD_NEG` | `<Stem>이면`, `<Stem>(이어야\|여야) 한다`, `<Stem>(이\|가) 아니어야 한다` | Carries extracted relation `Stem` (`이상`, `이하`, `미만`, ...) |
| **Attached Copulas** | `COP_COND_POS`, `COP_COND_NEG`, `COP_MOD_POS`, `COP_MOD_NEG`, `COP_MOD_MAY`, `COP_DECL` | `이면`\|`면`, `(이\|가) 아니면`, `(이어야\|여야) 한다`, `(이\|가) 아니어야 한다`, `일 수 있다`, `이다`\|`(이\|가) 아니다` | Copula endings attached directly to preceding `value_expr` |
| **Punctuation** | `COLON`, `DASH`, `LBRACE`, `RBRACE`, `LBRACK`, `RBRACK`, `COMMA`, `DOT`, `NL` | `:`, `-`, `{`, `}`, `[`, `]`, `,`, `.`, `\n` | Structural block, set, guard, and statement delimiters |

### Forbidden-Word Scanning Priority and Catalog (`CFL-E103`)

Pass 1 scans non-comment text outside backticks and string literals in two ordered stages before `SYMBOL` or inflectional suffix matching:

1. **Multi-Word Phrase Prefix Match (Longest-First):** Matches `포함하되 이에 국한되지 않고`, `가능한 한`, `필요에 따라`, `상황에 따라`, `일정 시간`, `필요 시`, `잠시 후` at word boundaries.
2. **Whitespace-Word (`어절`) Particle-Stripped Stem Match:** Strips optional trailing particles (`은`/`는`, `이`/`가`, `을`/`를`, `으로`/`로`, `와`/`과`, `에`, `에서`, `의`, `도`, `만`) and checks the stem against single-word forbidden qualifiers (`적절히`, `적절하게`, `빠르게`, `신속히`, `충분히`, `안전하게`, `정상적으로`, `가급적`, `예외적으로`, `곧`, `즉시`, `나중에`, `주기적으로`, `등`, `기타`, `외`, `따위`, `약`, `대략`, `거의`, `대부분`, `수십`, `수백`), emitting `CFL-E103`.

---

## 5. Formal v0.1 Unbound Surface Grammar and Korean Modality

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/ast`, `internal/parser`)

Because block tags, declaration tags, type names, role subjects, and verb/relation stems are all represented as `SYMBOL`-carrying tokens, the entire `v0.1` language collapses into **one compact, template-neutral Context-Free Grammar** that parses labeled blocks (`용어 정의:`, `규칙 R1:`) and headerless template-slot items (`- 필드 ...`, `- `status`는 ...`) through a single `ParseIsland` entrypoint.

### Formal v0.1 Unbound Surface EBNF Grammar

```ebnf
(* Unified island entrypoint: accepts labeled blocks and/or direct slot items *)
spec_island      = { NL } , island_item , { { NL } , island_item } , { NL } ;
island_item      = block_node | body_item ;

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
                 | value_expr  , ( NOM_MOD_POS | NOM_MOD_NEG )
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
                 | value_expr  , NOM_COND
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
    ISL["IslandAST (index, section_slug, slot, items[])"]
    BLK["BlockNode (tag: Symbol, id: optional, items[])"]
    DCL["DeclNode (tag: Symbol, name: Ident, spec: SetSpec | TypeSym | Lit)"]
    CLS["ClauseNode (bullet: bool, guard: optional CondExpr, subject, predicates[], modality)"]
    CND["CondExpr (And | Or | AtomicCond over VerbStem / RelStem / Copula)"]

    ISL --> BLK
    ISL --> DCL
    ISL --> CLS
    BLK --> DCL
    BLK --> CLS
    CND -->|"Optional 만약 [...] guard"| CLS
```

### Normative `cflko ast` JSON Output Schema (`v0.1`)

`cflko ast <path>` serializes `*ast.FileAST` deterministically using the following Go/JSON structure (guaranteeing non-null `[]` arrays):

```go
package ast

import "github.com/routis819/cflko/internal/span"

type FileAST struct {
    SchemaVersion string      `json:"schema_version"` // "0.1.0"
    File          string      `json:"file"`
    Islands       []IslandAST `json:"islands"`
}

type IslandAST struct {
    Index       int          `json:"index"`
    SectionSlug string       `json:"section_slug"`
    Slot        string       `json:"slot,omitempty"`
    Items       []ItemNode   `json:"items"` // BlockNode | DeclNode | ClauseNode (tagged by "kind")
    Span        span.SourceSpan `json:"span"`
}
```

Each `ItemNode` carries `"kind": "block" | "decl" | "clause"`, preserving unquoted form names as raw strings (`"tag": "용어 정의"`, `"tag": "상태"`, `"stem": "변경"`, `"stem": "초과"`).

---

## 6. Surface Checker Pipeline, Diagnostics, and Repair Loop

> **Specification Tier:** Normative `v0.1` Surface Pipeline (`Passes 1–3`) + `v0.2`–`v0.4` Unified Diagnostic Catalog

In `v0.1`, `cflko check` runs **Passes 1–3** (container extraction, lexical/forbidden-word/suffix scanning, RFC 2119 modality & declarative catch linting, and Unbound Surface CFG parsing). Once `v0.2` adds `internal/types` and `internal/template`, `cflko eval` (and full `cflko check`) runs **Pass 4** (Form Binding, `SymbolEnv` type checking, completeness, and base-case evaluation) seamlessly using the same `CheckReport` JSON envelope.

### Diagram 5: `v0.1` Surface AST Passes (1–3) Feeding `v0.2` Form & Type Evaluation (Pass 4)

```mermaid
flowchart TD
    IN["Extracted Active Islands (SectionSlug, Slot, OffsetTable, Body)"]

    subgraph V01Surface["v0.1 Template-Neutral Surface Checker (Passes 1-3)"]
        P1["Pass 1: Lexer, # Comments, NL Collapse, Suffix Split & Forbidden Words (E1xx)"]
        P2["Pass 2: Modality, V_DECL/COP_DECL Catch, Period, Brackets & E205 Chain Lint (E2xx)"]
        P3{"Pass 3: Block-Recovering Unbound Surface CFG Parser (E3xx)"}
    end

    subgraph V02Eval["v0.2 Contract Template & SymbolEnv Evaluator (Pass 4)"]
        P4["Pass 4: Form/Valency Binding, SymbolEnv Types (E4xx) & Completeness/Eval (E5xx)"]
    end

    UAST["Unbound Surface AST (cflko ast)"]
    OUT["Aggregated Host-Coordinate CheckReport JSON / Text"]

    IN --> P1
    P1 -->|"Tokens + any CFL-E1xx"| P2
    P2 -->|"Tokens + any CFL-E2xx"| P3
    P3 -->|"trees == 0 or >= 2"| OUT
    P3 -->|"trees == 1"| UAST
    UAST --> P4
    P4 --> OUT
```

### Normative `CFL-E*` / `CFL-W*` Diagnostic Code Catalog

| Code | Stage / Milestone | Severity | Summary & Trigger Condition |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | Extract (`v0.1`) | `error` | Unclosed ```` ```cflko ```` fenced code block reaching `EOF` in host document. |
| `CFL-E002` | Extract (`v0.1`) | `error` | Empty active `cflko` island (`0` non-comment tokens), or `0` active islands for `ast` / `eval` / `ir` / `emit`. |
| `CFL-W002` | Extract (`v0.1`) | `warning` | Host Markdown file contains `0` active `cflko` islands during `cflko check` (exit `0` unless `--strict-warnings`). |
| `CFL-E003` | Extract (`v0.1`) | `error` | Invalid UTF-8 byte sequence or disallowed ASCII control character inside island. |
| `CFL-E004` | Extract (`v0.1`) | `error` | Unknown ```` ```cflko ```` fence attribute (only `ignore` and `slot=<name>` are permitted). |
| `CFL-E101` | Pass 1 (`v0.1`) | `error` | Unterminated backtick identifier or string literal before end of line. |
| `CFL-E102` | Pass 1 (`v0.1`) | `error` | Empty backtick identifier (```` `` ````). |
| `CFL-E103` | Pass 1 (`v0.1`) | `error` | Forbidden vague, discretionary, or open-ended qualifier detected (`적절히`, `빠르게`, `등이`, `필요 시`, etc.). |
| `CFL-E104` | Pass 1 (`v0.1`) | `error` | Unrecognized token character or malformed numeric/punctuation sequence. |
| `CFL-E201` | Pass 2 (`v0.1`) | `error` | Clause ends with non-modal declarative token (`V_DECL` `<Stem>한다` or `COP_DECL` `~이다`/`~아니다`). |
| `CFL-E202` | Pass 4 (`v0.2`) | `error` | Template assertion form (`초기 상태` / `불변식`) uses permissive/advisory modality (`MAY` or `SHOULD`). |
| `CFL-E203` | Pass 2 (`v0.1`) | `error` | Missing sentence-final period (`.`) terminating a clause statement. |
| `CFL-E204` | Pass 2 (`v0.1`) | `error` | Unbalanced `{` / `}` or `[` / `]` delimiter inside an island. |
| `CFL-E205` | Pass 2 (`v0.1`) | `error` | Multi-predicate chaining (`~하고`) combined with prohibitive `MUST_NOT` ending (`~하지 않아야 한다`). |
| `CFL-E301` | Pass 3 (`v0.1`) | `error` | Unbound Surface CFG syntax error (`0` derivations), including unquoted operands, missing `만약 [...]`, or ungrouped mixed `그리고`/`또는`. |
| `CFL-E302` | Pass 3 (`v0.3-ext`) | `error` | Structural ambiguity (`>= 2` parse trees in generalized SPPF draft mode); populates `candidates`. |
| `CFL-E401` | Pass 4 (`v0.2`) | `error` | Duplicate type, field, or `CLAUSE_ID` (with `related` span on cross-file collisions); duplicate variant; or variant/field collision. |
| `CFL-E402` | Pass 4 (`v0.2`) | `error` | Undeclared `필드`, `상태` type, primitive type symbol, or role subject in the active `SymbolEnv`. |
| `CFL-E403` | Pass 4 (`v0.2`) | `error` | Undeclared enum variant for the target/subject field's declared `상태` type. |
| `CFL-E404` | Pass 4 (`v0.2`) | `error` | Type or verb-valency mismatch (e.g., numeric relation on enum, field type mismatch, negative `Int` on `Nat`, or missing `으로/로` argument on `변경`). |
| `CFL-E405` | Pass 4 (`v0.2`) | `error` | Duplicate target `필드` modified or kept more than once in a single atomic rule predicate chain. |
| `CFL-E501` | Package (`v0.2`) | `error` | Invalid `contract.yaml` / frontmatter metadata, unknown template ID, or cyclic cross-package `imports`. |
| `CFL-E502` | Template (`v0.2`) | `error` | Unknown block/declaration form tag (`용어정의` typo), unbound verb stem (`설정`), missing `CLAUSE_ID`, or missing required template slot. |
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

Example JSON payload emitted when an LLM draft mistakenly writes `만약 [`timeout`이 30을 초과하면], 시스템은 빠르게 `status`를 `중단됨`으로 변경한다.` on line 16 of `spec/worker.md` (`변경한다` is lexed as `V_DECL{Stem: "변경"}` in Pass 1 and reported as `CFL-E201` in Pass 2):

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

## 7. Multi-Document Contract Packages, Form Binding, and Template Evaluation

> **Specification Tier:** Architectural Blueprint for `v0.2` (`internal/types`, `internal/pkg`, `internal/template`, `internal/eval`)

`v0.2` turns Unbound Surface ASTs from `1..N` Markdown documents into a fully type-checked, completeness-verified **`EvaluatedContract`**. This is the exact stage where `ast.Symbol` identifiers (`"용어 정의"`, `"초기 상태"`, `"규칙"`, `"불변식"`, `"상태"`, `"필드"`, `"자연수"`, `"시스템"`, `"변경"`, `"유지"`, `"초과"`, `"이상"`) acquire reserved form semantics under a **Contract Template**.

### Diagram 7: Multi-Document `ContractPackage` Unification and Form Evaluation (`v0.2`)

```mermaid
flowchart TD
    subgraph SharedPkg["Shared Glossary Package (template: glossary/v1)"]
        G1["common/glossary.md (Unbound Surface AST)"]
    end

    subgraph ShardedPkg["Sharded Service ContractPackage (template: state-machine/v1)"]
        F1["00-model.md (Surface AST: 용어 정의 & 초기 상태)"]
        F2["01-checkout.md (Surface AST: 규칙 R1..R4)"]
        F3["02-refund.md (Surface AST: 규칙 R5..R7)"]
        F4["99-invariants.md (Surface AST: 불변식 I1..I3)"]
    end

    UNI["Package Loader & Lexicographical Slot Unifier (internal/pkg)"]
    FORM["Template Form, Type & Verb-Valency Binder (internal/template + types)"]
    EVAL["Completeness & Concrete Base-Case Evaluator (internal/eval)"]
    BND["EvaluatedContract (Ready for v0.3 Spec IR Lowering)"]

    G1 -->|"Acyclic imports DAG"| FORM
    F1 --> UNI
    F2 --> UNI
    F3 --> UNI
    F4 --> UNI
    UNI --> FORM
    FORM --> EVAL
    EVAL --> BND
```

### Package Discovery, Zero-Dependency Metadata Subset, and Directory Disambiguation

1. **Distinguishing a Multi-File `ContractPackage` Directory from Plain Document Folders:**
   - A directory `<dir>` is treated as a unified multi-file `ContractPackage` **if and only if** `<dir>/contract.yaml` exists **or** at least one `.md` file in `<dir>` declares `contract: <id>` in leading YAML frontmatter (`--- ... ---`, in which case all `.md` files in `<dir>` declaring that `contract: <id>` unify into one package; mismatched `contract:` IDs in the same directory emit `CFL-E501`).
   - When `cflko check <dir>` runs on a plain directory lacking both `contract.yaml` and `contract:` frontmatter (such as `testdata/valid/` or general `docs/`), it recursively checks each `.md` file **independently** as a standalone `N = 1` unit—preventing false cross-file symbol collisions.
   - Single-file invocations (`cflko eval spec/worker.md`) wrap the file as an `N = 1` `ContractPackage` defaulting to `contract: "main"` and `template: "state-machine/v1"`.
2. **Zero-Dependency Metadata Grammar (`contract.yaml` & Frontmatter):**
   - To preserve zero third-party runtime dependencies, `internal/pkg` parses a strict, deterministic line-oriented YAML subset supporting `contract: <string>`, `template: <string>`, and `imports:` (either inline `[path1, path2]` or `- path` list items, with `#` comments). Import paths resolve relative to the importing package's directory over an acyclic DAG (`CFL-E501` on cycles, cached via `SHA-256`).

### Form Binding, Verb Valency, Completeness, and Decidable Base-Case Evaluation

Under `state-machine/v1` (and `glossary/v1`), the Template Evaluator binds `Unbound Surface AST` symbols in four deterministic steps:

1. **Special-Form & Slot Resolution (`CFL-E502`, `CFL-E202`):**
   - Recognizes block tags `"용어 정의"` (`slot=definitions`), `"초기 상태"` (`slot=init`), `"규칙"` (`slot=rules`), and `"불변식"` (`slot=invariants`). Unknown tags (e.g., typo `"용어정의"` or `"사전 조건"` in `state-machine/v1`) emit `CFL-E502` with edit-distance suggestions.
   - Headerless items inside `slot=definitions` (`DeclNode`) and `slot=init` (`Bullet: true` `ClauseNode`) bind directly to their slot, whereas `"규칙"` and `"불변식"` blocks MUST carry an explicit uppercase `CLAUSE_ID` (`R1`, `I1`) even inside `slot=rules` or `slot=invariants` (`CFL-E502`) so human Stage 3 review and `SpecIR` always have stable clause IDs.
   - Enforces slot modality restrictions: `"초기 상태"` and `"불변식"` reject `MAY`/`SHOULD` (`CFL-E202`) and `~하고` chaining (`CFL-E502`).
2. **Declaration & Base Type Binding (`CFL-E401`, `CFL-E402`):**
   - Binds declaration tags `"상태"` (requiring `SetSpec`) and `"필드"` (requiring a `TypeRef`), plus built-in primitive type symbols `"자연수"` (`Nat`), `"정수"` (`Int`), `"불리언"` (`Bool`), and `"문자열"` (`String`), registering package-wide and imported `glossary/v1` symbols into `*types.SymbolEnv`.
   - Distinct `상태` enums MAY share variant names (`` `대기` ``); right-hand `IDENT` operands check declared `필드` names in `SymbolEnv` first (`CFL-E404` on mismatched field type) before resolving against the LHS field's `상태` variants (`CFL-E403`).
3. **Predicate Vocabulary & Valency Binding (`CFL-E502`, `CFL-E404`, `CFL-E405`):**
   - In guards, `"초기 상태"`, and `"불변식"`: subject MUST resolve to a declared `필드`; allowed verbal stem is `"초과"` (valency: `Obj` only, numeric `Nat`/`Int`) and allowed nominal relation stems are `"이상"`, `"이하"`, `"미만"` (numeric `Nat`/`Int`), alongside attached copulas (`==`, `!=`).
   - In `"규칙"`: subject MUST be role symbol `"시스템"`; allowed action stems are `"변경"` (valency: `Obj` target `필드` + `Dir` new value expression of matching type) and `"유지"` (valency: `Obj` target `필드` only, zero `Dir`). Unbound verbs (such as `"설정"` or `"반환"` in `state-machine/v1`) emit `CFL-E502`, wrong particle/argument arity emits `CFL-E404`, and duplicate target `필드`s in one rule chain emit `CFL-E405`.
4. **Total Concrete Initialization (`CFL-E503`) & Decidable `Init ⊨ Inv` / Conflict Evaluation (`CFL-E504`):**
   - Across all unified shards of a `state-machine/v1` package, `초기 상태` MUST constrain **every** declared `필드` exactly once via a **concrete literal equality assertion** (positive `COP_MOD_POS` `==` against a scalar/enum literal, `CFL-E503`).
   - Because `init` defines a unique concrete initial state valuation $\sigma_0$, `internal/eval` evaluates every `불변식` over $\sigma_0$ in O(1) without an SMT solver (`Init ⊨ Inv`, emitting `CFL-E504` if any invariant evaluates to `false`), and normalizes `CondExpr` trees (flattening associative `그리고`/`또는` chains and sorting commutative children canonically) to reject `MUST` rules with equivalent guards that assign conflicting values to the same `필드` (`CFL-E504`).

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

1. **Imported `glossary/v1` Type Monomorphization:** Any `상태` enum imported from a `glossary/v1` package and referenced by the contract's `fields` is inlined into `SpecIR.types` (retaining its originating glossary file in `TypeDecl.span.file`, and including all contributing glossary and shard paths in lexicographically sorted `SpecIR.source_files[]`) so downstream verifiers consume a single self-contained IR artifact.
2. **Primitive Type & Operator Normalization:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"`; `초과` → `">"`, `이상` → `">="`, `이하` → `"<="`, `미만` → `"<"`, positive copula → `"=="`, negative copula → `"!="`, negative numeric assertions → `unary` `"not"` wrapping positive `binary` comparison, `그리고` → `"and"`, `또는` → `"or"`.
3. **No Double Negation on Invariants:** `InvariantDecl.consequent` encodes the full assertion polarity (`"!="` or `unary` `"not"`); emitters MUST evaluate `antecedent => consequent` directly without applying a second negation when `modality == "MUST_NOT"`.
4. **Rule Kind, Action Union & Language Capabilities:** `"MUST"`/`"MAY"` → `rule_kind: "transition"`, `"MUST_NOT"` → `"prohibition"` (`len(actions) == 1`), `"SHOULD"` → `"advisory"`; `"변경"` → `Action{kind: "set"}`, `"유지"` → `Action{kind: "keep"}`; `required_capabilities` sorts exercised tags (`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`), and empty top-level slices serialize as `[]` (never `null`).

### Complete Lowered JSON Spec IR Example (`spec/worker.md`)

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

The Go implementation targets Go `1.24+` with **zero runtime third-party dependencies** across `v0.1`–`v0.3`.

### Target Repository and Go Package Layout

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI entrypoint, subcommand routing, exit-code dispatch
├── internal/
│   ├── span/                # [v0.1] Position, SourceSpan, per-line OffsetTable coordinate math
│   ├── diag/                # [v0.1] Diagnostic, RelatedSpan, CheckReport, text/JSON formatters
│   ├── extract/             # [v0.1] Island (SectionSlug, Slot, Ignore), ExtractReport, FenceExtractor
│   ├── token/               # [v0.1] Template-neutral Token Kind enum, suffix tables, forbidden lexicon
│   ├── lexer/               # [v0.1] UTF-8 scanner, # comments, 3-rule NL collapse, suffix splitter
│   ├── ast/                 # [v0.1] Unbound Surface AST (FileAST, BlockNode, DeclNode, ClauseNode, Symbol)
│   ├── parser/              # [v0.1] Pass 2 surface linter & Pass 3 CFG parser; [v0.3-ext] SPPF ParseForest
│   ├── checker/             # [v0.1] Single-file Passes 1-3 surface checker orchestrator
│   ├── types/               # [v0.2] SymbolEnv-parameterized symbol & expression/clause type checker
│   ├── pkg/                 # [v0.2] ContractPackage loader (contract.yaml/frontmatter) & imports DAG
│   ├── template/            # [v0.2] Special-form/verb-valency binder & schemas (state-machine/v1, glossary/v1)
│   ├── eval/                # [v0.2] Concrete Go evaluator (Init satisfies Inv & canonical guard conflicts)
│   ├── ir/                  # [v0.3] EvaluatedContract -> monomorphized SpecIR v0.1.0 JSON lowering
│   └── emit/                # [v0.4] Capability negotiator, SHA-256 drift checker, formal Emitters
├── docs/
│   ├── design.md            # Unified English architectural and technical specification
│   └── design.ko.md         # Korean translation of the architectural and technical specification
├── testdata/
│   ├── valid/               # Golden Unbound Surface AST (v0.1) & ContractPackage (v0.2) fixtures
│   └── invalid/             # Golden CFL-E0xx..E5xx diagnostic test fixtures
├── go.mod
├── README.md
└── README.ko.md
```

**Package Dependency Acyclicity Rule:** Dependencies flow strictly downward:
`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `checker` → `types` → `pkg` → `template` → `eval` → `ir` → `emit` → `cmd/cflko`.

### `cflko` CLI Command Surface Across Milestones

| Subcommand | Milestone | Synopsis & Key Flags | Primary Consumers |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | Runs Passes 1–3 surface/syntax validation over `.md` files or directories (`v0.2` adds Pass 4 template evaluation automatically when `<path>` is a `ContractPackage` or `--template` is set).<br/>Flags: `--format text\|json`, `--strict-warnings`, `--max-errors <n>` | LLM syntax self-repair loop, CI lint gates |
| `cflko ast [flags] <path>` | **v0.1** | Extracts active islands, runs Passes 1–3, and writes deterministic `FileAST` JSON (`0.1.0`).<br/>Flags: `-o, --output <file>`, `--compact` | Surface AST golden tests, template tooling |
| `cflko extract [flags] <path>` | **v0.1** | Writes deterministic `ExtractReport` JSON (`SectionSlug`, `Slot`, `Ignore`, `OffsetTable`). | Extractor debugging, editor span tests |
| `cflko version` | **v0.1** | Prints `cflko` binary version and supported Surface AST / Spec IR schema versions. | Tooling & CI environment checks |
| `cflko eval [flags] <file-or-dir>` | **v0.2** | Loads a `1..N` file `ContractPackage` (+ `imports`), binds Contract Template forms/verbs, runs `SymbolEnv` type checking, and verifies total `init` & `Init ⊨ Inv`.<br/>Flags: `--template <id>`, `--format text\|json`, `--strict-warnings` | Stage 2/3 contract verification gate |
| `cflko ir [flags] <file-or-dir>` | **v0.3** | Runs full `cflko eval` pipeline; on `0` errors, writes monomorphized JSON **Spec IR (`0.1.0`)**.<br/>Flags: `-o, --output <file>`, `--compact` | Downstream verification tools, v0.4 emitters |
| `cflko emit --target <backend> [flags] <file-or-dir>` | **v0.4** | Lowers to `SpecIR`, negotiates capabilities, and writes backend artifacts (or verifies existing artifacts have zero drift when `--check` is set).<br/>Flags: `--target <lean4\|quint\|contracts>`, `-o, --out-dir <dir>`, `--allow-advisory`, `--check` | Formal verification and CI drift pipelines |

### Exit-Code Contract and Orthogonal SPPF Extension (`v0.3-ext`)

- Exit codes: `0` (valid, or `--check` drift-free), `1` (`CFL-E0xx..E5xx` specification/template error, strict warning, or `--check` drift mismatch), `2` (CLI usage / host I/O error), `3` (`CFL-E601` backend capability mismatch).
- **Orthogonal SPPF Disambiguation (`v0.3-ext`):** An optional generalized Earley/SPPF chart mode over a relaxed draft grammar (`relaxed_cond` allowing unbracketed mixed `그리고`/`또는` and unbracketed `만약 <cond>,`, capped at `<= 8` canonical candidates) emits `CFL-E302` without blocking `v0.3` `SpecIR` or `v0.4` emitters.

---

## 10. Formal Verification Emitters and Capability Negotiation

> **Specification Tier:** Architectural Extension Contract (`v0.4`, `internal/emit`)

### Implicit Frame Condition and Backend Semantics

1. **Implicit Frame Preservation (`s'.f = s.f`):** In `state-machine/v1`, any declared state `필드` `f` NOT updated by an `Action{kind: "set", target_field: f}` inside a transition rule's `actions[]` implicitly retains its pre-state value (`s'.f = s.f`). Explicit `유지` (`Action{kind: "keep"}`) documents deliberate frame preservation and enables pure stuttering rules while compiling to the identical frame equality `s'.f = s.f`—preventing both unassigned-variable errors in Quint (`f' = f`) and unconstrained post-state jumps in Lean 4 (`Step s s'`).
2. **Multi-File Drift Verification (`cflko emit --check`):** Every emitted artifact includes a deterministic header comment recording the `SHA-256` digest over all sorted `SpecIR.source_files[]` contents. Passing `--check` re-runs emission in memory and compares both digest headers and byte contents against `--out-dir`, exiting `1` if any shard drifted.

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
| `state_enums` | `상태` `{ ... }` enum declaration | Supported (`inductive`) | Supported (sum / variant type) | Supported (typed enum constants) |
| `numeric_cmp` | `자연수` / `정수` fields & comparisons | Supported (`Nat` / `Int` predicates) | Supported (`int` + `Nat >= 0` guard) | Supported (numeric assertions) |
| `state_machine` | `초기 상태`, `규칙` (`transition` & `prohibition`) | Supported (`Init`, `Step` + frame, `ActionInv`) | Supported (`action init`, `action step` + frame) | Supported (transition runner & prohibition checks) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | Supported (`def Inv : State → Prop` + theorems) | Supported (`val inv : bool` state invariant) | Supported (post-transition assertion hook) |
| `modal_may` | `규칙` ending in `~할 수 있다` (`MAY`) | Supported (relational `Step` disjunction) | Supported (`any` nondeterministic choice) | Supported (permissive post-state validator) |
| `modal_should` | `규칙` ending in `~하는 것을 권장한다` (`SHOULD`) | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | Supported (non-fatal telemetry / warning hook) |
| `unbounded_string` | `문자열` (`String`) field declaration | Supported (`String`) | **Rejected (`CFL-E601`)** *(unless finite bound configured)* | Supported (arbitrary `string` values) |
