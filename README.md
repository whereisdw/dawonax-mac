# DawonAX for macOS

15분마다 맥의 여유 저장공간을 확인해 설정한 기준 아래로 내려가면 알려 주고, 최대 365일 일별 저장공간 추이를 로컬에 기록하는 macOS 네이티브 앱입니다.

## 최신 릴리스
- **버전**: `v1.0.3` (Build 12)
- **릴리스 페이지**: [v1.0.3 릴리스 보기](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.3)
- **설치 파일**: `DawonAX-1.0.3-macOS.dmg` ([직접 다운로드](https://github.com/whereisdw/dawonax-mac/releases/download/v1.0.3/DawonAX-1.0.3-macOS.dmg))
- **지원 환경**: macOS 14 (Sonoma) 이상 · **Apple Silicon (arm64) 전용** (Intel x86_64 미지원)
- **서명 / 공증**: Apple `Notarized Developer ID` (`Developer ID Application: Dawon Lee (2Z444T324B)`)

## 설치 방법
1. [v1.0.3 릴리스](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.3)에서 `DawonAX-1.0.3-macOS.dmg`를 내려받습니다.
2. DMG를 열고 `DawonAX.app`을 `응용 프로그램(Applications)` 폴더로 끌어다 놓습니다.
3. 앱을 실행하면 현재 저장공간 여유를 자동으로 확인하며, 알림 기준(`15GB` / `30GB` / `50GB`)과 일별 저장공간 추이를 바로 확인할 수 있습니다.

## 무결성 검증 (SHA-256)
```bash
shasum -a 256 DawonAX-1.0.3-macOS.dmg
```
- `72ff980b79d5cfd374b3876e376d6e5bcc52af46958acd62e18b0a927f40aaa6  DawonAX-1.0.3-macOS.dmg`
- 체크섬 파일: `DawonAX-1.0.3-macOS.dmg.sha256`

## 주요 기능 및 v1.0.2 대비 변경 안내
- 15분 주기 백그라운드 저장공간 자동 점검 및 메뉴 막대 상주
- 사용자 선택 알림 기준 (`15GB` / `30GB` / `50GB`) 및 macOS 부족 경고 알림
- 최대 365일 로컬 일별 저장공간 추이 기록 및 최근 7일·30일 변화 요약
- **v1.0.2 대비 제외된 항목**: 이전 판(`v1.0.2`)에 표시되던 폰 연결, 고급 권한 설정, AI 모델 설정, 긴급 정지는 `v1.0.3` 무료 단독 앱에서 제외했습니다(폰 승인은 Lidnight Pro 기능).
