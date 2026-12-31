# DawonAX for macOS

A lightweight native macOS menu bar app that checks free disk space every 15 minutes, alerts you before storage drops below your threshold (`15GB` / `30GB` / `50GB`), and keeps up to 365 days of local daily storage trends.

## Latest Release
- **Website**: [https://whereisdw.github.io/dawonax-mac/](https://whereisdw.github.io/dawonax-mac/)
- **Version**: `v1.0.10` (Build 29)
- **Release Page**: [View v1.0.10 Release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.10)
- **Installer**: `DawonAX-1.0.10-macOS.dmg` ([Direct Download](https://github.com/whereisdw/dawonax-mac/releases/download/v1.0.10/DawonAX-1.0.10-macOS.dmg))
- **Requirements**: macOS 14 (Sonoma) or later · **Apple Silicon (arm64) only** (Intel x86_64 not supported)
- **App language**: English or Korean, following your Mac
- **Signing / Notarization**: Apple `Notarized Developer ID` (`Developer ID Application: Dawon Lee (2Z444T324B)`)

## Install
### Option 1: Homebrew (Recommended)
```bash
brew install --cask whereisdw/dawonax/dawonax
```

### Option 2: Direct DMG
1. Download `DawonAX-1.0.10-macOS.dmg` from the [v1.0.10 release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.10).
2. Open the DMG and drag `DawonAX.app` to `Applications`.
3. Launch DawonAX to view current free storage, choose an alert threshold (`15GB` / `30GB` / `50GB`), and track daily storage changes locally.

## Verify Integrity (SHA-256)
```bash
shasum -a 256 DawonAX-1.0.10-macOS.dmg
```
- `dd5f3a482dee40c6a77b4ee6e5eccd7ed198922c7dde933acc3b41eb768f2916  DawonAX-1.0.10-macOS.dmg`
- Checksum file: `DawonAX-1.0.10-macOS.dmg.sha256`

## What's New in v1.0.10
- The daily storage trend card now shows only the date, free space, and day-over-day change (relative bars and the 2-day summary were removed).
- Removed duplicate text from the check time and storage notices.
- Check times and day boundaries now follow your Mac's local time zone.
- During the New Year sale (2027-01-01 09:00 – 01-16 17:00 KST), the Lidnight Pro price on the MacBook banner switches to the sale price and returns to the regular price afterward.

## Key Features & Changes Since v1.0.2
- Background disk-space checks every 15 minutes from the menu bar
- User-selectable low-storage alert thresholds (`15GB` / `30GB` / `50GB`) with macOS notifications
- Up to 365 days of local daily storage trend history with 7-day and 30-day summaries
- **Removed from the free standalone app since v1.0.2**: Phone pairing, advanced permission settings, AI model settings, and emergency stop controls are not included in the free `v1.0.10` standalone build (remote phone approval is part of [Lidnight Pro](https://lidnight.app/?from=dawonax)).

---

## 한국어 안내

15분마다 맥의 여유 저장공간을 확인해 설정한 기준 아래로 내려가면 알려 주고, 최대 365일 일별 저장공간 추이를 로컬에 기록하는 macOS 네이티브 앱입니다.

### 설치 방법
#### Homebrew로 한 줄 설치
```bash
brew install --cask whereisdw/dawonax/dawonax
```

#### DMG 직접 설치
1. [v1.0.10 릴리스](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.10)에서 `DawonAX-1.0.10-macOS.dmg`를 내려받습니다.
2. DMG를 열고 `DawonAX.app`을 `응용 프로그램(Applications)` 폴더로 끌어다 놓습니다.
3. 앱을 실행하면 현재 저장공간 여유를 자동으로 확인하며, 알림 기준(`15GB` / `30GB` / `50GB`)과 일별 저장공간 추이를 바로 확인할 수 있습니다.

### v1.0.10에서 달라진 점
- 일별 저장공간 추이 카드는 날짜, 여유 공간, 전일 대비 증감만 보여 줍니다(상대 막대와 2일 요약은 뺐습니다).
- 점검 시각과 저장공간 안내에 겹치던 문구를 뺐습니다.
- 점검 시각과 날짜 경계가 사용자 맥의 현지 시간대를 따릅니다.
- 새해 할인 기간(2027-01-01 09:00 ~ 01-16 17:00 KST)에는 MacBook 배너의 Lidnight Pro 가격이 할인가로 바뀌고, 기간이 끝나면 정가로 돌아옵니다.

### 주요 기능 및 v1.0.2 대비 변경 안내
- 15분 주기 백그라운드 저장공간 자동 점검 및 메뉴 막대 상주
- 사용자 선택 알림 기준 (`15GB` / `30GB` / `50GB`) 및 macOS 부족 경고 알림
- 최대 365일 로컬 일별 저장공간 추이 기록 및 최근 7일·30일 변화 요약
- **v1.0.2 대비 제외된 항목**: 이전 판(`v1.0.2`)에 표시되던 폰 연결, 고급 권한 설정, AI 모델 설정, 긴급 정지는 `v1.0.10` 무료 단독 앱에서 제외했습니다(폰 승인은 [Lidnight Pro](https://lidnight.app/?from=dawonax) 기능).
