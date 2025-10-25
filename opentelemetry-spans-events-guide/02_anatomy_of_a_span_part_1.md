
# 🔬 2. Span యొక్క అంతర్గత నిర్మాణం (Anatomy) - Part 1

## Konchem Saaramsham (Summary)

Ee adhyayamlo, manam oka Span lopalā unde konni mukhyamaina bhagalā (components) gurinchi nerchukuntam. Prathi Span ki oka gurtimpu (identity), peru, పాత్ర (role), mariyu samayam (timing) untayi. Veetini ardham chesukunte, traces ni chadavaḍaṁ chala sulabham avuthundi.

## Mukhyamaina Vishayalu (Key Points)

*   **Span Context**: Idi Span yokka unique identity. Deenilo `Trace ID` mariyu `Span ID` lantiవి untayi.
*   **Name**: Span em chestundo cheppendi peru. Udaharanaku, `HTTP GET /users` leda `db.query.select`.
*   **Kind**: Span yokka పాత్ర (role) ento cheptundi. `CLIENT`, `SERVER`, `PRODUCER`, `CONSUMER`, `INTERNAL` ani 5 rakalu untayi.
*   **Start and End Timestamps**: Span eppudu modalaindi, eppudu mugisindo chepthayi. Ee renditi madhya unna theda (difference) ne `duration` antaru.

---

## Telugu Vivarana (Telugu Explanation)

### 1. Span Context: The Span's Identity

Prathi Span ki oka **Span Context** untundi. Idi aa Span yokka gurtimpu (identity card) laantidi. Deenilo ee mukhyamaina vishayalu untayi:
*   **Trace ID**: Oka request ki sambandhinchina anni Spans ki oke `Trace ID` untundi. Deenivalle manam anni spans ni okka trace ga kalapagalam.
*   **Span ID**: Idi ee okka Span ki matrame unna unique identifier.
*   **Trace Flags**: Ee trace `sampled` (record cheyyabadinda) leda anedi cheptundi.
*   **TraceState**: Vere systems tho custom data ni pampadaniki idi upayogapadutundi.

Ee context anedi, oka service nunchi inkoka service ki `traceparent` aney HTTP header lo prayanisthundi.

### 2. Name: Describing the Operation

Idi Span em pani chestundo chepthundi. Peru anedi chala spashtanga undali.
*   Manchi Udaharanalu: `HTTP GET /users/{id}`, `payment.process`, `db.query.select`
*   Chedu Udaharana: `GET /users/123`. Endukante, `123` anedi oka dynamic value. Prathi user ki kottha peru create avuthundi. Deenivala manam spans ni group cheyalemu. Ee samasyani **high cardinality** antaru.

### 3. Kind: The Span's Role

`Kind` anedi Span yokka role ni chepthundi. OpenTelemetry lo 5 rakala Kinds unayi:
| Kind | Vivarana | Udaharana |
| :--- | :--- | :--- |
| **CLIENT** | Oka service nunchi bayataki velle request. | `Order Service` nunchi `Payment Service` ki call. |
| **SERVER** | Oka service loki vachhe request. | `Payment Service` aa request ni process cheyadam. |
| **PRODUCER** | Oka message ni queue lo pampadam. | Kafka topic lo message publish cheyadam. |
| **CONSUMER** | Queue nunchi message ni teesukoni process cheyadam. | Kafka topic nunchi message consume cheyadam. |
| **INTERNAL** | Oke service lopala jarige pani. | Tax calculate chese oka local function. |

### 4. Start and End Timestamps: Measuring Duration

Prathi Span ki start mariyu end timestamps untayi (nanoseconds lo). Veeti madhya unna theda ne **duration**. Ekkada ekkuva time padutundo kanipettadaniki idi chala mukhyam.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

OTel SDK tho ee properties ni ela set cheyalo chuddam.

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanKind;
import io.opentelemetry.api.trace.Tracer;

// ...

public void handleUserRequest(String userId) {
    // Tracer ni athisuchisthundi (get the tracer)
    Tracer tracer = openTelemetry.getTracer("my-instrumentation-library");

    // Span ni create chesetappudu Name mariyu Kind ni set cheyadam
    Span span = tracer.spanBuilder("HTTP GET /users/{id}")
        .setSpanKind(SpanKind.SERVER) // Kind ni SERVER ga set chesam
        .startSpan(); // Ekkada Start Timestamp record avuthundi

    try {
        // Span Context nunchi Trace ID mariyu Span ID ni teeskovachu
        String traceId = span.getSpanContext().getTraceId();
        String spanId = span.getSpanContext().getSpanId();
        System.out.println("Processing request with Trace ID: " + traceId);

        // ... asalu pani (actual work) ikkada jarugutundi ...

    } finally {
        span.end(); // Ekkada End Timestamp record avuthundi, duration lekkisthundi
    }
}
```

---

## 📊 Mermaid Diagram

Span loని ee mukhyamaina bhagalāni ee diagram lo chudavachu.

```mermaid
graph TD
    subgraph "Span Details"
        direction LR
        A["<b>Span Context</b><br/>(Identity)"]
        B["<b>Name</b><br/>(What it does)"]
        C["<b>Kind</b><br/>(Its role)"]
        D["<b>Timestamps</b><br/>(When it happened)"]
    end

    subgraph "Span Context Breakdown"
        direction TB
        A --> A1[Trace ID]
        A --> A2[Span ID]
        A --> A3[Trace Flags]
    end

    style A fill:#9cf,stroke:#333,stroke-width:2px
    style B fill:#9f9,stroke:#333,stroke-width:2px
    style C fill:#f99,stroke:#333,stroke-width:2px
    style D fill:#fcf,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   `Trace ID` ki `Span ID` ki madhya theda enti?
*   Span `Kind` lo `CLIENT` ki `SERVER` ki madhya unna theda enti?
*   Span `Name` lo high cardinality enduku manchidi kadu?

---

## 🚀 What's Next?

Vache adhyayamlo, manam Span anatomy lo migilina mukhyamaina bhagalu - **Attributes, Events, Links, Status, mariyu Resource** gurinchi chustam.
