# 내 컴퓨터에서 켜고 코드 고치기

[← 처음 화면(README)으로](../../README.md)

> [!IMPORTANT]
> **2026년 12월까지 `master` 는 2026년 10월에 멈춘 예전 판이었습니다.** 새 판은 [`feat/kotlin-flutter`](https://github.com/limpst/atom-erp/tree/feat/kotlin-flutter) 가지에서 만들었고, PR #2 로 `master` 에 합칩니다.
>
> | | 예전 판 (PR #2 전 `master`) | 새 판 (`feat/kotlin-flutter`) |
> |---|---|---|
> | 서버 | Java | Kotlin |
> | 화면 | React 웹 | **Flutter 앱과 웹** |
> | 데모 서버 · 휴대폰 앱 | 없음 | 있음 |
>
> 아래 설명은 **새 판 기준**입니다. 예전 판은 tag `legacy-java-20261027`(commit `084ca2d`)로 남겨 둡니다. 켜는 방법은 [11장](#11-예전-판master-켜기)에 있습니다.

## 5. 내 컴퓨터에서 켜기 (개발자용)

### 준비물

| 무엇 | 버전 | 왜 필요한가요 |
|---|---|---|
| Git | 아무거나 | 코드를 받아 옵니다 |
| JDK | **21** | 서버를 켭니다 |
| Flutter | **3.50.1** | 화면을 만듭니다. 자동 검사와 같은 버전을 써야 결과가 같습니다 |
| Python 3 | 3.x | 화면과 서버를 한 주소로 묶어 줍니다 |
| Android SDK | 선택 | 휴대폰 앱 파일(APK)을 만들 때만 필요합니다 |

**PostgreSQL 과 Docker 는 설치하지 않아도 됩니다.** 개발 서버가 연습용 창고를 스스로 만듭니다.

아래 명령은 **Windows 의 Git Bash** 기준입니다. 프로그램을 둔 폴더가 다르면 경로를 바꿔 주세요.

### 1단계. 코드 받기

```bash
git clone -b feat/kotlin-flutter https://github.com/limpst/atom-erp.git
cd atom-erp
```

### 2단계. 서버 켜기

```bash
export JAVA_HOME="/c/tools/jdk-21.0.13.1+2"   # JDK 21 을 둔 폴더
./gradlew :apps:erp-server:devServer
```

- 처음에는 필요한 부품을 내려받아서 몇 분 걸립니다.
- 서버 주소는 `http://127.0.0.1:8081` 입니다. 이 창은 **끄지 말고** 그대로 둡니다.
- 8081 을 다른 프로그램이 쓰고 있으면 `ATOM_DEV_PORT=8095 ./gradlew :apps:erp-server:devServer` 처럼 번호를 바꿉니다.
- 잘 켜졌는지 보려면 브라우저에서 `http://127.0.0.1:8081/actuator/health` 를 엽니다. `UP` 이 보이면 됩니다.

### 3단계. 웹 화면 만들고 열기

**새 창**을 열고 저장소 폴더에서 시작합니다.

```bash
export PATH="/c/tools/flutter/bin:$PATH"       # Flutter 를 둔 폴더
cd apps/erp_flutter
flutter pub get --enforce-lockfile      # 필요한 부품 받기
flutter build web --release             # 웹 화면 만들기
python tool/serve_web.py --port 8790 --backend http://127.0.0.1:8081
```

브라우저에서 **<http://127.0.0.1:8790>** 을 엽니다. 2단계에서 서버 번호를 바꿨다면 `--backend` 번호도 같이 바꿉니다.

> **왜 `flutter run -d chrome` 을 그냥 쓰지 않나요?**
> 그러면 화면과 서버의 주소가 달라져서 브라우저가 막습니다. `serve_web.py` 가 둘을 한 주소로 묶어 줍니다.

### 4단계. 끄기

두 창에서 각각 `Ctrl + C` 를 누릅니다. 연습용 창고는 켤 때마다 새로 만듭니다. 넣었던 자료는 남지 않습니다.

> [!CAUTION]
> `devServer` 는 **연습 전용**입니다. 비밀번호 없이 "나는 임원이에요"라는 말만 믿습니다. 인터넷에 공개하거나 진짜 자료를 넣으면 안 됩니다.

## 7. 코드를 고칠 때

새 일은 **기준 가지**에서 시작합니다. **PR #2 병합 뒤 기준 = `master`** 입니다.

병합 전인 지금은 `feat/kotlin-flutter` 에서 시작합니다. 아래 도구도 병합 전에는 그 가지에만 있습니다.

### 일하는 순서

1. 기준 가지(병합 뒤 `master`, 지금은 `feat/kotlin-flutter`)에서 새 가지를 만듭니다.
2. 고치고, 시험도 같이 만듭니다.
3. 내 컴퓨터에서 검사합니다.
4. PR 을 올립니다. 초록색이 되면 다른 사람이 보고 합칩니다.

```bash
./gradlew test                                        # 서버 시험 전체
./gradlew :modules:cst:test                           # 한 방만 (예: 원가)
(cd apps/erp_flutter && flutter analyze --no-fatal-infos && flutter test)   # 화면 시험
PYTHONUTF8=1 python tools/secret_scan.py              # 비밀번호 · 열쇠가 섞였는지 검사
```

### GitHub 가 자동으로 검사하는 것

| 검사 | 무엇을 보나요 |
|---|---|
| Gradle | 서버 시험 전체, 창고 설계도 번호가 겹치지 않는지 |
| Flutter | 화면 코드와 시험 |
| erp-web | 예전 React 화면 시험 |
| Docker | 데모 상자를 진짜로 만들고 켜 봄 |
| Flutter web E2E | 로봇이 화면을 직접 눌러 봄. PR 과 `master`(병합 뒤 기준 가지) · `main` push 에서 |
| 비밀값 스캔 | 비밀번호나 열쇠가 코드에 섞였는지 |
| 의존성 | 빌려 쓴 부품에 알려진 구멍이 있는지 |

설정은 [`.github/workflows/ci.yml`](https://github.com/limpst/atom-erp/blob/feat/erp-notion/.github/workflows/ci.yml) 에 있습니다.

### 꼭 지킬 규칙

- **방과 방은 정해진 문으로만 다닙니다.** 다른 모듈의 속을 직접 부르지 않고 그 모듈의 `api` 만 씁니다. 어기면 시험이 실패합니다.
- **비밀번호와 열쇠를 올리지 않습니다.**
- **진짜 개인정보로 시험하지 않습니다.** 지어낸 자료만 씁니다.
- **화면 글자는 코드에 바로 쓰지 않습니다.** 번역 파일(`apps/erp_flutter/lib/l10n/*.arb`)에 넣습니다.

### 마이그레이션 규칙

**마이그레이션**은 창고(데이터베이스)의 선반 모양을 바꾸는 **설계도**입니다. 번호 순서대로 한 장씩 적용합니다.

1. 파일 이름은 `V0153__cst_설명.sql` 처럼 짓습니다. 지금 파일은 119개이고, 가장 큰 번호는 `V0152` 입니다(직원별 계정, 2026-12-24. V0147 ~ V0151 은 다른 브랜치도 씁니다). 번호는 저장소 전체에서 하나뿐이어야 합니다.
   - 합치기를 기다리는 다른 가지가 먼저 합쳐지면 다음 번호가 뒤로 밀립니다(예: 2026-12-20 1a-BW 는 임시 번호로 기다리는 중). 그래서 3번처럼 임시 번호로 만듭니다.
   - 지금 숫자는 `python3 tools/migration_check.py` 첫 줄("마이그레이션 119개 · 최고 V0152")에서 봅니다.
2. **이미 있는 파일은 고치거나 지우지 않습니다.** 바꿀 것이 있으면 다음 번호로 새로 만듭니다.
3. 내 가지에서는 임시 번호를 쓰고, 합칠 때 아래 도구로 번호를 확정합니다.

```bash
export PYTHONUTF8=1      # Windows 에서 한글이 깨져 멈추는 것을 막습니다
python tools/migration_renumber.py --base origin/master           # 무엇이 바뀔지 보기만
python tools/migration_renumber.py --base origin/master --apply   # 진짜로 바꾸기
python tools/migration_check.py --base origin/master              # 검사
```

`--base` 는 기준 가지입니다. PR #2 병합 전에는 `origin/master` 대신 `origin/feat/kotlin-flutter` 를 씁니다.

규칙 10개 전부는 [개발자 상세 기록 2-1 절](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/IMPLEMENTATION_DETAIL.md#2-1-마이그레이션-규칙-flyway)에 있습니다.

## 11. 예전 판(`master`) 켜기

예전 판은 **Java 서버**와 **React 웹 화면**입니다. 비교해 볼 때만 씁니다. JDK 21 과 Node.js 24 가 필요합니다.

예전 판은 tag `legacy-java-20261027` 에 있습니다. 이 tag 는 PR #2 를 합치기 전 `master` 의 마지막 commit(`084ca2d`)을 가리킵니다. 아래 `git checkout legacy-java-20261027` 줄이 그 판을 꺼냅니다.

**첫 번째 창 — 서버**

```bash
git clone https://github.com/limpst/atom-erp.git
cd atom-erp
git checkout legacy-java-20261027                         # 예전 판 tag (084ca2d, PR #2 전 master)
export JAVA_HOME="/c/tools/jdk-21.0.13.1+2"   # JDK 21 을 둔 폴더
./gradlew :apps:erp-server:devServer                      # http://127.0.0.1:8081
```

**두 번째 창 — 화면** (저장소 폴더에서)

```bash
cd apps/erp-web
npm ci
npm run dev
```

브라우저에서 <http://127.0.0.1:5173> 을 엽니다. 끌 때는 두 창에서 `Ctrl + C` 를 누릅니다. 자세한 내용은 [React 화면 문서](https://github.com/limpst/atom-erp/blob/feat/erp-notion/apps/erp-web/README.md)에 있습니다.

이 서버도 **연습 전용**입니다. 인터넷에 공개하거나 진짜 자료를 넣으면 안 됩니다.

---

**한 줄 요약**: 웹은 `feat/kotlin-flutter` 에 합치면 자동으로 바뀌고, Android 앱은 APK 를 새로 만들어 Releases 에 올려야 바뀝니다.
