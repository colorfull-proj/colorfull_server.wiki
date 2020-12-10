## [GET] Posts


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /api/posts | 전체 게시글 조회  |


### 요청 예시
```
{baseURL}/api/posts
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
    "message": "전체 게시글 조회 성공",
    "data": {
        "posts": [
            {
                "pid": "1",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "title": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "content": "test title",
                "createdAt": 0,
                "updatedAt": 1607018566383,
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
                },
                "empathys": [
                    {
                        "peid": "99203b92-23ce-4b41-90d5-cf929d68cdee",
                        "pid": "1",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "createdAt": 1607584177577,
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
                ],
                "comments": [
                    {
                        "cid": "382df70c-0b02-484c-8666-30d6b1c930b2",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nul",
                        "createdAt": 1607097727284,
                        "updatedAt": 1607097727284,
                        "reComments": []
                    },
                    {
                        "cid": "8169a798-8c4f-418b-9202-714e230931aa",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nul",
                        "createdAt": 1607085121930,
                        "updatedAt": 1607085121930,
                        "reComments": [
                            {
                                "rcid": "29317086-22c4-42c8-8a38-e0806eaa7598",
                                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                                "cid": "8169a798-8c4f-418b-9202-714e230931aa",
                                "content": "recomment update",
                                "createdAt": 1607101400854,
                                "updatedAt": 1607101674858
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
                        "reComments": []
                    },
                    {
                        "cid": "a33a64ee-50c2-4381-9066-873e3b62005b",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nullable",
                        "createdAt": 1607084787120,
                        "updatedAt": 1607084787120,
                        "reComments": []
                    }
                ]
            },
            {
                "pid": "849bbb89-0e65-4b24-885f-d4575b5e9cf5",
                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                "title": "test",
                "content": "test content",
                "createdAt": 1607018321679,
                "updatedAt": 1607018321679,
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
                },
                "empathys": [],
                "comments": [
                    {
                        "cid": "382df70c-0b02-484c-8666-30d6b1c930b2",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nul",
                        "createdAt": 1607097727284,
                        "updatedAt": 1607097727284,
                        "reComments": []
                    },
                    {
                        "cid": "8169a798-8c4f-418b-9202-714e230931aa",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nul",
                        "createdAt": 1607085121930,
                        "updatedAt": 1607085121930,
                        "reComments": [
                            {
                                "rcid": "29317086-22c4-42c8-8a38-e0806eaa7598",
                                "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                                "cid": "8169a798-8c4f-418b-9202-714e230931aa",
                                "content": "recomment update",
                                "createdAt": 1607101400854,
                                "updatedAt": 1607101674858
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
                        "reComments": []
                    },
                    {
                        "cid": "a33a64ee-50c2-4381-9066-873e3b62005b",
                        "uid": "b93911b5-b2d2-4dab-8d7e-6913002df624",
                        "pid": "1",
                        "content": "comment",
                        "pictureURL": "nullable",
                        "createdAt": 1607084787120,
                        "updatedAt": 1607084787120,
                        "reComments": []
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