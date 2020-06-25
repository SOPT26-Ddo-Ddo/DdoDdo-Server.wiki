|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| Post | /user/signup | 회원가입 |
| Post | /user/signin | 로그인 |
| Get | /user/profile | 모든 프로필 조회 |
| Get | /user/profile/:userId | 특정 프로필 조회 |

*userId: 유저의 아이디
-------
# signup
## Request Body
[form-data]

```
{
	"id":"sopt1122",
	"pwd":"passwordddd",
	"name":"김보배",
	"gender":"남자",
	"profileMsg":"고기먹읍시다 고기",
        "profileImg": image-file
}
```

#### ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": {
        "userId": "sopt1122"
    }
}
```
-------

# signin
## Request Header

```json
{
    "Content-Type": "application/json",
}
```

## Request Body

```json
{
	"id":"sopt1122",
	"pwd":"passwordddd"
}

```

#### ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "fdafdsafdsfjsaok2o412po41o5jpj5p512pj ...."
    }
}
```
-------


# profile [GET]
## Request Header

```json
{
    "Content-Type": "application/json",
}
```

## Request Body

```json
None
```

#### ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data": {
        "userList": [
            {
                "userIdx": 34,
                "id": "rque12ir",
                "pwd": "afdasfdsf3",
                "salt": "",
                "name": "최선아",
                "gender": "여자",
                "profileMsg": "단 것을 좋아합니다"
            },
            {
                "userIdx": 35,
                "id": "bobae",
                "pwd": "afdfdasfdasf1",
                "salt": "",
                "name": "안유경",
                "gender": "여자",
                "profileMsg": "저는 커피좋아해요 :)"
            },
            {
                "userIdx": 36,
                "id": "adka12df",
                "pwd": "2afdasfdasfds",
                "salt": "",
                "name": "최상일",
                "gender": "남자",
                "profileMsg": "아~ 고기 먹고 싶다"
            }, ....
        ]
    }
}
```
-------

# profile [POST]
## Request Header

```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5ckbiNAyZ8ILw",
}
```

## Request Body
[form-data]
```
profileImg: image-file
```

#### ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "프로필 이미지 업데이트 성공",
    "data": [
        {
            "id": "gfdsasadg",
            "name": "이예슬",
            "profileMsg": "아요 예쓸임다~",
            "profileImg": "https://~.amazonaws.com/~.png"
        }
    ]
}
```
-------
# profile/:userId
## Request Header

```json
{
    "Content-Type": "application/json",
}
```

## Request Body

```json
None
```

#### ㅤ
## Response
### Success
```
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data": {
        "userId": "bbbboababe",
        "name": "김보배",
        "gender": "남자",
        "profileMsg": "커피마시고 싶어요!"
    }
}
```
-------