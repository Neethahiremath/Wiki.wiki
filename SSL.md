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


for cassandra :

files can be placed in application or in vault 
if you place in vault, u need to place it base64 encoded string and read that string from vault path.
convert that encoded string back to jks.file


while creating session use ssl and in json files you can add the ssl engine factory 


```


@Bean(name = "cassandraSessionBean")
	public DseSession session() throws NoSuchAlgorithmException, KeyManagementException {
		SSLContext sslcontext = SSLContext.getInstance("TLS");
		sslcontext.init(null, null, null);
		decodeFileFromBase64(SSLEncodedStr());

		return DseSession.builder()
				.withSslContext(sslcontext)
				.withAuthCredentials(username, password)
				.withConfigLoader(driverConfigLoader()).build();
	}

```


```

private static void decodeBase64(String string) {
		try {
			byte[] decodedBytes;
			FileOutputStream fop;
			decodedBytes = Base64.getDecoder().decode(string);
			File file = new File("/app/cassandra/ssl/truststore.jks");

			if (file.createNewFile()) {
				log.debug("JKS File is created!");
			} else {
				log.debug("JKS file already exists.");
			}

			fop = new FileOutputStream(file);
			fop.write(decodedBytes);
			fop.flush();
			fop.close();

			if (file.exists()) {
				log.debug("JKS file created and decoded base64 value");
			} else {
				log.debug("File Doesn't exist");
			}
		} catch (Exception e) {
			log.error("Error while writing SSL certificate to pod as .jks file {} ",
					e.getMessage());
		}
	}


```

```


@Bean
	public DriverConfigLoader driverConfigLoader() {
		File file = null;
		boolean fileReadable = true;
		try {
			file = ResourceUtils.getFile(filePath);
			fileReadable = file.canRead();
			log.info("Cassandra Json config file readable {} from file system {}", fileReadable,file);
		} catch (FileNotFoundException ex) {
			log.info("File doesNot exists in /app/config {},exception:", file, ex);
		}
		if (fileReadable && file!= null) {
			return DseDriverConfigLoader.fromFile(file);
		} else {
			return DseDriverConfigLoader.fromClasspath(filePath);
		}
	}

```

filepath is where u have cassandra json file 