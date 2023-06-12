
# ## 관계 데이터 모델

1. 관계 데이터 모델의 기본 개념

1. 정의 : 하나의 개체에 관한 데이터를 하나의 릴레이션(테이블)에 저장
2. 기본 용어

릴레이션 : 하나의 개체에 관한 데이터를 2차원의 테이블 구조로 저장

속성 (attribute) : 릴레이션의 column (파일 관리 시스템 관점에선 field 라고 함)

튜플 (tuple) : 릴레이션 row 	- (record)

도메인(domain) : 하나의 속성이 가질 수 있는 모든 값의 집합

- 이렇게 말하면 이해가 안가고 , 속성의 데이터 타입으로 정의한다고 말하면 이해가 감.
- Ex ) ‘20자리의 문자열 값’ 이라는 도메인

널 (null) : 속성 값을 아직 모르거나 해당 값이 없음

차수 (degree) : 하나의 릴레이션에서 속성의 전체 개수

카디널리티 (Cardinality) : 하나의 릴레이션에서 튜플의 전체 개수

1. 릴레이션의 스키마

스키마는 릴레이션의 논리적 구조로

릴레이션의 이름 + 릴레이션의 모든 속성 + 그 속성의 도메인으로 정의

Ex) 고객테이블 (id, name, age)

- **자주 변하지 않는 정적인 특징을 가짐**

1. 릴레이션의 인스턴스

어느 한 시점에 릴레이션에 존재하는 튜플들의 집합

- 어느 한 시점이라고 표현하는 이유는 튜플의 삽입/삭제/수정이 자주 발생하는 동적인 특징을 가지기 때문

실제 들어가있는 값.

1. 릴레이션의 특성
- 튜플의 유일성 : 하나의 릴레이션에는 동일한 튜플이 존재할 수 없다.
- 튜플의 무순서 : 튜플 순서 무의미 함.
- 속성의 무순서 : 속성 순서 무의미 함.
- 속성의 원자성 : 속성 값으로 원자값만 사용
- 원자성 : 한 속성에 다중값을 가지지 않는 것 Ex ) 이름 : 김채주, 김재주

### SQL

관리용 언어 

### DB

- 데이터저장창고
- ex) 유튜브영상, 인스타그램 사진, 댓글, 좋아요

### Table

- 데이터를 저장하는 틀
- 데이터의 저장단위 행(row) 열(column)

### CRUD

- 데이터생성 create
- 데이터조회 read, 데이터삭제 delete, 수정update

### Query

- 데이터베이스에 명령
- 키워드 table  어떤내용, 어떤타입으로 저장할건지

---

### SQL 기능에 따른 분류

1. 데이터 정의어 DDL 
- 테이블이나 관계 구조 생성하는데 사용
- 테이블 생성, 변경, 삭제 기능
Create / Alter / Drop / Truncate

1. 데이터 조작어 DML
- 테이블에 데이터를 검색하고 삽입 수정 삭제하는데 사용
- Insert / Select / Update / Delete

1. 데이터 제어어 DCL
- 데이터의 사용권한을 관리하는데 사용
- Grant / Revoke

### SQL 쿼리 작성 순서

1) **SELECT**

2) **FROM**

3) **JOIN**

4) **ON**

5) **WHERE**

6) **GROUP BY**

7) **HAVING**

8) **ORDER BY**

9) **LIMIT**

> Join을 하는 경우 WHERE은 JOIN ~ ON 뒤에 사용되니 주의하기.
> 

### SQL 쿼리 실행 순서

1) **FROM and JOIN**

2) **WHERE**

3) **GROUP BY**

4) **HAVING**

5) **SELECT**

6) **DISTINCT**

7) **ORDER BY**

8) **LIMIT / OFFSET**

![Image_2023-05-23 09_56_07.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2a26c304-20b0-4c1d-8e87-4bd8dce09325/Image_2023-05-23_09_56_07.png)

### 인덱스

- 찾아보기개념, 결과가 나오는 시간을 대폭 줄여준다.

```sql
CREATE INDEX idx_member_name ON member(member_name);
```

### 뷰

- 테이블과 거의 동일한 성격의 데이터베이스 개체
- 보안강화,

```sql
create view member_view
AS 
select * from member;

select*from member_view;
```

스토어드 프로시저 

```sql
DELIMITER //
CREATE PROCEDURE myProc()
begin 	
	select * from member where member_name = '나훈아';
    select * from product where product_name = '삼각김밥';
end //
delimiter ;

call myProc();
```

