# forentek.co.kr 리뉴얼 시안 (모던 화이트 · 다크 네이비 · 테크 블루)

`(주)포렌텍` 메인 도메인 `forentek.co.kr`을 GitHub Pages(정적 사이트)로 이전할 때 쓸 **브랜드 본진형 리뉴얼 시안**입니다.
실제 `forentek.co.kr` 라이브 사이트와 `forentek-site/` GitHub 저장소는 수정하지 않았습니다.

## 구성 파일

- `index.html` — 단독 미리보기 가능한 완성형 HTML (CSS·JS 인라인, 외부 라이브러리 0)
- `assets/lab-hero.jpg` — 히어로 메인 사진: 30대 초반 한국인 포렌식 엔지니어가 전용 워크스테이션 모니터 가까이에서 스마트폰 정밀 분석을 하는 장면 (1600×900, EXIF 없음, 2026-12-24 교체)
- `assets/lab-wide.jpg` — 기존 보유 포렌식 작업실 전경 사진 (EXIF 없음, forentek-site에서 복사)
- `assets/lab-station.jpg` — 전용 포렌식 워크스테이션: 다기종 분석 도크·모니터·장비 랙 (1600×900, 2026-12-24 신규, `#about`)
- `assets/lab-chip.jpg` — 현미경 조명 아래 스마트폰 메인보드·메모리 칩 정밀 검사 (1600×900, 2026-12-24 신규, `#expertise`)
- `assets/lab-hdd.jpg` — 클린벤치 위 분해된 HDD 플래터와 정밀 드라이버·핀셋 (1600×900, 2026-12-24 신규, `#procedure`)
- `assets/lab-intake.jpg` — 접수·상담·봉인 보관 환경 (1600×900, 2026-12-24 신규, `#location`)
- `assets/forms/` — 원본 `forentek.co.kr/06/file/`에서 받은 서식 6종(복구 의뢰서·위임장, 휴대폰 개인명의 2 · 법인명의 2 · HDD 1 · USB 1). `서식 다운로드`(`#forms`) 섹션에서 바로 내려받음

### 서식 파일 6종 (`assets/forms/`)

| 파일 | 구분 | 형식 | 용량 | MD5 |
|---|---|---|---|---|
| `S1_01_01.doc` | 휴대폰(개인명의용) 복구 의뢰서 | DOC | 72.5 KB (74,240 B) | `31003a6fd1595a30a8b26d32855f218f` |
| `S1_01_02.docx` | 휴대폰(개인명의용) 위임장 | DOCX | 20.2 KB (20,704 B) | `4b80fb6377cad0b5bf65183be0bdd63e` |
| `S1_02_01.doc` | 휴대폰(법인명의용) 복구 의뢰서 | DOC | 57.5 KB (58,880 B) | `1b3c0ae360bba793edc1ca349907b72d` |
| `S1_02_02.docx` | 휴대폰(법인명의용) 위임장 | DOCX | 20.3 KB (20,784 B) | `e80acafc5805913223311f989d75eefe` |
| `S1_03_01.docx` | HDD 복구 의뢰서 | DOCX | 28.1 KB (28,815 B) | `fde273935c88dcca4c4e76f30cc6a596` |
| `S1_03_02.docx` | USB 복구 의뢰서 | DOCX | 26.5 KB (27,166 B) | `a6c669dfd148401e460c37430aeddfda` |

## 디자인 시스템

| 역할 | Light | Dark |
|---|---|---|
| 배경 / 섹션 | `#FFFFFF` / `#F5F7FA` | `#060D1A` / `#0A1426` |
| 카드 표면 | `#FFFFFF` | `#0C1A31` |
| 헤어라인 보더 | `#E2E8F0` | `#1D2D49` |
| 헤딩 / 본문 / 뮤트 | `#0B1A33` / `#475569` / `#64748B` | `#F1F5FB` / `#A8B8CE` / `#8296B2` |
| 다크 네이비 패널 | `#0B1A33` | `#0E1F3B` |
| 테크 블루 포인트 | `#2563EB` | `#60A5FA` |

