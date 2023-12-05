To add authentication with API-key, follow next steps:


### Add new properties to the property file
**application.yaml**
```yaml
spring:
  custom-auth:
    api-key:
      enabled: true
      header-name: X-API-KEY
      secret: "<your secret>"
```
### Add filter to the filter chain
```java
@Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(auth -> {
                    auth
                            .requestMatchers("/swagger-ui/*").permitAll()
                            .requestMatchers("/v3/**").permitAll()
                            .anyRequest().authenticated();
                })
                .cors(Customizer.withDefaults())
                .oauth2ResourceServer(config -> config.jwt(jwtConfigurer -> jwtConfigurer.jwtAuthenticationConverter(jwtConverter)))
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .addFilterAfter(apiKeyFilter, BearerTokenAuthenticationFilter.class); // Here API-key filter

        return http.build();
    }

API-key grants authority "ADMIN", so, you need to protect enddpoint with @Secured or @PreAuthorize or with filter chain with authority of admin.
```