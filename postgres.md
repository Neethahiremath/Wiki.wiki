steps to connect postgres with spring application:

```
<dependency>
<groupId>org.postgresql</groupId>
<artifactId>postgresql</artifactId>
<scope>runtime</scope>
</dependency>
```

add the data source under application.yml

```
spring:
  application:
    name: postgres
  dataSource:
    initialization-mode: always
    url: jdbc:postgresql://localhost:5432/postgres
    username: postgres
  jpa:
    hibernate:
      ddl-auto: none
      show-sql: true
    properties:
      hibernate:
        temp:
          use_jdbc_metadata_defaults: false
        dialect: org.hibernate.dialect.PostgreSQLDialect

```

you can also mention profile based 

```
---
spring:
  profiles: dev
  datasource:
    url: jdbc:postgresql://URL:5432/omniavailability
    username: username

```

create a ConfigurationProperties for spring data source fields 
and bean for data Source

```
    @Bean
    @Primary
    public HikariDataSource dataSource() {

        return DataSourceBuilder.create()
                .type(HikariDataSource.class)
                .url(url)
                .username(username)
                .password(password)
                .build();
    } 
```


Update query using the repo:
    
```
@Modifying
@Transactional
@Query(value = "UPDATE db.animal  SET status = :status WHERE id= :id AND name= :name", nativeQuery = true)
public int updateRollOverStatus(@Param("id") String id,
                                 @Param("name") String name, @Param("status")Boolean status);
```




