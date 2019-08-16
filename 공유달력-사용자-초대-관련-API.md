
## 1.초대하기 API (push 알림 전송 )

메소드|경로|API
----|----|----
POST|/pushInvitation|초대하기 (push 알림 전송)

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디**

```
{
	"sender":"ko@",
	"receiver":[
			"goo",
			"goo2",
			"goo3"
		],
	"senderName":"진권",
	"sender_img":"abc.jpg",
	"cid":20,
	"cName":"졸프보이~"
}
```

**응답 바디**

- 초대 성공 

```
{
	"message" : "success"
}
```
- 초대 실패

```
{
	"message" : "fail"
}
```


## 2.초대현황 API (자신에게 온 초대 확인)

메소드|경로|API
----|----|----
POST|/showInvitation|초대현황

**요청 헤더**

```
Content-Type: application/json
Authorization : token

```

**요청 바디**

```
요청 바디 필요 없다.
```

**응답 바디**

- 초대 받은게 있을 시

```
{
    "invitation": [
        {
            "sender": "123",
            "receiver": "123123",
            "senderName": "aa",
            "sender_img": "bb",
            "cid": 1,
            "cName": "aa"
        },
        {
            "sender": "456",
            "receiver": "123123",
            "senderName": "aa",
            "sender_img": "bb",
            "cid": 1,
            "cName": "aa"
        },
        {
            "sender": "789",
            "receiver": "123123",
            "senderName": "aa",
            "sender_img": "bb",
            "cid": 1,
            "cName": "aa"
        }
    ],
    "message": "success"
}
```
- 초대 받은게 없을 시

```
{
	"message" : "nothing"
}
```

- error 

```
{
	"message" : "fail"
}
```




## 3.초대 수락/거절 API

메소드|경로|API
----|----|----
POST|/acceptInvitation|수락/거절 

**요청 헤더**

```
Content-Type: application/json

```

**요청 바디 (위의 초대 현황 api에서 받은 거에서 주면 된다.)** 

```
	"flag" : 1(수락시에) , 0 (거절시에) int 값으로 같이 넘겨 주기,
	"sender": "해당 초대 보낸 사람",
	"receiver": "초대 받은 사람 즉 자기 자신",
	"cid" : "달력  id"
```

**응답 바디**

- 초대 수락 완료 

```
{
	"message" : "accept"
}
```
- 초대 수락 실패 

```
{
	"message" : "fail"
}
```

- 초대 거절 성공 

```
{
	"message" : "reject"
}
```


