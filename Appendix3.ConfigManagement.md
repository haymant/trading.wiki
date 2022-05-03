# Externalizing config map

This document includes:
1. how to use application.yml to configure the application
2. how to define multiple profiles for different env
3. how to external the configurations, so that a single image can support multiple profiles

## Spring YAML file

Spring boot can pick up configurations from `src/main/resources/application.yml`. 

```yaml
app:
  client:
    host: localhost
    port: 8500
  server:
    redis_host: 192.168.1.100
    redis_port: 6379
# ...
# Data source
spring:
  config:
    activate:
      on-profile: local
# ...
  session:
## session management
    store-type: redis
  redis:
    host: ${app.server.redis_host}
    port: ${app.server.redis_port}
```

### Configuration Class

```java
@Configuration
@EnableConfigurationProperties
@ConfigurationProperties(prefix = "app.client")
public class AppConfig {

    @Getter
    @Setter
    private String host;
    @Getter
    @Setter
    private String port;
}
```

### Load Configuration

```java
    @Autowired
    private AppConfig conf;

    conf.getHost();
```

## Multiple profiles

The sample YAML file defines `local` profile. You may want to define `dev`, `uat`, `prod` etc. profiles for different environment. For each profile, the configuration can be from environment variables, e.g., `app.server.redis_host`. The reason to use variables here is to externalize the configruation, e.g, using k8s configMap, so that different profiles are managed by the k8s platforms, instead of built-in the YAML file. In this way, we don't need to rebuild the image (e.g, docker image) when we have variable change for any environment.

To run a specific profile, we can set environment for the app:
```bash
export spring.profiles.active=local
```

## Externalize config

When we deploy the image to k8s or Openshift, we could deploy a configMap.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: spring-config
data:
  local-config.json:
    '{
      "app.client.host": "localhost"
      ...
     }'
```

Then deploy a pod.
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: appGateway
  name: appGateway
spec:
  containers:
    - image: appGateway:latest
      name: appGateway
      env:      
        - name: SPRING_PROFILE
          value: local
        - name: SPRING_APPLICATION_JSON
          valueFrom:
            configMapKeyRef:
              name: spring-config
              key: local-config.json 
```