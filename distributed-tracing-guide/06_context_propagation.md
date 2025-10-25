
# 🔄 6. Context Propagation

## Konchem Saaramsham (Summary)

Oka trace, services madhya vellinappudu, adi v বিচ্ছিন্নం (break) avvakunda undatam chala mukhyam. Ee adhyayamlo, manam trace context ni REST APIs, asynchronous methods, mariyu message queues (Kafka, RabbitMQ) lo ela propagate cheyalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **W3C Trace Context**: Idi trace context ni propagate cheyadaniki aadhunika (modern) standard. `traceparent` mariyu `tracestate` anevi rendu mukhyamaina headers.
*   **B3 Propagation**: Zipkin vaade paatha (older) format. OpenTelemetry deenini kuda support chestundi.
*   **Automatic Propagation**: REST APIs (RestTemplate, WebClient) lo, OpenTelemetry context ni automatically propagate chestundi.
*   **Manual Propagation**: Message queues lanti systems lo, manam context ni manual ga inject (pampadam) mariyu extract (teesukovadam) cheyali.

---

## Telugu Vivarana (Telugu Explanation)

### W3C Trace Context and B3 Propagation

OpenTelemetry, W3C Trace Context aney standard ni follow avuthundi. Idi `traceparent` (trace ID, parent span ID untayi) mariyu `tracestate` aney rendu HTTP headers ni vaadutundi. Ika B3 propagation anedi Zipkin vaade format, kani W3C ne aadhunikamainadi.

### Ensure Context Flow Across REST APIs

Spring Boot lo RestTemplate or WebClient vaadutunnappudu, OpenTelemetry ee headers ni automatically handle chestundi. Vache request nunchi headers teesukuntundi, mariyu poye request ki headers ni add chestundi.

### Handle Context in Async and Message-Based Systems

`@Async` methods lo, OpenTelemetry context ni JVM lo automatically propagate chestundi. Kani, Kafka or RabbitMQ lanti message queues lo, manam context ni manual ga message headers lo inject cheyali.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Kafka lo context ni ela inject cheyalo, ee code lo chudandi.

```java
// Kafka Producer - Context Injection
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.context.Context;
import io.opentelemetry.api.OpenTelemetry;

// ...

Span currentSpan = Span.current();
Context context = Context.current().with(currentSpan);
OpenTelemetry.getGlobalPropagators().getTextMapPropagator()
  .inject(context, recordHeaders,
    (headers, key, value) -> headers.add(key, value.getBytes()));

// Kafka Consumer - Context Extraction
Context extracted = OpenTelemetry.getGlobalPropagators().getTextMapPropagator()
  .extract(Context.current(), headers,
    (hdrs, key) -> {
      Header header = hdrs.lastHeader(key);
      return header != null ? new String(header.value()) : null;
    });

Tracer tracer = OpenTelemetry.getGlobalOpenTelemetry().getTracer("consumer-service");
Span consumerSpan = tracer.spanBuilder("processMessage")
  .setParent(extracted)
  .setSpanKind(Span.Kind.CONSUMER)
  .startSpan();
```

---

## 📊 Mermaid Diagram

Context propagation flow ni ee diagram lo chudandi.

```mermaid
sequenceDiagram
    participant ServiceA as Service A
    participant ServiceB as Service B
    participant Kafka

    ServiceA->>ServiceB: HTTP Request with traceparent header
    ServiceB-->>ServiceA: HTTP Response

    ServiceA->>Kafka: Produces message with tracecontext in headers
    Kafka-->>ServiceB: Consumes message, extracts tracecontext
```

---

## ✅ Quick Checks

*   W3C Trace Context lo unna a rendu headers evi?
*   RestTemplate tho context propagation automatic ga ela jarugutundi?
*   Kafka lo context ni enduku manual ga propagate cheyali?

---

## 🚀 What's Next?

Vache adhyayamlo, manam OpenTelemetry ni Spring Boot components (JPA, JDBC, Kafka, etc.) tho ela integrate cheyalo chustam.
