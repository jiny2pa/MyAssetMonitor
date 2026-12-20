# MyWealth-app 전체 요구사양 및 시스템 명세서

* **문서 버전:** v2.51
* **최종 업데이트:** 2026-12-20
* **대상 시스템:** 가계 총자산 & 퇴직연금(IRP) 종합 재무설계 웹 플랫폼 (`MyWealth-app` / `MyInvestment-app`)
* **최우선 절대 규칙 (Spec-First Confirmation Rule):** 어떤 기능 추가·수정·문서 갱신 요청이든 **바로 프로그램 코드나 산출물 파일을 생성하지 않고, 반드시 먼저 요구사항과 설계 방향을 정리해 사용자 확인을 받은 뒤 작업을 시작**한다.

---

## 1. 공통 협업 및 버전·배포 원칙 (모든 앱 공통)

1. **구현 전 사전 이해 브리핑 (Spec-First Confirmation Rule)**
   * 기능 추가·수정 요청 시 바로 코딩하지 않고, 이해한 의도와 설계 방향을 먼저 설명해 사용자 확인을 받은 뒤 구현을 진행한다.
2. **배포당 +0.01 버전 업 규칙 (Incremental Versioning Rule)**
   * 소스를 한 번 수정·배포할 때마다 앱 화면 헤더·푸터 배지와 `.md` 문서 버전을 **`0.01` 단위**로 올려 최신 반영 여부를 즉시 구분한다.
3. **소스 배포 시 `.md` 동시 개정 (Docs-as-Code Rule)**
   * 코드·데이터 스키마·UI 구조가 바뀔 때마다 `.md` 명세서와 변경 이력(Changelog)을 **반드시 함께 갱신하여 세트로 동시 배포**한다.
4. **개별 파일 배포 및 명명 규칙 (Individual File First & Naming Rule)**
   * 기본 배포 형태는 **ZIP이 아닌 개별 파일**로 제공한다.
   * 진입점과 데이터 파일은 기존 고정 파일명(`index.html`, `my_irp_data_update_202612.json`)을 유지하고, 요구사양 명세서만 버전 일치 이름(`MyAssetMonitor-app_v2.51.md`)으로 관리한다.
   * 폴더 단위로 묶을 필요가 있을 때만 `MyAssetMonitor-app_v2.51/` 폴더명을 사용한다.
5. **단일 원본 마스터 & 무데이터(Zero-Data) 클라이언트 보안 원칙**
   * 가계 전체 재무상태표의 마스터 원본은 Google Drive(`My Asset/재무설계_2026.xlsx`)로 삼는다.
   * 배포되는 단일 웹 파일(`index.html`) 내부에는 개인 자산·배당·보유종목 데이터를 일절 하드코딩하지 않으며, PIN 인증 통과 후 Google Apps Script(`Code.gs`)를 통해 Google Drive(`app_data/my_irp_data.json`)에서 실시간 로드한다.

---

## 2. 모듈형 아키텍처 분리 원칙 및 데이터 동기화

1. **진입점 경량화 (`index.html` / `App.js`)**
   * 화면 레이아웃, 탭 네비게이션, 차트·리밸런싱·연금 계산 핵심 제어 로직만 유지한다.
2. **역할 기반 데이터 관리**
   * 배당금·평가액 업데이트는 `my_irp_data_update_202612.json`을 통해 앱의 `[데이터 붙여넣기]`로 반영하고 Google Drive 원본(`my_irp_data.json`)과 동기화한다.
3. **프론트엔드 ↔ 백엔드 경계 명시**
   * 현재는 프론트엔드(`index.html`, Cloudflare Pages) + Google Apps Script(`Code.gs`) 중계 API 구조이며, 추후 필요 시 Cloudflare Pages Functions(`functions/`)로 확장한다.

---

## 3. 화면 구성 및 기능 요구사양 (7대 핵심 탭)

* **Tab 1. 총자산 & 순자산 (`total`):** 가계 총자산, 실물자산, 금융자산, 총 부채, 최종 순자산 및 세부 내역.
* **Tab 2. 퇴직연금(IRP) 투자 대시보드 (`dashboard`):** 총 자산 평가액, 실질 총손익, 누적 배당금, MTS 단순손익, 위험자산 70% 규제 게이지 및 도넛 차트.
* **Tab 3. 보유종목 & 배당 장부 (`holdings`):** 보유종목 상세 그리드(현재 보유평가액 대비 배당률 병기) 및 배당 장부·월별 인컴 추이.
* **Tab 4. 월별 배당 & 배당률 (`dividend`):** 연도·정렬 기반 월별 배당 매트릭스 및 배당률 순위.
* **Tab 5. ETF 추천 (`recommend`):** IRP 적격 ETF 25선 수익률·분배율 정렬 및 필터링.
* **Tab 6. 스마트 리밸런싱 (`rebalance`):** 4대 시장 국면 전략 프리셋, 한 줄 조정 사유, 주문 메모 복사.
* **Tab 7. 2027 연금인출 절세 시뮬레이터 (`pension`):** 10년 연차 채우기 로드맵 및 20개년 인출 스케줄.

---

## 4. 배포 이력 (Changelog)

* **v2.51 (2026-12-20)**
  * 기본 배포 방식을 ZIP이 아닌 **개별 파일**로 전환하고, 기존 고정 파일명(`index.html`, `my_irp_data_update_202612.json`) 유지 원칙을 명세서에 반영.
  * GitHub 대상 저장소를 `https://github.com/jiny2pa/MyAssetMonitor.git` (`main`)으로 명시.
  * 2026년 12월 17일 배당 입금 4건(합계 120,912원)을 반영해 12월 누계 15건(1,220,240원) 기준 업데이트.
* **v2.50 (2026-12-19)**
  * 배포 폴더·ZIP·요구사양 파일명 통일 규칙(`MyAssetMonitor-app_v버전`) 정리.
* **v2.49 (2026-12-04)**
  * 요구사항 선확인 절대 원칙 명문화 및 12월 1~2일 배당 11건(1,099,328원)·IRP 21종 평가액(203,662,821원) 업데이트 패키지 반영.

---

## 5. GitHub 저장소 업로드 가이드

* **대상 저장소:** `https://github.com/jiny2pa/MyAssetMonitor.git`
* **기본 브랜치:** `main`

```powershell
git add .
git commit -m "v2.51 update: docs naming rule and Dec 17 dividends"
git push origin main
```