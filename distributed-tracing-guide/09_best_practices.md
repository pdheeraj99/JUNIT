
# 👍 9. Uttama Paddatulu (Best Practices)

## Konchem Saaramsham (Summary)

Tracing data ni upayogakaranga (useful) undalanukunte, manam konni uttama paddatulanu paatinchali. Ee adhyayamlo, manam spans ki saraina perulu pettadam, avasaramaina attributes ni add cheyadam, mariyu sampling ni strategic ga vaadadam lanti vishayalanu chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **Consistent Naming Conventions for Spans**: Spans ki vivaranatmaka (descriptive) perulu pettali.
*   **Add Relevant Attributes for Context**: Spans ki business (`customer.id`) mariyu technical (`http.status_code`) context ni add cheyali.
*   **Manage Sampling Strategically**: Anni traces ni collect cheyakunda, konni matrame collect cheyadam.
*   **Use Trace Data for Monitoring and Alerting**: Trace data ni vaadi, error rates mariyu latency kosam alerts set cheyavachu.
*   **Minimize Performance Overhead**: Tracing valla vache performance overhead ni tagginchali.

---

## Telugu Vivarana (Telugu Explanation)

### Consistent Naming Conventions for Spans

Spans ki manchi perulu pettadam chala mukhyam. Udaharanaku, `UserService.getUserById` lanti peru, aa span em chestundo spashtanga cheptundi. Peru lo unique values (IDs, timestamps) pettakudadu, vaatini attributes lo pettali.

### Add Relevant Attributes for Context

Attributes, spans ki ekkuva samacharam (information) istayi.
*   **Business Context**: `customer.id`, `order.id` lanti business values.
*   **Technical Context**: `db.system`, `http.status_code` lanti technical details.
*   **Error Details**: `error.type`, `error.message` lanti error information.

### Manage Sampling Strategically

High-traffic systems lo, prathi request ni trace cheyadam chala kharchu (expensive) tho కూడుకున్న పని. Anduke, manam sampling vaadutamu.
*   **Head Sampling**: Request start ayinappude, trace cheyala vadda anedi decide avuthundi.
*   **Tail Sampling**: Request complete ayyaka, trace cheyala vadda anedi decide avuthundi (errors or high latency unte trace cheyadam).

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Span ki attributes ela add cheyalo ee code lo chudandi.

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;

// ...

public void processOrder(String orderId, String customerId) {
    Span span = tracer.spanBuilder("processOrder").startSpan();
    try {
        // Add business and technical attributes
        span.setAttribute("order.id", orderId);
        span.setAttribute("customer.id", customerId);
        span.setAttribute("http.method", "POST");

        // ... business logic ...

    } catch (Exception e) {
        span.setStatus(io.opentelemetry.api.trace.StatusCode.ERROR, e.getMessage());
        span.recordException(e);
        throw e;
    } finally {
        span.end();
    }
}
```

---

## 📊 Mermaid Diagram

Sampling strategies ni ee diagram lo chudandi.

```mermaid
graph TD;
    A[Request Starts] --> B{Head Sampling};
    B -- Sampled --> C[Collect all spans];
    B -- Not Sampled --> D[Discard all spans];

    E[Request Ends] --> F{Tail Sampling};
    F -- Error or High Latency --> G[Collect Trace];
    F -- Normal --> H[Discard Trace];
```

---

## ✅ Quick Checks

*   Span peru lo `userId` ni enduku pettakudadu?
*   Head sampling ki mariyu tail sampling ki madhya theda enti?
*   Business context attributes ki oka udaharanani ivvandi.

---

## 🚀 What's Next?

Vache adhyayamlo, manam distributed tracing lo vache sadharana samasyalanu (common issues) ela troubleshoot cheyalo nerchukuntam.
