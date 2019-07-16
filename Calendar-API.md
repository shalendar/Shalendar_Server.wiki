# Shalendar API

## 1. Calendar 생성

메소드|경로|API
----|----|----
POST|/createCal|캘린더 생성

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"id" : "hyeongtaek@gmail.com",
	"calName" : "졸업프로젝트",
	"calContent" : "쉘린더 프로젝트",
        "img_url":"exampleImage.jpg"
}
```

**응답 바디**

- 캘린더 생성 성공

```
{
	"message" : "success"
}
```
## 2. Calendar 삭제

메소드|경로|API
----|----|----
POST|/deleteCal|캘린더 삭제

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"id" : "hyeongtaek@gmail.com",
	"calName" : "프로젝트 명"
}
```

**응답 바디**

- 캘린더 삭제 성공

```
{
	"message" : "success"
}
```
## 3. Calendar 수정

메소드|경로|API
----|----|----
POST|/updateCal|캘린더 수정

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"calName" : "프로젝트 명",
        "calContent" : "프로젝트 내용",
        "img_url" : "변경할ImageURL"
}
```

**응답 바디**

- 캘린더 수정 성공

```
{
	"message" : "success"
}
```
## 4. Calendar 조회(Cid확인)

메소드|경로|API
----|----|----
POST|/readCal|캘린더 조회(cid정보저장용)

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"calName" : "프로젝트 명"
}
```

**응답 바디**

- 캘린더 조회 성공

```
{
    "data": {
        "cid": "cid값"
    },
    "message": "success"
}
```