|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| GET | /home | 홈 화면 |

### Request
## Request Header

```json
{
    "Content-Type": "application/json",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 ...",
}
```

## Request Body

```json
None
```

#### ㅤ
## Response
### < home Success >
```
{
    "status": 200,
    "success": true,
    "message": "홈 데이터 조회 성공",
    "data": {
        "idx": 35,
        "name": "안유경",
        "profileMsg": "저는 커피좋아해요 :)",
        "groupOn": [
            {
                "groupIdx": 23,
                "name": "DdoDdo솝커톤1",
                "numPeople": 8,
                "deadline": "2020-06-05T15:00:00.000Z",
                "fix": 1,
                "finish": 0,
                "leader": 34
            },
            {
                "groupIdx": 24,
                "name": "DdoDdo솝커톤2",
                "numPeople": 8,
                "deadline": "2020-06-05T15:00:00.000Z",
                "fix": 1,
                "finish": 0,
                "leader": 34
            }
        ],
        "groupOff": [
,
            {
                "groupIdx": 25,
                "name": "DdoDdo솝커톤3",
                "numPeople": 8,
                "deadline": "2020-06-05T15:00:00.000Z",
                "fix": 1,
                "finish": 0,
                "leader": 34
            },
            {
                "groupIdx": 26,
                "name": "DdoDdo솝커톤4",
                "numPeople": 8,
                "deadline": "2020-06-05T15:00:00.000Z",
                "fix": 1,
                "finish": 0,
                "leader": 34
            }
        ]
    }
}
```
-------
|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| GET | /token| 홈 화면 |

### Request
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