```sql
select phone 
from customer 
where name ="김연아";

#DISTINCT
#중복제거 
select distinct publisher
from book;

#BETWEEN AND
#가격이 10000원이상 20000원이하 도서 검색
select *
from book
where price between 10000 and 20000;

#IN
#출판사 굿스포츠, 대한미디어인 도서 가져오기 

select*
from book 
where publisher In('굿스포츠','대한미디어');

#NOT IN 
#출판사 굿스포츠, 대한미디어가 아닌  도서 가져오기 

select*
from book 
where publisher not In('굿스포츠','대한미디어');

#LIKE
#도서이름에 축구가 포함된 출판사 

select bookname, publisher 
from book 
where bookname like '%축구%';

# % : 0개 이상의 문자
# _ : 1개의 문자

#ORDER BY
#정렬

select * 
from book 
order by bookname; 

#도서를 가격순으로 검색, 가격이 같으면 이름순 검색 
#asc 오름차순, desc 내림차순

select * 
from book 
order by price, bookname asc;
-- asc 생략가능 

#DESC
#도서를 가격 내림차순으로 정렬  

select *
from book 
order by price desc, publisher asc;

```

<aside>
💡 숫자형함수

**Round (숫자, 남길 소수 자리수)**

Ex) round(38.52353, 3)  => 38.524    Ex) round(38.52353, 1)  => 38.5

Ex) round(38.52353)  => 39

**Truncate(숫자, ~이하로 버릴 자리) 반올림을 안하고 그냥 버림.**

Ex) Truncate(38.5235, 3) 	=>  38.523

Ex) Truncate(38.5235) 	=>  38

Ex) Truncate(38.5235, -1)  =>  30

</aside>

# 집계함수

> 집계 함수 Count, max, min, sum, avg
> 
> 
> 특징 : Null 값은 제외하고 계산함. Where 절에서 사용할 수 없고, select 이나 having 에서만 사용
> 

```sql
#SUM()
# book 테이블에 있는 도서의 총 금액  
# AS = 열에 이름 부여하는 별칭
select sum(price) as "합계"
from book;

#MIN 최소값, MAX 최대값, AVG 평균값
#price 가격기준으로 최대가격, 최소가격 출력 

#ROUND(값, 자리수) 괄호안에 실수 넣으면 소수점 반올림해서 표현

select min(price) as "최소값",
	   max(price) as "최대값",
	   round(avg(price),2) as "avg" -- 14450.00
       
from book;

#count
Count (*) => 전체 행 개수
Count(특정컬럼명) => 특정 컬럼을 기준으로 행을 세는데, 이때 특정 로우가 null 이면 그 행은 counting 되지 않는다.
즉 count(*) != count(나이컬럼)	(나이 컬럼이 널값을 가질 수 있다면..)
따라서 보통 기본키 속성이나 *로 count 함수를 사용.
```

# 날짜, 시간

```sql
-- 날짜, 시간 정보 저장하기 

# NOW() -> 현재 날짜, 시간 반환
#yyyy-mm-dd-hh:mm:ss 형태
select now() as 시간 ;

# curdate()날짜만 반환  
# yyyy-mm-dd
select curdate();

# curtime() 현재 시간만 반환 
select curtime();

#DATE()  전달받은 값에 해당하는 날짜정보 반환

#MONTH() 전달받은 값에서 '월' 값만 반환 0~12 값을 가짐 

#DAY() 전달받은 값에서 '일'값만 반환 0~31 값을 가짐 

#HOUR() 전달받은 값에서 '시간'값만 반환 0~23 사이 값을 가짐 

#minute() '분' 0~59

#second() '초' 0~59

select Date('2016-02-19 12:34:56'),
month('2016-02-19 12:34:56'),
DAY('2016-02-19 12:34:56'),
HOUR('2016-02-19 12:34:56'),
minute('2016-02-19 12:34:56'),
second('2016-02-19 12:34:56'),
monthname('2016-02-19 12:34:56'), 
dayname('2016-02-19 12:34:56'); -- 요일 

-- 연도별 , 월별, 주별 일수 

#dayofweek 해당 주에서 몇번째날인지 반환 

#일요일 = 1 토요일 = 7
select dayofweek('2021-05-23'),

# 해당월에서 몇번째 날인지 반환 0~31
dayofmonth('2021-05-23'),

#해당 연도에서 몇번째 날인지 반환 1~366
dayofyear('2021-05-23');

#DATEDIFF 두 개의 날짜 사이의 일수 차이를 계산하는 데 사용
datediff(end_date, start_date)
```

