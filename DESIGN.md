---
name: 곽성은 포트폴리오 Hub
description: 기획서 한 장에서 서비스 운영까지 — 게임 기획자 & PM 포트폴리오
colors:
  ground: "#f1f1f1"
  ink: "#151517"
  card: "#ffffff"
  mute: "rgba(19,21,23,.64)"
  purple-deep: "#451558"
  purple-mid: "#74328e"
  purple-pastel: "#fcf5ff"
  blue-deep: "#134661"
  blue-mid: "#1f6f99"
  blue-pastel: "#e3f6ff"
  green-deep: "#173f00"
  green-mid: "#284415"
  green-pastel: "#e9f6e6"
  red-deep: "#5c080d"
  red-mid: "#8c1d24"
  red-pastel: "#ffe5e7"
  orange-deep: "#5c1a00"
  orange-mid: "#8a3a14"
  orange-pastel: "#fff2ed"
  magenta-deep: "#520040"
  magenta-mid: "#7d1866"
  magenta-pastel: "#ffecf8"
  violet-deep: "#26005a"
  violet-mid: "#3d1c8a"
  violet-pastel: "#f0ecff"
  brown-deep: "#5e3d0d"
  brown-mid: "#83591d"
  brown-pastel: "#fff6e4"
typography:
  display:
    fontFamily: "Google Sans Flex, Inter Tight, Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "clamp(48px, 8vw, 112px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.04em"
  accent:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(52px, 7vw, 92px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Google Sans Flex, Inter Tight, Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "clamp(22px, 2.4vw, 28px)"
    fontWeight: 700
    lineHeight: 1.75
  title:
    fontFamily: "Google Sans Flex, Inter Tight, Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "clamp(28px, 3.4vw, 42px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.75
  body-small:
    fontFamily: "Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.75
  label:
    fontFamily: "Google Sans Flex, Inter Tight, Pretendard Variable, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    lineHeight: 1.75
    letterSpacing: "0.06em"
rounded:
  tile: "15px"
  media: "22px"
  entry: "26px"
  card: "28px"
  viewer: "32px"
  chapter: "36px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "28px"
  frame: "14px"
  section: "104px"
  content-max: "1200px"
components:
  button:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-small}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.card}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-tone:
    backgroundColor: "{colors.purple-deep}"
    textColor: "{colors.card}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-tone-hover:
    backgroundColor: "{colors.purple-mid}"
  tag:
    backgroundColor: "{colors.purple-pastel}"
    textColor: "{colors.purple-deep}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "3px 12px"
  card-work:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.chapter}"
    padding: "{spacing.frame}"
  card-chapter:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.chapter}"
  card-entry:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.entry}"
    padding: "14px 14px 20px"
  card-folio:
    backgroundColor: "{colors.purple-pastel}"
    textColor: "{colors.purple-deep}"
    rounded: "{rounded.card}"
    padding: "22px"
  card-folio-selected:
    backgroundColor: "{colors.purple-deep}"
    textColor: "{colors.card}"
  viewer:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.viewer}"
    padding: "{spacing.frame}"
  nav:
    backgroundColor: "{colors.ground}"
    height: "60px"
---

# Design System: 곽성은 포트폴리오 Hub

## Overview

**Creative North Star: "The Duotone Playbook"**

