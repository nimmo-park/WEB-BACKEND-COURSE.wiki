### SELECT 구문 예제 (특정 행 검색 - where절)
* 산술비교 연산자
* select name, hiredate from employee where hiredate < '1981-01-01';

* 논리연산자
* select name, deptno from employee where deptno = 30;

* IN키워드
* select * from employee where deptno in(10,30);

* 논리연산자를 사용한 쿼리
* select * from employee where deptno = 10 or deptno = 30;

* LIKE 키워드
* 와일드 카드를 사용하여 특정문자를 포함한 값에 대한 조건을 처리
* %는 0에서부터 여러 개의 문자열을 나타낸다.
* _는 단 하나의 문자를 나타내는 와일드 카드이다.
* ex) select * from employee where name like '%A%';
* 반드시 두번째 글자가 'A'인 사람을 찾아준다.
* ex) select * from employee where name like '_A%';

### SELECT 구문 예제 (함수의 사용)
* SELECT UPPER('SEoul'),UCASE('Seoul');
* from 다음에 테이블이 없을 경우에는 테이블에서 조회 하는 것이 아니다.-> 오라클은 dual

* SELECT LOWER('SEoul');

* Substring->인덱스가 1번인 경우가 많다. 자바는 0부터 시작
* select substring('Happy Day',3,2);