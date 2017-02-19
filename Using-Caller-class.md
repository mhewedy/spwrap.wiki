```java
Integer custId = caller.call("create_customer", 
			params(of("abdullah", VARCHAR), of("mohammad", VARCHAR)), 
			paramTypes(INTEGER), 
			result -> result.getInt(1));  //java 8 lambda expression
```
