# 티처비스 코트 배정 — 모바일 앱 (iOS + Android)

이 폴더는 기존 웹앱(`www/index.html`)을 **Capacitor 8**로 감싸 아이폰·안드로이드 네이티브 앱으로 빌드하기 위한 프로젝트입니다. 코드는 한 벌이고, 같은 화면이 두 플랫폼 앱으로 나옵니다.

```
app/
├─ www/index.html        ← 앱 화면 (기존 코트 배정 앱 그대로)
├─ assets/               ← 앱 아이콘/스플래시 원본 (1024·2732)
│   ├─ icon.png
│   ├─ splash.png
│   └─ splash-dark.png
├─ capacitor.config.json ← 앱 이름·ID·색상
├─ package.json
└─ README.md (이 파일)
```

앱 화면을 고치고 싶으면 `www/index.html`만 수정하고 아래 `npx cap sync`만 다시 돌리면 됩니다. 별도 빌드 도구(웹팩 등)는 필요 없습니다.

---

## 0. 준비물

**공통**
- Node.js 20 LTS 이상 (https://nodejs.org) — 설치 후 터미널에서 `node -v` 로 확인
- 이 폴더를 터미널로 열어두기

**안드로이드 빌드용**
- Android Studio 최신판 (https://developer.android.com/studio) — 설치 시 Android SDK 같이 설치됨
- JDK는 Android Studio에 포함됨

**아이폰(iOS) 빌드용**
- macOS + Xcode (App Store에서 설치)
- CocoaPods: 터미널에서 `sudo gem install cocoapods`
- 실기기 설치/스토어 출시는 Apple Developer 등록(연 $99) 필요. 시뮬레이터 테스트는 무료.

---

## 1. 의존성 설치 (한 번)

이 폴더에서:

```bash
npm install
```

설치 중 버전 오류가 나면 최신으로 맞춰 다시 설치하세요:

```bash
npm install @capacitor/core@latest @capacitor/cli@latest @capacitor/android@latest @capacitor/ios@latest @capacitor/browser@latest
```

> `capacitor.config.json`이 이미 있으므로 `npx cap init`은 하지 않아도 됩니다.

---

## 2. 플랫폼 추가 (한 번)

```bash
# 안드로이드 프로젝트 생성 (android/ 폴더가 만들어짐)
npx cap add android

# 아이폰 프로젝트 생성 (macOS에서만, ios/ 폴더가 만들어짐)
npx cap add ios
```

---

## 3. 아이콘 & 스플래시 생성

`assets/` 안의 이미지로 모든 크기의 아이콘·스플래시를 자동 생성합니다.

```bash
npx capacitor-assets generate
```

안드로이드만 또는 iOS만 생성하려면 `--android` / `--ios` 를 붙이세요.

---

## 4. 웹 화면을 네이티브로 복사 (수정할 때마다)

`www/index.html`을 고친 뒤에는 항상:

```bash
npx cap sync
```

---

## 5. 안드로이드 — 실행 & APK 만들기

```bash
npx cap open android
```

Android Studio가 열리면:

1. 상단 기기 선택에서 **에뮬레이터** 또는 USB로 연결한 **실제 폰**을 고르고 ▶(Run) 버튼으로 실행해 동작을 확인합니다. (실제 폰은 설정 > 개발자 옵션 > USB 디버깅 켜기)
2. **설치용 APK 만들기**: 메뉴 `Build > Build Bundle(s) / APK(s) > Build APK(s)`
   - 완료되면 `android/app/build/outputs/apk/debug/app-debug.apk` 생성 → 이 파일을 폰에 옮겨 설치(사이드로드)하면 됩니다. (테스트/내부 배포용)
3. **서명된 배포용** (스토어 또는 정식 배포): 메뉴 `Build > Generate Signed Bundle / APK`
   - 키스토어(.jks)를 새로 만들고 비밀번호를 **반드시 안전하게 보관**하세요(분실 시 같은 앱으로 업데이트 불가).
   - 플레이스토어 제출은 **AAB(Android App Bundle)** 형식을 선택합니다.

---

## 6. 아이폰(iOS) — 실행 & 배포 (macOS)

```bash
npx cap open ios
```

Xcode가 열리면:

1. 좌측 프로젝트 `App` 선택 → `Signing & Capabilities` 탭에서 본인 **Apple ID/Team**을 지정 (Xcode > Settings > Accounts 에서 Apple ID 추가).
2. 상단에서 시뮬레이터 또는 연결한 아이폰을 고르고 ▶ 실행.
3. 실기기 첫 실행 시 아이폰 `설정 > 일반 > VPN 및 기기 관리`에서 개발자 신뢰 허용.
4. **App Store 출시**: 기기를 `Any iOS Device`로 두고 `Product > Archive` → Organizer에서 App Store Connect로 업로드. (Apple Developer 멤버십 필요)

---

## 7. 앱 이름 / ID / 색상 바꾸기

`capacitor.config.json`:

```json
{
  "appId": "kr.co.teacherservice.court",   // 패키지 ID (출시 후에는 변경 비권장)
  "appName": "티처비스 코트 배정",            // 홈 화면에 보이는 이름
  "backgroundColor": "#157347"
}
```

`appId`/`appName`을 바꾼 뒤에는 `android/`·`ios/` 폴더를 지우고 2번(플랫폼 추가)부터 다시 하는 것이 가장 깔끔합니다.

---

## 8. 데이터 저장에 대해

- 앱 안의 명단·기록·반 명단은 WebView의 **localStorage**에 저장됩니다. 네이티브 앱에서는 **앱을 껐다 켜도 영구 보관**되며 인터넷 없이도 동작합니다. (웹 미리보기에서만 저장이 임시였던 것과 다릅니다.)
- 라켓 구매 버튼(11번가·G마켓·네이버)은 기기의 기본 브라우저로 열립니다.
- 기기 변경 시 데이터 이전이 필요하면 앱의 **‘기록 복사’** 로 내보내 두는 것을 권장합니다.

---

## 자주 쓰는 명령 요약

```bash
npm install                 # 1회
npx cap add android         # 1회
npx cap add ios             # 1회 (mac)
npx capacitor-assets generate
npx cap sync                # www 수정 시마다
npx cap open android        # 안드로이드 스튜디오 열기
npx cap open ios            # Xcode 열기 (mac)
```
