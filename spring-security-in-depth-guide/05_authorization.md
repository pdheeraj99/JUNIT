
# 🛡️ 5. Authorization - Roles mariyu Authorities

## Konchem Saaramsham (Summary)

User ni authenticate chesaka (login chesaka), mana pani aipoledu. Ippudu, aa user mana application lo emi cheyagalaro (what they can do) manam nirdharinchali (decide). Ee prakriyane **Authorization** antaru. Ee adhyayamlo, manam Spring Security lo **Authorities** mariyu **Roles** ante ento, vaatini ela store cheyalo, mariyu URL access ni control cheyadaniki vaatini ela vaadalo nerchukuntam.

## Mukhyamaina Vishayalu (Key Points)

*   **Authorization**: User ki unna permissions ni check cheyadam.
*   **Authority vs. Role**: `Authority` anedi oka permission string (e.g., `READ_PRIVILEGE`). `Role` anedi `ROLE_` prefix tho modalayyē oka special authority (e.g., `ROLE_ADMIN`).
*   **Storing Authorities**: User yokka authorities ni manam database lo (user table lo) leda external system nunchi athisuchistham (retrieve).
*   **Configuring Rules**: Manam `WebSecurityConfig` lo `.hasAuthority()`, `.hasRole()`, leda `.hasAnyRole()` lanti methods tho URL-level permissions ni set chestam.
*   **SpEL for Complex Rules**: Inka complex rules kosam, manam `.access()` tho Spring Expression Language (SpEL) ni vaadavachu.

---

## Telugu Vivarana (Telugu Explanation)

### Authorities mariyu Roles ante enti?

Ee rendu padalu (terms) Spring Security lo chala confusion create chesthayi. Simple ga cheppalante:
*   **Authority**: Idi oka permission ni represent chese simple string. Adi emaina undavachu: `user`, `ADMIN`, `can_delete_posts`.
*   **Role**: Idi kuda oka authority ne, kani daaniki `ROLE_` aney prefix untundi. Ante, `ADMIN` aney role, `ROLE_ADMIN` aney authority tho samanam (equal).

`hasRole("ADMIN")` ani anadam, `hasAuthority("ROLE_ADMIN")` ani anadam okate.

Ee authorities ni manam `GrantedAuthority` aney interface tho represent chestam. `SimpleGrantedAuthority` anedi daani oka common implementation.

### Authorities ni Ela Store Cheyali?

**Scenario 1: Using `UserDetailsService`**
Mana `users` table lo, manam `authorities` aney oka kotha column ni add chestam. Ee column lo, user yokka roles ni (comma-separated ga leda vere format lo) store chestam.
| username | password | authorities |
| :--- | :--- | :--- |
| john@doe.com | {bcrypt}... | `ROLE_ADMIN` |
| user@shop.com| {bcrypt}... | `ROLE_USER` |

Appudu mana `UserDetailsService` lo, ee string ni `SimpleGrantedAuthority` objects ga convert cheyali.

**Scenario 2: Using `AuthenticationProvider`**
External system nunchi user details vachinappudu, avi sadharananga "groups" leda "roles" aney list lo vasthayi. Mana `AuthenticationProvider` lo, manam aa list ni `SimpleGrantedAuthority` objects ga map cheyali.

### URL-level Authorization ni Ela Configure Cheyali?

Manam `WebSecurityConfig` lo `configure(HttpSecurity http)` method ki velli, authorization rules ni define chestam.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

**1. Updating `MyDatabaseUserDetailsService` to include Authorities**
```java
@Service
public class MyDatabaseUserDetailsService implements UserDetailsService {
    // ... UserRepository ...

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        // ... find user from DB ...
        if (user == null) {
            throw new UsernameNotFoundException("User not found!");
        }

        // Authorities ni string nunchi GrantedAuthority objects ga convert cheyadam
        List<SimpleGrantedAuthority> authorities = Arrays.stream(user.getAuthorities().split(","))
                                                          .map(SimpleGrantedAuthority::new)
                                                          .collect(Collectors.toList());

        return new org.springframework.security.core.userdetails.User(
            user.getUsername(),
            user.getPassword(),
            authorities // (1) Pass the authorities list
        );
    }
}
```

**2. Configuring Authorization Rules in `WebSecurityConfig.java`**
```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
          .authorizeRequests()
            .antMatchers("/admin/**").hasRole("ADMIN") // (1)
            .antMatchers("/orders/**").hasAnyRole("ADMIN", "USER") // (2)
            .antMatchers("/").permitAll() // (3)
            .anyRequest().authenticated()
            .and()
         .formLogin()
           .and()
         .httpBasic();
    }
}
```
**Vivarana:**
1.  `/admin/` tho modalayyē anni URLs ni kevalam `ADMIN` role unna vallu matrame access cheyagalaru.
2.  `/orders/` tho modalayyē URLs ni `ADMIN` leda `USER` role unna vallu access cheyagalaru.
3.  Homepage (`/`) ni evaraina access cheyavachu.

---

## 📊 Mermaid Diagram

Authorization workflow ela pani chestundo chudandi.
```mermaid
graph TD
    A[User Request for /admin] --> B{FilterSecurityInterceptor};
    B -- "1. Get Authenticated User from SecurityContext" --> C[Authentication Object];
    C -- "2. Extract User's Authorities (e.g., [ROLE_USER])" --> D[List of GrantedAuthorities];
    B -- "3. Get Configured Rule for /admin" --> E["Rule: hasRole('ADMIN')"];

    subgraph "Decision Making"
        direction LR
        D -- "4. Does this list<br/>satisfy this rule?" --> F{Compare};
    end

    F -- "No (USER != ADMIN)" --> G[Access Denied (HTTP 403 Forbidden)];
    F -- "Yes" --> H[Access Granted (Request continues)];

    style G fill:#f77,stroke:#333,stroke-width:2px
    style H fill:#9f9,stroke:#333,stroke-width:2px
```

---

## ✅ Quick Checks

*   Spring Security lo `Role` ki `Authority` ki madhya theda enti?
*   `hasRole("MANAGER")` anedi ye authority ni check chestundi?
*   Chala complex authorization logic kosam (e.g., IP address check cheyadam), ye DSL method ni vaadatharu?

---

## 🚀 What's Next?

Manam authentication mariyu authorization gurinchi nerchukunnam. Kani Spring Security inka chala chestundi. Adi manalni sadharana web attacks nunchi kuda kapadutundi. Vache adhyayamlo, manam **CSRF (Cross-Site Request Forgery)** gurinchi, mariyu Spring Security daanini ela arikattutundo (prevents) chustam.
