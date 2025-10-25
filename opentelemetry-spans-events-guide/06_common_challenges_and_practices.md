
# 👍 6. Sadharana Samasyalu mariyu Uttama Paddatulu

## Konchem Saaramsham (Summary)

Production lo tracing ni implement chesinappudu, manaki konni sadharana samasyalu eduravuthayi. Ee adhyayamlo, manam aa samasyalanu (challenges) mariyu vaatini adhigaminchadaniki (overcome) uttama paddatulanu (best practices) chustam. Granularity, Naming, Attributes, mariyu Async work lanti vishayalanu cover chestam.

## Mukhyamaina Vishayalu (Key Points)

*   **Getting Granularity Right**: Avasaraniki minchi ekkuva spans create cheyakudadu. Idi noise ni mariyu cost ni penchutundi.
*   **Useful Naming**: Spans ki consistent, low-cardinality perlu vaadali (`/users/{id}` correct, `/users/123` wrong).
*   **Valuable Attributes**: High-cardinality (e.g., UUIDs) leda sensitive data (e.g., emails) ni attributes lo pettakudadu.
*   **Asynchronous Work and Broken Traces**: Message queues lanti async systems lo, context ni manual ga propagate cheyakapothe, traces break avuthayi.

---

## Telugu Vivarana (Telugu Explanation)

### 1. Granularity ni Sarigga Pettadam

Prathi chinna function ki oka span create cheyadam anedi manchi practice kadu. Deenivala trace anedi chala peddaga, ardham chesukovadaniki kashtanga tayaravuthundi. Daani బదులుగా (instead), manam kevalam ee mukhyamaina operations ki matrame spans create cheyali:
*   Incoming/Outgoing network calls (HTTP, gRPC).
*   Database calls.
*   Message queue interactions (produce/consume).
*   Mukhyamaina business logic steps (`calculateTax`, `processPayment`).

Auto-instrumentation veetilo chala varaku cover chestundi. Manual spans kevalam avasaramainappudu matrame create cheyali.

### 2. Upayogakaramaina Perlu Pettadam (Naming)

Span perlu anevi mana traces ki oka bhasha (language) laantivi. Andaru oke rakamaina perlu vaadithe, traces ni filter cheyadam, group cheyadam sulabham avuthundi.
*   **Low-cardinality**: `GET /users/{id}` lanti peru vaadali. Ekkada `{id}` anedi oka parameter.
*   **High-cardinality**: `GET /users/123` lanti peru vaadakudadu. Leda prathi user ki kottha rakamaina span create avuthundi.

### 3. Viluvaina Attributes ni Add Cheyadam

Attributes anevi chala upayogakaram, kani jagrathaga vaadali.
*   **Don't use high-cardinality values**: `request_id`, `session_id`, `timestamp` lanti unique values ni attributes lo pettakudadu.
*   **Don't use sensitive data**: User email, phone number, password, or tokens lanti sensitive data ni attributes lo pettakudadu. Avasaramaithe, daanini hash chesi pettavachu.

### 4. Asynchronous Work mariyu Broken Traces

Message queues (Kafka, RabbitMQ) or background jobs lo, trace context anedi automatically ga propagate avvadu. Oka service message ni pampinappudu, adi `traceparent` header ni aa message lo pettali. Aa message ni teesukunna service, aa header ni chusi, trace ni continue cheyali. Leda, manaki rendu veru veru, sambandham leni traces kanipisthayi. Deenine **Broken Trace** antaru.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Manchi naming convention mariyu attributes tho oka span ni ela create cheyalo chudandi.

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;

// ...

public void getUserProfile(String userId) {
    Tracer tracer = openTelemetry.getTracer("user-service-tracer");

    // Best Practice: Use low-cardinality name
    Span span = tracer.spanBuilder("HTTP GET /users/{userId}").startSpan();

    try (Scope scope = span.makeCurrent()) {
        // Best Practice: Add valuable, low-cardinality attributes
        span.setAttribute("app.user.id", userId); // Use a standard naming convention
        span.setAttribute("app.user.tier", "premium"); // Business context

        // High-cardinality attribute - AVOID THIS!
        // span.setAttribute("request.uuid", java.util.UUID.randomUUID().toString());

        // ... logic to fetch user profile ...
    } finally {
        span.end();
    }
}
```

---

## 📊 Mermaid Diagram

Async system lo Broken Trace ki mariyu Connected Trace ki madhya theda.

```mermaid
sequenceDiagram
    participant Producer
    participant Kafka
    participant Consumer

    alt Broken Trace (Context not propagated)
        Producer->>Kafka: Message (no traceparent)
        Note over Producer,Consumer: Two separate traces are created!
        Consumer->>Kafka: Consumes Message
    end

    alt Connected Trace (Context propagated correctly)
        Producer->>Kafka: Message (with traceparent header)
        Note over Producer,Consumer: The trace continues seamlessly!
        Consumer->>Kafka: Consumes Message
    end
```

---

## ✅ Quick Checks

*   Span granularity ante enti? Over-instrumentation valla vache nashtalu enti?
*   High-cardinality aney పదం (term) ki ardham enti?
*   Async systems lo traces enduku break avuthayi? Daanini ela fix cheyali?

---

## 🚀 What's Next?

Vache adhyayamlo, manam Spans ki, vere observability signals (Metrics, Logs) ki madhya unna sambandham gurinchi nerchukuntam.
