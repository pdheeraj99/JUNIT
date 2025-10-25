
# 🔐 3. Authentication - Part 1 (`UserDetailsService`)

## Konchem Saaramsham (Summary)

Manam URL security ni ela configure cheyalo chusam. Ippudu, asalu authentication prakriya (process) ela jarugutundo chuddam. Ee adhyayamlo, manam atyanta sadharanamaina (most common) scenario ni chustam: mana application lo ne user details (username, password) unnaప్పుడు. Deenikosam, manam rendu mukhyaమైన beans ni Spring Security ki ivvali: **`UserDetailsService`** mariyu **`PasswordEncoder`**.

## Mukhyamaina Vishayalu (Key Points)

*   **Scenario**: Ee paddhati, meeru user passwords ni (hashed format lo) mee database lo store chesinappudu vaadatharu.
*   **Two Beans are Required**: Authentication pani cheyadaniki, Spring ki rendu beans avasaram:
    1.  `UserDetailsService`: Username aadharanga user details ni load cheyadaniki.
    2.  `PasswordEncoder`: User ichina password ni, database lo unna hashed password tho compare cheyadaniki.
*   **`loadUserByUsername(String username)`**: `UserDetailsService` loని ee okka method chala mukhyamainadi. Idi `UserDetails` object ni return chestundi.
*   **Password Storage**: Passwords ni eppudu plain text lo store cheyakudadu. Eppudu hash chesi matrame store cheyali.

---

## Telugu Vivarana (Telugu Explanation)

### 1. `UserDetailsService`: User Details ni Load Cheyadam

Spring Security, user ni authenticate cheyadaniki, munduga aa user vivaralanu (details) ekkadinunchaina teesukovali (e.g., database, LDAP). Ee pani cheyadanike manam `UserDetailsService` aney interface ni implement chesi, daanini oka `@Bean` ga istham.

Ee interface lo kevalam okka method untundi:
`UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;`

**Ee method em chestundi?**
1.  Input ga vachina `username` ni aadharam chesukuni, mee database nunchi user record ni vethukutundi.
2.  User dorakapothe, `UsernameNotFoundException` ni throw chestundi.
3.  User dorikithe, aa user data ni (`username`, `hashed password`, `authorities`) `UserDetails` aney object lo petti, daanini return chestundi.

`UserDetails` anedi, Spring Security ki ardhamayyela user data ni encapsulate chese oka wrapper laantidi.

### 2. `PasswordEncoder`: Passwords ni Compare Cheyadam

Database lo password eppudu `hashed` format lo untundi. User login ayyetappudu plain text password isthadu. Ee rendu passwords ni Spring Security direct ga compare cheyaledu.

Anduke, manam oka `PasswordEncoder` `@Bean` ni ivvali. Spring Security, user ichina plain text password ni ee encoder tho hash chesi, aa result ni database nunchi vachina hashed password tho polustundi (compares).

*   **BCryptPasswordEncoder**: Idi chala strong mariyu recommended password encoder.
*   **DelegatingPasswordEncoder**: Oke application lo aneka rakala hashing algorithms (e.g., bcrypt, sha256) unte, idi vaadatharu. Idi database lo password mundu `{bcrypt}`, `{sha256}` lanti prefix aadharanga saraina encoder ni ennukuntundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Ee authentication process ni set up cheyadaniki code chuddam.

**1. Database Table (users)**
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
  -- authorities column kuda untundi, daani gurinchi taruvatha chustam
);
```

**2. `UserDetailsService` Implementation**
```java
@Service // (1)
public class MyDatabaseUserDetailsService implements UserDetailsService {

    // Assume you have a UserRepository to talk to the database
    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username); // (2)
        if (user == null) {
            throw new UsernameNotFoundException("User not found!");
        }

        // (3)
        return new org.springframework.security.core.userdetails.User(
            user.getUsername(),
            user.getPassword(),
            new ArrayList<>() // authorities list, for now empty
        );
    }
}
```
1.  Ee class ni Spring `@Service` ga mark cheyali, appude adi automatic ga detect avuthundi.
2.  Mee `UserRepository` (JPA) tho database nunchi user ni load cheyandi.
3.  Database nunchi vachina mee `User` object ni, Spring Security yokka `UserDetails` object lo ki convert cheyandi.

**3. Spring Security Configuration (`WebSecurityConfig.java`)**
```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private UserDetailsService myDatabaseUserDetailsService;

    // ... configure(HttpSecurity http) method ...

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(myDatabaseUserDetailsService); // (1)
    }

    @Bean
    public PasswordEncoder passwordEncoder() { // (2)
        return new BCryptPasswordEncoder();
    }
}
```
1.  Spring Security ki, authentication kosam mana custom `UserDetailsService` ni vaadamani chepthunnam.
2.  Password encoding kosam `BCryptPasswordEncoder` ni vaadamani chepthunnam.

---

## 📊 Mermaid Diagram

Ee `UserDetailsService` workflow ni chudandi.
```mermaid
sequenceDiagram
    participant Filter as AuthenticationFilter
    participant UserDS as UserDetailsService
    participant DB as Database
    participant Encoder as PasswordEncoder

    Filter->>UserDS: loadUserByUsername("user1")
    UserDS->>DB: SELECT * FROM users WHERE username='user1'
    DB-->>UserDS: User record (with hashed_password)
    UserDS-->>Filter: return UserDetails object

    Note over Filter: Now I have the user's plain password (from request) and hashed password (from UserDetails).

    Filter->>Encoder: matches("plain_pass", "hashed_pass")?
    Encoder-->>Filter: true / false
```

---

## ✅ Quick Checks

*   `UserDetailsService` yokka pradhana badhyatha (responsibility) enti?
*   Passwords ni hash cheyadam enduku antha mukhyam?
*   `DelegatingPasswordEncoder` eppudu vaadali?

---

## 🚀 What's Next?

Mana application ki user password ki access lenappudu (e.g., authentication ni vere third-party service chesinappudu) em cheyali? Vache adhyayamlo, manam `AuthenticationProvider` gurinchi nerchukuni, aa scenario ni chustam.
