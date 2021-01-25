### 데이터 조작어의 종류

## 데이터 조작어는 모두 동사로 시작
* SELECT - 검색
* INSERT - 등록
* UPDATE - 수정
* DELETE - 삭제

## 기본구조
* SELECT(DISTINC) 컬럼명(ALIAS) FROM 테이블명 ; 


### SELECT 구문 예제(특정 칼럼 검색)
* SELECT 뒤에 컬럼을 콤마(,)로 구별해서 나열
* **검색하기전에 DESC 명령어로 테이블 구조를 파악한다.**
* ex)DESC DEPARTMENT;

### SELECT 구문 예제 -> 컬럼의 합성(Concatenation)
* 문자열 결합 함수 concat 사용
* ex) 사번과 부서번호를 하나의 컬럼으로 출력(concat)
* SELECT concat(empno,'-',deptno) as '사번-부서번호' from employee;

### SELECT 구문 예제 -> 중복행의 제거 (DISTINCT)
* 중복되는 행이 출력되는 경우, DISTINCT 키워드로 중복을 제거한다.

### ORDER BY
* EX) select * from department order by name desc;(내림차순)
* EX) select * from department order by name ASC;(올림차순)