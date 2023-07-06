- OAUTH 회원가입 / 로그인 (구글)

- 일반 회원가입(우리 DB에 password 암호화해서 저장)     
  ```POST  /signup?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- request body
  ```
   {
     name : "최희윤",
     nickname : "트리",
     email : "tree@gmail.com",
     token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ",
     birthday : "1991-11-09",
     password : "1234",
     profileImage : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
   }
  ```

- response
  ```
  {
    "status" : 201
  }
  ```

- 일반 로그인.     
  ```POST /login ```

- request body
  ``` 
   { "email" : "tree@gmail.com",
     "password" : "1234"
   }
  ```
- response
  ```
   { id : "1",
     name : "최희윤",
     nickname : "트리",
     email : "tree@gmail.com",
     token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
     birthday : "1991-11-09",
     profileImage : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
   }
  ```

- 회원 수정(닉네임(중복체크), 비밀번호) (PUT)
```PUT /user?id=1```

- request query parameter
```id=1```

- request header
  ```Authorization: Bearer {token}```

- request
  ```
   { 
     "nickname" : "트리이"
   }
  ```

- response
  ```
  {
     name : "최희윤",
     nickname : "트리이",
     email : "tree@gmail.com",
     token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
     birthday : "1991-11-09",
     profileImage : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
  }
  ```

- 회원 탈퇴
  ```DELETE /user?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
  ```{
      "ststus" : 200
  ```}

- 회원 조회
  ```GET /user?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
```
  {
    name : "최희윤",
    nickname : "트리이",
    email : "tree@gmail.com",
    birthday : "1991-11-09",
    profileImage : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
    gender : 1 //male : 0, female : 1
  }
```





- 일정

- 일정 생성
  ```POST /schedule```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "title" : "결혼식 참석",
    "colorId" : 1,
    "startDay" : "2023-9-23" or "2023-9-23 T15:00:00",
    "endDay" : null or "2023-9-24" or "2023-9-24 T12:00:00",
    "isSpecificTime" : true,
    "alert" : true
  }
```

- response
```
  {
    "ststus" : 201
  }
```

- 일정 수정
  ```PATCH /schedule?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "title" : "결혼식 참석",
    "colorId" : 2,
    "startDay" : "2023-9-25" or "2023-9-25 T15:00:00",
    "endDay" : null or "2023-9-26" or "2023-9-26 T12:00:00",
    "isSpecificTime" : true
    "alert" : false
  }
```

- response
  ```
  {
    "ststus" : 201
  }
```


- 일정 삭제
  ```DELETE /schedule?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
```
  {
    "ststus" : 201
  }
```

- 일자 별 일정 조회
  ```GET /schedule```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "date" : "2023-9-25"
  }
```

- response
  ```
  {
    "schedules" : [
      {
        "id" : 1
        "title" : "결혼식 참석",
        "color" : {
                    "id" : 1,
                    "RGB" : "#00ff00"
                  },
        "startDay" : "2023-9-23 T15:00:00",
        "endDay" : "2023-9-24 T12:00:00",
        "isSpecificTime" : true
        "alert" : false
      },
      {
        "id" : 2
        "title" : "로빈 만나기",
        "color" : {
                    "id" : 1,
                    "RGB" : "#00ff00"
                  },
        "startDay" : "2023-9-24 T15:00:00",
        "endDay" : null,
        "isSpecificTime" : true
        "alert" : true
      }
    ]
  }
```

- 컬러 조회
  ```GET /color```

- response
```
  {
    "color" : [
                {
                  "id" : 1,
                  "RGB" : "#00ff00"
                },
                {
                  "id" : 2,
                  "RGB" : "#11ff00"
                },
              ]
  }
```



- 할 일

- 할 일 생성
  ```POST /todo```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "title" : "방 청소하기",
    "color" : {
                "id" : 1,
                "RGB" : "#00ff00"
              },
    "day" : "2023-9-20",
    "isBlind" : true
  }
```

- response
```
  {
    "ststus" : 201
  }
```

- 할 일 수정
  ```PATCH /todo?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "title" : "방 어지럽히기",
    "color" : {
                "id" : 2,
                "RGB" : "#1ff00"
              },
    "day" : "2023-9-20",
    "isBlind" : false
  }
```

- response
```
  {
    "ststus" : 201
  }
```

- 할 일 완료 체크
  ```PATCH /todo?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "isDone" : true
  }
```

- response
```
  {
    "ststus" : 201
  }
```

- 할 일 삭제
  ```DELETE /todo?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
  ```
  {
    "ststus" : 201
  }
```

- 할 일 조회
  ```GET /todo```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "day" : "2023-7-6"
  }
```

- response
  ```
  {
    "todoList" : [
                   {
                     "id" : 1,
                     "title" : "방 청소하기",
                     "color" : {
                                 "id" : 1,
                                 "RGB" : "#00ff00"
                               },
                     "isDone" : false
                    },
                    {
                     "id" : 2,
                     "title" : "고양이 샤워",
                     "color" : {
                                 "id" : 2,
                                 "RGB" : "#11ff00"
                               },
                     "isDone" : false
                    }
                 ]
  }
