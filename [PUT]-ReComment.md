## [PUT] ReComment


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | PUT   | /api/posts/:pid/comment/:cid/recomments/:rcid | 댓글 수정 (pid: post id, cid: comment id, rcid: recomment id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/comment/:cid/recomments/:rcid
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| uid | User id | String |  |
| content | 내용 | String |  |



#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "대댓글 업데이트 성공",
    "data": {
        "rcid": "29317086-22c4-42c8-8a38-e0806eaa7598"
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
    "message": "해당 대댓글에 접근 권한이 없습니다."
}
```

* NO_RECOMMENT
```json
{
    "status": 409,
    "success": false,
    "message": "해당 대댓글이 없습니다."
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