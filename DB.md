DB

### 데이터베이스 목록확인
명령어 : show databases;

참고사항 : [mysql 8 버전부터 다른 명령어 때문에 아래 명령어를 사용해서 사용자 권한 및 비밀번호 설정]<br>

***명령어 <br>
### 권한 및 비밀번호 관련 명령어 : grant all privileges on connectdb.*to connectuser@'%' identified by 'connect123!@#';<br>
mysql> CREATE USER 'connectuser'@'%' IDENTIFIED BY 'connect123!@#';<br>
mysql> grant all privileges on connectdb.* to connectuser@'%';<br>
mysql> flush privileges;<br>

### 데이터베이스 접속
명령어 : mysql - h호스트명 - uDB계정명 -p 데이터베이스이름 <br>
ex) mysql - h127.0.0.1 - uconnectuser -p connected [엔터] <br>
(위의 명령어로 접속시에는 생성당시에는 root 계정으로 생성되므로 exit 으로 빠져나온 후 다시 입력해서 진행하기) <br>

### 디비에서 키워드와 약속된 언어는 대소문자를 구분하지 않는다.

### 쿼리문에서 수식을 통해서 계산도 가능하다.

### 여러문장을 한줄에 붙여서 사용이 가능하다.
예시 ) select version(); select now();

