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
            "id": "jacob456@hanmail.net",
            "cid": 3,
            "sid": 2,
            "title": "교수님 미팅",
            "sContent": "2학기 졸프 준비 시작 및 어플 점검",
            "startDate": "2019-09-09 18:00:00.0",
            "endDate": "2019-09-09 19:00:00.0",
            "area": "상명대학교 제1공학관 G205",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/e22e9aec-46e4-43f8-a72c-c213ec0b61b1_20190910_134322.jpg",
            "userName": "고진권",
            "numOfComments": 1
        },
        {
            "id": "jacob456@hanmail.net",
            "cid": 3,
            "sid": 6,
            "title": "안드로이드 최종점검",
            "sContent": "안드로이드 최종점검",
            "startDate": "2019-09-10 14:00:00.0",
            "endDate": "2019-09-11 22:00:00.0",
            "area": "상명대 도서관",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/e22e9aec-46e4-43f8-a72c-c213ec0b61b1_20190910_134322.jpg",
            "userName": "고진권",
            "numOfComments": 0
        },
        {
            "id": "parksorry@gmail.com",
            "cid": 3,
            "sid": 9,
            "title": "안드로이드 디자인",
            "sContent": "최종 디자인 마무리",
            "startDate": "2019-09-13 11:00:00.0",
            "endDate": "2019-09-13 16:00:00.0",
            "area": "상명대학교 도서관 리라",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/ab4267a1-9a05-4fb1-9c47-381eb7959eb3_1424879490837.jpeg",
            "userName": "박지상",
            "numOfComments": 0
        },
        {
            "id": "jacob456@hanmail.net",
            "cid": 3,
            "sid": 3,
            "title": "최종발표 준비",
            "sContent": "PPT제작 및 시연영상제작",
            "startDate": "2019-09-16 18:00:00.0",
            "endDate": "2019-09-16 20:00:00.0",
            "area": "제1공학관 G201",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/e22e9aec-46e4-43f8-a72c-c213ec0b61b1_20190910_134322.jpg",
            "userName": "고진권",
            "numOfComments": 0
        },
        {
            "id": "jacob456@hanmail.net",
            "cid": 3,
            "sid": 4,
            "title": "2019년 상명대학교 졸업프로젝트 최종발표",
            "sContent": "최종발표",
            "startDate": "2019-09-23 18:00:00.0",
            "endDate": "2019-09-24 22:00:00.0",
            "area": "제1공학관 G207",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/e22e9aec-46e4-43f8-a72c-c213ec0b61b1_20190910_134322.jpg",
            "userName": "고진권",
            "numOfComments": 0
        },
        {
            "id": "jacob456@hanmail.net",
            "cid": 3,
            "sid": 5,
            "title": "마인드 팀 회식",
            "sContent": "졸프 완수 기념 회식",
            "startDate": "2019-09-24 21:00:00.0",
            "endDate": "2019-09-24 23:00:00.0",
            "area": "청학동",
            "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/e22e9aec-46e4-43f8-a72c-c213ec0b61b1_20190910_134322.jpg",
            "userName": "고진권",
            "numOfComments": 0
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
	"sid" : "해당 달력 sid 주면 됩니다."
}
```

**응답 바디**

- 일전 상세 검색 성공

```
{
    "data": {
        "id": "MIND@gmail.com",
        "cid": 1,
        "sid": 1,
        "title": "밥주기",
        "sContent": "사료주기",
        "startDate": "2019-09-10 11:20:00.0",
        "endDate": "2019-09-10 17:06:00.0",
        "area": "집",
        "img_url": "https://shalendarmind.s3.ap-northeast-2.amazonaws.com/profileImage/2019/09/10/7169cfcb-d396-4c49-a78b-2fdeeefb4d8b_20190910_144942.jpg",
        "userName": "Psj",
        "numOfComments": 0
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
	"cid":2,
	"title":"t@@",
	"sContent":"dddddd",
	"startDate":"2019-07-03 01:18:00",
	"endDate":"2019-08-04 06:10:00",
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
	"startDate":"2019-07-03 01:18:00",
	"endDate":"2019-08-04 06:10:00",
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
## 9. 일정 추천

메소드|경로|API
----|----|----
POST|/recommendSche|일정 추천

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"cid":2,
	"startDate":"2019-09-03 15:00:00"
}
```

**응답 바디**

- 일정 추천 성공

```
{
    "data": [
        "0:00 ~ 11:00",
        "12:40 ~ 15:00",
        "22:10 ~ 0:00"
    ],
    "message": "success"
}
```


- 추천 일정 없을 시 

```
{
	"message" : "null"
}
```

