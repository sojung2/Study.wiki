![스크린샷 2023-06-11 오후 11.46.31.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bdcfa95d-9526-46de-82c5-cda373aa2aca/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.46.31.png)

- JDBC : 자바 언어로 데이터베이스와 통신 하기 위한 라이브러리, 자바가 데이터베이스와 통신하고 데이터를 검색, 삽입, 갱신, 삭제하는 등의 작업을 수행할 수 있도록 도와줌.
- DriverManger : JDBC 드라이버 호출(가져옴),  데이터베이스와의 연결을 수행하는 데 필요, DriverManager는 드라이버를 로드하여 애플리케이션에서 사용할 수 있도록 준비
- Connectoin : DB와 연결하기 위한 인터페이스, 데이터베이스에 접속하고, 연결을 유지와 해제 등 연결과 관련된 기능을 수행하며, 데이터를 전송할 수 있습니다. 연결된 후에는 Statement, PreparedStatement, CallableStatement 등을 사용하여 SQL문을 보낼 수 있다.
    - Statement / PreparedStatement / CallableStatement (SQL을 보내기 위한 통로)
        - Statement : SQl을 보내기 위한 통로. 인자(변수)가 없음. 이를 사용하여 단순한 SQL문을 실행할 수 있다.
        - PreparedStatement : Statement와 동일한데 차이점은 인자(변수)값으로 SQL을 받기 때문에 특정한 SQL에 대한 통로라고 생각하면 된다. 인자로 받은 SQL문은 실행 시에 동적으로 값을 채워서 실행할 수 있다.
        - CallableStatement : PL/SQL을 호출할 때 사용, 장 프로시저나 함수의 이름과 인자 값을 설정하여 호출할 수 있고, 실행 결과를 받을 수도 있다.
- ResultSet : SQL문의 결과를 저장하는 객체, SELECT 문을 실행한 후에 결과를 받아와서 ResultSet 객체에 저장합니다. 이 객체를 사용하여 결과를 탐색하고 필요한 데이터를 가져올 수 있습니다. ResultSet을 통해 데이터베이스에서 검색한 결과를 자바 애플리케이션에서 활용한다.

![스크린샷 2023-06-11 오후 11.07.44.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/51122823-e444-49e7-8daa-c69fde5d62ec/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-06-11_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.07.44.png)

### **Statement와 Prepared Statement**

- SQL문을 실행할 수 있는 객체
- 가장 큰 차이점은 캐시 사용 여부

**2) Statement**

```java
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection con = DriverManager.getConnection(...);
String sqlstr = "SELECT name, memo FROM TABLE WHERE name = " + num
Statement stmt = con.credateStatement();
ResultSet rst = stmt.executeQuery(sqlstr);
```

- 쿼리문을 수행할 때마다 SQL 실행 단계 1) ~ 3)의 과정을 거침
- SQL문을 수행하는 과정에서 매번 컴파일을 하게 때문에 성능상 이슈 발생
- 실행되는 SQL 문을 확인 가능

**3) Prepared Statement**

```java
String sqlstr = "SELECT name, memo FROM TABLE WHERE num = ?"
PreparedStatement stmt = conn.preparedStatement();
stmt.setInt(1, num);
ResultSet rst = stmt.executeQuery(sqlstr);
```

- 컴파일이 미리 되어있기 때문에 Statement에 비해 좋은 성능
- 특수 문자를 자동으로 파싱해주기 때문에 SQL Injection 같은 공격을 막을 수 있음
- '?' 부분에만 변화를 주어 쿼리문을 수행하므로 실행되는 SQL문을 파악하기 어려움

**4) Prepared Statement를 사용해야하는 경우**

(1) 사용자 입력값으로 쿼리문을 실행하는 경우

- 특수 기호가 들어오더라도 알아서 파싱해주므로 이로인한 에러를 막을 수 있음

(2) 쿼리 반복 수행 작업일 경우

**5) Statement를 사용해야하는 경우**

(1) Dynamic SQL

- 매번 조건절이 틀려지게 되므로, 캐싱의 장점을 잃어버림