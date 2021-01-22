DB

### [ 데이터베이스 목록확인 ]
* 명령어 : show databases;

* [ 참고사항 ]: [mysql 8 버전부터 다른 명령어 때문에 아래 명령어를 사용해서 사용자 권한 및 비밀번호 설정]<br>

* [ 권한 및 비밀번호 관련 명령어 ] : grant all privileges on connectdb.*to connectuser@'%' identified by 'connect123!@#';<br>
* mysql> CREATE USER 'connectuser'@'%' IDENTIFIED BY 'connect123!@#';<br>
* mysql> grant all privileges on connectdb.* to connectuser@'%';<br>
* mysql> flush privileges;<br>

### [ 데이터베이스 접속 ]
* 명령어 : mysql - h호스트명 - uDB계정명 -p 데이터베이스이름 <br>
* ex) mysql - h127.0.0.1 - uconnectuser -p connected [엔터] <br>
* (위의 명령어로 접속시에는 생성당시에는 root 계정으로 생성되므로 exit 으로 빠져나온 후 다시 입력해서 진행하기) <br>

### [ 데이터베이스 특징 ]
* 디비에서 키워드와 약속된 언어는 대소문자를 구분하지 않는다.
* 쿼리문에서 수식을 통해서 계산도 가능하다.
* ex) select pi/2 from table
* 여러문장을 한줄에 붙여서 사용이 가능하다.
* 각문장에 세미콜론만 (;)만 붙여주면된다.
* ex) select version(); select now();

* 하나의 SQL은 여러줄로 입력이 가능하다.-> 도중취소는 \c 입력하면 취소 된다.

### [ 사용하던 데이터베이스 변경하는 방법 ]
* ex) use database명
* 주의사항 : 존재하는 데이터베이스이며, 사용자가 접근 권한이 있는 사용자여야한다.

### [ 테이블의 구성요소 ]
* 테이블 : RDBMS의 기본 저장구조 한 개 이상의 컬럼과 0개 이상의 row로 구성
* 열(Column) : 테이블 상에서의 단일 종류의 데이터를 나타냄. 특정 데이터 타입 및 크기를 가지고 있습니다.
* 행(Row) : Column들의 값의 조합. 레코드라고 불림. 기본키(PK)에 의해 구분. 기본키는 중복을 허용하지 않으며 없어서는 안 됩니다.
* Field : Row와 Column의 교차점으로 Field는 데이터를 포함할 수 있고 없을 때는 NULL 값을 가지고 있습니다.

### [ 테이블 구조확인 명령어]
* desc table name
* describe table name