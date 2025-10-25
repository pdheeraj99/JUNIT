
# 🔑 3. Mukhyamaina Padaalu (Key Concepts)

## Konchem Saaramsham (Summary)

Distributed tracing pani cheyadaniki (to work), manam moodu mukhyamaina padaalanu ardham chesukovali: traces, spans, mariyu context propagation. Ee adhyayamlo, manam veetini vivarinchi, avi okadanikokati ela sambandham kaligi unnayo chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **Trace**: Oka request yokka motham prayananni (complete journey) குறிக்கிறது (represents).
*   **Span**: Oka trace loని oka chinna pani (single unit of work). Spans nested ga undavachu.
*   **Context Propagation**: Tracing data (trace and span IDs) ni services madhya pass cheyadam.

---

## Telugu Vivarana (Telugu Explanation)

Distributed tracing ni ardham chesukovadaniki, ee moodu padaalu chala mukhyam:

1.  **Trace**: Oka trace anedi, oka user request system loki enter ayinappati nunchi, adi complete ayyevaraku jarigina motham prayananni chuppistundi. Idi oka timeline laantidi.
2.  **Span**: Oka span anedi, aa trace lo jarigina oka chinna pani. Udaharanaku, oka API call, oka database query, leda oka function execution. Prathi span ki oka peru, start time, end time, mariyu konni attributes (metadata) untayi. Spans okadani kinda okati (nested) untayi. Oka HTTP request anedi parent span ayithe, daani valla jarige database calls child spans avuthayi.
3.  **Context Propagation**: Idi tracing data ni (trace ID, span ID) oka service nunchi inkoka service ki pampinche prakriya (process). Sadharananga, ee data HTTP headers lo pampabadutundi. Correct context propagation lekapothe, trace anedi mukkalu mukkalu ga (fragmented) aipotundi, mariyu manam end-to-end view ni kolipotamu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee adhyayamlo manam inka code rayadam ledu, kaani vache adhyayamlo, OpenTelemetry tho spans ni ela create cheyalo chustam.

```java
// Oka chinna pseudo-code to understand spans
// Ee code kevalam ardham chesukovadaniki matrame.
public void handleRequest() {
    // Parent Span start
    Span parentSpan = tracer.startSpan("HTTP Request");
    try {
        // Child Span start
        Span childSpan = tracer.startSpan("Database Query", parentSpan);
        try {
            // ... database query logic ...
        } finally {
            childSpan.end();
        }
        // Child Span end
    } finally {
        parentSpan.end();
    }
    // Parent Span end
}
```

---

## 📊 Mermaid Diagram

Traces mariyu Spans madhya unna sambandhanni ee diagram vivaristundi.

```mermaid
graph TD;
    subgraph "Trace: Request ID 12345"
      A[Span 1: API Gateway] --> B[Span 2: Service A];
      B --> C[Span 3: Service B];
      B --> D[Span 4: Authentication];
      C --> E[Span 5: Database Query];
    end

    style A fill:#9f9,stroke:#333,stroke-width:2px
    style B fill:#9cf,stroke:#333,stroke-width:2px
    style C fill:#9cf,stroke:#333,stroke-width:2px
    style D fill:#9cf,stroke:#333,stroke-width:2px
    style E fill:#c9f,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Trace ki mariyu Span ki madhya unna theda enti?
*   Context propagation ante enti? Adi enduku mukhyam?
*   Spans nested ga undatam ante enti?

---

## 🚀 What's Next?

Vache adhyayamlo, manam Spring Boot 3 kosam distributed tracing solution ni ela ennukovali (choose), mariyu OpenTelemetry enduku manchi option anedi chustam.

