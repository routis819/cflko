# Tasks

## 1. Workflow, 5-Layer Architecture & Extraction Blueprints (Diagrams 1–3)

- [x] 1.1 Update `docs/design.md` header, Table of Contents, Section 1 (4-stage human-in-the-loop workflow & trust model with Diagram 1), and Section 2 (5-layer `v0.1`–`v0.4` architecture separating per-file `cflko` AST core, multi-document `ContractPackage` & Template Evaluator, canonical `SpecIR`, and formal emitters with Diagram 2)
- [x] 1.2 Update Section 3 (`FenceExtractor` CommonMark §4.5 guard, optional `ignore` and `slot=<name>` fence info-string attributes, 0-island CLI handling, Unicode `SectionSlug`, and byte-verified `SourceSpan` translation walkthrough with Diagram 3)

## 2. Lexical Model, Composable Clause Grammar & `SymbolEnv` Checker (Diagrams 4–6)

- [x] 2.1 Update Section 4 (lexical rules, `#` comments + 3-condition `NL` collapsing, signed `INT_LIT`, unquoted Hangul stem boundary rule, canonical single-surface predicates, and 2-stage forbidden-word catalog) and Section 5 (formal v0.1 EBNF grammar, 4 reusable Clause AST primitives, dual parser entrypoints `ParseIsland` + `ParseDecls`/`ParseAssertions`/`ParseRules`, RFC 2119 Korean modality table with `CFL-E205`, and Diagram 4)
- [x] 2.2 Update Section 6 (4-pass per-file checker pipeline with `SymbolEnv`-injected `internal/types` Pass 4, `CFL-E0xx..E6xx` diagnostic catalog including cross-file `RelatedSpan`, and `CheckReport` JSON LLM self-repair loop with Diagrams 5–6)

## 3. Multi-Document Contract Templates, Spec IR, CLI & Emitters (Diagrams 7–8)

- [x] 3.1 Author Section 7 (`v0.2` Multi-Document `ContractPackage` unification vs. cross-package `imports`, built-in `state-machine/v1` & `glossary/v1` schemas, scoped `SymbolEnv` evaluation, total-initialization completeness `CFL-E503`, base-case `Init ⊨ Inv` evaluation `CFL-E504`, and Diagram 7)
- [x] 3.2 Update Section 8 (`v0.3` Typed Spec IR schema with `template` and `source_files[]`, no-double-negation invariant rule, non-null `[]` slices, Diagram 8 `classDiagram`, and byte-verified JSON Spec IR example), Section 9 (acyclic Go package layout, phased CLI specification `check`/`ast`/`extract`/`eval`/`ir`/`emit`, and `v0.3` SPPF parse-forest extension), and Section 10 (`v0.4` capability-negotiated formal emitters)

## 4. README Synchronization & Verification

- [x] 4.1 Synchronize `README.md` architecture diagram, design principles, and `v0.1`–`v0.4` roadmap with `docs/design.md`
- [x] 4.2 Run automated verification confirming all TOC anchors resolve, all 27 `SourceSpan` offsets slice exact UTF-8 substrings, all JSON payloads parse cleanly, and all Mermaid blocks adhere to GitHub-safe quoting rules
