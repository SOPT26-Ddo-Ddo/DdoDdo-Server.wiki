|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| POST | /group | 그룹 만들기 |
| GET | /group/:groupIdx/in | 그룹 들어가기 |

* groupIdx: 들어갈 group 번호

# group
## Request
### Request Header

```json
{
    "Content-Type": "application/json",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 ...",
}
```

### Request Body

```json
{
	"groupPwd": 1134,
	"name": "공부란 어려운것",
	"numPeople": 7,
	"deadline": "2020-06-10"
}
```
- groupPwd: 그룹 비밀번호
- name: 이름
- numPeople: 그룹 최대 사람 수
- deadline: 마니또 종료일
ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "그룹 추가 성공",
    "data": {
        "groupIdx": 32
    }
}
```
-----
# group/:groupIdx/in

## Request
### Request Header

```json
{
    "Content-Type": "application/json",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 ...",
}
```

### Request Body

```json
None
```

## Response
### Success
```json
{
    "status": 200,
    "success": true,
    "message": "그룹 들어가기 성공",
    "data": {
        "userGroupIdx": 115
    }
}
```
