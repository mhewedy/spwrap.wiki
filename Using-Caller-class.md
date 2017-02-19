```java
Integer custId = caller.call("create_customer", 
			params(of("abdullah", VARCHAR), of("mohammad", VARCHAR)), // IN params
			paramTypes(INTEGER),  // OUT params
			result -> result.getInt(1));  //the mapping function
```
