# cflko 아키텍처 및 언어 설계 명세

> 🌐 [English](design.md) | **한국어**

> **문서 상태:** 구현 전 아키텍처 및 규범적 v0.1 기술 명세  
> **대상 Go 모듈:** `github.com/routis819/cflko` (Go)  
> **Spec IR 스키마 버전:** `0.1.0`

**cflko**는 한국어 기술 명세를 위한 문맥 자유 언어(CFL) 부분집합, 결정론적 체커 및 파서입니다. 인간 이해관계자와 LLM 에이전트가 자연어 한국어 요구사항을 감사 가능하고 구문적으로 모호성 없는 계약으로 정형화한 뒤, 정형 검증(Lean 4, Quint) 및 계약 테스트 생성을 위한 백엔드 중립 **Spec IR**로 결정론적 로어링할 수 있게 합니다.

이 문서는 두 가지 엔지니어링 역할을 수행합니다.

1. **아키텍처 확장 계약 (섹션 1–2, 9–10):** 종단 간 인간 참여형 워크플로, 신뢰 경계, v0.1–v0.4 계층형 시스템 아키텍처, v0.2 파스 포레스트 모호성 진단, v0.3 다중 파일 모듈 DAG·템플릿 검증 경계, v0.4 Capability 협상 정형 에미터를 정의합니다.
2. **규범적 v0.1 구현 청사진 (섹션 3–8):** 호스트-아일랜드 `SourceSpan` 좌표 계산식, 백틱 식별자와 정규 단일 표면형 한국어 서술어·조사 기반 UTF-8 어휘 토큰화, 4대 핵심 구문(`용어 정의`, `초기 상태`, `규칙`, `불변식`)의 형식 EBNF 문법, 4패스 체커 및 `CFL-E*` 진단 코드 카탈로그, JSON Spec IR v0.1 스키마, Go 패키지 구조 및 CLI 명세를 확정합니다.

---

## 목차

