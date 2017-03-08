`JDBC` API Objects (`Connection`, `Statement` and `ResultSet`) can be configured via JDBC API.

However `spwrap` exposes 2 of these Objects (`Statement` and `ResultSet`), it is more convenient to set these configurations from one easy-to-access single place.

These configurations include:
* Connection:
 1. [~~Connection-level ResultSet Holdability~~](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#setHoldability-int-) (ResultSet Holdability should be enough)
 2. [Read Only](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#setReadOnly-boolean-)
 3. [Transaction Isolation](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#setTransactionIsolation-int-)

* Statement:
 1. [~~cursor Name~~](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setCursorName-java.lang.String-) (affects subsequent calls to `execute` which is not the case )
 2. [Fetch Direction](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setFetchDirection-int-)
 3. [Fetch Size](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setFetchSize-int-)
 4. [Max Field Size](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setMaxFieldSize-int-)
 5. [Max Rows](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setMaxRows-int-)
 6. [Query Timeout](https://docs.oracle.com/javase/8/docs/api/java/sql/Statement.html#setQueryTimeout-int-)

* ResultSet:
 1. [~~Fetch Direction~~](https://docs.oracle.com/javase/8/docs/api/java/sql/ResultSet.html#setFetchDirection-int-) (use of Statement object)
 2. [~~Fetch Size~~](https://docs.oracle.com/javase/8/docs/api/java/sql/ResultSet.html#setFetchSize-int-) (use of Statement object)
 3. [ResultSet Type](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#prepareCall-java.lang.String-int-int-int-)
 4. [ResultSet Concurrency](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#prepareCall-java.lang.String-int-int-int-)
 5. [ResultSet Holdability](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#prepareCall-java.lang.String-int-int-int-)

The configuration done via group on the stored procedure method in the DAO interface, Examples:

```java
@Statement(queryTimeout = 1)
@StoredProc
List<Customer> listCustomers();
```


```java
@Statement(queryTimeout = 1, fetchSize = 10)
@Connection(transactionIsolation = SERIALIZABLE)
@StoredProc
List<Customer> listCustomers();
```


```java
@Props(connection = @Connection(transactionIsolation = SERIALIZABLE),
       statement = @Statement(queryTimeout = 1, fetchSize = 10))
@StoredProc
List<Customer> listCustomers();
```


```java
@ResultSet(fetchSize = 200)
@StoredProc
List<Customer> listCustomers();
```

```java
@Props(connection = @Connection(transactionIsolation = SERIALIZABLE),
       statement = @Statement(queryTimeout = 1, maxRows = 10),
       resultSet = @ResultSet(fetchSize = Integer.MIN_VALUE))
@StoredProc
List<Customer> listCustomers();
```