
# 🚦 2. Conditional Annotations - Class mariyu Bean Conditions

## Konchem Saaramsham (Summary)

Mana auto-configuration, user yokka custom configuration tho clash avvakudadu. User, thana sonta (own) `DataSource` bean ni isthe, mana auto-configuration "Oh, user already provide chesaru, nenu inka create cheyanu" ani venakki thaggali (back away). Ee "smart" behavior ni saadhinchadaniki, Spring Boot manaki **Conditional Annotations** ni isthundi. Ee adhyayamlo, manam class mariyu bean aadharanga (based on) conditions ni ela pettalo chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **`@ConditionalOnClass`**: Classpath lo oka specific class unte matrame, ee configuration/bean ni load cheyi.
*   **`@ConditionalOnMissingClass`**: Classpath lo oka specific class lenappudu matrame, ee configuration/bean ni load cheyi.
*   **`@ConditionalOnBean`**: Application context lo vere oka specific bean unte matrame, ee bean ni create cheyi.
*   **`@ConditionalOnMissingBean`**: Application context lo oka specific bean lekapothe matrame, ee bean ni create cheyi. Idi auto-configuration lo atyanta ekkuvaga vaadatharu.

---

## Telugu Vivarana (Telugu Explanation)

### Class Conditions (`@ConditionalOnClass`)

Ee annotation, mana configuration class paina pettadam chala sadharanam. Idi oka "pre-check" laantidi.

Udaharanaku, manam MySQL database kosam auto-configuration rastunnam. Asalu user, `spring-boot-starter-data-jpa` lanti dependency ni add cheyakapothe, `javax.sql.DataSource` aney class ye classpath lo undadu. Alaantappudu, mana database configuration ni load cheyadam anavasaram.

Anduke, manam mana configuration class paina `@ConditionalOnClass(DataSource.class)` ani pedatham. Ante, "classpath lo `DataSource` aney class unte tappa, ee configuration class ni asalu consider cheyaku" ani Spring ki chepthunnam.

### Bean Conditions (`@ConditionalOnBean` / `@ConditionalOnMissingBean`)

Ee annotations, manam individual `@Bean` methods paina pedatham.

**`@ConditionalOnMissingBean`:**
Idi chala mukhyamainadi. Mana `MySQLAutoconfiguration` oka default `DataSource` bean ni create chestundi anukundam. Kani, user ki vere settings tho (e.g., connection pool properties) `DataSource` kavali. Appudu, user thana sonta `@Bean` ni define chestadu.

Ee samayamlo, mana auto-configuration create chese bean, user bean tho clash avuthundi. Anduke, manam mana `@Bean` method paina `@ConditionalOnMissingBean` ani pedatham. Appudu Spring Boot munduga check chestundi: "Ee application lo `DataSource` type tho vere bean emaina unda?". Unte, mana bean ni skip chestundi. Lekapothe, create chestundi.

**`@ConditionalOnBean`:**
Idi deeniki opposite. "Ee application lo `dataSource` aney peru tho bean unte matrame, na `entityManagerFactory` bean ni create cheyi" lanti rules kosam idi vaadatharu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Mana `MySQLAutoconfiguration` class ni ippudu ee conditions tho update cheddam.

```java
import javax.sql.DataSource;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@ConditionalOnClass(DataSource.class) // (1) Only load if DataSource class is present
public class MySQLAutoconfiguration {

    // ... other beans like dataSource ...

    @Bean
    @ConditionalOnBean(name = "dataSource") // (2) Only create if a 'dataSource' bean exists
    @ConditionalOnMissingBean // (3) Only create if an EntityManagerFactory bean DOES NOT exist
    public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
        // ... code to create and configure the entity manager factory
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        // em.setDataSource(dataSource());
        // em.setPackagesToScan("com.baeldung.autoconfiguration.example");
        // ...
        return em;
    }

    @Bean
    @ConditionalOnMissingBean(type = "JpaTransactionManager") // (4) Only create if no other bean of this TYPE exists
    JpaTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(entityManagerFactory);
        return transactionManager;
    }
}
```

---

## 📊 Mermaid Diagram

Ee conditional logic yokka decision flow.

```mermaid
graph TD
    A{Start Auto-Configuration};
    A --> B{Is `DataSource` class in classpath?};
    B -- No --> C[Stop. Do nothing.];
    B -- Yes --> D{Is a bean of type `EntityManagerFactory` already defined by the user?};
    D -- Yes --> E[Skip auto-configured `entityManagerFactory`];
    D -- No --> F{Is a bean named `dataSource` present?};
    F -- No --> E;
    F -- Yes --> G[Create `entityManagerFactory` bean ✅];

    style G fill:#9f9,stroke:#333,stroke-width:2px
    style C fill:#f77,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   `@ConditionalOnClass` ki oka practical use-case cheppandi.
*   Auto-configuration lo, `@ConditionalOnBean` kante `@ConditionalOnMissingBean` enduku ekkuvaga kanipistundi?
*   `@ConditionalOnMissingBean` anedi kevalam bean type aadharanga ne kakunda, bean `name` aadharanga kuda pani chestunda? (Hint: Yes!)

---

## 🚀 What's Next?

Manam ippudu classpath mariyu vere beans aadharanga conditions ni chusam. Kani, `application.properties` file lo unna values aadharanga, leda oka specific file unda leda aney aadharanga kuda manam conditions pettavachu. Vache adhyayamlo, manam ee **Property and Resource Conditions** gurinchi chustam.
