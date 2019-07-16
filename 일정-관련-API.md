## 3. 일정 전체 검색

메소드|경로|API
----|----|----
POST|/showAllSche|일정 전체 검색

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"cid" : "해당 달력 id 주면 됩니다."
}
```

**응답 바디**

- 일전 전체 검색 성공

```
{
    "data": [
        {
            "cid": "11",
            "sid": "11",
            "title": "11",
            "sContent": "11",
            "startDate": "11",
            "startTime": "11",
            "endDate": "11",
            "endTime": "11",
            "area": "11"
        },
        {
            "cid": "11",
            "sid": "12",
            "title": "22",
            "sContent": "11",
            "startDate": "11",
            "startTime": "11",
            "endDate": "11",
            "endTime": "11",
            "area": "11"
        }
    ],
    "message": "success"
}

```


- 해당 달력에 일정이 없을시( default 값들로 view 구성해야함.)

```
{
	"message" : "no schedule"
}
```