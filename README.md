# 🍱 KitchenPic 주문 알리미 (LunchPop POS)

> 공유주방 입점 매장용 **자동 주문 수신 + 열영수증 출력** Windows 프로그램
> 고객 노출 브랜드는 **KitchenPic**, 내부 코드/파일명은 `LunchPop` 그대로 사용합니다.

[![GitHub release](https://img.shields.io/github/v/release/jaewoo-heo/lunchpop-pos)](https://github.com/jaewoo-heo/lunchpop-pos/releases)
[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)](https://github.com/jaewoo-heo/lunchpop-pos/releases)

| 구성요소 | 현재 버전 |
|---|---|
| Master (`lunchpop_master.py`) | **v4.8** |
| Launcher (`lunchpop_launcher.py`) | v1.1 |
| Setup (`lunchpop_setup.py`) | v1.1 |
| 백업 출력 도구 (`lunchpop_backup.py`) | v1.2 |
| GAS 백엔드 (`gas_server.js`) | **v2.5** |

---

## 📌 개요

공유주방에 입점한 매장의 점심 케이터링 주문을 **60초마다 자동으로 받아 영수증 프린터로 출력**합니다.
별도 서버 없이 **Google Sheets + Google Apps Script(GAS)** 를 백엔드로 사용합니다.

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| **자동 주문 수신/출력** | 60초 폴링 → 미인쇄 주문 자동 출력 → 서버에 인쇄완료 기록 |
| **같은 주방 브랜드 묶음** (v4.8) | 한 주방이 브랜드 2개 이상을 PC·프린터 1대로 운영. 주문마다 자기 브랜드명으로 출력 |
| **영수증 배달일자 표시** (v4.5) | 영수증에 배달일자 + 배달예정 시간 출력 |
| **지난 날짜 주문 출력 보류** (v4.6) | 배달일자가 지난 주문은 자동출력하지 않음 (전날 주문이 다음날 출력되는 사고 방지) |
| **프린터 지원** | Windows 프린터(드라이버) / COM 포트 직접 출력, COM 통신 속도 선택 (v4.7) |
| **인쇄완료 재전송 큐** | 인쇄완료 기록 실패 시 로컬에 저장 후 재전송 (재시작 시 중복 출력 방지) |
| **플로팅 대시보드** | 항상 위 미니 상태바, 주문 목록·재출력·설정·로그 |
| **자동 업데이트** | Launcher가 PC 시작 시 SHA256 비교 → 새 Master 자동 교체 |
| **스레드 감시** | 폴링 스레드가 죽으면 자동 재시작 |
| **원격 로그 / Heartbeat** | 1시간마다 `log` 시트에 정상 가동 기록 |
| **Slack 장애 알림** | 매장 PC 무응답·미출력 주문 감지 시 Slack 알림 (평일, 주방당 1시간 1회) |
| **백업 출력 도구** | 매장 PC 장애 시 시설 관리실 PC에서 해당 매장 주문을 대신 출력 |

---

## 🏗 아키텍처

```
[쇼핑몰 주문] → [Google Sheets: raw → data 탭]
                     ↕ GAS Web App (fetchV2 / markDone / log / checkUpdate / getStores / getKitchen)
[LunchPop_Launcher.exe]  ← PC 시작 시 자동 실행
   SHA256 비교 → 다르면 새 Master 다운로드·교체
        ↓
[LunchPop_Master.exe]    ← 60초 폴링 + 영수증 출력 + 대시보드
        ↓
   열영수증 프린터

[LunchPop_Backup.exe]    ← 시설 관리실 PC, 장애 시 수동 출력
[GAS 10분 트리거]        ← checkHealthAndAlert → Slack 웹훅
[GitHub Actions]         ← v* 태그 → 4개 exe 빌드 → Release 업로드
```

---

## 📁 파일 구조

```
lunchpop-pos/
├── .github/workflows/
│   ├── build.yml           # v* 태그 push 시 Master/Launcher/Setup/Backup 빌드 + Release
│   └── build-backup.yml    # (수동) 백업 도구만 기존 Release에 다시 빌드
├── assets/
│   ├── logo.ico            # 앱 아이콘 (KitchenPic)
│   └── alarm.wav           # 신규 주문 알림음 ("키친픽 주문!")
├── docs/index.html         # GitHub Pages 설치 페이지
├── lunchpop_master.py      # 메인 앱
├── lunchpop_launcher.py    # 업데이트 + Master 실행
├── lunchpop_setup.py       # 최초 설치 (C:\LunchPop\)
├── lunchpop_backup.py      # 관리실용 백업 출력 도구
├── setup_admin.manifest    # Setup UAC 관리자 권한
├── gas_server.js           # GAS 백엔드
├── FEATURES.md             # 기능 상세 분석
├── CODE_REVIEW.md          # 보안/안정성 리뷰 기록
└── CLAUDE.md               # 작업 가이드
```

---

## 🚀 매장 설치

설치 페이지: **https://jaewoo-heo.github.io/lunchpop-pos/**

1. `LunchPop_Setup.exe` 다운로드 → 실행 (UAC 승인)
   - SmartScreen 경고 시 **"추가 정보" → "실행"**
2. `C:\LunchPop\` 에 자동 설치 + 바탕화면 바로가기 + 시작프로그램 등록
3. 첫 실행 화면에서 **매장(브랜드) 선택 → 프린터 선택 → (COM이면) 통신 속도 선택**
   - 같은 주방 브랜드가 있으면 "이 PC는 다음 브랜드 주문을 모두 출력합니다"가 표시됨
4. 설정 → **테스트 출력**으로 확인 (용지에 출력 대상 브랜드 목록이 찍힘)

> 매장 등록은 설치 **전에** `매장목록` 시트에 브랜드명을 먼저 추가해야 목록에 나옵니다.

---

## 🍳 같은 주방 브랜드 묶음 (v4.8 / GAS v2.5)

한 주방(호실)에서 여러 브랜드를 PC·프린터 1대로 운영할 때 사용합니다.

1. **`주방목록` 시트** A열에 주방코드 입력 — 형식 `시설코드-호실` (예: `GN-21`)
2. **`매장목록` 시트** B열(주방코드) 드롭다운에서 같은 주방 브랜드끼리 **같은 코드** 선택
   - 브랜드가 하나뿐인 매장은 B열 비워둬도 됨
   - C열(같은 주방 브랜드)에 묶인 결과가 자동 표시됨
3. 그 주방 PC는 그룹 내 **아무 브랜드나** 선택하면 그룹 전체 주문을 받습니다.

| 시설코드 | 시설 | 시설코드 | 시설 |
|---|---|---|---|
| `SC` | 서초점 | `HG` | 회기점 |
| `GN` | 강남역점 | `HW2` | 화곡2호점 |
| `SS2` | 삼성2호점 | `SN` | 신촌점 |
| `GJ` | 광진점 | `SB` | 성북점 |
| `GA1` / `GA3` | 관악1·3호점 | `BC` | 부천점 |
| `NH1` / `NH2` | 논현1·2호점 | `IC` | 인천시청점 |
| `SW` | 수원점 | | |

> ⚠️ `data` 탭 E열(상호명)은 **브랜드명**(`raw` Z열)이어야 합니다. 정산용 **가맹점명**(`raw` X열)이 들어가면 묶음이 동작하지 않습니다.
> 정산·GMV는 기존처럼 가맹점명 기준을 유지하세요 (`Menu list` B열=가맹점명, D열=상호).

`주방목록`/드롭다운/C열 수식은 GAS 편집기에서 `setupKitchenCodeSheet()` 1회 실행으로 생성됩니다 (이미 실행 완료).

---

## 🔄 릴리즈 (관리자)

1. 코드 수정 → PR 병합 (`main`)
2. **태그 생성**: GitHub → Releases → *Draft a new release* → 태그 `v4.x` (*Create new tag on publish*, target `main`) → Publish
   (또는 `git tag v4.x && git push origin v4.x`)
3. GitHub Actions가 4개 exe 빌드 → Release에 업로드 (5~10분)
4. **`버전관리` 시트** 업데이트:

| 셀 | 값 |
|----|----|
| `A2` | 버전 번호 (기록용, 예: `4.8`) |
| `B2` | Release의 `LunchPop_Master.exe` 다운로드 URL |
| `C2` | Release 본문의 Master **SHA256** ← 이 값이 바뀌어야 업데이트됨 |

5. 매장 PC가 **재부팅되거나 바로가기로 재실행될 때** Launcher가 새 Master로 교체합니다.
   - Master 실행 중에는 업데이트하지 않습니다 → 즉시 적용하려면 트레이 → 프로그램 종료 → 바로가기 실행
   - 적용 확인: `log` 시트에 `CONNECTED v4.x` 기록

### GAS 배포 ⚠️

`gas_server.js` 를 Apps Script 편집기에 붙여넣은 뒤
**배포 관리 → 기존 배포 ✏️ → 버전: 새 버전 → 배포**.
"새 배포"를 만들면 URL이 바뀌어 **전 매장이 중단**됩니다.

> 클라이언트와 GAS를 함께 바꿀 때는 보통 **클라이언트 먼저 → 매장 PC 업데이트 확인 → GAS** 순서.

---

## 📊 스프레드시트 구조 (`[lunchpop] order data(auto)`)

### `data` 탭 (GAS가 읽는 주문 목록)

| 열 | 내용 |
|----|------|
| B | 고객명 |
| C | 메뉴명 |
| D | 수량 |
| E | **상호명(브랜드)** — 매장 매칭 기준 |
| G | 예약일자 (P2와 비교) |
| H | 주문번호 |
| I | 배달 예정시간 |
| J | 배달 코드 |
| K | 출력선택 (TRUE여야 출력) |
| L | 인쇄완료 (프로그램이 TRUE로 기록) |
| P2 | **배송일자** — 이 날짜 주문만 내려감 |

### 기타 시트

| 시트 | 용도 |
|---|---|
| `매장목록` | A: 브랜드명 / B: 주방코드 / C: 같은 주방 브랜드(자동) |
| `주방목록` | A: 주방코드 / B: 메모(시설명) |
| `버전관리` | A2 버전 · B2 URL · C2 SHA256 · E2 API 키 · F2 인증모드(GRACE/STRICT) · G2 Slack 웹훅 |
| `log` | 원격 로그 (2000행 초과 시 오래된 500행 자동 삭제) |
| `raw` | 쇼핑몰 원본 (X: 가맹점명, Z: 상호/브랜드) |

---

## 🔔 Slack 장애 알림

- GAS `checkHealthAndAlert` 를 **10분 시간 트리거**로 실행
- 평일(KST)만, **주방 단위 1시간 1회**로 제한, 문제 있을 때만 발송
  - 폴링 무응답 90분 이상
  - 배달 15분 이내인데 미출력 주문 존재
- 웹훅 URL: `버전관리` G2 (Slack 워크플로 변수: `store_name`, `issue_type`, `detail`, `detected_at`)

---

## 🛟 장애 대응 (백업 출력)

매장 PC가 꺼졌거나 고장났을 때 시설 관리실 PC에서:
1. `LunchPop_Backup.exe` 실행 (Release에서 다운로드, 자동 업데이트 없음)
2. 매장 선택 → **미인쇄 주문 가져오기** → 출력 → 인쇄완료 자동 기록
   - 같은 주방 묶음 매장은 두 브랜드 주문이 함께 조회되며 목록에 `[브랜드]` 표시

---

## 🛠 개발 환경

```bash
pip install requests pywin32 pystray Pillow pyserial customtkinter

python lunchpop_master.py     # Windows에서만 실행 가능 (win32print, winreg)

# 로컬 빌드 예시
python -m PyInstaller --onefile --noconsole --name "LunchPop_Master" \
  --icon "assets/logo.ico" \
  --add-data "assets/alarm.wav;." --add-data "assets/logo.ico;." \
  lunchpop_master.py
```

로컬 설정 파일 (`C:\LunchPop\`): `lunchpop_config.json`(매장·프린터·통신속도), `pending_ack.json`(인쇄완료 재전송 큐), `system_debug.log`(로컬 로그)

---

## 🔒 보안

- GAS 공유 API 키 인증 (`버전관리` E2/F2, 현재 과도기 GRACE 모드)
- markDone 요청은 rowIndex 범위 검증 (범위 밖이면 주문번호로 찾아서 기록)
- 업데이트 파일은 SHA256 검증 후 원자적 교체 (실패 시 백업본 자동 복구)
- 영수증 데이터의 제어문자 제거 (ESC/POS 명령 주입 방지)

---

## 📝 버전 히스토리

| 버전 | 주요 변경사항 |
|------|-------------|
| v4.8 | 같은 주방(주방코드) 브랜드 묶음 출력, 영수증 브랜드명을 주문 기준으로 / GAS v2.5, Backup v1.2 |
| v4.7 | COM 프린터 통신 속도(baud rate) 선택 |
| v4.6 | 배달일자가 지난 주문 자동출력 보류, 영수증에 배달일자 표시, 백업 도구 CI 빌드 |
| v4.4~4.5 | KitchenPic 리브랜딩(아이콘·알림음), 백업 출력 도구, Slack 장애 알림, GAS 인증(v2.4), 재출력 시 인쇄완료 누락 수정, 인쇄완료 재전송 큐 |
| v4.3 | 코드 정리, 시작프로그램 중복 등록 수정 |
| v4.2 | Setup 인스톨러 추가, 설치 경로 `C:\LunchPop\` 통일 |
| v4.1 | 인쇄 락 버그 수정, Master 내부 업데이터 제거, Launcher 로그 로테이션 |
| v4.0 | Launcher/Master 분리 아키텍처 |
| v3.x | fetchV2 연동, rowIndex markDone, SHA256 업데이트 검증, 스레드 watchdog |

---

## 👤 개발자

**Jaewoo Heo** — 기획 / 개발 / 운영
