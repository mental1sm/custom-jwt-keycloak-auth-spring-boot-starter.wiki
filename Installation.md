Welcome to the custom-jwt-keycloak-auth-spring-boot-starter wiki!
Here the first steps to include starter after installation.

### Firstly, add new properties in your .properties or .yaml file
```
spring:
  custom-auth:
    server:
      client-id: <your client>
      client-secret: <your secret>
      token-url: https://<your url>/realms/website/protocol/openid-connect/token
      introspect-url: https://<your url>/realms/website/protocol/openid-connect/token/introspect
      admin-username: <your admin username>
      admin-password: <your password>
      admin-token-url: https://<your url>/realms/master/protocol/openid-connect/token
      admin-users-url: https://<your url>/admin/realms/<your realm>/users
    cookie:
      http-only: true
      trusted-domain: <your domain>
      path: <your path>
      secured: true
```

### Secondly, create the classes that implements interfaces TokenAuthDTO and TokenRegistrationDTO:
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

### Then you can create /login and /auth mappings
```java
@Autowired
private final ConcreteTokenService concreteTokenService;
@Autowired
private final TokenCookieMapper tokenCookieMapper; 

@PostMapping(value = "/auth/login", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<String> authorize(@RequestBody ConcreteTokenAuthDTO payload, HttpServletResponse response) {
        TokenPackWrapper tokenPackWrapper = concreteTokenService.authUser(payload);
        tokenCookieMapper.mapToCookie(response, tokenPackWrapper.getAccess(), tokenPackWrapper.getRefresh());
        return ResponseEntity.ok().build();
    }

@PostMapping(value = "/auth/register", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<String> register(@RequestBody ConcreteTokenRegisterDTO payload) {
        if (concreteTokenService.registerNewUser(payload)) {
            return ResponseEntity.ok().build();
        }
        return ResponseEntity.badRequest().build();
    }
```