잡지 인터뷰 카드를 한 장씩 넘겨 보는 플레이북이다. 레퍼런스는 Luma의 The Art of Hosting가 보여주는 에디토리얼 톤과, Return of the Obra Dinn의 1비트 디더링 질감이다. 연한 회색 바탕(#f1f1f1) 위에 흰색 둥근 카드가 쌓여 있다가 스크롤하면 제자리로 펼쳐진다. 카드마다 고유한 딥 톤과 파스텔 한 쌍을 가져서, 프로젝트가 곧 색으로 구분된다.

질감은 세 겹이다. 가장 아래에 움직이는 필름 그레인 캔버스(`#grain`, z-index 0, 불투명도 .07)가 깔리고, 그 위에 지금 보고 있는 섹션의 색(`--tint`)을 따라 바뀌는 3px 점 디더 필드가 화면 아래쪽에서 올라온다. 스크린샷은 원본 명도를 카드의 딥–파스텔 두 색으로 매핑한 단색 WebP(`img/*-d.webp`, 디더·노이즈 없음)로 보여 주고, hover하거나 뷰어의 "원본 색으로 보기"를 누르면 원본 색 이미지가 드러난다. 질감은 늘 글자 뒤에 있고 글자 위로 올라오지 않는다.

서체는 세 목소리다. Google Sans Flex가 제목과 라벨을, Instrument Serif 이탤릭이 강조 단어와 섹션 라벨을, Pretendard Variable이 한국어 본문을 맡는다. 모서리는 크게 둥글고(카드 26–36px) 버튼과 태그는 알약(999px)이다.

**Key Characteristics:**
- #f1f1f1 바탕, #151517 잉크, 흰 카드. 색은 카드별 톤 한 쌍에서만 나온다
- 8개 톤 클래스(`.t-purple` 등)가 `--c`(딥) / `--c2`(미드) / `--p`(파스텔)를 공급
- 큰 Instrument Serif 이탤릭 단어 + Google Sans Flex 제목의 섹션 헤드
- 필름 그레인 + 섹션 색을 따라가는 3px 디더 필드 + 단색(듀오톤 그라데이션) 스크린샷
- 카드 더미가 스크롤로 펼쳐지는 deck 모션, 항목마다 작은 gizmo 일러스트

## Colors

무채색 바탕에 흰 카드를 올리고, 색은 카드 단위로 딥 톤과 파스텔 쌍으로만 들어온다.

### Neutral
- **Ground** (`ground`, #f1f1f1): 페이지 바탕. sticky 내비 배경은 82% 불투명 + 10px blur.
- **Ink** (`ink`, #151517): 본문·제목 글자, 잉크 버튼, 토스트 배경, 포커스 링, 텍스트 선택 배경.
- **Mute** (`mute`, rgba(19,21,23,.64)): 보조 설명, 내비 기본 링크, 문서 설명.
- **Card** (`card`, #ffffff): 카드·뷰어·버튼 바탕.

### Tones (카드별 듀오톤)
각 톤은 딥(`--c`), 미드(`--c2`), 파스텔(`--p`) 세 값이다. 프론트매터 키는 `{톤}-deep`, `{톤}-mid`, `{톤}-pastel`.
- **Purple** (#451558 / #74328e / #fcf5ff): 히어로 뷰어, Highlight 1장, 기본 섹션 틴트.
- **Blue** (#134661 / #1f6f99 / #e3f6ff): 문서 허브, Highlight 2장.
- **Green** (#173f00 / #284415 / #e9f6e6), **Red** (#5c080d / #8c1d24 / #ffe5e7), **Orange** (#5c1a00 / #8a3a14 / #fff2ed), **Magenta** (#520040 / #7d1866 / #ffecf8), **Violet** (#26005a / #3d1c8a / #f0ecff), **Brown** (#5e3d0d / #83591d / #fff6e4): 개인 작업과 문서 폴리오에 한 장씩 배정.
- 딥은 글자·채움·디더 점에, 미드는 라벨·번호·hover 채움에, 파스텔은 카드 헤더·이미지 바탕·태그 바탕에 쓴다.
- 섹션 틴트(`--tint`)는 `data-tint`의 RGB 값이다: 보라 116,50,142 / 파랑 31,111,153 / 갈색 138,58,20 / 마젠타 125,24,102.

### Named Rules
**The Card Owns the Colour Rule.** 색은 카드가 하나의 톤 클래스를 골라 가져온다. 한 카드 안에서는 그 톤의 딥·미드·파스텔만 쓰고, 다른 톤을 섞지 않는다.

**The Ink-on-Pastel Rule.** 파스텔 바탕 위 글자는 같은 톤의 딥(`--c`)이다. 미드(`--c2`)는 13px 이상 굵은 라벨과 큰 번호에만 쓴다. 보조 설명은 Mute.

## Typography

**Display Font:** Google Sans Flex (with Inter Tight, Pretendard Variable, Noto Sans KR, system-ui, sans-serif)
**Accent Font:** Instrument Serif, 이탤릭 (with Georgia, serif)
**Body Font:** Pretendard Variable (with Pretendard, Noto Sans KR, system-ui, sans-serif)

**Character:** 라틴 제목은 기하학적인 Google Sans Flex, 그 사이에 손으로 쓴 듯한 세리프 이탤릭 단어("Portfolio", "01", 이메일 주소)가 끼어드는 잡지식 조합이다. 한국어 본문은 Pretendard가 맡아 라틴 서체와 같은 결로 이어진다. 폰트는 Google Fonts와 jsdelivr에서 불러오며 실패하면 system-ui로 대체된다.

한국어 조판: `body`에 `word-break: keep-all`, `overflow-wrap: break-word`를 걸어 어절 중간에서 끊지 않는다. 본문 행간은 1.75다.

### Hierarchy
- **Display** (700, clamp 48–112px, 1, -0.04em): 히어로 이름. 그 안의 강조 단어는 Instrument Serif 이탤릭 400, 자간 0.
- **Accent** (Instrument Serif 이탤릭 400, clamp 52–92px, 1, -0.01em): 섹션 헤드의 큰 단어(`.bl`). 작게는 카드 번호(30–48px)와 이메일 주소(clamp 28–52px)에도 쓴다.
- **Headline** (700, clamp 22–28px): 섹션 `h2`, 문서 카드 제목(22px), 개인 작업 제목(clamp 22–30px).
- **Title** (700, clamp 28–42px, 1.1, -0.02em): Highlight 챕터 제목.
- **Body** (Pretendard 400, 16px, 1.75): 기본 본문. 히어로 소개(`.lead`)는 18px.
- **Body Small** (400–600, 15px, 1.75): 설명 문장, 버튼 글자, 매니페스트 항목. 항목 노트는 14.5px.
- **Label** (Google Sans Flex 700, 13px, 0.06em): 상태 라벨, 폴리오 종류, 챕터 기간, 태그(Pretendard 600).

### Named Rules
**The Three Voices Rule.** 제목·라벨은 Google Sans Flex, 강조 단어·번호·섹션 라벨은 Instrument Serif 이탤릭, 한국어 문장은 Pretendard다. 서체를 더 들이지 않는다.

**The Serif Is a Highlight Rule.** 세리프 이탤릭은 화면당 몇 군데의 큰 단어와 번호에만 쓴다. 본문과 설명 문장에는 쓰지 않는다.

## Layout

- **프레임:** `.wrap` 최대 1200px 중앙 컬럼. 좌우 여백 clamp(20px, 4vw, 40px).
- **리듬:** 섹션 패딩 104px(위아래). 히어로는 64px / 96px. 카드 사이 간격은 챕터 56px, 작업 28px, 항목 18px, 폴리오·프로젝트 16·12px. 카드 안쪽 틈은 14px(이미지를 카드 테두리 안쪽에 앉히는 프레임), 챕터 본문은 28–32px.
- **정렬:** 히어로와 섹션 헤드는 가운데 정렬, 카드 안 본문은 왼쪽 정렬.
- **그리드:** 히어로는 1fr / 1.1fr 2열. 폴리오 4열, 프로젝트 선택 4열, 항목은 `repeat(auto-fit, minmax(240px, 1fr))`, 개인 작업 카드는 1fr / 1.1fr 2열.
- **반응형:** 1024px 이하 히어로 1열. 900px 이하 폴리오 2열. 820px 이하 작업 카드 1열. 768px 이하 내비는 CTA만 남기고 PDF 임베드를 안내 문구로 대체. 560px 이하 프로젝트 선택 2열, 매니페스트 1열.
- **Sticky 내비:** 최소 높이 60px, 82% 불투명 Ground + 10px blur. 앵커 이동 시 `scroll-padding-top: 72px`.
- **스택:** 그레인 캔버스(fixed, z-index 0) → 디더 필드(`body::before`, fixed, z-index 0) → 콘텐츠(`.wrap`, section, z-index 1) → 내비(100) → 토스트(300).

## Elevation & Depth

깊이는 회색 바탕과 흰 카드의 대비, 그리고 hover·선택 시 카드가 위로 떠오르는 움직임으로 만든다. 그림자는 있어도 넓고 옅다.

### Shadow Vocabulary
- **Viewer glow** (`box-shadow: 0 20px 60px -30px rgba(var(--tint), .55)`): 스크린샷 뷰어 카드 아래에 섹션 틴트색으로 퍼지는 빛.
- **Project chip** (`box-shadow: 0 10px 30px -18px rgba(0,0,0,.35)`): 프로젝트 선택 카드.
- **Lift** (`transform: translateY(-6px) rotate(-1deg)` 안팎): hover. 선택 상태는 `-8px`(프로젝트) 또는 `-10px`(폴리오).

### Named Rules
**The Soft Lift Rule.** 그림자는 큰 blur와 음수 spread로 옅게 깔고, 가장자리가 또렷한 오프셋 그림자는 쓰지 않는다. 위계는 그림자보다 떠오름과 톤 반전으로 보인다.

**The Texture Stays Behind Rule.** 그레인, 디더 필드, 해치는 글자 뒤에만 둔다. 그레인은 `pointer-events: none`, z-index 0 캔버스이고 콘텐츠는 모두 z-index 1 이상이다.

## Shapes

형태는 크게 둥글고 부드럽다.
- **카드 반경 위계:** 챕터·작업·임베드 카드 36px(`.chapter`, `.work`, `.letter`), 뷰어·문서 패널 32px, 폴리오 28px, 항목 26px, 프로젝트 칩·이미지 프레임 22–24px, 시트 20px, gizmo 18px, 이미지 15px. 안쪽 요소는 바깥 반경에서 틈(14px)만큼 줄인다.
- **알약(999px):** 버튼, 태그, 토스트, 힌트 배지, 컬러 토글, 비용 막대.
- **원(50%):** 컨트롤 버튼(44×44), 폴리오 씰(48px).
- **디더 패턴:** 3px 간격 점(`radial-gradient(var(--c) .9px, transparent 1.1px)`)이 꽉 찬 면, 135° 1px 해치(`repeating-linear-gradient`)가 비었음·대비를 나타낸다. 채움은 점, 빈 칸은 점선·해치.
- **듀오톤 이미지:** 스크린샷과 작업 이미지는 단색 톤(`-d.webp`) 상태가 기본이고 원본 색(`.full`)은 크로스페이드로 드러난다(.6–.8s).

## Components

### Buttons
- **Shape:** 알약 999px, 최소 높이 44px, 좌우 20px(`.btn-sm`은 16px, 14px 글자). 1px 테두리 rgba(19,21,23,.16). Pretendard 600 15px.
- **Default:** 흰 바탕 + 잉크 글자. hover 시 1px 올라가며 테두리가 잉크로.
- **Ink:** 잉크 채움 + 흰 글자. hover #333. 페이지의 핵심 행동 1–2개.
- **Tone:** 카드 톤 `--c` 채움 + 흰 글자, hover `--c2`. 카드 안의 문서·링크 버튼.
- **Focus:** 모든 포커스 가능 요소에 2px 잉크 외곽선, 간격 3px.

### Chips (Tags)
- **Style:** 톤 파스텔 바탕, 딥 톤 글자, Pretendard 600 13px, 알약, 패딩 3px 12px, 간격 8px. 톤 클래스가 없으면 #e8e8e8 + 잉크.
- **State:** 분류 표시 전용. 선택 상태 없음.

### Cards / Containers
- **Corner Style:** 26–36px(Shapes 참고).
- **Background:** 흰색. 헤더 띠·이미지 바탕·폴리오는 톤 파스텔, 선택·hover 강조는 딥 톤 채움.
- **Shadow Strategy:** 기본 없음. 뷰어만 Viewer glow.
- **Border:** 없음. 항목 카드(`.entry`)만 1px #ececec.
- **Internal Padding:** 이미지가 있는 카드는 14px 프레임, 챕터 본문은 28–32px, 폴리오 22px, 문서 패널 24px, Letter 40px.

### Navigation
- **Style:** 왼쪽 로고(Google Sans Flex 700 17px, 이탤릭 세리프 한 글자 19px), 오른쪽 링크(Google Sans Flex 14px, 간격 22px). 기본 Mute, hover Ink. 마지막 항목은 `.btn` 알약 CTA.
- **Mobile (≤768px):** CTA만 남긴다.

### Screenshot Viewer (Signature)
듀오톤 인터뷰 카드. 흰 32px 카드 안에 16:10 스테이지(22px 반경, 파스텔 바탕)를 앉힌다.
- **스테이지:** 이미지는 `contain`. 슬라이드 전환은 .5s 크로스페이드. 단색 이미지 위에 원본(`.full`)이 겹쳐 있다가 `.show-color`일 때 드러난다.
- **하단 바:** `[번호] 캡션`(번호는 Google Sans Flex, `--c2`), 원형 컨트롤 44px 3개(`--p` 바탕 / `--c` 글자, hover·눌림 시 반전), "원본 색으로 보기" 알약 토글(눌리면 "단색으로 보기").
- **프로젝트 선택:** 4열 흰 22px 칩(이미지 4:3 + 딥 톤 제목 + 장수). 선택은 3px 딥 톤 외곽선과 -8px 상승, hover는 -6px와 -1.5° 기울기.

### Folio Tabs
문서 허브의 선택기. 28px 파스텔 카드(최소 높이 210px)에 큰 세리프 번호(48px), 700 16px 제목, 하단 종류 라벨, 오른쪽 위 48px 원형 씰. 선택되면 딥 톤으로 반전하고 -10px 올라가며 패널이 `unfold`(.5s)로 펼쳐진다. 임베드 시트는 높이 680px, 반경 20px.

### Highlight Chapters & Gizmos
톤 하나가 챕터 하나를 맡는다. 36px 흰 카드의 헤더는 파스텔 바탕 + 딥 톤 글자(제목은 Title 크기, 세리프 이탤릭 번호 포함), 본문에 항목 카드(26px)를 auto-fit 그리드로 둔다. 항목마다 136px 높이 gizmo 일러스트가 있고, 스크롤로 진입(`.in`)하면 움직인다.
- 탑과 계단을 오르는 말, 보상 별이 하나씩 켜지는 현상금 카드, 16 vs 16 군대 격자, 하나씩 점이 차오르는 TV, 도장이 찍히는 스탬프, 비용 막대가 32%까지 줄어드는 바, 빈 칸이 채워지는 필름 릴.
- 색은 챕터의 `--c`, `--p`만 쓴다. 채움은 3px 점 디더, 빈 곳은 점선 또는 해치.

### Work Cards
36px 흰 카드, 2열(이미지 / 본문). 이미지(16:10, 24px)는 단색 상태로 시작해 카드 hover·focus-within에 원본 색으로 바뀌고, 오른쪽 아래 "hover" 힌트 배지는 사라진다. 본문은 세리프 이탤릭 번호(30px) + 상태 라벨 → 딥 톤 제목 → Mute 설명 → 태그 → 톤 버튼.

### Deck Motion
`.deck.is-gathered`일 때 카드들이 한 더미로 모여(`--dx`, `--dy`, `--r`) 있다가, 화면에 들어오면 .6–.9s `cubic-bezier(.2,.7,.2,1)`로 자리를 찾아 펼쳐진다. 섹션과 챕터는 `.reveal`(opacity + 18px 상승, .7s)로 등장한다.

### Toast
화면 아래 가운데, 잉크 알약, 흰 글자 14px. 아래에서 20px 올라오며 .25s에 나타난다.

## Do's and Don'ts

### Do:
- **Do** 새 카드는 하나의 톤 클래스(`.t-*`)를 달고 `--c`, `--c2`, `--p`만으로 색을 낸다. 흰 카드, 26–36px 반경, 14px 프레임 틈을 지킨다.
- **Do** 섹션은 큰 세리프 이탤릭 단어 → Google Sans Flex `h2` → 가운데 정렬 Mute 설명 순서로 연다.
- **Do** 이미지는 단색 톤(`-d.webp`, 그레인 없음)을 기본으로 두고 원본 색 이미지를 hover 또는 토글로 드러낸다.
- **Do** 채움은 3px 점 디더, 비움은 점선·해치로 표현한다. 질감 요소는 글자 뒤(z-index 0)에 둔다.
- **Do** 새 모션에는 `prefers-reduced-motion` 대응을 함께 넣는다. deck 더미, gizmo, 전환이 모두 꺼지거나 즉시 완료된다.
- **Do** 터치 대상은 44px 이상(버튼, 컨트롤, 토글)으로 둔다.

### Don't:
- **Don't** 그레인이나 디더 필드를 글자 위에 올리거나 `pointer-events`를 받게 하지 않는다.
- **Don't** 한 카드에 두 개 이상의 톤을 섞지 않는다. 톤 밖의 새 강조색을 들이지 않는다.
- **Don't** 모서리를 뾰족하게 하지 않는다. 카드는 26px 이상, 버튼·태그는 알약이다.
- **Don't** 오프셋이 또렷한 하드 섀도를 쓰지 않는다.
- **Don't** 세리프 이탤릭을 본문 문장에 쓰지 않는다. Google Sans Flex, Instrument Serif, Pretendard 외의 서체를 더하지 않는다.
- **Don't** 연결되지 않은 `style.css`와 `script.js`의 값을 이 시스템의 토큰으로 가져오지 않는다.
