
# 🧩 4. Advanced Conditions - Custom mariyu Web Application

## Konchem Saaramsham (Summary)

Manam ippativaraku Spring Boot ichina built-in conditional annotations ni chusam. Kani, konni sarlu mana logic inka complex ga undavachu (e.g., "A leda B unte," "ee specific Java version unte"). Alaanti samayamlo, manam mana sonta (own) **custom conditions** ni create cheyavachu. Ee adhyayamlo, manam `SpringBootCondition` class ni vaadi, custom logic ni ela rayalo, mariyu web application context aadharanga conditions ni ela pettalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **`@Conditional`**: Ee generic annotation, mana sonta condition class ni oka bean ki apply cheyadaniki vaadatharu.
*   **`SpringBootCondition`**: Mana custom condition class, తప్పనిసరిగా (must) ee class ni extend cheyali.
*   **`getMatchOutcome()`**: Manam ee method ni override chesi, mana custom logic ni rastam. Idi `ConditionOutcome.match()` leda `ConditionOutcome.noMatch()` ni return chestundi.
*   **`@ConditionalOnWebApplication`**: Ee configuration/bean, kevalam oka web application context lo (e.g., Tomcat run avuthunnappudu) matrame load avvali.
*   **`@ConditionalOnNotWebApplication`**: Ee configuration/bean, non-web application context lo (e.g., command-line tool) matrame load avvali.

---

## Telugu Vivarana (Telugu Explanation)

### Custom Conditions ni E_ppudu Vaadali?

Built-in annotations chala scenarios ni cover chestayi, kani ee lanti paristhithulalo manaki custom logic avasaram avuthundi:
*   Classpath lo `Class A` **leda** `Class B` unte, oka bean ni create cheyali.
*   System lo `JAVA_HOME` environment variable, a specific path tho set cheyyabadi unte.
*   Oka specific library yokka version, a certain number kante ekkuva unte.

### Custom Condition ni Ela Rayali?

Moodu simple steps:
1.  **Create a Condition Class**: Oka kottha class create chesi, daanini `SpringBootCondition` tho extend cheyandi.
2.  **Implement `getMatchOutcome()`**: Ee method lopalā, mee custom logic ni rayandi. Ee method ki `ConditionContext` (classpath, environment, etc. ni access cheyadaniki) mariyu `AnnotatedTypeMetadata` (annotation gurinchi vivaralu) vasthayi. Mee logic aadharanga, `ConditionOutcome` object ni return cheyandi.
3.  **Apply with `@Conditional`**: Mee `@Bean` method paina or `@Configuration` class paina, `@Conditional(YourCustomCondition.class)` aney annotation ni pettandi.

### Web Application Conditions

Evi chala straightforward:
*   `@ConditionalOnWebApplication`: Okavela mana application oka web server (Tomcat, Netty) tho run avuthunte, ee condition match avuthundi. Udaharanaku, `DispatcherServlet` ki sambandhinchina beans ni configure chesetappudu idi vaadatharu.
*   `@ConditionalOnNotWebApplication`: Mana application oka simple command-line tool ayithe, ee condition match avuthundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

**1. Custom Condition: `HibernateCondition.java`**
Ee condition, classpath lo `HibernateEntityManager` yokka paatha (old) or kottha (new) version unda leda ani check chestundi.

```java
import org.springframework.boot.autoconfigure.condition.ConditionOutcome;
import org.springframework.boot.autoconfigure.condition.SpringBootCondition;
import org.springframework.context.annotation.ConditionContext;
import org.springframework.core.type.AnnotatedTypeMetadata;
import org.springframework.util.ClassUtils;
import java.util.Arrays;

// Step 1: Extend SpringBootCondition
public class HibernateCondition extends SpringBootCondition {

    private static final String[] CLASS_NAMES = {
        "org.hibernate.ejb.HibernateEntityManager",
        "org.hibernate.jpa.HibernateEntityManager"
    };

    // Step 2: Implement the logic inside getMatchOutcome
    @Override
    public ConditionOutcome getMatchOutcome(ConditionContext context, AnnotatedTypeMetadata metadata) {

        // Ee class names lo, edokaati classpath lo unna kuda, manam match istam.
        return Arrays.stream(CLASS_NAMES)
                .filter(className -> ClassUtils.isPresent(className, context.getClassLoader()))
                .map(className -> ConditionOutcome.match("Found Hibernate class: " + className))
                .findAny()
                .orElse(ConditionOutcome.noMatch("Did not find any Hibernate EntityManager class"));
    }
}
```

**2. Applying the Custom Condition in `MySQLAutoconfiguration.java`**
```java
// ... inside MySQLAutoconfiguration class

@Bean
@ConditionalOnResource(resources = "classpath:mysql.properties")
@Conditional(HibernateCondition.class) // (3) Applying our custom condition
Properties additionalProperties() {
    Properties hibernateProperties = new Properties();
    // ... load hibernate properties
    return hibernateProperties;
}
```

---

## 📊 Mermaid Diagram

Custom Condition yokka execution flow.
```mermaid
graph TD
    A[Spring encounters `@Conditional(MyCondition.class)`];
    A --> B{Instantiates `MyCondition`};
    B --> C{Calls `getMatchOutcome()`};

    subgraph "Inside MyCondition.java"
        C --> D{My custom logic runs<br/>(e.g., checks for classes, env vars, etc.)};
    end

    D --> E{Returns `ConditionOutcome` object};

    alt Outcome is 'match'
        E -- "match" --> F[Bean is created ✅];
    else Outcome is 'noMatch'
        E -- "noMatch" --> G[Bean is skipped ❌];
    end
```

---

## ✅ Quick Checks

*   Built-in conditional annotations sariponappudu manam em cheyali?
*   `SpringBootCondition` class lo manam ye method ni override cheyali?
*   Oka bean kevalam command-line applications lo matrame create avvalante, ye annotation vaadali?

---

## 🚀 What's Next?

Manam ippudu mana auto-configuration ni chala "smart" ga tayaru chesam. Chivariga, adi sarigga pani chesthundo ledo ela test cheyali? Mariyu, user ki adi vaddu anipisthe, daanini ela disable cheyagalaru? Vache adhyayamlo, manam **testing and disabling** gurinchi chustam.
