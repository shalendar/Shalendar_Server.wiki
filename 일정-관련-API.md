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
	"cid" : 해당 달력 cid 주면 됩니다.  (int 형이니 주의)
}
```

**응답 바디**

- 일전 전체 검색 성공

```
{
    "data": [
        {
            "cid": 11,
            "sid": 11,
            "title": "11",
            "sContent": "11",
            "startDate": "11",
            "startTime": "11",
            "endDate": "11",
            "endTime": "11",
            "area": "11"
        },
        {
            "cid": 11,
            "sid": 12,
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


## 4. 일정 상세 검색

메소드|경로|API
----|----|----
POST|/showSche|일정 상세 검색

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"sid" : 해당 달력 sid 주면 됩니다. (int 형이니 주의)
}
```

**응답 바디**

- 일전 상세 검색 성공

```
{
    "data": {
        "cid": 11,
        "sid": 12,
        "title": "22",
        "sContent": "11",
        "startDate": "11",
        "startTime": "11",
        "endDate": "11",
        "endTime": "11",
        "area": "11"
    },
    "message": "success"
}

```


- 해당 일정 sid 값이 없을시 (즉 잘못된 sid 값을 줄 경우)

```
{
	"message" : "no schedule"
}
```


## 5. 일정 추가

메소드|경로|API
----|----|----
POST|/createSche|일정 추가

**요청 헤더**

```
Content-Type: application/json
Authorization: token

```

**요청 바디**

```
{
	"cid":1,  // 일정을 추가할 달력의 값 int 주의
	"title":"graduation@@",
	"sContent":"dddddd",
	"startDate":"2019-07-16",
	"startTime":"11-11-11",
	"endDate":"2019-07-16",
	"endTime":"22-22-22",
	"area":"ilsan"
	
}
```

**응답 바디**

- 일정 추가 성공

```
{
    "message": "success"
}

```


- 일정 추가 실패 

```
{
	"message" : "fail"
}
```
## 6. 일정 수정

메소드|경로|API
----|----|----
POST|/updateSche|일정 수정

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	
	"sid":12, //수정할 일정의 sid (int 주의)
	"title":"graduation@@",
	"sContent":"dddddd",
	"startDate":"2019-07-16",
	"startTime":"11-11-11",
	"endDate":"2019-07-16",
	"endTime":"22-22-22",
	"area":"ilsan"
}
```

**응답 바디**

- 일정 수정 성공

```
{
    "message": "success"
}

```


- 일정 수정 실패 

```
{
	"message" : "fail"
}
```

## 7. 일정 삭제

메소드|경로|API
----|----|----
POST|/deleteSche|일정 삭제

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"sid":11 //삭제할 일정의 sid (int 주의)
}
```

**응답 바디**

- 일정 삭제 성공

```
{
    "message": "success"
}

```


- 일정 삭제 실패 

```
{
	"message" : "fail"
}
```


## 8. 일정 검색

메소드|경로|API
----|----|----
POST|/searchSche|일정 검색

**요청 헤더**

```
Content-Type: application/json
Authorization: token

```

**요청 바디**

```
{
	"titel": "검색할 titel"
}
```

**응답 바디**

- 일정 검색 성공

```
{
    "data": [
      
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
            "area": "ilsan"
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
            "area": "ilsan"
        },

    ],
    "message": "success"
}

```


- 해당 일정 없을 시 

```
{
	"message" : "no schedule"
}
```
