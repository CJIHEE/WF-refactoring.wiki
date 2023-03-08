## APPROVAL

### 🙍document 작성전 결재라인 조회 : `GET/approvals`
### _**request**_
**param : empNo**

### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": [
	             {
		      "level " : "2"           // 결제 단계
                      "EmpNo" : "10"           //  사원 번호
                      "name" : "최지희"        // 사원명 
                      "deptName" : "개발1팀",  // 부서명
                      "position" : "CHIEF"      // 직책 ( enums : EMPLOYEE,CHIEF,DIRECTOR,PRESIDENT )
	             },
	             {
		      "level " : "1"           // 결제 단계
                      "docEmpNo" : "15"        // 사원 번호
                      "name" : "조재윤"        // 사원명 
                      "deptName" : "개발1팀",  // 부서명 
                      "position" : "DIRECTOR"     // 직책

	             }

	           ]
}
```


<br>
<br>

***


### 🙍approval 변경 : `PUT/approvals/:{appNo}`

### _**request**_

```sh
  {
       "approval" : "APPROVAL"  //승인 여부 ( enums : APPROVAL,RETURNED,WAITING )
   }
```
### response

```sh
{
	"code": 200,
	"message": "ok",
}
```


<br>
<br>

***