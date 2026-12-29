# cflko 아키텍처 및 언어 설계 명세

> 🌐 [English](design.md) | **한국어**

> **문서 상태:** 구현 전 아키텍처 및 규범적 v0.1 기술 명세  
> **대상 Go 모듈:** `github.com/routis819/cflko` (Go)  
> **마일스톤 범위:** 규범적 `v0.1` AST 코어 + `v0.2` 다중 문서 계약서 템플릿, `v0.3` Spec IR (`0.1.0`), `v0.4` 정형 에미터 아키텍처 청사진

**cflko**는 한국어 기술 명세를 위한 문맥 자유 언어(CFL) 부분집합, 결정론적 AST 체커 및 계약서 템플릿 평가 툴체인입니다. 인간 이해관계자와 LLM 에이전트가 자연어 한국어 합의를 모호성 없는 **절/블록 표면 AST**로 정형화(`v0.1`)하고, **`1..N`개의 마크다운 문서를 계약서 템플릿에 맞춰 통합·평가**(`v0.2`)한 뒤, 평가된 계약을 정규 **Spec IR**로 직렬화(`v0.3`)하여 Lean 4, Quint 및 런타임 계약 테스트 산출물(`v0.4`)을 생성할 수 있게 합니다.

이 문서는 두 가지 엔지니어링 역할을 수행합니다.

1. **규범적 v0.1 구현 청사진 (섹션 3–6, 9):** 호스트-아일랜드 `SourceSpan` 좌표 계산식, 펜스 속성(`ignore`, `slot`), 백틱 식별자와 정규 단일 표면형 한국어 서술어·조사 기반 UTF-8 어휘 토큰화, 4대 재사용 절(Clause) AST 기본형과 이중 파서 진입점을 갖춘 형식 EBNF 문법, `SymbolEnv` 주입형 타입 검사, `CFL-E*` 진단 카탈로그, `v0.1` Go 패키지 및 CLI 명세(`cflko check`, `cflko ast`, `cflko extract`)를 확정합니다.
2. **아키텍처 확장 계약 (섹션 1–2, 7–8, 10):** 4단계 인간 참여형 신뢰 모델, `v0.2` 다중 문서 `ContractPackage` 통합 및 **계약서 템플릿 평가기**(`state-machine/v1`, `glossary/v1`), 평가 완료 계약을 직렬화하는 `v0.3` **타입 Spec IR (`0.1.0`)** 스키마와 선택적 SPPF 모호성 교정, `v0.4` Capability 협상 정형 에미터를 정의합니다.

---

## 목차

