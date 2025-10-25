
# 📡 7. Spans vs. Vere Observability Signals

## Konchem Saaramsham (Summary)

OpenTelemetry lo kevalam traces matrame kaadu, `metrics` mariyu `logs` kuda untayi. Ee adhyayamlo, manam ee moodu "observability pillars" (sthambalu) gurinchi, mariyu avi okadanitho okati ela kalisi pani chestayo nerchukuntam. Spans anevi, ee pedda chithram (bigger picture) lo oka mukhyamaina bhagam matrame.

## Mukhyamaina Vishayalu (Key Points)

*   **Spans and Metrics**: Metrics anevi system-wide trends ni chupisthayi (e.g., average latency, error rate). Spans anevi okka individual request yokka kathanu chepthayi.
*   **Spans and Logs**: Logs anevi code-level lo em jarigindo chepthayi (e.g., variable values, exceptions). Spans anevi aa logs ki structural context isthayi.
*   **Correlation is Key**: Ee moodu signals ni `Trace ID` tho kalipinappude, manaki asaluaina observability vastundi. "What" happened (Metric), "Where" it happened (Span), and "Why" it happened (Log) anedi telustundi.

---

## Telugu Vivarana (Telugu Explanation)

### Spans and Metrics: Rendhu Dୃక్కోణాలు (Two Perspectives)

Metrics mariyu Spans, rendu kuda performance ni kolavadanike (to measure), kani veru veru konalalo.

**Metrics** anevi samanyamga (generally) aggregates. Avi ee lanti prashnalaku samadhanam isthayi:
*   "Gata nimishamlo enni checkout requests fail ayyayi?"
*   `/api/orders` yokka 95th percentile latency entha?

Metrics manaki "emaina samasya unda?" ani chepthayi. Avi dashboards mariyu alerting ki chala manchivi.

**Spans** (traces lo bhagam) anevi, okka individual execution gurinchi chepthayi. Avi ee lanti prashnalaku samadhanam isthayi:
*   "Ee okka checkout request ki 2.3 seconds enduku pattindi?"
*   "Ee latency ki ye downstream service karanam?"

**Chivariga (In short):** Metrics samasyani gurtisthayi. Spans aa samasya ekkada, enduku vachindo kanipettadaniki sahayam chestayi.

### Spans and Logs:

**Logs** anevi chala vivaramaina (detailed) samacharam isthayi. Avi code-level lo em jarigindo chepthayi.
Udaharanalu:
`INFO checkout-service Order validated for user 321`
`ERROR payment-service Payment gateway timeout`

**Spans** anevi ee logs ki oka structure ni isthayi. Oka slow span manaki samasya ekkada undo chupisthe, aa span ki sambandhinchina logs aa samayamlo em jarigindo chepthayi.

The most powerful setup is when your logs automatically include the `Trace ID` and `Span ID`. Appudu, manam oka trace viewer lo span ni click chesi, direct ga aa span ki sambandhinchina logs ni chudavachu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Mana application logs lo `Trace ID` ni `Span ID` ni ela include cheyalo chudandi. Chala logging frameworks (Logback, Log4j2) ki OpenTelemetry automatic ga ee context ni add chestundi.

```java
import io.opentelemetry.api.trace.Span;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

// ...

public class OrderService {
    private static final Logger logger = LoggerFactory.getLogger(OrderService.class);

    public void processOrder(String orderId) {
        // Assume a span is already active here (from an incoming request)
        Span currentSpan = Span.current();

        // Ee logging framework OTel tho configure cheyyabadithe,
        // adi automatic ga trace_id and span_id ni log lo add chestundi.
        logger.info("Processing order {}", orderId);

        // Manam manual ga kuda cheyavachu, kani sadharananga avasaram ledu.
        String traceId = currentSpan.getSpanContext().getTraceId();
        logger.info("This log is part of Trace ID: {}", traceId);
    }
}
```
**Example Log Output (with OTel instrumentation):**
`2025-10-25 10:30:00 INFO [trace_id=abc... span_id=def...] com.example.OrderService - Processing order 123`

---

## 📊 Mermaid Diagram

Observability యొక్క moodu sthambalu (pillars) ela pani chestayo chudandi.

```mermaid
graph TD
    A[Alert Fires: "P99 Latency > 2s"] -- "1. What is wrong?" --> B{Metrics};
    B --> C{Developer Investigates};
    C -- "2. Where is it slow?" --> D[Drill down to a slow Trace];
    subgraph "Trace/Spans"
        D
    end
    C -- "3. Why did it fail?" --> E[Correlate to Logs];
    subgraph "Logs"
        E
    end

    style B fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#9cf,stroke:#333,stroke-width:2px
    style E fill:#9f9,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Metrics ki mariyu Spans ki unna pradhana (main) theda enti?
*   Logs mariyu Spans okadaniki okati ela sahayam chesukuntayi?
*   Observability lo "correlation" ante enti?

---

## 🚀 What's Next?

Vache adhyayamlo, manam OpenTelemetry Spans gurinchi sadharananga adige prashnalaku samadhanalu chustam (FAQs).
