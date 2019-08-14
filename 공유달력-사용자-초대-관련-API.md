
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
