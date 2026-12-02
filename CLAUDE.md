# 개인 포트폴리오 홈페이지 (리디자인)

## 목적
- 게임 기획자 / PM 지원용 포트폴리오
- 보는 사람: 채용 담당자, 실무 면접관 → 30초 안에 핵심 성과가 보여야 함

## 기술 스택
- 프레임워크: 순수 HTML. `index.html` 한 파일에 CSS·JS 인라인 (빌드 과정 없음)
- 배포: GitHub Pages (`main` 브랜치 푸시 시 자동 반영)
- 로컬 확인: `python3 -m http.server 8000` → http://localhost:8000
- `style.css`, `script.js`는 이전 퍼즐 작업 잔여 파일로 `index.html`에서 사용하지 않음
- `CLAUDE.md`, `.claude/`는 `_config.yml`의 exclude로 사이트에서 제외됨. 삭제 금지

## 콘텐츠 구조 (현재)
1. 히어로(#Intro): 한 줄 소개 + 경력 요약 + 프로젝트별 스크린샷 뷰어
2. 기획 문서 원본(#doc-hub): 경력기술서·역기획서·컨셉 기획서 PDF 뷰어 (탭, 비활성 탭 지연 로딩)
3. 대표 이력(#highlight): SJMNC, 소프트닉스
4. 개인 작업(#recent): Heirloom Roll, Project QUIT, Project HBG, Last Signal(UE5)
5. 연락처(#contact) + 푸터

개선 방향(검토 중): 히어로에 대표 성과 수치, 프로젝트 카드를 "문제 → 내 역할 → 결과" 흐름으로

## 디자인 시스템
- 기준 문서: `DESIGN.md`, `.impeccable/design.json` (Blueprint Grid 스타일). 디자인 수정 시 함께 갱신
- 색상: Signal Red `#e5484d` / Ink `#0a0a0a` / Graphite `#6b6b6b` / Paper `#fafafa` / Sheet `#ffffff` / Grid `#e6e6e6`
- 서체: Pretendard Variable(본문·제목) + JetBrains Mono(라벨·태그)
- 새 스타일은 `:root` 토큰 재사용

## 글쓰기 규칙
- 한국어, 간결하고 자연스러운 문장. AI 티 나는 번역투·과장 표현 금지
- 성과는 수치로, 단 KPI 나열보다 "왜 재미있었는지 / 유저가 어떻게 반응했는지" 서사 우선
- 사실 확인 안 된 수치는 임의로 만들지 말고 TODO로 표시

## 디자인/품질 기준
- 모바일 우선 반응형 (390px / 1440px 둘 다 확인)
- Lighthouse 성능·접근성 90+ 목표
- 이미지: WebP/AVIF, lazy loading
- 대비율 WCAG AA 이상

## 응답 스타일
- 간결하게, 변경 사항은 파일별로 요약
- 액션 아이템 위주
