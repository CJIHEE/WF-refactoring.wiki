
## EMPLOYEE 
### 🙍employee 등록 : `POST/employees`

### _**request**_

```sh
  {

    "email" : "chlwlgml121@naver.com",   // 아이디
    "password" : "1234" ,                // 비밀번호
    "deptNo" : "101",                    // 부서(팀)번호
    "name" : "chlwlgml",                 // 이름
    "gender" : "MALE",                   // 성별 (enums : MALE,FEMALE )
    "addr" : "seoul",                    // 주소
    "position" : "EMPLOYEE"              // 직책  ( enums : EMPLOYEE,CHIEF,DIRECTOR,PRESIDENT )
    "phone" : "01098212345"              // 핸드폰 번호
    "hireDate" : "2022-03-04"            // 입사일
    "empStatus" : "EMPLOYMENT"           // 재직 여부 (enums :   EMPLOYMENT,LEAVE,RETIREMENT  )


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


### 🙍employee 전체 조회 :  `GET/employees`

### _**request**_
**param : currentPageNo, pageSize, sortBy, email**

### response

```sh

{
	"code": 200,
	"message": "ok",
	"result":[ {
 	             "total" : "20"                        //총 페이지수
 	           },
 	           {
		    "email" : "chlwlgml121@naver.com",    //아이디
                    "deptNo" : "101",                     // 부서(팀)번호
                    "deptName" : "101",                   //부서(팀)명
                    "name" : "chlwlgml",                  //이름
                    "position" : "EMPLOYEE"               // 직책 
                    "addr" : "seoul",                     // 주소
                    "phone" : "01098212345"               // 핸드폰 번호
                    "hireDate" : "2022-03-04"             // 입사일
                    "empStatus" : "EMPLOYMENT"            // 재직 여부
	           },
	           {
		    "email" : "ewjrkwe201@naver.com",     //아이디
                    "deptNo" : "105",                     // 부서(팀)번호
                    "deptName" : "110",                   //부서(팀)명
                    "name" : "jin",                       //이름
                    "position" : "EMPLOYEE"               // 직책 
                    "addr" : "seoul",                     // 주소
                    "phone" : "01032342341"               // 핸드폰 번호
                    "hireDate" : "2020-07-18"             // 입사일
                    "empStatus" : "EMPLOYMENT"            // 재직 여부
	           }
	         ]
}

```

<br>
<br>

***
### 🙍employee 특정 사원 조회 :  `GET/employees/:{empNo}`

### response

```sh

{
	"code": 200,
	"message": "ok",
	"result":[ 
 	           {
		    "email" : "chlwlgml121@naver.com",    //아이디
                    "deptNo" : "101",                     // 부서(팀)번호
                    "deptName" : "101",                   //부서(팀)명
                    "name" : "chlwlgml",                  //이름
                    "position" : "EMPLOYEE"               // 직책 
                    "addr" : "seoul",                     // 주소
                    "phone" : "01098212345"               // 핸드폰 번호
                    "hireDate" : "2022-03-04"             // 입사일
                    "empStatus" : "EMPLOYMENT"            // 재직 여부
	           }
	         ]
}

```

<br>
<br>

***
### 🙍employee 이름으로 조회 :  `GET/employees/{:email}`   
//일부 메일이 같은 경우 리스트로

### _**request**_
**param : currentPageNo, pageSize, sortBy**

### response

```sh

{
	"code": 200,
	"message": "ok",
	"result": [
		    {
		    "email" : "chlwlgml121@naver.com",    //아이디
                    "deptNo" : "101",                     // 부서(팀)번호
                    "deptName" : "101",                   //부서(팀)명
                    "name" : "chlwlgml",                  //이름
                    "position" : "EMPLOYEE"               // 직책 
                    "addr" : "seoul",                     // 주소
                    "phone" : "01098212345"               // 핸드폰 번호
                    "hireDate" : "2022-03-04"            // 입사일
                    "empStatus" : "EMPLOYMENT"           // 재직 여부
                    "total" : "1"                        //총 페이지수
	           }
                   ]
}



```

<br>
<br>

***
### 🙍employee 수정 :  `PUT/employees/{:empNo}`

### request

```sh
{
    "deptNo" : "101",                    // 부서(팀)번호
    "addr" : "seoul",                    // 주소
    "position" : "DIRECTOR"              // 직책
    "phone" : "01098212345"              // 핸드폰 번호
    "retirementDate" : "2023-05-03       // 퇴직일
    "empStatus" : "LEAVE"                // 재직 여부

}
```

### response
```sh
{
	"code": 200,
	"message": "ok"

}
```

