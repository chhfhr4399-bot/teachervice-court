# 🏸 티처비스 코트 배정

배드민턴 코트 배정·점수·랭킹 앱 (학교 수업용). 학생 명단을 입력하면 코트에 자동/수동으로 배정하고, 게임 점수를 기록해 실시간 랭킹과 경기 기록을 남깁니다. 반별 명단 저장·불러오기를 지원합니다.

같은 앱을 **세 가지 형태**로 담았습니다.

| 폴더 | 형태 | 용도 |
|------|------|------|
| `docs/` | **PWA** (설치형 웹앱) | GitHub Pages로 바로 호스팅, 홈 화면 설치·오프라인 |
| `app/` | **네이티브 앱** (Capacitor) | iOS·Android 앱 빌드 |
| `web/` | **단일 HTML** | 파일 하나로 어디서나 실행 |

세 버전은 화면 코드가 사실상 동일합니다.

## 주요 기능
- 학생 명단 일괄 입력 (한 줄에 한 명)
- 코트 수 선택(1~6), 1코트부터 4명씩 채우는 자동 배정(랜덤/입력순) + 수동 배정
- 코트별 게임 종료 → 점수 입력 → 승패·득실 누적
- 실시간 랭킹(승 → 득실 → 득점), 경기 기록 로그 + 표 복사
- 반별 명단 저장/불러오기, 모든 데이터 기기에 영구 저장(localStorage)

---

## 1. GitHub에 올리기

이 폴더에서 (`<USERNAME>`, `<REPO>`는 본인 것으로 교체):

```bash
git init
git add .
git commit -m "first commit: 티처비스 코트 배정"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git push -u origin main
```

> GitHub CLI(`gh`)가 있다면 저장소 생성+푸시를 한 번에:
> ```bash
> gh repo create <REPO> --public --source=. --remote=origin --push
> ```

## 2. PWA를 GitHub Pages로 공개하기 (무료 HTTPS)

1. GitHub 저장소 → **Settings → Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main`, 폴더: **`/docs`** 선택 후 Save
4. 잠시 뒤 `https://<USERNAME>.github.io/<REPO>/` 주소가 발급됩니다.
5. 그 주소를 폰에서 열고 설치:
   - 안드로이드 Chrome: 메뉴(⋮) → "앱 설치"
   - 아이폰 Safari: 공유 → "홈 화면에 추가"

Pages는 HTTPS라서 서비스워커(오프라인)가 정상 동작합니다. 상대 경로로 작성돼 있어 `/<REPO>/` 하위 경로에서도 잘 동작합니다.

> 화면을 수정해 다시 배포할 땐 `docs/sw.js`의 `CACHE` 값(`tv-court-v1` → `v2` …)을 올려야 기기에서 새 버전으로 갱신됩니다.

## 3. iOS·Android 네이티브 앱 빌드

`app/` 폴더로 이동해 [`app/README.md`](app/README.md)의 단계를 따르세요. 요약:

```bash
cd app
npm install
npx cap add android      # 맥에서는 npx cap add ios 도
npx capacitor-assets generate
npx cap sync
npx cap open android     # 또는 npx cap open ios
```

## 4. 단일 HTML 버전

`web/index.html` 파일 하나로 끝납니다. 브라우저로 열거나 Netlify 등에 올려 쓰면 됩니다.

---

## 라이선스
MIT — `LICENSE` 참조. (Copyright 표기는 자유롭게 수정하세요.)
