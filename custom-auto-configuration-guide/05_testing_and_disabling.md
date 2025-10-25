
# ✅ 5. Testing mariyu Disabling Auto-Configuration

## Konchem Saaramsham (Summary)

Manam ippudu oka powerful, conditional auto-configuration ni create chesam. Kani, adi asalu panicheshtundo ledo ela verify cheyali? Mariyu, mana library ni vaade user ki, ee auto-configuration vaddu anipisthe, daanini avalu (they) ela aapeyagalaru (disable)? Ee chivari adhyayamlo, manam ee rendu mukhyaమైన vishayalanu chustam: **testing** mariyu **disabling**.

## Mukhyamaina Vishayalu (Key Points)

*   **Testing**: Mana auto-configuration ni test cheyadaniki, manam oka sadharana `@SpringBootTest` integration test ni rayavachu. Test run ayinappudu, Spring Boot mana auto-configuration ni load chesi, beans ni create chestundi. Manam aa beans ni `@Autowired` chesukuni, avi sarigga pani chestunnayo ledo verify cheyavachu.
*   **Disabling**: Oka user, mana auto-configuration ni disable cheyadaniki rendu mukhyaమైన maargalu (ways) unnai:
    1.  **Annotation tho**: `@SpringBootApplication` or `@EnableAutoConfiguration` annotation lo `exclude` attribute ni vaadi.
    2.  **Property tho**: `application.properties` file lo `spring.autoconfigure.exclude` aney property ni set chesi.

---

## Telugu Vivarana (Telugu Explanation)

### Auto-Configuration ni Ela Test Cheyali?

Mana `MySQLAutoconfiguration` anedi, `MyUserRepository` (oka Spring Data JPA repository) pani cheyadaniki కావలసిన `DataSource`, `EntityManagerFactory` lanti beans anniటిni create chestundi anukundam.

Ee vishayanni test cheyadaniki, manam oka JUnit test rayavachu. Ee test lo:
1.  Manam oka `@SpringBootApplication` tho unna test application class ni create chestam.
2.  Test class paina `@SpringBootTest` aney annotation pedatham.
3.  Test lopalā, `MyUserRepository` ni `@Autowired` tho inject chesukuntam.
4.  Aa repository tho oka simple database operation (e.g., `save()`) chesi chustam.

Okavela ee `save()` operation, a exception lekunda successful ga jarigithe, ante ardham: mana auto-configuration sarigga `DataSource` ni mariyu vere beans ni configure chesindi ani!

### Auto-Configuration ni Ela Disable Cheyali?

Manam create chesina auto-configuration chala upayogakaramainadi avvachu, kani prathi user ki adi avasaram undadu. Okavela user, MySQL kakunda, PostgreSQL vaadalanukunte, mana `MySQLAutoconfiguration` anavasaram. Appudu avalu daanini easy ga disable cheyagalagali.

**1. `@EnableAutoConfiguration(exclude=...`) tho:**
User, thana main application class lo, mana configuration class ni exclude cheyavachu.
```java
@SpringBootApplication(exclude = {MySQLAutoconfiguration.class})
public class UserApplication {
    // ...
}
```

**2. `spring.autoconfigure.exclude` Property tho:**
Idi inka flexible maargam. User, thana `application.properties` file lo, mana configuration class yokka fully qualified name ni pettavachu.
```properties
spring.autoconfigure.exclude=com.baeldung.autoconfiguration.MySQLAutoconfiguration
```
Ee property lo, manam comma-separated list of multiple classes ni kuda ivvachu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

**1. Integration Test Class (`AutoconfigurationLiveTest.java`)**
```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = AutoconfigurationApplication.class) // (1)
@EnableJpaRepositories(basePackages = "com.baeldung.autoconfiguration.example")
public class AutoconfigurationLiveTest {

    @Autowired
    private MyUserRepository userRepository; // (2)

    @Test
    public void whenSaveUser_thenOk() {
        MyUser user = new MyUser("testuser@example.com");
        MyUser savedUser = userRepository.save(user); // (3)

        assertNotNull(savedUser);
        assertEquals(user.getEmail(), savedUser.getEmail());
    }
}
```
1.  Test, ee Spring Boot application context ni load chesukuntundi.
2.  Okavela auto-configuration sarigga pani chesthe, ee `userRepository` bean create ayyi, inject avuthundi.
3.  Ee line a exception lekunda execute ayithe, test pass avuthundi.

**2. Disabling via Annotation**
```java
import com.baeldung.autoconfiguration.MySQLAutoconfiguration;
import org.springframework.boot.autoconfigure.SpringBootApplication;

// Ekkada, mana MySQLAutoconfiguration asalu load avvadu.
@SpringBootApplication(exclude = {MySQLAutoconfiguration.class})
public class MainApplication {
    public static void main(String[] args) {
        SpringApplication.run(MainApplication.class, args);
    }
}
```

---

## 📊 Mermaid Diagram

Disabling flow lo Spring Boot ela aalochistundo chudandi.
```mermaid
graph TD
    A[Spring Boot Starts];
    A --> B{Gathers all auto-configuration candidates<br/>(from spring.factories/imports)};
    B --> C{Checks `spring.autoconfigure.exclude` property};
    C --> D{Checks `@EnableAutoConfiguration(exclude=...)` attribute};
    D --> E{Removes excluded classes from the candidate list};
    E --> F[Loads the final list of auto-configurations];
```

---

## ✅ Quick Checks

*   Auto-configuration ni test cheyadaniki ye annotation vaadatharu?
*   Oka auto-configuration class ni disable cheyadaniki unna a rendu paddhatulu evi?
*   Properties file lo, manam okati kante ekkuva classes ni ela exclude cheyali?

---

## 🚀 Guide Mugimpu (Conclusion)

Ee guide tho, meeru Spring Boot Custom Auto-Configuration gurinchi lothaina avగాహన (deep understanding) pondaru. Ee jnananni vaadi, meeru reusable, "smart", mariyu easy-to-use starter modules ni create cheyagalaru.
