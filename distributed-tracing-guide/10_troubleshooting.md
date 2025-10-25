
# 💥 10. Samasyalanu Parishkarinchadam (Troubleshooting)

## Konchem Saaramsham (Summary)

Distributed tracing setup lo vache sadharana (common) samasyalanu ela parishkarinchalo ee adhyayamlo chustam. Missing spans, broken context, mariyu performance degradation lanti vishayalanu manam cover chestam.

## Mukhyamaina Vishayalu (Key Points)

*   **Missing Spans or Incomplete Traces**: Agent load avvakapovadam, unsupported libraries, leda sampling valla spans miss avvachu.
*   **Context Propagation Failures**: Headers sarigga pass avvakapothe, traces break avuthayi.
*   **Performance Degradation**: Tracing valla vache performance overhead ni ela monitor cheyali mariyu tagginchali.

---

## Telugu Vivarana (Telugu Explanation)

### Missing Spans or Incomplete Traces

*   **Agent not loaded**: Application startup logs lo `otel.javaagent` anedi kanipistundo ledo check cheyandi.
*   **Unsupported libraries**: Meeru vaade library, OpenTelemetry [supported list](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/supported-libraries.md) lo undo ledo chudandi. Lekapothe, manual instrumentation cheyali.
*   **Sampling too low**: Sampling rate chala takkuva unte, konni traces miss avuthayi.
*   **Exporter not connected**: OTLP collector endpoint ki network connectivity undo ledo check cheyandi.

### Context Propagation Failures

*   Services madhya `traceparent` header sarigga pass avuthundo ledo `curl` lanti tools tho check cheyandi.

### Performance Degradation Related to Tracing

*   High-cardinality attributes (`user.id`, `request.uuid`) ni aapi, performance ni monitor cheyandi. Ee attributes valla storage mariyu processing cost perugutundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee adhyayamlo Java code ledu, kani `curl` command tho headers ni ela check cheyalo chudandi.

```bash
# Check if traceparent header is propagated
curl -v http://service-b:8080/api --header "traceparent: 00-<trace-id>-<span-id>-01"
```

---

## 📊 Mermaid Diagram

Troubleshooting process ni ee diagram lo chudandi.

```mermaid
graph TD;
    A[Issue Detected] --> B{Missing Spans?};
    B -- Yes --> C[Check Agent Loaded];
    C --> D[Check Sampling Rate];
    D --> E[Check Exporter Connection];
    B -- No --> F{Broken Trace?};
    F -- Yes --> G[Check Headers (`traceparent`)];
    G --> H[Check Message Queue Propagation];
    F -- No --> I{High Overhead?};
    I -- Yes --> J[Reduce Sampling];
    J --> K[Avoid High-Cardinality Attributes];
```

---

## ✅ Quick Checks

*   Spans miss avuthunte, em check cheyali?
*   Context propagation failure ni ela kanukkuntaru?
*   Tracing valla performance aena debba tintunda?

---

## 🚀 What's Next?

Ee guide ni mugisthunnamu. Meeru ippudu Spring Boot 3 lo distributed tracing ni implement cheyadaniki siddhamga unnaru.
