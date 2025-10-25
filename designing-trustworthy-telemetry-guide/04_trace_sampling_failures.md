
# 🎲 4. Trace Sampling - Incident Time lo Enduku Fail Avuthundi?

## Konchem Saaramsham (Summary)

Anni traces ni store cheyadam chala kharchu tho kudina pani, anduke manam **sampling** vaadatham. Kani, manam vaade sadharana sampling paddhati (`head-based sampling`), incident vachinappudu manaki avasaramaina error traces ne miss chestundi. Ee adhyayamlo, manam ee samasya gurinchi, mariyu daaniki parishkaramaina `tail-based sampling` gurinchi nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **Head-Based Sampling**: Request modalavvagane, daanini trace cheyala vadda anedi decide cheyadam. Idi sadharananga oka fixed percentage (e.g., 1%) aadharanga pani chestundi.
*   **The Problem with Head-Based Sampling**: Request yokka result (success/failure) teliyaka munde ee nirnayam (decision) teesukuntundi. Deenivala, appudappudu vachhe (rare) errors ni adi random ga miss chestundi.
*   **Tail-Based Sampling**: Request mottham complete ayi, trace antha collect ayyaka, aa trace ni store cheyala vadda anedi decide cheyadam. Idi OpenTelemetry Collector lo jarugutundi.
*   **Advantages of Tail-Based Sampling**: Manam "100% errors ni sample cheyi," leda "slow requests ni sample cheyi" lanti intelligent rules rayavachu.
*   **Missing Spans**: Okavela oka trace sample ayina kuda, daaniloni konni spans (e.g., crash ayina service nunchi) miss avvachu.

---

## Telugu Vivarana (Telugu Explanation)

### Saraina Requests Capture Avvavu (Wrong Requests Captured)

Chala systems lo, **head-based sampling** vaadatharu. Ante, oka request mana system loki raagane, manam oka coin toss chesi (e.g., 1% chance tho), "ee request ni mottham trace cheddam" ani decide avuthunnam.

Normal time lo, idi parledu. Kani, oka incident vachinappudu, mana error rate 0.1% nunchi 15% ki perigindi anukundam. Ee 15% errors lo, mana 1% sampling valla, manam kevalam 100 lo 1 error trace ni matrame chudagalam. Manaki atyavasaramaina samacharame miss aipotunnam!

### Parishkaram: Tail-Based Sampling

Ee samasyani **tail-based sampling** parishkaristundi. Ee paddhatilo, manam OpenTelemetry Collector lo, oka request ki sambandhinchina anni spans vachhe varaku wait chestam. Aa trace mottham chusaka, manam rules apply chestam.
Udaharanalu:
*   Ee trace lo `status=ERROR` unda? Ayithe **100% sample cheyi**.
*   Ee trace yokka duration `> 500ms` unda? Ayithe **50% sample cheyi**.
*   Migilina anni normal traces ni **1% sample cheyi**.

Deenivala, manam storage cost ni control chesthu ne, anni mukhyaమైన traces ni store chesukogalam.
**Trade-offs**: Ee paddhatiki Collector lo ekkuva memory avasaram, mariyu konni seconds latency add avuthundi.

### Spans Missing Avvadam (Missing Spans)

Oka trace sample ayina kuda, adi incomplete ga undavachu. Endukante:
*   Oka service, spans ni exporter ki pampaka munde crash avvachu.
*   Network issues valla, spans drop avvachu.

Anduke, mana telemetry pipeline anedi resilient ga undali (mundu adhyayamlo cheppinattu). Buffering, retries, mariyu fallbacks lanti patterns ni vaadali.

---

## ☕ "Code" Udaharanalu (Code Examples)

OpenTelemetry Collector lo `tail_sampling` processor ni ela configure cheyavacho, ee example lo chudandi.

```yaml
# otel-collector-config.yaml

processors:
  tail_sampling:
    decision_wait: 10s # Wait for 10 seconds for all spans in a trace
    policies:
      # (1) Policy to sample all traces with an ERROR status
      - name: sample-errors
        type: status_code
        status_code:
          status_codes: [ERROR]

      # (2) Policy to sample traces that are slow
      - name: sample-slow-requests
        type: latency
        latency:
          threshold_ms: 500

      # (3) Default policy for all other traces
      - name: sample-everything-else
        type: probabilistic
        probabilistic:
          sampling_percentage: 1.0

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [otlp]
```

---

## 📊 Mermaid Diagram

Head-Based vs. Tail-Based Sampling.

```mermaid
graph TD
    A[Request Arrives] --> B{Head-Based Sampling};
    B -- "1% Chance" --> C[Trace is Sampled];
    B -- "99% Chance" --> D[Trace is Dropped];

    C --> E{Request processing...};
    E -- "Results in ERROR!" --> F((But what if it was Dropped?));

    style F fill:#f77,stroke:#333,stroke-width:2px

    subgraph " "
        G[Request Arrives] --> H{Request processing...};
        H --> I{Trace is Complete (with ERROR status)};
        I --> J{Tail-Based Sampling};
        J -- "Rule: status==ERROR" --> K((Trace is ALWAYS Kept! 👍));
    end

    style K fill:#9f9,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Head-based sampling lo unna pradhana samasya enti?
*   Tail-based sampling, head-based sampling kante enduku better?
*   Tail-based sampling vaadatam lo unna konni trade-offs evi?

---

## 🚀 What's Next?

Manam ippudu sampling gurinchi chusam. Kani, traces and signals unna kuda, vaatini kalapadaniki (correlate) chala samasyalu vasthayi. Vache adhyayamlo, manam ee correlation samasyalanu, mariyu vaati parishkaralanu chustam.
