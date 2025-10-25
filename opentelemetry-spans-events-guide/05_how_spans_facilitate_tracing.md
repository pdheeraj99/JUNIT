
# 🌐 5. Spans tho Distributed Tracing ela Saadhyam?

## Konchem Saaramsham (Summary)

Manam Spans gurinchi nerchukunnam, kani avi asalu distributed tracing ni ela saadhyam (possible) chestayo ee adhyayamlo chustam. `Propagation`, `Causality`, mariyu `Performance Analysis` aney moodu mukhyaమైన concepts dwarā, spans anevi mana system loni kathanu (story) chepthayi.

## Mukhyamaina Vishayalu (Key Points)

*   **Propagation**: Idi `Span Context` (Trace ID, Span ID) ni oka service nunchi inkoka service ki pampinche prakriya. Deenivalle trace anedi continue avuthundi.
*   **Causality**: Parent-child sambandhala valla, manaki "deeni valla idi jarigindi" ane kaarana- sambandham (cause-and-effect relationship) spashtanga telustundi.
*   **Performance Analysis**: Spans lo unna timestamps mariyu duration aadharanga, manam performance bottlenecks ni chala sulabhanga kanipettavachu.

---

## Telugu Vivarana (Telugu Explanation)

### 1. Propagation:

Oka request oka service nunchi inkoka service ki vellinappudu, aa trace continue avvalante, daaniki sambandhinchina context (Trace ID, etc.) kuda vellali. Ee prakriyane **Context Propagation** antaru.

OpenTelemetry SDK, ee pani ni automatically chestundi. Oka service bayataki HTTP request pampinappudu, adi aa request yokka headers lo `traceparent` aney oka header ni add chestundi. Ee header lo Trace ID, Parent Span ID lanti vivaralu untayi.

Vere service aa request ni receive chesukunappudu, adi aa header ni chusi, akkada nunchi trace ni continue chestundi. Kotthaga create chesina span ni, paatha span ki child ga link chestundi.

Ee `W3C Trace Context` anedi ippudu standard, anduke aneka languages mariyu frameworks madhya interoperability untundi.

### 2. Causality:

Parent-child sambandhala valla, manaki oka spashtamaina krama paddhati (sequence of events) telustundi.
Udaharanaku, oka `checkout` request fail ayithe, manam trace ni chusi, "checkout service, payment service ni call chesindi, aa payment service lo timeout valla, checkout fail ayindi" ani aakarshanam cheyagalam (we can conclude).

Ee causality valla, manam samasyalanu uhinchadam (guesswork) aapi, aadharalatho (with evidence) root cause ni kanipettagalam.

### 3. Performance Analysis:

Prathi Span yokka `start` mariyu `end` timestamps valla, manam performance ni chala lothuga (deeply) analyze cheyavachu.

Oka `checkout` span mottham 300ms teesukundi anukundam. Daanikinda unna child spans (payment, inventory, notification) anni kalipi 275ms teesukunnayi anukundam. Ante, migilina 25ms samayam, `checkout` service loni internal pani (JSON parsing, etc.) ki pattindi ani manam ardham chesukovachu. Ee vidhanga, manam inka ekkada instrumentation cheyalo kuda kanipettavachu.

---

## ☕ "Code" Udaharanalu (Code Examples)

Oka service nunchi inkoka service ki velle HTTP request lo `traceparent` header ela untundo chudandi.

```http
GET /api/users/123 HTTP/1.1
Host: user-service.internal
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```
*   `00`: Version
*   `4bf9...`: Trace ID
*   `00f0...`: Parent Span ID
*   `01`: Trace Flags (sampled)

---

## 📊 Mermaid Diagram

Context Propagation ela pani chestundo ee sequence diagram lo chudavachu.

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Checkout Service
    participant Payment Service

    User->>Frontend: GET /checkout
    Frontend->>Checkout Service: call with 'traceparent' header
    Note right of Checkout Service: Extracts context, creates child span
    Checkout Service->>Payment Service: call with updated 'traceparent' header
    Note right of Payment Service: Extracts context, creates its own child span
    Payment Service-->>Checkout Service: Response
    Checkout Service-->>Frontend: Response
    Frontend-->>User: Page Rendered
```

---

## ✅ Quick Checks

*   `Context Propagation` ante enti? Adi ela jarugutundi?
*   Distributed tracing lo `Causality` manaki ela sahayam chestundi?
*   Parent span mariyu child spans yokka duration ni polchadam valla emi labham?

---

## 🚀 What's Next?

Vache adhyayamlo, manam OpenTelemetry Spans ni implement chesetappudu vache sadharana samasyalu (common challenges) mariyu uttama paddatulu (best practices) gurinchi nerchukuntam.
