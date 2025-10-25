
# ⚙️ 3. Conditional Annotations - Property mariyu Resource Conditions

## Konchem Saaramsham (Summary)

Mana auto-configuration ni inka "smart" ga cheyadaniki, Spring Boot manaki inka konni conditional annotations isthundi. Ee adhyayamlo, manam `application.properties` lo unna values aadharanga (`@ConditionalOnProperty`) leda classpath lo oka specific file unda leda aney aadharanga (`@ConditionalOnResource`) beans ni ela create cheyalo nerchukuntam. Idi mana configuration ni chala flexible ga chestundi.

## Mukhyamaina Vishayalu (Key Points)

*   **`@ConditionalOnProperty`**: Oka Spring Environment property unda leda, unte daani value emiti aney aadharanga oka bean ni load chestundi.
    *   `name`: Property yokka peru.
    *   `havingValue`: Aa property ki ee specific value unte ne load cheyi.
    *   `matchIfMissing`: Okavela aa property asalu lekapothe em cheyali anedi cheptundi.
*   **`@ConditionalOnResource`**: Classpath lo oka specific resource (file) unte matrame, ee bean ni load cheyi.
*   **`@PropertySource`**: Mana configuration class ki, `application.properties` kakunda, vere oka custom properties file ni link cheyadaniki idi vaadatharu.

---

## Telugu Vivarana (Telugu Explanation)

### Property Conditions (`@ConditionalOnProperty`)

Idi chala upayogakaramaina annotation. Deenitho, manam mana user ki, properties file dwarā mana auto-configuration ni control chese shakti ni isthunnam.

Udaharanaku, manam rendu rakala `DataSource` configurations ivvalanukuntunnam:
1.  **Local Development**: Default settings tho, oka local database (`myDb`) ki connect avvadaniki.
2.  **Custom Production**: User, thana sonta database URL, username, password ni properties lo isthe, daaniki connect avvadaniki.

Ee scenario ni manam `@ConditionalOnProperty` tho chala easy ga handle cheyavachu. Manam `usemysql` aney oka property ni define chesi:
*   `usemysql=local` ayithe, local `DataSource` bean ni create cheyi.
*   `usemysql=custom` ayithe, custom `DataSource` bean ni create cheyi.

### Resource Conditions (`@ConditionalOnResource`)

Ee annotation, "classpath lo `mysql.properties` aney file unte matrame, ee bean ni create cheyi" lanti rules kosam vaadatharu.

Udaharanaku, manam Hibernate ki sambandhinchina (Hibernate-specific) properties ni (e.g., `hibernate.dialect`, `hibernate.hbm2ddl.auto`) oka separate `Properties` bean lo load cheyalani anukuntunnam. Kani, ee properties anni oka specific file lo unte ne, aa bean create avvali. Alaantappudu, manam ee annotation ni vaadatham.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

**1. `mysql.properties` File (`src/main/resources` lo)**
```properties
# Ee property aadharanga manam ye DataSource ni create cheyalo decide avuthunnam
usemysql=local

# Custom DataSource kosam properties (usemysql=custom ayithe)
# mysql.url=jdbc:mysql://prod-db:3306/prodDb
# mysql.user=produser
# mysql.pass=prodpass

# Hibernate properties
mysql-hibernate.dialect=org.hibernate.dialect.MySQLDialect
mysql-hibernate.show_sql=true
mysql-hibernate.hbm2ddl.auto=create-drop
```

**2. `MySQLAutoconfiguration.java` (Updated)**
```java
@Configuration
@ConditionalOnClass(DataSource.class)
@PropertySource("classpath:mysql.properties") // (1) Link the properties file
public class MySQLAutoconfiguration {

    @Autowired
    private Environment env; // To read properties

    @Bean
    @ConditionalOnProperty(name = "usemysql", havingValue = "local") // (2)
    @ConditionalOnMissingBean
    public DataSource localDataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setDriverClassName("com.mysql.cj.jdbc.Driver");
        dataSource.setUrl("jdbc:mysql://localhost:3306/myDb?createDatabaseIfNotExist=true");
        dataSource.setUsername("mysqluser");
        dataSource.setPassword("mysqlpass");
        return dataSource;
    }

    @Bean
    @ConditionalOnProperty(name = "usemysql", havingValue = "custom") // (3)
    @ConditionalOnMissingBean
    public DataSource customDataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setDriverClassName("com.mysql.cj.jdbc.Driver");
        dataSource.setUrl(env.getProperty("mysql.url"));
        dataSource.setUsername(env.getProperty("mysql.user"));
        dataSource.setPassword(env.getProperty("mysql.pass"));
        return dataSource;
    }

    @Bean
    @ConditionalOnResource(resources = "classpath:mysql.properties") // (4)
    Properties additionalProperties() {
        Properties hibernateProperties = new Properties();
        hibernateProperties.setProperty("hibernate.hbm2ddl.auto", env.getProperty("mysql-hibernate.hbm2ddl.auto"));
        hibernateProperties.setProperty("hibernate.dialect", env.getProperty("mysql-hibernate.dialect"));
        // ... set other properties
        return hibernateProperties;
    }
}
```

---

## 📊 Mermaid Diagram

`@ConditionalOnProperty` yokka decision flow.
```mermaid
graph TD
    A{Start Bean Creation};
    A --> B{Read `usemysql` property from environment};
    B --> |Value is 'local'| C[Create `localDataSource` bean ✅];
    B --> |Value is 'custom'| D[Create `customDataSource` bean ✅];
    B --> |Value is something else, or missing| E[Do nothing ❌];

    style C fill:#9f9,stroke:#333,stroke-width:2px
    style D fill:#9f9,stroke:#333,stroke-width:2px
    style E fill:#f77,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Oka feature ni `application.properties` lo `true`/`false` tho enable/disable cheyadaniki ye annotation vaadatharu?
*   `@ConditionalOnProperty` lo `havingValue` attribute yokka upayogam enti?
*   Oka configuration, kevalam `log4j2.xml` file unte matrame load avvali. Daaniki ye annotation vaadatharu?

---

## 🚀 What's Next?

Manam ippudu chala built-in conditions ni chusam. Kani, okavela mana requirement inka complex ga unte? "Classpath lo `Hibernate` *leda* `EclipseLink` unte" lanti custom logic rayalsi vasthe em cheyali? Vache adhyayamlo, manam mana sonta custom conditions ni ela rayalo nerchukuntam.
