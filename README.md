# 외출·조퇴증 웹앱

고등학교 외출증·조퇴증을 포스트잇 게시판처럼 관리하는 웹앱입니다.

- **학생출결입력**: 담임교사가 학번, 성명, 시간, 사유를 적고 서명합니다.
- **학생출결확인**: 정문 지킴이가 학생별 포스트잇을 눌러 확인(통과) 처리합니다.
- **오늘의 출결**: 오늘 기록을 학생별·반별로 모아 봅니다.

데이터는 Firebase Firestore에 저장되며, `firestore.rules`에 등록한 구글 계정만 보고 쓸 수 있습니다.

## 설정
1. `index.html`의 `firebaseConfig` 값을 내 Firebase 프로젝트 값으로 바꿉니다.
2. Firebase 콘솔의 Firestore 규칙에 `firestore.rules` 내용을 붙여 넣고 선생님 이메일을 적습니다.
3. Firebase Authentication의 승인된 도메인에 `내아이디.github.io`를 추가합니다.
