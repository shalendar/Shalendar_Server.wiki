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
            "id": "hyeongtaek@gmail.com",
            "cid": null
        },
        {
            "id": "초대된 사용자1",
            "cid": null
        },
        {
            "id": "초대된 사용자2",
            "cid": null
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
