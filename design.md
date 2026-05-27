# CGN 디자인 시스템

Figma 파일 `plkqLhXZalReZpmvPAdQRQ` 기준으로 추출한 디자인 시스템입니다.

---

## 색상 (Colors)

### Primary (브랜드 오렌지)

| 토큰 | Hex |
|---|---|
| color/primary/50 | `#FEFAF6` |
| color/primary/100 | `#F9E8D8` |
| color/primary/200 | `#FFC8A0` |
| color/primary/300 | `#FFB178` |
| color/primary/400 | `#FF8933` |
| color/primary/500 | `#FF6B00` ← 브랜드 메인 |
| color/primary/600 | `#CC5600` |
| color/primary/700 | `#994000` |
| color/primary/800 | `#662B00` |
| color/primary/900 | `#331500` |

> CGN_Orange (named style): `#FF6E00`

### Grey

| 토큰 | Hex |
|---|---|
| color/grey/50 | `#F8F8F8` |
| color/grey/100 | `#EBEBE9` |
| color/grey/200 | `#D8D8D5` |
| color/grey/300 | `#BFBFBA` |
| color/grey/400 | `#8B8B87` |
| color/grey/500 | `#6E6E69` |
| color/grey/600 | `#585854` |
| color/grey/700 | `#42423F` |
| color/grey/800 | `#2C2C2A` |
| color/grey/900 | `#1D1D1B` |

### Secondary

| 토큰 | Hex | 용도 |
|---|---|---|
| color/secondary/blue | `#1B3F80` | 이벤트 뱃지 |
| color/secondary/brown | `#614F45` | 캠페인 뱃지 |
| color/secondary/brown_bg | `#CBC3BB` | 배경 |
| color/secondary/brown_bg 2 | `#EFEDEB` | 배경 |
| color/secondary/error | `#FF0000` | 에러 상태 |
| color/secondary/pink | `#FF91A2` | 포인트 색상 |
| color/secondary/success | `#20D698` | 성공 상태 |
| color/white/solid | `#FFFFFF` | 흰색 |

### 시스템 색상 요약

| 용도 | Hex |
|---|---|
| 기본 텍스트 | `#1D1D1B` (grey/900) |
| 보조 텍스트 | `#8B8B87` (grey/400), `#6E6E69` (grey/500) |
| 기본 배경 | `#FFFFFF` |
| 연한 배경 | `#F8F8F8` (grey/50) |
| Cover 배경 | `#FFDFC8` |
| Divider | `#D8D8D8` |

---

## 타이포그래피 (Typography)

### 폰트 패밀리

- **Pretendard** — 주 폰트 (본문, 헤드라인 전체)
- **Inter** — 디자인 시스템 내부 문서용
- **Roboto** — 일부 스타일 시트 내 개별 사용

### Pretendard Bold (Weight 700)

| 스타일 | Size | Line Height | Letter Spacing |
|---|---|---|---|
| bold 78 | 78px | 1.231em | -2% |
| bold 60 | 60px | 1.2em | -2% |
| bold 48 | 48px | 1.25em | -2% |
| bold 40 | 40px | 1.3em | -1% |
| bold 32 | 32px | 1.25em | -2% |
| bold 24 | 24px | 1.333em | -2% |
| bold 18 | 18px | 1.556em | -1% |
| bold 16 | 16px | 1.5em | -1% |
| bold 14 | 14px | 1.714em | -2% |
| bold 12 | 12px | 1.333em | -1% |
| bold 10 | 10px | 1.6em | -1% |

### Pretendard Regular (Weight 400)

| 스타일 | Size | Line Height | Letter Spacing |
|---|---|---|---|
| regular 78 | 78px | 0.769em | -2% |
| regular 60 | 60px | 1.2em | -1% |
| regular 48 | 48px | 1.25em | -2% |
| regular 32 | 32px | 1.4375em | -2% |
| regular 24 | 24px | 1.333em | -1% |
| regular 18 | 18px | 1.556em | -2% |
| regular 16 | 16px | 1.5em | -2% |
| regular 14 | 14px | 1.714em | -1% |
| regular 12 | 12px | 1.333em | -1% |
| regular 10 | 10px | 1.6em | -1% |

### Pretendard Medium (Weight 500)

| 스타일 | Size | Line Height | Letter Spacing |
|---|---|---|---|
| medium 24 | 24px | 1.667em | -2% |

---

## 컴포넌트 (Components)

### 헤더 / 푸터

| 컴포넌트 | 설명 |
|---|---|
| `cgn/logo` | CGN 로고 (orange / white 두 변형) |
| `GNB` | 전체 글로벌 내비게이션 바 (PC / 모바일) |
| `1depth` | GNB 1단계 메뉴 |
| `2depth` | GNB 2단계 하위 메뉴 |
| `Footer` | 사이트 푸터 |
| `m_전체메뉴` | 모바일 전체 메뉴 |
| `Navigation bar` | 모바일 하단 내비게이션 바 |

### 버튼

| 컴포넌트 | 변형 |
|---|---|
| `btn` (PC) | type: primary / secondary / Text_btn |
| `m_btn` (모바일) | size: small / middle / large |
| | state: default / hover / disabled |
| | style: filled / outline / cgn_filled / round_filled / round_filled_white / text / icon |

