# Shalendar API

## 1. Comment 작성

메소드|경로|API
----|----|----
POST|/createComments|댓글 작성

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"cid" : "캘린더id값",
	"sid" : "일정id값",
        "comments":"댓글 내용"
}
```

**응답 바디**

- 댓글 작성 성공

```
{
	"message" : "success"
}
```
- 댓글 작성 실패

```
{
	"message" : "fail"
}
```
## 2. Comment 삭제

메소드|경로|API
----|----|----
POST|/deleteComments|댓글 삭제

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"cid" : "캘린더id값",
        "sid" : "일정id값",
        "commentNum" : "대상 댓글 id값(댓글조회시 받은 정보,고유값)"
}
```

**응답 바디**

- 댓글 삭제 성공

```
{
	"message" : "success"
}
```
- 댓글 삭제 실패

```
{
	"message" : "fail"
}
```
## 3. Comment 수정

메소드|경로|API
----|----|----
POST|/updateComments|댓글 수정

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"cid" : "대상 캘린더id값",
        "sid" : "대상 일정id값",
        "comments" : "변경할 댓글 내용",
        "commentNum" : "대상 댓글 id값(댓글조회시 받은 정보,고유값)"
}
```

**응답 바디**

- 댓글 수정 성공

```
{
	"message" : "success"
}
```
- 댓글 수정 실패

```
{
	"message" : "fail"
}
```
## 4. 댓글 전체 조회

메소드|경로|API
----|----|----
POST|/readComments|댓글 전체 조회(하나의 일정에서)

**요청 헤더**

```
Content-Type: application/json
Authorization: token
```

**요청 바디**

```
{
	"cid" : "대상 캘린더id값",
        "sid" : "대상 일정id값"
}
```

**응답 바디**

- 댓글 조회 성공

```
{
    "data": [
        {
            "commentNum": 1,
            "comments": "ee",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-03 08:33:00.0"
        },
        {
            "commentNum": 1,
            "comments": "eerr",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-03 08:33:00.0"
        },
        {
            "commentNum": 1,
            "comments": "eqqwe",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-03 08:33:00.0"
        },
        {
            "commentNum": 1,
            "comments": "e12",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-03 08:33:00.0"
        },
        {
            "commentNum": 0,
            "comments": "hihi",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-29 19:04:36.0"
        },
        {
            "commentNum": 0,
            "comments": "hihi@@",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-29 19:09:19.0"
        },
        {
            "commentNum": 0,
            "comments": "hihi@@!!!!",
            "cid": "2",
            "sid": "20",
            "id": "1234",
            "rdate": "2019-07-29 19:09:23.0"
        }
    ],
    "message": "success"
}
```
- 댓글 조회 실패

```
{
    "message": "fail"
}
```

## 5. 게시판 초기화면

메소드|경로|API
----|----|----
POST|/initBoard|게시판 초기화면

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"cid": "2"
}
```

**응답 바디**

- 해당 게시판 부여 (해당 달력에 일정이 있을시 message는 success)

```
{
    "sharePeopleNum": 2,
    "shareUserData": [
        {
            "id": "213",
            "pw": null,
            "userName": "ab",
            "img_url": "bb"
        },
        {
            "id": "1234",
            "pw": null,
            "userName": "1234",
            "img_url": null
        },
  
    ],
    "calendarData": {
        "id": null,
        "cid": null,
        "calName": "졸업프로젝트",
        "calContent": "쉘린더 프로젝트",
        "userCount": 0,
        "img_url": "exampleImage.jpg"
    },
    "scheduleData": [
        {
            "id": null,
            "cid": 2,
            "sid": 18,
            "title": "graduation@@",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": null,
            "cid": 2,
            "sid": 19,
            "title": "graduation@@",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": null,
            "cid": 2,
            "sid": 20,
            "title": "gra",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 5
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 21,
            "title": "test",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 4
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 22,
            "title": "test2",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 23,
            "title": "test3",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 24,
            "title": "te",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        }
    ],
    "message": "success"
}

```


- 해당 게시판 부여 (해당 달력에 일정이 있을시 message는 no schedule)

```
{
	 "sharePeopleNum": 2,
    "shareUserData": [
        {
            "id": "213",
            "pw": null,
            "userName": "ab",
            "img_url": "bb"
        },
        {
            "id": "1234",
            "pw": null,
            "userName": "1234",
            "img_url": null
        },
  
    ],
    "calendarData": {
        "id": null,
        "cid": null,
        "calName": "졸업프로젝트",
        "calContent": "쉘린더 프로젝트",
        "userCount": 0,
        "img_url": "exampleImage.jpg"
    },
    "scheduleData": [
        {
            "id": null,
            "cid": 2,
            "sid": 18,
            "title": "graduation@@",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": null,
            "cid": 2,
            "sid": 19,
            "title": "graduation@@",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": null,
            "cid": 2,
            "sid": 20,
            "title": "gra",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 5
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 21,
            "title": "test",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 4
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 22,
            "title": "test2",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 23,
            "title": "test3",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        },
        {
            "id": "1234",
            "cid": 2,
            "sid": 24,
            "title": "te",
            "sContent": "dddddd",
            "startDate": "2019-07-16",
            "startTime": "11-11-11",
            "endDate": "2019-07-16",
            "endTime": "22-22-22",
            "area": "ilsan",
            "numOfComments": 0
        }
    ],
    "message": "no schedule"
}
```

