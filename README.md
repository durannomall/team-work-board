# 두란노몰 팀 워크보드

담당자별 주간 Action plan, 월간·주간 일정, 엑셀 매출 집계 및 TXT 보고서 도구입니다.

## 현재 저장 방식
이 버전은 GitHub Pages에 화면을 게시하고 각 브라우저의 localStorage에 기록합니다.
여러 팀원의 기록은 동기화되지 않습니다. 공동 저장 기능은 별도 API와 DB 연동이 필요합니다.
GitHub 저장소에 매출 원본, 고객 데이터, 백업 JSON, 비밀키를 커밋하지 마세요.

## 배포
1. 이 폴더의 파일을 저장소 최상위에 올립니다. 숨김 폴더 .github도 포함합니다.
2. 기본 브랜치는 main을 사용합니다. 다른 이름이면 .github/workflows/pages.yml의 branches 값을 수정합니다.
3. GitHub 저장소 Settings → Pages → Build and deployment → Source에서 GitHub Actions를 선택합니다.
4. main에 커밋하면 Deploy team board to GitHub Pages가 실행됩니다. Actions에서 수동 실행도 가능합니다.
5. 작업이 성공하면 github-pages environment에 실제 접속 URL이 표시됩니다.

## 사용 및 이전
기존 HTML에서 '기록 보관함 → 백업 내려받기'를 먼저 실행하세요.
새 Pages URL에서 '백업 JSON 복원'으로 옮깁니다. 복원은 현재 기록을 교체합니다.
새 URL은 기존 로컬 HTML과 저장 영역이 다릅니다.
담당자를 골라 TXT 생성을 누르면 해당 담당자의 지난주·예정 주 업무만 생성합니다.
매출은 D/E/H/N/O 열을 사용합니다. 우편발송비·비회원 제외, 쿠팡·네이버 별도 집계입니다.

## 팀 공동 저장 개발
현재 localStorage 읽기/쓰기를 공용 API로 교체해야 합니다.
업무·매출 집계·보고서를 DB에 저장하고 동시 수정 충돌과 정기 백업을 처리해야 합니다.
공개 프런트엔드에 GitHub 개인 토큰 또는 DB 관리자 비밀키를 넣지 않습니다.
사용자 요구는 로그인 없는 URL 접근입니다. 이에 맞는 별도 서버를 마련한 후 연동합니다.