- 모서리 곡률 12~16px, 1px 헤어라인 보더, 얇은 그림자, 넓은 여백(섹션 92px / 모바일 52px)
- 제목 자간 -0.04em, 숫자 지표는 `tabular-nums` 대형 타이포 + 카운트업
- 히어로: 도트 그리드 패턴 + 은은한 블루 글로우, 핵심 CTA 2개(전화 상담 · 카카오톡 상담), 지표 바 4칸
- 헤더: `backdrop-filter: blur(12px)` 반투명 고정 헤더, PC 드롭다운 / 모바일 아코디언 드로어

### 2026-12-23 시각 폴리시 v2 (`Visual polish v2` 블록)

- 타이포: 본문 자간·행간과 제목 `text-wrap: balance`, 히어로 강조구 그라데이션 텍스트, 숫자·배지 `tabular-nums` 정돈
- 리듬: 섹션 104px(모바일 56px), 섹션 소프트 배경에 은은한 블루 라디얼 글로우, 히어로·지표 바 여백 조정
- 표면: 카드 헤어라인 보더 + 얇은 그림자 + 상단 강조 라인(지표·스텝), 호버 시 블루 글로우·리프트
- 컬러·인터랙션: 테크블루 그라데이션 버튼, 다크 모드 기본 버튼은 밝은 블루+짙은 텍스트로 대비 개선, `:focus-visible` 링, 헤더 블러 18px 스타튜레이트
- 서식 섹션(`#forms`): 카드 상단 옅은 블루 그라데이션·DOC/DOCX 배지·용량 `tabular-nums`·다운로드 버튼 호버 리프트
- 신규 스크린샷: `downloads/cokr-renewal-pc-v2.png`, `cokr-renewal-pc-dark-v2.png`, `cokr-renewal-mobile-v2.png`, `cokr-renewal-forms-pc.png`, `cokr-renewal-forms-mobile.png`

### 2026-12-24 장비 사진 4장 · 히어로 교체 · 정렬 · 아카이브 접기 (`Visual polish v3` 블록)

- **히어로 사진 교체**: `assets/lab-hero.jpg`를 30대 초반 한국인 엔지니어가 모니터 가까이에서 스마트폰·분석 화면을 보는 구도로 새로 제작(1600×900, EXIF 0, q90). 히어로 `object-position: 40% 50%`로 크롭 조정, `Forensic Lab · Incheon` 배지가 얼굴을 가리지 않음. 모바일(≤680px)에서는 배지를 좌상단으로 옮김.
- **정밀 장비 사진 4장 (`.equip-band`)**: 라운드 18px + 1px 헤어라인 보더 + 배지/태그 + 호버 시 미묘한 이미지 줌. 4개 섹션에 분산 배치.
  - `#about` — `lab-station.jpg` (전용 포렌식 워크스테이션)
  - `#expertise` — `lab-chip.jpg` (현미경 아래 메인보드·메모리 칩 정밀 검사, 이미지 우측 배치)
  - `#procedure` — `lab-hdd.jpg` (클린벤치 HDD 플래터 정밀 분해, 절차 스텝 바로 아래)
  - `#location` — `lab-intake.jpg` (접수·상담과 봉인 보관 환경, 이미지 우측 배치)
- **2단·3열 그리드 정렬 보정**
  - 증상별 빠른 진단: `.triage` `align-items: stretch`, 탭 컬럼 `flex column` + 각 탭 `flex: 1` → 좌우 상·하단 라인 정확히 일치(106px×5). 모바일 1단에서는 자연스러운 2열 그리드 유지.
  - 구비서류 `#docs` ↔ 증거 제출 안내 `#forensic`: `align-items: stretch`, 양쪽 `height:100%; flex column`, 다크 카드의 `.f-note` `margin-top:auto` → 하단 라인 일치.
  - 함께 보정: 절차 스텝 4장(배지 하단 정렬), 복구 기간·비용 패널(`.cost-note` 하단 고정), 증상 상세 `.tpanel`, 안내 항목 `.guide-list`.
