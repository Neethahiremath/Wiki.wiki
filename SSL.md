if you want to apply ssl to kafka 
**********************************

place the certs in application under resources 
add command to copy those files to /app folder from docker 

```

COPY src/main/resources/ssl/env/* /app/ssl/env/
COPY src/main/resources/ssl/env/* /app/ssl/env/
```
env can be dev,stage and prod 


add config in kafka config while producing and consuming 

```

private Properties getDefaultProperties() {
    Properties props = new Properties();
    props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, String.join(",", bootstrapServers));
    props.put(ProducerConfig.ACKS_CONFIG, acks);
    props.put(ProducerConfig.RETRIES_CONFIG, retries);
    props.put(ProducerConfig.BATCH_SIZE_CONFIG, batchSize);
    props.put(ProducerConfig.LINGER_MS_CONFIG, lingerMs);
    props.put(ProducerConfig.BUFFER_MEMORY_CONFIG, bufferMemory);
    props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, keySerializer);
    props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, valueSerializer);
    props.put(ProducerConfig.INTERCEPTOR_CLASSES_CONFIG, interceptorClasses);
    setupSsl(props);
    return props;
  }


  private void setupSsl(final Properties props) {
    if (sslEnabled) {
      props.put(CommonClientConfigs.SECURITY_PROTOCOL_CONFIG, sslSecurityProtocol);
      props.put(SslConfigs.SSL_TRUSTSTORE_LOCATION_CONFIG, location);
      props.put(SslConfigs.SSL_TRUSTSTORE_PASSWORD_CONFIG, password);
      props.put("ssl.endpoint.identification.algorithm", StringUtils.EMPTY);
      props.put("confluent.monitoring.interceptor.security.protocol", sslSecurityProtocol);
      props.put("confluent.monitoring.interceptor.ssl.truststore.location", location);
      props.put("confluent.monitoring.interceptor.ssl.truststore.password", password);
    }
  }

```

in yml add those new ssl related fields 

```

kafka:
    producer:
        topicname: topicname
        bootstrap-servers: localhost:9092
        acks: all
        batch-size: 16384
        buffer-memory: 33554432
        key-serializer:  org.apache.kafka.common.serialization.StringSerializer
        value-serializer: org.apache.kafka.common.serialization.StringSerializer
        linger-ms: 1
        retries: 0
        interceptor-classes: io.confluent.monitoring.clients.interceptor.MonitoringProducerInterceptor
        ssl-enabled: true
        ssl-security-protocol: SSL
        ssl-truststore-location: src/main/resources/ssl/env/truststore.jks
        ssl-truststore-password: ****
    consumer:
        bootstrap-servers: localhost:9092
        topic: topic
        auto-commit-interval-ms: 500
        auto-offset-reset: earliest
        enable-auto-commit: true
        session-timeout-ms: 10000
        max-poll-records: 200
        max-poll-interval: 3000000
        group-id: group-id
        concurrency: 1
        ssl-enabled: false
        ssl-security-protocol: SSL
        ssl-truststore-location: src/main/resources/ssl/env/truststore.jks
        ssl-truststore-password: ****

```