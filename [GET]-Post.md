## [GET] Post


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /api/posts/:id | 게시글 조회  |


### 요청 예시
```
{baseURL}/api/posts/:id
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |



#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "게시글 조회 성공",
    "data": {
        "post": {
            "0": {
                "pid": "1",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "title": "11",
                "content": "11",
                "createdAt": 0,
                "updatedAt": 0
            },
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
                "lastLoginedAt": 1607000834186
            }
        }
    }
}
```

#### 실패

* 
```json
{
    "status": 409,
    "success": false,
    "message": "게시글이 존재하지 않습니다."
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