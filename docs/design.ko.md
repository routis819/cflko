# cflko 아키텍처 및 언어 설계 명세

> 🌐 [English](design.md) | **한국어**

> **문서 상태:** 구현 전 아키텍처 및 규범적 v0.1 기술 명세  
> **대상 Go 모듈:** `github.com/routis819/cflko` (Go)  
> **마일스톤 범위:** 규범적 `v0.1` 미바인딩 표면 AST 코어 + `v0.2` `cflko/base` 기본 어휘집 및 다중 파일 계약서 템플릿, `v0.3` Spec IR (`0.1.0`), `v0.4` 정형 에미터 아키텍처 청사진

**cflko**는 전용 `.cflko` 소스 파일로 작성되는 한국어 기술 명세를 위한 문맥 자유 언어(CFL) 부분집합, 템플릿 비종속 표면 AST 파서 및 계약서 템플릿 평가 툴체인입니다. Scheme이 구문 `read` 단계와 표준 라이브러리 `(scheme base)`(`define`, `let`, `set!`, `>`, `>=`) 및 도메인 매크로를 3단계로 분리하듯—또는 Elixir·Rhombus가 블록/호출 구조를 먼저 **미바인딩 표면 AST(`Unbound Surface AST`)**로 파싱한 뒤 코어·도메인 폼을 해석하듯—`cflko`는 `.cflko` 한국어 조항을 결정론적 **미바인딩 표면 AST**로 파싱(`v0.1`)하고, **`cflko/base` 기본 어휘집 및 `SymbolEnv` 타입 검사기**에서 보편 타입·수리 비교·선언·상태 변이 원시 어휘를 선점한 뒤 **계약서 템플릿 평가기**에서 다중 파일 샤드 위의 도메인 양식(`초기 상태`, `규칙`, `시스템` 등)을 평가(`v0.2`)하고, 정규 **Spec IR** 로어링(`v0.3`)을 거쳐 정형 검증 모델 및 계약 테스트(`v0.4`)를 생성합니다.

이 문서는 두 가지 엔지니어링 역할을 수행합니다.

1. **규범적 v0.1 구현 청사진 (섹션 3–6, 9):** UTF-8 `.cflko` 소스 검증과 단일 패스 `SourceSpan` 좌표 추적(`CFL-E001`–`CFL-E002`), 백틱 피연산자 격리, 열린 `ast.Symbol` 어간 위의 규칙 `하다`·서술격 어미 분리, 템플릿 비종속 형식 EBNF 문법(`BlockNode`, `DeclNode`, `ClauseNode`, `CondExpr`), 결정론적 JSON 출력 스키마(`ast`, `check`), `v0.1` 3패스 표면 체커(`CFL-E0xx`–`CFL-E3xx`)를 확정합니다.
2. **아키텍처 확장 계약 (섹션 1–2, 7–8, 10):** 4단계 인간 참여형 신뢰 모델, `v0.2` `cflko/base` 기본 어휘 선점 및 `SymbolEnv` 타입 검사(`CFL-E4xx`)와 그 위에서 분기되는 다중 파일 도메인 계약서 템플릿 평가(`contract.yaml`, `glossary/v1`, `state-machine/v1`, `CFL-E5xx`), `v0.3` 임포트 타입 인라이닝 JSON **Spec IR (`0.1.0`)**과 직교 SPPF 모호성 교정, `v0.4` 묵시적 프레임 조건·`--check` 드리프트 검증 기반 정형 에미터를 정의합니다.

---

## 목차

