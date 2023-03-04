## APPROVAL

### 🙍approval 변경 : `PUT/approval/:{appEmpNo}&:{docNO}`

### _**request**_

```sh
  {
       "approval" : "0"  //승인 여부
   }
```
### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": [
	             {
		      "approvalNo" : "2"            // 결재 번호
                      "levelno"    : "10"           // 결재단계번호
                      "approval"   : "0"            // 바뀐 승인여부 
                      "createdAt"  : "2023-04-01",  // 승인 날짜
	             },
	           ]
}
```


<br>
<br>

***