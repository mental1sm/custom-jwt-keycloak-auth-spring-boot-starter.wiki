To add authentication with API-key, follow next steps:


### Add new properties to the property file
**application.yaml**
```yaml
spring:
  custom-auth:
    api-key:
      header-name: X-API-KEY
      enabled: true
      secret: "<your secret>"
```