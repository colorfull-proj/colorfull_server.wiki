## [GET] Post


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /api/posts/:pid | 게시글 조회 (pid: post id)  |


### 요청 예시
```
{baseURL}/api/posts/:id
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |



#### 성공
* header statusCode : 200
// response 데이터에 Comment, ReComment 들어갈 예정
```json
{
    "status": 200,
    "success": true,
    "message": "게시글 조회 성공",
    "data": {
        "post": {
            "pid": "1",
            "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
            "title": "b93911b5-b2d2-4dab-8d7e-6913002df624",
            "content": "test title",
            "createdAt": 0,
            "updatedAt": 1607018566383,
            "empathys": [
                {
                    "peid": "a2091cb8-e8bd-4dec-8312-54eb8264adca",
                    "pid": "1",
                    "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                    "createdAt": 1607018044303,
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
            ]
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