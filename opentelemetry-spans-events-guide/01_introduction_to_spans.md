
# 📖 1. OpenTelemetry Spans ki Parichayam

## Konchem Saaramsham (Summary)

Ee adhyayamlo, manam OpenTelemetry (OTel) lo "Span" ante ento ardham chesukuntam. Oka distributed system lo prathi request aneka services (microservices) dwarā prayanisthundi. Aa prayananni ardham chesukovadaniki, manam "distributed tracing" vaadatham. Daaniki building blocks ee "Spans".

## Mukhyamaina Vishayalu (Key Points)

*   **Core Unit of Tracing**: Span anedi distributed tracing lo atyanta prathamika (fundamental) bhagam.
*   **Represents One Operation**: Idi oka DB query, API call, leda function lanti okka chinna pani (operation) ni athisuchisthundi (represents).
*   **Why Spans are Important**: Spans manaki system lopalā em jarugutundo chupisthayi. Deenivalla manam:
    *   Request ela veltundo (execution flow) chudagalam.
    *   Ekkada alasyaṁ (latency) avutundo kanipettagalam.
    *   Samasyala moola karanam (root cause) vethakagalam.

---

## Telugu Vivarana (Telugu Explanation)

Manam modern applications gurinchi matladetappudu, avi chala chinna chinna microservices ga untayi. Udaharanaku, oka online order place chesthe, aa okka request `Order Service`, `Payment Service`, mariyu `Notification Service` lanti chala services ki veltundi. Ekkadaina samasya vasthe, aa samasya ye service lo vachindo kanipettadam chala kashtam.

Ikkade **Distributed Tracing** manaki sahayam chestundi. Oka request yokka mottham prayananni (journey) manam chudagalam. Ee prayanam aneka chinna chinna panula (operations) samahaaram (collection). Aa prathi okka chinna panini OTel lo **Span** antaru.

Oka **Trace** anedi aneka **Spans** kalayika. Trace anedi mottham katha (story) ayithe, Span anedi aa katha loని okka page laantidi. Ee spans anni kalisi, mana system ni oka black box la kakunda, manam ardham chesukogalige la chesthayi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ippatiki, manam a real code rayadam ledu. Kani, oka span ela untundo conceptual ga chuddam.

```java
// Idi kevalam oka conceptual example matrame.
// Asalaina code OTel SDK tho untundi.

// Step 1: Get a Tracer (idi spans ni create chestundi)
Tracer tracer = openTelemetry.getTracer("my-app-tracer");

// Step 2: Start a new Span
Span span = tracer.spanBuilder("my-custom-operation").startSpan();

try {
  // Ee block lo jarige pani antha ee span kinda record avuthundi
  System.out.println("Doing some important work...");
  Thread.sleep(100);
} catch (Exception e) {
  span.setStatus(StatusCode.ERROR, "Something went wrong!");
  span.recordException(e);
} finally {
  // Step 3: End the Span
  // Idi chala mukhyam. Leda span complete avvadu.
  span.end();
}
```

---

## 📊 Mermaid Diagram

Oka Trace lo Spans ela untayo ee diagram chupisthundi.

```mermaid
graph TD;
    subgraph "Trace: Order #123"
      A[Span 1: API Gateway] --> B[Span 2: Order Service];
      B --> C[Span 3: Payment Service];
      B --> D[Span 4: Notification Service];
      C --> E[Span 5: DB Query];
    end

    style A fill:#9f9,stroke:#333,stroke-width:2px
    style B fill:#9cf,stroke:#333,stroke-width:2px
    style C fill:#c9f,stroke:#333,stroke-width:2px
    style D fill:#c9f,stroke:#333,stroke-width:2px
    style E fill:#f99,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   OpenTelemetry lo Span ante enti?
*   Trace ki, Span ki madhya unna theda (difference) enti?
*   Observability ki Spans enduku antha mukhyamainavi?

---

## 🚀 What's Next?

Vache adhyayamlo, manam oka Span lopalā emuntundo vivaranga chustam (Anatomy of a Span). Daanilo unde prathi bhagam gurinchi telusukuntam.
