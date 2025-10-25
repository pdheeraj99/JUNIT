
# 🔬 3. Span యొక్క అంతర్గత నిర్మాణం (Anatomy) - Part 2

## Konchem Saaramsham (Summary)

Ee adhyayamlo, manam Span lopalā unde migilina mukhyamaina bhagalā (components) gurinchi chustam. Evi `Attributes`, `Events`, `Links`, `Status`, mariyu `Resource`. Veetini add cheyadam valla, mana Spans ki chala lothaina (deep) context vastundi, adi debugging lo chala sahayam chestundi.

## Mukhyamaina Vishayalu (Key Points)

*   **Attributes**: Key-value pairs. Span gurinchi "what," "where," and "why" lanti adanapu (additional) samacharam isthayi.
*   **Events**: Span madhyalo jarige mukhyamaina ghatanalanu (moments) record chese timestamped logs.
*   **Links**: Parent-child sambandham leni spans ni kalapadaniki (connect) vaadatharu.
*   **Status**: Operation ela mugisindo (succeeded or failed) cheptundi. `Ok` leda `Error` untundi.
*   **Resource**: Ee Span ni ye service/system create chesindo cheptundi (`service.name`, `host.name` lantiవి).

---

## Telugu Vivarana (Telugu Explanation)

### 1. Attributes: Adding Useful Context

**Attributes** anevi `key-value` jathalu (pairs). Evi mana span ki ekkuva context isthayi. Deenivalla, taruvatha manam traces ni filter cheyadam, search cheyadam sulabham avuthundi.
*   **HTTP Attributes**: `http.method="GET"`, `http.status_code=200`
*   **Database Attributes**: `db.system="postgresql"`, `db.statement="SELECT * FROM users"`
*   **Custom Attributes**: `user.id="123"`, `tenant.id="xyz-corp"`

OpenTelemetry, `semantic conventions` aney standard ni isthundi. Andaru oke rakamaina attribute perlu vaadithe, observability tools lo consistency untundi.

### 2. Events: Recording Key Moments Within a Span

**Events** anevi, oka span yokka jeevitha kaalamlo (lifecycle) jarige mukhyamaina ghattalu. Avi timestamp tho kalipi, chinna logs laantivi.
Udaharanaku:
*   `cache.miss`: Cache lo data dorakapothe.
*   `retry.attempt`: Oka operation ni malli try chestunnappudu.
*   `error.caught`: Oka exception ni handle chesinappudu.

Events valla, manaki "span start ayyaka, end ayye lopu em jarigindi?" aney prashnaku samadhanam dorukutundi.

### 3. Links: Connecting Related Work

Anni sarlu, spans madhya direct parent-child sambandham undadu. Alaantappudu **Links** vaadatharu.
Udaharanalu:
*   Oka batch job, chala chinna chinna parallel jobs ni start chesthe, aa chinna jobs anni original batch job ki link cheyyabadathayi.
*   Oka Kafka message ni consume chese span, aa message ni produce chesina span ki link cheyyabadutundi.

### 4. Status: How the Operation Ended

**Status** anedi, aa operation vijayavantamainda (succeeded) leda anedi cheptundi.
*   `Unset`: Default status.
*   `Ok`: Operation successful.
*   `Error`: Operation fail ayindi. Manam oka chinna `description` kuda add cheyavachu.

Debugging chesetappudu, `Error` status unna spans ni filter cheyadam chala upayogakaram.

### 5. Resource: The Service Behind the Span

**Resource** anedi ee Span ni ye service, host, leda environment create chesindo cheptundi. Idi technically Span lo bhagam kadu, kani daanitho paatu pampabadutundi.
Udaharanalu:
*   `service.name = "payment-service"`
*   `service.version = "1.2.0"`
*   `deployment.environment = "production"`

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee concepts anni OTel SDK lo ela vaadalo chuddam.

```java
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import static io.opentelemetry.api.common.AttributeKey.stringKey;

// ...

public void processPayment(String orderId, String userId) {
    Tracer tracer = openTelemetry.getTracer("payment-service-tracer");
    Span span = tracer.spanBuilder("processPayment").startSpan();

    try {
        // 1. Attributes ni add cheyadam
        span.setAttribute("user.id", userId);
        span.setAttribute("order.id", orderId);

        // 2. Events ni record cheyadam
        span.addEvent("Payment validation started");

        // ... payment logic ...
        boolean paymentSuccess = true; // Assume it's successful for now

        if (!paymentSuccess) {
            throw new IllegalStateException("Payment gateway failed");
        }

        span.addEvent("Payment confirmed");

        // 4. Status ni set cheyadam
        span.setStatus(StatusCode.OK);

    } catch (Exception e) {
        // Error vachhinappudu status ni set cheyadam
        span.setStatus(StatusCode.ERROR, "Payment processing failed");
        span.recordException(e); // Exception details ni kuda record chestundi
    } finally {
        span.end();
    }
}
```

---

## 📊 Mermaid Diagram

Ee components anni oka Span lo ela untayo chuddam.

```mermaid
graph TD
    subgraph "Span Anatomy (Part 2)"
        A["<b>Attributes</b><br/>(Key-Value Context)"]
        B["<b>Events</b><br/>(Timeline Annotations)"]
        C["<b>Links</b><br/>(Remote Connections)"]
        D["<b>Status</b><br/>(OK / Error)"]
        E["<b>Resource</b><br/>(Who created me?)"]
    end

    A --> A1["http.method='GET'"]
    A --> A2["user.id='123'"]

    B --> B1["Timestamp: 10:01 - Cache Miss"]
    B --> B2["Timestamp: 10:02 - Retry"]

    style A fill:#9cf,stroke:#333,stroke-width:2px
    style B fill:#9f9,stroke:#333,stroke-width:2px
    style C fill:#f99,stroke:#333,stroke-width:2px
    style D fill:#fcf,stroke:#333,stroke-width:2px
    style E fill:#c9f,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   `Attributes` ki `Events` ki madhya unna mukhyamaina theda enti?
*   Asynchronous operations lo `Links` ela upayogapadathayi?
*   Oka Span yokka `Resource` emi theluputundi?

---

## 🚀 What's Next?

Vache adhyayamlo, manam ee Spans anni kalisi, oka `Trace Tree` ni ela form chestayo nerchukuntam.
