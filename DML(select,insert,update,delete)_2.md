### SELECT 구문 예제 (특정 행 검색 - where절)
## 산술비교 연산자
* select name, hiredate from employee where hiredate < '1981-01-01';

## 논리연산자
* select name, deptno from employee where deptno = 30;

## IN키워드
* select * from employee where deptno in(10,30);

## 논리연산자를 사용한 쿼리
* select * from employee where deptno = 10 or deptno = 30;

## LIKE 키워드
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

## Substring->인덱스가 1번인 경우가 많다. 자바는 0부터 시작
* select substring('Happy Day',3,2);

## LPAD,RPAD
* select LPAD('hi',5,'?'),LPAD('Joe',7,'*');

## 공백제거
* TRIM,LTRIM,RTRIM
* select LTRIM('hello'),RTRIM('hello ');

## 절대값 적용
* ABS(x) : X의 절대값을 구한다.
* select ABS(2),ABS(-2);

## 나눈 나머지의 값
* MOD(n,m) % : n을 m으로 나눈 나머지의 값을 출력한다.
* select mod(234,10),253%7,MOD(29,9);

## 기타 SELECT 구문정리
* SELECT 구문(함수의 사용)
* FLOOR(x) : x보다 크지 않은 가장 큰 정수를 반환합니다. BIGINT로 자동 변환합니다.
* CEILING(x) : x보다 작지 않은 가장 작은 정수를 반환합니다.
* ROUND(x) : x에 가장 근접한 정수를 반환합니다.
* POW(x,y) POWER(x,y) : x의 y 제곱 승을 반환합니다.
* GREATEST(x,y,...) : 가장 큰 값을 반환합니다.
* LEAST(x,y,...) : 가장 작은 값을 반환합니다.
* CURDATE(),CURRENT_DATE : 오늘 날짜를 YYYY-MM-DD나 YYYYMMDD 형식으로 반환합니다.
* CURTIME(), CURRENT_TIME : 현재 시각을 HH:MM:SS나 HHMMSS 형식으로 반환합니다.
* NOW(), SYSDATE() , CURRENT_TIMESTAMP : 오늘 현시각을 YYYY-MM-DD HH:MM:SS나 YYYYMMDDHHMMSS 형식으로 반환합니다. 
* DATE_FORMAT(date,format) : 입력된 date를 format 형식으로 반환합니다.
* PERIOD_DIFF(p1,p2) : YYMM이나 YYYYMM으로 표기되는 p1과 p2의 차이 개월을 반환합니다.
