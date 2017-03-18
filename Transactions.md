Like [stored-procedure-proxy](https://github.com/marschall/stored-procedure-proxy/wiki/Transactions), `spwrap` provides no support for transactions, however it should not be that hard to do a simple implementation, but if transaction should be done, it is better to be DB-Level in the stored procedure code itself.

However, `spwrap` allow to pass other parameters to the JDBC Object like `fetch size`, `Transaction isolation`, 'Query Timeout` and more, see this wiki page about [Configuring JDBC Objects](https://github.com/mhewedy/spwrap/wiki/Configuring-JDBC-Objects).

## Spring Transactions

`spwrap` starting with version `0.0.18`, if a stored procedure call is a part of Spring framework transaction, then it will be affected by the commit/rollback and other attributes of the transaction.

Example:
```java
@Transactional
public void add2Suppliers(){
    final String supplierName = "Abdullah";

    supplierDAO.insertSupplier(supplierName);
	
    Supplier s2 = new Supplier();
    s2.setName(supplierName);
    supplierRepo.save(s2);
}
```

Suppose that, the supplier name column has a unique contraint, then the above code snippet will not cause any changes to the database at all. (the insertion happend by `supplierDAO.insertSupplier(supplierName)` will be rollbacked)

In version `0.0.17` and earlier, the call to `add2Suppliers` will insert a new row in the database as the result of calling `supplierDAO.insertSupplier(supplierName)`.

For a complete example showing how `spwrap` joining spring transactions, see https://github.com/mhewedy/spwrap-examples/tree/master/spring-boot-transactions-mysql