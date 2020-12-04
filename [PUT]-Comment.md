## [PUT] Comment


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | PUT   | /api/posts/:pid/comment/:cid | 댓글 수정 (pid: post id, cid: comment id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/comment/:cid
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| uid | User id | String |  |
| content | 내용 | String |  |
| pictureURL | 사진 url | String | File로 변경 예정 |



#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "댓글 업데이트 성공",
    "data": {
        "cid": "65d2e4b9-f0d1-45a9-9b8d-710e82805528"
    }
}
```

#### 실패

* BAD_REQUEST
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* UNAUTHORIZED
```json
{
    "status": 401,
    "success": false,
    "message": "해당 댓글에 접근 권한이 없습니다."
}
```

* NO_POST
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