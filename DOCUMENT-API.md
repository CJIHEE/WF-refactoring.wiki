
## DOCUMENT 


### 🙍document 작성 : `POST/documents`

### _**request**_

```sh
  {
 
    "docEmpNo"   : "1"                     // 작성자 사원 번호
    "subject"    : "결재"                  // 기안 제목
    "contents"   : "결재 올립니다",        // 기안 내용
    "expiredAt"  : "2023-04-03"           // 기한 마감 날짜

   }
```
### response

```sh
{
	"code": 200,
	"message": "ok"
}
```


<br>
<br>

***

### 🙍document 조회 : `GET/documents/:{docNo}`

### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": {
                       "docNo"      : "3"                 // 문서 번호
                       "docEmpNo"   : "1"                 // 작성자 사원 번호
                       "name"       : "최지희"            // 작성자 이름
                       "subject"    : "결재"              // 기안 제목
                       "contents"   : "결재 올립니다",    // 기안 내용
                       "expiredAt"  : "2023-04-03"       // 기한 마감 날짜
                       "createdAt"  : "2023-03-19"       // 작성일
                       "modifiedAt" : "2023-03-19"       // 수정일
                       "complete"   : "false"            // 완료 여부
		       "approvals" : [
		       	       	      {
                      	       	       "level " : "2"           // 결제 단계
                      	       	       "EmpNo" : "10"           //  사원 번호
                     	       	       "name" : "최지희"        // 사원명 
                      	       	       "deptName" : "개발1팀",  // 부서명
                      	       	       "position" : "CHIEF"    // 직책 
                                                                           },

		      	       	      {
                      	       	       "level " : "1"              // 결제 단계
                      	       	       "docEmpNo" : "15"           // 사원 번호
                     	       	       "name" : "조재윤"           // 사원명 
                     	       	       "deptName" : "개발1팀",     // 부서명 
                   	       	       "position" : "DIRECTOR"    // 직책
	       	       	       	       	       	       	       	          }
                                       ]	       	       
	           }
}
```
<br>
<br>

***

### 🙍document 삭제 : `DELETE/documents/:{docNo}`

### response

```sh
{
	"code": 200,
	"message": "ok"
}
```
