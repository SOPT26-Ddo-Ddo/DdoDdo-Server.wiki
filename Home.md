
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
       "token":"yJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjEsIm5hbWUiOiLquYDrs7TrsLAiLCJwcm9maWxlTXNnIjoi7KCA64qUIOy7pO2UvOyiiyVhO2VtOyalCA6KSIsImlhdCI6MTU5MTQ2NTA1NSwiZXhwIjoxNTkxNDY4NjU1LCJpc3MiOiJib2JhZSJ9.Rri7RMV79amedSOVwFa3GcTTrhshHK4yGUhP1BE9_ug"
    }
}
```

### < home Success >
```
{
    "status": 200,
    "success": true,
    "data": {
        "idx": 1,
        "name": "김보배",
        "profileMsg": "저는 커피좋아해요 :)"
        "groupOn" : [
            {
            "name":"SOPT",
            "name":"또또",
            "name":"버디버디"
            }
        ],
        "groupOff" : [
            {
            "name":"군대",
            "name":"초등학교 5학년 6반",
            "name":"새벽인데 배고픈 사람들 모임"
            }
        ]
    }
}
```