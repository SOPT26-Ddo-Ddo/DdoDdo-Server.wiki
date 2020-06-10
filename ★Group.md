|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| POST | /group | 그룹 만들기 |
| GET | /group/:groupIdx | 그룹 조회하기 |
| GET | /group/:groupIdx/in | 그룹 들어가기 |

* groupIdx는 특정 그룹 인덱스 값, 정수 값
* ex) /group/1

------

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
# group/:groupIdx

## Request
### Request Header

```json
{
    "Content-Type": "application/json",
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
    "message": "그룹 조회 성공",
    "data": {
        "groupInfo": {
            "groupIdx": 31,
            "groupPwd": 1134,
            "name": "공부란 어려운것",
            "numPeople": 7,
            "deadline": "2020-06-10T00:00:00.000Z",
            "fix": 0,
            "finish": 0,
            "leader": 35
        },
        "groupUser": [
            {
                "userIdx": 35,
                "id": "bobae",
                "pwd": "fca2ee2b6a7ec46259f5a332f338c1c9ebb9ddf69bc0177d8c8e4b9a4fc2962b",
                "salt": "fca2ee2b6a7ec46259f5a332f338c1c9ebb9ddf69bc0177d8c8e4b9a4fc2962b",
                "name": "안유경",
                "gender": "여자",
                "profileMsg": "저는 커피좋아해요 :)"
            },
            {
                "userIdx": 43,
                "id": "bbbboababe",
                "pwd": "fca2ee2b6a7ec46259f5a332f338c1c9ebb9ddf69bc0177d8c8e4b9a4fc2962b",
                "salt": "f27541312aada050c49b6d42aa766ce671eb3a11e1e6827e6a34c07460ffdb42",
                "name": "김보배",
                "gender": "남자",
                "profileMsg": "커피마시고 싶어요!"
            }
        ]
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
