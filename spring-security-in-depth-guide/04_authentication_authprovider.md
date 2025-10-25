
# 🔐 4. Authentication - Part 2 (`AuthenticationProvider`)

## Konchem Saaramsham (Summary)

Gatha adhyayamlo, mana database lone user passwords unte em cheyalo chusam. Kani, konni sarlu, mana application ki user passwords ki direct access undadu. User management antha vere system (e.g., Atlassian Crowd, Okta, leda oka internal microservice) lo undavachu. Alaanti scenario lo, manam **`AuthenticationProvider`** aney daanini vaadatham.

## Mukhyamaina Vishayalu (Key Points)

*   **Scenario**: User passwords mana application lo kakunda, vere external system lo unnappudu idi vaadatharu.
*   **No Direct Password Access**: Ee external system, manaki passwords ivvadu. Daaniki బదులుగా (instead), "ee username/password correct a kaada?" ani cheppadaniki oka API (e.g., REST endpoint) isthundi.
*   **`AuthenticationProvider` Interface**: Manam ee interface ni implement chesi, mana custom authentication logic ni rayali.
*   **`authenticate(Authentication auth)` Method**: Ee method ki, user enter chesina username *mariyu* password rendu vasthayi.
*   **No `PasswordEncoder` Required**: Password comparison antha external system lone jarugutundi kabatti, mana application lo `PasswordEncoder` avasaram ledu.

---

## Telugu Vivarana (Telugu Explanation)

### `AuthenticationProvider`: Authentication ni Delegate Cheyadam

Oka pedda company lo, chala applications undavachu. Andariki veru veru login systems undatam badulu, andaru oke central identity management system ni vaadatharu.

Ee paristhithi lo, mana Spring Boot application ki user passwords teliyavu. Manam cheyagaligindalla, user ichina credentials ni aa central system ki pampi, "veetini verify cheyi" ani adagadam matrame. Ee pani cheyadanike, manam `AuthenticationProvider` aney daanini Spring Security ki istham.

`UserDetailsService` ki, `AuthenticationProvider` ki madhya pradhana theda:
*   `UserDetailsService` (`loadUserByUsername` method) ki kevalam **username** matrame vastundi. Adi database nunchi hashed password ni techhi, Spring ki isthundi.
*   `AuthenticationProvider` (`authenticate` method) ki **username mariyu password** rendu vasthayi. Authentication (password check) antha mana custom provider lo ne jaragali.

### The Workflow

1.  Spring Security filter, user ichina username/password ni teesukuntundi.
2.  Aa credentials ni mana custom `AuthenticationProvider` ki isthundi.
3.  Mana provider, aa credentials tho external REST API ni call chestundi.
4.  External API `200 OK` isthe, authentication successful ani ardham. Appudu mana provider, oka fully authenticated `UsernamePasswordAuthenticationToken` ni return chestundi.
5.  External API `401 Unauthorized` isthe, authentication failed ani ardham. Appudu mana provider, `AuthenticationException` ni throw chestundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Oka custom `AuthenticationProvider` ela rayalo chudandi.

**1. Custom `AuthenticationProvider` Implementation**
```java
@Component // (1)
public class CustomExternalAuthenticationProvider implements AuthenticationProvider {

    // Assume you have a client to call the external API
    // @Autowired
    // private ExternalAuthApiClient apiClient;

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        // 2. Call the external REST service
        // boolean isValid = apiClient.checkPassword(username, password);

        // For this example, let's fake the external call
        boolean isValid = username.equals("admin") && password.equals("password123");


        if (isValid) {
            // 3. If successful, return a fully authenticated token
            return new UsernamePasswordAuthenticationToken(
                username,
                password,
                new ArrayList<>() // Authorities list
            );
        } else {
            // 4. If failed, throw an exception
            throw new BadCredentialsException("Invalid username or password");
        }
    }

    @Override
    public boolean supports(Class<?> authentication) {
        // (5)
        return authentication.equals(UsernamePasswordAuthenticationToken.class);
    }
}
```
1.  Ee class ni Spring `@Component` ga mark cheyali.
2.  External API ni call chesi, credentials ni verify cheyandi.
3.  Success ayithe, `UsernamePasswordAuthenticationToken` ni return cheyandi.
4.  Fail ayithe, `AuthenticationException` (or `BadCredentialsException`) ni throw cheyandi.
5.  Ee provider, ye rakamaina authentication tokens ni support chestundo cheppali.

**2. Spring Security Configuration (`WebSecurityConfig.java`)**
```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private CustomExternalAuthenticationProvider customAuthProvider;

    // ... configure(HttpSecurity http) method ...

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.authenticationProvider(customAuthProvider); // (1)
    }

    // (2) No PasswordEncoder bean is needed here!
}
```
1.  Spring Security ki, mana custom `AuthenticationProvider` ni register chestunnam.
2.  Password comparison ikkada jaragadu kabatti, `PasswordEncoder` bean avasaram ledu.

---

## 📊 Mermaid Diagram

Ee `AuthenticationProvider` workflow ni chudandi.
```mermaid
sequenceDiagram
    participant Filter as AuthenticationFilter
    participant AuthProvider as CustomAuthProvider
    participant ExtAPI as ExternalAuthAPI

    Filter->>AuthProvider: authenticate("user", "pass")
    AuthProvider->>ExtAPI: POST /login (body: "user", "pass")
    ExtAPI-->>AuthProvider: HTTP 200 OK / 401 Unauthorized

    alt Authentication Success
        AuthProvider-->>Filter: return Authenticated Token
    else Authentication Failure
        AuthProvider-->>Filter: throw AuthenticationException
    end
```

---

## ✅ Quick Checks

*   `UserDetailsService` ki బదులుగా `AuthenticationProvider` ni eppudu vaadali?
*   `authenticate()` method yokka inputs mariyu outputs evi?
*   `AuthenticationProvider` vaadetappudu, `PasswordEncoder` enduku avasaram ledu?

---

## 🚀 What's Next?

Manam ippudu rendu rakala authentication paddatulanu chusam. User authenticate ayyaka, next step enti? **Authorization**. Vache adhyayamlo, manam roles mariyu authorities tho, users emi cheyagalaro ela control cheyalo nerchukuntam.
