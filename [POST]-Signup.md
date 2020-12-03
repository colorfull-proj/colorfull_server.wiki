## [POST] signup


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /api/users/signup | 회원 가입  |


### 요청 예시
```
{baseURL}/api/auth/signup
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| id    | 등록할 아이디   | String |      |
| password | 비밀번호 | String |      |
| name | 이름 | String |      |
| type | 사용자 타입 | String |  "normal" or "writer"  |
| gender | 성별 | String |  "M" or "W"  |
| age | 나이 | Number |      |
| description | 사용자 소개 | String |  Optional   |


#### 성공
* header statusCode : 200
```json
{   "status" : 200,
    "success": true,
    "message": "회원가입 성공",
    "data": {
        "userId": "6c9068f6-e94b-4fd6-bc75-aa724989d49d"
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

* ALREALY_USER 
```json
{
    "status": 409,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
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