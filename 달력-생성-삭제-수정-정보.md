# Shalendar API

## 2. Calendar

메소드|경로|API
----|----|----
POST|/create|달력생성

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"id" : "gooiljung@gmail.com"
	"pw" : "1234"
	"userName" : "정구일"
}
```

**응답 바디**

- 중복된 아이디

```
{
	"message" : "please check email"
}
```
- 회원가입 성공

```
{
	"message" : "success"
}
```



## 2.로그인

메소드|경로|API
----|----|----
POST|/signin|로그인

**요청 헤더**

```
Content-Type: application/json
```

**요청 바디**

```
{
	"id" : "gooiljung@gmail.com"
	"pw" : "1234"
}
```

**응답 바디**

- 로그인 성공

```
{
	"message" : "login success"
	"token" : "token 준다 우리가"
}
```


- 잘못된 비밀번호

```
{
	"message" : "wrong password"
}
```
