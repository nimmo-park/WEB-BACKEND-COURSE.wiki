## JDBC(Java Database Connectivity)정의
* 자바를 이용한 데이터베이스 접속과 SQL문장의 실행, 그리고 실행결과로 얻어진 데이터의 핸들리을 제공하는 방법과 절차에 관한 규약
* 자바 프로그램내에서 SQL문을 실행하기 위한 자바API
* SQL과 프로그래밍 언어의 통합 접근 중 한 형태

## JAVA는 표준 인터페이스인 JDBC API를 제공

## 데이터베이스 벤더, 또는 기타 써드파티에서는 JDBC 인터페이스를 구현한 Driver를 제공한다.

## 개요 - 환경구성
1. JDK 설치
2. JDBC 드라이버 설치
* maven에 다음과 같은 의존성을 추가한다. MySQL사이트에서 다운로드 한다. 

***
<dependency>   
  <groupId>mysql</groupId>   
       <artifactId>mysql-connector-java</artifactId>
       <version>5.1.45</version>
</dependency>
***

## JDBC 사용 - 단계별 정리
* JDBC를 이요한 프로그래밍 방법
1. 1단계 import java.sql.*;
2. 2단계 드라이버를 로드한다.
3. 3단계 Connection 객체를 생성한다.
4. 4단계 Statement 객체를 생성 및 질의수행
5. 5단계 SQL문에 결과물이 있다면 ResultSet(insert, update,delete) 객체를 생성한다.
6. 6단계 모든 객체를 닫는다.

## JDBC 클래스의 생성관계
* DriverManager를 이용해서 Connection 인스턴스를 얻는다.
* Connection을 통해서 Statement를 얻는다.
* Statement를 이용해서 ResultSet을 얻는다.
순서 : DriverManager -> Connection -> Statement -> ResultSet


