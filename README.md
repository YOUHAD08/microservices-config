# microservices-config

Centralized Git-backed configuration repository for the [microservices-architecture](https://github.com/YOUHAD08/microservices_architecture) project. Used by the Spring Cloud Config Server (port 9999) to serve externalized configuration to all microservices.

## 📁 Files

| File | Description |
|------|-------------|
| `application.properties` | Global shared config applied to all services |
| `billing-service.properties` | Billing service specific config |
| `customer-service.properties` | Customer service default config |
| `customer-service-dev.properties` | Customer service - dev profile |
| `customer-service-prod.properties` | Customer service - prod profile |
| `customer-service-test.properties` | Customer service - test profile |
| `inventory-service.properties` | Inventory service config |

## ⚙️ How It Works

The Config Server fetches configuration from this repository and serves it to each microservice at startup based on the service name and active profile:
```
http://localhost:9999/{service-name}/{profile}
```

Each microservice connects to the Config Server with:
```properties
spring.cloud.config.enabled=true
spring.config.import=optional:configserver:http://localhost:9999
```

## 🔗 Related Repository

[microservices-architecture](https://github.com/YOUHAD08/microservices_architecture) — the main project that consumes this config.