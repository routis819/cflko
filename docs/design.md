# cflko Architecture and Language Design

> 🌐 **English** | [한국어](design.ko.md)

> **Document Status:** Pre-Implementation Architectural & Normative v0.1 Specification  
> **Target Module:** `github.com/routis819/cflko` (Go)  
> **Spec IR Schema Version:** `0.1.0`

**cflko** is a Context-Free Language (CFL) subset, deterministic checker, and parser for Korean technical specifications. It lets human stakeholders and LLM agents formalize natural Korean requirements into an auditable, syntactically unambiguous contract that lowers deterministically into a backend-neutral **Spec IR** for formal verification (Lean 4, Quint) and contract test generation.

This document serves two distinct engineering roles:

1. **Architectural Extension Contracts (Sections 1–2, 9–10):** Establishes the end-to-end human-in-the-loop workflow, trust boundaries, v0.1–v0.4 layered system architecture, v0.2 parse-forest ambiguity diagnostics, v0.3 multi-file module DAG and template validation seams, and v0.4 capability-negotiated formal emitters.
2. **Normative v0.1 Implementation Blueprints (Sections 3–8):** Defines exact host-to-island `SourceSpan` coordinate math, UTF-8 lexical tokenization with backtick identifiers, canonical single-surface Korean predicates and grammatical-role particles, formal EBNF grammar for the four core constructs (`용어 정의`, `초기 상태`, `규칙`, `불변식`), the 4-pass checker and `CFL-E*` diagnostic catalog, the JSON Spec IR v0.1 schema, and the Go package and CLI surface.

---

## Table of Contents

