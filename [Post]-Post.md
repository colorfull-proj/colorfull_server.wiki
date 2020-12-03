## [Post] Post


> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /api/posts | 게시글 업로드  |


### 요청 예시
```
{baseURL}/api/posts
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| uid | User id | String |  |
| title | 제목 | String |  |
| content | 글 | String |  |



#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "게시글 업로드 성공",
    "data": {
        "pid": "849bbb89-0e65-4b24-885f-d4575b5e9cf5"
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

* INTERNAL_SERVER_ERROR
```json
{
    "status": 500,
    "success": false,
    "message": "DB 오류"
}
```
------