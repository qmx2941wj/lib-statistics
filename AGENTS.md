# 학교도서관 통계대장 자동계산 (`lib-statistics`) 프로젝트 규칙

## 1. 버전 번호 자동 최신화 (필수)
- `auto_lib_statistics.html`에 기능·UX·버그 수정이 포함되어 커밋할 때는 별도 요청이 없어도 **항상 버전 번호를 최신화**한다.
- 형식은 현재 로컬 시각 기준 `2.YYMMDDHHMMSS` (예: `2.261226175200`)를 사용한다.
- 아래 **두 곳을 모두** 동일한 버전으로 갱신한다:
  1. HTML 상단 표시: `<span ... id="appVersion">v2.YYMMDDHHMMSS</span>`
  2. JavaScript 상수: `const APP_VERSION = '2.YYMMDDHHMMSS';`

## 2. 출력 서식 보존
- `#printArea`의 A4 가로 1장 인쇄 레이아웃(`--k` 비율, `@page`, `@media print`)과 엑셀 내보내기(`buildStyledSheet`, `buildPlainSheet`) 좌표·서식은 명시적 요청 없이 변경하지 않는다.

## 3. 브랜치 및 Git 규칙
- 신규 기능 및 UX 개선 작업은 `dev` 브랜치(`/dev/` 자동 배포)에서 검증 후, 사용자 요청 시 `master`(`/` 운영 배포)에 반영한다.
- GitHub 이메일 비공개 정책(`GH007`)을 준수하기 위해 이 저장소의 커밋 작성자 이메일은 GitHub noreply 주소(`325078055+qmx2941wj-cmyk@users.noreply.github.com`)를 유지한다.
