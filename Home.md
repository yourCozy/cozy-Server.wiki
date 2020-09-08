
### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET | /mypage/myinfo/:userIdx | 내 정보 페이지 조회 |


## Image
| android | iOS |
|---------|-----|
|<img width="300" alt="android_bookstore_detail" src="https://user-images.githubusercontent.com/45225513/92483995-72fab980-f224-11ea-9382-ef07d99f8c93.png">|<img width="300" alt="android_bookstore_detail" src="https://user-images.githubusercontent.com/45225513/92484010-78580400-f224-11ea-82b1-1f7e4888009c.png">|

## Request Header

[로그인한 사용자]
```json
{
    "Content-Type": "application/json",
    "token": "jwt"
}
```

[로그인하지 않은 사용자]
```json

```

#### ㅤ
## Response Body

### < Success >
```json
{
    {
    "status": 200,
    "success": true,
    "message": "정보 페이지 조회 성공",
    "data": [
        {
            "nickname": "김서버",
            "profileImg": "https://sopt-server-gain.s3.ap-northeast-2.amazonaws.com/1599127334006.png"
        }
    ]
}
```

### 

### ㅤ

#### ㅤ
### < Fail >
- No Data
```json
{
    "status": 200,
    "success": false,
    "message": "정보 페이지 조회 실패"
}```


- DB 오류
```json
{
    "status": 600,
    "success": false,
    "message": "DB 오류"
}
```
### ㅤ
### ㅤ