1. [워크플로와 신뢰 모델](#1-워크플로와-신뢰-모델)
2. [계층형 시스템 아키텍처](#2-계층형-시스템-아키텍처)
3. [컨테이너 추출과 SourceSpan 매핑](#3-컨테이너-추출과-sourcespan-매핑)
4. [어휘 모델과 금지어 사전](#4-어휘-모델과-금지어-사전)
5. [v0.1 형식 문법과 한국어 양태](#5-v01-형식-문법과-한국어-양태)
6. [체커 파이프라인, 진단 및 자가 수리 루프](#6-체커-파이프라인-진단-및-자가-수리-루프)
7. [타입 Spec IR v0.1 스키마와 로어링](#7-타입-spec-ir-v01-스키마와-로어링)
8. [Go 패키지 구조와 CLI 명세](#8-go-패키지-구조와-cli-명세)
9. [로드맵 확장: 모호성 진단과 모듈 계약](#9-로드맵-확장-모호성-진단과-모듈-계약)
10. [정형 검증 에미터와 Capability 협상](#10-정형-검증-에미터와-capability-협상)

---

## 1. 워크플로와 신뢰 모델

자연어 한국어 산문은 도메인 탐색 속도가 매우 빠르지만 주어 생략, 불리언 결합 범위 모호성, 주관적 수식어(`적절히`, `빠르게`, `필요 시`)가 빈번합니다. 반대로 Lean 4나 Quint 같은 정형 언어로 직접 작성하면 모호성은 사라지지만 비개발자 도메인 리뷰어가 감사에서 배제됩니다.

`cflko`는 창의적 LLM 합성과 결정론적 컴파일러 검증, 인간 승인을 분리한 **4단계 인간 참여형 파이프라인**으로 이 딜레마를 해결합니다.

### 다이어그램 1: 4단계 인간 참여형 워크플로와 신뢰 경계

```mermaid
flowchart TD
    subgraph HumanZone["인간 이해관계자 신뢰 영역"]
        S1["1단계: 브레인스토밍 (자유로운 자연어 한국어 논의)"]
        S3{"3단계: 검토 및 승인 (감사 가능한 한국어 계약)"}
    end

    subgraph CompilerZone["LLM 에이전트 및 결정론적 컴파일러 영역"]
        S2Draft["2a단계: LLM이 cflko 계약 아일랜드 합성"]
        S2Check{"2b단계: 결정론적 cflko 체커"}
        S4IR["4a단계: 유일 AST를 Typed Spec IR (JSON v0.1)로 로어링"]
        S4Emit["4b단계: Capability 검증 에미터 (Lean 4 / Quint / 테스트)"]
    end

    S1 -->|"도메인 목표 및 엣지 케이스"| S2Draft
    S2Draft -->|"cflko 펜스를 포함한 마크다운 문서"| S2Check
    S2Check -->|"구조화된 JSON 진단 (CFL-E0xx..E4xx)"| S2Draft
    S2Check -->|"오류 0건 및 유일 파스 트리"| S3
    S3 -->|"특정 조항 ID 반려 (R1 / I1)"| S1
    S3 -->|"계약 및 용어 정의 승인"| S4IR
    S4IR -->|"검증된 Spec IR v0.1"| S4Emit
```

### 단계별 책임과 신뢰 경계

| 단계 | 주체 | 입력 산출물 | 출력 산출물 | 신뢰 및 결정론 보장 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 브레인스토밍** | 사람 + LLM 에이전트 | 비공식 요구사항, 이슈 메모, 엣지 케이스 질의 | 자연어 한국어 논의 산문 | **비신뢰·모호 영역:** ```` ```cflko ```` 바깥 산문은 컴파일러에서 어떤 의미적 효력도 갖지 않습니다. |
| **2. 정형화** | LLM 에이전트 + `cflko check` | 자연어 한국어 합의 내용 | 마크다운 내 검증된 ```` ```cflko ```` 블록 | **기계 검증 구문·타입:** `cflko check --format json`이 종료 코드 `0`(`valid: true`, 유일 AST)을 반환할 때까지 LLM 초안은 신뢰하지 않습니다. |
| **3. 검토 및 승인** | 인간 리뷰어 | 검증된 한국어 `cflko` 계약 + `용어 정의` 변경분 | 승인된 계약 또는 조항별 반려(`R1`, `I1`) | **의미적 권한 게이트:** 사람은 AST와 상태 기계 해석이 수학적으로 고정된 한국어 규칙을 감사합니다. |
| **4. 검증 및 빌드** | `cflko ir` + 에미터 | 승인된 마크다운 계약 | JSON **Spec IR** (`v0.1.0`) 및 정형 모델(v0.4) | **결정론적 로어링:** 동일한 입력 바이트는 항상 바이트 단위로 동일한 Spec IR을 생성하며 미지원 백엔드 기능은 명시적으로 실패합니다. |

### 핵심 신뢰 불변 조건

1. **산문 격리 (Prose Isolation):** 주변 마크다운 서술은 사람의 맥락 이해를 돕고 ```` ```cflko ```` 내부 `# ...` 주석은 작성 메모를 허용하지만, 추출된 ```` ```cflko ```` 아일랜드 내부의 비주석 토큰만 파서·심볼 테이블·Spec IR에 진입합니다.
2. **묵시적 추론 금지:** 컴파일러는 생략된 주어, 혼합된 `그리고`/`또는`의 우선순위, 미선언 상태 리터럴을 임의로 추측하지 않습니다. 모든 위반은 호스트 파일 좌표에 매핑된 `CFL-E*` 진단으로 보고됩니다.
3. **정규 단일 표면형 최소주의:** `v0.1`의 모든 의미 연산자는 하나의 정규 한국어 표면 패턴에만 매핑되며(음운론적 조사·서술격 이형태만 동형 처리), 서로 다른 작성자나 LLM 실행이 동일한 논리를 일관되게 표현하도록 보장합니다.

---

## 2. 계층형 시스템 아키텍처

`cflko`는 컨테이너 포맷(마크다운, 템플릿, Org-mode), 언어 검증 규칙, 정형 검증 대상이 `v0.1`–`v0.4`에 걸쳐 독립적으로 진화할 수 있도록 네 개의 수평 계층으로 엄격히 분리됩니다.

### 다이어그램 2: v0.1–v0.4 계층형 시스템 아키텍처

```mermaid
flowchart TD
    subgraph Layer1["계층 1: 호스트 컨테이너 추출기"]
        FE["FenceExtractor (v0.1 마크다운 cflko 펜스)"]
        TE["TemplateExtractor (v0.3 계약 슬롯 스키마)"]
        OE["OrgExtractor (향후 컨테이너 어댑터)"]
    end

    subgraph Layer2["계층 2: 컨테이너 비종속 코어 프론트엔드 (Go)"]
        ISL["정규화 Island 스트림 (SectionSlug, SourceSpan, Body)"]
        LEX["Pass 1-2: UTF-8 렉서, 금지어 및 양태 표면 린트"]
        PAR["Pass 3: CFG 파서 및 파스 포레스트 유일성 (v0.1 / v0.2)"]
        SEM["Pass 4: AST 심볼 테이블, 타입 검사 및 모듈 DAG (v0.1 / v0.3)"]
        DIAG["진단 엔진 (호스트 SourceSpan, CFL-E 코드, 수정 힌트)"]
    end

    subgraph Layer3["계층 3: 정규 중간 표현"]
        AST["타입 검증 완료 유일 AST"]
        IR["Typed Spec IR (JSON Schema v0.1.0)"]
    end

    subgraph Layer4["계층 4: Capability 협상 백엔드 (v0.4)"]
        NEG["Capability 협상기 (요구 언어 기능 vs 백엔드 지원)"]
        LEAN["LeanEmitter (inductive, structure, Init, Prop 정리)"]
        QUINT["QuintEmitter (init, 상태 기계 액션, 불변식)"]
        TEST["ContractTestEmitter (속성 및 런타임 검사)"]
    end

    FE --> ISL
    TE --> ISL
    OE --> ISL
    ISL --> LEX
    LEX -->|"CFL-E1xx / E2xx"| DIAG
    LEX -->|"토큰 스트림"| PAR
    PAR -->|"CFL-E3xx (0개 또는 2개 이상 트리)"| DIAG
    PAR -->|"유일 AST (trees == 1)"| SEM
    SEM -->|"CFL-E4xx / E5xx"| DIAG
    SEM -->|"검증 완료 AST"| AST
    AST --> IR
    IR --> NEG
    NEG -->|"미지원 기능 (CFL-E601)"| DIAG
    NEG -->|"Lean 4 타깃"| LEAN
    NEG -->|"Quint 타깃"| QUINT
    NEG -->|"계약 테스트 타깃"| TEST
```

### 아키텍처 분리 원칙

- **컨테이너 비종속 코어 (계층 1 → 계층 2 경계):** 추출기는 원본 호스트 파일(`v0.1`에서는 `.md`)을 읽어 오프셋 변환 테이블과 유니코드 보존 `SectionSlug`를 포함한 정규화 `Island` 슬라이스를 출력합니다. 렉서와 파서는 마크다운 라이브러리를 임포트하거나 펜스 문법을 알지 못합니다.
- **형태소 분석기 없는 토큰화 (계층 2 렉서):** 도메인 식별자와 열거형 리터럴을 백틱(`` `timeout` ``, `` `중단됨` ``)으로 감싸 식별자 추출을 단순 구분자 스캔으로 환원합니다. 후행 한국어 조사(`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`)와 닫힌 서술어-양태 접미사는 NLP 형태소 분석기 없이 결정론적으로 스캔합니다.
- **구문 우선·의미 후행 파이프라인 (계층 2):** 토큰 수준 표면 린트(Pass 1–2) → CFG 구문 파싱 및 유일 AST 생성(Pass 3) → 타입이 부여된 AST 위에서의 심볼·타입 분석(Pass 4) 순서로 실행합니다.
- **백엔드 중립 Spec IR (계층 3 → 계층 4 경계):** 프론트엔드는 버전이 고정된 타입 JSON **Spec IR**(`"schema_version": "0.1.0"`)에서 종료되며, 정형 검증 백엔드는 명시적 Capability 협상 후 `SpecIR`만 소비합니다.

### 마일스톤별 기능 진화 (v0.1–v0.4)

| 마일스톤 | 계층 1 (컨테이너) | 계층 2 (프론트엔드·체커) | 계층 3 (Spec IR) | 계층 4 (에미터) |
| :--- | :--- | :--- | :--- | :--- |
| **v0.1** | CommonMark §4.5 가드, `SectionSlug`, `SourceSpan` 매핑을 갖춘 ```` ```cflko ```` `FenceExtractor` | 백틱·정규 서술어 렉서, `#` 주석, 4대 핵심 구문(`용어 정의`, `초기 상태`, `규칙`, `불변식`), 4패스 체커, `--format json` 진단 | JSON Spec IR `v0.1.0` (`types`, `fields`, `init`, `actions[]`·`rule_kind` 포함 `rules`, `invariants`) | 없음 (검증된 JSON Spec IR 출력까지) |
| **v0.2** | 변경 없음 | 비괄호 초안에 대한 일반화 Earley/차트 파스 포레스트 모호성 탐지(`trees >= 2`, `CFL-E302`) 및 반사실적 대괄호 교정 후보 제시 | 선택적 모호성 해소 메타데이터 추가 | 없음 |
| **v0.3** | 필수 섹션·슬롯 스키마·ID 패턴을 검증하는 `TemplateExtractor` | 다중 파일 모듈 네임스페이스(`imports`/`exports`), 비순환 DAG 정렬(`CFL-E5xx`), SHA-256 증분 캐싱 | 다중 모듈 `imports`/`exports` 그래프 반영 | 없음 |
| **v0.4** | 변경 없음 | 계약-IR 드리프트 검증 | 동결된 `v0.1.x` 언어 Capability 태그 | `Emitter` 협상(`CFL-E601`) 및 정형 검증 백엔드(`LeanEmitter`, `QuintEmitter`) |

---

## 3. 컨테이너 추출과 SourceSpan 매핑

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/span`, `internal/extract`)

`cflko` 계약은 인간 중심 호스트 문서 안에 삽입되므로, 모든 진단(`CFL-E*`, `CFL-W*`)과 로어링된 `SpecIR` 노드는 추출된 부분 문자열 기준이 아니라 **호스트 파일의 좌표계**로 위치를 보고해야 합니다. 동시에 코어 렉서와 파서는 마크다운 펜스 규칙을 전혀 몰라야 합니다.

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

// SourceSpan은 호스트 파일 내 반열린 구간 [Start, End)를 표현한다.
type SourceSpan struct {
    File  string   `json:"file"`
    Start Position `json:"start"`
    End   Position `json:"end"`
}
```

`Extractor` 구현체는 행별 `OffsetTable`과 출처 추적 전용 `SectionSlug`(모듈 심볼 스코프와 분리)를 포함한 정규화 `Island` 레코드를 출력합니다.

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

1. **여는 펜스 인식 및 CommonMark §4.5 인라인 백틱 가드:**
   - `Prose` 상태에서 `0..3`개의 ASCII 공백 뒤에 동일한 펜스 문자(`fenceChar` ∈ {`` ` ``, `~`})가 `fenceLen >= 3`개 연속되고 선택적 info string이 이어지면 여는 펜스 후보로 검사합니다.
   - **CommonMark §4.5 제약:** `fenceChar`가 백틱(`` ` ``)일 때 같은 행의 나머지 문자열(info string)에는 `` ` `` 문자가 **포함될 수 없습니다**. 따라서 ```` ```cflko``` 블록은... ````처럼 인라인 코드 스팬으로 시작하는 산문 행은 펜스로 오인되지 않고 일반 산문으로 유지됩니다.
   - 앞뒤 공백을 제거한 info string의 첫 토큰을 `lang`이라 할 때:
     - `lang == "cflko"`이면 `CaptureCflko` 상태로 전환하고 `FenceIndent`(`0..3`) 및 직전 ATX 헤딩의 `SectionSlug`를 기록합니다.
     - 그 외(빈 info string이나 ```` ````markdown ```` 문서 래퍼 포함)는 `SkipForeignFence` 상태로 진입하여 내부에 포함된 짧은 길이(`< fenceLen`)의 ```` ```cflko ```` 예시를 리터럴 외국어 텍스트로 건너뜁니다.
2. **유니코드 보존 `SectionSlug` 정규화:**
   - 헤딩 텍스트에서 선행 `#`과 후행 `#`을 제거하고, ASCII 영문은 소문자화하며, 모든 유니코드 문자·숫자(`unicode.IsLetter(r) || unicode.IsNumber(r)`, 예: `## 상태 모델 및 계약` → `"상태-모델-및-계약"`)를 보존합니다. 공백과 하이픈 연속은 단일 `-`로 축약하고 나머지 문장부호는 제거하며, 결과가 비어 있으면 `"default"`를 사용합니다.
   - `SectionSlug`는 `RuleDecl`과 `InvariantDecl`의 출처 메타데이터일 뿐이며, **`v0.1` 심볼 해석은 항상 호스트 파일 모듈 전체**를 스코프로 합니다.
3. **본문 수집, 닫는 펜스 및 0-아일랜드 파일 정책:**
   - `CaptureCflko` 내부 각 행에서 최대 `FenceIndent`개의 선행 ASCII 공백(`0x20`)을 제거(`ColStripped[i]`)하고 `\r\n`을 `\n`으로 정규화하며, 들여쓰기 제거 직후의 호스트 바이트 오프셋을 `LineHostBytes[i]`에 기록합니다.
   - `^[ ]{0,3}<fenceChar>{fenceLen,}[ \t]*$`에 일치하는 행에서 `CaptureCflko`를 종료합니다. 닫히지 않고 `EOF`에 도달하면 여는 펜스 행을 가리키는 `CFL-E001`을 방출합니다.
   - 추출된 아일랜드에 비주석 토큰이 0개이면 `CFL-E002`를 방출합니다.
   - 호스트 파일 내 ```` ```cflko ```` 블록 자체가 **0개**인 경우, `cflko check`는 디렉터리 일괄 검사를 허용하도록 경고 `CFL-W002`(기본 exit `0`, `--strict-warnings` 시 exit `1`)를 보고하고, `cflko ir`와 `cflko emit`은 오류 `CFL-E002`(exit `1`)로 거부합니다.

### 다이어그램 3: `FenceExtractor` 파이프라인과 `SourceSpan` 호스트 좌표 변환

```mermaid
flowchart LR
    subgraph HostLayer["호스트 문서 공간 (Markdown)"]
        MD["호스트 파일 (spec/worker.md)"]
        FSM["FenceExtractor 상태 기계 (Prose / SkipForeign / CaptureCflko)"]
    end

    subgraph IslandLayer["아일랜드 로컬 컴파일러 공간"]
        ISL["Island 본문 + SectionSlug + OffsetTable (LineHostBytes, ColStripped)"]
        CORE["렉서 및 파서 (1-기반 아일랜드 로컬 스팬)"]
    end

    subgraph OutputLayer["호스트 좌표 매핑 출력"]
        MAP["SpanMapper.ToHost (행, 룬 열, UTF-8 바이트)"]
        OUT["진단 (CFL-E* / CFL-W*) 및 Spec IR v0.1 SourceSpan"]
    end

    MD -->|"원본 UTF-8 바이트"| FSM
    FSM -->|"미닫힘 펜스 (CFL-E001) 또는 0-아일랜드 (W002/E002)"| OUT
    FSM -->|"LF 정규화 본문 + 행별 오프셋 테이블"| ISL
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
   - `INT_LIT`은 `-?[0-9]+`로 매칭합니다(공백 없이 `-`와 숫자가 붙은 `0`, `30`, `-1`, `-100`). 음수 리터럴은 `정수`(`Int`)에 허용되며 `자연수`(`Nat`)에 사용하면 Pass 4(`CFL-E404`)에서 거부됩니다.
4. **조사·서술격 이형태 동형화 및 무구분자 한글 키워드 경계:** 후행 한국어 조사(`이`/`가`, `은`/`는`, `을`/`를`, `으로`/`로`)와 서술격 어미(`이면`/`면`, `이 아니면`/`가 아니면`, `이어야 한다`/`여야 한다`, `이 아니어야 한다`/`가 아니어야 한다`)는 받침 유무에 따른 이형태 쌍을 동일한 토큰 종류로 정규화합니다. 백틱 구분자가 없는 한글 키워드 어간(`시스템`, `참`, `거짓`)은 조사나 서술격 어미와 직접 결합하므로(`시스템은`, `참이면`, `참으로`, `거짓이어야 한다`), 스캐너는 `[가-힣]+` 전체를 탐욕적으로 먼저 자르지 않고 뒤에 공백·문장부호·유효 조사/서술격 접미사가 이어질 때 키워드 어간 접두 매칭으로 분리해야 합니다.
5. **정규 단일 표면형 서술어 분리:**
   - 타동사형 `>`(`초과하면`, `초과해야 한다`, `초과하지 않아야 한다`)는 목적격 조사 `PART_OBJ`(`을`/`를`)를 동반합니다(`30을 초과하면`).
   - 명사+서술격형 `>=`, `<=`, `<`(`이상`, `이하`, `미만`)은 서술격 어미와 직접 결합(`이상이면`, `이상이어야 한다`, `이하여야 한다`, `미만이면` 등)하며 `PART_OBJ`를 **허용하지 않습니다**(`*3을 이상이면`, `*30을 미만해야 한다` 차단).
   - 동치·부등치(`==`, `!=`)는 서술격 형식(`~이면`/`~이 아니면`, `~이어야 한다`/`~이 아니어야 한다`)만 허용하며 동의어(`와/과 같-`, `동일-`, `다르-`)는 `v0.1`에서 제외합니다.
   - 액션은 고정 주체 `시스템`과 상태 갱신 `변경`, 유지 `유지`만 허용합니다(`설정`, `거부`, `반환`, `초기화` 제외).

### v0.1 토큰 분류표

| 분류 | 토큰 종류 | 정규 표면형 / 패턴 | 의미적 역할 |
| :--- | :--- | :--- | :--- |
| **블록 헤더** | `KW_DEFS`, `KW_INIT`, `KW_RULE`, `KW_INV` | `용어 정의`, `초기 상태`, `규칙`, `불변식` | 최상위 선언 블록 헤더 |
| **용어 키워드** | `KW_STATE`, `KW_FIELD` | `상태`, `필드` | 용어 정의 항목 구분자 |
| **제어 및 주체** | `KW_IF`, `KW_AND`, `KW_OR`, `KW_SYSTEM` | `만약`, `그리고`, `또는`, `시스템` | 필수 조건 도입어, 불리언 연산자, 고정 시스템 주체 |
| **기본 타입** | `PRIM_TYPE` | `자연수` (`Nat`), `정수` (`Int`), `불리언` (`Bool`), `문자열` (`String`) | 내장 스칼라 타입 |
| **조항 ID** | `CLAUSE_ID` | `[A-Z][A-Z0-9_-]*` (예: `R1`, `I1`, `SAFE_01`) | 인간 검토용 안정적 규칙·불변식 식별자 |
| **도메인 식별자** | `IDENT` | `` `[^`\r\n]+` `` (예: `` `Status` ``, `` `timeout` ``, `` `중단됨` ``) | 사용자 정의 상태 타입, 필드, 열거형 variant |
| **스칼라 리터럴** | `INT_LIT`, `BOOL_LIT`, `STR_LIT` | `-?[0-9]+`, `참` \| `거짓`, `"[^"\r\n]*"` | 정수, 불리언, UTF-8 문자열 상수 |
| **주격·보조사** | `PART_SUBJ`, `PART_TOPIC` | `이` \| `가` (`PART_SUBJ`), `은` \| `는` (`PART_TOPIC`) | 문법적 주어 표지 |
| **목적격·방향 조사** | `PART_OBJ`, `PART_DIR` | `을` \| `를` (`PART_OBJ`), `으로` \| `로` (`PART_DIR`) | 직접 목적어/임계값 표지 및 전이 목표값 표지 |
| **조건형 비교 어미** | `COND_GT`, `COND_NOM_CMP`, `COND_COP_EQ`, `COND_COP_NEQ` | `초과하면` (`>`); `이상이면` (`>=`) \| `이하이면` (`<=`) \| `미만이면` (`<`); `이면` \| `면` (`==`); `이 아니면` \| `가 아니면` (`!=`) | `만약 [ ... ],` 내부 원자 조건 종결 |
| **단언형 서술 어미** | `ASSERT_GT`, `ASSERT_NOM_CMP`, `ASSERT_COP_EQ`, `ASSERT_COP_NEQ` | `초과해야 한다` / `초과하지 않아야 한다`; `이상이어야 한다` / `이상이 아니어야 한다` / `이하여야 한다` \| `이하이어야 한다` / `이하가 아니어야 한다` / `미만이어야 한다` / `미만이 아니어야 한다`; `이어야 한다` \| `여야 한다`; `이 아니어야 한다` \| `가 아니어야 한다` | `초기 상태` 항목 및 `불변식` 단언 종결 (`MUST` / `MUST_NOT`) |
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

## 5. v0.1 형식 문법과 한국어 양태

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/ast`, `internal/parser`)

`v0.1` 문맥 자유 문법(CFG)은 용어 정의(`용어 정의`), 선택적 초기 상태 제약(`초기 상태`), 상태 기계 전이 규칙(`규칙`), 보편 상태 불변식(`불변식`)의 4대 최상위 블록을 통일된 `만약 [ ... ],` 조건절과 다중 원자 액션 연쇄로 정의합니다.

### v0.1 형식 EBNF 문법

ISO/IEC 14977 표기법(`{ X }` 0회 이상 반복, `[ X ]` 선택, `( X | Y )` 대안, 대문자는 섹션 4의 렉서 터미널)을 따릅니다.

```ebnf
(* 최상위 아일랜드 구조 *)
spec_island      = { NL } , top_block , { { NL } , top_block } , { NL } ;
top_block        = def_block | init_block | rule_block | invariant_block ;

(* 1. 용어 정의 *)
def_block        = KW_DEFS , COLON , NL , def_item , { def_item } ;
def_item         = DASH , ( state_def | field_def ) , NL ;
state_def        = KW_STATE , IDENT , COLON , LBRACE , IDENT , { COMMA , IDENT } , RBRACE ;
field_def        = KW_FIELD , IDENT , COLON , type_ref ;
type_ref         = PRIM_TYPE | IDENT ;

(* 2. 초기 상태 (선택 블록) *)
init_block       = KW_INIT , COLON , NL , init_item , { init_item } ;
init_item        = DASH , prop_clause , DOT , NL ;

(* 3. 행동 규칙: 규칙 <ID> *)
rule_block       = KW_RULE , CLAUSE_ID , COLON , NL , rule_stmt ;
rule_stmt        = [ cond_guard , COMMA ] , actor_subj , action_chain , DOT , NL ;
actor_subj       = KW_SYSTEM , subj_part ;
action_chain     = { cont_action } , final_action ;
cont_action      = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_CONT
                 | IDENT , PART_OBJ , ACT_KEEP_CONT ;
final_action     = IDENT , PART_OBJ , value_expr , PART_DIR , ACT_SET_FINAL
                 | IDENT , PART_OBJ , ACT_KEEP_FINAL ;

(* 4. 상태 불변식: 불변식 <ID> *)
invariant_block  = KW_INV , CLAUSE_ID , COLON , NL , invariant_stmt ;
invariant_stmt   = [ cond_guard , COMMA ] , prop_clause , DOT , NL ;

(* 규칙과 불변식 공통 조건절 *)
cond_guard       = KW_IF , LBRACK , cond_expr , RBRACK ;

(* 불리언 조건식: AND/OR 혼합 시 명시적 대괄호 중첩 필수 *)
cond_expr        = primary_cond | conj_cond | disj_cond ;
primary_cond     = atomic_cond | LBRACK , cond_expr , RBRACK ;
conj_cond        = primary_cond , KW_AND , primary_cond , { KW_AND , primary_cond } ;
disj_cond        = primary_cond , KW_OR  , primary_cond , { KW_OR  , primary_cond } ;

atomic_cond      = IDENT , subj_part , cond_predicate ;
cond_predicate   = value_expr , PART_OBJ , COND_GT
                 | value_expr , COND_NOM_CMP
                 | value_expr , COND_COP_EQ
                 | value_expr , COND_COP_NEQ ;

(* 초기 상태와 불변식이 공유하는 상태 단언 *)
prop_clause      = IDENT , subj_part , prop_predicate ;
prop_predicate   = value_expr , PART_OBJ , ASSERT_GT
                 | value_expr , ASSERT_NOM_CMP
                 | value_expr , ASSERT_COP_EQ
                 | value_expr , ASSERT_COP_NEQ ;

(* 원자 피연산자 및 주어 표지 *)
value_expr       = IDENT | INT_LIT | BOOL_LIT | STR_LIT ;
subj_part        = PART_SUBJ | PART_TOPIC ;
```

### 핵심 구문 및 정형 의미론 보장

1. **통일된 조건절 문법 (`만약 [ ... ],`):** `규칙`과 `불변식` 모두 조건부일 때 `cond_guard`(`만약 [ <cond_expr> ],`)를 필수로 사용하여 비대칭을 제거했습니다.
2. **비결합 혼합 불리언 그룹화:** `cond_expr`가 `conj_cond`(`그리고` 연쇄)와 `disj_cond`(`또는` 연쇄)를 분리하므로 같은 대괄호 수준에서 `그리고`와 `또는`을 섞으면(`[ A 그리고 B 또는 C ]`) `v0.1`에서 파스 트리 0개(`CFL-E301`)로 거부됩니다.
3. **원자적 다중 액션 연쇄 및 규칙 양태 의미론:** `MUST`, `MAY`, `SHOULD` 양태의 단일 `규칙`은 여러 필드 갱신/유지를 연쇄할 수 있습니다(`시스템은 `status`를 `대기`로 변경하고 `timeout`을 0으로 변경해야 한다.`). 반면 금지 양태 `MUST_NOT`(`~하지 않아야 한다`)에 `변경하고`/`유지하고` 연쇄를 결합하는 것은 **금지(`CFL-E205`)**되어, 인간 리뷰어의 자연 해석(`act_1 ∧ ¬act_2`)과 드모르간 공동 부정(`¬(act_1 ∧ act_2)`) 간 괴리를 원천 차단합니다.

| RFC 2119 수준 | Spec IR `modality` | Spec IR `rule_kind` | 정규 규칙 어미 (`변경` / `유지`) | 정규 단언 어미 (`초기 상태` / `불변식`) | 정형 검증 의미론 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MUST / SHALL** | `"MUST"` | `"transition"` | `~변경해야 한다` / `~유지해야 한다` | `~초과해야 한다`, `~이상이어야 한다`, `~이하여야 한다`, `~미만이어야 한다`, `~이어야(여야) 한다` | **결정론적 전이 / 불변식:** 조건 충족 시 원자적 다음 상태 갱신 `act_1 ∧ ... ∧ act_k` 강제. |
| **MUST NOT / SHALL NOT** | `"MUST_NOT"` | `"prohibition"` | `~변경하지 않아야 한다` / `~유지하지 않아야 한다` | `~초과하지 않아야 한다`, `~이상이 아니어야 한다`, `~이하가 아니어야 한다`, `~미만이 아니어야 한다`, `~이(가) 아니어야 한다` | **전이 금지 제약 (Action Invariant):** 단일 액션만 허용(연쇄 시 `CFL-E205`). 조건 충족 시 `¬act_1`을 만족하지 않는 전이 금지. |
| **MAY / OPTIONAL** | `"MAY"` | `"transition"` | `~변경할 수 있다` / `~유지할 수 있다` | **금지 (`CFL-E202`)** | **비결정론적 전이:** 조건 충족 시 `act_1 ∧ ... ∧ act_k` 실행 또는 유지(stuttering) 허용. |
| **SHOULD / RECOMMENDED** | `"SHOULD"` | `"advisory"` | `~변경하는 것을 권장한다` / `~유지하는 것을 권장한다` | **금지 (`CFL-E202`)** | **권고 정책:** 정책 린터·계약 텔레메트리용으로 IR에 보존하며, 엄격 모델 체킹 전이에서는 기본 제외. |

### 다이어그램 4: v0.1 구문 계층 및 정규 토큰 조합

```mermaid
flowchart TD
    ISL["spec_island (추출된 cflko 블록)"]

    subgraph DefConstruct["1. 용어 정의 블록 (용어 정의)"]
        SD["state_def: 상태 + IDENT + Variant 집합"]
        FD["field_def: 필드 + IDENT + PRIM_TYPE 또는 IDENT"]
    end

    subgraph InitConstruct["2. 초기 상태 블록 (초기 상태 - 선택)"]
        IN["init_item: 불릿 (-) + prop_clause + 마침표 (.)"]
    end

    subgraph RuleConstruct["3. 규칙 블록 (규칙 CLAUSE_ID)"]
        RG["선택 조건절: 만약 + 대괄호 cond_expr + 쉼표"]
        RA["고정 주체: 시스템 + 은/는/이/가"]
        RC["원자 액션 연쇄: (변경하고 / 유지하고)* + 종결 양태 액션 + 마침표"]
    end

    subgraph InvConstruct["4. 불변식 블록 (불변식 CLAUSE_ID)"]
        IG["선택 조건절: 만약 + 대괄호 cond_expr + 쉼표"]
        IP["속성 단언: IDENT + 은/는/이/가 + 정규 서술어 + 마침표"]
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

### 주석 달린 토큰 분할 및 EBNF 유도 검증

표준 계약 예시의 모든 문장은 `spec_island`로부터 유일하게(`|trees| == 1`) 유도됩니다.

```text
블록 1 (def_block):
  용어 정의:
  - 상태 `Status`: {`대기`, `실행중`, `중단됨`}       --> def_item -> state_def
  - 필드 `timeout`: 자연수                            --> def_item -> field_def (PRIM_TYPE = Nat)
  - 필드 `status`: `Status`                           --> def_item -> field_def (IDENT = Status)

블록 2 (init_block):
  초기 상태:
  -  `status`  는     `대기`  여야 한다      .        --> init_item -> prop_clause (ASSERT_COP_EQ)
  -  `timeout` 은     0       이어야 한다    .        --> init_item -> prop_clause (ASSERT_COP_EQ)

블록 3 (rule_block: 규칙 R1):
  만약   [  `timeout`  이    30   을   초과하면  ]  ,
  ├───   ─  ─────────  ──    ──   ──   ────────  ─  ─
  KW_IF  [  IDENT      SUBJ  INT  OBJ  COND_GT   ]  COMMA
            └────────── atomic_cond ──────────┘
         └──────────── cond_guard ─────────────┘

  시스템     은     `status`  를    `중단됨`  으로  변경해야 한다   .
  ──────     ──     ────────  ──    ────────  ────  ─────────────   ─
  KW_SYSTEM  TOPIC  IDENT     OBJ   IDENT     DIR   ACT_SET_FINAL   DOT
  └─ actor_subj ─┘  └─────────────── final_action ──────────────┘

블록 4 (invariant_block: 불변식 I1):
  만약   [  `status`  가    `중단됨`  이면         ]  ,   `timeout`  은     30   을   초과해야 한다  .
  ├───   ─  ────────  ──    ────────  ───────────  ─  ─   ─────────  ──     ──   ──   ─────────────  ─
  KW_IF  [  IDENT     SUBJ  IDENT     COND_COP_EQ  ]  ,   IDENT      TOPIC  INT  OBJ  ASSERT_GT      .
         └────────────── cond_guard ────────────────┘     └────────────── prop_clause ─────────────┘
```

---

## 6. 체커 파이프라인, 진단 및 자가 수리 루프

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/checker`, `internal/diag`)

`cflko`는 토큰 표면 검증 → 구문 트리 구성 → AST 의미 분석 순서(`Pass 1 어휘 → Pass 2 종결 양태·괄호 → Pass 3 CFG 파스 유일성 → Pass 4 AST 심볼·타입`)의 **4패스 결정론적 체커**를 실행합니다. 이 순서는 단방향 Go 패키지 의존성(`lexer → ast → parser → checker`)을 준수하면서 단일 실행에서 다수 결함을 수집해 빠른 LLM 자가 수리를 지원합니다.

### 다이어그램 5: 4패스 체커 및 파스 포레스트 유일성 파이프라인

```mermaid
flowchart TD
    IN["추출된 Island 스트림 (SectionSlug, OffsetTable, Body)"]

    subgraph SurfacePasses["토큰 수준 표면 린트 패스"]
        P1["Pass 1: 어휘, 주석, 금지어 린트 (CFL-E1xx)"]
        P2["Pass 2: 양태 어미, 마침표, 괄호 균형 및 금지 연쇄 린트 (CFL-E2xx)"]
    end

    subgraph SyntaxSemanticPasses["CFG 구문 및 AST 의미 패스"]
        P3{"Pass 3: 블록 복구 CFG 파서 (유도 트리 개수 카운트)"}
        P4["Pass 4: AST 심볼 테이블, 타입 기반 Variant 해석 및 타입 검사 (CFL-E4xx)"]
    end

    E0["CFL-E301: CFG 구문 오류 (trees == 0)"]
    E2["CFL-E302: 구조적 모호성 오류 (v0.2에서 trees >= 2)"]
    OK["검증 완료 유일 AST -> Spec IR v0.1.0 로어링"]
    OUT["호스트 좌표 기반 통합 JSON / 텍스트 진단 리포트"]

    IN --> P1
    P1 -->|"토큰 + CFL-E1xx 기록"| P2
    P2 -->|"토큰 + CFL-E2xx 기록"| P3
    P3 -->|"trees == 0 (블록 건너뜀)"| E0
    P3 -->|"trees >= 2"| E2
    P3 -->|"trees == 1 (파싱 성공 블록)"| P4
    E0 --> OUT
    E2 --> OUT
    P4 -->|"E1xx..E4xx 오류 존재 시"| OUT
    P4 -->|"총 오류 0건"| OK
```

### 패스별 실행 계약

1. **Pass 1 — 어휘 및 금지어 린트 (`CFL-E1xx`):** `# ...` 행 주석 제거, `{...}`/`[...]` 및 `,`·`변경하고`·`유지하고`·연속 `NL` 억제, 백틱 `IDENT`·부호 있는 `INT_LIT` 스캔, 무구분자 한글 키워드(`시스템`, `참`, `거짓`) 접두 경계 분리 및 2단계 금지어 매칭(`등이`, `등을`, `외에` → `CFL-E103`)을 수행합니다.
2. **Pass 2 — 양태 어미, 마침표, 괄호 균형 표면 린트 (`CFL-E2xx`):** `{...}`/`[...]` 괄호 균형(`CFL-E204`), 문장 종결 마침표(`CFL-E203`), 유효 RFC 2119 한국어 양태 어미(`CFL-E201`)를 검사하고, `초기 상태`·`불변식` 내 `MAY`/`SHOULD` 사용(`CFL-E202`) 및 `변경하고`/`유지하고` 다중 액션 연쇄와 `MUST_NOT`(`~하지 않아야 한다`) 결합(`CFL-E205`)을 거부합니다.
3. **Pass 3 — 블록 단위 복구 CFG 파서 및 파스 포레스트 유일성 검사 (`CFL-E3xx`):**
   - 최상위 블록 헤더(`용어 정의:`, `초기 상태:`, `규칙 <ID>:`, `불변식 <ID>:`) 단위로 오류를 복구해 독립 블록의 파싱과 Pass 4 검사를 계속 진행합니다.
   - **`|trees| == 0` (`CFL-E301`):** 구문 오류(`만약 [ ... ],` 누락 및 `v0.1` 비괄호 혼합 `그리고`/`또는` 포함).
   - **`|trees| == 1`:** 유일 블록 AST 노드를 `*ast.SpecFile`에 추가해 Pass 4로 전달.
   - **`|trees| >= 2` (`CFL-E302`):** 다중 파스 트리 모호성(`v0.2` 차트 파서에서 활성화)으로 `Diagnostic.Candidates`에 대괄호 교정 후보를 채웁니다.
4. **Pass 4 — AST 심볼 테이블, 타입 기반 Variant 해석 및 타입 검사 (`CFL-E4xx`):**
   - **모듈 전체 심볼 테이블 (`CFL-E401`):** 호스트 파일의 모든 아일랜드에서 `상태` 타입, `필드`, `CLAUSE_ID`를 수집합니다. 타입명·필드명·조항 ID의 모듈 유일성, 동일 `상태` 내부 variant 유일성, variant와 선언된 `필드`/`상태` 이름 간 비중복을 강제하며, **서로 다른 `상태` 타입 간의 variant 이름 공유(예: `TaskStatus`와 `PaymentStatus`의 `` `대기` ``)는 허용**합니다.
   - **필드·타입 해석 (`CFL-E402`) 및 타입 기반 Variant 해석 우선순위 (`CFL-E404` > `CFL-E403`):** 좌변 주어와 액션 대상은 반드시 선언된 `필드`여야 합니다. 좌변 `필드`의 타입이 명명된 `상태` 타입 `T`일 때, Pass 4는 먼저 모듈의 선언된 `필드` 테이블을 확인하여 다른 타입의 선언된 `필드`(예: `` `status`가 `timeout`이면 ``)이면 타입 불일치(`CFL-E404`)를 우선 보고하고, 선언된 `필드`가 아닐 때만 `T`의 variant 집합을 조회해 없으면 `CFL-E403`을 보고합니다.
   - **연산자 및 도메인 타입 검사 (`CFL-E404`):** 수치 비교(`초과`, `이상`, `이하`, `미만`)는 호환되는 `Nat`/`Int` 피연산자를 요구하며, 음수 `INT_LIT`(`< 0`)을 `Nat`(`자연수`)에 사용하면 거부합니다.
   - **원자 다중 액션 대상 비중복 (`CFL-E405`):** 단일 `규칙`의 `action_chain` 안에서 동일한 대상 `필드`는 최대 1회만 갱신 또는 유지할 수 있습니다.

### 규범적 `CFL-E*` / `CFL-W*` 진단 코드 카탈로그

| 코드 | 패스 / 단계 | 기본 심각도 | 요약 및 발생 조건 |
| :--- | :--- | :--- | :--- |
| `CFL-E001` | 컨테이너 추출 | `error` | 호스트 문서에서 닫히지 않은 ```` ```cflko ```` 펜스 블록이 `EOF`에 도달. |
| `CFL-E002` | 컨테이너 추출 | `error` | 비주석 토큰이 0개인 빈 `cflko` 아일랜드, 또는 `cflko ir`/`emit` 대상 파일의 `cflko` 블록이 0개. |
| `CFL-W002` | 컨테이너 추출 | `warning` | `cflko check` 대상 마크다운 파일에 `cflko` 블록이 0개 (기본 exit `0`, `--strict-warnings` 시 `1`). |
| `CFL-E003` | 컨테이너 추출 | `error` | 아일랜드 내부의 유효하지 않은 UTF-8 바이트 또는 허용되지 않은 ASCII 제어 문자. |
| `CFL-E101` | Pass 1 (어휘) | `error` | 행 끝까지 닫히지 않은 백틱 식별자 또는 문자열 리터럴. |
| `CFL-E102` | Pass 1 (어휘) | `error` | 빈 백틱 식별자 (```` `` ````). |
| `CFL-E103` | Pass 1 (어휘) | `error` | 금지된 모호·재량·열린 열거 표현 탐지 (`적절히`, `빠르게`, `등이`, `필요 시` 등). |
| `CFL-E104` | Pass 1 (어휘) | `error` | 미인식 토큰, 비정규 동의어(`설정`, `같으면`, `동일해야`), 또는 백틱 없는 식별자. |
| `CFL-E201` | Pass 2 (양태) | `error` | RFC 2119 한국어 양태 어미가 아닌 평서형 종결(예: `변경한다`). |
| `CFL-E202` | Pass 2 (양태) | `error` | `초기 상태` 또는 `불변식`에 허용/권고 양태(`~할 수 있다`, `~하는 것을 권장한다`) 사용. |
| `CFL-E203` | Pass 2 (양태) | `error` | `초기 상태`, `규칙`, `불변식` 문장 끝 마침표(`.`) 누락. |
| `CFL-E204` | Pass 2 (구분자) | `error` | 아일랜드 내부 `{`/`}` 또는 `[`/`]` 괄호 불균형. |
| `CFL-E205` | Pass 2 (양태) | `error` | 다중 액션 연쇄(`변경하고`/`유지하고`)와 금지 양태 `MUST_NOT`(`~하지 않아야 한다`) 결합. |
| `CFL-E301` | Pass 3 (CFG) | `error` | 구문 오류(`0`개 유효 CFG 유도), `만약 [ ... ],` 누락 및 비괄호 혼합 `그리고`/`또는` 포함. |
| `CFL-E302` | Pass 3 (CFG / v0.2) | `error` | 구조적 모호성 오류(`>= 2`개 파스 트리); `candidates`에 대괄호 교정 후보 제공. |
| `CFL-E401` | Pass 4 (심볼) | `error` | 타입·필드·`CLAUSE_ID` 중복, 동일 `상태` 내 variant 중복, 또는 variant와 필드/타입명 충돌. |
| `CFL-E402` | Pass 4 (심볼) | `error` | 미선언 `필드` 또는 `상태` 타입 참조. |
| `CFL-E403` | Pass 4 (Variant) | `error` | 대상/주어 필드의 선언 `상태` 타입에 존재하지 않는 열거형 variant. |
| `CFL-E404` | Pass 4 (타입) | `error` | 타입 불일치(예: `Status`에 수치 비교 적용, `Status` 우변에 `Nat` 필드 참조, `Nat`에 음수 리터럴 사용). |
| `CFL-E405` | Pass 4 (액션) | `error` | 단일 `규칙`의 원자 액션 연쇄에서 동일 대상 `필드`를 중복 갱신/유지. |
| `CFL-E501` | 모듈 DAG (v0.3) | `error` | 순환 모듈 `imports` 의존성 또는 필수 템플릿 계약 슬롯 누락. |
| `CFL-E601` | 에미터 (v0.4) | `error` | 대상 정형 검증 에미터가 `SpecIR`이 요구하는 언어 Capability를 지원하지 않음. |

### 구조화 진단 JSON 엔벨로프 스키마

`cflko check --format json`은 항상 `"valid"`와 `"diagnostics"`를 포함한 최상위 `CheckReport` JSON을 출력합니다.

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
    Candidates []string        `json:"candidates,omitempty"` // CFL-E301 / CFL-E302에서 채움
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
    participant C as "cflko check --format json"
    participant IR as "cflko ir (Spec IR v0.1)"

    H->>A: "1단계: 한국어로 워커 타임아웃 요구사항 합의"
    A->>C: "2단계: 초안 spec/worker.md 검증 실행"
    loop "valid == true가 될 때까지 반복"
        C-->>A: "Exit 1 + CheckReport JSON (valid: false, diagnostics[])"
        A->>A: "rule_code와 hint에 따라 호스트 SourceSpan 정밀 패치"
        A->>C: "수정된 마크다운에 대해 결정론적 재검증"
    end
    C-->>A: "Exit 0 + CheckReport JSON (valid: true, diagnostics: [])"
    A->>H: "3단계: 검증된 한국어 cflko 계약 및 용어 정의 변경분 제시"
    alt "사람이 R1 또는 I1 반려"
        H-->>A: "반려 조항 ID에 대한 피드백 전달"
        A->>C: "계약 수정 후 검증 루프 재진입"
    else "사람이 계약 승인"
        H->>IR: "4단계: 승인된 마크다운을 JSON Spec IR로 컴파일"
        IR-->>H: "결정론적 Spec IR v0.1.0 산출물"
    end
```

---

## 7. 타입 Spec IR v0.1 스키마와 로어링

> **명세 등급:** 규범적 v0.1 구현 청사진 (`internal/ir`)

Pass 1–4가 오류 0건으로 통과하면 `internal/ir`이 `*ast.SpecFile`을 백엔드 중립적이고 정규 정렬된 JSON **Spec IR**(`"schema_version": "0.1.0"`)로 로어링합니다. 모든 한국어 조사와 이형태 차이는 제거되고, 호스트 `SourceSpan`이 연결된 타입 선언·초기 상태 제약(`init`)·규칙(`rules`)·불변식(`invariants`)만 남습니다.

### 다이어그램 7: 타입 Spec IR v0.1 엔티티 스키마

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

### 정규 AST-to-IR 로어링 규칙

1. **기본 타입 정규화:** `자연수` → `"Nat"`, `정수` → `"Int"`, `불리언` → `"Bool"`, `문자열` → `"String"` (`"kind": "primitive"`), 사용자 `상태` 타입은 `"kind": "named"`.
2. **서술어 및 극성 로어링 (`Expr`):**
   - `초과하면` / `초과해야 한다` → `binary` `">"`
   - `이상이면` / `이상이어야 한다` → `binary` `">="`
   - `이하이면` / `이하여야 한다` / `이하이어야 한다` → `binary` `"<="`
   - `미만이면` / `미만이어야 한다` → `binary` `"<"`
   - `이면` / `면` / `이어야 한다` / `여야 한다` → `binary` `"=="`
   - `이 아니면` / `가 아니면` / `이 아니어야 한다` / `가 아니어야 한다` → `binary` `"!="`
   - 부정 수치 단언(`초과하지 않아야 한다`, `이상이 아니어야 한다`, `이하가 아니어야 한다`, `미만이 아니어야 한다`)은 대응 긍정 `binary` 식을 감싸는 `"kind": "unary", "op": "not"`으로 로어링하여 `init`(`Expr[]`)과 `invariants` 모두에서 1:1 구조 충실도를 보존합니다.
   - 불리언 연결어: `그리고` → `binary` `"and"`, `또는` → `binary` `"or"`.
   - 스칼라 리터럴은 전용 타입 필드로 로어링: `int_lit`(`int_val`), `bool_lit`(`bool_val`: `참` → `true`, `거짓` → `false`), `str_lit`(`str_val`), `enum_lit`(`type_name`, `variant`), `field_ref`(`name`, `resolved_type`).
   - **불변식 이중 부정 금지:** `InvariantDecl.consequent`에 이미 전체 부정 극성(`"!="` 또는 `unary "not"`)이 반영되어 있으므로, 백엔드 검증기·코드 생성기는 항상 `antecedent => consequent`를 그대로 검증해야 하며 `InvariantDecl.modality == "MUST_NOT"`(표면 양태 추적용 메타데이터)을 근거로 추가 논리 부정을 적용해서는 안 됩니다.
3. **규칙 종류 및 액션 유니온 로어링:**
   - `RuleDecl.rule_kind`는 `modality`에서 결정론적으로 유도됩니다: `"MUST"`·`"MAY"` → `"transition"`, `"MUST_NOT"` → `"prohibition"`(`CFL-E205`에 따라 항상 `len(actions) == 1`, `¬actions[0]` 전이 금지), `"SHOULD"` → `"advisory"`.
   - `변경하고`/`변경...` → `Action{"kind": "set", "target_field": ..., "value": ...}`, `유지하고`/`유지...` → `Action{"kind": "keep", "target_field": ...}`(`value` 생략).
4. **언어 Capability 산출 (`required_capabilities`):** 명세가 실제 사용하는 언어 기능(`"state_enums"`, `"numeric_cmp"`, `"state_machine"`, `"invariants"`, `"modal_may"`, `"modal_should"`, `"unbounded_string"`)만 사전순으로 집계합니다.
5. **결정론적 Non-Null 배열 직렬화:** 배열은 선언 순서를 유지하고 UTF-8 한글은 이스케이프하지 않으며(`SetEscapeHTML(false)`), 모든 최상위 `SpecIR` 슬라이스 필드(`required_capabilities`, `types`, `fields`, `init`, `rules`, `invariants`)는 비어 있을 때 `null`이 아닌 빈 JSON 배열(`[]`)로 직렬화합니다.

### 전체 로어링 JSON Spec IR v0.1 예시

섹션 3의 표준 20행 마크다운 파일 `spec/worker.md`를 로어링한 바이트 검증 완료 JSON Spec IR:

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

## 8. Go 패키지 구조와 CLI 명세

> **명세 등급:** 규범적 v0.1 구현 청사진 (`cmd/cflko`, `internal/*`)

Go 구현은 `v0.1` 코어 파이프라인(`extract` → `lexer` → `parser` → `checker` → `ir`)에서 **런타임 서드파티 의존성 0개**를 목표로 하여 CI와 에이전트 샌드박스에서 빠르고 독립적으로 빌드되도록 합니다.

### 대상 저장소 및 Go 패키지 구조

```text
cflko/
├── cmd/
│   └── cflko/
│       └── main.go          # CLI 진입점, 플래그 파싱, 종료 코드 디스패치
├── internal/
│   ├── span/                # Position, SourceSpan, 행별 OffsetTable 좌표 변환
│   ├── diag/                # Diagnostic, CheckReport, CFL-E*/W* 카탈로그, 텍스트/JSON 포매터
│   ├── extract/             # Island, SectionSlug, Extractor, FenceExtractor(v0.1), TemplateExtractor(v0.3)
│   ├── token/               # Token Kind 열거형, 정규 서술어 테이블, 금지어 사전
│   ├── lexer/               # UTF-8 스캐너, # 주석, 문맥적 NL 억제·축약, 조사/접미사 렉서
│   ├── ast/                 # 용어 정의, 초기 상태, 규칙, 불변식 구문 트리 노드
│   ├── parser/              # 블록 복구 CFG 파서(v0.1) 및 ParseForest 차트 인터페이스(v0.2)
│   ├── checker/             # 4패스 오케스트레이터 (Pass 1-2 표면, Pass 3 파서, Pass 4 AST 심볼/타입)
│   ├── ir/                  # SpecIR v0.1.0 구조체, AST-to-IR 로어링, 결정론적 JSON 인코더
│   └── emit/                # Capability 상수, 협상기, Emitter 인터페이스(v0.4)
├── docs/
│   ├── design.md            # 영문 아키텍처 및 v0.1 기술 명세
│   └── design.ko.md         # 한국어 아키텍처 및 v0.1 기술 명세
├── testdata/
│   ├── valid/               # 정상 마크다운 -> Spec IR v0.1 골든 픽스처
│   └── invalid/             # CFL-E0xx..E4xx 진단 골든 픽스처
├── go.mod
├── README.md
└── README.ko.md
```

**패키지 비순환 의존성 규칙:** 의존성은 엄격히 아래 방향으로만 흐릅니다.
`span` → `diag` → `extract` / `token` → `lexer` → `ast` → `parser` → `checker` → `ir` → `emit` → `cmd/cflko`.

### `cflko` CLI 서브커맨드 명세

| 서브커맨드 | 마일스톤 | 개요 및 주요 플래그 | 주요 소비자 |
| :--- | :--- | :--- | :--- |
| `cflko check [flags] <path...>` | **v0.1** | 아일랜드 추출(디렉터리 재귀 지원) 후 Pass 1–4 실행.<br/>플래그: `--format text\|json`(기본 `text`), `--strict-warnings`, `--max-errors <n>` | LLM 자가 수리 루프(`--format json`), CI PR 게이트, 작성자 |
| `cflko ir [flags] <path>` | **v0.1** | `<path>` 전체 검증(`>= 1` 아일랜드 필수) 후 오류 0건이면 정규 JSON Spec IR `v0.1.0` 출력.<br/>플래그: `-o, --output <file>`(기본 `stdout`), `--compact` | 하위 검증 도구, 계약 테스트 생성기, v0.4 에미터 |
| `cflko extract [flags] <path>` | **v0.1** | 추출된 `Island` 메타데이터, `SectionSlug`, `OffsetTable` 매핑을 JSON으로 덤프. | 추출기 디버깅, 에디터 통합 테스트 |
| `cflko emit --target <backend> [flags] <path>` | **v0.4** | `SpecIR` 로어링 후 언어 Capability 협상 및 타깃 `Emitter`(`lean4`, `quint`, `contracts`) 실행.<br/>플래그: `--target <name>`, `-o, --out-dir <dir>`, `--allow-advisory` | 정형 검증 및 계약 테스트 파이프라인 |
| `cflko version` | **v0.1** | `cflko` 바이너리 버전과 지원 Spec IR `schema_version`(`0.1.0`) 출력. | 툴링 및 CI 환경 확인 |

### 표준 스트림 및 결정론적 종료 코드 계약

- `cflko check --format json` 실행 시 명세 오류가 있더라도 `stdout`은 항상 유효한 `CheckReport` JSON(`{"valid": bool, "diagnostics": [...]}`)을 출력합니다.

| 종료 코드 | 의미 | 발생 조건 |
| :--- | :--- | :--- |
| `0` | **성공** | 모든 추출 `cflko` 아일랜드가 Pass 1–4를 통과(`cflko check`에서 0-아일랜드 파일은 `--strict-warnings`가 없으면 `CFL-W002`와 함께 `0`). |
| `1` | **명세 검증 오류** | 1건 이상의 `CFL-E0xx`–`CFL-E5xx` 오류 발생(또는 `--strict-warnings` 활성화 시 경고 발생). |
| `2` | **CLI 사용법 또는 I/O 오류** | 잘못된 CLI 플래그, 존재하지 않거나 읽을 수 없는 파일 경로. |
| `3` | **백엔드 Capability 불일치 (v0.4)** | `SpecIR`은 유효하나 지정 `--target` 에미터가 `required_capabilities` 중 일부를 미지원(`CFL-E601`). |

---

## 9. 로드맵 확장: 모호성 진단과 모듈 계약

> **명세 등급:** 아키텍처 확장 계약 (`v0.2` 및 `v0.3`)

섹션 3–8은 `v0.1` 핵심 타입(`span.SourceSpan`, `extract.Island`, `diag.Diagnostic`, `ast.SpecFile`, `ir.SpecIR`)을 하위 호환 경계로 동결하여 `v0.2`와 `v0.3`이 기존 계약이나 `Spec IR v0.1.0` 소비자를 깨뜨리지 않고 확장되도록 합니다.

### v0.2 파스 포레스트 모호성 탐지와 반사실적 교정

`v0.1`에서 괄호 없이 혼합된 `그리고`/`또는`은 Pass 3에서 유도 트리 0개(`CFL-E301`)로 실패합니다. **`v0.2`**에서는 `internal/parser`가 SPPF(Shared Packed Parse Forest) 기반 Earley 차트 파서로 업그레이드되어, 비괄호 초안에서 경쟁하는 모든 해석을 열거하고 설명합니다.

```go
package parser

import (
    "github.com/routis819/cflko/internal/ast"
    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/token"
)

// ParseForest는 차트 파서가 생성한 0개, 1개 또는 2개 이상의 유도 트리를 담는다.
type ParseForest interface {
    Cardinality() int              // 0 = CFL-E301 구문 오류, 1 = 유일 AST, >=2 = CFL-E302 모호성
    Unique() *ast.SpecFile         // Cardinality() == 1일 때만 non-nil
    Disambiguations() []string     // Cardinality() >= 2일 때 대괄호 정규화 후보 목록
}

type Parser interface {
    ParseForest(tokens []token.Token) (ParseForest, []diag.Diagnostic)
}
```

예를 들어 다음 비괄호 혼합 조건 초안에 대해:

```text
만약 [`timeout`이 30을 초과하면 그리고 `retries`가 3 이상이면 또는 `abort`가 참이면], ...
```

`ParseForest.Cardinality()`가 `2`를 반환하며 Pass 3이 `CFL-E302`와 함께 `Diagnostic.Candidates`에 두 가지 반사실적 대괄호 후보를 제시합니다.

1. `만약 [[`timeout`이 30을 초과하면 그리고 `retries`가 3 이상이면] 또는 `abort`가 참이면], ...` (`(A ∧ B) ∨ C`)
2. `만약 [`timeout`이 30을 초과하면 그리고 [`retries`가 3 이상이면 또는 `abort`가 참이면]], ...` (`A ∧ (B ∨ C)`)

### v0.3 다중 파일 모듈 네임스페이스(`imports`/`exports`) 및 DAG 캐싱

- **모듈 선언 및 가시성:** 선택적 모듈 헤더(`모듈 <name>:`, `내보내기: ...`, `가져오기: <module> { ... }`)로 파일 간 공통 상태·필드 타입을 명시적으로 공유합니다.
- **위상 정렬 DAG 검증:** `internal/checker`가 모듈 의존 그래프를 구성하고 순환 의존성을 `CFL-E501`로 차단한 뒤 위상 순서대로 Pass 4 검사를 수행합니다.
- **증분 콘텐츠 해싱:** 각 모듈의 정규화 `Island` 스트림과 전이적 임포트 인터페이스 시그니처를 `SHA-256`으로 해싱해 변경 없는 상위 모듈 재검증을 건너뜁니다.

### v0.3 `TemplateExtractor` 및 계약 슬롯 스키마 검증

RFC나 PR 템플릿에서 필수 섹션(*용어 정의*, *초기 상태*, *안전 불변식*)을 강제하는 조직을 위해 `TemplateExtractor`는 `v0.1`의 `extract.Extractor` 인터페이스를 그대로 구현하면서 내부 펜스 좌표 계산을 `FenceExtractor`에 위임합니다.

```go
package extract

type SlotRule struct {
    SectionSlug   string // 필수 정규화 헤딩 슬러그 (예: "safety-invariants")
    Required      bool   // 헤딩 또는 cflko 아일랜드 누락 시 CFL-E501 방출
    ClauseIDRegex string // 필수 조항 ID 정규식 (예: "^INV-SAFE-[0-9]{2}$")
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

---

## 10. 정형 검증 에미터와 Capability 협상

> **명세 등급:** 아키텍처 확장 계약 (`v0.4`, `internal/emit`)

정형 검증 백엔드마다 강점이 다릅니다. **Lean 4**는 귀납 타입·상태 구조체·`Init` 술어 및 연역적 보존 증명 의무(`Init s → Inv s`, `Inv s ∧ Step s s' → Inv s'`)에, **Quint**는 유한 상태 전이 모델 탐색(`action init`, `action step`, 불변식)에, **계약 테스트 에미터**는 실행 가능한 런타임·속성 검사 생성에 특화되어 있습니다.

백엔드가 표현할 수 없는 명세 조항을 조용히 누락하는 문제를 원천 차단하기 위해 `v0.4`는 **백엔드 출력 타깃(`--target lean4 | quint | contracts`)**과 **`SpecIR` 언어 Capability 협상(`spec.RequiredCapabilities ⊆ emitter.Capabilities()`)**을 엄격히 분리합니다.

### 규범적 `Emitter` 및 언어 `Capability` Go 인터페이스

`Capability` 태그는 출력 파일 형식이 아니라 **`SpecIR` 본문이 요구하는 순수 언어/모델 의미 기능**만 표현합니다.

```go
package emit

import (
    "context"

    "github.com/routis819/cflko/internal/diag"
    "github.com/routis819/cflko/internal/ir"
)

// Capability는 SpecIR 모듈이 사용하는 언어/모델 의미 기능을 식별한다.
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
    Content []byte // SHA-256 드리프트 헤더가 포함된 결정론적 UTF-8 생성 소스
}

// Emitter는 검증된 SpecIR 모듈을 타깃 백엔드 산출물로 변환한다.
type Emitter interface {
    Name() string
    Capabilities() []Capability
    Emit(ctx context.Context, spec *ir.SpecIR) ([]Artifact, []diag.Diagnostic)
}
```

### Capability 협상 알고리즘 및 백엔드 매트릭스

`Emitter.Emit` 호출 전 `Negotiate` 게이트가 `missing = spec.RequiredCapabilities \ emitter.Capabilities()`를 계산합니다.
- `len(missing) == 0`이면 `Emit`을 실행하고 소스 `SHA-256` 드리프트 감지 헤더를 포함한 결정론적 산출물을 생성합니다.
- `len(missing) > 0`이면 **종료 코드 `3`**으로 중단하고, 미지원 기능을 유발한 `FieldDecl`·`RuleDecl`·`InvariantDecl`의 정확한 `SourceSpan`을 가리키는 `CFL-E601` 진단을 출력합니다.

| 언어 Capability | 유발 `cflko` 구문 | `LeanEmitter` (`--target lean4`) | `QuintEmitter` (`--target quint`) | `ContractTestEmitter` (`--target contracts`) |
| :--- | :--- | :--- | :--- | :--- |
| `state_enums` | `상태` `{ ... }` 열거형 선언 | 지원 (`inductive`) | 지원 (sum / variant 타입) | 지원 (타입 열거형 상수) |
| `numeric_cmp` | `자연수` / `정수` 필드 및 비교 | 지원 (`Nat` / `Int` 술어) | 지원 (`int` + `Nat >= 0` 가드) | 지원 (수치 단언) |
| `state_machine` | `초기 상태`, `규칙` (`transition` / `prohibition`) | 지원 (`Init`, `Step`, `ActionInv` + 정리 골격) | 지원 (`action init`, `action step`, 전이 제약) | 지원 (상태 전이 실행기 및 금지 검사) |
| `invariants` | `불변식` (`MUST` / `MUST_NOT`) | 지원 (`def Inv : State → Prop` + 보존 의무) | 지원 (`val inv : bool` 상태 불변식) | 지원 (전이 후 불변식 단언 훅) |
| `modal_may` | `~할 수 있다` (`MAY`) 규칙 | 지원 (관계형 `Step` 선언지) | 지원 (`any` 비결정론적 선택) | 지원 (허용 사후 상태 검증기) |
| `modal_should` | `~하는 것을 권장한다` (`SHOULD`) 규칙 | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | **거부 (`CFL-E601`)** *(`--allow-advisory` 제외)* | 지원 (비치명적 텔레메트리/경고 훅) |
| `unbounded_string` | `문자열` (`String`) 필드 선언 | 지원 (`String`) | **거부 (`CFL-E601`)** *(유한 도메인 제한 미설정 시)* | 지원 (임의 `string` 값) |

### 다이어그램 8: v0.3–v0.4 모듈 해석 및 에미터 Capability 협상

```mermaid
flowchart TD
    subgraph V03Layer["v0.3 다중 파일 및 템플릿 프론트엔드"]
        TMPL["TemplateExtractor (필수 SectionSlug 및 조항 ID 정규식)"]
        DAG["모듈 DAG 해석기 (imports / exports 및 SHA-256 캐시)"]
        MIR["병합된 Typed Spec IR (required_capabilities 산출 완료)"]
    end

    subgraph V04Gate["v0.4 Capability 협상 및 드리프트 게이트"]
        NEG{"RequiredCapabilities가 Emitter.Capabilities의 부분집합인가?"}
        REJ["명시적 거부: CFL-E601 + 호스트 SourceSpan (종료 코드 3)"]
    end

    subgraph V04Backends["v0.4 정형 검증 및 테스트 에미터"]
        LEAN["LeanEmitter (inductive, Init, Step, theorem inv_preserved)"]
        QUINT["QuintEmitter (module Worker, action init/step, val inv)"]
        CTEST["ContractTestEmitter (전이 단언 + 드리프트 해시 헤더)"]
    end

    TMPL -->|"검증된 Island 스트림"| DAG
    DAG -->|"비순환 위상 정렬 AST"| MIR
    MIR --> NEG
    NEG -->|"아니오 (미지원 Capability)"| REJ
    NEG -->|"예 (target == lean4)"| LEAN
    NEG -->|"예 (target == quint)"| QUINT
    NEG -->|"예 (target == contracts)"| CTEST
```
