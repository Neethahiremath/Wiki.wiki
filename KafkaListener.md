create a class to listen to topic 

```
@Component
@Getter
@Setter
@Slf4j
public class Consumer {

  @Autowired
  public Consumer() {
  }

  @PostConstruct
  public void init() {
   // if any on load required
  }

  @KafkaListener(
      topics = {"${kafka.topic}"},
      groupId = "${kafka.group-id}")
  void eventListener(ConsumerRecord<String, String> record) {
    try {
  // convert the record to suitable pojo and process it 
 // gson.fromJson(record, Entity.class); 
    } catch (Exception exception) {
      log.error(
          "An Exception occurred while processing an event from topic:{}, partition:{}, Offset:{} value:{} exception : {}",
          record.topic(),
          record.partition(),
          record.offset(),
          record.value(),
          exception);
    }
  }
```