# 문자열함수

```sql
- 문자열 함수
select length('1234567');

- 문자열 결합
전달 받은 문자열을 모두 결합하여 하나의 문자열로 반환한다.
    
    문자열 중간에 null 이 하나라도 존재하면 결과 null 반환
    
    select Concat(A, B , C) => ABC  문자열 연결
    select concat('My',null,'No');
    

- 문자열 반복
select repeat("이것이",3);

- 문자열 뒤집기
select reverse("mysql");

- 문자열 검색
문자열이 특정 문자열에서 처음으로 나타나는 위치를 찾아서 해당위치 반환, 만약 값이 없으면 0반환
문자열 첫 인덱스 1부터 시작

- 중복되는 값이 있을 때 자리수를 지정
    
    select locate('abc', 'abcde');
    select locate('abc', 'abcdeadf', 4);
    
- 문자열 추출
LEFT RIGHT 함수는 전달받은 문자열의 왼쪽부터 개수만큼 문자반환
    
    select left("Mysql php html java",10);
    select right("Mysql php html java",10);
    
- 문자열 추출 (특정부분을 가져오기)
substring(문자열, 시작번호, 길이)

select substring('가나다라마바사',3,2);

- 문자열 구분자로 끊어서 가져오기
문자열에 음수도 집어넣으면 오른쪽부터 거꾸로 문자열 반환
select substring_index("[www.google.com](http://ww.google.com/)",'.',3);

- 대소문자 변경
select lower('ABCD'); --문자열 소문자로
select upper('ABBcccc'); --문자열 대문자로

- 문자열 대체
select replace('Mysql','My','Ms'); -- my를 ,ms 로 바꿔라

- 문자열 다듬기
특정 문자제거를 하거나 앞이나 뒤
기본설정 -> 양끝에 공백제거
select trim(' !!!!!mysql php html java!!!!! ');

- leading : 전달받은 문자 앞쪽제거
select trim(leading '!' from '!!!!!mysql php html java!!!!!');

- trailing : 전달받은 문자 뒤쪽 제거
select trim(trailing '!' from '!!!!!mysql php html java!!!!!');

- 데이터베이스끼리 관계성을 주기위해서 key 설정
기본키 or 대표키 (primary key)
ex)주민등록증 주민번호;
설정할 때 중복이 되면 안됨 (unique)
외래키 외부키 (foregin key) 테이블끼리 연결해서 사용하는내용

DATE_FORMAT(HIRE_YMD,'%Y-%m-%d') -- 2022-03-12
```

## **1) IFNULL(?, ?)**

**1. 컬럼이 NULL이면 0으로 치환하여 반환**

SELECT IFNULL(컬럼명, 0) FROM TEST ;

**2. 컬럼이 NULL이면 -- 으로 치환하여 반환**

SELECT IFNULL(컬럼명, '**--**') FROM TEST ;

## **2) IF()**

**1.  컬럼이 NULL일 경우 1을, NULL이 아닐때는 2를 return한다.**

IF(컬럼명 IS NULL, '1', '2') FROM 테이블명

## **3) NULLIF(?, ?)**

**1.  (전자== 후자) 의 결과가 false면 전자의 값을 return 하고,  true이면 NULL을 return 한다.**

SELECT NULLIF(1, 1) ;

- -> null 을 리턴한다.

SELECT NULLIF(1, 2) ;

- -> 1을 리턴한다.

# Primary key

> 기본키를 지정하는 키워드. **관계형 데이터베이스에서 조(레코드)의 식별자로 이용하기에 가장 적합한 것을 관계 (테이블)마다 단 한 설계자에 의해 선택, 정의된 후보 키**를 말한다.
> 

레코드의 저장 위치를 결정,유사한 레코드들끼리 묶어서 저장 모든 테이블에는 primary key가 있어야 하며, 오직 하나의 primary key만 존재할 수 있습니다

Primary key 컬럼은 반드시 NOT NULL로 정의

### Primary Key란?

- 유일(unique)하게 식별할수 있는 컬럼
- 주민번호, 제품번호, 사용자id 같은 각각을 구분하는 역할
- index의 일종으로 생각할 수 있음

