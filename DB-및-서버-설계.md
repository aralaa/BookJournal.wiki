## 1. Database ERD
![bookjounal ERD](https://user-images.githubusercontent.com/35947974/78516331-18cc7700-77f4-11ea-89b2-49592daba75e.png) 
#### 참고사이트   
* [NoSQL과 SQL](https://siyoon210.tistory.com/130)  
* [MySQL과 MariaDB](https://sir.kr/cm_free/1489073)

## 2. Node.js
Node.js는 확장성 있는 네트워크 애플리케이션(특히 서버 사이드) 개발에 사용되는 소프트웨어 플랫폼이다.  
작성 언어로 자바스크립트를 활용하며 Non-blocking I/O와 단일 스레드 이벤트 루프를 통한 높은 처리 성능을 가지고 있다.  
내장 HTTP 서버 라이브러리를 포함하고 있어 웹 서버에서 아파치 등의 별도의 소프트웨어 없이 동작하는 것이 가능하며 이를 통해 웹 서버의 동작에 있어 더 많은 통제를 가능케 한다.

### 1) Blocking I/O 와 Non-Blocking I/O
* **쓰레드 기반 동기방식(Blocking I/O)**
  * 하나의 쓰레드가 request를 받으면 모든 처리가 완료될때까지 기다리다가 처리결과가 완료되면 다시 응답을 보냄
  * 기존 업무 처리가 완료되기 전에 또다른 request가 있으면 새로운 쓰레드가 업무를 처리함.
  * 동시 request가 많은 경우 많은 쓰레드가 필요하게 되어 서버 과부하

* **단일쓰레드 이벤트 루프 기반 비동기방식( Non-Blocking I/O)**
  * 하나의 쓰레드가 request를 받으면 바로 다음 처리에 요청을 보내놓고 다른 작업을 처리하다가 먼저 요청한 작업이 끝나면 이벤트를 받아서 응답을 보낸다.
  * 동시 request가 오더라도 처리가 완료될때까지 기다리지 않아도 되기 때문에 서버 부하가 적다.

### 2) 장단점
* JavaScript로 클라이언트와 서버단 로직을 처리할 수 있다.
* 이벤트기반 비동기방식이라 서버의 무리가 적다.
* npm을 통한 다양한 모듈이 제공되어 개발속도와 효율성이 향상된다.
* 이벤트 기반 비동기방식이라 서버 로직이 복잡한 경우 콜백함수의 늪에 빠질 수 있다.
* 단일쓰레드라서 하나의 작업 자체가 많이 걸리는 웹서비스에는 어울리지 않다.

### 3) BookJounal에 node.js를 사용한 이유
* BookJournal은 서버 로직이 복잡하지 않고 간단하기 때문에 node.js를 사용해도 된다고 판단

#### 참고사이트
* https://junspapa-itdev.tistory.com/3?category=781922

## 3. Express 웹 서버  
### 1) 정의 및 주요기능  
Express는 node.js의 웹 서비스를 만드는데 필요한 기능을 제공하는 프레임워크이다.

* **주요기능**
  * HTTP 통신 요청(Request; GET, POST, DELETE 등)에 대한 핸들러를 만든다.
  * 템플릿에 데이터를 넣어 응답(response)을 만들기 위해 view의 렌더링 엔진과 결합(integrate)한다. 
  * 접속을 위한 포트나 응답 렌더링을 위한 템플릿 위치같은 공통 웹 어플리케이션 세팅을 한다. 
  * 핸들링 파이프라인(reqest handling pipeline) 중 필요한 곳에 추가적인 미들웨어 처리 요청을 추가한다.

### 2) 기본 폴더 구조
* **conf** : DB 연결정보, API 키값 등 환경변수 정보 저장  
**public** : 정적 파일을 위한 폴더로서 자바스크립트 파일, 이미지 파일, CSS 등을 포함한다. 웹 URL의 루트폴더로 생각하면 된다.  
* **routes** : 라우팅을 위한 폴더이다. 라우팅 리소스 별로 모듈을 만들어 라우팅 로직을 구현한다. 클라이언트에서 요청별로 어떤 로직을 수행할지 정해놓은 파일이라고 생각하면 된다.  
* **views** : request 요청에 대한 로직을 처리한 후 클라이언트에 응답을 보낼 때 html 코드로 변환해서 반환하는 파일을 정의한 폴더  
* **app.js** : express 설정이 담겨있는 파일이다.  
* **package.json** : 프로그램 이름, 버전, 필요한 모듈 등 노드 프로그램의 정보를 기술한다.  

#### 참고사이트
* [Express](https://expressjs.com/ko/)  
* https://junspapa-itdev.tistory.com/7?category=781922  

## 4. REST API
### 1) REST 정의
* “Representational State Transfer” 의 약자
* 자원(resource)을 이름으로 구분하여 해당 자원의 상태를 주고 받는 모든 것을 의미한다.
* JSON 혹은 XML을 통해 데이터를 주고 받는 것이 일반적이다.
* REST는 기본적으로 웹의 기존 기술과 HTTP 프로토콜을 그대로 활용하기 때문에 웹의 장점을 최대한 활용할 수 있는 아키텍처 스타일이다.
* REST는 네트워크 상에서 Client와 Server 사이의 통신 방식 중 하나이다.  

### 2) REST API 특징
* REST 는 HTTP 표준을 기반으로 구현하기 때문에 HTTP를 지원하는 프로그램 언어로 클라이언트, 서버를 구현 할 수 있다.

### 3) 개념
* HTTP URI(Uniform Resource Identifier)를 통해 자원(Resource)을 명시하고, HTTP Method(POST, GET, PUT, DELETE)를 통해 해당 자원에 대한 CRUD Operation을 적용하는 것을 의미한다.
* 웹 사이트의 이미지, 텍스트, DB 내용 등의 모든 자원에 고유한 ID인 HTTP URI를 부여한다.
* CRUD Operation
  * Create : 생성(POST)
  * Read : 조회(GET)
  * Update : 수정(PUT)
  * Delete : 삭제(DELETE)
  * HEAD: header 정보 조회(HEAD)

#### 참고사이트
* [REST API 개념, 특징, 디자인 가이드](https://blog.naver.com/cjhol2107/221763094167)
* https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html

## 5. BookJournal REST API
* 로그인
* 회원가입
* 회원탈퇴
* 알라딘 API에서 책 검색
* 책 추가
* 책 목록 보기
* 책 삭제
* 독서노트 추가
* 독서노트 보기
* 독서노트 상태 수정
* 독서노트 삭제
* 독서노트 검색