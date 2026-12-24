# 에이톰 ERP

**건물 안전진단 회사의 일을 한곳에서 처리하는 프로그램입니다.** 휴대폰 앱과 웹에서 같은 화면을 씁니다.

<p>
  <img src="docs/app-manual/img/home.jpg" width="220" alt="메인 화면">
  <img src="docs/app-manual/img/ins12.jpg" width="220" alt="내 할 일 화면">
  <img src="docs/app-manual/img/s03.jpg" width="220" alt="프로젝트 목록 화면">
</p>

메인 화면, 내 할 일, 프로젝트 목록입니다. 화면 속 이름과 숫자는 모두 **연습용 가짜 자료**입니다.

## 쉬운 말 한 장 요약

이 프로그램은 회사의 **"큰 공책" 한 권**입니다. 영업, 현장, 보고서, 돈 이야기를 공책 하나에 같이 적습니다. 그래서 서로 말이 달라지지 않습니다.

```mermaid
flowchart LR
  A["1. 일 따 오기"] --> B["2. 사람 · 장비<br>준비"] --> C["3. 건물<br>살펴보기"] --> D["4. 보고서<br>쓰기"] --> E["5. 다시<br>확인하기"] --> F["6. 고객에게<br>주기"] --> G["7. 돈<br>계산하기"]
```

**꼭 지키는 약속 다섯 가지**

1. 내가 만든 것은 **내가 승인하지 못합니다.**
2. 중요한 기록은 **지울 수 없습니다.** 틀리면 "고친 줄"을 새로 씁니다.
3. **자기 일에 필요한 것만** 봅니다.
4. 버튼을 두 번 눌러도 **한 번만** 처리합니다.
5. 인터넷이 끊겨도 **현장 기록은 남습니다.**

## 어디를 보면 되나요?

| 하고 싶은 일 | 볼 곳 |
|---|---|
| 👀 바로 써 보기 | [웹으로 열기 · 휴대폰에 설치하기](docs/readme/try-it.md) |
| 📋 기능을 자세히 보기 | [할 수 있는 일 전부](docs/readme/features.md) |
| ⏳ 아직 안 되는 것 보기 | [안 된 것 · 예시 값 · 만드는 중](docs/readme/status.md) |
| 🏗️ 구조와 데이터베이스 보기 | [시스템 구조와 DB](docs/readme/architecture.md) |
| 💻 내 컴퓨터에서 켜고 고치기 | [개발 안내](docs/readme/development.md) |
| 🚀 서버나 앱을 새 판으로 바꾸기 | [배포 안내](docs/readme/deploy.md) |
| 🆘 문제 풀기, 모르는 말 찾기 | [안 될 때 · 용어 정리](docs/readme/help.md) |

## 지금 어디까지 왔나요?

