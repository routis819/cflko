# Design

## Context

`cflko` is in its pre-implementation specification phase. Architectural review established five core principles:

1. **First-Class Standalone `.cflko` Source Files (No Markdown Container Extraction):**
   - Formal contracts live in dedicated UTF-8 `.cflko` files (`spec/worker.cflko`, `00-model.cflko`, `common/glossary.cflko`), while informal design commentary lives in separate `.md` documents or `# ...` line comments.
   - Dropping Markdown `FenceExtractor`, `Island`, `SectionSlug`, `Slot` fence attributes, and per-line `OffsetTable` translation simplifies the compiler to four layers aligned 1:1 with `v0.1`–`v0.4` and gives every `SourceSpan` a 1:1 coordinate in its `.cflko` file.
2. **3-Stage Syntactic & Semantic Progression (`v0.1` Reader → `v0.2` `cflko/base` Prelude → `v0.2` Domain Contract Templates):**
   - Inspired by Scheme (`read` → `(scheme base)` → domain macros) and Elixir's Quoted AST, `v0.1` fixes only **"Korean's structural parentheses"**: backtick operand delimiters (`길`+`이면` vs. `길이`+`면`), punctuation, logical connectives (`만약`, `그리고`, `또는`), role particles, regular `하다`/copula modal & declarative suffixes, and the forbidden vague-word catalog (`CFL-E103`).
   - Rather than pushing universal concepts down into every template, `v0.2` introduces an immutable **`cflko/base` prelude (`internal/types`)** that globally preempts primitive types (`자연수`, `정수`, `불리언`, `문자열`), mathematical comparisons (`초과`, `이상`, `이하`, `미만`), core ontology forms (`용어 정의`, `상태`/`열거형`, `필드` — Scheme `define`), core state-mutation primitives (`변경`, `유지` — Scheme `set!`, tagged `EffectMutate`), and standard pure-assertion invariants (`불변식 <CLAUSE_ID>:`, tagged `EffectPureAssert`).
   - Downstream **Domain Contract Templates (`internal/template`)** inherit `cflko/base` without shadowing (`CFL-E401`), configuring allowed/required blocks, per-block effect permissions (`PureAssert` vs. `Mutate`), domain-specific blocks/verbs/roles (`초기 상태`, `규칙 <CLAUSE_ID>:`, `시스템` in `state-machine/v1`; definitions-only in `glossary/v1`; future `api-contract/v1`), and completeness obligations (`CFL-E502`–`CFL-E504`).
3. **Acyclic `internal/types` → `internal/template` Package Seam:**
   - Embedding `cflko/base` in `internal/types` allows `CondExpr`, comparisons, `SymbolEnv` construction, and `변경`/`유지` valency checking (`CFL-E4xx`) to run cleanly in `internal/types` without upward callbacks into `internal/template`.
4. **Multi-File `ContractPackage` Unification (`contract.yaml`) vs. Plain Directory Scanning:**
   - A directory `<dir>` is unified into a multi-file `ContractPackage` (merging `*.cflko` files in lexicographical order) if and only if `<dir>/contract.yaml` exists, whereas unmarked directories in `cflko check <dir>` validate each `.cflko` file independently (`N = 1`).
5. **Self-Contained `SpecIR` (`v0.3`) and Explicit Frame Semantics (`v0.4`):**
   - `internal/ir` monomorphizes imported `glossary/v1` `상태`/`열거형` `TypeDecl`s into `SpecIR.types` (recording contributing `.cflko` files in `source_files[]`), and `v0.4` emitters enforce implicit frame preservation (`s'.f = s.f`) plus `cflko emit --check` `SHA-256` drift verification.

## Goals / Non-Goals

**Goals:**
- Deliver synchronized English and Korean specifications (`docs/design.md`, `docs/design.ko.md`, `README.md`, `README.ko.md`) with eight GitHub-safe Mermaid diagrams, deterministic JSON schemas for `ast`/`check`/`ir`, and byte-verified `SourceSpan` examples against `spec/worker.cflko`.
- Provide clean package and issue boundaries so each implementation slice fits small, reviewable commits under 300 lines of non-test Go code.

**Non-Goals:**
- Implementing Go packages in this documentation change.
- Extracting embedded code blocks from Markdown or Org-mode host documents.
- Allowing backtick-free domain operands (rejected due to Hangul copula boundary ambiguity such as `길이면`).

## Decisions

### 1. Standalone `.cflko` Source Artifacts Over Markdown Islands

