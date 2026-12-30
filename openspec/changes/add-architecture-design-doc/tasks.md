# Tasks

## 1. Workflow, 4-Layer Architecture & Source Loading Blueprints (Diagrams 1–3)

- [x] 1.1 Update `docs/design.md` header, Table of Contents, Section 1 (4-stage workflow & trust model over `.cflko` files with Diagram 1), and Section 2 (4-layer architecture showing `v0.1` Unbound Surface AST core → `v0.2` `cflko/base` Prelude & branching Domain Contract Templates with Diagram 2)
- [x] 1.2 Update Section 3 (standalone `.cflko` UTF-8, BOM & control-byte validation `CFL-E001`, empty-file invariant `CFL-E002`, zero-copy CRLF-aware `SourceSpan` cursor, and byte-verified `spec/worker.cflko` walkthrough with Diagram 3)

## 2. Inflectional Lexer, Unbound Surface CFG & Surface Checker (Diagrams 4–6)

- [x] 2.1 Update Section 4 (backtick operand requirement with `길이면` ambiguity proof, `#` comments + 3-rule `NL` collapsing, regular `하다`/copula suffix splitter including `~한다` declarative catch, and 2-stage forbidden-word catalog) and Section 5 (template-neutral Unbound Surface EBNF grammar producing flat `FileAST` over `BlockNode`, `DeclNode`, `ClauseNode`, and `CondExpr` with `ast.Symbol`, `cflko ast` JSON schema, and Diagram 4)
- [x] 2.2 Update Section 6 (`v0.1` 3-pass surface checker `CFL-E0xx`–`CFL-E3xx` + `v0.2` Pass 4a `cflko/base` `CFL-E4xx` & Pass 4b template `CFL-E5xx` catalog, `CheckReport` JSON with `RelatedSpan`, and LLM self-repair sequence diagram with Diagrams 5–6)

## 3. `cflko/base` Prelude, Branching Contract Templates, Spec IR, CLI & Emitters (Diagrams 7–8)

- [x] 3.1 Update Section 7 (`v0.2` explicit `contract.yaml` `ContractPackage` detection over `*.cflko` shards, preempted non-shadowable `cflko/base` vocabulary table including `열거형` enum synonym and `EffectPureAssert`/`EffectMutate` gating, branching `glossary/v1` and `state-machine/v1` evaluation, concrete equality `init` completeness `CFL-E503`, Go `Init ⊨ Inv` & guard-conflict evaluation `CFL-E504`, and Diagram 7)
- [x] 3.2 Update Section 8 (`v0.3` Typed Spec IR schema without `section_slug`, `glossary/v1` imported `상태`/`열거형` `TypeDecl` monomorphization, and Diagram 8), Section 9 (acyclic Go package layout with `cflko/base` in `internal/types`, phased CLI specification, and orthogonal SPPF extension), and Section 10 (`v0.4` implicit frame condition `s'.f = s.f`, capability negotiation, and formal emitters)

## 4. Bilingual Synchronization & Verification

- [x] 4.1 Synchronize `README.md`, `README.ko.md`, and `docs/design.ko.md` with mutual `English | 한국어` switcher links
- [x] 4.2 Verify all 20 TOC anchors, 16 Mermaid blocks, JSON schemas, relative links, and 54 `SourceSpan` UTF-8 coordinates across English and Korean documentation
