## [GET] Comments By Pid


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /api/posts/:pid/comments | post의 댓글 조회 (pid: post id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/comments
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
|    |    |    |    |


#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "해당 게시글 댓글 조회 성공",
    "data": {
        "comments": [
            {
                "cid": "8169a798-8c4f-418b-9202-714e230931aa",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "pid": "1",
                "content": "comment",
                "pictureURL": "nul",
                "createdAt": 1607085121930,
                "updatedAt": 1607085121930,
                "user": [
                    {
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
                ]
            },
            {
                "cid": "8f43cd6b-d4d9-4de9-8c7b-a5cef769f84f",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "pid": "1",
                "content": "comment",
                "pictureURL": "nullable",
                "createdAt": 1607083791478,
                "updatedAt": 1607083791478,
                "user": [
                    {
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
                ]
            },
            {
                "cid": "a33a64ee-50c2-4381-9066-873e3b62005b",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "pid": "1",
                "content": "comment",
                "pictureURL": "nullable",
                "createdAt": 1607084787120,
                "updatedAt": 1607084787120,
                "user": [
                    {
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
                ]
            }
        ]
    }
}
```

#### 실패

* INTERNAL_SERVER_ERROR
```json
{
    "status": 500,
    "success": false,
    "message": "DB 오류"
}
```
------