### 탭 / 페이징

| 컴포넌트 | 설명 |
|---|---|
| `tab` | 탭 컴포넌트 |
| `paging_btn` | 페이징 이전/다음 버튼 (small / large) |
| `num` | 페이지 번호 (default / selected) |
| `popup_paging` | 팝업 내 페이징 |
| `scroll` | 스크롤 컴포넌트 |

### 뱃지

| 컴포넌트 | 변형 |
|---|---|
| `뱃지` | CGN, 이벤트, 진행중, 종료, 캠페인, 보도자료, 공지, 후원, 후원영상, 선교사기도, 선교자, 해외지사, 기타 |
| | type: pc / m, size: small / large |

### 폼 요소

| 컴포넌트 | 설명 |
|---|---|
| `inputbox` / `m_inputbox` | 텍스트 입력 필드 |
| `textfiled` / `m_textfiled` | 멀티라인 텍스트 필드 |
| `dropdown` / `m_dropdown` | 드롭다운 선택 |
| `checkbox` | 체크박스 |
| `금액` | 금액 입력 컴포넌트 |

### 카드 / 리스트

| 컴포넌트 | 설명 |
|---|---|
| `list_thumb` / `m_list_thumb` | 리스트 썸네일 카드 |
| `event_thumb` / `m_event_list` | 이벤트 카드 |
| `선교스토리` | 선교 스토리 카드 |
| `홈_후원스토리` | 후원 스토리 카드 |
| `뉴스_list` | 뉴스 리스트 아이템 |
| `공지list` | 공지사항 리스트 |

### 게시판

| 컴포넌트 | 설명 |
|---|---|
| `게시판_상세` | 게시글 상세 |
| `게시판_게시글타입` / `m_게시판_게시글타입` | 게시글 타입 (공지 / QnA) |
| `게시판 type` | 게시판 유형 선택 |
| `m_list` | 모바일 리스트 |

### 팝업 / 메시지

| 컴포넌트 | 설명 |
|---|---|
| `popup` | 팝업 모달 |
| `message` | 오류 / 점검 중 메시지 |
| `close_btn` | 닫기 버튼 |
| `pin` | 핀 (default / activate) |

### 아이콘

| 컴포넌트 | 크기 | 포함 아이콘 |
|---|---|---|
| `icon 16` | 16px | check, download |
| `icon 24` | 24px | search, close, mail, tell, chevron up/down/left/right, circle_close 등 |
| `icon 32` | 32px | 전체메뉴, close, arrow_right, chevron up/down/left/right |
| `icon_100` | 100px | 용기, 선교, 창의, 오류 (일러스트 아이콘) |

---

## 간격 및 레이아웃 (Spacing & Layout)

### 컨테이너 폭

| 대상 | 폭 |
|---|---|
| PC 최대 | `1920px` |
| PC 콘텐츠 | `1560px` / `1312px` |
| 모바일 | `393px` (iPhone 기준) |

### 주요 패딩

| 영역 | 패딩 |
|---|---|
| 푸터 (PC) | `70px 180px` |
| GNB 상단 | `12px 180px` |
| GNB 하단 | `24px 180px 16px` |
| 카드 내부 | `24px 24px 32px` / `16px 16px 40px` |
| 버튼 (large) | `12px 24px` |
| 드롭다운 Select | `12px 12px 12px 16px` |

### 주요 Gap

| 영역 | Gap |
|---|---|
| 섹션 간 | `48px` |
| GNB 메뉴 간 | `60px` |
| 카드 목록 간 | `24px` |
| 푸터 메뉴 간 | `40px` |
| 뱃지 / 인라인 | `8px`, `4px` |

### Border Radius

| 값 | 적용 대상 |
|---|---|
| `4px` | 버튼, 드롭다운, 뱃지, 입력 필드 |
| `8px` | 카드 이미지 영역, 색상 칩 |
| `12px` | 팝업, 일부 카드 |
| `16px` | 이벤트 / 리스트 카드 전체 |
| `24px` | 큰 팝업 |
| `50px` | 둥근 버튼 (round 계열) |
| `100px` | 태그형 버튼 |

---

## 이펙트 / 그림자 (Effects & Shadows)

| 이름 | 값 |
|---|---|
| list_shadow | `0px 20px 40px 0px rgba(0,0,0,0.05)` |
| m_list | `0px 8px 24px 0px rgba(0,0,0,0.05)` |
| s_shadow | `0px 8px 16px 0px rgba(0,0,0,0.05)` |
| 팝업 shadow | `0px 0px 10px 0px rgba(0,0,0,0.25)` |
| 큰 팝업 shadow | `0px 26px 50px 0px rgba(0,0,0,0.3)` |
| 오렌지 글로우 | `0px 7.73px 7.73px 0px rgba(255,107,0,0.4)` |
| color chip shadow | `0px 4px 6px -2px rgba(16,24,40,0.03), 0px 12px 16px -4px rgba(16,24,40,0.08)` |
| Gradient overlay | `linear-gradient(180deg, rgba(22,22,22,0) 24%, rgba(22,22,22,0.8) 100%)` |
