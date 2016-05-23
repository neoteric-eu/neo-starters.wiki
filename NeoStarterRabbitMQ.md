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

Using @RabbitEntity class is matched by annotation value ("User" in example) and class name & path is irrelevant


## Retry policies

By default message is redelivered twice (received 3 times in total). Delay between redelivered can be specified with config variable "neostarter.rabbitmq.retryMessageTT" (in milis, by default 15 minutes). After that message goes to dle exachange named: "dle-$your_exchange-name" i.e. for exchange 'user-created' message will go to 'dle-user-created'.

## Examples

~~~~
@Service
public class JobOfferPublisher {

    private static final Logger LOG = LoggerFactory.getLogger(JobOfferPublisher.class);
    private static final String EXCHANGE_NAME = "jobOffer";
    private static final String ROUTING_KEY = "jobOffer.created";


    private final TracedRabbitTemplate rabbitTemplate;

    @Autowired
    public JobOfferPublisher(TracedRabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void publish(JobOffer jobOffer) {
        LOG.info("Publishing JobOffer: {}", jobOffer);
        ResourceEvent resourceEvent = ResourceEvent.builder()
                .appCode("SKILLHUNT")
                .sourceObject(jobOffer)
                .type("JobOffer")
                .build();
        LOG.info("Converted JobOffer to ResourceEvent: {}", resourceEvent);
        rabbitTemplate.sendJson(EXCHANGE_NAME, ROUTING_KEY, resourceEvent);
    }
}
~~~~
B2