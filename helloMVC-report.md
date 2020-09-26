Welcome to the helloMVC wiki!

# 과제1 : MVC 패턴을 이용한 회원가입과 로그인 기능 구현하기

## java Resource

### controller

**1. Dologin.java<br>**
아이디와 패스워드를 post 방식으로 값을 입력받아 함수를 통해 로그인 성공유무를 판단하고, <br>
성공했을 시 page ="/view/loginSuccess.jsp"; 페이지로 이동<br>
실패했을 시 page ="/view/loginFail.jsp"; 페이지로 이동<br><br>

**2. Home.java<br>**
원하는 action 값을 받아 hello.jsp, loginForm.jsp, registerForm.jsp 중 하나로 페이지 이동<br><br>

**3. DoRegister.java<br>**
String id = request.getParameter("id");<br>
String password = request.getParameter("password");<br>
String name = request.getParameter("name");<br>
String gender = request.getParameter("gender");<br>
String email = request.getParameter("email");<br>


registerForm.jsp 에서 위코드와 같은 값들을 받은 후 customer 객체를 생성한 후
addCustomer 메소드로 customer 객체를 만듦<br><br>


### model

**1. Customer.java<br>**
lombok을 이용하여 customer의 멤버 변수에 대해 get/set


### service

**1. CustomerService.java<br>**
customer의 정보들을 hashmap으로 customers에 저장
customer을 추가하는 addCustomer
id와 password의 값이 존재하는 동일한 객체의 값라면 customer 리턴 / 아니라면 null


***

## view
**1. help.jsp<br>**
도움말 페이지<br>

**2. loginFail.jsp<br>**
로그인 실패를 알려주는 페이지<br>

**3. loginForm.jsp<br>**
로그인 폼 창. post 방식으로 id와 password값을 DoLogin.java에 전송<br>
 
**4. loginSuccess.jsp<br>**
로그인 성공을 알리는 페이지. 로그인 한 사용자의 정보를 나타냄<br>

**5. registerForm.jsp<br>**
로그인을 하기 위한 회원가입 폼 창. 새로운 customer 객체의 id, password, email, name, gender 정보를 입력받는다.<br>

**6. registerSuccess.jsp<br>**
회원가입 성공을 알려주는 페이지. index.jsp로 이동할 수 있음<br>

**7. error.jsp<br>**
예외의 action값에 대한 에러 페이지를 나타냄<br>