1. [워크플로와 신뢰 모델](#1-워크플로와-신뢰-모델)
2. [계층형 시스템 아키텍처](#2-계층형-시스템-아키텍처)
3. [소스 로딩과 UTF-8 SourceSpan 매핑](#3-소스-로딩과-utf-8-sourcespan-매핑)
4. [어휘 모델과 금지어 사전](#4-어휘-모델과-금지어-사전)
5. [v0.1 미바인딩 표면 문법과 한국어 양태](#5-v01-미바인딩-표면-문법과-한국어-양태)
6. [표면 체커 파이프라인과 진단 및 자가 수리 루프](#6-표면-체커-파이프라인과-진단-및-자가-수리-루프)
7. [다중 파일 계약 패키지와 Base 어휘집 및 템플릿 평가](#7-다중-파일-계약-패키지와-base-어휘집-및-템플릿-평가)
8. [타입 Spec IR 스키마와 로어링](#8-타입-spec-ir-스키마와-로어링)
9. [Go 패키지 구조와 CLI 명세 및 파스 포레스트 확장](#9-go-패키지-구조와-cli-명세-및-파스-포레스트-확장)
10. [정형 검증 에미터와 Capability 협상](#10-정형-검증-에미터와-capability-협상)

---

## 1. 워크플로와 신뢰 모델

자연어 한국어 산문은 도메인 탐색 속도가 매우 빠르지만 주어 생략, 불리언 결합 범위 모호성, 주변 문단이나 제목으로의 묵시적 맥락 유출, 주관적 수식어(`적절히`, `빠르게`, `필요 시`)가 빈번합니다. 반대로 Lean 4나 Quint 같은 정형 언어로 직접 작성하면 모호성은 사라지지만 비개발자 도메인 리뷰어가 감사에서 배제됩니다.

`cflko`는 창의적 LLM 합성과 배경 설명용 `.md` 산문을 결정론적 `.cflko` AST·템플릿 검증 및 인간 승인과 분리한 **4단계 인간 참여형 파이프라인**으로 이 딜레마를 해결합니다.

### 다이어그램 1: 4단계 인간 참여형 워크플로와 신뢰 경계

```mermaid
flowchart TD
    subgraph HumanZone["인간 이해관계자 신뢰 영역"]
        S1["1단계: 브레인스토밍 (자유로운 자연어 한국어 논의)"]
        S3{"3단계: 검토 및 승인 (감사 가능한 한국어 .cflko 계약)"}
    end

    subgraph CompilerZone["LLM 에이전트 및 결정론적 컴파일러 영역"]
        S2Draft["2a단계: LLM이 ContractPackage 내 1..N개 .cflko 파일 작성"]
        S2Check{"2b단계: v0.1 표면 AST 검사 및 v0.2 템플릿 폼 평가"}
        S4IR["4a단계: 평가 완료 계약을 Typed Spec IR로 로어링 (v0.3)"]
        S4Emit["4b단계: Capability 검증 에미터 (v0.4 Lean 4 / Quint / 테스트)"]
    end

    S1 -->|"도메인 목표 및 엣지 케이스"| S2Draft
    S2Draft -->|"단독 .cflko 파일 또는 다중 파일 패키지"| S2Check
    S2Check -->|"구조화된 JSON 진단 (CFL-E0xx..E5xx)"| S2Draft
    S2Check -->|"오류 0건, 유일 AST, 템플릿 충족"| S3
    S3 -->|"특정 조항 ID 반려 (R1 / I1)"| S1
    S3 -->|"계약 패키지 및 용어 승인"| S4IR
    S4IR -->|"검증된 Spec IR v0.1.0"| S4Emit
```

### 단계별 책임과 신뢰 경계

| 단계 | 주체 | 입력 산출물 | 출력 산출물 | 신뢰 및 결정론 보장 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 브레인스토밍** | 사람 + LLM 에이전트 | 비공식 요구사항, 이슈 메모, 배경 설명용 `.md` 문서 | 자연어 한국어 논의 산문 | **비신뢰·모호 영역:** 자유 대화 및 외부 `.md` 산문은 컴파일러에서 어떤 의미적 효력도 갖지 않습니다. |
| **2. 정형화** | LLM 에이전트 + `cflko check` / `cflko eval` | 자연어 한국어 합의 내용 | 검증된 `*.cflko` 파일 (`1..N`개 샤드 + 선택적 `contract.yaml`) | **기계 검증 구문·폼·완결성:** `cflko check --format json`(`v0.1` 구문) 및 `cflko eval --format json`(`v0.2` 템플릿·타입)이 `valid: true`를 반환할 때까지 반복 수정합니다. |
| **3. 검토 및 승인** | 인간 리뷰어 | 검증된 한국어 `.cflko` 계약 + 용어 변경분 | 승인된 계약 패키지 또는 조항별 반려(`R1`, `I1`) | **의미적 권한 게이트:** 사람은 표면 AST와 템플릿 폼 바인딩이 수학적으로 고정된 한국어 `.cflko` 조항을 감사합니다. |
| **4. 검증 및 빌드** | `cflko ir`(`v0.3`) + 에미터(`v0.4`) | 승인된 `ContractPackage` | JSON **Spec IR** (`0.1.0`) 및 정형 모델 | **결정론적 로어링:** 동일한 `.cflko` 패키지 바이트는 항상 바이트 단위로 동일한 Spec IR을 생성하며 미지원 백엔드 기능은 명시적으로 실패합니다. |

### 핵심 신뢰 불변 조건

1. **1급 `.cflko` 소스 아티팩트와 산문 분리:** `.go`, `.cue`, `.lean` 파일이 실행 가능한 정의를 설계 배경 `.md` 문서와 분리하듯, `cflko`는 전용 `.cflko` 파일(`# ...` 행 주석 허용)만 컴파일합니다. 별도 `.md` 문서는 설계 의도 서술과 `.cflko` 파일 링크에 집중하므로 주변 산문이나 마크다운 제목으로 맥락이 암묵 유출될 수 없습니다.
2. **묵시적 추론 금지:** 컴파일러는 생략된 주어, 혼합된 `그리고`/`또는`의 우선순위, 미등록 템플릿 폼 이름, 미초기화 상태 필드, 미선언 상태 variant를 임의로 추측하지 않습니다. 모든 위반은 `.cflko` 파일의 정확한 1:1 좌표로 매핑된 `CFL-E*` 진단으로 보고됩니다.
3. **닫힌 문법 골격, 선점된 `cflko/base` 기본 어휘집, 열린 도메인 템플릿:** `cflko`는 논리 구분자·격조사·RFC 2119 양태 어미 틀을 `v0.1`에 한 번 고정하고, 보편 기본 타입·수치 비교·선언(`define`)·상태 변이(`set!`) 어휘는 `v0.2`의 불변 `cflko/base` 기본 어휘집에서 전역 선점하며, 문서 섹션 구성·도메인 고유 동사/역할·완결성 의무만 분기형 `v0.2` 계약서 템플릿에 위임합니다.

---

## 2. 계층형 시스템 아키텍처

만약 `v0.1`이 `초기 상태`, `규칙`, `사전 조건`, `반환` 같은 도메인 키워드를 렉서와 CFG에 예약어로 박아 두면 새로운 계약서 템플릿을 도입할 때마다 코어 한국어 렉서와 파서를 수정해야 합니다. 반대로 `자연수`(`Nat`), `초과`(`>`), `이상`(`>=`), `용어 정의`(`define`), `변경`(`set!`)처럼 모든 한국어 기술 명세에서 의미가 동일한 보편 개념까지 개별 계약서 템플릿마다 재정의하게 하면 타입 검사 로직이 중복되고 템플릿 간 기본 어휘 의미가 어긋날 위험이 생깁니다.

`cflko`는 마일스톤 `v0.1`–`v0.4`와 1:1로 대응하는 4개 계층 분리를 통해 두 문제를 동시에 해결합니다. **계층 1(`v0.1`)**은 `.cflko` 파일을 비예약 `ast.Symbol` 기반의 **템플릿 비종속 미바인딩 표면 AST**로 파싱하고, **계층 2(`v0.2`)**는 `1..N`개 `.cflko` 샤드를 `ContractPackage`로 묶은 뒤 불변 **`cflko/base` 기본 어휘집 및 `SymbolEnv` 타입 검사기**로 보편 타입·관계·선언·변이를 선점 바인딩하고, 그 위에서 활성 **도메인 계약서 템플릿**(`glossary/v1`, `state-machine/v1`, 향후 `api-contract/v1` 등)으로 분기 평가합니다.

### 다이어그램 2: v0.1–v0.4 4계층 시스템 아키텍처

```mermaid
flowchart TD
    subgraph Layer1["계층 1: 템플릿 비종속 미바인딩 표면 AST 코어 (v0.1)"]
        SRC["UTF-8 .cflko 소스 로더 및 직접 SourceSpan 추적기 (CFL-E0xx)"]
        LEX["Pass 1: UTF-8 렉서, 활용 어미 분리기 및 금지어 린트"]
        MODL["Pass 2: RFC 2119 양태, 평서형 포착 및 구분자 린트"]
        PAR["Pass 3: 템플릿 비종속 CFG 파서 (Block, Decl, SOV Clause, CondExpr)"]
        UAST["ast.Symbol 기반 미바인딩 표면 AST (cflko ast)"]
    end

    subgraph Layer2["계층 2: ContractPackage, cflko/base 어휘집 및 템플릿 평가기 (v0.2)"]
        PKG["ContractPackage 로더 및 통합기 (contract.yaml, 1..N .cflko 샤드, Imports DAG)"]
        BASE["cflko/base 기본 어휘집 및 SymbolEnv 타입 검사기 (타입, 비교, define/set!)"]
        TMPL["도메인 계약서 템플릿 분기 (glossary/v1 | state-machine/v1 | 향후 템플릿)"]
        EVAL["완결성 및 구체 기저 평가기 (Init satisfies Inv)"]
    end

    subgraph Layer3["계층 3: 정규 중간 표현 (v0.3)"]
        IR["Typed Spec IR (JSON v0.1.0, 임포트 타입 인라이닝, source_files[])"]
    end

    subgraph Layer4["계층 4: Capability 협상 백엔드 (v0.4)"]
        NEG["Capability 협상기 및 SHA-256 드리프트 검증기 (--check)"]
        LEAN["LeanEmitter (inductive, Init, Step + 프레임 조건, 정리)"]
        QUINT["QuintEmitter (action init/step + 프레임 조건, 불변식)"]
        TEST["ContractTestEmitter (속성 및 런타임 검사)"]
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

### 아키텍처 분리 원칙

- **3단계 바인딩 진행 (`미바인딩 표면 AST` → `cflko/base` 기본 어휘집 → 도메인 계약서 템플릿):** Scheme의 `read` → `(scheme base)` → 도메인 매크로 분리(및 Elixir Quoted AST)와 동일하게, 계층 1에서는 `"용어 정의"`, `"초기 상태"`, `"규칙"`, `"불변식"`, `"상태"`, `"열거형"`, `"필드"`, `"자연수"`, `"시스템"`, `"변경"`, `"유지"`, `"초과"`, `"이상"`을 모두 일반 `ast.Symbol` 값으로 파싱합니다. 이어 계층 2 초입에서 **`cflko/base` 기본 어휘집**이 보편 원시 타입(`자연수`, `정수`, `불리언`, `문자열`), 수리 비교 서술(`초과`, `이상`, `이하`, `미만`), 코어 선언 폼(`용어 정의`, `상태`/`열거형`, `필드`), 코어 상태 변이 연산(`변경`, `유지`), 표준 불변 단언 폼(`불변식`)의 의미를 **재정의 금지(No-Shadowing) 원칙**으로 전역 선점하고, 그 위에서 선택된 **도메인 계약서 템플릿**이 양식 고유 블록(`초기 상태`, `규칙`), 블록별 효과 허용 규칙, 역할 주어(`시스템`), 완결성 의무를 평가합니다.
- **피연산자에만 백틱을 유지하는 형태소적 근거:** 피연산자 위치까지 백틱 없는 한글 명사를 허용하면 서술격 어미 앞에서 형태소 중의성이 발생합니다. 예컨대 표준 한국어 **`길이면`**은 **`길`(받침 있음) + `이면`**과 **`길이`(받침 없음) + `면`** 두 가지로 동일하게 표기됩니다. 피연산자를 백틱으로 감싸면(`` `길`이면 `` vs `` `길이`면 ``) 중의성이 완전히 사라지는 반면, 블록 헤더(`... :`), 선언 태그(``- <태그> `이름`:``), 규칙적인 `하다` 동사 어간(`<어간> + 해야 한다`)은 문장부호와 닫힌 어미 틀로 경계가 100% 결정됩니다.
- **물리 `.cflko` 파일과 논리 `ContractPackage`의 분리 (계층 2):** 표면 AST 파싱은 개별 `.cflko` 파일마다 무상태로 독립 실행되고(`v0.1`), `cflko/base` `SymbolEnv` 구축과 템플릿 평가는 `1..N`개 분할 `.cflko` 파일을 묶은 `ContractPackage` 단위로 수행됩니다(`v0.2`).

### 마일스톤별 기능 진화 (`v0.1`–`v0.4`)

| 마일스톤 | 핵심 엔지니어링 목표 | 구현 Go 패키지 | 추가 CLI 서브커맨드 |
| :--- | :--- | :--- | :--- |
| **v0.1** | **미바인딩 표면 AST 코어 및 표면 린터:** UTF-8 `.cflko` 소스 검증, 규칙 `하다`/서술격 어미 분리, 금지어·비양태 종결 린트(`CFL-E0xx`–`CFL-E3xx`), 미바인딩 표면 AST 및 JSON 진단 출력. | `span`, `diag`, `token`, `lexer`, `ast`, `parser`, `checker` | `cflko check`, `cflko ast`, `cflko version` |
| **v0.2** | **`cflko/base` 기본 어휘집, `SymbolEnv` 타입 검사기 및 다중 파일 계약서 템플릿:** `contract.yaml` 기반 `1..N` `.cflko` 샤드 통합, `glossary/v1` `imports`, `cflko/base` 타입·비교·코어 폼 선점 검사(`CFL-E4xx`), `state-machine/v1` 블록·완전 초기화·`Init ⊨ Inv` 평가(`CFL-E5xx`). | `types`, `pkg`, `template`, `eval` | `cflko eval` (및 패키지 인식 `cflko check`) |
| **v0.3** | **타입 Spec IR 및 직교 SPPF 모호성 교정:** 평가 완료 계약(`glossary/v1` 임포트 타입 인라이닝 포함)을 정규 JSON **Spec IR (`0.1.0`)**로 직렬화, 선택적 SPPF 차트 모호성 후보 제시(`CFL-E302`). | `ir` (+ `parser` 내 선택적 SPPF `ParseForest`) | `cflko ir` |
| **v0.4** | **정형 에미터, 프레임 조건 및 드리프트 검사:** Capability 협상(`CFL-E601`), 묵시적 프레임 유지(`s'.f = s.f`), `SHA-256` 드리프트 검증(`--check`), Lean 4·Quint·테스트 코드 생성. | `emit` (`lean4`, `quint`, `contracts`) | `cflko emit` |

---

## 3. 소스 로딩과 UTF-8 SourceSpan 매핑

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/span`)

`cflko`는 마크다운 펜스 안에 내장된 블록이 아니라 전용 `.cflko` 소스 파일을 직접 읽으므로, **모든 진단(`CFL-E*`), 표면 AST 노드 및 후속 `SpecIR` 노드는 별도의 오프셋 변환 테이블이나 펜스 들여쓰기 제거 없이 원본 `.cflko` 파일 좌표에 1:1로 매핑**됩니다.

### 규범적 좌표 데이터 구조

위치는 1-기반 행 번호, 1-기반 유니코드 코드포인트(UTF-8 룬) 열 번호, 0-기반 UTF-8 바이트 오프셋을 사용하며 반개구간 `[Start, End)` 규칙을 따릅니다.

```go
package span

type Position struct {
    Line   int `json:"line"`   // .cflko 파일의 1-기반 행 번호 (>= 1)
    Column int `json:"column"` // 해당 행의 1-기반 UTF-8 룬 인덱스 (>= 1)
    Offset int `json:"offset"` // .cflko 파일의 0-기반 UTF-8 바이트 오프셋 (>= 0)
}

type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

### `.cflko` UTF-8 소스 검증 및 좌표 추적 규칙 (`v0.1`)

1. **UTF-8 무결성, BOM 거부 및 제어 문자 가드 (`CFL-E001`):**
   - 모든 `.cflko` 파일은 선행 BOM(`U+FEFF`, `0xEF 0xBB 0xBF`)이 없는 유효한 UTF-8이어야 합니다. 잘못된 UTF-8 바이트 시퀀스, 선행 UTF-8 BOM, `\n`이 뒤따르지 않는 단독 `\r`, 허용되지 않은 ASCII 제어 문자(`0x00`–`0x08`, `0x0B`–`0x0C`, `0x0E`–`0x1F`, `0x7F`)는 정확한 발생 바이트 오프셋에서 `CFL-E001`을 방출합니다.
   - 수평 탭(`\t`, `0x09`), LF(`\n`, `0x0A`), CRLF(`\r\n`, `0x0D 0x0A`)는 유효한 공백으로 허용됩니다.
2. **무복사 CRLF 인식 오프셋 보존:**
   - 토큰화 전에 버퍼의 `\r\n`을 `\n`으로 치환하면 디스크 상 `.cflko` 파일과 이후 행들의 `Position.Offset` 바이트 인덱스가 어긋나므로 사전 치환을 금지합니다.
   - 커서는 `{Line: 1, Column: 1, Offset: 0}`에서 원본 `src []byte`를 직접 순회하며 `\n`에서는 `Offset += 1`(`Line += 1`, `Column = 1`), `\r\n`에서는 단일 논리 개행을 처리하면서 `Offset += 2`(`Line += 1`, `Column = 1`), 바이트 폭 `w`(`1`–`4`)의 일반 UTF-8 룬에서는 `Offset += w`, `Column += 1`로 전진합니다.
3. **비어 있지 않은 명세 불변식 (`CFL-E002`):**
   - 비주석 토큰이 0개인 `.cflko` 파일(공백 및 `# ...` 주석만 존재하는 경우 포함)은 `CFL-E002`를 방출합니다.

### 다이어그램 3: 직접 `.cflko` UTF-8 소스 검증과 `SourceSpan` 추적

```mermaid
flowchart LR
    subgraph SourceLayer["단독 .cflko 소스 파일"]
        FILE["원본 파일 바이트 (spec/worker.cflko)"]
        VAL["UTF-8, BOM 및 제어 바이트 검증기 (internal/span)"]
    end

    subgraph CompilerLayer["단일 패스 좌표 및 컴파일러 파이프라인"]
        CUR["CRLF 인식 커서 (행, UTF-8 룬 열, 바이트 오프셋)"]
        CORE["접미사 분리 렉서 및 미바인딩 표면 파서"]
    end

    subgraph OutputLayer["1:1 파일 좌표 출력"]
        OUT["진단, 미바인딩 표면 AST 및 Spec IR 스팬"]
    end

    FILE -->|"원본 UTF-8 바이트"| VAL
    VAL -->|"잘못된 UTF-8 / BOM / 제어 문자 (E001)"| OUT
    VAL -->|"검증된 바이트 슬라이스"| CUR
    CUR -->|"정확한 Position{Line, Column, Offset}"| CORE
    CORE -->|"빈 파일 (E002) 또는 1:1 SourceSpan"| OUT
```

### 행, 열, 바이트 오프셋 상세 워크스루 (`spec/worker.cflko`)

표준 명세 파일 `spec/worker.cflko`(총 `429` UTF-8 바이트, 총 `14`행, LF 개행):

```text
행  | 바이트 | .cflko 파일 내용 (spec/worker.cflko)
----+--------+-------------------------------------------------------------------------
L01 | 000    | 용어 정의:
L02 | 015    | - 상태 `Status`: {`대기`, `실행중`, `중단됨`}
L03 | 071    | - 필드 `timeout`: 자연수
L04 | 101    | - 필드 `status`: `Status`
L05 | 129    |
L06 | 130    | 초기 상태:
L07 | 145    | - `status`는 `대기`여야 한다.
L08 | 182    | - `timeout`은 0이어야 한다.
L09 | 216    |
L10 | 217    | 규칙 R1:
L11 | 228    | 만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.
L12 | 334    |
L13 | 335    | 불변식 I1:
L14 | 349    | 만약 [`status`가 `중단됨`이면], `timeout`은 30을 초과해야 한다.
```

한글 음절은 유니코드 룬 `1`개당 UTF-8 `3`바이트이고 ASCII 문자는 `1`바이트이므로 `spec/worker.cflko` 위에서 `Column`과 `Offset`은 다음과 같이 직접 계산됩니다.

1. **열거형 variant `` `대기` `` (`L02`, 행 시작 바이트 `15`):** 접두 문자열 ``"- 상태 `Status`: {"`` (`16`룬, `20`바이트) → `Start = {Line: 2, Column: 17, Offset: 35}`, `End = {Line: 2, Column: 21, Offset: 43}` (`8`바이트: 백틱 `2` + 한글 `2 × 3`바이트).
2. **`규칙 R1`의 `` `timeout` `` (`L11`, 행 시작 바이트 `228`):** 접두 문자열 `"만약 ["` (`4`룬, `8`바이트) → `Start = {Line: 11, Column: 5, Offset: 236}`, `End = {Line: 11, Column: 14, Offset: 245}`.
3. **`규칙 R1`의 `` `중단됨` `` (`L11`, 행 시작 바이트 `228`):** 접두 문자열 ``"만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 "`` (`41`룬, `67`바이트) → `Start = {Line: 11, Column: 42, Offset: 295}`, `End = {Line: 11, Column: 47, Offset: 306}`.

---

## 4. 어휘 모델과 금지어 사전

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/token`, `internal/lexer`)

한국어 고유어 형용사(`같다`, `다르다`, `크다`)와 달리 **한자어·명사 기반 `하다` 동사(`<어간> + 하-`)와 `이다/아니다` 서술격은 어간 불규칙 변형이 전혀 없습니다.** `cflko`는 이 규칙성을 활용해 닫힌 어미 테이블만 분리하고 앞의 어간(`변경`, `유지`, `초과`, `반환`, `거부`, `이상`, `이하`, `미만` 등)을 열린 `SYMBOL`로 추출함으로써 도메인 예약어 없이 형태소 분석기 없는 토큰화를 달성합니다.

### 핵심 어휘 스캔 규칙

1. **백틱 피연산자 식별자 격리 (`IDENT`):** 도메인 타입·필드·variant 피연산자는 단일 행 ASCII 백틱으로 감싸며 미닫힘 시 `CFL-E101`, 빈 백틱은 `CFL-E102`를 방출합니다.
2. **행 주석 (`# ...`) 및 3조건 개행 (`NL`) 축약:** 백틱·문자열 밖 `#` 주석을 제거하고, (1) `{...}`/`[...]` 깊이 `> 0`, (2) 직전 비주석 토큰이 `,` 또는 `V_CONT`(`<어간>하고`), (3) 현재 `.cflko` 파일에서 아직 방출된 선행 토큰이 없거나 직전 방출 토큰이 이미 `NL`일 때 개행을 억제합니다.
3. **부호 있는 정수 리터럴 vs 불릿:** `-` 뒤 숫자가 아니면 `DASH`, `-?[0-9]+`는 `INT_LIT`.
4. **닫힌 활용·양태 어미 분리 (`CFL-E104` vs `CFL-E201` 충돌 해소):**
   - **피연산자 직후 부착 조사·서술격 (최장 일치):**
     - 부정 서술격: `(이|가) 아니어야 한다`(`COP_MOD_NEG`), `(이|가) 아니면`(`COP_COND_NEG`), `(이|가) 아니다`(`COP_DECL` → Pass 2 `CFL-E201`).
     - 긍정 서술격: `(이어야|여야) 한다`(`COP_MOD_POS`), `일 수 있다`(`COP_MOD_MAY`), `이면|면`(`COP_COND_POS`), `이다`(`COP_DECL` → Pass 2 `CFL-E201`).
     - 격조사: `으로|로`(`PART_DIR`), `이|가`(`PART_SUBJ`), `은|는`(`PART_TOPIC`), `을|를`(`PART_OBJ`), `와|과`(`PART_COM`).
   - **독립 활용 서술구 (비어 있지 않은 한글 `<어간>` + 닫힌 어미):**
     - **무조사 `value_expr` 직후(`AfterValueExpr`) 우선 매칭 (명사 오탐 및 `이하면` 충돌 방지):** 섹션 5 EBNF에서 조사가 결합되지 않은 단독 `value_expr` 토큰(`IDENT`, `INT_LIT`, `BOOL_LIT`, `STR_LIT`) 직후에 독립 한글 어절이 오는 위치는 **`value_expr , NOM_*` 명사+서술격 슬롯이 유일**하며, 반대로 `V_*` 동사구는 항상 조사(`PART_*`) 뒤에 오고 헤더·선언부 `SYMBOL`은 `BOF`/`NL`/`DASH`/`COLON`/`SYMBOL` 뒤에 옵니다. 따라서 스캐너는 다음과 같이 분기합니다.
       1. **직전 방출 토큰이 무조사 `value_expr`인 경우 (`AfterValueExpr`):** `V_*` 동사 어미보다 **`NOM_*` 명사-서술격 어미 테이블**을 최장 일치로 먼저 적용합니다 — `<어간>(이|가) 아니어야 한다`(`NOM_MOD_NEG`), `<어간>(이어야|여야) 한다`(`NOM_MOD_POS`), `<어간>일 수 있다`(`NOM_MOD_MAY`), `<어간>(이|가) 아니면`(`NOM_COND_NEG`), `<어간>(이면|면)`(`NOM_COND_POS` — ``30 이하면``을 `V_COND` `"이" + "하면"`이 아닌 `Stem: "이하"`로 정확히 분석), `<어간>(이|가) 아니다` | `<어간>이다`(`NOM_DECL` → Pass 2 `CFL-E201`, 예: ``30 이상이다`` / ``30 이상이 아니다``).
       2. **그 외 모든 위치:** 동사 양태·평서형·연결·조건 어미(`<어간>해야 한다` `V_MOD_MUST`, `<어간>하지 않아야 한다` `V_MOD_MUST_NOT`, `<어간>할 수 있다` `V_MOD_MAY`, `<어간>하는 것을 권장한다` `V_MOD_SHOULD`, 비양태 평서형 포착 `<어간>한다` `V_DECL` → Pass 2 `CFL-E201`, `<어간>하고` `V_CONT`, `<어간>하면` `V_COND`)를 최장 일치로 먼저 매칭한 뒤, 다어절 `NOM_*` 구문(`<어간>(이|가) 아니어야 한다`, `<어간>(이어야|여야) 한다`, `<어간>일 수 있다`, `<어간>(이|가) 아니면`, `<어간>(이|가) 아니다`) 및 `<어간>이면`(`NOM_COND_POS`)을 매칭합니다. 단일 어절 `<어간>이다`와 `<어간>면`을 `AfterValueExpr`에서만 활성화함으로써 ``- 필드 `sensor`: 라이다``나 ``- 필드 `view`: 화면`` 같은 헤더·선언부 명사가 잘못 분리되는 오탐을 원천 차단합니다.
5. **비예약 구조 `SYMBOL` 및 역할 주어 분리:**
   - `참`/`거짓`은 `BOOL_LIT`, 논리 키워드 `만약`(`KW_IF`)·`그리고`(`KW_AND`)·`또는`(`KW_OR`)은 코어 토큰으로 매칭합니다.
   - 그 외 금지어 필터를 통과한 독립 한글 단어는 비예약 `SYMBOL`로 토큰화하며(`용어`, `정의`, `초기`, `상태`, `규칙`, `불변식`, `필드`, `자연수`), 절의 주어 자리에서 `은/는/이/가`로 끝나는 비백틱 단어(`시스템은`, `서버는`)는 `<역할 SYMBOL> + PART_TOPIC/PART_SUBJ`로 분리합니다.

### v0.1 토큰 분류표 (템플릿 비종속 코어)

| 분류 | 토큰 종류 | 표면형 / 패턴 | 페이로드 및 역할 |
| :--- | :--- | :--- | :--- |
| **논리 골격** | `KW_IF`, `KW_AND`, `KW_OR` | `만약`, `그리고`, `또는` | 코어 조건 및 불리언 연산자 |
| **조항 ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (`R1`, `I1`, `SAFE_01`) | 블록 헤더의 선택적 대문자 조항 식별자 |
| **피연산자 식별자** | `IDENT` | `` `[^`\r\n]+` `` (`` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | 백틱으로 격리된 도메인 타입·필드·variant 피연산자 |
| **구조 심볼** | `SYMBOL` | 비백틱 한글 단어 (`용어`, `정의`, `필드`, `자연수`, `시스템`) | 미바인딩 폼 태그, 타입 심볼, 역할 주어 |
| **스칼라 리터럴** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | 부호 있는 정수, 불리언, UTF-8 문자열 상수 |
| **격조사** | `PART_SUBJ`, `PART_TOPIC`, `PART_OBJ`, `PART_DIR`, `PART_COM` | `이`\|`가`, `은`\|`는`, `을`\|`를`, `으로`\|`로`, `와`\|`과` | SOV 논항 역할을 결정하는 격 표지 |
| **동사 활용구** | `V_COND`, `V_CONT`, `V_MOD_MUST`, `V_MOD_MUST_NOT`, `V_MOD_MAY`, `V_MOD_SHOULD`, `V_DECL` | `<어간>하면`, `<어간>하고`, `<어간>해야 한다`, `<어간>하지 않아야 한다`, `<어간>할 수 있다`, `<어간>하는 것을 권장한다`, `<어간>한다` | 추출된 `Stem`(`변경`, `유지`, `초과`, `반환`...) + 양태 |
| **명사-서술격 활용구** | `NOM_COND_POS`, `NOM_COND_NEG`, `NOM_MOD_POS`, `NOM_MOD_NEG`, `NOM_MOD_MAY`, `NOM_DECL` | `<어간>(이면\|면)`, `<어간>(이\|가) 아니면`, `<어간>(이어야\|여야) 한다`, `<어간>(이\|가) 아니어야 한다`, `<어간>일 수 있다`, `<어간>이다`\|`<어간>(이\|가) 아니다` | 추출된 관계 명사 `Stem`(`이상`, `이하`, `미만`...) + 양태/극성 |
| **부착 서술격** | `COP_COND_POS`, `COP_COND_NEG`, `COP_MOD_POS`, `COP_MOD_NEG`, `COP_MOD_MAY`, `COP_DECL` | `이면`\|`면`, `(이\|가) 아니면`, `(이어야\|여야) 한다`, `(이\|가) 아니어야 한다`, `일 수 있다`, `이다`\|`(이\|가) 아니다` | `value_expr` 직후 결합 서술격 |
| **문장부호** | `COLON`, `DASH`, `LBRACE`, `RBRACE`, `LBRACK`, `RBRACK`, `COMMA`, `DOT`, `NL` | `:`, `-`, `{`, `}`, `[`, `]`, `,`, `.`, `\n` | 구조적 블록·집합·가드·문장 구분자 |

### 금지 모호어 스캔 우선순위 및 사전 (`CFL-E103`)

`SYMBOL` 및 활용 어미 매칭 전에 (1) 다어절 금지어 최장 일치(`포함하되 이에 국한되지 않고`, `가능한 한`, `필요에 따라`, `상황에 따라`, `일정 시간`, `필요 시`, `잠시 후`)와 (2) 조사 분리 어간 매칭(`적절히`, `적절하게`, `빠르게`, `신속히`, `충분히`, `안전하게`, `정상적으로`, `가급적`, `예외적으로`, `곧`, `즉시`, `나중에`, `주기적으로`, `등`, `기타`, `외`, `따위`, `약`, `대략`, `거의`, `대부분`, `수십`, `수백`)을 실행해 `CFL-E103`을 방출합니다.

---

## 5. v0.1 미바인딩 표면 문법과 한국어 양태

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/ast`, `internal/parser`)

블록 태그·선언 태그·타입명·역할 주어·동사/비교 어간이 모두 `SYMBOL`로 일반화되므로, 전체 `v0.1` `.cflko` 언어는 단일 `ParseFile` 진입점을 갖는 **하나의 간결한 템플릿 비종속 문맥 자유 문법**으로 귀결됩니다.

### v0.1 미바인딩 표면 EBNF 문법

```ebnf
(* 통합 .cflko 파일 진입점: 라벨형 블록 및 최상위 항목 수용 *)
spec_file        = { NL } , file_item , { { NL } , file_item } , { NL } ;
file_item        = block_node | body_item ;

(* 1. 일반화된 라벨형 블록: 예 "용어 정의:", "초기 상태:", "규칙 R1:", "사전 조건 P1:" *)
block_node       = symbol_phrase , [ CLAUSE_ID | IDENT ] , COLON , NL ,
                   body_item , { body_item } ;
symbol_phrase    = SYMBOL , { SYMBOL } ;
body_item        = decl_item | bullet_clause | clause_stmt ;

(* 2. 일반화된 선언 항목: 예 "- 상태 `Status`: {...}", "- 필드 `timeout`: 자연수" *)
decl_item        = DASH , symbol_phrase , IDENT , COLON , decl_spec , NL ;
decl_spec        = set_spec | IDENT | symbol_phrase | scalar_lit ;
set_spec         = LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;

(* 3. 통합 한국어 SOV 절 (단언, 불변식, 상태 전이, 의무절 공통) *)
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

(* 4. 조건 가드 및 비결합 불리언 조건 트리 *)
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

### 결정론적 LL(k) 분기 보장

1. **`block_node` vs `decl_item` vs `bullet_clause` vs `clause_stmt`:** `DASH`(`-`)로 시작하는 항목 중 `COLON`(`:`)을 포함하면 `decl_item`, 주어 조사(`subj_part`)와 마침표(`DOT`)로 끝나면 `bullet_clause`입니다. `DASH`로 시작하지 않는 항목 중 `COLON + NL`로 끝나는 헤더는 `block_node`, `DOT + NL`로 끝나는 문장은 `clause_stmt`이므로 도메인 예약어 없이도 유일한 파스 트리(`|trees| == 1`)가 보장됩니다.
2. **혼합 불리언 그룹화 강제:** `[ A 그리고 B 또는 C ]`는 유도 트리 0개(`CFL-E301`)로 거부됩니다.
3. **금지 양태 단일 서술 불변식 (`CFL-E205`):** `cont_pred`(`~하고`) 연쇄 뒤에 `V_MOD_MUST_NOT`(`~하지 않아야 한다`)이 결합되면 Pass 2에서 `CFL-E205`로 거부됩니다.

### 다이어그램 4: v0.1 템플릿 비종속 미바인딩 표면 AST 노드 (`internal/ast`)

```mermaid
flowchart TD
    FILE["FileAST (schema_version, file, items[], span)"]
    BLK["BlockNode (tag: Symbol, id: 선택, items[])"]
    DCL["DeclNode (tag: Symbol, name: Ident, spec: SetSpec | TypeSym | Lit)"]
    CLS["ClauseNode (bullet: bool, guard: 선택 CondExpr, subject, predicates[], modality)"]
    CND["CondExpr (And | Or | AtomicCond: VerbStem / RelStem / Copula)"]

    FILE --> BLK
    FILE --> DCL
    FILE --> CLS
    BLK --> DCL
    BLK --> CLS
    CND -->|"선택적 만약 [...] 가드"| CLS
```

### 규범적 `cflko ast` JSON 출력 스키마 (`v0.1`)

`cflko ast <file.cflko>`는 중간 컨테이너 래퍼 없이 최상위 `items` 슬라이스를 갖는 `*ast.FileAST`를 직렬화합니다(빈 슬라이스는 항상 `[]` 보장).

```go
package ast

import "github.com/routis819/cflko/internal/span"

type FileAST struct {
    SchemaVersion string          `json:"schema_version"` // "0.1.0"
    File          string          `json:"file"`
    Items         []ItemNode      `json:"items"`          // "kind": "block" | "decl" | "clause"
    Span          span.SourceSpan `json:"span"`
}
```

---

## 6. 표면 체커 파이프라인과 진단 및 자가 수리 루프

> **명세 등급:** 규범적 `v0.1` 표면 파이프라인 (`Passes 1–3`) + `v0.2`–`v0.4` 통합 진단 카탈로그

`v0.1`의 `cflko check`는 `.cflko` 파일 단위로 **소스 검증 및 Pass 1–3**(UTF-8/제어 바이트·빈 파일 검증, 어휘·어미 분리·금지어 린트, RFC 2119 양태·평서형 포착 린트, 미바인딩 표면 CFG 파싱)을 수행합니다. `v0.2`에서는 동일한 `CheckReport` JSON 엔벨로프 위에 **Pass 4a(`cflko/base` 기본 어휘 선점 및 `SymbolEnv` 타입 검사)**와 **Pass 4b(도메인 계약서 템플릿 블록·효과 검증 및 완결성/기저 평가)**가 순차 결합됩니다.

### 다이어그램 5: `v0.1` 표면 AST 패스(1–3)와 `v0.2` `cflko/base`·템플릿 평가 패스(4) 연결

```mermaid
flowchart TD
    IN["검증된 UTF-8 .cflko 소스 바이트 (CFL-E001..E002)"]

    subgraph V01Surface["v0.1 템플릿 비종속 표면 체커 (Passes 1-3)"]
        P1["Pass 1: 렉서, # 주석, NL 축약, 어미 분리 및 금지어 린트 (E1xx)"]
        P2["Pass 2: 양태, V_DECL/NOM_DECL/COP_DECL 포착, 마침표, 괄호 및 E205 린트 (E2xx)"]
        P3{"Pass 3: 블록 복구 미바인딩 표면 CFG 파서 (E3xx)"}
    end

    subgraph V02Eval["v0.2 cflko/base 어휘집 및 계약서 템플릿 평가기 (Pass 4)"]
        P4A["Pass 4a: cflko/base 기본 어휘 바인딩 및 SymbolEnv 타입 검사 (E4xx)"]
        P4B["Pass 4b: 도메인 템플릿 블록/효과 게이트 및 완결성/기저 평가 (E202, E5xx)"]
    end

    UAST["미바인딩 표면 AST (FileAST / cflko ast)"]
    OUT["파일 좌표 기반 CheckReport JSON / 텍스트"]

    IN --> P1
    P1 -->|"토큰 + CFL-E1xx"| P2
    P2 -->|"토큰 + CFL-E2xx"| P3
    P3 -->|"trees == 0 또는 >= 2"| OUT
    P3 -->|"trees == 1"| UAST
    UAST --> P4A
    P4A --> P4B
    P4B --> OUT
```

### 규범적 `CFL-E*` 진단 코드 카탈로그

| 코드 | 단계 / 마일스톤 | 심각도 | 요약 및 발생 조건 |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | 소스 (`v0.1`) | `error` | `.cflko` 파일 내 잘못된 UTF-8 바이트 시퀀스, 선행 UTF-8 BOM, 단독 `\r`, 또는 허용되지 않은 ASCII 제어 문자. |
| `CFL-E002` | 소스 (`v0.1`) | `error` | 비주석 토큰이 `0`개인 빈 `.cflko` 파일, 또는 `*.cflko` 파일이 `0`개인 `ContractPackage` 디렉터리. |
| `CFL-E101` | Pass 1 (`v0.1`) | `error` | 행 끝까지 닫히지 않은 백틱 식별자 또는 문자열 리터럴. |
| `CFL-E102` | Pass 1 (`v0.1`) | `error` | 빈 백틱 식별자 (```` `` ````). |
| `CFL-E103` | Pass 1 (`v0.1`) | `error` | 금지된 모호·재량·열린 열거 표현 탐지 (`적절히`, `빠르게`, `등이`, `필요 시` 등). |
| `CFL-E104` | Pass 1 (`v0.1`) | `error` | 인식할 수 없는 문자 또는 잘못된 숫자·문장부호 시퀀스. |
| `CFL-E201` | Pass 2 (`v0.1`) | `error` | 비양태 평서형 토큰(`V_DECL` `<어간>한다`, `NOM_DECL` `<어간>이다`/`<어간>(이\|가) 아니다`, 또는 `COP_DECL` `~이다`/`~아니다`)으로 문장 종결. |
| `CFL-E202` | Pass 4b (`v0.2`) | `error` | 순수 단언 블록(`cflko/base`의 `불변식` 또는 `state-machine/v1`의 `초기 상태`)에 허용/권고 양태(`MAY` 또는 `SHOULD`) 사용. |
| `CFL-E203` | Pass 2 (`v0.1`) | `error` | 절 문장 끝 마침표(`.`) 누락. |
| `CFL-E204` | Pass 2 (`v0.1`) | `error` | `.cflko` 파일 내부 `{`/`}` 또는 `[`/`]` 괄호 불균형. |
| `CFL-E205` | Pass 2 (`v0.1`) | `error` | 다중 서술 연쇄(`~하고`)와 금지 양태 `MUST_NOT`(`~하지 않아야 한다`) 결합. |
| `CFL-E301` | Pass 3 (`v0.1`) | `error` | 미바인딩 표면 CFG 구문 오류(`0`개 유도), 백틱 없는 피연산자·`만약 [...]` 누락·비괄호 혼합 `그리고`/`또는` 포함. |
| `CFL-E302` | Pass 3 (`v0.3-ext`) | `error` | 구조적 모호성(일반화 SPPF 모드에서 `>= 2`개 파스 트리); `candidates` 제공. |
| `CFL-E401` | Pass 4a (`v0.2`) | `error` | 타입·필드·`CLAUSE_ID` 중복(파일 간 충돌 시 `related` 스팬 포함), variant 중복, variant/필드명 충돌, 또는 `cflko/base` 선점 심볼 재정의 시도. |
| `CFL-E402` | Pass 4a (`v0.2`) | `error` | 활성 `SymbolEnv` 내 미선언 `필드`, `상태`/`열거형` 타입, 기본 타입 심볼, 또는 역할 주어 참조. |
| `CFL-E403` | Pass 4a (`v0.2`) | `error` | 대상/주어 필드의 선언 `상태`/`열거형` 타입에 존재하지 않는 열거형 variant. |
| `CFL-E404` | Pass 4a (`v0.2`) | `error` | 타입 또는 `cflko/base`·템플릿 동사 격틀 불일치(열거형 수치 비교, 필드 타입 불일치, `Nat` 음수 리터럴, `변경`의 `으로/로` 누락 등). |
| `CFL-E405` | Pass 4a (`v0.2`) | `error` | 단일 원자 서술 연쇄에서 동일 대상 `필드` 중복 갱신/유지. |
| `CFL-E501` | 패키지 (`v0.2`) | `error` | 누락되거나 잘못된 `contract.yaml` 메타데이터, 미정의 템플릿 ID, 또는 패키지 간 `imports` 순환 의존성. |
| `CFL-E502` | Pass 4b (`v0.2`) | `error` | 미등록/비허용 블록·선언 태그(`용어정의` 오타, `glossary/v1` 내 `불변식` 등), 블록 바깥 최상위 항목, 순수 단언 블록 내 `Mutate` 동사(`변경`/`유지`) 사용, 미바인딩 동사(`설정`), `CLAUSE_ID` 누락. |
| `CFL-E503` | 템플릿 (`v0.2`) | `error` | 템플릿 완결성 위반(`초기 상태`에서 선언된 `필드`의 구체 리터럴 등식 초기화 누락 또는 중복 초기화). |
| `CFL-E504` | 평가 (`v0.2`) | `error` | 기저 조건 또는 규칙 일관성 위반(구체 `초기 상태`가 `불변식`을 위반하거나 정규화 동치 가드 `MUST` 규칙 충돌). |
| `CFL-E601` | 에미터 (`v0.4`) | `error` | 대상 정형 검증 에미터가 `SpecIR` 계약의 필수 언어 Capability를 지원하지 않음. |

### 구조화 진단 JSON 엔벨로프 스키마 및 예시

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
    Diagnostics []Diagnostic `json:"diagnostics"` // 항상 non-null (유효 시 [])
}
```

`spec/worker.cflko` 11행의 ``만약 [`timeout`이 30을 초과하면], 시스템은 빠르게 `status`를 `중단됨`으로 변경한다.`` 진단 예시(`변경한다`는 Pass 1에서 `V_DECL{Stem: "변경"}`으로 토큰화된 뒤 Pass 2에서 `CFL-E201`로 보고됨):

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

### 다이어그램 6: 결정론적 LLM 자가 수리 루프

```mermaid
sequenceDiagram
    participant H as "인간 이해관계자"
    participant A as "LLM 명세 에이전트"
    participant C as "cflko check / eval --format json"
    participant IR as "cflko ir (v0.3 Spec IR)"

    H->>A: "1단계: 자연어 한국어로 도메인 요구사항 합의"
    A->>C: "2단계: 초안 .cflko 파일 또는 ContractPackage 검증"
    loop "valid == true가 될 때까지 반복"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "rule_code와 hint에 따라 .cflko SourceSpan 정밀 패치"
        A->>C: "결정론적 재검증 실행"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "3단계: 검증된 한국어 .cflko 계약 및 용어 변경분 제시"
    alt "사람이 R1 또는 I1 반려"
        H-->>A: "반려 조항 ID 피드백 전달"
        A->>C: "계약 수정 후 검증 루프 재진입"
    else "사람이 계약 승인"
        H->>IR: "4단계: 평가 완료 ContractPackage를 JSON Spec IR로 로어링"
        IR-->>H: "결정론적 Spec IR v0.1.0 산출물"
    end
```

---

## 7. 다중 파일 계약 패키지와 Base 어휘집 및 템플릿 평가

> **명세 등급:** `v0.2` 아키텍처 청사진 (`internal/types`, `internal/pkg`, `internal/template`, `internal/eval`)

`v0.2`는 `1..N`개 `.cflko` 파일의 미바인딩 표면 AST를 타입과 완결성이 모두 검증된 **`EvaluatedContract`**로 변환합니다. 모든 계약서 템플릿이 기본 타입·수리 비교·심볼 선언·상태 변이를 매번 처음부터 정의하는 대신, `v0.2`는 Scheme의 표준 라이브러리 `(scheme base)`와 도메인 매크로 관계처럼 심볼 바인딩을 두 계층으로 분리합니다.

1. **`cflko/base` 선점 기본 어휘집 (`internal/types`):** 보편 원시 타입(`자연수`, `정수`, `불리언`, `문자열`), 수치 비교 서술(`초과`, `이상`, `이하`, `미만`), 코어 온톨로지 선언 폼(`용어 정의`, `상태`/`열거형`, `필드`), 코어 상태 변이 연산(`변경`, `유지`), 표준 순수 불변 단언 폼(`불변식 <CLAUSE_ID>:`)을 **재정의 불가능한(No-Shadowing) 전역 의미**로 선점합니다.
2. **분기형 도메인 계약서 템플릿 (`internal/template` + `internal/eval`):** `cflko/base`를 자동 상속한 뒤 양식별 블록 구성, 블록별 효과 권한(`PureAssert` vs `Mutate`), 행위자 역할, 도메인 고유 동사, 완결성·일관성 규칙(`glossary/v1`, `state-machine/v1`, 향후 `api-contract/v1` 등)만 선언적으로 얹습니다.

### 다이어그램 7: 다중 파일 `ContractPackage`, `cflko/base` 어휘집 및 템플릿 분기 (`v0.2`)

```mermaid
flowchart TD
    subgraph SharedPkg["공유 용어집 패키지 (common/contract.yaml: glossary/v1)"]
        G1["common/glossary.cflko (미바인딩 표면 AST)"]
    end

    subgraph ShardedPkg["분할 작성된 서비스 ContractPackage (contract.yaml: state-machine/v1)"]
        F1["00-model.cflko (표면 AST: 용어 정의 및 초기 상태)"]
        F2["01-checkout.cflko (표면 AST: 규칙 R1..R4)"]
        F3["02-refund.cflko (표면 AST: 규칙 R5..R7)"]
        F4["99-invariants.cflko (표면 AST: 불변식 I1..I3)"]
    end

    UNI["패키지 로더 및 사전순 샤드 통합기 (internal/pkg)"]
    BASE["cflko/base 기본 어휘집 및 SymbolEnv 타입 검사기 (internal/types)"]
    T_GLOS["glossary/v1 템플릿 (용어 정의 전용)"]
    T_SM["state-machine/v1 템플릿 (초기 상태, 규칙, 시스템)"]
    T_API["향후 api-contract/v1 템플릿 (입력/출력, 사전/사후 조건)"]
    EVAL["완결성 및 구체 기저 조건 평가기 (internal/eval)"]
    BND["EvaluatedContract (v0.3 Spec IR 로어링 준비 완료)"]

    G1 -->|"비순환 imports DAG"| BASE
    F1 --> UNI
    F2 --> UNI
    F3 --> UNI
    F4 --> UNI
    UNI --> BASE
    BASE --> T_GLOS
    BASE --> T_SM
    BASE -.->|"향후 분기"| T_API
    T_GLOS --> BND
    T_SM --> EVAL
    EVAL --> BND
```

### 패키지 판별 규칙, 무의존성 `contract.yaml` 문법 및 디렉터리 구분

1. **다중 파일 `ContractPackage` 디렉터리 vs 일반 `.cflko` 폴더 판별:**
   - 디렉터리 `<dir>`는 **`<dir>/contract.yaml` 파일이 존재하는 경우에만** 하나의 통합 `ContractPackage`로 취급됩니다. `internal/pkg`는 `<dir>` 직속 `*.cflko` 파일 전체를 결정론적 **UTF-8 파일명 사전순**(`00-model.cflko`, `01-checkout.cflko`, ...)으로 읽어 하나의 패키지로 병합합니다(`<dir>` 내 `*.cflko` 파일이 `0`개이면 `CFL-E002`).
   - `contract.yaml`이 없는 일반 디렉터리(예: `testdata/valid/`)에 `cflko check <dir>`를 실행하면 하위 `*.cflko` 파일을 재귀 탐색(숨김 `.` 폴더 제외)하여 각 파일을 **독립된 `N = 1` 단위**로 검사하므로 의도치 않은 파일 간 심볼 충돌이 발생하지 않습니다. 반면 `contract.yaml`이 없는 디렉터리에 `cflko eval <dir>`, `cflko ir <dir>`, `cflko emit ... <dir>`를 실행하면 `CFL-E501`을 방출합니다.
   - 단일 파일 실행(`cflko eval spec/worker.cflko`)은 기본값 `contract: "main"`, `template: "state-machine/v1"`(`--template <id>`로 재정의 가능)을 갖는 `N = 1` `ContractPackage`로 래핑됩니다.
2. **무의존성 `contract.yaml` 메타데이터 서브셋:**
   - 외부 런타임 의존성 0개 원칙을 유지하기 위해 `internal/pkg`는 `contract: <문자열>`, `template: <문자열>`, `imports:`(인라인 `[경로1, 경로2]` 또는 `- 경로` 목록 및 `#` 주석)만 지원하는 결정론적 행 단위 서브셋 파서를 내장합니다. 임포트 경로는 현재 `contract.yaml` 디렉터리 기준 상대 경로로 해석되며 비순환 DAG(`CFL-E501`, `SHA-256` 캐시)로 로드됩니다.

### `cflko/base` 선점 어휘 범위 vs 도메인 계약서 템플릿 고유 범위

모든 계약서 템플릿은 `cflko/base`를 자동 상속하며, **`cflko/base` 선점 심볼을 다른 의미나 상충하는 격틀로 재정의·섀도잉할 수 없습니다(`CFL-E401`)**:

| 계층 및 역할 | 선점 / 바인딩 어휘 | 고정 의미, 격틀 및 효과 규칙 |
| :--- | :--- | :--- |
| **`cflko/base` 기본 타입** *(전역 불변)* | `자연수`(`Nat`, $\ge 0$), `정수`(`Int`), `불리언`(`Bool`), `문자열`(`String`) | `types.NewBaseEnv()`에 사전 등록되어 모든 템플릿에서 재선언 없이 동일 의미로 사용. |
| **`cflko/base` 비교 서술** *(전역, `EffectPureAssert`)* | 동사형: `초과`(`>`, `[을/를]`)<br/>명사형: `이상`(`>=`), `이하`(`<=`), `미만`(`<`)<br/>*(+ 부착 서술격 `==`, `!=`)* | 수치 도메인(`Nat`/`Int`)과 격틀을 `internal/types`에 한 번 고정하여 모든 템플릿의 `CondExpr`·단언문 타입 검사를 단일화(`CFL-E404`). |
| **`cflko/base` 선언 코어** *(Scheme `define` 대응)* | 블록: `용어 정의`<br/>선언 태그: `상태`, `열거형`, `필드` | `*types.SymbolEnv` 구축 규칙 고정(`열거형`은 비상태기계 템플릿에서도 자연스럽게 읽히도록 제공하는 유한 집합 `{...}` 동의 태그). 서로 다른 열거형 간 variant 이름 공유 허용; 우변 `IDENT`는 선언된 `필드`(`CFL-E404`)를 먼저 조회한 뒤 좌변 열거형 variant(`CFL-E403`)를 조회. |
| **`cflko/base` 변이 코어** *(Scheme `set!` 대응, `EffectMutate`)* | `변경`(`을/를` 대상 `필드` + `으로/로` 값 → `set`),<br/>`유지`(`을/를` 대상 `필드` → `keep`) | 격틀·타입 호환성(`CFL-E404`)·단일 절 내 대상 필드 중복 갱신 금지(`CFL-E405`)는 `cflko/base`가 선점하고, *어느 블록에서 `EffectMutate`를 허용할지*만 각 템플릿이 게이팅(`CFL-E502`). |
| **`cflko/base` 표준 불변식 폼** *(선택 채택 블록, `EffectPureAssert`)* | `불변식 <CLAUSE_ID>:` | 순수 단언 의미(대문자 `CLAUSE_ID` 필수, `MAY`/`SHOULD` 금지 `CFL-E202`, `~하고` 연쇄 및 `EffectMutate` 동사 금지 `CFL-E502`)를 선점하며 템플릿별로 허용/필수 여부 선택. |
| **도메인 템플릿 고유 어휘** *(템플릿별 분기)* | **`glossary/v1`:** `용어 정의`만 허용(`불변식` 및 `EffectMutate` 금지)<br/>**`state-machine/v1`:** `초기 상태`, `규칙 <CLAUSE_ID>:`, 기본 역할 주어 `시스템` 추가<br/>*(향후 **`api-contract/v1`**: `- 입력`/`- 출력`, `사전/사후 조건`, `반환` 추가)* | 양식별 블록 구성, 블록별 효과 게이트, 행위자 역할, 도메인 고유 동사, 완결성·일관성 의무를 정의(`CFL-E502`–`CFL-E504`). |

### 2단 의미 검증 절차 (`cflko/base` → `state-machine/v1` 및 `glossary/v1`)

1. **Pass 4a — `cflko/base` 선점 바인딩 및 `SymbolEnv` 타입 검사 (`internal/types`, `CFL-E401`–`CFL-E405`):**
   - `types.NewBaseEnv()`를 루트로 하여 임포트된 `glossary/v1` 심볼을 부모 `*types.SymbolEnv`에 적재한 뒤, 현재 패키지의 `용어 정의` 선언(`상태`/`열거형`은 `SetSpec` 필수, `필드`는 유효한 타입 참조 필수; 중복 이름 및 `cflko/base` 섀도잉은 `CFL-E401`)을 등록합니다.
   - 모든 `CondExpr` 가드, `cflko/base` 비교 서술(`초과`, `이상`, `이하`, `미만`, 서술격 `==`/`!=`), `cflko/base` 변이 서술(`변경`, `유지`)의 타입과 격틀을 검증하고 각 서술에 의미 효과(`EffectPureAssert` vs `EffectMutate`)를 태깅하며 동일 연쇄 내 대상 `필드` 중복을 거부합니다(`CFL-E405`).
2. **Pass 4b — 도메인 템플릿 블록/효과 게이트 및 완결성 평가 (`internal/template` + `internal/eval`, `CFL-E202`, `CFL-E502`–`CFL-E504`):**
   - **블록 및 효과 게이트 (`CFL-E502`, `CFL-E202`):** `BlockNode` 바깥의 최상위 항목과 미등록/비허용 블록 태그(`"용어정의"` 오타 시 편집 거리 제안 제공)를 거부하고, `"규칙"`·`"불변식"`의 대문자 `CLAUSE_ID`(`R1`, `I1`)를 강제하며, 순수 단언 블록(`"초기 상태"`, `"불변식"`) 내 `MAY`/`SHOULD`(`CFL-E202`) 및 `EffectMutate` 동사(`변경`/`유지`, `CFL-E502`) 사용을 차단하고 `state-machine/v1` `"규칙"`의 기본 행위자 역할 `"시스템"`을 검증합니다(미선언 역할 주어는 `CFL-E402`, `"설정"` 등 미바인딩 동사 어간은 `CFL-E502`).
   - **구체 리터럴 완전 초기화 (`CFL-E503`):** `state-machine/v1` 패키지의 통합 `초기 상태`는 선언된 모든 `필드`를 정확히 1회씩 **구체 스칼라/열거형 리터럴 등식(`COP_MOD_POS` `==`)**으로 초기화해야 합니다.
   - **SMT 없는 결정 가능 `Init ⊨ Inv` 및 가드 충돌 평가 (`CFL-E504`):** 유일한 구체 초기 상태 $\sigma_0$에 모든 `불변식`을 O(1)로 대입 평가(`Init ⊨ Inv`)하고, `CondExpr`를 정규화(결합 `그리고`/`또는` 평탄화 및 교환 자식 정렬)해 동치 가드를 가진 두 `MUST` 규칙이 동일 필드를 서로 다른 값으로 갱신하는 충돌을 거부합니다.

---

## 8. 타입 Spec IR 스키마와 로어링

> **명세 등급:** `v0.3` 아키텍처 및 스키마 청사진 (`internal/ir`, `"schema_version": "0.1.0"`)

`v0.3`은 검증된 `*template.EvaluatedContract`를 **자족적(임포트 타입 인라이닝 완료) JSON Spec IR (`0.1.0`)**로 로어링합니다.

### 다이어그램 8: 타입 Spec IR 엔티티 스키마 (`v0.3`)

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

### 평가 완료 계약의 정규 Spec IR 로어링 규칙

1. **임포트된 `glossary/v1` 타입 인라이닝(Monomorphization):** `glossary/v1` 패키지에서 임포트되어 계약의 `fields`가 참조하는 모든 `상태`·`열거형` 선언은 원본 `.cflko` 파일 경로(`TypeDecl.span.file`)를 보존한 채 `SpecIR.types`(`kind: "state_enum"`)에 인라이닝되며, 기여한 용어집 및 샤드 `.cflko` 경로 전체가 사전순 `SpecIR.source_files[]`에 기록되어 백엔드가 단일 IR 파일만으로 완전 동작합니다.
2. **타입 및 연산자 정규화:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"`, `초과` → `">"`, `이상` → `">="`, `이하` → `"<="`, `미만` → `"<"`, 긍정 서술격 → `"=="`, 부정 서술격 → `"!="`, 부정 수치 조건·단언(`NOM_COND_NEG` / `NOM_MOD_NEG`) → `unary "not"`, `그리고` → `"and"`, `또는` → `"or"`.
3. **불변식 이중 부정 금지:** `InvariantDecl.consequent`에 이미 부정 극성이 완전히 반영되어 있으므로 에미터는 `modality == "MUST_NOT"`일 때 추가 부정을 적용하지 않고 `antecedent => consequent`를 그대로 평가합니다.
4. **규칙 종류·액션·Capability 및 빈 배열 직렬화:** `"MUST"`/`"MAY"` → `"transition"`, `"MUST_NOT"` → `"prohibition"`(`len(actions) == 1`), `"SHOULD"` → `"advisory"`; `"변경"` → `"set"`, `"유지"` → `"keep"`; 모든 빈 최상위 슬라이스는 `null`이 아닌 `[]`로 직렬화합니다.

### 전체 로어링 JSON Spec IR 예시 (`spec/worker.cflko`)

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

## 9. Go 패키지 구조와 CLI 명세 및 파스 포레스트 확장

> **명세 등급:** 규범적 `v0.1` Go 패키지·CLI 청사진 + `v0.2`–`v0.4` 패키지 경계

Go 구현은 `v0.1`–`v0.3` 전반에 걸쳐 **런타임 서드파티 의존성 0개**(`Go 1.24+`)를 유지합니다.

### 대상 저장소 및 Go 패키지 구조

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI 진입점, 서브커맨드 라우팅, 종료 코드 디스패치
├── internal/
│   ├── span/                # [v0.1] Position, SourceSpan, UTF-8/BOM/제어 바이트 검증 및 CRLF 커서
│   ├── diag/                # [v0.1] Diagnostic, RelatedSpan, CheckReport, 텍스트/JSON 포매터
│   ├── token/               # [v0.1] 템플릿 비종속 Token Kind 열거형, 어미 테이블, 금지어 사전
│   ├── lexer/               # [v0.1] UTF-8 스캐너, # 주석, 3조건 NL 축약, 활용 어미 분리기
│   ├── ast/                 # [v0.1] 미바인딩 표면 AST (FileAST, BlockNode, DeclNode, ClauseNode, Symbol)
│   ├── parser/              # [v0.1] Pass 2 표면 린터 및 Pass 3 CFG 파서; [v0.3-ext] SPPF ParseForest
│   ├── checker/             # [v0.1] 단일 .cflko 파일 Pass 1-3 표면 체커 오케스트레이터
│   ├── types/               # [v0.2] cflko/base 기본 어휘집 (BaseEnv, 타입, 비교, define/set!) 및 SymbolEnv 검사기
│   ├── pkg/                 # [v0.2] ContractPackage 로더 (contract.yaml, *.cflko 샤드) 및 imports DAG
│   ├── template/            # [v0.2] cflko/base 기반 도메인 계약서 템플릿 분기 (glossary/v1, state-machine/v1)
│   ├── eval/                # [v0.2] 구체 Go 평가기 (Init ⊨ Inv 기저 검증 및 정규화 가드 충돌 탐지)
│   ├── ir/                  # [v0.3] EvaluatedContract -> 임포트 인라이닝 SpecIR v0.1.0 JSON 로어링
│   └── emit/                # [v0.4] Capability 협상기, SHA-256 드리프트 검사기, 정형 에미터
├── docs/
│   ├── design.md            # 통합 영문 아키텍처 및 기술 명세
│   └── design.ko.md         # 통합 한국어 아키텍처 및 기술 명세
├── testdata/
│   ├── valid/               # .cflko 미바인딩 표면 AST (v0.1) 및 ContractPackage (v0.2) 골든 픽스처
│   └── invalid/             # .cflko CFL-E0xx..E5xx 진단 골든 픽스처
├── go.mod
├── README.md
└── README.ko.md
```

**패키지 비순환 의존성 규칙:** `span` → `diag` → `token` → `lexer` → `ast` → `parser` → `checker` → `types` → `pkg` → `template` → `eval` → `ir` → `emit` → `cmd/cflko`.

### 마일스톤별 `cflko` CLI 서브커맨드 명세

| 서브커맨드 | 마일스톤 | 개요 및 주요 플래그 | 주요 소비자 |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | `.cflko` 파일 또는 디렉터리에 대해 소스 검증 및 Pass 1–3 표면/구문 검증 실행(`v0.2`에서는 `contract.yaml` 패키지 또는 `--template` 지정 시 Pass 4 자동 확장).<br/>플래그: `--format text\|json`, `--strict-warnings`, `--max-errors <n>` | LLM 구문 자가 수리 루프, CI 린트 게이트 |
| `cflko ast [flags] <file.cflko>` | **v0.1** | `<file.cflko>` 검증 및 Pass 1–3 수행 후 결정론적 `FileAST` JSON(`0.1.0`) 출력.<br/>플래그: `-o, --output <file>`, `--compact` | 표면 AST 골든 테스트, 템플릿 툴링 |
| `cflko version` | **v0.1** | `cflko` 바이너리 버전과 지원 표면 AST / Spec IR 스키마 버전 출력. | 툴링 및 CI 환경 확인 |
| `cflko eval [flags] <file-or-pkg-dir>` | **v0.2** | 단일 `.cflko` 파일 또는 `contract.yaml` `ContractPackage` 디렉터리(+ `imports`)를 로드해 계약서 템플릿 폼·동사 격틀 바인딩, `SymbolEnv` 타입 검사, 완전 초기화 및 `Init ⊨ Inv` 평가 실행.<br/>플래그: `--template <id>`, `--format text\|json`, `--strict-warnings` | 2·3단계 계약 검증 게이트 |
| `cflko ir [flags] <file-or-pkg-dir>` | **v0.3** | 전체 `cflko eval` 통과 시 임포트 타입이 인라이닝된 정규 JSON **Spec IR (`0.1.0`)** 출력.<br/>플래그: `-o, --output <file>`, `--compact` | 하위 검증 도구, v0.4 에미터 |
| `cflko emit --target <backend> [flags] <file-or-pkg-dir>` | **v0.4** | `SpecIR` 로어링 및 Capability 협상 후 백엔드 산출물 생성(`--check` 지정 시 덮어쓰지 않고 기존 산출물 드리프트만 검증).<br/>플래그: `--target <lean4\|quint\|contracts>`, `-o, --out-dir <dir>`, `--allow-advisory`, `--check` | 정형 검증 및 CI 드리프트 파이프라인 |

### 종료 코드 계약 및 직교적 SPPF 모호성 확장 (`v0.3-ext`)

- 종료 코드: `0`(유효 또는 `--check` 드리프트 없음), `1`(`CFL-E0xx`–`CFL-E5xx` 오류, 엄격 경고 또는 `--check` 드리프트 불일치), `2`(CLI/파일 I/O 오류), `3`(`CFL-E601` 백엔드 Capability 불일치).
- **직교적 SPPF 모호성 교정 (`v0.3-ext`):** 비괄호 혼합 `그리고`/`또는` 및 비괄호 `만약 <조건>,`을 허용하는 완화 초안 문법 위에서 최대 8개 이하의 정규화 대괄호 후보를 제시하는 Earley/SPPF 차트 파서(`CFL-E302`)는 `v0.3` `SpecIR` 및 `v0.4` 에미터 경로를 차단하지 않는 독립 확장으로 구현합니다.

---

## 10. 정형 검증 에미터와 Capability 협상

> **명세 등급:** 아키텍처 확장 계약 (`v0.4`, `internal/emit`)

### 묵시적 프레임 유지 조건 및 드리프트 검증

1. **묵시적 프레임 유지 (`s'.f = s.f`):** `state-machine/v1`의 전이 규칙 `actions[]`에서 `Action{kind: "set", target_field: f}`로 갱신되지 않은 모든 선언된 상태 `필드` `f`는 묵시적으로 이전 상태 값을 유지(`s'.f = s.f`)합니다. 명시적 `유지`(`Action{kind: "keep"}`)는 프레임 의도 문서화 및 순수 유지(stuttering) 규칙 작성을 가능하게 하면서 동일한 `s'.f = s.f` 등식으로 컴파일되어, Quint의 미할당 상태 변수 컴파일 오류와 Lean 4 `Step s s'`의 미언급 필드 임의 변경 문제를 동시에 방지합니다.
2. **다중 파일 드리프트 검증 (`cflko emit --check`):** 모든 생성 산출물 헤더에는 정렬된 `SpecIR.source_files[]` `.cflko` 파일 콘텐츠 전체의 `SHA-256` 다이제스트가 기록되며, `--check` 플래그는 메모리상 재생성 결과와 `--out-dir` 내 파일의 해시·바이트 일치 여부를 대조해 불일치 시 종료 코드 `1`을 반환합니다.

### 규범적 `Emitter` 인터페이스 및 Capability 매트릭스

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

| 언어 Capability | 유발 구문 | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` / `열거형` `{ ... }` 열거형 선언 | 지원 (`inductive`) | 지원 (sum / variant 타입) | 지원 (타입 열거형 상수) |
| `numeric_cmp` | `자연수` / `정수` 필드 및 비교 | 지원 (`Nat` / `Int` 술어) | 지원 (`int` + `Nat >= 0` 가드) | 지원 (수치 단언) |
| `state_machine` | `초기 상태`, `규칙` (`transition` / `prohibition`) | 지원 (`Init`, `Step` + 프레임, `ActionInv`) | 지원 (`action init`, `action step` + 프레임) | 지원 (전이 실행기 및 금지 검사) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | 지원 (`def Inv : State → Prop` + 보존 정리) | 지원 (`val inv : bool` 상태 불변식) | 지원 (전이 후 불변식 단언 훅) |
| `modal_may` | `~할 수 있다` (`MAY`) 규칙 | 지원 (관계형 `Step` 선언지) | 지원 (`any` 비결정론적 선택) | 지원 (허용 사후 상태 검증기) |
| `modal_should` | `~하는 것을 권장한다` (`SHOULD`) 규칙 | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | 지원 (비치명적 텔레메트리/경고 훅) |
| `unbounded_string` | `문자열` (`String`) 필드 선언 | 지원 (`String`) | **거부 (`CFL-E601`)** *(유한 도메인 제한 미설정 시)* | 지원 (임의 `string` 값) |
