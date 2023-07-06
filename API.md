- OAUTH 회원가입 / 로그인 (구글)

- 일반 회원가입(우리 DB에 password 암호화해서 저장)     
  ```POST  /signup ```

- request
  ```
   { id : "1",
     name : "최희윤",
     nickname : "트리",
     email : "tree@gmail.com",
     token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
     birthday : "1991-11-09",
     password : "1234",
     profile_image : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
   }
  ```

- response
  ```
  {
    "status" : 200
  }
  ```

- 일반 로그인.     
  ```POST /login ```

- request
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
     profile_image : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
   }
  ```

- 회원 수정(닉네임(중복체크), 비밀번호) (PUT)
```PUT /user```

- request
  ```
   { "id" : 1,
     "nickname" : "트리이",
     "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"
   }
  ```

- response
  ```
  {
     id : "1",
     name : "최희윤",
     nickname : "트리이",
     email : "tree@gmail.com",
     token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
     birthday : "1991-11-09",
     profile_image : "https://www.challansdeparis.co.kr/web/product/big/202204/4bb42db09fd829954ac4d443cb1e3d6c.jpg",
     gender : 1 //male : 0, female : 1
  }
  ```

- 회원 탈퇴

- 회원 조회