# Tasks

## 1. Architecture, Workflow & Extraction Sections (Mermaid Diagrams 1–3)

- [x] 1.1 Create `docs/design.md` with document header, Table of Contents, Section 1 (4-stage human-in-the-loop workflow & trust model with Mermaid Diagram 1), and Section 2 (v0.1–v0.4 layered system architecture with Mermaid Diagram 2), verifying balanced ```` ```mermaid ```` fences and quoted special-character labels
- [x] 1.2 Author Section 3 (`FenceExtractor` CommonMark §4.5 backtick info-string guard, 0-island CLI handling, Unicode `SectionSlug`, and `Island` / `SourceSpan` host-coordinate translation with Mermaid Diagram 3 and an annotated line/column offset walkthrough), verifying coordinate mapping formulas match the example Markdown fence

## 2. Lexical Model, Grammar & Checker Sections (Mermaid Diagrams 4–6)

- [x] 2.1 Author Section 4 (lexical tokenization, `#` line comments, contextual `NL` continuation, signed `Int` literals, grammatical-role Korean particles, multi-word & particle-stripped forbidden-word lexicon) and Section 5 (formal v0.1 EBNF grammar for `용어 정의` / `초기 상태` / `규칙` / `불변식`, canonical single-surface predicates, atomic `변경하고`/`유지하고` multi-action chaining, mandatory `만약 [ ... ],` guards, RFC 2119 Korean modality table, and Mermaid Diagram 4 with an annotated token-segmentation snippet), verifying every `README.md` example statement derives cleanly from the EBNF
- [x] 2.2 Author Section 6 (4-pass checker pipeline ordered as `E1xx` lexical → `E2xx` modality/brackets → `E3xx` CFG parse-forest cardinality `0`/`1`/`>=2` → `E4xx` AST symbols/type-directed variants/types with Mermaid Diagram 5, `CFL-E*`/`CFL-W*` catalog, and deterministic LLM self-repair loop with Mermaid Diagram 6), verifying `{"valid": false, "diagnostics": [...]}` payload fields and rule code prefixes are consistent across examples

## 3. Typed Spec IR, Go CLI & Extensions Sections (Mermaid Diagrams 7–8)

- [x] 3.1 Author Section 7 (backend-neutral JSON Spec IR v0.1 schema including `init`, `rule_kind`, and `actions[]` with Mermaid `classDiagram` Diagram 7 and a complete byte-verified AST-to-JSON lowering of the `README.md` contract example) and Section 8 (target Go package layout and `cflko` CLI command/exit-code specification), verifying the example JSON Spec IR parses without error via `python3 -m json.tool`
- [x] 3.2 Author Section 9 (v0.2 ambiguity parse-forest diagnostics and v0.3 multi-file module DAG / template slot schema validation) and Section 10 (v0.4 `Emitter` capability negotiation interface separating language capabilities from backend output roles, capability matrix table, and Mermaid Diagram 8), verifying Go extension interfaces align with the v0.1 core types

## 4. Repository Navigation & Integration Verification

- [x] 4.1 Update `README.md` to reference `docs/design.md` and synchronize its v0.1 4-construct scope (`초기 상태`), canonical contract example, 4-pass architecture ordering, JSON Spec IR terminology, and v0.1/v0.2 roadmap items, verifying relative Markdown links resolve on disk
- [x] 4.2 Run an integration check across `README.md` and `docs/design.md` confirming all Table of Contents section anchors resolve, all `SourceSpan` byte offsets slice the exact target substrings, all eight ```` ```mermaid ```` blocks use supported diagram headers (`flowchart`, `sequenceDiagram`, `classDiagram`) with quoted punctuation/Korean labels and zero raw HTML tags, and no stale `.svg` asset paths remain
