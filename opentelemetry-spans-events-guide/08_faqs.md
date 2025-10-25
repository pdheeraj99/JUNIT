
# ❓ 8. Taruchu Aduge Prashnalu (FAQs)

## Konchem Saaramsham (Summary)

Ee adhyayamlo, manam OpenTelemetry Spans gurinchi sadharananga adige konni prashnalaku (Frequently Asked Questions) samadhanalu telusukuntam. Evi Span ante enti, daani lifecycle, attributes, mariyu logs tho daani sambandham lanti vishayalanu cover chestayi.

---

### OpenTelemetry Span ante enti?
Oka **Span**, oka trace loని okka chinna operation ni athisuchisthundi (represents). Udaharanaku, oka HTTP request, oka DB query, leda oka function execution. Prathi span lo timing data, attributes, events, mariyu oka unique context (Trace ID, Span ID) untayi. Anni Spans kalisi, oka Trace ni form chestayi.

### Span Lifecycle in OpenTelemetry yedi?
Oka Span yokka jeevitha kaalam (lifecycle) lo sadharananga ee 4 ghattalu (stages) untayi:
1.  **Creation**: Operation modalavvagane, SDK oka kottha Span ni start chestundi.
2.  **Activation**: Aa Span, "current" span ga activate avuthundi.
3.  **Recording**: Span active ga unnappudu, daaniki attributes, events, mariyu status lantiవి record cheyyabadathayi.
4.  **End**: Operation mugisina ventane, Span end avuthundi. Appudu daani final timestamp record ayyi, data anedi backend ki pampabadutundi.

### Span Attribute ante enti?
**Span Attributes** anevi key-value jathalu (pairs). Evi oka operation gurinchi adanapu vivaranalu isthayi. Deenivala manam taruvatha traces ni filter cheyadam sulabham avuthundi.
Udaharanalu: `http.method = "POST"`, `db.system = "postgresql"`, `user.id = "42"`.

### Logs ki mariyu Span Events ki madhya theda enti?
Rendu kuda jarigina vishayalanu chepthayi, kani veru veru sthayilo (levels):
*   **Logs**: Evi standalone messages. Tracing lekunda kuda undavachu. Chala vivaramaina, manushulu chadivela unde samacharam isthayi.
*   **Span Events**: Evi oka Span ki sambandhinchina structured messages. Aa Span yokka timeline lo oka mukhyamaina ghattani (moment) athisuchisthayi.

**Chivariga:** Logs "em jarigindo" chepthayi; Span events "ekkada mariyu eppudu jarigindo" (request flow lo) chepthayi.

### Trace ki mariyu Span ki madhya theda enti?
*   Oka **Trace** anedi, oka request yokka mottham prayananni (entire journey) athisuchisthundi.
*   Oka **Span** anedi, aa prayanam loని okka chinna bhagam (one segment) matrame.

Udaharanaku, oka `checkout` Trace lo `frontend`, `payment-service`, mariyu `inventory-service` aney Spans undavachu.

### Distributed Tracing lo sadharana samasyalu (common challenges) evi?
*   **Over-instrumentation**: Avasaraniki minchi ekkuva Spans create cheyadam.
*   **Inconsistent naming**: Services madhya sambandham leni perlu vaadadam.
*   **High-cardinality attributes**: Storage ni penchi, queries ni slow chese attributes ni vaadadam.
*   **Broken context propagation**: Async boundaries lo trace context ni miss cheyadam.

### OpenTelemetry lo custom events ni Spans ki ela add cheyali?
Manam `span.addEvent()` aney method ni vaadi, custom events ni add cheyavachu.

---
## ☕ Java Code Udaharanalu (Java Code Examples)

Java lo oka Span ki events ni ela add cheyalo chudandi.

```java
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import static io.opentelemetry.api.common.AttributeKey.stringKey;

// ...

public void checkout(String orderId) {
    Tracer tracer = openTelemetry.getTracer("checkout-tracer");
    Span span = tracer.spanBuilder("checkout").startSpan();

    try {
        // Event without attributes
        span.addEvent("Payment request sent");

        // ... some logic ...

        // Event with attributes
        span.addEvent("Payment confirmed", Attributes.of(stringKey("order.id"), orderId));

    } finally {
        span.end();
    }
}
```

---
## 🚀 Guide Mugimpu (Conclusion)

Ee guide tho, meeru OpenTelemetry Spans mariyu Events gurinchi lothaina avగాహన (deep understanding) pondaru. Ee jnananni (knowledge) vaadi, meeru mee systems ni inka manchiga ardham chesukogalaru.
