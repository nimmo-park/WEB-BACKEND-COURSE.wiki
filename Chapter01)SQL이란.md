## SQL(Structured Query Language)

* SQL은 데이터를 보다 쉽게 검색하고 추가, 삭제, 수정 같은 조작을 할 수 있도록 고안된 컴퓨터 언어입니다.
* 관계형 데이터베이스에서 데이터를 조작하고 쿼리하는 표준 수단입니다.
* DML (Data Manipulation Language): 데이터를 조작하기 위해 사용합니다.
* INSERT, UPDATE, DELETE, SELECT 등이 여기에 해당합니다.
* DDL (Data Definition Language): 데이터베이스의 스키마를 정의하거나 조작하기 위해 사용합니다.
* CREATE, DROP, ALTER 등이 여기에 해당합니다.
* DCL (Data Control Language) : 데이터를 제어하는 언어입니다.
* 권한을 관리하고, 테이터의 보안, 무결성 등을 정의합니다.
* GRANT, REVOKE 등이 여기에 해당합니다.

접속 명령어 : mysql -uroot -p <br/>
(Mac의 경우에는 패스워드가 초기에 없다.)<br/>
접속명령어 입력 후에도 반응이 없으면 아래 명령어로 mysql 실행 시키기<br/>
명령어 brew services start mysql<br/>

데이터베이스 생성하기
명령어 : create database DB이름;<br/>

프로젝트 실습 디비이름 -> connectdb로 생성<br/>
명령어 : create database connectdb;<br/>

### Database 사용자 생성과 권한 주기
Database를 생성했다면, 해당 데이터베이스를 사용하는 계정을 생성해야 합니다.<br/>
또한, 해당 계정이 데이터베이스를 이용할 수 있는 권한을 줘야 합니다.<br/>
아래와 같은 명령을 이용해서 사용자 생성과 권한을 줄 수 있습니다.<br/>
db이름 뒤의 * 는 모든 권한을 의미한다.<br/>
@’%’는 어떤 클라이언트에서든 접근 가능하다는 의미이고, @’localhost’는 해당 컴퓨터에서만 접근 가능하다는 의미입니다.<br/>
flush privileges는 DBMS에게 적용을 하라는 의미입니다.<br/>
해당 명령을 반드시 실행해줘야 합니다.<br/>


