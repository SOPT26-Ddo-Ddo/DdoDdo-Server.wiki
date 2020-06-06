
|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| GET | /home | 홈 화면 |
| GET | /token | 토큰 부여 |


## Response
### < token Success >
```json
{
    "status": 200,
    "success": true,
    "message": "ok",
    "data": {
       "accessToken": token
    }
}
```

### < home Success >
```json
{
    "status": 200,
    "success": true,
    "message": "ok",
    "data": {
#db에서 여러개 불러올 예정
       user 정보
       전체 속해있는 그룹들 정보
    }
}
```