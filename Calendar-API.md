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
- 캘린더 생성 실패

```
{
	"message" : "fail"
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
- 캘린더 삭제 실패

```
{
	"message" : "fail"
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
        "updateCalName" : "변경할 프로젝트 명",
        "calContent" : "변경할 프로젝트 내용",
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
- 캘린더 수정 실패

```
{
	"message" : "fail"
}
```
## 4. Calendar 전체 조회(사이드바에 나오는 사용자의 전체 공유 캘린더 정보)

메소드|경로|API
----|----|----
POST|/readAllCal|캘린더 전체 조회

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	없음(토큰으로 id값을 이용해서 사용자가 가지고 있는 공유캘린더를 가져오기때문에 요청바디 내용이 없음)
}
```

**응답 바디**

- 캘린더 조회 성공

```
{
    "data": [
        {
            "id": "12123f",
            "cid": "5",
            "calName": "졸2프",
            "calContent": "asdf",
            "userCount": 0,
            "img_url": "asdf",
            "updateCalName": null
        },
        {
            "id": "123123",
            "cid": "12",
            "calName": "새로운졸프",
            "calContent": null,
            "userCount": 0,
            "img_url": null,
            "updateCalName": null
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