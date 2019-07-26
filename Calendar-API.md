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
	"file" : "image.jpg",
	"dto"	: {
					"calName": "abc",
					"calContent": "this is abc.",
										
				}
	
}
```

**요청 바디**

```
form-data
------------------
Key   |  Value
------|------------
file    이미지.jpg
dto     생성할 캘린더정보.json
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
	"cid" : "제공받은 프로젝트 cid"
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
	"cid" : "대상 프로젝트 cid",
        "calName" : "변경할 프로젝트 명",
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
POST|/readAllCal|캘린더 전체 조회(캘린더 정보(data), 캘린더 사용자들 정보(data2)순서대로 )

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
            "id": "123123",
            "cid": "11",
            "calName": "123123",
            "calContent": "쉘린더 프로젝트555",
            "userCount": 0,
            "img_url": "exampleIma5555ge.jpg"
        },
        {
            "id": "123123",
            "cid": "12",
            "calName": "마지막",
            "calContent": "마지막 프로젝트",
            "userCount": 0,
            "img_url": "마지막.jpg"
        }
    ],
    "data2": [
        [
            {
                "id": "123123",
                "pw": "123123",
                "userName": "123123",
                "img_url": "이거로 변경"
            },
            {
                "id": "asdf",
                "pw": "asdf",
                "userName": "asdf",
                "img_url": "이거로 변경"
            }
        ],
        [
            {
                "id": "123123",
                "pw": "123123",
                "userName": "123123",
                "img_url": "이거로 변경"
            },
            {
                "id": "asdf",
                "pw": "asdf",
                "userName": "asdf",
                "img_url": "이거로 변경"
            }
        ]
    ],
    "message": "success"
```
- 캘린더 조회 실패

```
{
    "message": "fail"
}
```