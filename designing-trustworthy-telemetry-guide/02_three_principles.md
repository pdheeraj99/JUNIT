
# 🏛️ 2. Namaskaramaina Telemetry: Moodu Mukhyaమైన Siddhantalu

## Konchem Saaramsham (Summary)

Fragmented telemetry samasyani parishkarinchadaniki, manam mana telemetry ni design chese vidhanam marachali. Manam "happy path" (anni sarigga unnaప్పుడు) gurinchi matrame kakunda, "failure path" (samasya vachinappudu) gurinchi kuda aalochinchali. Ee adhyayamlo, manam namaskaramaina (trustworthy) telemetry ni nirminchadaniki (to build) aadharamaina (fundamental) moodu siddhantalanu (principles) chustam.

## Mukhyamaina Vishayalu (Key Points)

1.  **Signal Fidelity (Sanketha Spashtatha)**: Mana telemetry, jarigina ghatana yokka sampurna "kaarana-phala" (cause-and-effect) sambandhanni chupinchali. Gaps undakudadu.
2.  **Correlation Integrity (Sambandha Samagratha)**: Logs, metrics, mariyu traces... ee moodu signals okadanitho okati anivāryanga (mandatorily) kalisi undali.
3.  **Operational Resilience (Nirvahana Sthirathvam)**: Mana application crash ayinappudu, mana monitoring system crash avvakudadu. Adi sthiranga (stable) undali.

---

## Telugu Vivarana (Telugu Explanation)

### 1. Signal Fidelity (Sanketha Spashtatha)

Idi mana foundation. Mana telemetry lo gaps or noise undakudadu. Oka `500 Internal Server Error` vachinappudu, adi `502 Bad Gateway` a leda `504 Gateway Timeout` a aney theda manaki teliyali.
Deenikosam, manam mana logs mariyu traces lo ekkuva context ni add cheyali.

**Manchi Log ki Udaharana:**
```json
{
  "level": "error",
  "message": "Payment processing failed",
  "error_code": "GW-504",
  "database_timeout_ms": 5000,
  "retry_count": 3,
  "affected_user_ids": ["usr_123", "usr_456"],
  "trace_id": "abc123def456",
  "span_id": "ghi789jkl012"
}
```
Ikkada manam kevalam "fail ayindi" ani cheppadam ledu. "Enduku, eppudu, evariki" aney samacharam kuda isthunnam.

Inka, ee lanti context ni kuda add cheyali:
*   `deployment_version`: Ee error, kottha release taruvatha modalainda?
*   `feature_flags_active`: Emaina experimental feature valla vachinda?
*   `user_tier`: Ee samasya premium customers ni prabhavitham (affect) chestunda?

### 2. Correlation Integrity (Sambandha Samagratha)

Manchi signals unna saripodu, vaatini kalapagalagali. Log lo unna `trace_id`, metric lo unna `trace_id`, span lo unna `trace_id`... anni okate undali.

Idi kevalam `trace_id` add cheyadam matrame kadu. Mana system lo asynchronous operations (e.g., Kafka messages) unte, aa context anedi aa message headers lo pampabadali. Leda, trace akkada break aipotundi. Manam ee correlation ni mana system design lone aalochinchali.

### 3. Operational Resilience (Nirvahana Sthirathvam)

Mana website ki traffic ekkuva ayyi, server crash ayindi anukundam. Ade samayamlo, aa crash gurinchi cheppalsina mana telemetry system (log exporter, collector) kuda crash ayithe? Appudu manaki asalu em jarigindo kuda teliyadu.

Anduke, mana telemetry pipeline kuda resilient ga undali. Deenikosam konni patterns:
*   **Buffering**: Exporter ki data pampadam slow ayithe, telemetry ni konchem sepu memory lo or disk lo store cheyadam.
*   **Circuit Breakers**: Oka exporter fail ayithe, daaniki data pampadam aapi, system మీద load tagginchadam.
*   **Fallback Exporters**: Primary destination fail ayithe, data ni automatic ga secondary destination ki pampadam.

---

## ☕ "Code" Udaharanalu (Code Examples)

Trustworthy telemetry kosam manam instrument cheyalsina konni adanapu (additional) attributes.

```java
// Inside a Span or a structured log

// Context about the code
span.setAttribute("deployment.version", "v1.2.3");
span.setAttribute("feature.flags.active", "new-checkout-flow,beta-user-promo");

// Context about the user
span.setAttribute("user.tier", "premium");
span.setAttribute("user.region", "us-east-1");

// Context about the failure
if (isError) {
    span.setAttribute("error.type", "database_timeout");
    span.setAttribute("retry.attempts", 3);
}
```

---

## 📊 Mermaid Diagram

Trustworthy Telemetry yokka moodu sthambalu (pillars).

```mermaid
graph TD
    subgraph "Foundation"
        A[<b>1. Signal Fidelity</b><br/>(Complete, granular data with context)]
    end

    subgraph "Structure"
        B[<b>2. Correlation Integrity</b><br/>(All signals are linked together)]
    end

    subgraph "Durability"
        C[<b>3. Operational Resilience</b><br/>(The telemetry pipeline is stable)]
    end

    A -- "builds on" --> B;
    B -- "is protected by" --> C;

    C --> D((🏆 Trustworthy Telemetry 🏆));
    B --> D;
    A --> D;

    style D fill:#9f9,stroke:#333,stroke-width:4px
```

---

## ✅ Quick Checks

*   "Signal Fidelity" lo, context ni add cheyadam enduku antha mukhyam?
*   Asynchronous systems lo "Correlation Integrity" ni saadhinchadam (achieve) lo unna oka sadharana samasya enti?
*   "Operational Resilience" ante enti? Daaniki oka udaharanani ivvandi.

---

## 🚀 What's Next?

Ee siddhantalanu manasulo pettukuni, vache adhyayamlo manam "happy path" ni vadilesi, **failure modes** ni instrument cheyadam paina drushti (focus) pedadam.
