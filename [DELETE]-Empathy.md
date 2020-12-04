## [DELETE] Empathy


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | DELETE   | /api/posts/:pid/empathy/:uid | 게시글 공감 취소 (pid: post id / uid: user id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/empathy/:uid
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
|  pid  |  Post id  |  String  |    |
|  uid  |  User id  |  String  |    |


#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "게시글 공감 취소 성공",
    "data": {
        "peid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
    }
}
```

#### 실패

* ALREADY_EMPATHY
```json
{
    "status": 409,
    "success": false,
    "message": "공감한 게시글이 아닙니다."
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