- **Decision**: Compile dedicated `.cflko` files directly and use `<dir>/contract.yaml` for multi-file `ContractPackage` metadata, removing `internal/extract`, `Island`, `SectionSlug`, `Slot`, and `cflko extract`.
- **Rationale**: Multi-file `ContractPackage` sharding and Contract Templates make Markdown fenced islands accidental container complexity while risking prose context leakage.

### 2. Preempted `cflko/base` Prelude Beneath Branching Domain Contract Templates

- **Decision**: Preempt universal primitive types (`자연수`, `정수`, `불리언`, `문자열`), comparison operators (`초과`, `이상`, `이하`, `미만`), core ontology forms (`용어 정의`, `상태`, `열거형`, `필드`), core state-mutation primitives (`변경`, `유지` with `EffectMutate`), and standard pure-assertion invariants (`불변식`) inside `cflko/base` (`internal/types`) with a strict No-Shadowing rule before evaluating any Domain Contract Template (`internal/template`).
- **Rationale**: Mirrors Scheme's `(scheme base)` standard environment—preventing templates from redefining mathematical or core state-update terms inconsistently, eliminating duplicate expression type-checking across templates, and making `internal/types` → `internal/template` strictly unidirectional.

### 3. Terminology: "Unbound Surface AST" (`ast.Symbol`) Rather Than `Datum`

- **Decision**: Name the `v0.1` parse tree **Unbound Surface AST** (with unreserved form/verb identifiers named `ast.Symbol`), noting the Scheme `read → (scheme base) → domain macro` analogy in architectural rationale.
- **Rationale**: `datum` implies homoiconic S-expression data values, whereas `cflko` parses structured Korean grammatical nodes (`BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`).

### 4. Closed Inflectional Suffix Splitting Over Arbitrary Hangul Stems

- **Decision**: Segment clause-final predicates by matching the closed table of regular `하다`-verb and `이다/아니다`-copula modal/conditional/declarative suffixes and extracting the preceding Hangul stem as `ast.Symbol`.
- **Rationale**: Sino-Korean `하다` verbs and `이다` copulas have zero irregular stem conjugations, enabling deterministic NLP-free stem extraction and unified `CFL-E201` diagnostics on declarative `~한다` endings (`변경한다`).

### 5. Symmetric Nominal-Copula Inflections (`NOM_DECL`, `NOM_MOD_MAY`, `NOM_COND_NEG`) with `AfterValueExpr` Guard

- **Decision**: Make `NOM_*` nominal-copula inflections 100% symmetric with `COP_*` attached copulas by adding `NOM_DECL` (`<Stem>(이|가) 아니다` and `value_expr`-preceded `<Stem>이다`), `NOM_MOD_MAY` (`<Stem>일 수 있다`), and `NOM_COND_NEG` (`<Stem>(이|가) 아니면`) alongside `NOM_COND_POS` (`<Stem>이면`, plus `value_expr`-preceded `<Stem>면`), prioritizing `NOM_*` before `V_*` whenever the immediately preceding token is an unattached `value_expr`.
- **Rationale**:
  1. Without `NOM_DECL` in both the lexer and `final_pred` EBNF, declarative comparisons like `` `timeout`은 30 이상이다. `` lex as `SYMBOL("이상이다")` and fall through to generic `CFL-E301` syntax errors instead of Pass 2 `CFL-E201` with grammatically valid nominal hints (`'이상이어야 한다'`).
  2. In the `v0.1` EBNF, a standalone Hangul phrase immediately following a particle-less `value_expr` occurs *exclusively* in the `NOM_*` predicate slot. Scoping single-word `<Stem>이다` and `<Stem>면` to `AfterValueExpr` (and prioritizing `NOM_*` over `V_*` there) simultaneously prevents loanword nouns in headers/declarations (`라이다`, `화면`) from false suffix splits and prevents vowel-final `30 이하면` (`"이하" + "면"`) from colliding with `V_COND` `<Stem>하면` (`"이" + "하면"`).
  3. Adding `NOM_MOD_MAY` ensures permissive numeric assertions inside pure assertion blocks (`30 이상일 수 있다.`) report `CFL-E202` symmetrically with `COP_MOD_MAY`.

## Risks / Trade-offs

- **[Form header typos pass `v0.1` syntax check]** → Caught deterministically in `v0.2` `cflko/base` & Template Binding (`CFL-E502`) with edit-distance hints.
- **[CRLF files shifting byte offsets if pre-normalized]** → Prevented normatively in `internal/span` by scanning raw `src []byte` directly and advancing `Offset += 2` on `\r\n` without mutating the byte buffer.
- **[SPPF ambiguity repair complexity]** → Decouple generalized Earley/SPPF chart parsing (`CFL-E302`) from the critical `v0.3` `SpecIR` lowering path as an orthogonal parser extension.