### Primary Key가 꼭 있어야 하는 이유

1. 데이터 일관성을 유지하며

2. 데이터의 모호함을 제거

3. 중복 행으로 인한 데이터 꼬임 방지

4. 레코드 검색에서 빠르게 원하는 데이터를 찾을 수 있음

Primary Key 의 조건

1. 유일한 값을 가져야 한다.

2. Null 값을 가질 수 없다.

3. 변경될 수 있는 경우가 없어야 한다.

```sql

create table test(
id int primary key,
pw int not null
);
```

# Unique

> 대체키를 지정하는 키워드, 유일성을 가지며 기본키와 달리 null 값이 허용된다.
> 

# Foreign key

> 외래키 저장하는 키워드
> 

두 테이블을 서로 연결하는 데 사용되는 키이다.

외래키가 포함된 테이블을 자식 테이블이라고 하고 외래키 값을 제공하는 테이블을 부모 테이블이라한다.

1) 외래키 값은 **NULL**이거나 **부모 테이블의** **기본키 값**과 동일해야한다. (참조 무결성 제약조건)

2) 부모 테이블의 기본키(pk), 고유키(unique)를 외래키로 지정할 수 있다.

3) 부모 테이블의 기본키, 고유키가 여러개의 컬럼으로 이루어져 있다면 부모가 가진 기본키, 고유키 컬럼을 원하는 개수만큼 묶어서 외래키로 지정할 수 있다.

# JOIN

![화면 캡처 2023-05-31 094032.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/84c3b304-d681-4ce5-a9bb-da758a3a6d09/%ED%99%94%EB%A9%B4_%EC%BA%A1%EC%B2%98_2023-05-31_094032.png)

- inner join
    
    
- left join
좌측 테이블 데이터에 추가로 우측 정보 조인하는 문법
순서중요 (조인 순서에 따라 조회는 행과 구성등이 달라질 수 있다.)
첫번째의 테이블로 select 문에 가장 많은 열을 가져와야 할 테이블을 우선적으로 쓴다.
    
    좌측테이블을 기준으로 전부 가져온다. 우측테이블에는 조건이 맞는(해당하는값만 가져온다) 
    

- right join
우측 테이블 데이터에 추가로 왼쪽 정보를 조인하는 문법
    
    join을 할 때 데이터가 없으면 null이 채워진다.
    

- 3중 join
원하는 정보가 테이블 3개로 흩어졌을 때  outer join을 연속으로 3번 사용해도된다.

- Having
    
    분류된 그룹 중 특정조건을 만족하는 것만 가져오기 
    
    꼭 그룹화되어있어야한다. 
    
- limit
    
    조회 개수 제한하기. 
    
    정렬이랑 같이 많이 쓰인다. 
    
    가져올 레코드 수를 제한하는 것 
    

# 서브쿼리

쿼리 속에 다른쿼리

먼저 수행된 쿼리결과로 다시 쿼리를 수행할 때 사용.

자바의 상속개념과 비슷.

### 서브쿼리 실행순서

서브쿼리 실행 → 메인(부모) 쿼리 실행

서브쿼리 ( = 자식쿼리, 내부쿼리) - 메인쿼리 컬럼 사용가능

메인쿼리 ( = 부모쿼리, 외부쿼리) - 서브쿼리 컬럼 사용불가능

- select  > 스칼라 서브쿼리 - 하나의 컬럼처럼 사용 표현하는 용도
- from   > 인라인뷰 - 하나의 테이블처럼 사용
- where > 일반 서브쿼리 - 하나의 변수(상수처럼) 사용
- join

- 단일행 서브쿼리 => 비교연산자 사용 가능
- 다중행 서브쿼리 => 불가능. 아래 연산자 사용해야함. >> 값이 여러개일때

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5f1e97d4-3538-49ca-8d2e-a9acdd093eda/Untitled.png)



### 인라인뷰 inline view

- from 절에서 서브쿼리 사용할 때는 키워드 AS  파생테이블에 별칭을 정해줘야한다.
- 별칭을 달지 않으면 에러발생할 수 있음.

```sql
select EX1.name, EX1.salary
from (select *
		from employee as li
        where li.office_worker = '사원') as EX1;
```

### 스칼라 서브쿼리 (SCALAR SUBQUERY)

```sql
select name, salary, (
select
round(avg(salary),-1)
from employee) as '평균 급여'

from employee
where name = '정대리';
```