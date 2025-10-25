
# 🔒 7. Spring Integrations - Method Security

## Konchem Saaramsham (Summary)

Manam ippativaraku URL-level security (`antMatchers`) gurinchi matladukunnam. Kani "defense in depth" (lothaina rakshana) aney siddhantam (principle) prakaram, manam kevalam web layer ni matrame kakunda, mana business logic ni (e.g., `@Service` or `@Component` beans) kuda secure cheyali. Ee adhyayamlo, manam **Method Security** gurinchi, mariyu annotation-based rules tho individual methods ni ela kapadalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **Method Security**: Individual Spring bean methods ki security rules ni apply cheyadam.
*   **`@EnableGlobalMethodSecurity`**: Ee annotation ni mana security configuration class paina petti, method security ni enable cheyali.
*   **Three Main Annotations**:
    1.  `@Secured`: Spring-specific, simple role/authority check.
    2.  `@RolesAllowed`: JSR-250 standard, `@Secured` laantide.
    3.  `@PreAuthorize` / `@PostAuthorize`: Atyanta shaktimantamainadi (most powerful), Spring Expression Language (SpEL) ni support chestundi.
*   **`AccessDeniedException`**: Oka user ki permission leni method ni call cheyadaniki try chesthe, ee exception throw avuthundi.

---

## Telugu Vivarana (Telugu Explanation)

### Method Security ante enti?

Imagine, `/admin/users` aney URL ni `ROLE_ADMIN` ki matrame access undela configure chesaru. Adi manchide. Kani, vere ekkado vere developer, aa admin-only `userService.deleteUser()` aney method ni, vere normal user access cheyagalige controller nunchi call chesaru anukundam. Appudu security bypass avuthundi.

Ee samasyani arikattadaniki, manam aa `deleteUser()` method paina ne direct ga security rule pettavachu. Deenine **Method Security** antaru.

### Method Security ni Ela Enable Cheyali?

Mee `WebSecurityConfig` class paina, `@EnableGlobalMethodSecurity` aney annotation ni add cheyali.
```java
@Configuration
@EnableGlobalMethodSecurity(
  prePostEnabled = true, // @PreAuthorize mariyu @PostAuthorize kosam
  securedEnabled = true, // @Secured kosam
  jsr250Enabled = true   // @RolesAllowed kosam
)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    // ...
}
```

### Annotations madhya Theda

| Annotation | Vivarana | Udaharana |
| :--- | :--- | :--- |
| **`@Secured`** | Spring-specific. Simple role/authority check. | `@Secured("ROLE_ADMIN")` |
| **`@RolesAllowed`** | Java (JSR-250) standard. `@Secured` laantide. | `@RolesAllowed("ADMIN")` |
| **`@PreAuthorize`** | Chala powerful. SpEL ni vaadi, complex rules rayavachu. Method execute ayye mundu check chestundi. | `@PreAuthorize("hasRole('ADMIN') or #username == principal.username")` |
| **`@PostAuthorize`**| `@PreAuthorize` laantide, kani method execute ayyaka, return chese mundu check chestundi. | `@PostAuthorize("returnObject.owner == principal.username")` |

Sadharananga, `@PreAuthorize` atyanta ekkuvaga vaadatharu.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee annotations ni oka `@Service` class lo ela vaadalo chudandi.

```java
import org.springframework.security.access.annotation.Secured;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.stereotype.Service;
import javax.annotation.security.RolesAllowed;

@Service
public class BankAccountService {

    // (1) @Secured annotation
    @Secured("ROLE_ADMIN")
    public void deleteAllAccounts() {
        // ... logic to delete all accounts
        System.out.println("All accounts deleted. (ADMIN ONLY)");
    }

    // (2) @RolesAllowed annotation
    @RolesAllowed("TELLER") // Note: It automatically checks for ROLE_TELLER
    public Account getAccountDetails(String accountNumber) {
        // ... logic to get account details
        return new Account(accountNumber, "some details");
    }

    // (3) @PreAuthorize annotation with SpEL
    // Ee method ni kevalam ADMIN, leda account yokka owner matrame call cheyagalaru.
    @PreAuthorize("hasRole('ADMIN') or @accountSecurityService.isOwner(principal, #accountNumber)")
    public void closeAccount(String accountNumber) {
        // ... logic to close an account
        System.out.println("Account " + accountNumber + " closed.");
    }
}
```
*   `@accountSecurityService.isOwner(...)` anedi, `accountSecurityService` aney vere Spring bean lo unna `isOwner` method ni call chestundi. SpEL manaki ee lanti powerful checks ni saadhyam chestundi.

---

## 📊 Mermaid Diagram

Method Security flow ela pani chestundo chudandi.
```mermaid
graph TD
    A[Controller calls `bankService.closeAccount()`] --> B{Spring AOP Proxy};

    subgraph "Spring AOP"
        B -- "Intercepts Method Call" --> C{Security Interceptor};
    end

    C -- "Checks @PreAuthorize rule" --> D{Is user ADMIN or Owner?};

    alt Rule Passes
      D -- "Yes" --> E[Execute Original Method Logic];
      E --> F[Return result];
    else Rule Fails
      D -- "No" --> G[Throw AccessDeniedException];
    end
```

---

## ✅ Quick Checks

*   URL-level security ki, Method Security ki madhya unna pradhana theda enti?
*   `@PreAuthorize` ki, `@Secured` ki madhya unna pedda balam (advantage) enti?
*   `@EnableGlobalMethodSecurity` annotation yokka avasaram enti?

---

## 🚀 What's Next?

Manam ippudu method-level security gurinchi chusam. Vache adhyayamlo, manam Spring Security ki, vere Spring ecosystem projects (`Spring MVC`, `Spring Boot`, `Thymeleaf`) tho unna vere integrations gurinchi nerchukuntam.
