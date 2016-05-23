# neo-starter-rabbitMQ

Enables and preconfigures RabbitMQ. Introduces @RabbitEntity and RetryPolicies for usability.

## @RabbitEntity

By deafult RabbitMQ is able to serialize/deserialize entities by their full name (package name with class name).
In microservices environment it would be annoying if classes would have to have same name & path in different projects, and for that reason @RabbitEntity annotation was introduced.

Example:
~~~~
@Value
@Builder(toBuilder = true)
@RabbitEntity("user")
@JsonDeserialize(builder = User.UserBuilder.class)
public class User{
    
    @JsonProperty("email)
    String email;

    @JsonPOJOBuilder(withPrefix = "")
    public static class UserBuilder{

         @JsonProperty("email)
         String email;
    }
}
~~~~

Using @RabbitEntity class is matched by annotation value ("User" in example) and class name & path is irrelevant. It's recommended to specify base project package to scan for @RabbitEntities (to not scan the whole class path). It can be specified with config value: "neostarter.rabbitmq.packagesToScan"


## Retry policies

By default message is redelivered twice (received 3 times in total). Delay between redelivered can be specified with config variable "neostarter.rabbitmq.retryMessageTT" (in milis, by default 15 minutes). After that message goes to dle exachange named: "dle-$your_exchange-name" i.e. for exchange 'user' message will go to 'dle-user'.

## Examples

###Publisher:
~~~~
@Service
public class UserPublisher {

    private static final Logger LOG = LoggerFactory.getLogger(UserPublisher.class);
    private static final String EXCHANGE_NAME = "user";
    private static final String ROUTING_KEY = "user.created";


    private final TracedRabbitTemplate rabbitTemplate;

    @Autowired
    public JobOfferPublisher(TracedRabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void publish(User user) {
        LOG.info("Publishing User : {}", user);
        rabbitTemplate.sendJson(EXCHANGE_NAME, ROUTING_KEY, user);
    }
}
~~~~

###Listener:
~~~~
@Service
public class CreatedUserListener {

    public static final String EXCHANGE_NAME = "user";
    public static final String QUEUE_NAME = "userNotifier";
    public static final String ROUTING_KEY = "user.created";

    private static final Logger LOG = LoggerFactory.getLogger(CreatedUserListener .class);

    private final CreatedUserHandler createdUserHandler;

    @Autowired
    public CreatedEventListener(CreatedUserHandler createdUserHandler) {
        this.createdUserHandler= createdUserHandler;
    }

    @RabbitListener(bindings = @QueueBinding(
            value = @Queue(value = QUEUE_NAME, durable = "true", exclusive = "false", autoDelete = "false"),
            exchange = @Exchange(value = EXCHANGE_NAME, type = ExchangeTypes.TOPIC, durable = "true", autoDelete = "false"),
            key = ROUTING_KEY))
    void handleMessage(User user) {
        LOG.info("New {} to process.", user);
        createdUserHandler.handle(user);
        LOG.info("{} processed successfully.", user);
    }

}
~~~~

###Config:
~~~~
spring:
  rabbitmq:
    port: 5672
    host: localhost
neostarter:
  rabbitmq:
    packagesToScan: com.neoteric.appName
    retryMessageTTL: 900000
~~~~