- **사례 아카이브 접기/펼치기**: 기본은 접힘(`#archiveCollapse` 높이 0, `visibility:hidden`)이며 툴바 아래 `사례 18건 펼쳐보기` 버튼만 노출. 클릭 시 `grid-template-rows 0fr→1fr`로 자연스럽게 펼쳐지고 문구가 `사례 목록 접기`로 바뀜. 접힌 상태에서 검색어 입력 또는 `전체` 외 카테고리 필터 클릭 시 자동으로 펼쳐짐. 버튼 숫자는 현재 필터 결과 건수와 연동(`사례 N건 펼쳐보기`).
- **신규 스크린샷**: `downloads/cokr-renewal-v3-pc-hero.png`, `cokr-renewal-v3-pc-equipment.png`, `cokr-renewal-v3-pc-dark.png`, `cokr-renewal-v3-pc-full-top.png`, `cokr-renewal-v3-mobile.png`, `cokr-renewal-v3-pc-diag.png`, `cokr-renewal-v3-pc-docs.png`, `cokr-renewal-v3-pc-archive-collapsed.png`, `cokr-renewal-v3-pc-archive-open.png`, `cokr-renewal-v3-mobile-archive-collapsed.png`

## 인터랙티브 기능 (바닐라 JS, 오프라인 동작)

1. **증상별 빠른 진단 (Triage)** — 카톡·문자 / 통화녹음 / 사진·영상 / 블랙박스 / USB·외장하드 선택 시 1차 확인 예상(1~3시간), 전체 기간(최대 2주), 준비물 체크리스트, 긴급 주의사항, CTA 라벨(‘카톡으로 ○○ 상담’ / ‘전화로 ○○ 상담’) 변경. 상담 내용 복사 버튼 포함. 비용표 없음, 증거감정서는 먼저 권하지 않음.
2. **사례 아카이브 실시간 검색 + 카테고리 필터 + 상세 모달** — 18건, 기본 접힘 상태에서 `사례 18건 펼쳐보기` 버튼으로 펼치고 접기(검색·필터 시 자동 펼침), 키워드 검색(제목·요약·키워드), 탭 필터 + 건수, 결과 없음 상태와 초기화 버튼, 카드 클릭/Enter로 읽기 전용 상세 모달(ESC·배경 클릭·닫기 버튼).
3. **라이트 / 다크 모드 토글** — 헤더 아이콘 토글, `localStorage('forentek-cokr-theme')` 기억, 기본값 라이트.
4. **스크롤 진행 바 + IntersectionObserver 리빌 + 숫자 카운트업** — `prefers-reduced-motion`이면 애니메이션 없이 최종값 즉시 표시.
5. **전화번호 원클릭 복사 + 토스트** — `070-7768-0089` / `010-3089-2789` (헤더·히어로·오시는 길), 클립보드 API + `execCommand` 폴백.

## 원본 forentek.co.kr 전체 메뉴 → 시안 매핑

원본 `https://forentek.co.kr/`의 `gnb` 마크업에서 확인한 대메뉴 6개·하위 메뉴 28개를 빠짐없이 반영했습니다(PC 드롭다운·모바일 드로어 동일 구조).

