## [DELETE] ReComment


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | DELETE   | /api/posts/:pid/comment/:cid/recomments/:rcid/:uid | 댓글 삭제 (pid: post id / cid: comment id / rcid: recomment id / uid: user id)  |


### 요청 예시
```
{baseURL}/api/posts/:pid/comment/:cid/recomments/:rcid/:uid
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
    "message": "대댓글 삭제 성공"
}
```

#### 실패

* UNAUTHORIZED_RECOMMENT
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