
# 📉 3. Failure Modes paina Drushti (Focus)

## Konchem Saaramsham (Summary)

Manam observability ni design chesetappudu, sadharananga "happy path" gurinchi matrame aalochistham — ante, anni sarigga jariginappudu emavuthundi ani. Kani, incidents vachinappudu manaki asalu avasaramainadi "unhappy path" data. Ee adhyayamlo, manam mana drushtikonaanni (perspective) marchi, **failure modes** (samasya vachhe vidhanalu) mariyu **recovery behaviors** (system malli sarididdukune prayatnalu) ni ela instrument cheyalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **Shift from Happy Path**: Kevalam `signup_rate` lanti success metrics ni matrame kakunda, `signup_abandonment_reasons` lanti failure metrics ni kuda track cheyali.
*   **Instrument Business Failures**: Vyaparaniki sambandhinchina (business-relevant) failures ni instrument cheyadam chala mukhyam.
*   **Track Recovery Behaviors**: Mana system samasyalanu svayanga (automatically) sarididdukovadaniki try chestunnappudu, aa prayatnalanu (attempts) manam record cheyali. Udaharanalu:
    *   `timeout_events`
    *   `retry_attempts`
    *   `circuit_breaker.tripped`
    *   `degraded_path_used` (e.g., fallback system)

---

## Telugu Vivarana (Telugu Explanation)

Manam `payment_processing_success_rate` aney metric ni track chestunnam anukundam. Adi 99.9% unnantha varaku, andaru santhoshamga untaru. Kani, adi 95% ki padipoyinappudu, manaki "enduku padipoyindi?" aney prashnaku samadhanam kavali. Kevalam success rate ni chusthe, aa samadhanam dorakadu.

Anduke, manam mana instrumentation paddhatini marachali.

**Success Metric ki బదులుగా (Instead of), Failure Mode ni Track Cheyadam:**

*   `signup_funnel_completion_rate` (Success) ki బదులుగా, `signup_funnel_abandonment_reasons` (Failure) ni track cheyandi. Appudu users ye step lo drop avuthunnaro telustundi.
*   `payment_processing_success_rate` (Success) ki బదులుగా, `payment_retry_attempts` mariyu `payment_fallback_used` (Failure/Recovery) ni track cheyandi. Appudu primary payment gateway fail ayithe, system ela react avutundo telustundi.

**System Recovery Behaviors ni Instrument Cheyadam:**

Mana modern systems chala "self-healing" features tho vasthayi. Oka service down ayithe, vere service ki traffic divert cheyadam (circuit breaker), leda fail ayina request ni malli pampadam (retry) lantiవి. Ee ghatanalu (events) anevi, system lopalā em jarugutundo cheppe chala viluvaina sankethalu (valuable signals).

Manam ee signals ni miss chesukunte, manam samasyani ardham chesukune avakasanni kolipothamu (lose the opportunity). Anduke, ee lanti events jariginappudu, manam తప్పనిసరిగా (mandatorily) logs, metrics, leda trace events ni generate cheyali.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Oka payment processing method lo, failure mariyu recovery ni ela instrument cheyavacho chudandi.

```java
public void processPayment(Order order) {
    Span span = tracer.spanBuilder("processPayment").startSpan();
    span.setAttribute("order.id", order.getId());

    int maxRetries = 3;
    for (int i = 0; i < maxRetries; i++) {
        try {
            // External payment gateway ni call cheyadam
            callPaymentGateway(order);

            span.addEvent("Payment successful");
            span.setStatus(StatusCode.OK);

            // Metric ni increment cheyadam
            // paymentSuccessCounter.increment();
            return;

        } catch (TimeoutException e) {
            // (1) Instrumenting failure and recovery behavior
            span.addEvent("Payment gateway timed out", Attributes.of(stringKey("retry.attempt"), String.valueOf(i + 1)));

            // Metric ni increment cheyadam
            // paymentTimeoutCounter.increment();
            // paymentRetryCounter.increment();

            if (i == maxRetries - 1) {
                span.setStatus(StatusCode.ERROR, "Payment failed after multiple retries");
                span.recordException(e);
                throw new RuntimeException("Payment failed", e);
            }
        }
    }
}
```

---

## 📊 Mermaid Diagram

Happy Path vs. Failure-Aware Instrumentation madhya theda.

```mermaid
graph TD
    subgraph "Happy Path Instrumentation"
        direction LR
        A["signup_rate: 98%"] --> B((All Good 👍));
    end

    subgraph "Failure-Aware Instrumentation"
        direction TB
        C["signup_rate: 98%"];
        D["abandonment_reasons<br/>(email_validation: 1.5%,<br/>password_strength: 0.5%)"];
        C --> E{Holistic View};
        D --> E;
        E --> F((Actionable Insights 💡));
    end

    style B fill:#9f9,stroke:#333,stroke-width:2px
    style F fill:#9cf,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   "Happy Path" instrumentation lo unna pradhana lopam (flaw) enti?
*   System recovery behaviors ki konni udaharanalu ivvandi.
*   `circuit_breaker.tripped` aney event ni track cheyadam valla, manaki emi telustundi?

---

## 🚀 What's Next?

Manam ippudu "em" track cheyalo nerchukunnam. Kani, ee data antha manam store cheyagalama? Ledu. Anduke manam **sampling** vaadatham. Kani, ee sampling ye chala sarlu samasyalaku karanam avuthundi. Vache adhyayamlo, manam trace sampling lo unna samasyalanu chustam.
