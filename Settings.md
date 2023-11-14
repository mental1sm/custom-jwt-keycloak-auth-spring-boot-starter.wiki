Welcome to the custom-jwt-keycloak-auth-spring-boot-starter wiki!
Here the first steps to include starter after installation.

Firstly, create the classes that implements interfaces TokenAuthDTO and TokenRegistrationDTO:
```java
@Data
public class ConcreteTokenAuthDTO implements TokenAuthDTO {
    private String username;
    private String password;
}
```

```java
@Data
public class ConcreteRegistrationAuthDTO implements TokenRegistrationDTO {
    private String username;
    private String email;
    private String password;
}
```

