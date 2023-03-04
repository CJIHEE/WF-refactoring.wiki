
## DOCUMENT 

### 🙍document 작성전 결재라인 조회 : `POST/document/empApprovalLine`

### _**request**_

```sh
  {
    "docEmpNO" : "1"                     // 작성자 사원 번호
    "deptNo" : "101",                    // 부서(팀)번호
   }
```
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
                      "position" : "팀장"      // 직책
	             },
	             {
		      "level " : "1"           // 결제 단계
                      "docEmpNo" : "15"        // 사원 번호
                      "name" : "조재윤"        // 사원명 
                      "deptName" : "개발1팀",  // 부서명 
                      "position" : "부서장"     // 직책

	             }

	           ]
}
```


<br>
<br>

***

### 🙍document 작성 : `POST/document`

### _**request**_

```sh
  {
 
    "docEmpNO" : "1"                     // 작성자 사원 번호
    "subject"  : "결재"                  // 기안 제목
    "contents" : "결재 올립니다",        // 기안 내용
    "dDay"     : "2023-04-03"            // 기한 마감 날짜

   }
```
### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": {
                       "docNo"    : "3"                     // 문서 번호
                       "docEmpNO" : "1"                     // 작성자 사원 번호
                       "subject"  : "결재"                  // 기안 제목
                       "contents" : "결재 올립니다",        // 기안 내용
                       "dDay"     : "2023-04-03"            // 기한 마감 날짜
                       "createdAt" : "2023-03-19"           // 작성일
                       "modificationday" : "2023-03-19"     // 수정일
	           }
}
```


<br>
<br>

***

### 🙍document 조회 : `GET/document/:{docNo}`

### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": {
                       "docNo"    : "3"                     // 문서 번호
                       "docEmpNO" : "1"                     // 작성자 사원 번호
                       "name"     : "최지희"                // 작성자 이름
                       "subject"  : "결재"                  // 기안 제목
                       "contents" : "결재 올립니다",        // 기안 내용
                       "dDay"     : "2023-04-03"            // 기한 마감 날짜
                       "createdAt" : "2023-03-19"           // 작성일
                       "modificationday" : "2023-03-19"     // 수정일
	           }
}
```


