
# ❓ 11. Taruchu Aduge Prashnalu (FAQs)

## Konchem Saaramsham (Summary)

Ee adhyayamlo, distributed tracing ki sambandhinchina konni sadharana prashnalaku samadhanalu chustam. Ee prashnalu Spring Boot, REST APIs, testing, mariyu OpenTelemetry implementation gurinchi untayi.

## Mukhyamaina Prashnalu (Key Questions)

*   **Java Spring Boot tho REST API ni ela create cheyali?**
    Spring Initializr tho project create chesi, `spring-boot-starter-web` dependency ni add cheyandi. `@RestController` mariyu `@GetMapping` lanti annotations ni vaadandi.

*   **Mockito mariyu JUnit tho test cases ela rayali?**
    JUnit 5 (`@ExtendWith(MockitoExtension.class)`) mariyu Mockito (`@Mock`, `@InjectMocks`) ni vaadi, unit tests rayavachu. `when()` mariyu `thenReturn()` tho behavior ni mock cheyandi.

*   **Deeniki sambandhinchina GitHub repo link unda?**
    *   Spring Boot REST examples: [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot)
    *   Reference project: [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic)
    *   OpenTelemetry instrumentation samples: [open-telemetry/opentelemetry-java-instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation/tree/main/examples)

*   **Java agent tho distributed tracing ni ela implement cheyali?**
    Application ni start chesetappudu OpenTelemetry Java agent ni attach cheyandi:
    ```bash
    java -javaagent:/path/opentelemetry-javaagent.jar \
         -Dotel.service.name=orders-api \
         -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \
         -jar app.jar
    ```

*   **LDAP or Kafka ki context propagate cheyadaniki maargam unda?**
    *   **Kafka**: Agent, `kafka-clients` ni out-of-the-box ga support chestundi.
    *   **LDAP**: Sadharananga, idi auto-instrumented kadu. Manual spans create chesi, `ldap.query` lanti attributes ni add cheyali.

*   **Spring Data JPA ante enti?**
    Idi Spring module, `JpaRepository` lanti repositories ni vaadi, JPA ni abstract chestundi. Method perlu leda JPQL annotations ఆధారంగా (based on) SQL queries ni generate chestundi.

*   **OpenTelemetry tho distributed tracing ni ela set up cheyali?**
    Rendu maargalu unnai:
    1.  **Java Agent**: Code maarupulu lekunda.
    2.  **Micrometer Tracing**: `micrometer-tracing-bridge-otel` dependency ni add chesi, code-based setup cheyadam.

*   **Spring Boot application lo distributed tracing ni ela enable cheyali?**
    OTLP (4317 gRPC or 4318 HTTP) mida traces pampela chusukondi. `traceparent` header services madhya propagate avuthundo ledo validate cheyandi. Jaeger, Tempo, or Last9 lanti backends lo traces ni visualize cheyandi.

---
## 🚀 What's Next?

Ee guide itopurthiga mugisindi. Meeru Spring Boot 3 lo distributed tracing ni vijayavantamga implement cheyadaniki కావలసిన (required) jnanamtho siddhamga unnaru.
