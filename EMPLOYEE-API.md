
## EMPLOYEE 
### 🙍employee 등록 : `POST/employee`

### _**request**_



```sh
  {

    "emial" : "chlwlgml121@naver.com",   // 아이디
    "password" : "1234" ,                // 비밀번호
    "deptNo" : "101",                    // 부서(팀)번호
    "name" : "chlwlgml",                 // 이름
    "gender" : "MALE",                   // 성별
    "addr" : "seoul",                    // 주소
    "position" : "사원"                  // 직책
    "phone" : "01098212345"              // 핸드폰 번호
    "hiredate" : "2022-03-04"            // 입사일
    "emp_status" : "1"                   // 재직 여부


   }
```
### response

```sh
{
	"code": 200,
	"message": "ok",
	"result": {
		    "emial" : "chlwlgml121@naver.com",   //아이디
                    "dept_name" : "101",                 //부서(팀)명
                    "name" : "chlwlgml",                 //이름
                    "position" : "사원"                  //직책
	           }
}
```


<br>
<br>

***


### 🙍employee 조회 :  `GET/employee/`

### response

```sh

{
	"code": 200,
	"message": "ok",
	"result": {
		    "emial" : "chlwlgml121@naver.com",    //아이디
                    "deptNo" : "101",                     // 부서(팀)번호
                    "deptName" : "101",                   //부서(팀)명
                    "name" : "chlwlgml",                  //이름
                    "position" : "사원"                   //직책
                     name" : "chlwlgml",                  // 이름  
                    "addr" : "seoul",                     // 주소
                    "position" : "사원"                   // 직책
                    "phone" : "01098212345"               // 핸드폰 번호
	           }
}

```

<br>
<br>

***
### 🙍employee 수정 :  `PUT/employee/{:empNo}`

### request

```sh
{
    "deptNo" : "101",                    // 부서(팀)번호
    "addr" : "seoul",                    // 주소
    "position" : "사원"                  // 직책
    "phone" : "01098212345"              // 핸드폰 번호
    "retirementDate" : "2023-05-03       // 퇴직일
    "empStatus" : "1"                    // 재직 여부

}
```

### response
```sh
{
	"code": 200,
	"message": "ok",
	"result": {
		    "emial" : "chlwlgml121@naver.com",   //아이디
                    "name" : "chlwlgml",                 // 이름
                    "dept_no" : "101",                   // 바뀐 부서(팀)번호
                    "addr" : "seoul",                    // 바뀐 주소
                    "position" : "사원"                  //  바뀐 직책
                    "phone" : "01098212345"              // 바뀐 핸드폰 번호
                    "retirementDate" : "2023-05-03       // 바뀐 퇴직일
                    "empStatus" : "1"                    // 바뀐 재직 여부
	           }
}
```

