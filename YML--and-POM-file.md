```

management:
    endpoints:
        web:
            base-path: /actuator
            exposure:
                include: ["configprops", "env", "metrics", "prometheus", "health", "info", "threaddump"]
    info:
        git:
            mode: full
    metrics:
        enabled: true
        export:
            prometheus:
                enabled: true
        web:
            server:
                auto-time-requests: false
        distribution:
            percentiles:
                all: 0.9, 0.95, 0.99
    prometheus:
        enabled: true
    server:
        port: ${server.port}


spring:
    application:
        name: service
    thymeleaf:
        mode: HTML
    devtools:
        restart:
            enabled: true
        livereload:
            enabled: false
    sleuth:
        opentracing:
            enabled: true
        trace-id128: true
        sampler:
            probability: 0.1 #Default. Change to 1.0(meaning 100%) for local setup
server:
    servlet:
        context-path: /service
        session:
            cookie:
                http-only: true
    port: 8081

health-check:
    path: /healthcheck


feign:
    client:
        config:
            default:
                connectTimeout: 60000
                readTimeout: 10000

```
