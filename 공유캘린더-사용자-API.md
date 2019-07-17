# Shalendar API

## 1. 공유 캘린더 사용자 조회

메소드|경로|API
----|----|----
POST|/readUserCal|공유 캘린더 사용자 조회

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"cid" : "해당 캘린더 cid 값"
}
```

**응답 바디**

- 캘린더 조회 성공

```
{
    "data": [
        {
            "id": "hyeongtaek@gmail.com"
        },
        {
            "id": "초대된 사용자1"
        },
        {
            "id": "초대된 사용자2"
        }
    ],
    "message": "success"
}
```
- 캘린더 조회 실패

```
{
    "message": "fail"
}
```
## 2. 공유 캘린더 사용자 추가

메소드|경로|API
----|----|----
POST|/addUserCal|공유 캘린더 사용자 추가

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"id" : "hyeongtaek@gmail.com(초대 대상 id)",
	"cid" : "해당 캘린더cid 값"
}
```

**응답 바디**

- 공유 캘린더 사용자 추가 성공

```
{
	"message" : "success"
}
```
- 공유 캘린더 사용자 추가 실패

```
{
	"message" : "fail"
}
```