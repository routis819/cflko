# Design

## Context

`cflko` is in its pre-implementation specification phase. Architectural review established four core principles:

1. **First-Class Standalone `.cflko` Source Files (No Markdown Container Extraction):**
   - Formal contracts live in dedicated UTF-8 `.cflko` files (`spec/worker.cflko`, `00-model.cflko`, `common/glossary.cflko`), while informal design commentary lives in separate `.md` documents or `# ...` line comments.
   - Dropping Markdown `FenceExtractor`, `Island`, `SectionSlug`, `Slot` fence attributes, and per-line `OffsetTable` translation simplifies the compiler from five layers to four layers aligned 1:1 with `v0.1`–`v0.4` and gives every `SourceSpan` an exact, zero-indirection 1:1 coordinate in its `.cflko` file.
2. **Unbound Surface AST (`v0.1`) vs. Template Form Binding (`v0.2`) — Inspired by Lisp Reader/Expander & Elixir Quoted AST:**
   - Rather than hardcoding `state-machine/v1` keywords (`용어 정의`, `초기 상태`, `규칙`, `불변식`, `상태`, `필드`, `자연수`, `시스템`, `변경`, `유지`) into the `v0.1` lexer and EBNF grammar, `v0.1` fixes only **"Korean's structural parentheses"**: backtick operand delimiters (required to avoid morphological ambiguity such as `길`+`이면` vs. `길이`+`면` = `길이면`), punctuation (`:`, `-`, `{}`, `[]`, `,`, `.`), logical connectives (`만약`, `그리고`, `또는`), grammatical-role particles (`은/는/이/가`, `을/를`, `으로/로`), regular `하다`-verb and `이다/아니다`-copula inflectional/modal suffixes (`~하면`, `~하고`, `~해야 한다`, `~하지 않아야 한다`, `~할 수 있다`, `~하는 것을 권장한다`, plus non-modal `~한다`/`~이다` catch suffixes for `CFL-E201`), and the forbidden vague-word catalog (`CFL-E103`).
   - Block headers (`BlockNode.Tag`), declaration tags (`DeclNode.Tag`), type names, unquoted role subjects, verb stems, and relation nouns parse as unreserved **`ast.Symbol`** identifiers in the **Unbound Surface AST**. They acquire reserved special-form semantics, verb valency rules, and `SymbolEnv` type bindings during **`v0.2` Contract Template Evaluation**—making `v0.1` completely closed to modification when new templates (`func-contract/v1`, `protocol/v1`) are added.
3. **Multi-File `ContractPackage` Unification (`contract.yaml`) vs. Plain Directory Scanning:**
   - A directory `<dir>` is unified into a multi-file `ContractPackage` (merging `*.cflko` files in lexicographical order) if and only if `<dir>/contract.yaml` exists (parsed via a zero-dependency line-oriented YAML subset), whereas unmarked directories in `cflko check <dir>` validate each `.cflko` file independently (`N = 1`) so test/fixture folders never suffer false cross-file symbol collisions.
4. **Self-Contained `SpecIR` (`v0.3`) and Explicit Frame Semantics (`v0.4`):**
   - `internal/ir` monomorphizes imported `glossary/v1` `TypeDecl`s into `SpecIR.types` (recording contributing `.cflko` files in `source_files[]`), and `v0.4` emitters enforce implicit frame preservation (`s'.f = s.f` for unmentioned fields) plus `cflko emit --check` `SHA-256` drift verification.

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
- **Rationale**: Once `v0.2` introduced multi-file `ContractPackage` sharding and Contract Templates, Markdown fenced islands became accidental container complexity (requiring CommonMark §4.5 edge-case handling, fence attribute mini-grammars, and host-offset mapping tables) while encouraging informal prose context leakage.

### 2. Terminology: "Unbound Surface AST" (`ast.Symbol`) Rather Than `Datum`

- **Decision**: Name the `v0.1` parse tree **Unbound Surface AST** (with unreserved form/verb identifiers named `ast.Symbol`), noting the Lisp `datum → special form` analogy in architectural rationale.
- **Rationale**: `datum` implies homoiconic S-expression data values, whereas `cflko` parses structured Korean grammatical nodes (`BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`) akin to Elixir's Quoted/Surface AST or Rhombus's Unbound Syntax Tree.

### 3. Closed Inflectional Suffix Splitting Over Arbitrary Hangul Stems

- **Decision**: Segment clause-final predicates by matching the closed table of regular `하다`-verb and `이다/아니다`-copula modal/conditional/declarative suffixes and extracting the preceding Hangul stem as `ast.Symbol`.
- **Rationale**: Sino-Korean `하다` verbs and `이다` copulas have zero irregular stem conjugations, enabling 100% deterministic NLP-free stem extraction, open template verb extensibility (`변경`, `유지`, `초과`, `반환`, `거부`), and unified `CFL-E201` diagnostics on declarative `~한다` endings (`변경한다`).

## Risks / Trade-offs

- **[Form header typos pass `v0.1` syntax check]** → Caught deterministically in `v0.2` Form Binding (`CFL-E502`) with template-aware edit-distance hints (e.g., `"Unknown block form '용어정의' in template 'state-machine/v1'; did you mean '용어 정의'?"`).
- **[CRLF files shifting byte offsets if pre-normalized]** → Prevented normatively in `internal/span` by scanning raw `src []byte` directly and advancing `Offset += 2` on `\r\n` without mutating the byte buffer.
- **[SPPF ambiguity repair complexity]** → Decouple generalized Earley/SPPF chart parsing (`CFL-E302`) from the critical `v0.3` `SpecIR` lowering path as an orthogonal parser extension.
