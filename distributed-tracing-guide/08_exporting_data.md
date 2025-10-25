
# 📤 8. Data ni Export Cheyadam (Exporting Data)

## Konchem Saaramsham (Summary)

Mana Spring Boot application traces ni generate cheyadam modalettaka, aa data ni manam oka observability backend ki pampali. Akkada manam aa data ni store chesi, query chesi, visualize cheyavachu. Ee adhyayamlo, manam OTLP (OpenTelemetry Protocol) ni vaadi, data ni ela export cheyalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **OTLP (OpenTelemetry Protocol)**: Idi telemetry data (traces, metrics, logs) ni pampadaniki standard protocol. Idi gRPC (port 4317) leda HTTP (port 4318) mida pani chestundi.
*   **Common Backends**: Jaeger, Zipkin, Prometheus/Grafana Tempo lanti chala backends OTLP ni support chestayi.
*   **Managed Cloud Services**: AWS X-Ray, Google Cloud Trace, and Azure Application Insights lanti cloud services kuda OTLP ni support chestayi.
*   **Data Security**: Trace data lo sensitive information undavachu, daanini manam mask cheyali. Access control, encryption, mariyu retention policies ni set cheyadam mukhyam.

---

## Telugu Vivarana (Telugu Explanation)

### Configure OTLP Exporters

OTLP, telemetry data ni pampadaniki aadhunika mariyu vendor-neutral maargam. Mana application nunchi traces ni OTLP collector ki pampadaniki, manam Java Agent lo ee properties ni configure cheyavachu:

```properties
# OTLP over gRPC
otel.exporter.otlp.endpoint=http://localhost:4317
otel.traces.exporter=otlp

# OTLP over HTTP
otel.exporter.otlp.traces.endpoint=http://localhost:4318/v1/traces
otel.traces.exporter=otlp
```

### Use Managed Cloud Tracing Services

Manam swanthamga (on-premise) Jaeger or Zipkin ni maintain cheyakapothe, AWS, Google Cloud, or Azure lanti cloud providers ichhe managed services ni vaadukovachu.

### Address Data Security and Privacy

Trace data lo users yokka personal information, passwords, leda vere sensitive data undakudadu. Manam custom logic raasi, ee data ni mask (daachipettadam) cheyali.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee adhyayamlo code examples levu, kevalam configuration matrame.

---

## 📊 Mermaid Diagram

Data export flow ni ee diagram lo chudandi.

```mermaid
graph TD;
    subgraph "Application"
      A[Spring Boot App with OTel] --> B{OTLP Exporter};
    end

    subgraph "Collector (Optional)"
      B --> C[OpenTelemetry Collector];
    end

    subgraph "Backends"
      C --> D[Jaeger];
      C --> E[Prometheus/Tempo];
      C --> F[Cloud Services];
    end
```

---

## ✅ Quick Checks

*   OTLP ante enti? Adi ye ports mida pani chestundi?
*   Jaeger ki data pampadaniki em configuration avasaram?
*   Trace data lo unna sensitive information ni ela handle cheyali?

---

## 🚀 What's Next?

Vache adhyayamlo, manam distributed tracing lo unna best practices gurinchi nerchukuntam.