| 대메뉴 | 원본 하위 메뉴 (원본 경로) | 시안 링크 |
|---|---|---|
| 회사소개 `/01/com01.php` | 인사말 `/01/com01.php` | `#about` |
| | 조직도 및 사업분야 `/01/com02.php` | `#expertise` |
| | 오시는길 `/01/com03.php` | `#location` |
| 휴대폰복구 `/02/phone01.php` | 휴대폰복구란? `/02/phone01.php` | `#expertise` |
| | 데이터손실 후 주의사항 `/02/phone02.php` | `#guide` |
| | 휴대폰 복구사례 `/02/phone03.php` | `#archive` |
| | 의뢰방법 `/02/phone04.php` | `#procedure` |
| | 복구비용 `/02/phone05.php` | `#cost` |
| 복구서비스 `/03/restore01.php` | 카카오톡 복구 `/03/restore01.php` | `https://forentek.kr/kakao-recovery.html` ↗ |
| | 전화번호부 복구 `/03/restore02.php` | `#archive` |
| | 문자메시지 복구 `/03/restore03.php` | `https://forentek.kr/sms-recovery.html` ↗ |
| | 멀티미디어메세지 복구 `/03/restore04.php` | `https://forentek.kr/sms-recovery.html` ↗ |
| | 사진 복구 `/03/restore05.php` | `https://forentek.kr/photo-recovery.html` ↗ |
| | 동영상 복구 `/03/restore06.php` | `https://forentek.kr/photo-recovery.html` ↗ |
| | 음성 복구 `/03/restore07.php` | `https://forentek.kr/call-recording-recovery.html` ↗ |
| | 통화내역, 메모장 복구 `/03/restore08.php` | `https://forentek.kr/call-recording-recovery.html` ↗ |
| 증거감정(휴대폰) `/04/dist01.php` | 휴대폰 감정이란? `/04/dist01.php` | `#forensic` |
| | 감정서가 필요한 이유 `/04/dist02.php` | `#forensic` |
| | 증거감정 사례 `/04/dist03.php` | `#archive` |
| | 감정서 예시 및 보고서 `/04/dist04.php` | `#forensic` *(이전 준비 중 배지)* |
| | 신청방법 및 구비서류 `/04/dist05.php` | `#docs` |
| HDD, USB복구 `/05/hdd01.php` | 데이터 손실 유형 및 주의사항 `/05/hdd01.php` | `#guide` |
| | 복구 의뢰 방법 `/05/hdd02.php` | `#procedure` |
| | 복구 기간 및 비용 `/05/hdd03.php` | `#cost` |
| 고객센터 `/bbs/board.php?bo_table=commu01` | 고객상담실 `/bbs/board.php?bo_table=commu01` | `#archive` *(읽기 전용 아카이브 예정 배지)* |
| | 자주 묻는 질문 `/bbs/faq.php` | `#faq` |
| | 공지사항 `/bbs/board.php?bo_table=commu03` | `#notices` *(읽기 전용 아카이브 예정 배지)* |
| | 서식 다운로드 `/06/down01.php` | `#forms` *(서식 6종 다운로드 섹션)* |
| (상단) HOME `/` · CONTACT US `/01/com03.php` | — | `#top` · `#location` |

## 원본 forentek.co.kr에서 확인한 사실

- 상호 `(주)포렌텍` · 대표 `조병규` · 사업자등록번호 `107-88-06128` · 통신판매업신고 `제2015-인천남구-0113호`
- 주소 `[22221] 인천광역시 미추홀구 소성로 185번길 15 호은빌딩 4층 401호 (학익동)` · TEL `070-7768-0089` · FAX `032-207-0269` · E-MAIL `support@forentek.co.kr`
- 영업시간(포렌텍 토픽 기준): 평일 09:00–18:30 · 토요일 10:00–14:00 · 일·공휴일 휴무
- 지원 모델: 홈페이지 안내 `1,600+ 모델`(국내 1,000 · 해외 600) — 원본 일부 문구의 `1,300여`는 쓰지 않음
- FAQ 원문: 침수·파손 `대략 85% 이상`, 타 업체 불가 재점검, 초기화 시 가능성 희박, 포맷 HDD 복구 가능(Low level Format 제외), 경찰·법원 제출 시 보고서 제공
- 공지사항 6건 원본 제목·날짜, 고객상담실 공개 제목, 복구서비스 8개 항목을 아카이브에 반영
- `032-207-0268`(중복 지도 번호)과 옛 요금표(2015년 기준)는 시안에 넣지 않음
