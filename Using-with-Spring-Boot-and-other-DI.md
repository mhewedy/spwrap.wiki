> The page idea is mainly from `stored-procedure-proxy` framework here: https://github.com/marschall/stored-procedure-proxy/wiki/Object-Lifetime

When use with spring and other DI frameworks, it is suggested to **cache** the DAO interfaces, for example in Spring boot, register the DAO interface as a `Spring Bean`. 

The following code snippet from [demo project of spwrap with spring-boot](https://github.com/mhewedy/spwrap-examples/tree/master/spring-boot)

```java
@Configuration
public class Config {

    @Autowired
    private DataSource dataSource;

    @Bean
    public DAO dao(){
        return new DAO.Builder(dataSource)
                .config(new spwrap.Config().useStatusFields(false))
                .build();
    }

    @Bean
    public CustomerDAO customerDAO(DAO dao){
        return dao.create(CustomerDAO.class);
    }
}

```