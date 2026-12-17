# PUMPLAND work desk

펌프랜드 업무 자동화 웹페이지. GitHub Pages로 배포되는 **단일 파일(index.html)** 앱이다. 빌드 도구나 서버가 없다.

## 구성
- `index.html` 하나에 HTML, CSS, JS가 모두 들어 있다. 외부 라이브러리는 CDN(cdnjs의 jszip, xlsx, pdf.js)과 Google Fonts만 쓴다.
- 사이드바 탭(모듈) 세 개:
  - `#mod-closing` 온라인 마감
  - `#mod-autoq` 펌프 견적 자동화 (도면·공내역서에서 AI로 펌프 목록 추출, 두크 사이트 자동 선정)
  - `#mod-quote` 견적서 양식
- 데이터는 브라우저 `localStorage`에만 저장된다.

## AI 기능
- Claude 페이지(claude.ai 아티팩트)에서 열면 사용자의 Claude 계정으로 AI를 호출한다.
- GitHub 사이트에서는 사용자가 화면에 넣은 Claude API 키(`sk-ant-...`)로 `https://api.anthropic.com/v1/messages`를 브라우저에서 직접 호출한다. 키는 그 사용자의 `localStorage`에만 저장되며 **코드에 키를 넣지 않는다.**
- 자동 선정(doochselection.com 조작)은 Claude 데스크톱 앱에서만 동작한다. 웹페이지에서는 브라우저 보안상 불가.

## 작업 규칙
- 사용자는 한국어로 소통한다. 화면 문구도 한국어.
- UI 문구는 짧게 유지한다(탭 제목 아래 설명, "모듈" 라벨, "work desk" 로고 문구는 사용자가 지운 것).
- 변경 후에는 브라우저에서 index.html을 열어 세 탭이 모두 뜨는지 확인한다.
