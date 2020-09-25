RibbonClient
spring config server 
sleuth
zipkin
zuul api
eureka naming server 
hystrix
spring cloud bus 
dev tools

Spring Cloud Config Server
FeignClient
Ribbon
Eureka naming server
Zuul API Gateway
Distributed Tracing
SpringCloudSleuth
Distributed Tracing with Zipkin / ELK
Using RabbitMQ(Need Erlang for installing RabbitMQ)
SpringCloudBus
Hystrix
 

 

http://localhost:8888/limits-service/default
http://localhost:8888/limits-service/qa
http://localhost:8888/limits-service/dev

 

 

 

http://localhost:8080/limits
http://localhost:8081/limits

 

 

 

http://localhost:8000/currency-exchange/from/USD/to/INR

 

 

 

http://localhost:8100/currency-converter/from/USD/to/INR/quantity/1000
http://localhost:8100/currency-converter-feign/from/EUR/to/INR/quantity/10

 

 

 


http://localhost:8000/h2-console

 

 

 

http://localhost:8761/

 

 

 


http://localhost:8765/currency-exchange-service/currency-exchange/from/EUR/to/INR
http://localhost:8765/currency-conversion-service/currency-converter-feign/from/AUD/to/INR/quantity/100
 
http://localhost:9411/
 
 

 

http://localhost:8080/refresh            for springboot 1.x
http://localhost:8080/actuator/refresh   for springboot 2.x+(We will get resource not found for springboot 2.x so enable all actuator urls with management.endpoints.web.exposure.include=*) 
if you get authorization error then add below one to properties file:
management.security.enabled=false

 

 

 

issue is we need to hit each and every endpoint to refresh configuration. to overcome it we need to use springcloudbus

 

 

 

SpringCloudBus with rabbitmq(amqp protocal) /  kafka

 

 

 

http://localhost:8080/bus/refresh  springboot1.x
http://localhost:8080/actuator/bus-refresh  springboot2.x+

 

 

 

FaultTolerance of Microservice with Hystrix providing default behaviour instead of failing entire microservice chain
We need to implement fault tolerance in microservices as there is a reple effact as if one microservice fails it fails for other microservice also.

 

 
http://localhost:8080/fault-tolerance-example
 
https://zipkin.io/pages/quickstart