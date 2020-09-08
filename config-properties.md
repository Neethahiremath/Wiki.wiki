Hibernate properties:

spring.jpa.properties.hibernate.generate_statistics=true
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.cache.use_second_level_cache=false

yml config for adding profiles:

---

spring:
    profiles: abc

kafka:
     topic: topic-name
---

spring:
    profiles: def

kafka:
    topic: topic-name
      