## [GET] Comment


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /api/posts/:pid/comments/:cid | 댓글 조회 (pid: post id, cid: comment id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/comments/:cid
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
    "message": "댓글 조회 성공",
    "data": {
        "comment": {
            "cid": "8169a798-8c4f-418b-9202-714e230931aa",
            "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
            "pid": "1",
            "content": "comment",
            "pictureURL": "nul",
            "createdAt": 1607085121930,
            "updatedAt": 1607085121930,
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
* NO_COMMENT
```json
{
    "status": 409,
    "success": false,
    "message": "해당 댓글이 없습니다."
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