## [POST] signin


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /api/users/signin | 로그인  |


### 요청 예시
```
{baseURL}/api/users/signin
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| id    | 등록할 아이디   | String |      |
| password | 비밀번호 | String |      |


#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "user": {
            "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
            "id": "test1",
            "password": "test",
            "type": "writer",
            "name": "name",
            "gender": "M",
            "age": "20",
            "description": "desc",
            "createdAt": 1607000728830,
            "updatedAt": 1607000728830,
            "lastLoginedAt": 1607000737773
        }
    }
}
```

#### 실패

* NULL_VALUE 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* MISS_MATCH_PW 
```json
{
    "status": 401,
    "success": false,
    "message": "비밀번호가 맞지 않습니다."
}
```

* NO_USER 
```json
{
    "status": 409,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

* INTERNAL_SERVER_ERROR
```json
{
    "status": 500,
    "success": false,
    "message": "DB 오류"
}
```
------