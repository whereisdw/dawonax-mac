# DawonAX for macOS

A lightweight native macOS menu bar app that checks free disk space every 15 minutes, alerts you before storage drops below your threshold (`15GB` / `30GB` / `50GB`), and keeps up to 365 days of local daily storage trends.

## Latest Release
- **Website**: [https://whereisdw.github.io/dawonax-mac/](https://whereisdw.github.io/dawonax-mac/)
- **Version**: `v1.0.4` (Build 13)
- **Release Page**: [View v1.0.4 Release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.4)
- **Installer**: `DawonAX-1.0.4-macOS.dmg` ([Direct Download](https://github.com/whereisdw/dawonax-mac/releases/download/v1.0.4/DawonAX-1.0.4-macOS.dmg))
- **Requirements**: macOS 14 (Sonoma) or later · **Apple Silicon (arm64) only** (Intel x86_64 not supported)
- **App language**: Korean only in v1.0.4 (every menu, alert, and label in the app is in Korean)
- **Signing / Notarization**: Apple `Notarized Developer ID` (`Developer ID Application: Dawon Lee (2Z444T324B)`)

## Install
### Option 1: Homebrew (Recommended)
```bash
brew install --cask whereisdw/dawonax/dawonax
```

### Option 2: Direct DMG
1. Download `DawonAX-1.0.4-macOS.dmg` from the [v1.0.4 release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.4).
2. Open the DMG and drag `DawonAX.app` to `Applications`.
3. Launch DawonAX to view current free storage, choose an alert threshold (`15GB` / `30GB` / `50GB`), and track daily storage changes locally.

## Verify Integrity (SHA-256)
```bash
shasum -a 256 DawonAX-1.0.4-macOS.dmg
```
- `db8b48f5eb240044f845ffb8ec7eb7290f01b4894caa9c58c0d92beaf669f120  DawonAX-1.0.4-macOS.dmg`
- Checksum file: `DawonAX-1.0.4-macOS.dmg.sha256`

## What's New in v1.0.4
- The first card now says how free space changed since yesterday
- The Lidnight Pro note stays hidden on day one and can be dismissed for good
- Fixed: a failed storage reading no longer shows up as 0GB

## Key Features & Changes Since v1.0.2
- Background disk-space checks every 15 minutes from the menu bar
- User-selectable low-storage alert thresholds (`15GB` / `30GB` / `50GB`) with macOS notifications
- Up to 365 days of local daily storage trend history with 7-day and 30-day summaries
- **Removed from the free standalone app since v1.0.2**: Phone pairing, advanced permission settings, AI model settings, and emergency stop controls are not included in the free `v1.0.4` standalone build (remote phone approval is part of Lidnight Pro).

---

## 한국어 안내

15분마다 맥의 여유 저장공간을 확인해 설정한 기준 아래로 내려가면 알려 주고, 최대 365일 일별 저장공간 추이를 로컬에 기록하는 macOS 네이티브 앱입니다.

### 설치 방법
#### Homebrew로 한 줄 설치
```bash
brew install --cask whereisdw/dawonax/dawonax
```

#### DMG 직접 설치
1. [v1.0.4 릴리스](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.4)에서 `DawonAX-1.0.4-macOS.dmg`를 내려받습니다.
2. DMG를 열고 `DawonAX.app`을 `응용 프로그램(Applications)` 폴더로 끌어다 놓습니다.
3. 앱을 실행하면 현재 저장공간 여유를 자동으로 확인하며, 알림 기준(`15GB` / `30GB` / `50GB`)과 일별 저장공간 추이를 바로 확인할 수 있습니다.

### v1.0.4에서 달라진 점
- 첫 카드에서 저장공간이 어제보다 얼마나 늘고 줄었는지 바로 보입니다.
- Lidnight Pro 안내는 첫날에는 나오지 않고, 닫으면 다시 나오지 않습니다.
- 저장공간을 읽지 못한 때를 0GB로 잘못 보이던 문제를 고쳤습니다.

### 주요 기능 및 v1.0.2 대비 변경 안내
- 15분 주기 백그라운드 저장공간 자동 점검 및 메뉴 막대 상주
- 사용자 선택 알림 기준 (`15GB` / `30GB` / `50GB`) 및 macOS 부족 경고 알림
- 최대 365일 로컬 일별 저장공간 추이 기록 및 최근 7일·30일 변화 요약
- **v1.0.2 대비 제외된 항목**: 이전 판(`v1.0.2`)에 표시되던 폰 연결, 고급 권한 설정, AI 모델 설정, 긴급 정지는 `v1.0.4` 무료 단독 앱에서 제외했습니다(폰 승인은 Lidnight Pro 기능).
