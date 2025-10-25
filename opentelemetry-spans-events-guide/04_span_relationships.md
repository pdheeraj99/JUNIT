
# 🌳 4. Span Sambandhalu mariyu Trace Tree

## Konchem Saaramsham (Summary)

Oka singil Span manaki oka operation gurinchi vivaralu isthundi. Kani, aa Spans anni okadanitho okati kalisinappude, manaki mottham katha (story) ardham avuthundi. Ee adhyayamlo, manam ee spans `parent-child` sambandhala dwarā ela `Trace Tree` ni nirminchayo (form) chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **Parent-Child Relationships**: Oka operation valla inkoka operation jariginappudu, ee sambandham erpadutundi. Child Span, Parent Span yokka `Span ID` ni daachukuntundi.
*   **The Root Span**: Trace lo modalati Span. Deeniki parent undadu. Idi system loki request yokka entry point ni athisuchisthundi.
*   **Visualize the Trace Tree**: Ee sambandhala anitini kalipi, manam observability tools lo oka `waterfall chart` la chudavachu. Ekkada ekkuva time padutundo (bottlenecks) kanipettadaniki idi chala sulabhamaina maargam.

---

## Telugu Vivarana (Telugu Explanation)

### Parent–Child Relationships:

Prathi trace, `parent-child` sambandhala paina aadharapadi untundi. Oka service lo oka pani (parent span) jarugutunnappudu, adi inkoka service ki call chesthe, akkada kottha pani (child span) start avuthundi. Ee child span, thana context lo parent span yokka ID ni pettukuntundi. Deenivalle, aa rendu spans okate trace ki chendinavi ani manam cheppagalam.

Udaharanaku:
Oka `GET /checkout` aney request (parent span), ee mugguru services ni call chestundi:
1.  `payment-service` (child span)
2.  `inventory-service` (child span)
3.  `notification-service` (child span)

Ee antha kalipi, oka hierarchy la form avuthundi.

### The Root Span:

Prathi trace ki oka **Root Span** untundi. Ide trace lo modalati span, deeniki parent undadu. Sadharananga, idi mana system loki vache modalati request ni represent chestundi. Udaharanaku:
*   API Gateway ni thakina (hit) modalati request.
*   Oka cron job modalavvadam.
*   Oka message queue nunchi message teesukovadam.

Trace lo jarige aneka panulu (operations), ee root span nunchi branch laaga bayataki vasthayi.

### Visualize the Trace Tree:

Ee parent-child sambandhalu anni kalipi, manam Jaeger, Zipkin, leda Last9 lanti tools lo oka **waterfall chart** la chudavachu. Ee chart lo:
*   Prathi bar oka Span ni athisuchisthundi.
*   Bar yokka podavu (length), aa span yokka `duration` ni athisuchisthundi.
*   Spans aneka hierarchy lo chupinchabadathayi.

Deenivalana, ye span ekkuva samayam teesukuntundo (long bar) manam chala easy ga kanipettavachu.

---

## ☕ "Code" Udaharanalu (Code Examples)

Oka trace tree, text format lo ela kanipisthundo chudandi.

```text
Trace: Checkout Flow
|-- frontend: GET /checkout (150ms)
|   |-- payment-service: POST /charge (80ms)
|   |   |-- db.query: INSERT INTO payments (40ms)
|   |-- inventory-service: GET /items (45ms)
|   |-- notification-service: POST /email (25ms)
```
Ee text representation lo, `GET /checkout` anedi **Root Span**. Migathavi anni daani **child spans**.

---

## 📊 Mermaid Diagram

Ee trace tree ni manam Mermaid diagram lo kuda chupinchavachu.

```mermaid
graph TD;
    A["<b>Root Span</b><br/>GET /checkout (150ms)"] --> B["payment-service<br/>POST /charge (80ms)"];
    A --> C["inventory-service<br/>GET /items (45ms)"];
    A --> D["notification-service<br/>POST /email (25ms)"];
    B --> E["db.query<br/>INSERT INTO payments (40ms)"];

    style A fill:#9f9,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Parent-child sambandham spans madhya ela erpadutundi?
*   Root Span ante enti?
*   Waterfall chart lo, oka bar yokka podavu (length) emi athisuchisthundi?

---

## 🚀 What's Next?

Vache adhyayamlo, manam ee spans anevi asalu distributed tracing ni ela saadhyam (facilitate) chestayo nerchukuntam. `Propagation` mariyu `Causality` lanti concepts ni chustam.