1. [워크플로와 신뢰 모델](#1-워크플로와-신뢰-모델)
2. [계층형 시스템 아키텍처](#2-계층형-시스템-아키텍처)
3. [컨테이너 추출과 SourceSpan 매핑](#3-컨테이너-추출과-sourcespan-매핑)
4. [어휘 모델과 금지어 사전](#4-어휘-모델과-금지어-사전)
5. [v0.1 형식 문법과 절 AST 기본형 및 한국어 양태](#5-v01-형식-문법과-절-ast-기본형-및-한국어-양태)
6. [파일 단위 체커 파이프라인과 Env 주입형 타입 검사](#6-파일-단위-체커-파이프라인과-env-주입형-타입-검사)
7. [다중 문서 계약 패키지와 템플릿 평가](#7-다중-문서-계약-패키지와-템플릿-평가)
8. [타입 Spec IR 스키마와 로어링](#8-타입-spec-ir-스키마와-로어링)
9. [Go 패키지 구조와 CLI 명세 및 파스 포레스트 확장](#9-go-패키지-구조와-cli-명세-및-파스-포레스트-확장)
10. [정형 검증 에미터와 Capability 협상](#10-정형-검증-에미터와-capability-협상)

---

## 1. 워크플로와 신뢰 모델

자연어 한국어 산문은 도메인 탐색 속도가 매우 빠르지만 주어 생략, 불리언 결합 범위 모호성, 마크다운 섹션 제목으로의 맥락 유출, 주관적 수식어(`적절히`, `빠르게`, `필요 시`)가 빈번합니다. 반대로 Lean 4나 Quint 같은 정형 언어로 직접 작성하면 모호성은 사라지지만 비개발자 도메인 리뷰어가 감사에서 배제됩니다.

`cflko`는 창의적 LLM 합성과 결정론적 AST·템플릿 검증, 인간 승인을 분리한 **4단계 인간 참여형 파이프라인**으로 이 딜레마를 해결합니다.

### 다이어그램 1: 4단계 인간 참여형 워크플로와 신뢰 경계

```mermaid
flowchart TD
    subgraph HumanZone["인간 이해관계자 신뢰 영역"]
        S1["1단계: 브레인스토밍 (자유로운 자연어 한국어 논의)"]
        S3{"3단계: 검토 및 승인 (감사 가능한 한국어 계약 패키지)"}
    end

    subgraph CompilerZone["LLM 에이전트 및 결정론적 컴파일러 영역"]
        S2Draft["2a단계: LLM이 1..N개 문서에 cflko 계약 아일랜드 작성"]
        S2Check{"2b단계: cflko AST 체커 (v0.1) 및 템플릿 평가기 (v0.2)"}
        S4IR["4a단계: 평가 완료 계약을 Typed Spec IR로 로어링 (v0.3)"]
        S4Emit["4b단계: Capability 검증 에미터 (v0.4 Lean 4 / Quint / 테스트)"]
    end

    S1 -->|"도메인 목표 및 엣지 케이스"| S2Draft
    S2Draft -->|"단일 마크다운 또는 다중 문서 패키지"| S2Check
    S2Check -->|"구조화된 JSON 진단 (CFL-E0xx..E5xx)"| S2Draft
    S2Check -->|"오류 0건, 유일 AST, 템플릿 완결성 충족"| S3
    S3 -->|"특정 조항 ID 반려 (R1 / I1)"| S1
    S3 -->|"계약 패키지 및 용어 정의 승인"| S4IR
    S4IR -->|"검증된 Spec IR v0.1.0"| S4Emit
```

### 단계별 책임과 신뢰 경계

| 단계 | 주체 | 입력 산출물 | 출력 산출물 | 신뢰 및 결정론 보장 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 브레인스토밍** | 사람 + LLM 에이전트 | 비공식 요구사항, 이슈 메모, 엣지 케이스 질의 | 자연어 한국어 논의 산문 | **비신뢰·모호 영역:** ```` ```cflko ```` 바깥 산문(및 ```` ```cflko ignore ```` 예시 블록)은 컴파일러에서 어떤 의미적 효력도 갖지 않습니다. |
| **2. 정형화** | LLM 에이전트 + `cflko check` / `cflko eval` | 자연어 한국어 합의 내용 | `1..N`개 마크다운 내 검증된 ```` ```cflko ```` 블록 | **기계 검증 구문·타입·템플릿 완결성:** `cflko check --format json`(`v0.1`) 및 템플릿 평가(`v0.2`)가 `valid: true`를 반환할 때까지 반복 수정합니다. |
| **3. 검토 및 승인** | 인간 리뷰어 | 검증된 한국어 `cflko` 계약 + `용어 정의` 변경분 | 승인된 계약 패키지 또는 조항별 반려(`R1`, `I1`) | **의미적 권한 게이트:** 사람은 AST와 템플릿 슬롯 바인딩이 수학적으로 고정된 한국어 조항을 감사합니다. |
| **4. 검증 및 빌드** | `cflko ir`(`v0.3`) + 에미터(`v0.4`) | 승인된 `ContractPackage` | JSON **Spec IR** (`0.1.0`) 및 정형 모델 | **결정론적 로어링:** 동일한 패키지 입력 바이트는 항상 바이트 단위로 동일한 Spec IR을 생성하며 미지원 백엔드 기능은 명시적으로 실패합니다. |

### 핵심 신뢰 불변 조건

1. **산문 격리 및 명시적 슬롯 바인딩:** 주변 마크다운 서술은 맥락 이해를 돕고 `# ...` 주석이나 ```` ```cflko ignore ```` 블록은 반례 문서화를 돕지만, 오직 활성 ```` ```cflko ```` 블록과 명시적 계약서 템플릿 바인딩만 AST·평가기·Spec IR에 진입합니다.
2. **묵시적 추론 금지:** 컴파일러는 생략된 주어, 혼합된 `그리고`/`또는`의 우선순위, 엄격 템플릿에서의 미초기화 필드, 미선언 상태 variant를 임의로 추측하지 않습니다. 모든 위반은 원본 호스트 파일 좌표에 매핑된 `CFL-E*` 진단으로 보고됩니다.
3. **정규 단일 표면형 최소주의:** `v0.1`의 모든 의미 연산자는 하나의 정규 한국어 표면 패턴에만 매핑되어 인간 리뷰어의 3단계 독해와 정형 의미가 1:1로 일치합니다.

---

## 2. 계층형 시스템 아키텍처

**한국어 문장 미시 문법**과 **도메인 계약 거시 메타모델**이 성급하게 강결합되는 것을 막기 위해, `cflko`는 파일 단위 절/블록 AST 생성(`v0.1`), 다중 문서 계약서 템플릿 평가(`v0.2`), 그리고 후속 Spec IR 및 정형 에미터(`v0.3`–`v0.4`)를 5개 수평 계층으로 분리합니다.

### 다이어그램 2: v0.1–v0.4 5계층 시스템 아키텍처

```mermaid
flowchart TD
    subgraph Layer1["계층 1: 호스트 컨테이너 추출기 (v0.1)"]
        FE["FenceExtractor (마크다운 cflko 펜스, ignore/slot 속성, SectionSlug)"]
        OE["OrgExtractor (향후 컨테이너 어댑터)"]
    end

    subgraph Layer2["계층 2: 파일 단위 cflko 절/블록 AST 코어 (v0.1)"]
        LEX["Pass 1-2: UTF-8 렉서, 금지어 및 양태 표면 린트"]
        PAR["Pass 3: 이중 진입점 CFG 파서 (블록 및 슬롯 절 파싱)"]
        TYP["Pass 4: SymbolEnv 주입형 타입 검사기 (internal/types)"]
        AST["검증 완료 파일 단위 절/블록 AST (cflko ast)"]
    end

    subgraph Layer3["계층 3: 다중 문서 계약 패키지 및 템플릿 평가기 (v0.2)"]
        PKG["ContractPackage 통합기 (1..N 분할 문서 + glossary Imports DAG)"]
        TPL["계약서 템플릿 평가기 (state-machine/v1, glossary/v1, 완결성 검증)"]
        EVL["구체 기저 조건 및 충돌 평가기 (Init satisfies Inv)"]
    end

    subgraph Layer4["계층 4: 정규 중간 표현 (v0.3)"]
        IR["Typed Spec IR (JSON Schema v0.1.0, source_files[], capabilities[])"]
    end

    subgraph Layer5["계층 5: Capability 협상 백엔드 (v0.4)"]
        NEG["Capability 협상기 (요구 언어 기능 vs 백엔드 지원)"]
        LEAN["LeanEmitter (inductive, Init, Step, Prop 정리)"]
        QUINT["QuintEmitter (action init/step, 상태 불변식)"]
        TEST["ContractTestEmitter (속성 및 런타임 검사)"]
    end

    FE --> LEX
    OE --> LEX
    LEX --> PAR
    PAR --> AST
    AST --> TYP
    AST --> PKG
    PKG --> TPL
    TYP -->|"계층 SymbolEnv 검증 제공"| TPL
    TPL --> EVL
    EVL --> IR
    IR --> NEG
    NEG --> LEAN
    NEG --> QUINT
    NEG --> TEST
```

### 아키텍처 분리 원칙

- **미시 문법과 거시 계약의 분리 (계층 2 → 계층 3 경계):** `cflko` 코어(`계층 2`)는 모호성 없는 한국어 절/블록 AST(`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`)를 만들고 `SymbolEnv` 주입형 타입 검사 프리미티브를 제공하는 데서 멈춥니다. 필수 섹션 구성, 오퍼레이션별 파라미터 스코프, 전 필드 초기화 완결성, 다중 문서 조립은 한국어 CFG를 비대화시키지 않고 **계약서 템플릿 평가기(`계층 3`)**가 담당합니다.
- **물리 파일과 논리 계약 패키지의 분리 (계층 3 통합):** 파싱은 개별 `.md` 파일마다 무상태로 수행하고, 템플릿 평가는 `1..N`개 문서를 하나로 묶은 **`ContractPackage`**(및 `glossary/v1` 비순환 `imports`) 단위로 수행합니다. 단일 파일 명세(`spec/worker.md`)는 단순히 `N = 1`인 기본 케이스가 됩니다.
- **평가 완료 계약 → Spec IR 도출 (계층 3 → 계층 4 경계):** `SpecIR`(`v0.3`)은 `ContractPackage` 통합과 템플릿 평가가 끝난 뒤에 생성되므로, 정형 검증 백엔드(`계층 5`)는 다중 파일 `SourceSpan` 출처가 보존되고 완결성이 보장된 계약만 소비합니다.

### 마일스톤별 기능 진화 (`v0.1`–`v0.4`)

| 마일스톤 | 핵심 엔지니어링 목표 | 구현 Go 패키지 | 추가 CLI 서브커맨드 |
| :--- | :--- | :--- | :--- |
| **v0.1** | **파일 단위 `cflko` AST 코어 및 LLM 수리 루프:** ```` ```cflko ```` 추출, 정규 한국어 문법·양태 검증, 블록·절 이중 AST 진입점, `SymbolEnv` 주입형 타입 검사, JSON 진단 출력. | `span`, `diag`, `extract`, `token`, `lexer`, `ast`, `parser`, `types`, `checker` | `cflko check`, `cflko ast`, `cflko extract`, `cflko version` |
| **v0.2** | **다중 문서 `ContractPackage` 및 템플릿 평가기:** `1..N` 분할 문서 통합, `glossary/v1` `imports` DAG, `state-machine/v1` 슬롯·초기화 완결성(`CFL-E5xx`) 및 기저 `Init ⊨ Inv` 평가. | `pkg`, `template`, `eval` | `cflko eval` (및 `cflko check` 디렉터리 패키지 인식) |
| **v0.3** | **타입 Spec IR 및 파스 포레스트 모호성 교정:** 평가 완료 `ContractPackage`를 정규 JSON **Spec IR (`0.1.0`)**로 직렬화, 비괄호 초안용 SPPF 모호성 후보 생성(`CFL-E302`) 확장. | `ir` (+ `parser` 내 SPPF `ParseForest`) | `cflko ir` |
| **v0.4** | **정형 검증 및 계약 테스트 에미터:** 언어 Capability 협상(`CFL-E601`) 및 다중 파일 번들 `SHA-256` 드리프트 해시가 스탬핑된 Lean 4·Quint·테스트 생성. | `emit` (`lean4`, `quint`, `contracts`) | `cflko emit` |

---

## 3. 컨테이너 추출과 SourceSpan 매핑

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/span`, `internal/extract`)

`cflko` 계약은 인간 중심 마크다운 문서 안에 삽입되며 `v0.2+`에서는 하나의 `ContractPackage`가 여러 마크다운 파일에 걸쳐 작성되므로, 모든 진단(`CFL-E*`, `CFL-W*`)과 AST·`SpecIR` 노드는 반드시 **원본 호스트 파일의 좌표계**로 위치를 보고해야 합니다.

### 규범적 좌표 및 Island 데이터 구조

위치는 1-기반 행 번호, 1-기반 유니코드 코드 포인트(UTF-8 룬) 열 번호, 0-기반 UTF-8 바이트 오프셋을 사용하며 반열린 구간 `[Start, End)` 규약을 따릅니다.

```go
package span

// Position은 UTF-8 인코딩 소스 파일 내 단일 지점을 식별한다.
type Position struct {
    Line   int `json:"line"`   // 호스트 파일의 1-기반 행 번호 (>= 1)
    Column int `json:"column"` // 해당 행의 1-기반 UTF-8 룬 인덱스 (>= 1)
    Offset int `json:"offset"` // 호스트 파일의 0-기반 UTF-8 바이트 오프셋 (>= 0)
}

// SourceSpan은 특정 호스트 파일 내 반열린 구간 [Start, End)를 표현한다.
type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

`Extractor` 구현체는 행별 `OffsetTable`, 유니코드 보존 `SectionSlug`, 그리고 펜스 info-string 속성(`Slot`, `Ignore`)을 포함한 정규화 `Island` 레코드를 출력합니다.

```go
package extract

import (
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/span"
)

// Island는 호스트 파일에서 추출된 컨테이너 비종속 cflko 소스 조각이다.
type Island struct {
    Index         int             // 파일 내 0-기반 cflko 블록 순번
    SectionSlug   string          // 가장 가까운 ATX 헤딩의 유니코드 보존 슬러그 (없으면 "default")
    Slot          string          // 선택적 펜스 슬롯 속성 (예: slot=init), 미지정 시 빈 문자열
    Ignore        bool            // 여는 펜스에 "ignore" 속성이 지정된 경우 true (컴파일 제외)
    FenceIndent   int             // CommonMark 여는 펜스 들여쓰기 공백 수 (0..3)
    LineHostBytes []int           // 아일랜드 i행(들여쓰기 제거 후)의 호스트 바이트 오프셋
    ColStripped   []int           // 아일랜드 i행에서 제거된 선행 공백 수 (0..FenceIndent)
    Span          span.SourceSpan // Body 전체를 덮는 호스트 구간 [첫 본문 바이트, 닫는 펜스 바이트)
    Body          string          // '\n'으로 정규화된 추출 UTF-8 cflko 본문
}

// Extractor는 호스트 문서 포맷을 코어 cflko 컴파일러에서 분리한다.
type Extractor interface {
    Extract(filename string, src []byte) ([]Island, []diag.Diagnostic)
}
```

### `FenceExtractor` 상태 기계 규칙 (v0.1)

1. **여는 펜스 인식, CommonMark §4.5 가드 및 Info-String 속성:**
   - `Prose` 상태에서 `0..3`개의 ASCII 공백 뒤에 동일한 펜스 문자(`fenceChar` ∈ {`` ` ``, `~`})가 `fenceLen >= 3`개 연속되고 선택적 info string이 이어지면 여는 펜스 후보로 검사합니다.
   - **CommonMark §4.5 제약:** `fenceChar`가 백틱(`` ` ``)일 때 info string에는 `` ` `` 문자가 **포함될 수 없습니다**. 따라서 ```` ```cflko``` 블록은... ````처럼 인라인 코드 스팬으로 시작하는 산문 행은 펜스로 오인되지 않습니다.
   - 앞뒤 공백을 제거한 info string의 공백 구분 토큰을 `[lang, attr_1, ..., attr_m]`이라 할 때:
     - `lang == "cflko"`이면 선택적 속성을 파싱하고(`ignore`는 반례 예시를 제외하도록 `Island.Ignore = true` 설정, `slot=<name>`은 `v0.2` 템플릿 슬롯 대상을 `Island.Slot`에 기록, 미정의 속성은 `CFL-E004` 방출), `CaptureCflko` 상태로 진입해 `FenceIndent`(`0..3`)와 직전 ATX 헤딩의 `SectionSlug`를 기록합니다.
     - 그 외(빈 info string이나 ```` ````markdown ```` 래퍼 포함)는 `SkipForeignFence` 상태로 진입하여 짧은 길이(`< fenceLen`)의 내부 ```` ```cflko ```` 예시를 리터럴 텍스트로 건너뜁니다.
2. **유니코드 보존 `SectionSlug` 정규화:**
   - 헤딩 텍스트에서 선행/후행 `#`을 제거하고, ASCII 영문은 소문자화하며, 모든 유니코드 문자·숫자(`unicode.IsLetter(r) || unicode.IsNumber(r)`, 예: `## 상태 모델 및 계약` → `"상태-모델-및-계약"`)를 보존합니다. 공백·하이픈 연속은 단일 `-`로 축약하고 나머지 문장부호는 제거하며, 결과가 비어 있으면 `"default"`를 사용합니다.
3. **본문 수집, 닫는 펜스 및 0-아일랜드 파일 정책:**
   - `CaptureCflko` 내부 각 행에서 최대 `FenceIndent`개의 선행 공백(`0x20`)을 제거(`ColStripped[i]`)하고 `\r\n`을 `\n`으로 정규화하며, 들여쓰기 제거 직후의 호스트 바이트 오프셋을 `LineHostBytes[i]`에 기록합니다.
   - `^[ ]{0,3}<fenceChar>{fenceLen,}[ \t]*$` 행에서 `CaptureCflko`를 종료하며, 미닫힘 상태로 `EOF`에 도달하면 여는 펜스 행에 `CFL-E001`을 방출합니다.
   - 활성(`Ignore == false`) 아일랜드에 비주석 토큰이 0개이면 `CFL-E002`를 방출합니다.
   - 호스트 파일 내 활성 ```` ```cflko ```` 아일랜드가 **0개**인 경우 `cflko check`는 경고 `CFL-W002`(기본 exit `0`, `--strict-warnings` 시 exit `1`)를 보고하고, 단일 파일 대상 `cflko ast`, `cflko ir`, `cflko emit`은 오류 `CFL-E002`(exit `1`)를 보고합니다.

### 다이어그램 3: `FenceExtractor` 파이프라인과 `SourceSpan` 호스트 좌표 변환

```mermaid
flowchart LR
    subgraph HostLayer["호스트 문서 공간 (Markdown)"]
        MD["호스트 파일 (spec/worker.md)"]
        FSM["FenceExtractor 상태 기계 (Prose / SkipForeign / CaptureCflko)"]
    end

    subgraph IslandLayer["아일랜드 로컬 컴파일러 공간"]
        ISL["활성 Island (Body, SectionSlug, Slot, OffsetTable)"]
        CORE["렉서 및 이중 진입점 CFG 파서"]
    end

    subgraph OutputLayer["호스트 좌표 매핑 출력"]
        MAP["SpanMapper.ToHost (행, 룬 열, UTF-8 바이트)"]
        OUT["진단, 절/블록 AST 및 후속 Spec IR 스팬"]
    end

    MD -->|"원본 UTF-8 바이트"| FSM
    FSM -->|"미닫힘 펜스 (E001) 또는 잘못된 속성 (E004)"| OUT
    FSM -->|"활성 LF 본문 + 행별 오프셋"| ISL
    ISL --> CORE
    CORE -->|"로컬 (relLine, relCol, lineByteDelta)"| MAP
    ISL -->|"OffsetTable 조회"| MAP
    MAP -->|"정확한 호스트 SourceSpan"| OUT
```

### 호스트 좌표 변환 공식

아일랜드 로컬 좌표 `(relLine, relCol, lineLocalByteDelta)`(`relLine >= 1`은 `Island.Body` 내 1-기반 행, `relCol >= 1`은 1-기반 룬 열, `lineLocalByteDelta >= 0`은 `relLine` 시작점으로부터의 UTF-8 바이트 오프셋)는 다음과 같이 호스트 좌표로 변환됩니다.

```text
hostLine   = island.Span.Start.Line + (relLine - 1)
hostColumn = island.ColStripped[relLine - 1] + relCol
hostOffset = island.LineHostBytes[relLine - 1] + lineLocalByteDelta
```

한글 음절(`가`–`힣`)은 UTF-8에서 **3바이트**(`len("중단됨") == 9`)를 차지하지만 열 번호는 **1룬**(`utf8.RuneCountInString("중단됨") == 3`)으로 계산됩니다. `Column`은 유니코드 룬, `Offset`은 UTF-8 바이트로 유지하여 에디터 커서(`line:column`)와 무복사 바이트 슬라이싱(`src[start.Offset:end.Offset]`)을 동시에 만족합니다.

### 행·열·바이트 오프셋 검증 워크스루

표준 호스트 파일 `spec/worker.md`(총 `538` UTF-8 바이트, LF 개행, `FenceIndent = 0`)는 다음과 같습니다.

```text
호스트 행 | 바이트 | 아일랜드 행 | 호스트 파일 내용 (spec/worker.md)
----------+--------+-------------+-------------------------------------------------------------------------
L01       | 000    | (산문)      | # Worker Timeout Specification
L02       | 031    | (산문)      |
L03       | 032    | (산문)      | Prose outside fenced cflko blocks is ignored by the extractor.
L04       | 095    | (산문)      |
L05       | 096    | (열림)      | ```cflko
L06       | 105    | relLine 01  | 용어 정의:
L07       | 120    | relLine 02  | - 상태 `Status`: {`대기`, `실행중`, `중단됨`}
L08       | 176    | relLine 03  | - 필드 `timeout`: 자연수
L09       | 206    | relLine 04  | - 필드 `status`: `Status`
L10       | 234    | relLine 05  |
L11       | 235    | relLine 06  | 초기 상태:
L12       | 250    | relLine 07  | - `status`는 `대기`여야 한다.
L13       | 287    | relLine 08  | - `timeout`은 0이어야 한다.
L14       | 321    | relLine 09  |
L15       | 322    | relLine 10  | 규칙 R1:
L16       | 333    | relLine 11  | 만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 `중단됨`으로 변경해야 한다.
L17       | 439    | relLine 12  |
L18       | 440    | relLine 13  | 불변식 I1:
L19       | 454    | relLine 14  | 만약 [`status`가 `중단됨`이면], `timeout`은 30을 초과해야 한다.
L20       | 534    | (닫힘)      | ```
```

`Island[0]`(`SectionSlug = "worker-timeout-specification"`, `Span.Start = {Line: 6, Column: 1, Offset: 105}`, `Span.End = {Line: 20, Column: 1, Offset: 534}`, `len(Body) == 429` 바이트)에 변환 공식을 적용한 결과:

1. **`상태 Status`의 variant `` `대기` `` (`relLine = 2`, 호스트 `L07`, `LineHostBytes[1] = 120`):**
   - 선행 접두사 `"- 상태 `Status`: {"`는 `16`룬(`20`바이트)이므로 `relCol = 17`, `lineLocalByteDelta = 20`.
   - `` `대기` ``는 `4`룬(`1 + 3 + 3 + 1 = 8`바이트).
   - 변환 결과: `Start = {Line: 7, Column: 17, Offset: 140}`, `End = {Line: 7, Column: 21, Offset: 148}`.
2. **`규칙 R1`의 `` `timeout` `` (`relLine = 11`, 호스트 `L16`, `LineHostBytes[10] = 333`):**
   - 선행 접두사 `"만약 ["`는 `4`룬(`8`바이트)이므로 `relCol = 5`, `lineLocalByteDelta = 8`.
   - `` `timeout` ``은 `9`룬(`9`바이트).
   - 변환 결과: `Start = {Line: 16, Column: 5, Offset: 341}`, `End = {Line: 16, Column: 14, Offset: 350}`.
3. **`규칙 R1`의 `` `중단됨` `` (`relLine = 11`, 호스트 `L16`, `LineHostBytes[10] = 333`):**
   - 선행 접두사 `"만약 [`timeout`이 30을 초과하면], 시스템은 `status`를 "`는 `41`룬(`67`바이트)이므로 `relCol = 42`, `lineLocalByteDelta = 67`.
   - `` `중단됨` ``은 `5`룬(`11`바이트).
   - 변환 결과: `Start = {Line: 16, Column: 42, Offset: 400}`, `End = {Line: 16, Column: 47, Offset: 411}`.

---

## 4. 어휘 모델과 금지어 사전

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/token`, `internal/lexer`)

`cflko`는 백틱 식별자 격리, 음운론적 조사·서술격 이형태 동형 처리, 그리고 **연산자당 단일 정규 표면형(Canonical Single-Surface Form)** 정책을 결합해 NLP 형태소 분석기 없이 어휘 계층에서 한국어 형태소 모호성을 제거합니다.

### 핵심 어휘 스캔 규칙

1. **백틱 식별자 격리 (`IDENT`):** 모든 도메인 상태 타입, 필드명, 열거형 variant는 단일 행 ASCII 백틱으로 감싸야 합니다(`` `Status` ``, `` `timeout` ``, `` `중단됨` ``). 닫히지 않은 백틱은 `CFL-E101`, 빈 백틱 ```` `` ````은 `CFL-E102`를 방출합니다.
2. **행 주석 (`# ...`) 및 문맥적 개행 (`NL`) 억제·축약:**
   - 백틱과 문자열 리터럴 바깥에서 `#`은 행 끝(`\n` 제외)까지의 주석을 시작하며 렉서가 제거합니다.
   - 개행(`\n`)은 기본적으로 문장 구분 `NL` 토큰을 방출하지만, 다음 세 조건 중 하나에 해당하면 공백처럼 억제합니다.
     1. 현재 중괄호·대괄호(`{...}` 또는 `[...]`) 중첩 깊이가 `> 0`인 경우(다중 행 상태 집합 및 복합 조건절 허용),
     2. 직전 비주석 토큰이 `COMMA`(`,`), `ACT_SET_CONT`(`변경하고`), `ACT_KEEP_CONT`(`유지하고`)인 경우(조건절 쉼표 뒤·다중 액션 줄바꿈 허용),
     3. 아일랜드 시작 시점(선행 방출 토큰 없음)이거나 직전에 방출된 토큰이 이미 `NL`인 경우(선두 빈 줄·단독 `#` 주석 줄 및 연속 빈 줄을 단일 `NL`로 축약).
3. **부호 있는 정수 리터럴 vs 목록 불릿:**
   - `-` 바로 뒤에 ASCII 숫자 `[0-9]`가 오지 않을 때 `DASH`(`-`)를 방출합니다(예: `- 상태`, `- 필드`, `- `status`는 ...`).
   - `INT_LIT`은 `-?[0-9]+`로 매칭합니다(`0`, `30`, `-1`, `-100`). 음수 리터럴은 `정수`(`Int`)에 허용되며 `자연수`(`Nat`)와 결합하면 타입 검사(`CFL-E404`)에서 거부됩니다.
4. **조사·서술격 이형태 동형화 및 무구분자 한글 키워드 경계:** 후행 한국어 조사(`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`)와 서술격 어미(`이면`/`면`, `이 아니면`/`가 아니면`, `이어야 한다`/`여야 한다`, `이 아니어야 한다`/`가 아니어야 한다`)는 받침 유무에 따른 이형태 쌍을 동일한 토큰 종류로 정규화합니다. 백틱 구분자가 없는 한글 키워드 어간(`시스템`, `참`, `거짓`)은 조사나 서술격 어미와 직접 결합하므로(`시스템은`, `참이면`, `참으로`, `거짓이어야 한다`), 스캐너는 `[가-힣]+` 전체를 먼저 자르지 않고 뒤에 공백·문장부호·유효 조사/서술격 접미사가 이어질 때 키워드 어간 접두 매칭으로 분리해야 합니다.
5. **정규 단일 표면형 서술어 분리:**
   - 타동사형 `>`(`초과하면`, `초과해야 한다`, `초과하지 않아야 한다`)는 목적격 조사 `PART_OBJ`(`을`/`를`)를 동반합니다(`30을 초과하면`).
   - 명사+서술격형 `>=`, `<=`, `<`(`이상`, `이하`, `미만`)은 서술격 어미와 직접 결합(`이상이면`, `이상이어야 한다`, `이하여야 한다`, `미만이면` 등)하며 `PART_OBJ`를 **허용하지 않습니다**(`*3을 이상이면`, `*30을 미만해야 한다` 차단).
   - 동치·부등치(`==`, `!=`)는 서술격 형식(`~이면`/`~이 아니면`, `~이어야 한다`/`~이 아니어야 한다`)만 허용하며 동의어(`와/과 같-`, `동일-`, `다르-`)는 `v0.1`에서 제외합니다.
   - 액션은 고정 주체 `시스템`과 상태 갱신 `변경`, 유지 `유지`만 허용합니다(`설정`, `거부`, `반환`, `초기화` 제외).

### v0.1 토큰 분류표

| 분류 | 토큰 종류 | 정규 표면형 / 패턴 | 의미적 역할 |
| :--- | :--- | :--- | :--- |
| **블록 헤더** | `KW_DEFS`, `KW_INIT`, `KW_RULE`, `KW_INV` | `용어 정의`, `초기 상태`, `규칙`, `불변식` | 라벨형 최상위 선언 블록 헤더 |
| **용어 키워드** | `KW_STATE`, `KW_FIELD` | `상태`, `필드` | 선언 항목 구분자 |
| **제어 및 주체** | `KW_IF`, `KW_AND`, `KW_OR`, `KW_SYSTEM` | `만약`, `그리고`, `또는`, `시스템` | 조건 도입어, 불리언 연산자, 고정 시스템 주체 |
| **기본 타입** | `PRIM_TYPE` | `자연수` (`Nat`), `정수` (`Int`), `불리언` (`Bool`), `문자열` (`String`) | 내장 스칼라 타입 |
| **조항 ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (예: `R1`, `I1`, `SAFE_01`) | 인간 검토용 안정적 규칙·불변식 식별자 |
| **도메인 식별자** | `IDENT` | `` `[^`\r\n]+` `` (예: `` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | 사용자 정의 상태 타입, 필드, 열거형 variant |
| **스칼라 리터럴** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | 정수, 불리언, UTF-8 문자열 상수 |
| **주격·보조사** | `PART_SUBJ`, `PART_TOPIC` | `이` \| `가` (`PART_SUBJ`), `은` \| `는` (`PART_TOPIC`) | 문법적 주어 표지 |
| **목적격·방향 조사** | `PART_OBJ`, `PART_DIR` | `을` \| `를` (`PART_OBJ`), `으로` \| `로` (`PART_DIR`) | 직접 목적어/임계값 표지 및 전이 목표값 표지 |
| **조건형 비교 어미** | `COND_GT`, `COND_NOM_CMP`, `COND_COP_EQ`, `COND_COP_NEQ` | `초과하면` (`>`); `이상이면` (`>=`) \| `이하이면` (`<=`) \| `미만이면` (`<`); `이면` \| `면` (`==`); `이 아니면` \| `가 아니면` (`!=`) | `만약 [ ... ],` 내부 원자 조건 종결 |
| **단언형 서술 어미** | `ASSERT_GT`, `ASSERT_NOM_CMP`, `ASSERT_COP_EQ`, `ASSERT_COP_NEQ` | `초과해야 한다` / `초과하지 않아야 한다`; `이상이어야 한다` / `이상이 아니어야 한다` / `이하여야 한다` \| `이하이어야 한다` / `이하가 아니어야 한다` / `미만이어야 한다` / `미만이 아니어야 한다`; `이어야 한다` \| `여야 한다`; `이 아니어야 한다` \| `가 아니어야 한다` | `Assertion` 절 종결 (`MUST` / `MUST_NOT`) |
| **연쇄 액션 어간** | `ACT_SET_CONT`, `ACT_KEEP_CONT` | `변경하고`, `유지하고` | 단일 `규칙` 내 비종결 원자 액션 연결 |
| **종결 양태 액션** | `ACT_SET_FINAL`, `ACT_KEEP_FINAL` | `변경해야 한다` / `변경하지 않아야 한다` / `변경할 수 있다` / `변경하는 것을 권장한다`; `유지해야 한다` / `유지하지 않아야 한다` / `유지할 수 있다` / `유지하는 것을 권장한다` | `규칙` 액션 연쇄 종결 및 규칙 전체 RFC 2119 양태 지정 |
| **문장부호** | `COLON`, `DASH`, `LBRACE`, `RBRACE`, `LBRACK`, `RBRACK`, `COMMA`, `DOT`, `NL` | `:`, `-`, `{`, `}`, `[`, `]`, `,`, `.`, `\n` | 구조적 블록·집합·조건·문장 구분자 |

### 금지 모호어 스캔 우선순위 및 사전 (`CFL-E103`)

조사 결합 금지어(`등이`, `등을`, `외에`)가 일반 미인식 토큰(`CFL-E104`)으로 오분류되지 않도록 Pass 1은 백틱·문자열·주석 바깥 텍스트에 대해 두 단계 우선순위 스캔을 수행합니다.

1. **다어절 금지어 최장 일치 접두 스캔:** 현재 룬 위치에서 공백/문장부호가 뒤따르는 다어절 금지어(`포함하되 이에 국한되지 않고`, `가능한 한`, `필요에 따라`, `상황에 따라`, `일정 시간`, `필요 시`, `잠시 후`)를 최우선 매칭합니다.
2. **어절 단위 조사 분리 어간 매칭:** 독립 한글 어절에서 선택적 후행 조사(`은`/`는`, `이`/`가`, `을`/`를`, `으로`/`로`, `와`/`과`, `에`, `에서`, `의`, `도`, `만`)를 분리한 어간이 단일 금지어(`등`, `기타`, `외`, `따위`, `약`, `대략`, `빠르게`, `적절히` 등)와 일치하면 어절 전체 스팬에 `CFL-E103`을 방출합니다.

| 금지어 분류 | 금지 표면형 | 실패 사유 | 결정론적 대체 패턴 |
| :--- | :--- | :--- | :--- |
| **주관적 양태 부사** | `적절히`, `적절하게`, `빠르게`, `신속히`, `충분히`, `안전하게`, `정상적으로` | 관측 가능한 상태 서술어가 없는 주관적 품질 판단 | 선언된 `필드`의 명시적 상태 전이 또는 수치 경계로 표현 |
| **재량적 회피 표현** | `가능한 한`, `가급적`, `필요 시`, `필요에 따라`, `상황에 따라`, `예외적으로` | 명시되지 않은 조건을 인간 재량 뒤에 숨김 | 정확한 조건을 `만약 [ ... ],`에 기재하거나 `~하는 것을 권장한다` (`SHOULD`) 사용 |
| **모호한 시간 표현** | `잠시 후`, `곧`, `즉시`, `일정 시간`, `나중에`, `주기적으로` | 이산 틱·카운터·지속시간 필드 참조 부재 | 시간/틱 필드(예: `` `timeout` ``)와 명시적 임계값 도입 |
| **열린 열거자** | `등`, `기타`, `외`, `따위`, `포함하되 이에 국한되지 않고` | 모델 체커가 요구하는 닫힌 세계(closed-world) 상태 열거 위반 | 모든 유효 variant를 `상태` `{ ... }` 안에 열거 |
| **근사 수량사** | `약`, `대략`, `거의`, `대부분`, `수십`, `수백` | 비결정적 수치 경계 | 정확한 `INT_LIT`과 `이상`/`이하`/`초과`/`미만`으로 교체 |

---

## 5. v0.1 형식 문법과 절 AST 기본형 및 한국어 양태

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/ast`, `internal/parser`)

`cflko`가 단독 라벨형 아일랜드(`v0.1`)와 슬롯 기반 계약서 템플릿 섹션(`v0.2` — 예컨대 `## 초기 상태`, `## 사전 조건`, `## 전이 규칙`처럼 내부 헤더 중복이 불필요한 슬롯)을 모두 파싱할 수 있도록, 형식 CFG는 **4대 직교 절(Clause) AST 기본형**(`Decl`, `CondExpr`, `Assertion`, `ModalActionChain`)과 이를 감싸는 라벨형 블록 래퍼로 인수분해됩니다.

### v0.1 형식 EBNF 문법

ISO/IEC 14977 표기법(`{ X }` 0회 이상 반복, `[ X ]` 선택, `( X | Y )` 대안, 대문자는 섹션 4의 렉서 터미널)을 따릅니다.

```ebnf
(* 진입점 A: 라벨형 아일랜드 블록 (단독 또는 다중 블록 펜스) *)
spec_island      = { NL } , top_block , { { NL } , top_block } , { NL } ;
top_block        = def_block | init_block | rule_block | invariant_block ;

def_block        = KW_DEFS , COLON , NL , decl_list ;
init_block       = KW_INIT , COLON , NL , bullet_assert_list ;
rule_block       = KW_RULE , CLAUSE_ID , COLON , NL , rule_stmt ;
invariant_block  = KW_INV  , CLAUSE_ID , COLON , NL , assertion_stmt ;

(* 진입점 B: 슬롯 조립형 절 목록 (v0.2 계약서 템플릿에서 직접 재사용) *)
decl_list          = def_item , { def_item } ;
bullet_assert_list = bullet_assertion , { bullet_assertion } ;
assertion_list     = assertion_stmt , { assertion_stmt } ;
rule_list          = rule_stmt , { rule_stmt } ;

(* 기본형 1: 선언 (Decl) *)
def_item         = DASH , ( state_def | field_def ) , NL ;
state_def        = KW_STATE , IDENT , COLON , LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;
field_def        = KW_FIELD , IDENT , COLON , type_ref ;
type_ref         = PRIM_TYPE | IDENT ;

(* 기본형 2: 조건절 및 불리언 조건식 (CondExpr) *)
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

(* 기본형 3: 상태 및 값 속성 단언 (Assertion) *)
bullet_assertion = DASH , prop_clause , DOT , NL ;
assertion_stmt   = [ cond_guard , COMMA ] , prop_clause , DOT , NL ;
prop_clause      = IDENT , subj_part , prop_predicate ;
prop_predicate   = value_expr , PART_OBJ , ASSERT_GT
                 | value_expr , ASSERT_NOM_CMP
                 | value_expr , ASSERT_COP_EQ
                 | value_expr , ASSERT_COP_NEQ ;

(* 기본형 4: 양태 행동 액션 연쇄 (ModalActionChain) *)
rule_stmt        = [ cond_guard , COMMA ] , actor_subj , action_chain , DOT , NL ;
actor_subj       = KW_SYSTEM , subj_part ;
action_chain     = { cont_action } , final_action ;
cont_action      = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_CONT
                 | IDENT , PART_OBJ , ACT_KEEP_CONT ;
final_action     = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_FINAL
                 | IDENT , PART_OBJ , ACT_KEEP_FINAL ;

(* 원자 피연산자 및 주어 표지 *)
value_expr       = IDENT | INT_LIT | BOOL_LIT | STR_LIT ;
subj_part        = PART_SUBJ | PART_TOPIC ;
```

### 이중 파서 진입점 (`internal/parser`)

`v0.1`에서 라벨형 블록 진입점과 절 목록 진입점을 함께 노출하여 `v0.2` 계약서 템플릿이 파서 수정 없이 `cflko` AST를 직접 조합할 수 있게 합니다.

```go
package parser

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/extract"
    "github.com/routis819/cflko/internal/token"
)

// ParseIsland는 라벨형 최상위 블록(용어 정의, 초기 상태, 규칙 <ID>, 불변식 <ID>)을 파싱한다.
func ParseIsland(isl extract.Island, toks []token.Token) (*ast.IslandAST, []diag.Diagnostic)

// v0.2 계약서 템플릿 슬롯 바인딩에서 직접 호출하는 절 단위 진입점:
func ParseDecls(isl extract.Island, toks []token.Token) ([]ast.Decl, []diag.Diagnostic)
func ParseAssertions(isl extract.Island, toks []token.Token) ([]ast.Assertion, []diag.Diagnostic)
func ParseRules(isl extract.Island, toks []token.Token) ([]ast.RuleStmt, []diag.Diagnostic)
```

### 핵심 구문 및 정형 의미론 보장

1. **통일된 조건절 문법 (`만약 [ ... ],`):** `rule_stmt`와 `assertion_stmt` 모두 조건부일 때 `cond_guard`(`만약 [ <cond_expr> ],`)를 사용하여 규칙/불변식 간 비대칭을 제거했습니다.
2. **비결합 혼합 불리언 그룹화:** 같은 대괄호 수준에서 `그리고`와 `또는`을 섞으면(`[ A 그리고 B 또는 C ]`) `v0.1`에서 파스 트리 0개(`CFL-E301`)로 거부됩니다.
3. **원자적 다중 액션 연쇄 및 규칙 양태 의미론:** `MUST`, `MAY`, `SHOULD` 양태의 단일 `규칙`은 여러 필드 갱신/유지를 연쇄할 수 있으나, 금지 양태 `MUST_NOT`(`~하지 않아야 한다`)과 `변경하고`/`유지하고` 연쇄의 결합은 **금지(`CFL-E205`)**되어 인간 3단계 독해(`act_1 ∧ ¬act_2`)와 드모르간 공동 부정(`¬(act_1 ∧ act_2)`) 간 괴리를 차단합니다.

| RFC 2119 수준 | AST / IR `modality` | AST / IR `rule_kind` | 정규 규칙 어미 (`변경` / `유지`) | 정규 단언 어미 (`초기 상태` / `불변식`) | 정형 검증 의미론 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MUST / SHALL** | `"MUST"` | `"transition"` | `~변경해야 한다` / `~유지해야 한다` | `~초과해야 한다`, `~이상이어야 한다`, `~이하여야 한다`, `~미만이어야 한다`, `~이어야(여야) 한다` | **결정론적 전이 / 불변식:** 조건 충족 시 원자적 다음 상태 갱신 `act_1 ∧ ... ∧ act_k` 강제. |
| **MUST NOT / SHALL NOT** | `"MUST_NOT"` | `"prohibition"` | `~변경하지 않아야 한다` / `~유지하지 않아야 한다` | `~초과하지 않아야 한다`, `~이상이 아니어야 한다`, `~이하가 아니어야 한다`, `~미만이 아니어야 한다`, `~이(가) 아니어야 한다` | **전이 금지 제약 (Action Invariant):** 단일 액션만 허용(연쇄 시 `CFL-E205`). 조건 충족 시 `¬act_1` 강제. |
| **MAY / OPTIONAL** | `"MAY"` | `"transition"` | `~변경할 수 있다` / `~유지할 수 있다` | **금지 (`CFL-E202`)** | **비결정론적 전이:** 조건 충족 시 `act_1 ∧ ... ∧ act_k` 실행 또는 유지(stuttering) 허용. |
| **SHOULD / RECOMMENDED** | `"SHOULD"` | `"advisory"` | `~변경하는 것을 권장한다` / `~유지하는 것을 권장한다` | **금지 (`CFL-E202`)** | **권고 정책:** 정책 린터·계약 텔레메트리용 보존, 엄격 모델 체킹 전이에서는 기본 제외. |

### 다이어그램 4: v0.1 재사용 절 AST 기본형과 라벨형 블록 래퍼

```mermaid
flowchart TD
    subgraph Entrypoints["파서 진입점 (internal/parser)"]
        EP1["ParseIsland (라벨형 최상위 블록)"]
        EP2["ParseDecls / ParseAssertions / ParseRules (v0.2 슬롯 진입점)"]
    end

    subgraph Primitives["4대 직교 절 AST 기본형 (internal/ast)"]
        P_DECL["1. Decl (StateDecl, FieldDecl)"]
        P_COND["2. CondExpr (만약 + 대괄호 불리언 비교 트리)"]
        P_ASRT["3. Assertion (선택 CondExpr + prop_clause MUST / MUST_NOT)"]
        P_ACT["4. ModalActionChain (선택 CondExpr + 시스템 + 변경/유지 연쇄)"]
    end

    EP1 --> P_DECL
    EP1 --> P_ASRT
    EP1 --> P_ACT
    EP2 --> P_DECL
    EP2 --> P_ASRT
    EP2 --> P_ACT
    P_COND -->|"조건 가드"| P_ASRT
    P_COND -->|"조건 가드"| P_ACT
```

### 주석 달린 토큰 분할 및 EBNF 유도 검증

`spec/worker.md`의 모든 문장은 `spec_island`로부터 유일하게(`|trees| == 1`) 유도됩니다.

```text
블록 1 (def_block -> decl_list):
  용어 정의:
  - 상태 `Status`: {`대기`, `실행중`, `중단됨`}       --> def_item -> state_def
  - 필드 `timeout`: 자연수                            --> def_item -> field_def (PRIM_TYPE = Nat)
  - 필드 `status`: `Status`                           --> def_item -> field_def (IDENT = Status)

블록 2 (init_block -> bullet_assert_list):
  초기 상태:
  -  `status`  는     `대기`  여야 한다      .        --> bullet_assertion -> prop_clause (ASSERT_COP_EQ)
  -  `timeout` 은     0       이어야 한다    .        --> bullet_assertion -> prop_clause (ASSERT_COP_EQ)

블록 3 (rule_block: 규칙 R1 -> rule_stmt):
  만약   [  `timeout`  이    30   을   초과하면  ]  ,
  ├───   ─  ─────────  ──    ──   ──   ────────  ─  ─
  KW_IF  [  IDENT      SUBJ  INT  OBJ  COND_GT   ]  COMMA
            └────────── atomic_cond ──────────┘
         └──────────── cond_guard ─────────────┘

  시스템     은     `status`  를    `중단됨`  으로  변경해야 한다   .
  ──────     ──     ────────  ──    ────────  ────  ─────────────   ─
  KW_SYSTEM  TOPIC  IDENT     OBJ   IDENT     DIR   ACT_SET_FINAL   DOT
  └─ actor_subj ─┘  └─────────────── final_action ──────────────┘

블록 4 (invariant_block: 불변식 I1 -> assertion_stmt):
  만약   [  `status`  가    `중단됨`  이면         ]  ,   `timeout`  은     30   을   초과해야 한다  .
  ├───   ─  ────────  ──    ────────  ───────────  ─  ─   ─────────  ──     ──   ──   ─────────────  ─
  KW_IF  [  IDENT     SUBJ  IDENT     COND_COP_EQ  ]  ,   IDENT      TOPIC  INT  OBJ  ASSERT_GT      .
         └────────────── cond_guard ────────────────┘     └────────────── prop_clause ─────────────┘
```

---

## 6. 파일 단위 체커 파이프라인과 Env 주입형 타입 검사

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/types`, `internal/checker`, `internal/diag`)

`cflko`는 표면 토큰 검증 → 구문 트리 구성 → `SymbolEnv` 주입형 의미 검증 순서(`Pass 1 어휘 → Pass 2 종결 양태·괄호 → Pass 3 CFG 파스 유일성 → Pass 4 SymbolEnv 타입 검사`)의 **4패스 결정론적 체커**를 실행합니다. `internal/types`를 스코프 주입형 라이브러리로 분리함으로써 `v0.1`은 단일 파일 기본 `SymbolEnv`로 즉시 동작하고, `v0.2` 계약서 템플릿 평가기는 패키지·슬롯별 계층 `SymbolEnv`를 주입해 동일한 타입 검사기를 그대로 재사용합니다.

### 다이어그램 5: 4패스 체커 및 `SymbolEnv` 주입형 타입 검사 파이프라인

```mermaid
flowchart TD
    IN["추출된 활성 Island 스트림 (SectionSlug, Slot, OffsetTable, Body)"]

    subgraph SurfacePasses["토큰 수준 표면 린트 패스"]
        P1["Pass 1: 어휘, 주석, NL 축약 및 금지어 린트 (CFL-E1xx)"]
        P2["Pass 2: 양태 어미, 마침표, 괄호 및 금지 연쇄 린트 (CFL-E2xx)"]
    end

    subgraph SyntaxSemanticPasses["CFG 구문 및 스코프 타입 패스"]
        P3{"Pass 3: 블록 복구 CFG 파서 (internal/parser)"}
        ENV["SymbolEnv 제공자 (v0.1 단일 파일 Env / v0.2 템플릿 계층 Env)"]
        P4["Pass 4: Env 주입형 심볼 및 타입 검사기 (internal/types, CFL-E4xx)"]
    end

    E0["CFL-E301: CFG 구문 오류 (trees == 0)"]
    E2["CFL-E302: 구조적 모호성 오류 (v0.3 SPPF에서 trees >= 2)"]
    OK["검증 완료 AST (v0.1 cflko ast / v0.2 템플릿 평가 진입)"]
    OUT["호스트 좌표 기반 CheckReport JSON / 텍스트"]

    IN --> P1
    P1 -->|"토큰 + CFL-E1xx"| P2
    P2 -->|"토큰 + CFL-E2xx"| P3
    P3 -->|"trees == 0 (블록 건너뜀)"| E0
    P3 -->|"trees >= 2"| E2
    P3 -->|"trees == 1 (파싱된 AST)"| P4
    ENV -->|"주입된 *types.SymbolEnv"| P4
    E0 --> OUT
    E2 --> OUT
    P4 -->|"E1xx..E4xx 오류 존재 시"| OUT
    P4 -->|"총 오류 0건"| OK
```

### `SymbolEnv` 주입형 타입 검사 API (`internal/types`)

```go
package types

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
)

// SymbolEnv는 상위 스코프 체인을 지원하는 상태 열거형, 필드, 조항 ID 심볼 테이블이다.
type SymbolEnv struct { /* parent *SymbolEnv, types, fields, clauseIDs */ }

func NewSymbolEnv(parent *SymbolEnv) *SymbolEnv

// RegisterDecl은 StateDecl 또는 FieldDecl을 등록하며 파일 내/파일 간 충돌 시 CFL-E401을 보고한다.
func RegisterDecl(env *SymbolEnv, d ast.Decl) []diag.Diagnostic

// CheckAssertion과 CheckRule은 주입된 env를 기준으로 식, 타입 기반 variant, 액션 연쇄를 검증한다.
func CheckAssertion(env *SymbolEnv, a ast.Assertion) (*ast.TypedAssertion, []diag.Diagnostic)
func CheckRule(env *SymbolEnv, r ast.RuleStmt) (*ast.TypedRule, []diag.Diagnostic)
```

### 패스별 실행 계약

1. **Pass 1 — 어휘 및 금지어 린트 (`CFL-E1xx`):** `# ...` 행 주석 제거, 3조건 `\n` 억제·축약, 백틱 `IDENT`·부호 있는 `INT_LIT`·무구분자 한글 어간(`시스템`, `참`, `거짓`) 스캔 및 2단계 금지어 매칭(`등이`, `등을`, `외에`, `필요 시` → `CFL-E103`)을 수행합니다.
2. **Pass 2 — 양태 어미, 마침표, 괄호 표면 린트 (`CFL-E2xx`):** `{...}`/`[...]` 균형(`CFL-E204`), 마침표(`CFL-E203`), 유효 RFC 2119 한국어 양태 어미(`CFL-E201`)를 검사하고, 단언문 내 `MAY`/`SHOULD` 사용(`CFL-E202`) 및 `변경하고`/`유지하고` 연쇄와 `MUST_NOT` 종결의 결합(`CFL-E205`)을 거부합니다.
3. **Pass 3 — 블록 복구 CFG 파서 (`CFL-E3xx`):**
   - 각 블록 또는 슬롯 절 스트림을 섹션 5 CFG로 파싱하며 오류 시 다음 블록 헤더에서 복구합니다.
   - **`|trees| == 0` (`CFL-E301`):** 구문 오류(`만약 [ ... ],` 누락 및 비괄호 혼합 `그리고`/`또는` 포함).
   - **`|trees| == 1`:** 유일 표면 AST를 Pass 4로 전달(`cflko ast`에서 직렬화 가능).
   - **`|trees| >= 2` (`CFL-E302`):** `v0.3`의 일반화 SPPF 차트 파서 모드용으로 예약됨.
4. **Pass 4 — `SymbolEnv` 심볼 해석 및 타입 검사 (`CFL-E4xx`):**
   - **스코프 심볼 등록 (`CFL-E401`):** 활성 `SymbolEnv` 내 타입명·필드명·`CLAUSE_ID` 유일성(`v0.2` 다중 파일 충돌 시 `Diagnostic.Related` 기록), 각 `상태` 내 variant 유일성, variant와 선언된 `필드`/`상태` 이름 간 비중복을 강제하며 **서로 다른 `상태` 타입 간 variant 이름 공유는 허용**합니다.
   - **필드 해석 (`CFL-E402`) 및 우선순위 기반 Variant 해석 (`CFL-E404` → `CFL-E403`):** 모든 좌변 주어와 액션 대상은 선언된 `필드`여야 합니다. `상태` 타입 `T`인 필드의 우변 `IDENT`에 대해 선언된 `필드` 테이블을 먼저 조회하여 다른 타입의 `필드`(예: `` `status`가 `timeout`이면 ``)이면 타입 불일치 `CFL-E404`를 우선 보고하고, 선언된 `필드`가 아닐 때만 `T`의 variant를 조회해 없으면 `CFL-E403`을 보고합니다.
   - **연산자 및 도메인 타입 검사 (`CFL-E404`):** 수치 비교는 호환 `Nat`/`Int` 피연산자를 요구하며 `Nat`에 음수 리터럴을 거부합니다.
   - **원자 다중 액션 대상 비중복 (`CFL-E405`):** 단일 `규칙`의 `action_chain`에서 동일 대상 `필드`는 최대 1회만 등장할 수 있습니다.

### 규범적 `CFL-E*` / `CFL-W*` 진단 코드 카탈로그

| 코드 | 패스 / 마일스톤 | 기본 심각도 | 요약 및 발생 조건 |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | 추출 (`v0.1`) | `error` | 닫히지 않은 ```` ```cflko ```` 펜스 블록이 `EOF`에 도달. |
| `CFL-E002` | 추출 (`v0.1`) | `error` | 비주석 토큰이 0개인 빈 활성 아일랜드, 또는 `cflko ast`/`ir`/`emit` 대상의 활성 아일랜드가 0개. |
| `CFL-W002` | 추출 (`v0.1`) | `warning` | `cflko check` 대상 파일의 활성 `cflko` 아일랜드가 0개 (`--strict-warnings` 없으면 exit `0`). |
| `CFL-E003` | 추출 (`v0.1`) | `error` | 아일랜드 내부 유효하지 않은 UTF-8 바이트 또는 허용되지 않은 제어 문자. |
| `CFL-E004` | 추출 (`v0.1`) | `error` | 알 수 없는 ```` ```cflko ```` 펜스 속성 (`ignore`와 `slot=<name>`만 허용). |
| `CFL-E101` | Pass 1 (`v0.1`) | `error` | 행 끝까지 닫히지 않은 백틱 식별자 또는 문자열 리터럴. |
| `CFL-E102` | Pass 1 (`v0.1`) | `error` | 빈 백틱 식별자 (```` `` ````). |
| `CFL-E103` | Pass 1 (`v0.1`) | `error` | 금지된 모호·재량·열린 열거 표현 탐지 (`적절히`, `빠르게`, `등이`, `필요 시` 등). |
| `CFL-E104` | Pass 1 (`v0.1`) | `error` | 미인식 토큰, 비정규 동의어(`설정`, `같으면`, `동일해야`), 또는 백틱 없는 식별자. |
| `CFL-E201` | Pass 2 (`v0.1`) | `error` | 비-RFC-2119 평서형 동사 종결(예: `변경한다`). |
| `CFL-E202` | Pass 2 (`v0.1`) | `error` | 단언문(`초기 상태`/`불변식`)에 허용/권고 양태(`~할 수 있다`, `~하는 것을 권장한다`) 사용. |
| `CFL-E203` | Pass 2 (`v0.1`) | `error` | 단언문 또는 `규칙` 문장 끝 마침표(`.`) 누락. |
| `CFL-E204` | Pass 2 (`v0.1`) | `error` | 아일랜드 내부 `{`/`}` 또는 `[`/`]` 괄호 불균형. |
| `CFL-E205` | Pass 2 (`v0.1`) | `error` | 다중 액션 연쇄(`변경하고`/`유지하고`)와 금지 양태 `MUST_NOT`(`~하지 않아야 한다`) 결합. |
| `CFL-E301` | Pass 3 (`v0.1`) | `error` | 구문 오류(`0`개 CFG 유도), `만약 [ ... ],` 누락 및 비괄호 혼합 `그리고`/`또는` 포함. |
| `CFL-E302` | Pass 3 (`v0.3`) | `error` | 구조적 모호성 오류(일반화 SPPF 모드에서 `>= 2`개 파스 트리); `candidates` 제공. |
| `CFL-E401` | Pass 4 (`v0.1`) | `error` | 타입·필드·`CLAUSE_ID` 중복(파일 내 또는 `v0.2` 패키지 내), variant 중복, variant/필드명 충돌. |
| `CFL-E402` | Pass 4 (`v0.1`) | `error` | 활성 `SymbolEnv` 내 미선언 `필드` 또는 `상태` 타입 참조. |
| `CFL-E403` | Pass 4 (`v0.1`) | `error` | 대상/주어 필드의 선언 `상태` 타입에 존재하지 않는 열거형 variant. |
| `CFL-E404` | Pass 4 (`v0.1`) | `error` | 타입 불일치(예: `Status`에 수치 비교, 필드 간 타입 불일치, `Nat`에 음수 리터럴). |
| `CFL-E405` | Pass 4 (`v0.1`) | `error` | 단일 `규칙` 원자 액션 연쇄에서 동일 대상 `필드` 중복 갱신/유지. |
| `CFL-E501` | 패키지 (`v0.2`) | `error` | 잘못된 패키지 매니페스트/프론트매터, 미정의 템플릿 ID, 또는 패키지 간 `imports` 순환 의존성. |
| `CFL-E502` | 템플릿 (`v0.2`) | `error` | 통합 `ContractPackage` 내 필수 템플릿 슬롯 누락 또는 슬롯에 허용되지 않은 AST 절/양태 사용. |
| `CFL-E503` | 템플릿 (`v0.2`) | `error` | 템플릿 완결성 위반(예: `초기 상태`에서 미초기화 `필드` 존재 또는 상충하는 중복 초기화). |
| `CFL-E504` | 평가 (`v0.2`) | `error` | 기저 조건 또는 규칙 일관성 위반(`초기 상태`가 `불변식`을 위반하거나 동일 가드 `MUST` 규칙 간 충돌). |
| `CFL-E601` | 에미터 (`v0.4`) | `error` | 대상 정형 검증 에미터가 `SpecIR` 계약의 필수 언어 Capability를 지원하지 않음. |

### 구조화 진단 JSON 엔벨로프 스키마

`cflko check --format json` 및 `cflko eval --format json`은 항상 `CheckReport` JSON 엔벨로프(`v0.2` 다중 파일 충돌 추적용 선택적 `related` 스팬 포함)를 출력합니다.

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
    Candidates []string        `json:"candidates,omitempty"` // CFL-E301 / CFL-E302에서 채움
    Related    []RelatedSpan   `json:"related,omitempty"`    // 다중 파일 충돌 출처 (v0.2+)
}

type CheckReport struct {
    Valid       bool         `json:"valid"`
    Diagnostics []Diagnostic `json:"diagnostics"`
}
```

`spec/worker.md` 16행에 LLM이 잘못 작성한 `만약 [`timeout`이 30을 초과하면], 시스템은 빠르게 `status`를 `중단됨`으로 변경한다.`에 대한 JSON 출력 예시:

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

### 다이어그램 6: 결정론적 LLM 자가 수리 루프

```mermaid
sequenceDiagram
    participant H as "인간 이해관계자"
    participant A as "LLM 명세 에이전트"
    participant C as "cflko check / eval --format json"
    participant IR as "cflko ir (v0.3 Spec IR)"

    H->>A: "1단계: 자연어 한국어로 도메인 요구사항 합의"
    A->>C: "2단계: 초안 마크다운 파일 또는 ContractPackage 검증"
    loop "valid == true가 될 때까지 반복"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "rule_code와 hint에 따라 호스트 SourceSpan 정밀 패치"
        A->>C: "결정론적 재검증 실행"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "3단계: 검증된 한국어 cflko 계약 및 용어 정의 변경분 제시"
    alt "사람이 R1 또는 I1 반려"
        H-->>A: "반려 조항 ID 피드백 전달"
        A->>C: "계약 수정 후 검증 루프 재진입"
    else "사람이 계약 승인"
        H->>IR: "4단계: 평가 완료 ContractPackage를 JSON Spec IR로 로어링"
        IR-->>H: "결정론적 Spec IR v0.1.0 산출물"
    end
```

---

## 7. 다중 문서 계약 패키지와 템플릿 평가

> **명세 등급:** `v0.2` 아키텍처 청사진 (`internal/pkg`, `internal/template`, `internal/eval`) — `v0.3` Spec IR의 선행 단계

실무 시스템의 명세는 단일 마크다운 파일에 머물지 않습니다. 규모가 큰 상태 기계는 주제별 문서(`00-model.md`, `01-checkout.md`, `02-refund.md`, `99-invariants.md`)로 분할 작성되고, 전사 공통 타입은 전이 규칙이 전혀 없는 용어집 문서(`common/glossary.md`)로 분리됩니다. 또한 거시적 **계약 완결성**(전 필드 초기화 등)을 검증하지 않은 채 느슨한 아일랜드들을 곧바로 정형 검증 IR로 내리면 기저 단계(0단계)부터 증명이 깨지는 불완전 모델이 생성됩니다.

`v0.2`는 Go 패키지와 CUE 통합(Unification) 모델을 차용하여 **파일 단위 AST 파싱(`v0.1`)**과 **패키지 단위 계약서 템플릿 평가(`v0.2`)**를 분리함으로써 이 두 문제를 동시에 해결합니다.

### 다이어그램 7: 다중 문서 `ContractPackage` 통합 및 템플릿 평가 (`v0.2`)

```mermaid
flowchart TD
    subgraph SharedPkg["공유 용어집 패키지 (template: glossary/v1)"]
        G1["common/glossary.md (내보낸 상태 및 필드 AST)"]
    end

    subgraph ShardedPkg["분할 작성된 서비스 ContractPackage (template: state-machine/v1)"]
        F1["00-model.md (용어 정의 및 초기 상태 AST)"]
        F2["01-checkout.md (결제 규칙 R1..R4 AST)"]
        F3["02-refund.md (환불 규칙 R5..R7 AST)"]
        F4["99-invariants.md (전역 불변식 I1..I3 AST)"]
    end

    UNI["결정론적 슬롯 통합기 (파일 경로 사전순 병합)"]
    EVAL["계약서 템플릿 평가기 (internal/template + internal/eval)"]
    BND["평가 완료 ContractInstance (v0.3 Spec IR 로어링 준비 완료)"]
    DIAG["파일 간 통합 진단 (CFL-E401..E504 + RelatedSpan)"]

    G1 -->|"비순환 imports DAG (루트 SymbolEnv)"| EVAL
    F1 --> UNI
    F2 --> UNI
    F3 --> UNI
    F4 --> UNI
    UNI -->|"통합 슬롯 트리 (definitions, init, rules, invariants)"| EVAL
    EVAL -->|"슬롯 누락, 미초기화 필드 또는 Init 불변식 위반"| DIAG
    EVAL -->|"모든 템플릿 및 기저 제약 충족"| BND
```

### 동일 계약 분할(Sharding) vs 계약 간 참조(`imports`)

1. **논리적 `ContractPackage` (`1..N`개 분할 문서 = 단일 계약 인스턴스):**
   - `ContractPackage`는 동일한 계약에 속한 `1..N`개의 마크다운 문서를 묶습니다. 디렉터리(`cflko eval ./specs/order/`, 선택적 `contract.yaml` 또는 YAML 프론트매터 `contract: order`, `template: state-machine/v1`) 또는 단일 `.md` 파일(`N = 1`, 기본값 `contract: "main"`, `template: "state-machine/v1"`)에서 로드됩니다.
   - 참여하는 각 `.md` 파일은 `v0.1` 파서로 독립 파싱되며 모든 AST 노드에 원본 `SourceSpan.File`을 유지합니다.
   - **결정론적 슬롯 통합:** 정규화된 상대 경로의 사전순으로 파일을 정렬한 뒤 블록(또는 펜스 `slot=<name>` 아일랜드)을 대상 템플릿의 슬롯으로 병합합니다.
     - *합집합 슬롯* (`definitions`, `rules`, `invariants`): 정렬된 파일 순서대로 선언을 이어 붙이며, 서로 다른 두 파일에서 타입명·필드명·`CLAUSE_ID`가 중복되면 `Diagnostic.Related`에 선행 파일 위치를 담아 `CFL-E401`로 실패합니다.
     - *전역 완결성 슬롯* (`init`): 모든 분할 파일의 초기 상태 단언을 먼저 합친 뒤 패키지 전체 `필드` 집합에 대해 완결성(`CFL-E503`)을 검사하므로 `01-checkout.md`가 `00-model.md`의 `초기 상태`를 반복할 필요가 없습니다.
2. **계약 간 조합 (`imports` + `glossary/v1` 템플릿):**
   - 공통 도메인 타입 문서(`common/glossary.md`)는 `template: glossary/v1`을 선언하여 `init`이나 `rules` 없이 `definitions`만 단독 검증합니다.
   - 하위 `ContractPackage`는 비순환 패키지 DAG(`CFL-E501` 순환 차단, `SHA-256` 해시 캐싱)를 통해 `imports`를 해석하고 상위 `*types.SymbolEnv`를 주입받습니다.

### 내장 계약서 템플릿 및 평가 규칙

`N개 템플릿 × M개 백엔드` 조합 폭발을 막기 위해 수학적 검증 역할이 명확한 표준 내장 템플릿을 제공합니다.

| 템플릿 ID | 마일스톤 | 허용 / 필수 슬롯 | 스코프 평가 및 완결성 보장 |
| :--- | :--- | :--- | :--- |
| `state-machine/v1` | **v0.2** (기본) | **필수:** `definitions`(`>= 1` `필드`), `init`(엄격 평가 시 완전 초기화), `rules` 또는 `invariants`(`>= 1` 조항) | 1. 임포트된 용어집 + 패키지 `definitions`로 `SymbolEnv` 구성.<br/>2. **완결성 (`CFL-E503`):** 선언된 모든 `필드`가 상충 없이 `init`에서 제약되어야 함.<br/>3. **기저 조건·충돌 평가 (`CFL-E504`):** 구체 초기 상태를 Go(`internal/eval`)로 대입해 모든 `invariants` 만족 여부(`Init ⊨ Inv`)를 검증하고, 동일 가드에서 같은 필드를 상충 갱신하는 `MUST` 규칙을 거부. |
| `glossary/v1` | **v0.2** | **필수:** `definitions`(`>= 1` `상태` 또는 `필드`)<br/>**금지:** `init`, `rules`, `invariants` (`CFL-E502`) | 여러 하위 계약 패키지가 `imports`로 공유하는 도메인 어휘 전용 패키지를 검증. |
| `func-contract/v1` | **향후 (`v0.3+`)** | `inputs`(`Decl`), `outputs`(`Decl`), `preconditions`(`Assertion`), `postconditions`(`Assertion`) | 템플릿 주도 계층 `SymbolEnv` 예시: `preconditions`에는 `inputs`만 바인딩(`outputs` 참조 시 `CFL-E402`), `postconditions`에는 `inputs ∪ outputs` 바인딩. |

### `ContractPackage` 및 `TemplateEvaluator` 핵심 Go 인터페이스 (`v0.2`)

```go
package template

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/types"
)

type ContractPackage struct {
    Name        string         // 논리적 계약/모듈 식별자 (기본값 "main")
    TemplateID  string         // 내장 템플릿 ID (기본값 "state-machine/v1")
    Imports     []string       // 임포트된 용어집/패키지 경로 목록
    SourceFiles []string       // 사전순 정렬된 참여 호스트 .md 파일 경로
    Files       []*ast.FileAST // v0.1 파서가 생성한 파일별 절/블록 AST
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

## 8. 타입 Spec IR 스키마와 로어링

> **명세 등급:** `v0.3` 아키텍처 및 스키마 청사진 (`internal/ir`, `"schema_version": "0.1.0"`)

`v0.2`의 `TemplateEvaluator`가 오류 0건인 `*template.EvaluatedContract`를 생성하면 `v0.3`의 `internal/ir`이 이를 백엔드 중립 JSON **Spec IR**(`"schema_version": "0.1.0"`)로 결정론적 로어링합니다. 단일 파일 원시 아일랜드가 아니라 평가 완료 계약을 입력받으므로 `SpecIR`은 `"template"`과 `"source_files"`(`string[]`)를 기록하며, 각 엔티티의 `SourceSpan.File`은 실제 선언된 분할 `.md` 파일을 정확히 가리킵니다.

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

### 평가 완료 계약의 정규 Spec IR 로어링 규칙

1. **기본 타입 정규화:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"` (`"kind": "primitive"`), 사용자 `상태` 타입은 `"kind": "named"`.
2. **서술어 및 극성 로어링 (`Expr`):**
   - `초과하면` / `초과해야 한다` → `binary` `">"`
   - `이상이면` / `이상이어야 한다` → `binary` `">="`
   - `이하이면` / `이하여야 한다` / `이하이어야 한다` → `binary` `"<="`
   - `미만이면` / `미만이어야 한다` → `binary` `"<"`
   - `이면` / `면` / `이어야 한다` / `여야 한다` → `binary` `"=="`
   - `이 아니면` / `가 아니면` / `이 아니어야 한다` / `가 아니어야 한다` → `binary` `"!="`
   - 부정 수치 단언(`초과하지 않아야 한다`, `이상이 아니어야 한다`, `이하가 아니어야 한다`, `미만이 아니어야 한다`)은 대응 긍정 `binary` 비교식을 감싸는 `"kind": "unary", "op": "not"`으로 로어링합니다.
   - 불리언 연결어: `그리고` → `binary` `"and"`, `또는` → `binary` `"or"`.
   - 스칼라 리터럴 전용 필드: `int_lit`(`int_val`), `bool_lit`(`bool_val`: `참` → `true`, `거짓` → `false`), `str_lit`(`str_val`), `enum_lit`(`type_name`, `variant`), `field_ref`(`name`, `resolved_type`).
   - **불변식 이중 부정 금지:** `InvariantDecl.consequent`에 이미 전체 부정 극성(`"!="` 또는 `unary "not"`)이 반영되어 있으므로, 하위 검증기·코드 생성기는 항상 `antecedent => consequent`를 직접 평가해야 하며 `InvariantDecl.modality == "MUST_NOT"`을 근거로 추가 논리 부정을 적용해서는 안 됩니다.
3. **규칙 종류 및 액션 유니온 로어링:**
   - `RuleDecl.rule_kind`는 `modality`에서 유도됩니다: `"MUST"`·`"MAY"` → `"transition"`, `"MUST_NOT"` → `"prohibition"`(`CFL-E205`에 의해 항상 `len(actions) == 1`), `"SHOULD"` → `"advisory"`.
   - `변경하고`/`변경...` → `Action{"kind": "set", "target_field": ..., "value": ...}`, `유지하고`/`유지...` → `Action{"kind": "keep", "target_field": ...}`(`value` 생략).
4. **언어 Capability 산출 (`required_capabilities`):** 평가 완료 계약이 사용하는 언어 기능(`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`)만 사전순으로 집계합니다.
5. **결정론적 다중 파일 및 Non-Null 배열 직렬화:** `source_files`는 사전순 호스트 파일 경로를 기록하고, UTF-8 한글은 이스케이프하지 않으며(`SetEscapeHTML(false)`), 모든 최상위 `SpecIR` 슬라이스(`source_files`, `required_capabilities`, `types`, `fields`, `init`, `rules`, `invariants`)는 비어 있을 때 `null`이 아닌 `[]`로 직렬화합니다.

### 전체 로어링 JSON Spec IR 예시 (`N = 1` 기본 패키지 `spec/worker.md`)

섹션 3의 `spec/worker.md`를 단일 파일 `state-machine/v1` `ContractPackage`로 평가한 뒤 로어링한 JSON Spec IR:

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

## 9. Go 패키지 구조와 CLI 명세 및 파스 포레스트 확장

> **명세 등급:** 규범적 `v0.1` Go 패키지·CLI 청사진 + `v0.2`–`v0.4` 패키지 경계

Go 구현은 `v0.1` 코어 AST 파이프라인(`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `types` → `checker`)에서 **런타임 서드파티 의존성 0개**(`Go 1.24+`)를 목표로 하여 CI와 에이전트 샌드박스에서 빠르고 독립적으로 빌드되도록 합니다.

### 대상 저장소 및 Go 패키지 구조

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI 진입점, 서브커맨드 라우팅, 종료 코드 디스패치
├── internal/
│   ├── span/                # [v0.1] Position, SourceSpan, 행별 OffsetTable 좌표 변환
│   ├── diag/                # [v0.1] Diagnostic, RelatedSpan, CheckReport, 텍스트/JSON 포매터
│   ├── extract/             # [v0.1] Island (SectionSlug, Slot, Ignore), FenceExtractor
│   ├── token/               # [v0.1] Token Kind 열거형, 정규 서술어 테이블, 금지어 사전
│   ├── lexer/               # [v0.1] UTF-8 스캐너, # 주석, 3조건 NL 축약, 접미사 분리기
│   ├── ast/                 # [v0.1] 재사용 절 AST 노드 (Decl, CondExpr, Assertion, RuleStmt)
│   ├── parser/              # [v0.1] 이중 진입점 CFG 파서; [v0.3] SPPF ParseForest 차트 파서
│   ├── types/               # [v0.1] SymbolEnv 주입형 심볼 및 식/액션 타입 검사기
│   ├── checker/             # [v0.1] extract..types를 묶는 단일 파일 4패스 오케스트레이터
│   ├── pkg/                 # [v0.2] 다중 파일 ContractPackage 로더, 프론트매터/매니페스트, imports DAG
│   ├── template/            # [v0.2] 계약서 템플릿 스키마 (state-machine/v1, glossary/v1) 및 통합기
│   ├── eval/                # [v0.2] 구체 Go AST 평가기 (Init ⊨ Inv 기저 검증 및 규칙 충돌 검사)
│   ├── ir/                  # [v0.3] EvaluatedContract -> SpecIR v0.1.0 로어링 및 결정론적 JSON
│   └── emit/                # [v0.4] 언어 Capability 협상기 및 정형 백엔드 에미터
├── docs/
│   ├── design.md            # 통합 영문 아키텍처 및 기술 명세
│   └── design.ko.md         # 통합 한국어 아키텍처 및 기술 명세
├── testdata/
│   ├── valid/               # 단일 파일 AST (v0.1) 및 다중 파일 패키지 (v0.2) 골든 픽스처
│   └── invalid/             # CFL-E0xx..E5xx 진단 골든 픽스처
├── go.mod
├── README.md
└── README.ko.md
```

**패키지 비순환 의존성 규칙:** 의존성은 엄격히 아래 방향으로만 흐릅니다.
`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `types` → `checker` → `pkg` → `template` → `eval` → `ir` → `emit` → `cmd/cflko`.

### 마일스톤별 `cflko` CLI 서브커맨드 명세

| 서브커맨드 | 마일스톤 | 개요 및 주요 플래그 | 주요 소비자 |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | `.md` 파일에 대해 Pass 1–4 실행(`v0.1`은 파일 기본 `SymbolEnv`, `v0.2`에서 디렉터리 `ContractPackage` 자동 인식).<br/>플래그: `--format text\|json`(기본 `text`), `--strict-warnings`, `--max-errors <n>` | LLM 자가 수리 루프(`--format json`), CI PR 게이트, 작성자 |
| `cflko ast [flags] <path>` | **v0.1** | `<path>`에서 `extract` + Pass 1–3(`--typed` 지정 시 Pass 4 포함)을 실행하고 절/블록 AST를 결정론적 JSON으로 출력.<br/>플래그: `-o, --output <file>`, `--typed` | 파서 검증, AST 골든 테스트, 템플릿 툴링 |
| `cflko extract [flags] <path>` | **v0.1** | 추출된 `Island` 메타데이터(`SectionSlug`, `Slot`, `Ignore`, `OffsetTable`)를 JSON으로 덤프. | 추출기 디버깅, 에디터 통합 테스트 |
| `cflko version` | **v0.1** | `cflko` 바이너리 버전과 지원 문법·스키마 버전 출력. | 툴링 및 CI 환경 확인 |
| `cflko eval [flags] <file-or-dir>` | **v0.2** | `1..N` 파일 `ContractPackage`(+ `imports`)를 로드하여 계약서 템플릿 적합성·완결성 및 기저 `Init ⊨ Inv` 조건 평가.<br/>플래그: `--template <id>`, `--format text\|json` | 다중 문서 계약 검증, 3단계 인간 승인 게이트 |
| `cflko ir [flags] <file-or-dir>` | **v0.3** | 전체 `cflko eval` 파이프라인 통과 시 정규 JSON **Spec IR (`0.1.0`)** 출력.<br/>플래그: `-o, --output <file>`(기본 `stdout`), `--compact` | 하위 검증 도구, v0.4 에미터 |
| `cflko emit --target <backend> [flags] <file-or-dir>` | **v0.4** | 평가 완료 `ContractPackage`를 `SpecIR`로 로어링한 뒤 언어 Capability 협상 및 `Emitter`(`lean4`, `quint`, `contracts`) 실행.<br/>플래그: `--target <name>`, `-o, --out-dir <dir>`, `--allow-advisory` | 정형 검증 및 계약 테스트 파이프라인 |

### 표준 스트림 및 결정론적 종료 코드 계약

- `cflko check --format json` 또는 `cflko eval --format json` 실행 시 오류가 발생하더라도 `stdout`은 항상 유효한 `CheckReport` JSON(`{"valid": bool, "diagnostics": [...]}`)을 출력합니다.

| 종료 코드 | 의미 | 발생 조건 |
| :--- | :--- | :--- |
| `0` | **성공** | 모든 활성 `cflko` 아일랜드 및 템플릿 검증 통과(`cflko check`에서 0-아일랜드 산문 파일은 `--strict-warnings` 미지정 시 `CFL-W002`와 함께 `0`). |
| `1` | **명세 또는 템플릿 오류** | 1건 이상의 `CFL-E0xx`–`CFL-E5xx` 오류 발생(또는 `--strict-warnings` 활성화 시 경고 발생). |
| `2` | **CLI 사용법 또는 I/O 오류** | 잘못된 CLI 플래그, 존재하지 않거나 읽을 수 없는 파일·디렉터리 경로. |
| `3` | **백엔드 Capability 불일치 (`v0.4`)** | `SpecIR`은 유효하나 지정 `--target` 에미터가 `required_capabilities` 중 일부를 미지원(`CFL-E601`). |

### 직교적 편의성 확장: SPPF 모호성 교정 (`v0.3`)

`v0.1`이 이미 명시적 대괄호(`[ ... ]`)로 유일 AST를 보장(`CFL-E301`)하므로, 비괄호 혼합 조건 초안에 대해 경쟁 해석(`(A ∧ B) ∨ C` vs `A ∧ (B ∨ C)`)을 열거해 `Diagnostic.Candidates`에 제시하는 Earley/SPPF 차트 파서(`ParseForest.Cardinality() >= 2` → `CFL-E302`) 업그레이드는 `ContractPackage` 평가 및 `SpecIR` 로어링과 완전히 직교적으로 결합됩니다.

---

## 10. 정형 검증 에미터와 Capability 협상

> **명세 등급:** 아키텍처 확장 계약 (`v0.4`, `internal/emit`)

정형 검증 백엔드마다 검증 역할이 다릅니다. **Lean 4**는 귀납 타입·상태 구조체·`Init` 술어 및 연역적 보존 증명 의무(`Init s → Inv s`, `Inv s ∧ Step s s' → Inv s'`)를 생성하고, **Quint**는 유한 상태 전이 시스템(`action init`, `action step`, 불변식)을 탐색하며, **계약 테스트 에미터**는 실행 가능한 런타임·속성 검사를 합성합니다.

백엔드가 표현할 수 없는 명세 의미를 조용히 누락하는 문제를 원천 차단하기 위해 `v0.4`는 **백엔드 출력 타깃(`--target lean4 | quint | contracts`)**과 **`SpecIR` 언어 Capability 협상(`spec.RequiredCapabilities ⊆ emitter.Capabilities()`)**을 엄격히 분리합니다.

### 규범적 `Emitter` 및 언어 `Capability` Go 인터페이스

```go
package emit

import (
    "context"

    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/ir"
)

// Capability는 평가 완료된 SpecIR 계약이 사용하는 언어/모델 의미 기능을 식별한다.
type Capability string

const (
    CapStateEnums      Capability = "state_enums"      // 상태 유한 열거형 타입 및 variant
    CapNumericCmp      Capability = "numeric_cmp"      // Nat / Int 대소 비교 (>, >=, <, <=)
    CapStateMachine    Capability = "state_machine"    // 초기 상태 + 규칙 전이/금지 (MUST / MUST_NOT)
    CapInvariants      Capability = "invariants"       // 불변식 보편 상태 속성
    CapModalMay        Capability = "modal_may"        // 비결정론적 허용 전이 (할 수 있다)
    CapModalShould     Capability = "modal_should"     // 권고 정책 규칙 (하는 것을 권장한다)
    CapUnboundedString Capability = "unbounded_string" // 무한 도메인 문자열(String) 필드
)

// Artifact는 생성된 정형 모델 또는 테스트 소스 파일이다.
type Artifact struct {
    RelPath string // --out-dir 기준 상대 경로 (예: "WorkerTimeout.lean")
    Content []byte // 다중 파일 SHA-256 드리프트 해시가 기록된 결정론적 UTF-8 생성 소스
}

// Emitter는 검증된 SpecIR 계약을 타깃 백엔드 산출물로 변환한다.
type Emitter interface {
    Name() string
    Capabilities() []Capability
    Emit(ctx context.Context, spec *ir.SpecIR) ([]Artifact, []diag.Diagnostic)
}
```

### Capability 협상 매트릭스

`Emitter.Emit` 호출 전 `Negotiate` 게이트가 `missing = spec.RequiredCapabilities \ emitter.Capabilities()`를 계산하며, `len(missing) > 0`이면 **종료 코드 `3`**과 함께 원인 조항의 원본 파일 `SourceSpan`을 가리키는 `CFL-E601`을 출력합니다.

| 언어 Capability | 유발 `cflko` 구문 | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` `{ ... }` 열거형 선언 | 지원 (`inductive`) | 지원 (sum / variant 타입) | 지원 (타입 열거형 상수) |
| `numeric_cmp` | `자연수` / `정수` 필드 및 비교 | 지원 (`Nat` / `Int` 술어) | 지원 (`int` + `Nat >= 0` 가드) | 지원 (수치 단언) |
| `state_machine` | `초기 상태`, `규칙` (`transition` / `prohibition`) | 지원 (`Init`, `Step`, `ActionInv` + 정리 골격) | 지원 (`action init`, `action step`, 전이 제약) | 지원 (상태 전이 실행기 및 금지 검사) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | 지원 (`def Inv : State → Prop` + 보존 의무) | 지원 (`val inv : bool` 상태 불변식) | 지원 (전이 후 불변식 단언 훅) |
| `modal_may` | `~할 수 있다` (`MAY`) 규칙 | 지원 (관계형 `Step` 선언지) | 지원 (`any` 비결정론적 선택) | 지원 (허용 사후 상태 검증기) |
| `modal_should` | `~하는 것을 권장한다` (`SHOULD`) 규칙 | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | 지원 (비치명적 텔레메트리/경고 훅) |
| `unbounded_string` | `문자열` (`String`) 필드 선언 | 지원 (`String`) | **거부 (`CFL-E601`)** *(유한 도메인 제한 미설정 시)* | 지원 (임의 `string` 값) |
