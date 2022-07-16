## Refactoring 이후 변경 된 기능 
- userMapper (Mybatis) 에서 userRepsitory (JPA) 사용 

## 회원 API  
[POST] `/auth` 
* example 
```
{
    "username" : "fred8899",
    "password" : "1111",
    "email" : "fredHello@email.com",
    "fullName" : "fred Hello",
    "location" : "YONGSAN"
}
```