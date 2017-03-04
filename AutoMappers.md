`spwrap` is not a mapping literary, it allow you to easily and simply call stored procedures but delegate mapping the result set and output parameters to you.

However, `spring-jdbc` and apache `commons-dbutil` provides mapping result sets into custom domain object. 
`spwrap` will depend on either of these libraries to provide auto-mapping for the result set (output parameters are not supported).

So, if your project `classpath` has either of these libraries (precedence for `spring-jdbc`), so you can use the annotation `@AutoMapper` that will delegate the mapping to either `spring-jdbc` or `commons-dbutil`

Example:

AutoCustomer is a regular java domain object:
```java
public class Customer {
    private Integer id;
    private String firstname, lastname;

    public String getFirstname() {
        return firstname;
    }

    public void setFirstname(String firstname) {
        this.firstname = firstname;
    }

    public String getLastname() {
        return lastname;
    }

    public void setLastname(String lastname) {
        this.lastname = lastname;
    }
}
```

And you can define your DAO method like:

```java
@AutoMapper
@StoredProc("list_customers")
List<Customer> listCustomers3();
```

>**NOTE**: This code will throws `CallException` if `spwrap` couldn't find either `spring-jdbc` or `commons-dbutils` on classpath

>**NOTE**: You don't need to tell `spwrap` how to map the result set into your `Customer` object.

>**NOTE**: From spring docs about `BeanPropertyRowMapper ` "Please note that this class is designed to provide convenience rather than high performance. For best performance, consider using a custom RowMapper implementation."

>**NOTE**: `@AutoMapper`s cannot mixed with regular `@Mapper`s or `@Scalar`s, in fact the there cannot mixed with each other.

So, it is always better to use your [custom Mappers](https://github.com/mhewedy/spwrap/wiki/Mappers) for better performance and more control.