1. [Workflow and Trust Model](#1-workflow-and-trust-model)
2. [Layered System Architecture](#2-layered-system-architecture)
3. [Container Extraction and SourceSpan Mapping](#3-container-extraction-and-sourcespan-mapping)
4. [Lexical Model and Forbidden-Word Catalog](#4-lexical-model-and-forbidden-word-catalog)
5. [Formal v0.1 Grammar and Korean Modality](#5-formal-v01-grammar-and-korean-modality)
6. [Checker Pipeline, Diagnostics, and Repair Loop](#6-checker-pipeline-diagnostics-and-repair-loop)
7. [Typed Spec IR v0.1 Schema and Lowering](#7-typed-spec-ir-v01-schema-and-lowering)
8. [Go Package Layout and CLI Specification](#8-go-package-layout-and-cli-specification)
9. [Roadmap Extensions: Ambiguity and Module Contracts](#9-roadmap-extensions-ambiguity-and-module-contracts)
10. [Formal Verification Emitters and Capability Negotiation](#10-formal-verification-emitters-and-capability-negotiation)

---

## 1. Workflow and Trust Model

Natural Korean prose excels at high-bandwidth domain exploration, yet regularly omits subjects, blurs boolean attachment scope, and relies on subjective qualifiers (`적절히`, `빠르게`, `필요 시`). Direct authoring in formal languages such as Lean 4 or Quint eliminates ambiguity at the cost of excluding non-programmer domain reviewers.

`cflko` resolves this tension through a **4-stage human-in-the-loop pipeline** that separates creative LLM synthesis from deterministic compiler verification and human sign-off.

### Diagram 1: 4-Stage Human-in-the-Loop Workflow and Trust Boundaries

```mermaid
flowchart TD
    subgraph HumanZone["Human Stakeholder Trust Zone"]
        S1["Stage 1: Brainstorm (Unconstrained Natural Korean)"]
        S3{"Stage 3: Review and Approve (Auditable Korean Contract)"}
    end

    subgraph CompilerZone["LLM Agent and Deterministic Compiler Zone"]
        S2Draft["Stage 2a: LLM Synthesizes cflko Contract Islands"]
        S2Check{"Stage 2b: Deterministic cflko Checker"}
        S4IR["Stage 4a: Lower Unique AST to Typed Spec IR (JSON v0.1)"]
        S4Emit["Stage 4b: Capability-Checked Emitters (Lean 4 / Quint / Tests)"]
    end

    S1 -->|"Domain goals and edge cases"| S2Draft
    S2Draft -->|"Markdown host with cflko fences"| S2Check
    S2Check -->|"Structured JSON diagnostics (CFL-E0xx..E4xx)"| S2Draft
    S2Check -->|"Zero errors and unique parse tree"| S3
    S3 -->|"Reject specific clause ID (R1 / I1)"| S1
    S3 -->|"Approve contract and glossary"| S4IR
    S4IR -->|"Validated Spec IR v0.1"| S4Emit
```

### Stage-by-Stage Responsibilities and Trust Boundaries

| Stage | Primary Actor | Input Artifact | Output Artifact | Trust & Determinism Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **1. Brainstorm** | Human + LLM Agent | Informal prompts, issue notes, edge-case questions | Natural Korean discussion prose | **Untrusted & Ambiguous:** Free-form prose outside ```` ```cflko ```` blocks carries zero semantic authority in the compiler. |
| **2. Formalize** | LLM Agent + `cflko check` | Natural Korean agreement | Verified ```` ```cflko ```` blocks inside Markdown | **Machine-Verified Syntax & Types:** LLM drafts are untrusted until `cflko check --format json` returns exit code `0` (`valid: true`, unique AST). |
| **3. Review & Approve** | Human Reviewer | Verified Korean `cflko` contract + `용어 정의` diff | Signed-off contract or clause-level rejection (`R1`, `I1`) | **Semantic Authority Gate:** Humans audit readable Korean rules whose AST and state-machine interpretation are mathematically fixed. |
| **4. Verify & Build** | `cflko ir` + Emitters | Approved Markdown contract | JSON **Spec IR** (`v0.1.0`) and formal models (v0.4) | **Deterministic Lowering:** Identical input bytes always produce byte-identical Spec IR and fail loudly on unsupported backend capabilities. |

### Core Trust Invariants

1. **Prose Isolation:** Surrounding Markdown narrative helps humans understand motivation, and `# ...` comments inside ```` ```cflko ```` blocks allow inline authoring notes, but only non-comment tokens inside extracted ```` ```cflko ```` islands enter the parser, symbol table, and Spec IR.
2. **Zero Silent Coercion:** The compiler never guesses missing subjects, operator precedence across mixed `그리고`/`또는` clauses, or undeclared state literals. Every violation produces an explicit `CFL-E*` diagnostic mapped back to host file coordinates.
3. **Canonical Surface Minimalism:** Every semantic operator in v0.1 maps to a single canonical Korean surface pattern (with phonological particle/copula allomorphs treated equivalently), ensuring two authors—or two LLM runs—express the same logic identically.

---

## 2. Layered System Architecture

`cflko` is organized into four strictly decoupled horizontal layers so that container formats (Markdown, templates, Org-mode), language validation rules, and formal verification targets evolve independently across milestones `v0.1` through `v0.4`.

### Diagram 2: v0.1–v0.4 Layered System Architecture

```mermaid
flowchart TD
    subgraph Layer1["Layer 1: Host Container Extractors"]
        FE["FenceExtractor (v0.1 Markdown cflko Fences)"]
        TE["TemplateExtractor (v0.3 Contract Slot Schema)"]
        OE["OrgExtractor (Future Container Adapter)"]
    end

    subgraph Layer2["Layer 2: Container-Agnostic Core Frontend (Go)"]
        ISL["Normalized Island Stream (SectionSlug, SourceSpan, Body)"]
        LEX["Pass 1-2: UTF-8 Lexer, Forbidden-Word & Modality Surface Lint"]
        PAR["Pass 3: CFG Parser & Parse-Forest Uniqueness (v0.1 / v0.2)"]
        SEM["Pass 4: AST Symbol Table, Type Checker & Module DAG (v0.1 / v0.3)"]
        DIAG["Diagnostic Engine (Host SourceSpan, CFL-E Code, Repair Hint)"]
    end

    subgraph Layer3["Layer 3: Canonical Intermediate Representation"]
        AST["Type-Checked Unique AST"]
        IR["Typed Spec IR (JSON Schema v0.1.0)"]
    end

    subgraph Layer4["Layer 4: Capability-Negotiated Backends (v0.4)"]
        NEG["Capability Negotiator (Required Language Caps vs Backend)"]
        LEAN["LeanEmitter (inductive, structure, Init, Prop Theorems)"]
        QUINT["QuintEmitter (init, State Machine Actions, Invariants)"]
        TEST["ContractTestEmitter (Property and Runtime Checks)"]
    end

    FE --> ISL
    TE --> ISL
    OE --> ISL
    ISL --> LEX
    LEX -->|"CFL-E1xx / E2xx"| DIAG
    LEX -->|"Token stream"| PAR
    PAR -->|"CFL-E3xx (0 or >=2 trees)"| DIAG
    PAR -->|"Unique AST (trees == 1)"| SEM
    SEM -->|"CFL-E4xx / E5xx"| DIAG
    SEM -->|"Validated AST"| AST
    AST --> IR
    IR --> NEG
    NEG -->|"Unsupported capability (CFL-E601)"| DIAG
    NEG -->|"Lean 4 target"| LEAN
    NEG -->|"Quint target"| QUINT
    NEG -->|"Contract test target"| TEST
```

### Architectural Separation Principles

- **Container-Agnostic Core (Layer 1 → Layer 2 Boundary):** Extractors consume raw host files (`.md` in v0.1) and emit a slice of normalized `Island` values carrying an offset translation table and Unicode-preserving `SectionSlug`. Neither the lexer nor the parser imports Markdown libraries or knows how fences are delimited.
- **Morphology-Free Tokenization (Layer 2 Lexer):** Wrapping domain identifiers and enum literals in backticks (`` `timeout` ``, `` `중단됨` ``) turns identifier extraction into deterministic delimiter scanning. Trailing Korean particles (`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`) and closed predicate-modality suffixes scan deterministically without a Korean morphological analyzer (NLP POS tagger).
- **Syntax Before Semantics (Layer 2 Pipeline):** Surface lexical and ending checks run on tokens (Passes 1–2), CFG parsing builds a verified unique AST (Pass 3), and symbol/type analysis operates strictly over the typed AST (Pass 4).
- **Backend-Neutral Spec IR (Layer 3 → Layer 4 Boundary):** The frontend terminates at a versioned, strictly typed JSON **Spec IR** (`"schema_version": "0.1.0"`). Formal verification backends never re-parse Korean text; they consume `SpecIR` after explicit capability negotiation.

### Milestone Capability Progression (v0.1–v0.4)

| Milestone | Layer 1 (Containers) | Layer 2 (Frontend & Checker) | Layer 3 (Spec IR) | Layer 4 (Emitters) |
| :--- | :--- | :--- | :--- | :--- |
| **v0.1** | `FenceExtractor` for ```` ```cflko ```` blocks with CommonMark §4.5 guard, `SectionSlug`, and `SourceSpan` mapping | Backtick + canonical predicate lexer, `#` comments, 4 core constructs (`용어 정의`, `초기 상태`, `규칙`, `불변식`), 4-pass checker, `--format json` diagnostics | JSON Spec IR `v0.1.0` (`types`, `fields`, `init`, `rules` with `actions[]` & `rule_kind`, `invariants`) | None (CLI outputs validated JSON Spec IR) |
| **v0.2** | Unchanged | Generalized Earley/chart parse-forest ambiguity detector (`trees >= 2`, `CFL-E302`) over unbracketed drafts + counterfactual bracket repair candidates | Adds optional disambiguation provenance metadata | None |
| **v0.3** | `TemplateExtractor` enforcing required document sections, slot schemas, and ID patterns | Multi-file module namespaces (`imports` / `exports`), cycle-free DAG sorting (`CFL-E5xx`), SHA-256 incremental caching | Multi-module `imports`/`exports` graph in Spec IR | None |
| **v0.4** | Unchanged | Contract-to-IR drift verification checks | Frozen `v0.1.x` language capability tags | `Emitter` negotiation (`CFL-E601`) + formal backends (`LeanEmitter`, `QuintEmitter`) |

---

## 3. Container Extraction and SourceSpan Mapping

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/span`, `internal/extract`)

Because `cflko` contracts live inside human-oriented host documents, every diagnostic (`CFL-E*`, `CFL-W*`) and every lowered `SpecIR` node MUST report positions in the **host file's coordinate space** rather than relative to an extracted substring. At the same time, the core lexer and parser MUST remain completely unaware of Markdown fencing rules.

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

// SourceSpan represents a half-open range [Start, End) in a host file.
type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

`Extractor` implementations emit normalized `Island` records equipped with a per-line `OffsetTable` and a provenance-only `SectionSlug` (distinct from module symbol scope):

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

1. **Opening Fence Recognition & CommonMark §4.5 Inline-Backtick Guard:**
   - While in `Prose` state, a candidate opening fence line begins with `0..3` ASCII spaces followed by `fenceLen >= 3` identical fence characters (`fenceChar` ∈ {`` ` ``, `~`}) and an optional info string.
   - **CommonMark §4.5 Constraint:** When `fenceChar` is `` ` ``, the remainder of the line (the info string) MUST NOT contain any `` ` `` character. Consequently, prose lines beginning with inline code spans (such as ```` ```cflko``` 블록은... ````) are rejected as fences and remain ordinary prose.
   - Let `lang` be the first whitespace-delimited token of the trimmed info string:
     - If `lang == "cflko"`, the extractor enters `CaptureCflko` state, records `FenceIndent` (`0..3`), and sets `SectionSlug` from the most recent ATX heading (`# ...`).
     - Otherwise (including empty info strings or ```` ````markdown ```` documentation wrappers), the extractor enters `SkipForeignFence` state so inner ```` ```cflko ```` examples of shorter fence length (`< fenceLen`) are skipped as literal foreign text.
2. **Unicode-Preserving `SectionSlug` Normalization:**
   - Heading text is trimmed of leading `#` markers and trailing hashes, ASCII uppercase letters are lowercased, all Unicode letters and digits (`unicode.IsLetter(r) || unicode.IsNumber(r)`, preserving Hangul syllables such as `## 상태 모델 및 계약` → `"상태-모델-및-계약"`) are retained, runs of whitespace or hyphens collapse to a single `-`, other punctuation is stripped, and empty results fall back to `"default"`.
   - `SectionSlug` is provenance metadata recorded on `RuleDecl` and `InvariantDecl`; **symbol resolution in v0.1 operates across the entire host file module**, never per-heading.
3. **Body Capture, Closing Fence & Zero-Island Semantics:**
   - Inside `CaptureCflko`, up to `FenceIndent` leading spaces (`0x20`) are stripped (`ColStripped[i]`), `\r\n` normalizes to `\n`, and `LineHostBytes[i]` records the exact post-indent byte offset in `src`.
   - `CaptureCflko` closes on `^[ ]{0,3}<fenceChar>{fenceLen,}[ \t]*$`. Reaching `EOF` inside `CaptureCflko` emits `CFL-E001` at the unclosed opening fence line.
   - An extracted island containing zero non-comment tokens emits `CFL-E002`.
   - When a host file contains **zero** ```` ```cflko ```` islands, `cflko check` emits advisory warning `CFL-W002` (exit `0` by default, exit `1` with `--strict-warnings`) so recursive directory scans succeed over prose-only docs, whereas `cflko ir` and `cflko emit` emit error `CFL-E002` (exit `1`).

### Diagram 3: `FenceExtractor` Pipeline and `SourceSpan` Host-Coordinate Translation

```mermaid
flowchart LR
    subgraph HostLayer["Host Document Space (Markdown)"]
        MD["Host File (spec/worker.md)"]
        FSM["FenceExtractor State Machine (Prose / SkipForeign / CaptureCflko)"]
    end

    subgraph IslandLayer["Island-Local Compiler Space"]
        ISL["Island Body + SectionSlug + OffsetTable (LineHostBytes, ColStripped)"]
        CORE["Lexer and Parser (1-Based Island-Local Spans)"]
    end

    subgraph OutputLayer["Host-Mapped Compiler Outputs"]
        MAP["SpanMapper.ToHost (Line, Rune Column, UTF-8 Byte)"]
        OUT["Diagnostics (CFL-E* / CFL-W*) and Spec IR v0.1 SourceSpans"]
    end

    MD -->|"Raw UTF-8 bytes"| FSM
    FSM -->|"Unclosed fence (CFL-E001) or 0 islands (W002/E002)"| OUT
    FSM -->|"Normalized LF body + per-line offsets"| ISL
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
   - `INT_LIT` matches `-?[0-9]+` (optional `-` immediately adjacent to `[0-9]+` with no space, such as `0`, `30`, `-1`, `-100`). Negative literals are valid for `정수` (`Int`) and rejected by Pass 4 type checking (`CFL-E404`) when used with `자연수` (`Nat`).
4. **Allomorphic Particle & Copula Equivalence and Unquoted Keyword Stem Boundaries:** Immediately trailing Korean postpositions (`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`) and copula suffixes (`이면`/`면`, `이 아니면`/`가 아니면`, `이어야 한다`/`여야 한다`, `이 아니어야 한다`/`가 아니어야 한다`) normalize phonological consonant/vowel allomorph pairs to identical token kinds regardless of preceding Latin or Hangul spelling. Unlike backtick-delimited `IDENT` tokens, unquoted Hangul keyword stems (`시스템`, `참`, `거짓`) attach directly to particles or copula endings without a delimiter (e.g., `시스템은`, `참이면`, `참으로`, `거짓이어야 한다`); the scanner MUST match these stems by prefix whenever immediately followed by whitespace, punctuation, or a valid attached particle/copula suffix rather than greedily slicing maximal `[가-힣]+` runs first.
5. **Canonical Single-Surface Predicate Separation:**
   - Transitive `>` (`초과하면`, `초과해야 한다`, `초과하지 않아야 한다`) takes an accusative `PART_OBJ` (`을`/`를`) operand (`30을 초과하면`).
   - Nominal comparators `>=`, `<=`, `<` (`이상`, `이하`, `미만`) fuse directly with copula endings (`이상이면`, `이상이어야 한다`, `이하여야 한다`, `미만이면`, etc.) and **never** accept `PART_OBJ` (rejecting ungrammatical `*3을 이상이면` and `*30을 미만해야 한다`).
   - Equality and inequality (`==`, `!=`) use copula forms exclusively (`~이면` / `~이 아니면`, `~이어야 한다` / `~이 아니어야 한다`); synonymous forms (`와/과 같-`, `동일-`, `다르-`) are excluded from v0.1.
   - Actions use fixed actor `시스템` with canonical state-update stem `변경` and frame-preservation stem `유지` (`설정`, `거부`, `반환`, `초기화` are excluded from v0.1).

### v0.1 Token Classification Table

| Category | Token Kind | Canonical Surface Forms / Pattern | Semantic Role |
| :--- | :--- | :--- | :--- |
| **Block Headers** | `KW_DEFS`, `KW_INIT`, `KW_RULE`, `KW_INV` | `용어 정의`, `초기 상태`, `규칙`, `불변식` | Top-level declaration section headers |
| **Glossary Keywords** | `KW_STATE`, `KW_FIELD` | `상태`, `필드` | Glossary item discriminators |
| **Control & Actor** | `KW_IF`, `KW_AND`, `KW_OR`, `KW_SYSTEM` | `만약`, `그리고`, `또는`, `시스템` | Mandatory conditional introducer, boolean operators, fixed system actor |
| **Primitive Types** | `PRIM_TYPE` | `자연수` (`Nat`), `정수` (`Int`), `불리언` (`Bool`), `문자열` (`String`) | Built-in scalar domain types |
| **Clause ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (e.g., `R1`, `I1`, `SAFE_01`) | Stable human-reviewable rule and invariant identifiers |
| **Domain Identifier** | `IDENT` | `` `[^`\r\n]+` `` (e.g., `` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | User-defined state types, fields, and enum variant literals |
| **Scalar Literals** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | Signed/unsigned integer, boolean, and UTF-8 string constants |
| **Subject / Topic Particles** | `PART_SUBJ`, `PART_TOPIC` | `이` \| `가` (`PART_SUBJ`), `은` \| `는` (`PART_TOPIC`) | Grammatical subject marker |
| **Object & Direction Particles** | `PART_OBJ`, `PART_DIR` | `을` \| `를` (`PART_OBJ`), `으로` \| `로` (`PART_DIR`) | Direct object/threshold marker and transition target-value marker |
| **Conditional Comparators** | `COND_GT`, `COND_NOM_CMP`, `COND_COP_EQ`, `COND_COP_NEQ` | `초과하면` (`>`); `이상이면` (`>=`) \| `이하이면` (`<=`) \| `미만이면` (`<`); `이면` \| `면` (`==`); `이 아니면` \| `가 아니면` (`!=`) | Terminates an atomic condition inside `만약 [ ... ],` |
| **Assertion Predicates** | `ASSERT_GT`, `ASSERT_NOM_CMP`, `ASSERT_COP_EQ`, `ASSERT_COP_NEQ` | `초과해야 한다` / `초과하지 않아야 한다`; `이상이어야 한다` / `이상이 아니어야 한다` / `이하여야 한다` \| `이하이어야 한다` / `이하가 아니어야 한다` / `미만이어야 한다` / `미만이 아니어야 한다`; `이어야 한다` \| `여야 한다`; `이 아니어야 한다` \| `가 아니어야 한다` | Terminates `초기 상태` items and `불변식` assertions (`MUST` / `MUST_NOT`) |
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

## 5. Formal v0.1 Grammar and Korean Modality

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/ast`, `internal/parser`)

The v0.1 Context-Free Grammar defines four top-level blocks—glossary definitions (`용어 정의`), optional initial state constraints (`초기 상태`), behavioral state-machine rules (`규칙`), and universal state invariants (`불변식`)—using uniform `만약 [ ... ],` guards and atomic multi-action chaining.

### Formal v0.1 EBNF Grammar

Notation follows ISO/IEC 14977 conventions (`{ X }` zero or more, `[ X ]` optional, `( X | Y )` alternation, uppercase lexer terminals from Section 4):

```ebnf
(* Top-level island structure *)
spec_island      = { NL } , top_block , { { NL } , top_block } , { NL } ;
top_block        = def_block | init_block | rule_block | invariant_block ;

(* 1. Glossary Definitions: 용어 정의 *)
def_block        = KW_DEFS , COLON , NL , def_item , { def_item } ;
def_item         = DASH , ( state_def | field_def ) , NL ;
state_def        = KW_STATE , IDENT , COLON , LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;
field_def        = KW_FIELD , IDENT , COLON , type_ref ;
type_ref         = PRIM_TYPE | IDENT ;

(* 2. Initial State Constraints: 초기 상태 (optional block) *)
init_block       = KW_INIT , COLON , NL , init_item , { init_item } ;
init_item        = DASH , prop_clause , DOT , NL ;

(* 3. Behavioral Rules: 규칙 <ID> *)
rule_block       = KW_RULE , CLAUSE_ID , COLON , NL , rule_stmt ;
rule_stmt        = [ cond_guard , COMMA ] , actor_subj , action_chain , DOT , NL ;
actor_subj       = KW_SYSTEM , subj_part ;
action_chain     = { cont_action } , final_action ;
cont_action      = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_CONT
                 | IDENT , PART_OBJ , ACT_KEEP_CONT ;
final_action     = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_FINAL
                 | IDENT , PART_OBJ , ACT_KEEP_FINAL ;

(* 4. State Invariants: 불변식 <ID> *)
invariant_block  = KW_INV , CLAUSE_ID , COLON , NL , invariant_stmt ;
invariant_stmt   = [ cond_guard , COMMA ] , prop_clause , DOT , NL ;

(* Unified conditional guard for both 규칙 and 불변식 *)
cond_guard       = KW_IF , LBRACK , cond_expr , RBRACK ;

(* Boolean conditions: mixed AND/OR requires explicit bracket nesting *)
cond_expr        = primary_cond | conj_cond | disj_cond ;
primary_cond     = atomic_cond | LBRACK , cond_expr , RBRACK ;
conj_cond        = primary_cond , KW_AND , primary_cond , { KW_AND , primary_cond } ;
disj_cond        = primary_cond , KW_OR  , primary_cond , { KW_OR  , primary_cond } ;

atomic_cond      = IDENT , subj_part , cond_predicate ;
cond_predicate   = value_expr , PART_OBJ , COND_GT
                 | value_expr , COND_NOM_CMP
                 | value_expr , COND_COP_EQ
                 | value_expr , COND_COP_NEQ ;

(* State assertions shared by 초기 상태 and 불변식 *)
prop_clause      = IDENT , subj_part , prop_predicate ;
prop_predicate   = value_expr , PART_OBJ , ASSERT_GT
                 | value_expr , ASSERT_NOM_CMP
                 | value_expr , ASSERT_COP_EQ
                 | value_expr , ASSERT_COP_NEQ ;

(* Atomic value operands and subject/topic particles *)
value_expr       = IDENT | INT_LIT | BOOL_LIT | STR_LIT ;
subj_part        = PART_SUBJ | PART_TOPIC ;
```

### Key Syntactic and Formal-Semantics Guarantees

1. **Unified Guard Syntax (`만약 [ ... ],`):** Both `규칙` and `불변식` use `cond_guard` (`만약 [ <cond_expr> ],`) whenever conditional, eliminating rule/invariant guard asymmetry while keeping `NL` suppression inside `[...]` and after `,` ergonomic for multi-line conditions.
2. **Non-Associative Mixed Boolean Grouping:** `cond_expr` separates `conj_cond` (`그리고` chains) from `disj_cond` (`또는` chains). Mixing `그리고` and `또는` at the same bracket level (`[ A 그리고 B 또는 C ]`) has **zero derivations** in v0.1 (`CFL-E301`) and requires explicit `[ [ A 그리고 B ] 또는 C ]` or `[ A 그리고 [ B 또는 C ] ]` grouping.
3. **Atomic Multi-Action Chaining & Rule Modality Semantics:** A single `규칙` with `MUST`, `MAY`, or `SHOULD` modality may chain multiple field updates/preservations (`시스템은 `status`를 `대기`로 변경하고 `timeout`을 0으로 변경해야 한다.`), where the sentence-final verb ending supplies the modality and `rule_kind` for the entire atomic step. Combining `변경하고` / `유지하고` chaining with prohibitive `MUST_NOT` (`~하지 않아야 한다`) is **forbidden (`CFL-E205`)** so human Stage 3 reading (`act_1 ∧ ¬act_2`) can never diverge from De Morgan joint negation (`¬(act_1 ∧ act_2)`):

| RFC 2119 Level | Spec IR `modality` | Spec IR `rule_kind` | Canonical Rule Suffix (`변경` / `유지`) | Canonical Assertion Suffix (`초기 상태` / `불변식`) | Formal Verification Semantics |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MUST / SHALL** | `"MUST"` | `"transition"` | `~변경해야 한다` / `~유지해야 한다` | `~초과해야 한다`, `~이상이어야 한다`, `~이하여야 한다`, `~미만이어야 한다`, `~이어야(여야) 한다` | **Deterministic Transition / Invariant:** Enabled guard obligates atomic next-state update `act_1 ∧ ... ∧ act_k`. |
| **MUST NOT / SHALL NOT** | `"MUST_NOT"` | `"prohibition"` | `~변경하지 않아야 한다` / `~유지하지 않아야 한다` | `~초과하지 않아야 한다`, `~이상이 아니어야 한다`, `~이하가 아니어야 한다`, `~미만이 아니어야 한다`, `~이(가) 아니어야 한다` | **Transition Prohibition (Action Invariant):** Single action only (`CFL-E205` if chained). When guard holds, forbids next-state transition satisfying `¬act_1`. |
| **MAY / OPTIONAL** | `"MAY"` | `"transition"` | `~변경할 수 있다` / `~유지할 수 있다` | **Forbidden (`CFL-E202`)** | **Nondeterministic Transition:** Enabled guard permits either executing `act_1 ∧ ... ∧ act_k` or stuttering. |
| **SHOULD / RECOMMENDED** | `"SHOULD"` | `"advisory"` | `~변경하는 것을 권장한다` / `~유지하는 것을 권장한다` | **Forbidden (`CFL-E202`)** | **Advisory Policy:** Recorded in IR for policy linters/contract telemetry; excluded from strict model-checking steps unless opted in. |

### Diagram 4: v0.1 Construct Hierarchy and Canonical Token Composition

```mermaid
flowchart TD
    ISL["spec_island (Extracted cflko Block)"]

    subgraph DefConstruct["1. Glossary Block (용어 정의)"]
        SD["state_def: 상태 + IDENT + Variant Set"]
        FD["field_def: 필드 + IDENT + PRIM_TYPE or IDENT"]
    end

    subgraph InitConstruct["2. Initial State Block (초기 상태 - Optional)"]
        IN["init_item: Bullet (-) + prop_clause + Period (.)"]
    end

    subgraph RuleConstruct["3. Rule Block (규칙 CLAUSE_ID)"]
        RG["Optional Guard: 만약 + Bracketed cond_expr + Comma"]
        RA["Fixed Actor: 시스템 + 은/는/이/가"]
        RC["Atomic Action Chain: (변경하고 / 유지하고)* + Final Modal Action + Period"]
    end

    subgraph InvConstruct["4. Invariant Block (불변식 CLAUSE_ID)"]
        IG["Optional Guard: 만약 + Bracketed cond_expr + Comma"]
        IP["Property Assertion: IDENT + 은/는/이/가 + Canonical Predicate + Period"]
    end

    ISL --> SD
    ISL --> FD
    ISL --> IN
    ISL --> RG
    RG --> RA
    RA --> RC
    ISL --> IG
    IG --> IP
```

### Annotated Token-Segmentation and EBNF Derivation Verification

Every statement in the canonical contract derives uniquely (`|trees| == 1`) from `spec_island`:

```text
Block 1 (def_block):
  용어 정의:
  - 상태 `Status`: {`대기`, `실행중`, `중단됨`}       --> def_item -> state_def
  - 필드 `timeout`: 자연수                            --> def_item -> field_def (PRIM_TYPE = Nat)
  - 필드 `status`: `Status`                           --> def_item -> field_def (IDENT = Status)

Block 2 (init_block):
  초기 상태:
  -  `status`  는     `대기`  여야 한다      .        --> init_item -> prop_clause (ASSERT_COP_EQ)
  -  `timeout` 은     0       이어야 한다    .        --> init_item -> prop_clause (ASSERT_COP_EQ)

Block 3 (rule_block: 규칙 R1):
  만약   [  `timeout`  이    30   을   초과하면  ]  ,
  ├───   ─  ─────────  ──    ──   ──   ────────  ─  ─
  KW_IF  [  IDENT      SUBJ  INT  OBJ  COND_GT   ]  COMMA
            └────────── atomic_cond ──────────┘
         └──────────── cond_guard ─────────────┘

  시스템     은     `status`  를    `중단됨`  으로  변경해야 한다   .
  ──────     ──     ────────  ──    ────────  ────  ─────────────   ─
  KW_SYSTEM  TOPIC  IDENT     OBJ   IDENT     DIR   ACT_SET_FINAL   DOT
  └─ actor_subj ─┘  └─────────────── final_action ──────────────┘

Block 4 (invariant_block: 불변식 I1):
  만약   [  `status`  가    `중단됨`  이면         ]  ,   `timeout`  은     30   을   초과해야 한다  .
  ├───   ─  ────────  ──    ────────  ───────────  ─  ─   ─────────  ──     ──   ──   ─────────────  ─
  KW_IF  [  IDENT     SUBJ  IDENT     COND_COP_EQ  ]  ,   IDENT      TOPIC  INT  OBJ  ASSERT_GT      .
         └────────────── cond_guard ────────────────┘     └────────────── prop_clause ─────────────┘
```

---

## 6. Checker Pipeline, Diagnostics, and Repair Loop

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/checker`, `internal/diag`)

`cflko` runs a **4-pass deterministic checker** ordered strictly from surface tokens to syntax tree construction to AST semantic analysis (`Pass 1 Lexical → Pass 2 Surface Modality/Delimiters → Pass 3 CFG Parse Uniqueness → Pass 4 AST Symbols & Types`). This ordering honors the downward Go package dependency graph (`lexer → ast → parser → checker`) while collecting multiple defects in a single invocation for fast LLM self-repair.

### Diagram 5: 4-Pass Checker and Parse-Forest Cardinality Pipeline

```mermaid
flowchart TD
    IN["Extracted Island Stream (SectionSlug, OffsetTable, Body)"]

    subgraph SurfacePasses["Token-Level Surface Passes"]
        P1["Pass 1: Lexical, Comments, and Forbidden-Word Lint (CFL-E1xx)"]
        P2["Pass 2: Modality Ending, Period, and Bracket Balance Lint (CFL-E2xx)"]
    end

    subgraph SyntaxSemanticPasses["CFG Syntax and AST Semantic Passes"]
        P3{"Pass 3: Block-Recovering CFG Parser (Count Derivation Trees)"}
        P4["Pass 4: AST Symbol Table, Type-Directed Variants, and Type Check (CFL-E4xx)"]
    end

    E0["CFL-E301: CFG Syntax Error (trees == 0)"]
    E2["CFL-E302: Structural Ambiguity Error (trees >= 2 in v0.2)"]
    OK["Validated Unique AST -> Spec IR v0.1.0 Lowering"]
    OUT["Aggregated Host-Coordinate JSON / Text Diagnostic Report"]

    IN --> P1
    P1 -->|"Tokens + any CFL-E1xx"| P2
    P2 -->|"Tokens + any CFL-E2xx"| P3
    P3 -->|"trees == 0 (block skipped)"| E0
    P3 -->|"trees >= 2"| E2
    P3 -->|"trees == 1 (parsed blocks)"| P4
    E0 --> OUT
    E2 --> OUT
    P4 -->|"Any E1xx..E4xx recorded"| OUT
    P4 -->|"Zero total errors"| OK
```

### Pass-by-Pass Execution Contract

1. **Pass 1 — Lexical & Forbidden-Word Lint (`CFL-E1xx`):** Strips `# ...` line comments, suppresses contextual `\n` inside `{...}`/`[...]` and after `,`/`변경하고`/`유지하고`, scans backtick `IDENT` tokens and signed `INT_LIT` values, and runs the two-stage forbidden-word matcher (multi-word longest match followed by particle-stripped stem match for `등이`, `등을`, `외에` → `CFL-E103`).
2. **Pass 2 — Restricted Modality, Period & Bracket Surface Lint (`CFL-E2xx`):** Verifies balanced `{...}` and `[...]` delimiters (`CFL-E204`), sentence-final periods (`CFL-E203`), and valid RFC 2119 Korean modality endings (`CFL-E201`), rejects `MAY` (`~할 수 있다`) or `SHOULD` (`~하는 것을 권장한다`) inside `초기 상태` and `불변식` statements (`CFL-E202`), and rejects combining multi-action `변경하고` / `유지하고` chaining with prohibitive `MUST_NOT` endings (`CFL-E205`).
3. **Pass 3 — Block-Recovering CFG Parser & Parse-Forest Cardinality Check (`CFL-E3xx`):**
   - Evaluates each top-level block (`용어 정의`, `초기 상태`, `규칙 <ID>`, `불변식 <ID>`) against the Section 5 CFG, synchronizing on the next top-level header if a block fails so independent clauses still parse and enter Pass 4.
   - **`|trees| == 0` (`CFL-E301`):** Syntax error (including missing `만약 [ ... ],` guard brackets or ungrouped mixed `[ A 그리고 B 또는 C ]` chains in v0.1); reports expected terminal classes at the offending token span.
   - **`|trees| == 1`:** Unique block AST node appended to `*ast.SpecFile` and forwarded to Pass 4.
   - **`|trees| >= 2` (`CFL-E302`):** Multiple distinct parse trees detected (systematically exercised in v0.2's chart parser over unbracketed drafts); populates `Diagnostic.Candidates` with canonical bracketed disambiguations.
4. **Pass 4 — AST Symbol Table, Type-Directed Variant Resolution & Type Check (`CFL-E4xx`):**
   - **Module-Wide Symbol Table (`CFL-E401`):** Collects all `상태` types, `필드` declarations, and `CLAUSE_ID` headers across all islands in the host file. Enforces uniqueness of type names, field names, and clause IDs across the module, uniqueness of variant names within each individual `상태` declaration, and disjointness between variant names and declared `필드`/`상태` names. **Distinct `상태` types MAY share common variant names** (e.g., `` `대기` `` in both `TaskStatus` and `PaymentStatus`).
   - **Field & Type Resolution (`CFL-E402`) and Type-Directed Variant Resolution (`CFL-E403` / `CFL-E404` Precedence):** Every LHS subject in `atomic_cond` / `prop_clause` and every target in `cont_action` / `final_action` MUST resolve to a declared `필드`. When a `필드` has named `상태` type `T`, Pass 4 checks the module's declared `필드` table first: if a right-hand `IDENT` names a declared `필드` whose type differs from `T` (e.g., `` `status`가 `timeout`이면 ``), Pass 4 reports a type mismatch (`CFL-E404`); only when the right-hand `IDENT` is not a declared `필드` does Pass 4 resolve it against `T`'s enum variants (failing with `CFL-E403` if absent).
   - **Operator & Domain Type Checking (`CFL-E404`):** Numeric comparators (`초과`, `이상`, `이하`, `미만`) require `Nat` (`자연수`) or `Int` (`정수`) operands of compatible numeric kind, and negative `INT_LIT` values (`< 0`) are rejected when paired with `Nat` (`자연수`).
   - **Atomic Multi-Action Disjointness (`CFL-E405`):** Within a single `규칙`'s `action_chain`, each target `필드` MAY appear at most once (forbidding contradictory parallel updates such as changing or keeping `` `status` `` twice in one atomic transition).

### Normative `CFL-E*` / `CFL-W*` Diagnostic Code Catalog

| Code | Pass / Stage | Default Severity | Summary & Trigger Condition |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | Container Extract | `error` | Unclosed ```` ```cflko ```` fenced code block reaching `EOF` in host document. |
| `CFL-E002` | Container Extract | `error` | Empty `cflko` island (`0` non-comment tokens), or `0` islands in target file for `cflko ir` / `cflko emit`. |
| `CFL-W002` | Container Extract | `warning` | Host Markdown file contains `0` `cflko` islands during `cflko check` (exit `0` unless `--strict-warnings`). |
| `CFL-E003` | Container Extract | `error` | Invalid UTF-8 byte sequence or disallowed ASCII control character inside island. |
| `CFL-E101` | Pass 1 (Lexical) | `error` | Unterminated backtick identifier or string literal before end of line. |
| `CFL-E102` | Pass 1 (Lexical) | `error` | Empty backtick identifier (```` `` ````). |
| `CFL-E103` | Pass 1 (Lexical) | `error` | Forbidden vague, discretionary, or open-ended qualifier detected (`적절히`, `빠르게`, `등이`, `필요 시`, etc.). |
| `CFL-E104` | Pass 1 (Lexical) | `error` | Unrecognized token, non-canonical synonym (`설정`, `같으면`, `동일해야`), or bare unquoted identifier. |
| `CFL-E201` | Pass 2 (Modality) | `error` | Statement ends with a non-RFC-2119 verb phrase (e.g., plain declarative `변경한다`). |
| `CFL-E202` | Pass 2 (Modality) | `error` | `초기 상태` or `불변식` uses permissive/advisory modality (`~할 수 있다` or `~하는 것을 권장한다`). |
| `CFL-E203` | Pass 2 (Modality) | `error` | Missing sentence-final period (`.`) terminating an `초기 상태`, `규칙`, or `불변식` statement. |
| `CFL-E204` | Pass 2 (Delimiters) | `error` | Unbalanced `{` / `}` or `[` / `]` delimiter inside an island. |
| `CFL-E205` | Pass 2 (Modality) | `error` | Multi-action chaining (`변경하고` / `유지하고`) combined with prohibitive `MUST_NOT` ending (`~하지 않아야 한다`); split prohibitions into separate `규칙` blocks or use `MUST` with `유지`. |
| `CFL-E301` | Pass 3 (CFG) | `error` | Syntax error (`0` valid CFG derivations), including missing `만약 [ ... ],` or ungrouped mixed `그리고`/`또는`. |
| `CFL-E302` | Pass 3 (CFG / v0.2) | `error` | Structural ambiguity error (`>= 2` distinct CFG parse trees); populates `candidates` with bracketed rewrites. |
| `CFL-E401` | Pass 4 (Symbols) | `error` | Duplicate type, field, or `CLAUSE_ID`; duplicate variant in same `상태`; or variant colliding with field/type name. |
| `CFL-E402` | Pass 4 (Symbols) | `error` | Reference to an undeclared `필드` or `상태` type. |
| `CFL-E403` | Pass 4 (Variants) | `error` | Undeclared enum variant for the target/subject field's declared `상태` type. |
| `CFL-E404` | Pass 4 (Types) | `error` | Type mismatch (e.g., numeric comparator on `Status` enum, or negative `INT_LIT` assigned/compared to `Nat`). |
| `CFL-E405` | Pass 4 (Actions) | `error` | Duplicate target `필드` modified or kept more than once in a single `규칙` atomic action chain. |
| `CFL-E501` | Module DAG (v0.3) | `error` | Cyclic module `imports` dependency or missing required template contract slot. |
| `CFL-E601` | Emitter (v0.4) | `error` | Target formal verification emitter lacks a language capability required by the `SpecIR` module. |

### Structured Diagnostic Envelope Schema

`cflko check --format json` ALWAYS emits a top-level `CheckReport` JSON envelope containing `"valid"` and `"diagnostics"`:

```go
package diag

import "github.com/routis819/cflko/internal/span"

type Severity string

const (
    SeverityError   Severity = "error"
    SeverityWarning Severity = "warning"
)

type Diagnostic struct {
    File       string          `json:"file"`
    Span       span.SourceSpan `json:"span"`
    RuleCode   string          `json:"rule_code"`
    Severity   Severity        `json:"severity"`
    ClauseID   string          `json:"clause_id,omitempty"`
    Message    string          `json:"message"`
    Hint       string          `json:"hint,omitempty"`
    Candidates []string        `json:"candidates,omitempty"` // Populated by CFL-E301 / CFL-E302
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
    participant C as "cflko check --format json"
    participant IR as "cflko ir (Spec IR v0.1)"

    H->>A: "Stage 1: Agree on worker timeout requirements in Korean"
    A->>C: "Stage 2: Validate draft spec/worker.md"
    loop "Until valid == true"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "Patch exact host SourceSpan guided by rule_code and hint"
        A->>C: "Re-run deterministic validation on patched Markdown"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "Stage 3: Present verified Korean cflko contract and glossary diff"
    alt "Human rejects clause R1 or I1"
        H-->>A: "Feedback on rejected clause ID"
        A->>C: "Revise contract and re-enter verification loop"
    else "Human approves contract"
        H->>IR: "Stage 4: Compile approved Markdown to JSON Spec IR"
        IR-->>H: "Deterministic Spec IR v0.1.0 artifact"
    end
```

---

## 7. Typed Spec IR v0.1 Schema and Lowering

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`internal/ir`)

Once Passes 1–4 complete with zero error diagnostics, `internal/ir` lowers `*ast.SpecFile` into a backend-neutral, canonically ordered JSON **Spec IR** (`"schema_version": "0.1.0"`). All Korean particles and allomorphic suffix differences are erased, yielding typed state declarations, initial-state constraints (`init`), transition/prohibition/advisory rules (`rules`), and state invariants (`invariants`).

### Diagram 7: Typed Spec IR v0.1 Entity Schema

```mermaid
classDiagram
    class SpecIR {
        +string schema_version
        +string source_file
        +string module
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

### Canonical AST-to-IR Lowering Rules

1. **Primitive Type Normalization:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"` (`"kind": "primitive"`); user `상태` types lower to `"kind": "named"`.
2. **Predicate & Polarity Lowering (`Expr`):**
   - `초과하면` / `초과해야 한다` → `binary` `">"`
   - `이상이면` / `이상이어야 한다` → `binary` `">="`
   - `이하이면` / `이하여야 한다` / `이하이어야 한다` → `binary` `"<="`
   - `미만이면` / `미만이어야 한다` → `binary` `"<"`
   - `이면` / `면` / `이어야 한다` / `여야 한다` → `binary` `"=="`
   - `이 아니면` / `가 아니면` / `이 아니어야 한다` / `가 아니어야 한다` → `binary` `"!="`
   - Negative numeric assertions (`초과하지 않아야 한다`, `이상이 아니어야 한다`, `이하가 아니어야 한다`, `미만이 아니어야 한다`) lower to `"kind": "unary", "op": "not"` wrapping the corresponding positive `binary` comparison (`">"`, `">="`, `"<="`, `"<"`), preserving 1-to-1 structural fidelity in both `init` (`Expr[]`) and `invariants`.
   - Boolean connectives: `그리고` → `binary` `"and"`, `또는` → `binary` `"or"`.
   - Scalar literals lower with dedicated typed fields: `int_lit` (`int_val`), `bool_lit` (`bool_val`: `참` → `true`, `거짓` → `false`), `str_lit` (`str_val`), `enum_lit` (`type_name`, `variant`), `field_ref` (`name`, `resolved_type`).
   - **No Double Negation on Invariants:** Because `InvariantDecl.consequent` already encodes the complete assertion polarity (`"!="` or `unary` `"not"`), downstream verifiers and code generators MUST evaluate `antecedent => consequent` directly and MUST NOT apply an additional logical negation when `InvariantDecl.modality == "MUST_NOT"` (which is preserved solely as surface-modality provenance).
3. **Rule Kind & Action Union Lowering:**
   - `RuleDecl.rule_kind` derives deterministically from `modality`: `"MUST"` and `"MAY"` → `"transition"`, `"MUST_NOT"` → `"prohibition"` (always `len(actions) == 1` per `CFL-E205`, forbidding transitions matching `¬actions[0]`), `"SHOULD"` → `"advisory"`.
   - `변경하고` / `변경...` lowers to `Action{"kind": "set", "target_field": ..., "value": ...}`; `유지하고` / `유지...` lowers to `Action{"kind": "keep", "target_field": ...}` (omitting `value`).
4. **Language Capabilities Derivation (`required_capabilities`):** Computed strictly from semantic features exercised by the spec (`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`), sorted lexicographically.
5. **Deterministic Non-Null Array Serialization:** Array elements preserve source declaration order, UTF-8 Hangul remains unescaped (`SetEscapeHTML(false)`), and every top-level `SpecIR` slice field (`required_capabilities`, `types`, `fields`, `init`, `rules`, `invariants`) MUST serialize as an empty JSON array (`[]`)—never `null`—when unpopulated.

### Complete Lowered JSON Spec IR v0.1 Example

Lowering `spec/worker.md` (the canonical 20-line Markdown specification from Section 3) produces the following byte-verified JSON Spec IR document:

```json
{
  "schema_version": "0.1.0",
  "source_file": "spec/worker.md",
  "module": "main",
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

## 8. Go Package Layout and CLI Specification

> **Specification Tier:** Normative v0.1 Implementation Blueprint (`cmd/cflko`, `internal/*`)

The Go implementation targets Go `1.24+` with **zero runtime third-party dependencies** in the v0.1 core pipeline (`extract` → `lexer` → `parser` → `checker` → `ir`), keeping builds hermetic, fast, and trivially embeddable in CI and agent sandboxes.

### Target Repository and Go Package Layout

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI entrypoint, flag parsing, exit-code dispatch
├── internal/
│   ├── span/                # Position, SourceSpan, per-line OffsetTable coordinate math
│   ├── diag/                # Diagnostic, CheckReport, CFL-E*/W* catalog, text and JSON formatters
│   ├── extract/             # Island, SectionSlug, Extractor, FenceExtractor (v0.1), TemplateExtractor (v0.3)
│   ├── token/               # Token Kind enum, canonical predicate tables, forbidden-word lexicon
│   ├── lexer/               # UTF-8 scanner, # comments, contextual NL suppression, particle/suffix lexer
│   ├── ast/                 # Typed syntax tree nodes for 용어 정의, 초기 상태, 규칙, 불변식
│   ├── parser/              # Block-recovering CFG parser (v0.1) and ParseForest chart interface (v0.2)
│   ├── checker/             # 4-pass orchestrator (Pass 1-2 surface, Pass 3 parser, Pass 4 AST symbols/types)
│   ├── ir/                  # SpecIR v0.1.0 structs, AST-to-IR lowering, deterministic JSON encoder
│   └── emit/                # Capability constants, capability negotiator, Emitter interface (v0.4)
├── docs/
│   └── design.md            # Unified architectural and v0.1 technical specification
├── testdata/
│   ├── valid/               # Golden Markdown -> Spec IR v0.1 test fixtures
│   └── invalid/             # Golden CFL-E0xx..E4xx diagnostic test fixtures
├── go.mod
└── README.md
```

**Package Dependency Acyclicity Rule:** Dependencies flow strictly downward:
`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `checker` → `ir` → `emit` → `cmd/cflko`. Because Pass 3 (`internal/parser`) produces `*ast.SpecFile` before Pass 4 (`internal/checker`) performs symbol and type checking, `parser` never depends on `checker`.

### `cflko` CLI Command Surface

| Subcommand | Milestone | Synopsis & Key Flags | Primary Consumers |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | Extracts islands (recursively over directories if given) and runs Passes 1–4 without writing IR.<br/>Flags: `--format text\|json` (default `text`), `--strict-warnings`, `--max-errors <n>` | LLM self-repair loop (`--format json`), CI PR gates, human authors |
| `cflko ir [flags] <path>` | **v0.1** | Runs full `check` pipeline on `<path>` (requires `>= 1` `cflko` island); on `0` errors, writes canonical JSON Spec IR `v0.1.0`.<br/>Flags: `-o, --output <file>` (default `stdout`), `--compact` | Downstream verification tools, contract test generators, v0.4 emitters |
| `cflko extract [flags] <path>` | **v0.1** | Dumps extracted `Island` metadata, `SectionSlug`, and `OffsetTable` mappings as JSON for debugging container spans. | Extractor debugging, editor integration tests |
| `cflko emit --target <backend> [flags] <path>` | **v0.4** | Lowers to `SpecIR`, negotiates backend language capabilities, and invokes the target `Emitter` (`lean4`, `quint`, `contracts`).<br/>Flags: `--target <name>`, `-o, --out-dir <dir>`, `--allow-advisory` | Formal verification and contract test pipelines |
| `cflko version` | **v0.1** | Prints `cflko` binary version and supported Spec IR `schema_version` (`0.1.0`). | Tooling & CI environment checks |

### Standard Stream and Deterministic Exit-Code Contract

- When `--format json` is passed to `cflko check`, `stdout` ALWAYS receives a valid `CheckReport` JSON object `{"valid": bool, "diagnostics": [...]}` even when specification errors occur, so automated LLM agents never scrape unstructured `stderr` text.
- Process exit codes distinguish specification defects from CLI/environment failures and backend capability mismatches:

| Exit Code | Meaning | Trigger Conditions |
| :--- | :--- | :--- |
| `0` | **Success** | All extracted `cflko` islands passed Passes 1–4 (`0` errors, unique AST; 0-island files allowed in `cflko check` with `CFL-W002` unless `--strict-warnings`). |
| `1` | **Specification Validation Error** | One or more `CFL-E0xx` through `CFL-E5xx` errors occurred (or `CFL-W*` warnings under `--strict-warnings`). |
| `2` | **CLI Usage or Host I/O Error** | Invalid CLI flags, unreadable/missing file path, or directory traversal failure before extraction. |
| `3` | **Backend Capability Mismatch (v0.4)** | `SpecIR` is valid, but the requested `--target` emitter lacks one or more `required_capabilities` (`CFL-E601`). |

---

## 9. Roadmap Extensions: Ambiguity and Module Contracts

> **Specification Tier:** Architectural Extension Contracts (`v0.2` and `v0.3`)

Sections 3–8 freeze the v0.1 core data types (`span.SourceSpan`, `extract.Island`, `diag.Diagnostic`, `ast.SpecFile`, `ir.SpecIR`) with forward-compatible hooks so `v0.2` and `v0.3` extend capabilities without breaking existing `cflko` contracts or JSON Spec IR `v0.1.0` consumers.

### v0.2 Parse-Forest Ambiguity Detection and Counterfactual Repair

In v0.1, mixed boolean operators (`그리고` with `또는`) without explicit `[ ... ]` nesting fail in Pass 3 with `0` derivations (`CFL-E301`). In **v0.2**, `internal/parser` upgrades to an Earley chart parser backed by a Shared Packed Parse Forest (SPPF) over a generalized draft grammar that admits unbracketed boolean chains and unbracketed conditional guards solely to **enumerate and explain every competing reading**:

```go
package parser

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/token"
)

// ParseForest captures 0, 1, or >=2 derivations produced by the chart parser.
type ParseForest interface {
    Cardinality() int              // 0 = CFL-E301 syntax error, 1 = unique AST, >=2 = CFL-E302 ambiguous
    Unique() *ast.SpecFile         // Non-nil iff Cardinality() == 1
    Disambiguations() []string     // Canonical bracketed cflko rewrites when Cardinality() >= 2
}

type Parser interface {
    ParseForest(tokens []token.Token) (ParseForest, []diag.Diagnostic)
}
```

When an author or LLM drafts an ungrouped mixed condition such as:

```text
만약 [`timeout`이 30을 초과하면 그리고 `retries`가 3 이상이면 또는 `abort`가 참이면], ...
```

`ParseForest.Cardinality()` returns `2` and Pass 3 emits `CFL-E302` with explicit `Diagnostic.Candidates` entries:

1. `만약 [[`timeout`이 30을 초과하면 그리고 `retries`가 3 이상이면] 또는 `abort`가 참이면], ...` (`(A ∧ B) ∨ C`)
2. `만약 [`timeout`이 30을 초과하면 그리고 [`retries`가 3 이상이면 또는 `abort`가 참이면]], ...` (`A ∧ (B ∨ C)`)

Neither the compiler nor the LLM guesses silently: the agent either selects the candidate matching Stage 1 requirements or surfaces both readings to the human reviewer.

### v0.3 Multi-File Module Namespaces (`imports` / `exports`) and DAG Caching

Large systems share common domain types (e.g., `` `UserRole` ``, `` `PaymentState` ``) across dozens of service specifications. **v0.3** adds explicit module headers and acyclic dependency resolution on top of `extract.Island`:

- **Module Declaration & Visibility:** Optional header blocks (`모듈 <name>:`, `내보내기: ...`, `가져오기: <module> { ... }`) bind cross-file symbols without implicit global pollution.
- **Topological DAG Verification:** `internal/checker` constructs a directed module graph, rejects import cycles with `CFL-E501`, and runs Pass 4 symbol/type checks in topological order.
- **Incremental Content Hashing:** Each module's normalized `Island` stream and transitive imported interface signatures are hashed with `SHA-256`, allowing `cflko check` to skip re-validating unchanged upstream contracts in monorepos.

### v0.3 `TemplateExtractor` and Contract Slot Schema Validation

Organizations adopting `cflko` in engineering RFCs or pull requests often mandate standardized document sections (e.g., *Glossary*, *Initial State*, *Safety Invariants*). `TemplateExtractor` implements the exact v0.1 `extract.Extractor` interface while validating structural host-document constraints before handing `[]extract.Island` to Layer 2:

```go
package extract

type SlotRule struct {
    SectionSlug   string // Required normalized heading slug (e.g., "safety-invariants")
    Required      bool   // Emit CFL-E501 if heading or its cflko island is missing
    ClauseIDRegex string // Required ID pattern (e.g., "^INV-SAFE-[0-9]{2}$")
}

type TemplateSchema struct {
    Name  string
    Slots []SlotRule
}

type TemplateExtractor struct {
    Schema TemplateSchema
    Inner  FenceExtractor
}
```

Because `TemplateExtractor.Extract` delegates fence coordinate math to `FenceExtractor`, `SourceSpan` translation in Layer 2 remains completely unchanged.

---

## 10. Formal Verification Emitters and Capability Negotiation

> **Specification Tier:** Architectural Extension Contract (`v0.4`, `internal/emit`)

Different formal verification and testing backends target distinct verification roles—**Lean 4** generates inductive types, state structures, `Init` predicates, and deductive preservation proof obligations (`Init s → Inv s` and `Inv s ∧ Step s s' → Inv s'`); **Quint** explores finite-state transition systems (`action init`, `action step`, state/action invariants); and **contract test emitters** synthesize runtime assertions and property-based transition checks.

To prevent silently dropping specification semantics that a target backend cannot faithfully model, v0.4 separates **Backend Target Role** (`--target lean4 | quint | contracts`) from **SpecIR Language Capability Negotiation** (`spec.RequiredCapabilities ⊆ emitter.Capabilities()`).

### Normative `Emitter` and Language `Capability` Go Interfaces

`Capability` tags represent **semantic features present in `SpecIR`** (never output file formats), so `SpecIR.RequiredCapabilities` and `Emitter.Capabilities()` share a single, orthogonal namespace:

```go
package emit

import (
    "context"

    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/ir"
)

// Capability names a language/model semantic feature exercised by a SpecIR module.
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
    Content []byte // Deterministic UTF-8 generated source with SHA-256 source drift header
}

// Emitter translates a validated SpecIR module into target-specific verification artifacts.
type Emitter interface {
    Name() string
    Capabilities() []Capability
    Emit(ctx context.Context, spec *ir.SpecIR) ([]Artifact, []diag.Diagnostic)
}
```

### Capability Negotiation Algorithm and Backend Matrix

Before invoking `Emitter.Emit`, the `Negotiate` gate computes `missing = spec.RequiredCapabilities \ emitter.Capabilities()`:

- If `len(missing) == 0`, `Emit` executes and writes deterministic artifacts stamped with the source `SHA-256` digest for v0.4 contract drift detection.
- If `len(missing) > 0`, compilation aborts with **exit code `3`** and emits `CFL-E601` pointing to the exact `SourceSpan` of each `FieldDecl`, `RuleDecl`, or `InvariantDecl` that introduced an unsupported capability.

| Language Capability | Triggering `cflko` Construct | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` `{ ... }` enum declaration | Supported (`inductive`) | Supported (sum / variant type) | Supported (typed enum constants) |
| `numeric_cmp` | `자연수` / `정수` fields & comparisons | Supported (`Nat` / `Int` predicates) | Supported (`int` + `Nat >= 0` guard) | Supported (numeric assertions) |
| `state_machine` | `초기 상태`, `규칙` (`transition` & `prohibition`) | Supported (`Init`, `Step`, `ActionInv` + theorem skeletons) | Supported (`action init`, `action step`, transition guards) | Supported (state-transition runner & prohibition checks) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | Supported (`def Inv : State → Prop` + preservation obligations) | Supported (`val inv : bool` state invariant) | Supported (post-transition assertion hook) |
| `modal_may` | `규칙` ending in `~할 수 있다` (`MAY`) | Supported (relational `Step` disjunction) | Supported (`any` nondeterministic choice) | Supported (permissive post-state validator) |
| `modal_should` | `규칙` ending in `~하는 것을 권장한다` (`SHOULD`) | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | **Rejected (`CFL-E601`)** *(unless `--allow-advisory`)* | Supported (non-fatal telemetry / warning hook) |
| `unbounded_string` | `문자열` (`String`) field declaration | Supported (`String`) | **Rejected (`CFL-E601`)** *(unless finite domain bound configured)* | Supported (arbitrary `string` values) |

### Diagram 8: v0.3–v0.4 Module Resolution and Emitter Capability Negotiation

```mermaid
flowchart TD
    subgraph V03Layer["v0.3 Multi-File and Template Frontend"]
        TMPL["TemplateExtractor (Required SectionSlugs and Clause ID Regex)"]
        DAG["Module DAG Resolver (imports / exports and SHA-256 Cache)"]
        MIR["Merged Typed Spec IR (required_capabilities Computed)"]
    end

    subgraph V04Gate["v0.4 Capability Negotiation and Drift Gate"]
        NEG{"RequiredCapabilities Subset of Emitter.Capabilities?"}
        REJ["Loud Rejection: CFL-E601 + Host SourceSpan (Exit Code 3)"]
    end

    subgraph V04Backends["v0.4 Formal Verification and Test Emitters"]
        LEAN["LeanEmitter (inductive, Init, Step, theorem inv_preserved)"]
        QUINT["QuintEmitter (module Worker, action init/step, val inv)"]
        CTEST["ContractTestEmitter (Transition Assertions + Drift Hash Header)"]
    end

    TMPL -->|"Validated Islands"| DAG
    DAG -->|"Acyclic Topologically Sorted ASTs"| MIR
    MIR --> NEG
    NEG -->|"No (missing capability)"| REJ
    NEG -->|"Yes (target == lean4)"| LEAN
    NEG -->|"Yes (target == quint)"| QUINT
    NEG -->|"Yes (target == contracts)"| CTEST
```
