# DawonAX for macOS

A lightweight native macOS menu bar app that checks free disk space every 15 minutes, alerts you before storage drops below your threshold (`15GB` / `30GB` / `50GB`), and keeps up to 365 days of local daily storage trends.

## Latest Release
- **Website**: [https://whereisdw.github.io/dawonax-mac/](https://whereisdw.github.io/dawonax-mac/)
- **Version**: `v1.0.5` (Build 14)
- **Release Page**: [View v1.0.5 Release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.5)
- **Installer**: `DawonAX-1.0.5-macOS.dmg` ([Direct Download](https://github.com/whereisdw/dawonax-mac/releases/download/v1.0.5/DawonAX-1.0.5-macOS.dmg))
- **Requirements**: macOS 14 (Sonoma) or later · **Apple Silicon (arm64) only** (Intel x86_64 not supported)
- **App language**: English or Korean, following your Mac
- **Signing / Notarization**: Apple `Notarized Developer ID` (`Developer ID Application: Dawon Lee (2Z444T324B)`)

## Install
### Option 1: Homebrew (Recommended)
```bash
brew install --cask whereisdw/dawonax/dawonax
```

### Option 2: Direct DMG
1. Download `DawonAX-1.0.5-macOS.dmg` from the [v1.0.5 release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.5).
2. Open the DMG and drag `DawonAX.app` to `Applications`.
3. Launch DawonAX to view current free storage, choose an alert threshold (`15GB` / `30GB` / `50GB`), and track daily storage changes locally.

## Verify Integrity (SHA-256)
```bash
shasum -a 256 DawonAX-1.0.5-macOS.dmg
```
- `b90bec6cafd1f8082e38fef060f75a65508d7df40d864266199b6123a7f8bca7  DawonAX-1.0.5-macOS.dmg`
- Checksum file: `DawonAX-1.0.5-macOS.dmg.sha256`

## What's New in v1.0.5
- The whole app is now in English on Macs set to any language other than Korean: window, menu bar menu, and alerts
- v1.0.4 and earlier showed Korean on every Mac

## Key Features & Changes Since v1.0.2
- Background disk-space checks every 15 minutes from the menu bar
- User-selectable low-storage alert thresholds (`15GB` / `30GB` / `50GB`) with macOS notifications
- Up to 365 days of local daily storage trend history with 7-day and 30-day summaries
- **Removed from the free standalone app since v1.0.2**: Phone pairing, advanced permission settings, AI model settings, and emergency stop controls are not included in the free `v1.0.5` standalone build (remote phone approval is part of [Lidnight Pro](https://lidnight.app/?from=dawonax)).

---

## 한국어 안내

15분마다 맥의 여유 저장공간을 확인해 설정한 기준 아래로 내려가면 알려 주고, 최대 365일 일별 저장공간 추이를 로컬에 기록하는 macOS 네이티브 앱입니다.

### 설치 방법
#### Homebrew로 한 줄 설치
```bash
brew install --cask whereisdw/dawonax/dawonax
```

#### DMG 직접 설치
1. [v1.0.5 릴리스](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.5)에서 `DawonAX-1.0.5-macOS.dmg`를 내려받습니다.
2. DMG를 열고 `DawonAX.app`을 `응용 프로그램(Applications)` 폴더로 끌어다 놓습니다.
3. 앱을 실행하면 현재 저장공간 여유를 자동으로 확인하며, 알림 기준(`15GB` / `30GB` / `50GB`)과 일별 저장공간 추이를 바로 확인할 수 있습니다.

### v1.0.5에서 달라진 점
- 맥의 언어에 맞춰 한국어 또는 영어로 보입니다. 한국어 맥에서는 지금까지와 같습니다.

### 주요 기능 및 v1.0.2 대비 변경 안내
- 15분 주기 백그라운드 저장공간 자동 점검 및 메뉴 막대 상주
- 사용자 선택 알림 기준 (`15GB` / `30GB` / `50GB`) 및 macOS 부족 경고 알림
- 최대 365일 로컬 일별 저장공간 추이 기록 및 최근 7일·30일 변화 요약
- **v1.0.2 대비 제외된 항목**: 이전 판(`v1.0.2`)에 표시되던 폰 연결, 고급 권한 설정, AI 모델 설정, 긴급 정지는 `v1.0.5` 무료 단독 앱에서 제외했습니다(폰 승인은 [Lidnight Pro](https://lidnight.app/?from=dawonax) 기능).