```



- 습관

- 습관 생성
  ```POST /habit```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "startDay" : "2023-7-6",
    "endDay" : "2023-8-6",
    "repeatDay" : ["MON", "FRI"],
    "categoryId" : 1,
    "categoryContent" : "자전거 타기",
    "isBlind" : false,
  }
```

- response
  ```
  {
    "ststus" : 201
  }
```

- 습관 수정
  ```PATCH /habit?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "startDay" : "2023-8-6",
    "endDay" : "2023-9-6",
    "repeatDay" : ["MON", "SAT"],
    "categoryId" : 1,
    "categoryContent" : "자전거 타기",
    "isBlind" : true,
  }
```

- response
  ```
  {
    "ststus" : 201
  }
```

- 습관 삭제
  ```DELETE /habit?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
  ```
  {
    "ststus" : 201
  }
```

- 습관 조회
  ```GET /habit?id=1```

- request query parameter
  ```id=1```

- request header
  ```Authorization: Bearer {token}```

- response
  ```
  {
    "startDay" : "2023-8-6",
    "endDay" : "2023-9-6",
    "repeatDay" : ["MON", "SAT"],
    "categoryId" : 1,
    "categoryContent" : "자전거 타기",
    "isBlind" : true,
  }
```

- 일 별 습관 조회
  ```GET /habit```

- request header
  ```Authorization: Bearer {token}```

- request
```
  {
    "day" : "2023-7-6"
  }
```

- response
  ```
  {
    "habitList" : [
                    {
                      "id" : 1
                      "startDay" : "2023-7-6",
                      "endDay" : "2023-9-6",
                      "repeatDay" : ["MON", "SAT"],
                      "categoryId" : 1,
                      "categoryContent" : "자전거 타기",
                      "isBlind" : true,
                    },
                    {
                      "id" : 2
                      "startDay" : "2023-7-6",
                      "endDay" : "2023-9-6",
                      "repeatDay" : ["MON", "FIR"],
                      "categoryId" : 2,
                      "categoryContent" : "알약 챙겨먹기",
                      "isBlind" : false,
                    }
                  ]
  }
```

- 카테고리 조회
  ```GET /category```

- response
  ```
  {
    "categoryList" [
                     {
                       "id" : 1,
                       "name" : "운동하기"
                     },
                     {
                       "id" : 2,
                       "name" : "독서하기"
                     }
                   ]
  }
```



- 캘린더 메인 페이지

- 메인 페이지 일정, 할 일, 습관 조회
  ```GET /calendar?userId=1&month=7```

- request query parameter
  ```userId=1, month=7```

- request header
  ```Authorization: Bearer {token}```

- response
  ```
  { 
    "calendar" : {
                   "schedulelist" : [
                       {
                         "id" : 1
                         "title" : "결혼식 참석",
                         "color" : {
                                     "id" : 1,
                                     "RGB" : "#00ff00"
                                   },
                         "startDay" : "2023-7-23",
                         "endDay" : "2023-7-24",
                       },
                       {
                         "id" : 2
                         "title" : "로빈 만나기",
                         "color" : {
                                     "id" : 1,
                                     "RGB" : "#00ff00"
                                   },
                         "startDay" : "2023-9-24",
                         "endDay" : null,
                       }
                     ], 
                   "todolist" : [  // isDone은 여부에 따라 색 차이, 백엔드에서 isBlind에 따라 필터해서 전달
                     {
                       "id" : 1,
                       "title" : "방 청소하기",
                       "color" : {
                                   "id" : 1,
                                   "RGB" : "#00ff00"
                                 },
                       "day" : "2023-7-28"
                       "isDone" : false
                      },
                      {
                       "id" : 2,
                       "title" : "고양이 샤워",
                       "color" : {
                                   "id" : 2,
                                   "RGB" : "#11ff00"
                                 },
                       "day" : "2023-7-29"
                       "isDone" : false
                      }
                   ],
                   "habit" : [  // isDone은 여부에 따라 색 차이, 백엔드에서 isBlind에 따라 필터해서 전달
                     {
                      "id" : 1
                      "startDay" : "2023-7-6",
                      "endDay" : "2023-9-6",
                      "repeatDay" : ["MON", "SAT"],
                      "categoryId" : 1,
                      "categoryContent" : "자전거 타기",
                      "isDone" : true,
                    },
                    {
                      "id" : 2
                      "startDay" : "2023-7-6",
                      "endDay" : "2023-9-6",
                      "repeatDay" : ["MON", "FIR"],
                      "categoryId" : 2,
                      "categoryContent" : "알약 챙겨먹기",
                      "isDone" : false,
                    }
                   ]
  }  
```






