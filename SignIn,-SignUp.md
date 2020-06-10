|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| Post | /user/signup | 회원가입 |
| Post | /user/signㅑ | 회원가입 |

#signup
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
	"pwd":"passwordddd",
	"name":"김보배",
	"gender":"남자",
	"profileMsg:"고기먹읍시다 고기"
}

```

#### ㅤ
## Response
### < home Success >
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

#signin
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
### < home Success >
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

