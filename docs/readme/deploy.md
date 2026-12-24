# 배포하기 (AWS · 웹 · Android 앱)

[← 처음 화면(README)으로](../../README.md)

### 4-3. AWS 배포 (회사 서버)

**쉬운 말:** 회사 서버는 AWS 서울에 있는 컴퓨터 **한 대**(EC2)입니다. GitHub 에 올려도 저절로 바뀌지 않고, 사람이 명령을 실행해야 바뀝니다.

```mermaid
flowchart LR
  U["사용자"] -->|"HTTPS 443"| C["Caddy"]
  subgraph EC2["EC2 한 대 (Amazon Linux 2023)"]
    C -->|"erp.saitom.co.kr"| S["ERP 서버 + 웹<br>127.0.0.1:8080"]
    C -->|"erp-login.saitom.co.kr"| K["Keycloak<br>127.0.0.1:8180"]
    S --> D[("PostgreSQL 16<br>atom_erp · keycloak")]
    K --> D
    S --> F["사진 · 도면<br>/var/lib/atom-erp/evidence"]
  end
  PC["담당자 PC<br>배포판 만들기"] -->|"S3 에 올리고<br>SSM 으로 실행"| S
```

> [!NOTE]
> AWS 배포 스크립트(`deploy/aws/`)는 아직 이 가지에 없습니다. [PR #8](https://github.com/limpst/atom-erp/pull/8)(`docs/aws-deploy` 가지)을 합쳐야 아래 명령을 쓸 수 있습니다.

**새 판 배포하기.** 준비물은 x86 PC, Docker, AWS CLI 와 로그인, `.deploy/aws.env` 입니다.

1. 배포할 커밋의 자동 검사가 모두 초록색인지 봅니다.
2. 새 마이그레이션이 있으면 **EBS 스냅샷(디스크 사진)을 먼저** 만듭니다.
3. 아래 명령을 차례로 실행합니다.

```bash
git status --short                                      # 아무것도 안 나와야 합니다
bash deploy/aws/build-release.sh                        # 배포판 만들기
bash deploy/aws/deploy.sh "$(git rev-parse --short=7 HEAD)"   # 서버에 올리고 바꾸기
curl https://erp.saitom.co.kr/actuator/health           # {"status":"UP"} 이면 성공
```

약 6분 안에 새 판이 건강하지 않으면 서버가 **앱만** 이전 판으로 되돌립니다. **DB 는 되돌아가지 않습니다.** 그래서 스냅샷이 꼭 필요합니다.

**알아 둘 한계**

| 한계 | 뜻 |
|---|---|
| 서버가 한 대 | 멈추면 ERP 와 로그인이 함께 멈춥니다 |
| 백업이 하루 한 번 | 디스크가 고장 나면 최대 하루치 자료를 잃을 수 있습니다 |
| PDF 변환기(Gotenberg) 없음 | 보고서 PDF 가 자리만 채운 파일로 나옵니다 |

비밀번호와 키는 코드나 README 에 적지 않습니다.

## 6. Flutter 앱 배포하기

**배포**는 내 컴퓨터에서 고친 것을 **다른 사람도 쓸 수 있게 내보내는 일**입니다.

> [!NOTE]
> **기준 가지**: PR #2 병합 뒤 기준은 `master` 입니다. 병합 전인 지금은 `feat/kotlin-flutter` 에서 봅니다.
>
> **데모 웹 배포 가지**는 기준 가지와 따로 정합니다. [`render.yaml`](https://github.com/limpst/atom-erp/blob/feat/erp-notion/render.yaml) 의 `branch` 값이 정하고, 지금 값은 `feat/kotlin-flutter` 입니다. [병합 계획](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/MERGE_PLAN_PR1_PR2.md)은 병합 뒤에도 이 값과 가지를 그대로 둡니다. 그래서 데모 웹은 `feat/kotlin-flutter` 에 올라간 것만 배포합니다. `master` 에만 합친 것은 데모에 나오지 않습니다.

### 6-1. 먼저 이것만 알면 됩니다

화면 코드는 하나지만 **나가는 문은 두 개**입니다.

```mermaid
flowchart TD
  A["화면 코드를 고침<br>apps/erp_flutter"] --> B["GitHub 에 올림<br>데모 배포 가지<br>(지금 feat/kotlin-flutter)"]
  B -->|"🤖 자동"| C["Render 가 웹을 새로 만듦<br>약 8분"]
  C --> D["💻 웹 쓰는 사람:<br>새로고침하면 끝"]
  A -->|"🙋 사람이 직접"| E["APK 파일 만들기"]
  E --> F["GitHub Releases 에 올리기"]
  F --> G["📱 앱 쓰는 사람:<br>새 파일을 받아 다시 설치"]
```

| | 💻 웹 | 📱 Android 앱 |
|---|---|---|
| 누가 내보내나요 | Render 가 **자동으로** | 사람이 **직접** |
| 언제 바뀌나요 | 데모 배포 가지(지금 `feat/kotlin-flutter`)에 올리면 약 8분 뒤 | 새 APK 를 올리고, 쓰는 사람이 다시 설치했을 때 |
| 비유 | 가게 간판 바꾸기. 모두 바로 새 간판을 봅니다 | 새 책 나눠 주기. 받은 사람만 새 책을 봅니다 |

> **자주 하는 실수**: GitHub 에 올리고 "앱도 바뀌었겠지" 생각하는 것입니다. **웹만 바뀝니다.** 앱은 APK 를 새로 만들어야 합니다.
>
> 서버도 웹과 함께 새것이 됩니다. 그래서 서버의 약속(API)을 바꾸면 **옛날 앱이 고장 날 수 있습니다.** 그럴 때는 APK 도 바로 새로 내보냅니다.

### 6-2. 내보내기 전에 검사하기

요리를 손님에게 내기 전에 맛보는 것과 같습니다.

```bash
cd apps/erp_flutter
flutter pub get --enforce-lockfile       # 정해진 부품만 받기
flutter analyze --no-fatal-infos         # 틀린 글자 · 위험한 코드 찾기
flutter test                             # 자동 시험
flutter build web --release              # 웹이 만들어지는지 확인
```

하나라도 실패하면 **내보내지 않습니다.** 먼저 고칩니다.

### 6-3. 웹 배포하기 (자동)

**순서**

1. 새 가지(branch)에서 코드를 고치고 [6-2](#6-2-내보내기-전에-검사하기) 검사를 합니다.
2. GitHub 에 올리고 **PR**(합쳐 달라는 부탁)을 만듭니다. 합칠 곳은 기준 가지입니다. 병합 뒤에는 `master`, 병합 전인 지금은 `feat/kotlin-flutter` 입니다.
3. GitHub 의 자동 검사(CI)가 **모두 초록색**인지 봅니다. 약 15~20분 걸립니다.
4. PR 을 합칩니다. 합친 곳이 데모 배포 가지(지금 `feat/kotlin-flutter`)이면 **이때 배포가 저절로 시작됩니다.**
5. 약 8분 기다립니다.
6. 아래처럼 확인합니다.

```bash
curl -i https://atom-erp-demo.onrender.com/healthz
```

첫 줄에 `200` 이 보이면 서버가 건강한 것입니다. 이어서 웹을 열고 `Ctrl + F5`(완전히 새로고침)를 누른 뒤, **고친 화면을 직접 눈으로** 봅니다. `200` 은 "서버가 켜졌다"는 뜻일 뿐, 새 판인지는 알려 주지 않습니다.

> [!WARNING]
> **Render 는 자동 검사를 기다리지 않습니다.** 데모 배포 가지(`feat/kotlin-flutter`)에 올라가는 순간 배포를 시작합니다.
> 그래서 이 가지에 바로 올리지 말고, PR 에서 초록색을 먼저 확인합니다. 글자 하나만 고쳐도 배포가 다시 됩니다.

**Render 안에서는 무슨 일이 일어나나요?**

```mermaid
flowchart LR
  A["1. Flutter 3.50.1<br>내려받기"] --> B["2. 웹 화면 만들기<br>flutter build web"]
  B --> C["3. 서버 만들기<br>Gradle"]
  C --> D["4. 상자 하나에<br>모두 담기"]
  D --> E["5. 켜고 건강 확인<br>/healthz"]
```

이 순서는 [`deploy/render/Dockerfile`](https://github.com/limpst/atom-erp/blob/feat/erp-notion/deploy/render/Dockerfile) 에 적혀 있습니다. 어느 가지를 배포할지는 [`render.yaml`](https://github.com/limpst/atom-erp/blob/feat/erp-notion/render.yaml) 이 정합니다.

**Render 에 넣어 둔 설정값** (Render 화면 → `atom-erp-demo` → Environment)

| 이름 | 쉬운 뜻 | 꼭 필요한가요 |
|---|---|---|
| `DEMO_USER` | 웹 로그인 아이디 | 네. 없으면 서버가 켜지지 않습니다 |
| `DEMO_PASSWORD` | 웹 로그인 비밀번호. 12자 이상 | 비우면 아무도 모르는 비밀번호로 잠깁니다 |
| `ATOM_APP_TOKEN` | 자료를 쓰고 고칠 때 보여 주는 열쇠. 32자 이상 | 선택. 비우면 꺼집니다 |
| `JAVA_OPTS` | 서버가 쓸 메모리 크기 | 이미 정해져 있습니다 |
| `DEMO_RESET_AT_UTC` | 자료를 처음으로 되돌리는 시각 | 선택. 기본은 한국 시간 새벽 4시. `off` 로 끕니다 |

비밀번호와 열쇠는 **Render 화면에만** 넣습니다. 코드나 README 에 적지 않습니다.

### 6-4. Android 앱 배포하기 (직접)

**준비물**: Flutter 3.50.1, Android SDK, JDK 17 이상(21 도 됩니다), GitHub 프로그램 `gh`(로그인한 상태). `flutter doctor` 를 실행해 **Android toolchain** 줄에 초록 체크가 있는지 봅니다.

#### ① 번호 정하기

앱에는 번호가 두 개 있습니다.

| 이름 | 예 | 쉬운 뜻 |
|---|---|---|
| `--build-name` | `0.2.3` | **사람이 보는** 번호 |
| `--build-number` | `23` | **휴대폰이 보는** 번호. 지난번보다 **꼭 커야** 합니다 |

지난번보다 작으면 휴대폰이 "옛날 것"이라고 생각해서 설치를 거절합니다. 지금 나가 있는 판은 0.2.2 입니다. 아래의 `0.2.3` 과 `23` 은 예시이니, 지난번에 쓴 번호를 확인하고 정하세요.

#### ② APK 만들기

```bash
cd apps/erp_flutter
flutter pub get --enforce-lockfile
flutter build apk --release --build-name 0.2.3 --build-number 23 \
  --target-platform android-arm,android-arm64,android-x64 \
  --dart-define=ERP_API_BASE=https://atom-erp-demo.onrender.com
```

- 마지막 줄은 앱에 **"이 서버로 전화해"** 하고 번호를 적어 주는 것입니다. **빼먹으면 안 됩니다.** 빼면 앱이 가상 휴대폰용 주소(`10.0.2.2:8081`)를 찾아서, 진짜 휴대폰에서는 연결되지 않습니다.
- 결과 파일은 `build/app/outputs/flutter-apk/app-release.apk` 입니다.

> [!IMPORTANT]
> **앱은 항상 같은 컴퓨터에서 만드세요.** 지금 앱에는 시험용 도장(debug 서명)이 찍히는데, 이 도장은 **컴퓨터마다 다릅니다.**
> 도장이 다르면 휴대폰이 "다른 사람이 만든 앱"이라고 보고 덮어 설치를 막습니다.
> 그러면 옛 앱을 지워야 하고, **아직 보내지 않은 현장 기록도 함께 사라집니다.**

**실데이터 모드 서버에서 쓰기**: APK 는 같은 명령으로 만듭니다. 앱 토큰은 **빌드 값(--dart-define)이나 저장소에 넣지 않습니다.** 설치한 사람이 **서버 연결 설정** 화면에 한 번 넣고, 직원 계정으로 로그인합니다. 순서는 [docs/REALDATA_MODE.md](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/REALDATA_MODE.md) 의 "Android 앱에서 로그인" 에 있습니다.

#### ③ 이름 바꾸고 지문 만들기

```bash
cp build/app/outputs/flutter-apk/app-release.apk atom-erp-phone.apk
sha256sum atom-erp-phone.apk
```

`sha256sum` 은 파일의 **지문**을 보여 줍니다. 받은 파일의 지문이 이것과 같으면 중간에 바뀌지 않은 진짜 파일입니다.

#### ④ 내 휴대폰에서 먼저 써 보기

올리기 전에 꼭 확인합니다.

- [ ] 옛 앱을 지우지 않고 **그 위에** 설치된다
- [ ] 앱이 열리고 "오늘 할 일" 숫자가 보인다 (서버와 연결됐다는 뜻)
- [ ] 이번에 고친 화면이 잘 된다
- [ ] 비행기 모드에서 현장 기록을 적고, 인터넷을 켠 뒤 **지금 동기화**를 누르면 보내진다

#### ⑤ GitHub 에 올리기

```bash
gh release upload app-v0.2.0-demo atom-erp-phone.apk --clobber -R limpst/atom-erp
```

- `--clobber` 는 **같은 이름의 옛 파일을 지우고 새것으로 바꾼다**는 뜻입니다. 되돌릴 수 있게 **옛 APK 를 먼저 따로 저장**해 두세요.
- 꼬리표 이름(`app-v0.2.0-demo`)은 그대로 둡니다. 그래야 사람들이 쓰던 주소가 바뀌지 않습니다.
- Releases 화면의 설명에 **앱 번호, 바뀐 점, 새 지문**을 적습니다.

#### ⑥ 사람들에게 알리기

1. 먼저 앱의 **현장조사 기록** → **지금 동기화**를 눌러 "전송 대기 0"을 만듭니다.
2. 새 파일을 받아 그 위에 설치합니다. 옛 앱은 지우지 않습니다.

### 6-5. 만들 때 넣는 설정값

`--dart-define=이름=값` 은 앱을 만들 때 **쪽지를 붙이는 것**입니다. 만든 다음에는 바꿀 수 없어서, 값을 바꾸려면 앱을 다시 만들어야 합니다.

| 이름 | 쉬운 뜻 | 안 넣으면 |
|---|---|---|
| `ERP_API_BASE` | 서버 주소 | 웹은 지금 열린 주소, Android 는 `http://10.0.2.2:8081` |
| `ERP_AUTH_MODE` | 로그인 방법. `dev`(연습용) 또는 `oidc`(진짜 로그인) | `dev` |
| `ERP_OIDC_AUTHORITY` | 로그인 서버 주소 | `http://localhost:8180/realms/atom-internal` |
| `ERP_OIDC_CLIENT_ID` | 로그인 서버에 등록한 웹 이름 | `erp-web` |

> [!CAUTION]
> **비밀번호나 열쇠를 `--dart-define` 에 넣지 마세요.** 앱 파일을 뜯으면 누구나 읽을 수 있습니다.

### 6-6. 서버가 웹을 직접 보여 주게 하기 (선택)

웹 화면을 서버 파일 안에 넣어 **파일 하나**로 만들 수도 있습니다. 문지기(Caddy) 없이 쓸 때 편합니다.

```bash
(cd apps/erp_flutter && flutter build web --release)
./gradlew :apps:erp-server:jar -PflutterWeb=apps/erp_flutter/build/web
```

### 6-7. 진짜 회사에서 쓸 운영 배포 (아직 준비 중)

지금까지의 방법은 모두 **연습용 데모**입니다. 진짜 자료를 넣으려면 아래가 다릅니다.

| | 데모 (지금) | 운영 (준비 중) |
|---|---|---|
| 자료 | 가짜. 매일 새벽 처음으로 돌아감 | 진짜. 계속 보관 |
| 로그인 | 사람을 그냥 고름 | Keycloak 에서 진짜 로그인 |
| 창고 | 상자 안의 연습용 | 따로 둔 PostgreSQL |
| 사진 · 보고서 | 서버 안 | 지울 수 없는 저장소(S3 Object Lock) |
| 켜는 방법 | Render 자동 | `preflight.sh` 로 점검한 뒤 `run-erp.sh` |
| 앱 도장 | 시험용(debug) | 회사 도장(release 서명) |

운영용 앱은 이렇게 만들 **예정**입니다. `<…>` 는 정해지면 채웁니다.

```bash
flutter build apk --release \
  --dart-define=ERP_AUTH_MODE=oidc \
  --dart-define=ERP_OIDC_AUTHORITY=https://<로그인 서버>/realms/atom-internal \
  --dart-define=ERP_API_BASE=https://<운영 서버>
```

**시작하기 전에 끝내야 할 일**

- [ ] 개인정보를 해외 서버(싱가포르)에 두어도 되는지 법무 확인
- [ ] 사진 보관용 S3 저장소와 열쇠 만들기
- [ ] 회사 도장(서명 키)을 만들고 안전한 곳에 보관하기. **잃어버리면 같은 앱으로 업데이트할 수 없습니다**
- [ ] `android/app/build.gradle.kts` 의 서명을 debug 에서 회사 도장으로 바꾸기
- [ ] 로그인 서버에 앱이 돌아올 주소(`com.atomeng.erp:/oauth2redirect`) 등록하기
- [ ] 진짜 휴대폰에서 로그인 한 번 해 보기

전체 목록은 [운영 준비 목록](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/ops/PLAN_A_CHECKLIST.md)과 [운영 배포 계획](https://github.com/limpst/atom-erp/blob/feat/erp-notion/docs/PROD_DEPLOYMENT_PLAN.md)에 있습니다.

### 6-8. 잘못 내보냈을 때 되돌리기

당황하지 않아도 됩니다.

**웹 · 서버**: 문제가 된 변경을 취소하는 새 변경을 만들어 올립니다. 그러면 Render 가 다시 배포합니다.

```bash
git revert <문제가 된 커밋 번호>    # 합친(merge) 커밋이면 -m 1 을 붙입니다
git push origin feat/kotlin-flutter   # 데모 배포 가지(render.yaml 의 branch)
```

급하면 Render 화면의 배포 목록에서 **잘 되던 판을 골라 Rollback** 을 누릅니다. 이때 자동 배포가 꺼질 수 있으니, 고친 뒤 다시 켜졌는지 확인합니다.

**Android 앱**: 휴대폰은 더 낮은 번호의 앱을 거절합니다. 그래서 옛 파일을 다시 올리는 것만으로는 부족합니다. **옛 코드로 돌아가서 더 큰 번호로 새로 만들어** 올립니다. 예를 들어 0.2.3(23)이 잘못됐다면, 잘 되던 코드로 0.2.4(24)를 만듭니다.

### 6-9. 배포할 때 자주 생기는 문제

| 이런 일이 생기면 | 이유 | 이렇게 하세요 |
|---|---|---|
| GitHub 에 올렸는데 **웹이 그대로** | 아직 만드는 중이거나 브라우저가 옛 화면을 기억함 | 약 8분 기다린 뒤 `Ctrl + F5`. Render 화면에서 배포가 실패했는지도 봅니다 |
| 웹은 바뀌었는데 **앱이 그대로** | 앱은 자동으로 안 바뀜 | [6-4](#6-4-android-앱-배포하기-직접) 순서로 APK 를 새로 냅니다 |
| 앱이 **서버에 연결 못 함** | APK 를 만들 때 서버 주소를 빼먹음 | `--dart-define=ERP_API_BASE=…` 를 넣어 다시 만듭니다 |
| **"기존 패키지와 서명이 충돌"** | 다른 컴퓨터에서 만들어 도장이 다름 | 먼저 동기화하고, 옛 앱을 지운 뒤 설치합니다 |
| 설치가 **거절됨** | 앱 번호가 지난번보다 작거나, Android 11 보다 낮음 | `--build-number` 를 키우거나 휴대폰 버전을 봅니다 |
| `pub get` 이 **lockfile** 오류를 냄 | 부품 목록이 서로 다름 | 정해진 Flutter(3.50.1)인지 봅니다. 일부러 부품을 바꿨다면 `pubspec.lock` 도 같이 올립니다 |
| 화면 주소에서 새로고침하면 **404** | 모르는 주소를 첫 화면으로 보내는 설정이 없음 | `serve_web.py` 나 Caddy 로 엽니다. 파일만 올리는 서버는 이 설정이 필요합니다 |
| 새벽 4시쯤 **502** | 데모 자료를 처음으로 되돌리는 중 | 1~3분 뒤 다시 엽니다 |
