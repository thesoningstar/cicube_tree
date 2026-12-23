# 씨큐브 크리스마스 소원 트리

학생이 소원을 적은 장식을 직접 꾸미면 학원 TV 속 설산의 트리에 실시간으로 달리는 웹사이트입니다.

| 화면 | 주소 |
|---|---|
| 소원 만들기 (학생) | https://thesoningstar.github.io/cicube_tree/ |
| TV 트리 (선생님 로그인) | https://thesoningstar.github.io/cicube_tree/#tv |
| 관리 (선생님 로그인) | https://thesoningstar.github.io/cicube_tree/#admin |

## 운영

- 관리 화면에서 입장 코드를 정해야 학생들이 참여할 수 있습니다. 코드를 바꾸면 이전 코드는 바로 막힙니다.
- 같은 이름으로는 한 번만 참여할 수 있습니다. 동명이인은 "김민준B"처럼 글자를 붙입니다.
- 코인: 5코인 5%, 2코인 10~40%(꾸민 요소 5개 20%, 10개 30%, 20개 40%), 나머지 1코인. 서버가 기록한 참여 시각과 꾸민 요소 수로 정해집니다.
- 이벤트가 끝나면 코인 명단을 저장한 뒤 관리 화면의 "모두 비우기"로 학생 정보를 지웁니다.

## 구성

- `index.html`: 사이트 전체
- `database.rules.json`: Firebase Realtime Database 보안 규칙. `TEACHER@gmail.com`을 선생님 계정으로 바꿔 Firebase 콘솔에 붙여 넣습니다.
- 소원과 명단은 Firebase에만 저장됩니다. 저장한 명단과 백업에는 학생 본명이 있으니 이 저장소에 올리지 마세요.
