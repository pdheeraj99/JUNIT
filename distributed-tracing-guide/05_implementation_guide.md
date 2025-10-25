
# 🛠️ 5. Implementation Guide

## Konchem Saaramsham (Summary)

Ee adhyayamlo, manam OpenTelemetry ni Spring Boot 3 application lo ela implement cheyalo vivaranga chustam. Java Agent tho automatic instrumentation nunchi, Micrometer Tracing tho code-based configuration varaku, aneka paddatula gurinchi nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **OpenTelemetry Java Agent**: Code maarupulu lekunda tracing ni enable cheyadaniki idi atyanta sulabhamaina maargam.
*   **Micrometer Tracing**: Spring Boot 3 tho vachina first-class support. Idi code-based configuration ki anukoolanga untundi.
*   **Manual Instrumentation**: Custom business logic ni trace cheyadaniki, manam manual ga spans create cheyavachu.
*   **Dependencies**: Correct `pom.xml` dependencies ni add cheyadam chala mukhyam.

---

## Telugu Vivarana (Telugu Explanation)

### 1. Using the OpenTelemetry Java Agent

Idi tracing ni enable cheyadaniki atyanta sulabhamaina maargam. Ee agent, application tho paatu run avuthu, Spring MVC, WebFlux, JDBC lanti chala frameworks ni automatically instrument chestundi.

**Setup Steps:**

1.  Agent ni [OpenTelemetry Java Instrumentation releases](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases) nunchi download chesukondi.
2.  Application ni ee agent tho start cheyandi:

```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar \
     -Dotel.service.name=my-spring-boot-app \
     -Dotel.exporter.otlp.endpoint=http://localhost:4317 \
     -jar app.jar
```

### 2. Automatic Instrumentation with Micrometer Tracing

Spring Boot 3, Micrometer Tracing tho OpenTelemetry ki direct support istundi.

**Dependencies (`pom.xml`):**

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-reporter-otlp</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### 3. Manual Instrumentation for Custom Logic

Automatic tracing sariponappudu, manam manual ga spans create cheyavachu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Manual ga span ela create cheyalo ee udaharanalo chudandi.

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import org.springframework.stereotype.Service;

@Service
public class ProductService {
  private final Tracer tracer;

  public ProductService(Tracer tracer) {
    this.tracer = tracer;
  }

  public Product getProductDetails(String productId) {
    Span span = tracer.spanBuilder("getProductDetails")
        .setAttribute("product.id", productId)
        .startSpan();
    try {
      // ... business logic ...
    } catch (Exception e) {
      span.recordException(e);
      span.setStatus(io.opentelemetry.api.trace.StatusCode.ERROR, "Failed to fetch product details");
      throw e;
    } finally {
      span.end();
    }
  }
}
```

---

## 📊 Mermaid Diagram

Implementation approaches ni ee diagram lo chudandi.

```mermaid
graph TD;
    A[Spring Boot 3 App] --> B{Choose Method};
    B --> C[Java Agent (Automatic)];
    B --> D[Micrometer Tracing (Code-based)];
    B --> E[Manual Spans (Custom Logic)];

    style C fill:#9f9,stroke:#333,stroke-width:2px
    style D fill:#9cf,stroke:#333,stroke-width:2px
    style E fill:#c9f,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   OpenTelemetry Java Agent ni ela vaadali?
*   Micrometer Tracing kosam `pom.xml` lo em dependencies avasaram?
*   Manual spans eppudu create cheyali?

---

## 🚀 What's Next?

Vache adhyayamlo, manam trace context ni services madhya (REST APIs, message queues) ela propagate cheyalo nerchukuntam.
