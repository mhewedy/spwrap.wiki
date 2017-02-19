```java
Integer custId = caller.call("create_customer", 
			params(of("abdullah", VARCHAR), of("mohammad", VARCHAR)), // list of input parameters values and types
			paramTypes(INTEGER),  // list of output parameter types
			result -> result.getInt(1));  //the mapping function of the output parameters (in java 8 syntax)
```
