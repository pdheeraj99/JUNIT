
# 🔗 7. Component Integration

## Konchem Saaramsham (Summary)

OpenTelemetry యొక్క నిజమైన శక్తి (real strength), adi Spring Boot 3 లోని వివిధ భాగాలతో (components) — databases, message brokers, and web clients — integrate అయినప్పుడు తెలుస్తుంది. Ee adhyayamlo, manam ee integrations gurinchi chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **Database Interactions (JPA, JDBC)**: OpenTelemetry Java Agent, JDBC drivers ni automatically instrument చేస్తుంది. Prathi query ki oka span create avuthundi.
*   **Message Brokers (Kafka, RabbitMQ)**: Agent, Kafka mariyu RabbitMQ clients ni kuda instrument చేస్తుంది, PRODUCER mariyu CONSUMER spans ni create chestundi.
*   **Web Clients (RestTemplate, WebClient)**: Ee clients chese outgoing HTTP calls kuda automatically trace చెయ్యబడతాయి (are traced).
*   **Spring Security Context Integration**: Manam spans ni Spring Security context tho enrich cheyavachu, user details lantiవి add chesi.

---

## Telugu Vivarana (Telugu Explanation)

### Database Interactions (JPA, JDBC)

OpenTelemetry Java Agent, manam vaade JDBC drivers ni gurtinchi, prathi database query ki oka kotha span ni create chestundi. Ee span lo `db.system`, `db.statement` (SQL query), mariyu `db.user` lanti attributes untayi. Idi slow queries ni kanukkovadaniki chala sahayam chestundi.

### Message Brokers (Kafka, RabbitMQ)

Agent, Kafka (`kafka-clients`) mariyu RabbitMQ (`amqp-client`) libraries ni kuda automatically instrument chestundi. Idi message pampinappudu (PRODUCER span) mariyu a message ni receive chesukunappudu (CONSUMER span) spans create chesi, aa renditini link chestundi.

### Web Clients (RestTemplate, WebClient)

Mana service, vere service ni `RestTemplate` leda `WebClient` tho call chestunnappudu, OpenTelemetry aa outgoing request lo trace context headers ni inject chestundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Spring Security nunchi user details ni current span ki ela add cheyalo, ee code lo chudandi.

```java
import io.opentelemetry.api.trace.Span;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

@Component
public class UserTracingInterceptor {
  public void addUserDetailsToCurrentSpan() {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    if (auth != null && auth.isAuthenticated()) {
      Span.current().setAttribute("user.name", auth.getName());
      // Optionally add roles or user.id
    }
  }
}
```

---

## 📊 Mermaid Diagram

Component integration ni ee diagram lo chudandi.

```mermaid
graph TD;
    A[Spring Boot App] --> B[Controller];
    B --> C{Service Layer};
    C --> D[JPA/JDBC Repository];
    C --> E[RestTemplate/WebClient];
    C --> F[Kafka/RabbitMQ];
    D --> G[Database];
    E --> H[External Service];
    F --> I[Message Broker];

    subgraph "Auto-instrumented by OTel Agent"
      D; E; F;
    end
```

---

## ✅ Quick Checks

*   JDBC instrumentation valla em attributes span ki add avuthayi?
*   Kafka lo PRODUCER mariyu CONSUMER spans ante enti?
*   Spring Security context ni span ki enduku add cheyali?

---

## 🚀 What's Next?

Vache adhyayamlo, manam trace data ni observability backends (Jaeger, Zipkin, etc.) ki ela export cheyalo nerchukuntam.
