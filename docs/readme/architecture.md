# 시스템 구조와 데이터베이스

[← 처음 화면(README)으로](../../README.md)

## 4. 어떻게 움직이나요

식당과 비슷합니다.

- **화면(Flutter 앱)** 은 손님이 보는 **메뉴판**입니다.
- **서버(Kotlin)** 는 주문을 받아 요리하는 **주방**입니다. 규칙을 지켰는지도 여기서 검사합니다.
- **데이터베이스(PostgreSQL)** 는 재료를 넣어 두는 **창고**입니다.
- **API** 는 메뉴판과 주방 사이의 **주문 창구**입니다. 주소가 `/api` 로 시작합니다.

```mermaid
flowchart LR
  P["📱 Android 앱<br>(Flutter)"] -->|"/api"| D
  W["💻 웹 화면<br>(Flutter web)"] -->|"/api"| D
  D["🚪 문지기<br>Caddy"] --> S["🍳 서버<br>Kotlin · Spring Boot"]
  S --> DB[("📦 창고<br>PostgreSQL 16")]
  S -. "선택" .-> AI["🤖 AI 일꾼<br>Python"]
```

- **앱과 웹은 코드가 하나입니다.** `apps/erp_flutter` 를 고치면 둘 다 바뀝니다. 그래도 **배포는 따로** 합니다. ([6장](deploy.md#6-flutter-앱-배포하기))
- 웹 화면과 서버는 **같은 주소**에 있어야 합니다. 주소가 다르면 브라우저가 막습니다.
- 데모에서는 문지기, 서버, 창고가 **상자(컨테이너) 하나**에 같이 들어 있습니다.

### 4-1. 시스템 아키텍처 (전체 구조)

**쉬운 말:** 손님(화면)은 창고(DB)에 직접 들어가지 못합니다. 꼭 주방(서버)에 부탁해야 합니다. 그래서 규칙을 건너뛸 수 없습니다.

```mermaid
flowchart TB
  subgraph FRONT["화면 — Flutter 코드 하나"]
    W["웹"]
    P["Android 앱"]
  end
  C["Caddy<br>문지기 · HTTPS"]
  K["Keycloak<br>로그인 서버"]
  subgraph APP["ERP 서버 하나 — Kotlin 2.4 · Spring Boot 3.5 · Java 21"]
    B["공통 부품<br>권한 · 감사 기록 · 소식(outbox) · 중복 막기"]
    M1["영업 sal · 인력 hrq · 장비 eqp"]
    M2["건물 fac · 현장조사 fld · 해체감리 dem"]
    M3["보고서 rpt · 품질 qar · 고객 화면 ptl"]
    M4["원가 cst · 법인카드 fcd · 재무 fin"]
    M5["AI aip · 공통 명단 core"]
  end
  D[("PostgreSQL 16")]
  F["사진 · 도면 보관소<br>서버 디스크 또는 S3"]
  A["AI 일꾼<br>Python · 선택"]
  G["Gotenberg<br>PDF 변환 · 선택"]
  W --> C
  P --> C
  C --> APP
  C --> K
  APP -->|"신분증 확인"| K
  APP -->|"읽고 쓰기"| D
  APP --> F
  APP -.-> A
  APP -.-> G
```

| 층 | 쓰는 기술 | 하는 일 |
|---|---|---|
| 화면 | Flutter 3.50 | 웹과 Android 앱을 같은 코드로 만듭니다 |
| 문지기 | Caddy 2 | HTTPS(잠긴 통신)를 맡고 요청을 알맞은 곳으로 보냅니다 |
| 로그인 | Keycloak | 아이디와 비밀번호를 확인하고 역할이 적힌 신분증을 줍니다 |
| 서버 | Kotlin, Spring Boot, Spring Modulith | 업무 규칙을 지킵니다. 방 14개, API(부탁 창구) 576개 |
| 창고 | PostgreSQL 16, Flyway | 자료를 보관하고 창고 구조가 바뀐 순서를 기억합니다 |

**서버는 여러 개가 아니라 하나입니다.** 하나 안에서 방만 나눈 구조(모듈러 모놀리스)입니다. 관리할 서버가 적고, 방의 경계는 자동 시험이 지킵니다.
방끼리 알릴 일은 업무와 **같은 순간에** `core.outbox_event` 표에 적은 뒤 전달합니다. 그래서 소식만 사라지는 일이 없습니다.

### 4-2. 데이터베이스 (DB)

**쉬운 말:** 서랍장 하나에 방 14칸, 서랍 305개가 있습니다.

| 방 | 표 | 방 | 표 | 방 | 표 |
|---|---|---|---|---|---|
| 공통 `core` | 34 | 영업 `sal` | 25 | 고객 화면 `ptl` | 10 |
| 건물 `fac` | 16 | 보고서 `rpt` | 19 | AI `aip` | 23 |
| 인력 `hrq` | 25 | 품질 `qar` | 20 | 현장조사 `fld` | 20 |
| 장비 `eqp` | 19 | 해체감리 `dem` | 31 | 재무 `fin` | 16 |
| 원가 `cst` | 24 | 법인카드 `fcd` | 23 | **합계** | **305** |

가장 중요한 표만 그리면 이렇습니다. 선 끝의 `||` 는 **꼭 하나**, `|o` 는 **없거나 하나**, `o{` 는 **없거나 여러 개**입니다. 점선은 DB 가 지키지 않고 프로그램이 맞추는 연결입니다.

```mermaid
erDiagram
  CLIENT["고객사 core.client"]
  PROJECT["프로젝트 core.project"]
  SITE["현장 fac.site"]
  BUILDING["건물 fac.building"]
  FACILITY["프로젝트와 건물 연결 cst.project_facility"]
  MEMBER["투입 인원 core.project_member"]
  EMPLOYEE["직원 core.employee"]
  CONTRACT["계약 sal.contract"]
  ROUND["현장조사 회차 fld.survey_round"]
  REPORT["보고서 rpt.report"]
  DEMOLITION["해체 프로젝트 dem.project"]
  INVOICE["청구서 cst.invoice"]
  ALLOCATION["입금 배분 cst.receipt_allocation"]
  RECEIPT["입금 cst.bank_receipt"]
  LEDGER["원가 장부 cst.cost_ledger_entry"]
  CLIENT ||--o{ PROJECT : "일을 맡긴다 1:N"
  CLIENT |o--o{ SITE : "가진다 1:N"
  SITE ||--o{ BUILDING : "안에 있다 1:N"
  PROJECT ||--o{ FACILITY : "N:N 다리"
  BUILDING ||--o{ FACILITY : "N:N 다리"
  PROJECT ||--o{ MEMBER : "N:N 다리"
  EMPLOYEE ||--o{ MEMBER : "N:N 다리"
  PROJECT |o--o{ CONTRACT : "이어진다 1:N"
  PROJECT ||--o{ ROUND : "조사한다 1:N"
  BUILDING ||--o{ ROUND : "조사받는다 1:N"
  PROJECT ||--o{ REPORT : "만든다 1:N"
  PROJECT ||--|o DEMOLITION : "해체일 때만 1:1"
  PROJECT ||--o{ INVOICE : "청구한다 1:N"
  INVOICE ||--o{ ALLOCATION : "N:N 다리"
  RECEIPT ||--o{ ALLOCATION : "N:N 다리"
  PROJECT |o..o{ LEDGER : "추정 1:N"
```

- **GitHub 에서 바로 보는 ER 다이어그램(mermaid):** docs/db/ER_DIAGRAM.md 에 전체 지도, 업무 흐름 4개, 방별 그림 14개가 있습니다.
- **인터넷에서 눌러 보는 지도:** [에이톰 ERP 데이터베이스 지도](https://claude.ai/artifact/WjJZNMwvbFxBNxFSss8eGr) (예: [고객 화면 `ptl`](https://claude.ai/artifact/WjJZNMwvbFxBNxFSss8eGr#ptl))
- **눌러 보는 ER 다이어그램과 표 정의서:** `docs/db/index.html`. 한글 열 이름, 업무 의미, 정규화 진단이 있습니다. 파일을 바로 열지 말고 `python -m http.server -d docs/db` 를 켠 뒤 <http://localhost:8000> 으로 봅니다.
- **보고서에 넣을 그림:** docs/db/svg 에 전체 지도, 업무 흐름 4개, 방별 그림 14개가 있습니다.
- **엑셀에서 보기:** columns.csv
- **정규화(같은 내용을 두 번 적지 않기):** 고칠지 볼 표가 23개 있습니다. 세 가지를 고치는 SQL 초안은 검토용이며 운영에 적용하지 않았습니다.
- **회사 서버에 새로 설치하기:** deploy/db/README.md
- **지울 수 없는 기록:** 감사 기록, 원가 장부 등은 trigger(감시원)가 고치기와 지우기를 막습니다.
- **고객 자료 분리:** 고객 화면 표는 DB 가 줄마다 주인을 확인합니다(RLS, 행별 보안).

> [!CAUTION]
> 쓰고 있는 DB 에 설치 스크립트를 실행하지 않습니다. DB 구조는 새 서버가 켜질 때 Flyway 가 올립니다.
> Flyway 는 **이미 적용한 번호보다 작은 새 번호를 거절합니다.** V0153 을 배포한 뒤에는 새 파일이 V0154 이상이어야 합니다.

### 폴더 지도

새 판(`feat/kotlin-flutter`)의 모습입니다. 예전 판(tag `legacy-java-20261027`, commit `084ca2d`)에는 `apps/erp_flutter`, `deploy/render`, `render.yaml` 이 없습니다.

```
atom-erp/
├─ apps/
│  ├─ erp_flutter/     ← 📱 앱과 웹 화면 (지금 쓰는 화면)
│  ├─ erp-server/      ← 🍳 서버를 켜는 곳
│  └─ erp-web/         ← 예전 React 웹 화면 (Flutter 로 옮긴 뒤 지울 예정)
├─ modules/            ← 업무 방 13개 + core
├─ common/             ← 로그인 · 기록 · 소식 전하기 같은 공통 부품
├─ services/aip-worker/ ← 🤖 AI 일꾼 (Python)
├─ deploy/
│  ├─ render/          ← 데모 서버 만드는 설명서(Dockerfile)
│  ├─ prod/            ← 운영 서버 켜는 도구
│  └─ keycloak/        ← 운영용 로그인 설정
├─ docs/               ← 문서
├─ tools/              ← 검사 · 자동화 도구
├─ db/                 ← 창고 설계도의 기준 목록
└─ render.yaml         ← 데모 자동 배포 설정
```