| 무엇 | 상태 |
|---|---|
| 연습용 웹(데모) | ✅ 가짜 자료로 써 볼 수 있습니다 |
| Android 앱 | ✅ 시험판을 직접 받아 설치합니다 |
| 회사 AWS 서버 | 🟡 켜져 있습니다. [남은 한계](docs/readme/deploy.md#4-3-aws-배포-회사-서버)가 있습니다 |
| iPhone 앱 · Play 스토어 | ❌ 아직 없습니다 |

> [!WARNING]
> **데모에 진짜 자료를 넣지 마세요.** 주소를 아는 사람이면 누구나 읽고 고칠 수 있습니다. 데모 자료는 매일 새벽 4시에 처음으로 돌아갑니다.

## 무엇을 할 수 있나요?

기능은 **방(모듈)** 14개로 나뉩니다. 영어 세 글자는 방 이름표이고, 코드 폴더 이름과 같습니다.

| 하는 일 | 방 | 한 줄 설명 |
|---|---|---|
| **일 따 오기** | 영업 `sal` | 공고 찾기, 견적, 할인 승인, 계약 |
| **준비하기** | 사람 `hrq` | 기술자, 자격증, 근무시간 |
| | 장비 `eqp` | 장비 예약, 검사 날짜, 드론 비행계획 |
| **살펴보기** | 건물 `fac` | 건물과 도면, 법정 점검 날짜 |
| | 현장조사 `fld` | 인터넷 없이도 금 간 곳과 사진 기록 |
| | AI 도우미 `aip` | 사진에서 균열 찾기. **결정은 사람이** 합니다 |
| | 해체감리 `dem` | 감리일지, 시정 지시, 작업 중지 |
| **보고하기** | 보고서 `rpt` | 안전 등급 계산, 한글 문서와 PDF |
| | 품질 검토 `qar` | 자동 검사, 사람 검토, 최종 승인 |
| | 고객 화면 `ptl` | 고객이 자기 건물과 보고서 보기 |
| **돈 계산하기** | 원가 `cst` | 예산, 이익, 청구, 입금 |
| | 법인카드 `fcd` | 이상한 사용 찾기, 까닭 묻기, 정산 |
| | 재무 연결 `fin` | 한 달 장부 미리 맞춰 보기 |
| **모두 함께** | 공통 `core` | 고객, 프로젝트, 직원 명단 |

## 어떻게 움직이나요?

식당과 비슷합니다. 손님은 **메뉴판(화면)** 을 보고 **주방(서버)** 에 주문합니다. 주방만 **창고(데이터베이스)** 에 들어갈 수 있습니다.

```mermaid
flowchart LR
  P["📱 Android 앱"] --> C["🚪 문지기<br>Caddy"]
  W["💻 웹"] --> C
  C --> S["🍳 서버<br>Kotlin · Spring Boot"]
  C --> K["🔑 로그인<br>Keycloak"]
  S --> D[("📦 창고<br>PostgreSQL 16")]
  S -. "선택" .-> A["🤖 AI 일꾼<br>Python"]
```

| 부분 | 쓰는 기술 |
|---|---|
| 화면(앱과 웹) | Flutter 3.50.1, 코드 하나로 둘 다 만듭니다 |
| 서버 | Kotlin 2.4, Spring Boot 3.5, Java 21 |
| 데이터베이스 | PostgreSQL 16, 표 305개 |
| 데이터베이스 구조 바꾸기 | Flyway (바꾼 순서를 번호로 기억하는 도구) |

자세한 그림: [시스템 구조](docs/readme/architecture.md#4-1-시스템-아키텍처-전체-구조) · [중요한 표의 관계 그림](docs/readme/architecture.md#4-2-데이터베이스-db)

## 내 컴퓨터에서 켜기

JDK 21, Flutter 3.50.1, Python 3, Git이 필요합니다. PostgreSQL과 Docker는 없어도 됩니다. 명령은 Windows의 **Git Bash** 기준입니다.

**첫 번째 창: 서버**

```bash
git clone -b feat/kotlin-flutter https://github.com/limpst/atom-erp.git
cd atom-erp
export JAVA_HOME="/c/tools/jdk-21"        # JDK 21이 있는 폴더로 바꾸세요
./gradlew :apps:erp-server:devServer
```

**두 번째 창: 화면** (`atom-erp` 폴더에서 시작)

```bash
export PATH="/c/tools/flutter/bin:$PATH"  # Flutter가 있는 폴더로 바꾸세요
cd apps/erp_flutter
flutter pub get --enforce-lockfile
flutter build web --release
python tool/serve_web.py --port 8790 --backend http://127.0.0.1:8081
```

브라우저에서 <http://127.0.0.1:8790> 을 엽니다. 막히면 [단계별 설명](docs/readme/development.md)을 보세요.

> [!CAUTION]
> 이 서버는 **연습 전용**입니다. 비밀번호를 묻지 않으므로 인터넷에 공개하면 안 됩니다.

## 새 판으로 바꾸기 (배포)

| 어디에 | 어떻게 바뀌나요 |
|---|---|
| 데모 웹 | `feat/kotlin-flutter` 가지에 올리면 **저절로** 바뀝니다 |
| Android 앱 | 사람이 설치 파일(APK)을 **새로 만들어** 올립니다 |
| 회사 AWS 서버 | 담당자가 **명령을 실행**합니다. 먼저 디스크 사진(스냅샷)을 찍습니다 |

순서와 명령은 [배포 안내](docs/readme/deploy.md)에 있습니다.

## 코드를 고칠 때 꼭 지킬 것

- **비밀번호, 열쇠, 진짜 개인정보**를 올리지 않습니다.
- 다른 방의 속을 직접 부르지 않습니다. 그 방의 `api`만 씁니다.
- 이미 있는 데이터베이스 변경 파일(`V숫자__이름.sql`)은 고치지 않습니다. **새 번호로** 만듭니다.
- 올리기 전에 `./gradlew test`와 `flutter test`를 돌립니다.

자세한 규칙은 [개발 안내](docs/readme/development.md#7-코드를-고칠-때)에 있습니다.

<details>
<summary><b>더 자세한 문서 모두 보기</b></summary>

| 누구에게 | 문서 | 무엇이 있나요 |
|---|---|---|
| 앱 쓰는 사람 | [앱 설명서](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/app-manual/README.md) | 설치와 사용 방법 그림 |
| 앱 쓰는 사람 | [서버 연결 · 안 될 때](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/USER_MANUAL.md) | 서버 주소 바꾸기 |
| 화면 개발자 | [Flutter 앱 문서](https://github.com/limpst/atom-erp/blob/feat/erp-notion/apps/erp_flutter/README.md) | 화면 목록, 구조, 오프라인 방식 |
| 화면 개발자 | [화면 자동 시험](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/E2E_FLUTTER_WEB.md) | 로봇이 화면을 누르는 시험 |
| 서버 개발자 | [개발자 상세 기록](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/IMPLEMENTATION_DETAIL.md) | 모듈별 구현, 시험, 다음 할 일 |
| DB 담당자 | [시스템 구조와 DB](docs/readme/architecture.md) | 방별 표 개수, 중요한 표의 관계 그림 |
| 배포 담당자 | [CI · 빌드 기록](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/CI_BUILD_DEPLOY.md) | 자동 검사와 Docker |
| 배포 담당자 | [데모 노출 문서](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/DEMO_API_EXPOSURE.md) | 데모의 위험과 막는 방법 |
| 배포 담당자 | [운영 배포 계획](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/PROD_DEPLOYMENT_PLAN.md) | 진짜 서버를 켜는 준비 |
| 보안 담당자 | [보안 점검](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/SECURITY_REVIEW_20261213.md) | 찾은 문제와 고친 내용 |

코드나 다른 문서에 "README 2-1 절", "README §5"처럼 적힌 곳은 [개발자 상세 기록](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/IMPLEMENTATION_DETAIL.md)의 같은 번호를 보면 됩니다.

</details>
