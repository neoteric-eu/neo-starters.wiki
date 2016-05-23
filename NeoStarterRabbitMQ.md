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
### A

A1

## Header2

### B

B2