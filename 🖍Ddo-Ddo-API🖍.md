## ✔️ BASE URL : 52.78.27.117:3000/

| 기능 | 뷰 | URL | method | params | return |
|---|-----------|-------------|---|---|----------------------------------------|
| 토큰 부여 | 홈 화면 | token/ | GET | - | token |
| 특정 아이디가 속해 있는 그룹 리스트 | 홈 화면 | /home/ | GET | - | userInfo(사용자 정보), Allgroup(모든 그룹 리스트) |
| 특정 그룹 정보 조회 | 버디버디 4조 화면 | /group/:groupidx/ | GET | - | groupInfo(특정 그룹 정보), groupUser(특정 그룹 사용자들) |
| 마니또 알고리즘 수행해서 마니또 정보 넣어주고, 값 가져오기 | 마니또 결과 화면 | group/:groupidx/user/:userIdx | GET | - | myManito(내 마니또 정보) |
| 모든 정보 조회 | 마니또 결과 ok 클릭 후, 화면 | group/:groupidx/user/:userIdx | GET | - | groupInfo(특정 그룹 정보), groupUser(특정 그룹 사용자들),myManito(내 마니또 정보) |

