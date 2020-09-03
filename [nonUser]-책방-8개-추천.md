### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET | /bookstore/recommendation| 메인 뷰(서점 8개 추천)|

## Image
<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/52529595/92076031-b56f6100-edf4-11ea-946a-57c70986dddf.png">


#### ㅤ
## Response Body

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "서점 리스트 조회 성공",
    "data": [
        {
            "bookstoreIdx": 1,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "가가77페이지",
            "location": "서울특별시 마포구 와우산로 15길 50 2층"
        },
        {
            "bookstoreIdx": 2,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "개똥이네 책놀이터",
            "location": "서울특별시 마포구 성미산로 3나길 16"
        },
        {
            "bookstoreIdx": 3,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "라이너 노트",
            "location": "서울특별시 마포구 연남동 240-47"
        },
        {
            "bookstoreIdx": 4,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "번역가의 서재",
            "location": "서울특별시 마포구 동교로17길 67 101호"
        },
        {
            "bookstoreIdx": 5,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "비플랫폼",
            "location": "서울특별시 마포구 독막로2길 22 3층"
        },
        {
            "bookstoreIdx": 6,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "스프링플레어",
            "location": "서울특별시 마포구 동교로27길 53 1층"
        },
        {
            "bookstoreIdx": 7,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "안도북스",
            "location": "서울특별시 마포구 성미산로 6길 21"
        },
        {
            "bookstoreIdx": 8,
            "profileImg": null,
            "shortIntro1": null,
            "shortIntro2": null,
            "bookstoreName": "유어마인드",
            "location": "서울특별시 연희로 11라길 10-6'은는'2층 우측"
        }
    ]
}
```

#### ㅤ
### < Fail >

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