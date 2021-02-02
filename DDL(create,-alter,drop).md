### 데이터 정의어
* create table 테이블명 (
* 필드명1 타입 [null |not null][default][auto_increment]
* primary key (필드명)
* );
* 데이터 형 외에도 속성값의 빈 값 허용 여부는 null 또는 not null로설정
* default 키워드와 함께 입력하지 않았을때의 초기값을 지정할 수 있다.
* 입력하지 않고 자동으로 1씩증가하는 번호를 위해서 아용되는 것이 auto_incrementdlek.

### [컬럼추가]
* alter table 테이블명
* alter add 필드명 타입 [null|not null][default][auto_increment];
* ex ) alter table book add author varchar(20);

### [컬럼삭제]
* alter table 테이블명;
* drop 필드명;
* ex) alter table book drop author;

### [컬럼수정]
* alter table 테이블명
* change 필드명 새필드명 타입 [null|not null][default][auto_increment];
* change 키워드를 사용하고 칼럼을 새롭게 재정의(이름부터 속성까지 전부)
* ex) alter table employee2 change depths dept_no int(11);

### [테이블이름변경]
* alter table 테이블명 rename 변경이름
* ex)alter table employee2 rename employee3;

### [테이블 삭제]
* drop table 테이블이름;
* 제약조건이 있을 경우에는 drop table 명령으로도 테이블이 삭제되지 않을 수 있다.
* 위의 경우에는 테이블을 생성한 반대 순서로 삭제를 해야합니다.
* 외래키 연관되어 있으므로 삭제가 단일로는 되지 않는다.