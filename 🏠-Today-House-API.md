# BASE URL : 52.78.27.117:3000

## [GET] ~/banner

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "배너 이미지 불러오기 성공",
    "data": [
        {
            "bannerUrl": "http://tineye.com/images/widgets/mona1.jpg",
        },
        {
            "bannerUrl": "http://tineye.com/images/widgets/mona2.jpg",
        },
    ]
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```

-------------

## [GET] ~/post

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "가구 포스트 불러오기 성공",
    "data": [{
            "postIndex": "0",
            "name": "seoYng",
            "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
            "location": "나의 다락방",
            "content": "나의 집은 참 편하다. 얼마나 편하냐면 ....",
            "postImgs": ["http://tineye.com/images/widgets/mona1.jpg",
                "http://tineye.com/images/widgets/mona2.jpg"
                "http://tineye.com/images/widgets/mona3.jpg"
            ],
            "details": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "company": "BB company",
                    "price": "56000",
                    "content": "산 속 의자"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "company": "SOPT company",
                    "price": "99000",
                    "content": "Virtual Desk"
                }
            ]
        },
        {
            "postIndex": "1",
            "name": "dobleB",
            "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
            "location": "북한산",
            "content": "자연속 나의 집. 자연 속에 살아가는 것이란 ....",
            "postImgs": ["http://tineye.com/images/widgets/mona1.jpg",
                "http://tineye.com/images/widgets/mona2.jpg"
                "http://tineye.com/images/widgets/mona3.jpg"
            ],
            "details": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "company": "BB company",
                    "price": "56000",
                    "content": "산 속 의자"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "company": "SOPT company",
                    "price": "99000",
                    "content": "Virtual Desk"
                }
            ]
        },
    ]
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-------------

## [GET] ~/post/story

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "메인화면 스토리 리스트 불러오기 성공",
    "data": [
        {
            "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
            "name": "seoYng",
            "content": "나의 집은 참 편하다. 얼마나 편하냐면 ...."
        },
        {
            "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
            "name": "dobleB",
            "content": "자연속 나의 집. 자연 속에 살아가는 것이란 ...."
        },
    ]
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-------------

## [GET] ~/post/popular

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "인기사진 리스트 불러오기 성공",
    "data": [
        {
            "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
        },
        {
            "imgUrl": "http://tineye.com/images/widgets/mona2.jpg",
        },
    ]
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-------------

## [GET] ~/sell/:id

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "가구 포스트 불러오기 성공",
    "data": {
            "category": "가구>소파/거실가구>소파>일반소파",
            "company": "까로네까사",
            "title": "[50조한정] 로니 토스카 4인용",
            "price": "1379000",
            "discount": "63",
            "imgs": ["http://tineye.com/images/widgets/mona1.jpg",
                "http://tineye.com/images/widgets/mona2.jpg"
                "http://tineye.com/images/widgets/mona3.jpg"
            ],
            "reviews": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "seoYng",
                    "createdAt": "2018-05-01",
                    "content": "이거 너무 이쁘고 좋아요. 짱!"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "dobleB",
                    "price": "2020-05-01",
                    "content": "SOPT 사무실에 너무 잘어울려요. 최고 !"
                }
            ]
        }
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-------------

## [GET] ~/sell/main

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "오늘의 딜 불러오기 성공",
    "data": {
               "sellIndex": "12",
               "discount": "63",
               "imgUrl": "http://tineye.com/images/widgets/mona2.jpg",
             }
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-----------
------------
## [GET] ~/sell

### Request - Header
| 메소드 | 파라미터 |
|---|---|
| Content-Type | application/json |

### Response - Body
- success

```
{
    "status": 200,
    "success": true,
    "message": "가구 포스트 리스트 불러오기 성공",
    "data": [{
            "category": "가구>소파/거실가구>소파>일반소파",
            "company": "까로네까사",
            "title": "[50조한정] 로니 토스카 4인용",
            "price": "1379000",
            "discount": "63",
            "imgs": ["http://tineye.com/images/widgets/mona1.jpg",
                "http://tineye.com/images/widgets/mona2.jpg"
                "http://tineye.com/images/widgets/mona3.jpg"
            ],
            "reviews": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "seoYng",
                    "createdAt": "2018-05-01",
                    "content": "이거 너무 이쁘고 좋아요. 짱!"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "dobleB",
                    "price": "2020-05-01",
                    "content": "SOPT 사무실에 너무 잘어울려요. 최고 !"
                }
            ]
        },
        {
            "category": "가구>소파/거실가구>소파>일반소파",
            "company": "까로네까사",
            "title": "[50조한정] 로니 토스카 4인용",
            "price": "1379000",
            "discount": "63",
            "imgs": ["http://tineye.com/images/widgets/mona1.jpg",
                "http://tineye.com/images/widgets/mona2.jpg"
                "http://tineye.com/images/widgets/mona3.jpg"
            ],
            "reviews": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "seoYng",
                    "createdAt": "2018-05-01",
                    "content": "이거 너무 이쁘고 좋아요. 짱!"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "dobleB",
                    "price": "2020-05-01",
                    "content": "SOPT 사무실에 너무 잘어울려요. 최고 !"
                }
            ]
        },
    ]
    
    }
}
```

- fail
```
{
    "status": 400,
    "success": false,
    "message": "오류 메세지",
}
```
-------------