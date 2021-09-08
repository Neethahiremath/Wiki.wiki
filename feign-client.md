
consider you want to call this URL:

http://localhost:8080/test

in yml u have 

```
config:
    url: http://localhost:8080/test

```


add below dependency in pom 


```
 <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
            <version>2.1.1.RELEASE</version>
 </dependency>
```

add @EnableFeignClients to main class

create  interface client with @FeignClient annotation 

```

@FeignClient(name = "Client", url = "${config.url}")
public interface Client {

    @PostMapping(value = "/postTest")
    ResponseEntity<Object> testPost(@RequestBody Request request);

    @GetMapping(value = "/testGet")
    String get();

}

```

use this client in service class or anywhere by @autowiring the Client class


```

Client.testPost(Request.builder().build());

```