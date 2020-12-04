## [POST] Empathy


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /api/posts/:pid/empathy | 게시글 공감 (pid: post id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/empathy
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
|   uid   |  userId  |  String  |     |


#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "게시글 공감 성공",
    "data": {
        "peid": "317cc88f-1b99-4dcd-ad5f-ab9f832f0561"
    }
}
```

#### 실패

* ALREADY_EMPATHY
```json
{
    "status": 409,
    "success": false,
    "message": "이미 공감한 게시글 입니다."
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