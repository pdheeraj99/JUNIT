
# 👺 6. Sadharana Exploits nunchi Rakshana (CSRF)

## Konchem Saaramsham (Summary)

Spring Security kevalam authentication mariyu authorization matrame cheyadu. Adi manalni **CSRF (Cross-Site Request Forgery)** lanti sadharana web attacks nunchi kuda kapadutundi. Ee adhyayamlo, manam CSRF attack ante ento, adi ela pani chestundo, mariyu Spring Security daanini oka **CSRF token** tho ela arikattutundo (prevents) lothuga chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **CSRF Attack**: Oka dushta (malicious) website, meeru veroka website lo login ayi unnappudu, mee anumatI lekunda mee tharapuna (on your behalf) oka action ni cheyadam.
*   **Default Protection**: Spring Security, default ga, `POST`, `PUT`, `DELETE`, `PATCH` lanti state-changing requests anniటిని CSRF nunchi kapadutundi.
*   **CSRF Token**: Ee rakshana (protection) kosam, Spring Security prathi request tho paatu oka unique, secret token ni pampamani adugutundi.
*   **Thymeleaf Integration**: Thymeleaf lanti server-side templating engines tho, ee token ni add cheyadam chala sulabham.
*   **SPA (React/Angular) Integration**: Single Page Applications kosam, ee token ni oka cookie lo pampi, header lo tirigi pampalsi untundi.
*   **Disabling CSRF**: Stateless REST APIs lanti scenarios lo, CSRF protection avasaram ledu, appudu manam daanini disable cheyavachu.

---

## Telugu Vivarana (Telugu Explanation)

### CSRF Attack ante enti?

Imagine meeru mee bank website lo login ayi unnaru. Vere tab lo, meeru oka dushta website ni open chesaru. Aa website lo, "Click here to win a prize" aney oka button undi. Meeru daanini click cheyagane, aa website, mee anumatI lekunda, mee bank website ki "transfer 1000 rupees to hacker's account" aney oka request ni pampistundi. Mee browser lo bank session active ga undadam valla, aa request successful avuthundi. Idene CSRF attack antaru.

### Spring Security Rakshana: The CSRF Token

Ee attack ni arikattadaniki, Spring Security oka "token" mechanism ni vaadutundi.
1.  Meeru login avvagane, Spring Security oka unique, secret token ni generate chesi, daanini mee session lo store chestundi.
2.  Bank transfer lanti form ni chupinche mundu, aa form lo ee token ni oka hidden field ga pedutundi.
3.  Meeru form ni submit chesinappudu, ee token kuda request tho paatu server ki veltundi.
4.  Server, request lo vachina token ni, session lo unna token tho polustundi. Rendu match ayithe ne, request ni accept chestundi.

Dushta website ki ee secret token teliyadu, kabatti adi pampina request fail avuthundi.

### CSRF ni Ela Handle Cheyali?

**1. Server-Side Rendered HTML (Thymeleaf)**
Meeru Thymeleaf vaadutunte, idi chala simple. Mee form tag lo `th:action` ni vaadithe chalu, Thymeleaf automatic ga CSRF token tho unna hidden input field ni add chestundi.
`<form th:action="/transfer" method="post"> ... </form>`

**2. Single Page Apps (React, Angular)**
SPAs kosam, process konchem veruga untundi:
1.  Spring Security ni `CookieCsrfTokenRepository` ni vaadamani cheppali. Appudu adi CSRF token ni `XSRF-TOKEN` aney cookie lo pedutundi.
2.  Mee JavaScript code, aa cookie ni chadavali.
3.  Prathi `POST`/`PUT`/`DELETE` request pampinappudu, aa token ni `X-XSRF-TOKEN` aney header lo petti pampali.

### CSRF ni E_ppudu Disable Cheyali?

Meeru kevalam stateless REST APIs ni build chestunte (e.g., JWT-based authentication tho), akkada sessions undavu. Alaanti appudu, CSRF protection avasaram ledu mariyu daanini disable cheyadam manchidi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

**1. Thymeleaf Form with Automatic CSRF Token**
```html
<!-- Thymeleaf will automatically add the hidden CSRF field for you -->
<form th:action="@{/transfer}" method="post">
  <input type="text" name="amount"/>
  <input type="text" name="account"/>
  <input type="submit" value="Transfer"/>
</form>
```

**2. Disabling CSRF Protection in `WebSecurityConfig.java`**
```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

  @Override
  protected void configure(HttpSecurity http) throws Exception {
    http
      .csrf().disable() // (1) Disables CSRF protection
      .authorizeRequests()
      // ... your other rules
      .anyRequest().authenticated();
  }
}
```

**3. Configuring CSRF for SPAs (Cookie-based)**
```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

  @Override
  protected void configure(HttpSecurity http) throws Exception {
    http
      .csrf()
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()); // (1)
  }
}
```
1.  Ee configuration, Spring Security ki CSRF token ni `XSRF-TOKEN` cookie lo pettamani cheptundi.

---

## 📊 Mermaid Diagram

CSRF attack mariyu protection workflow.
```mermaid
sequenceDiagram
    participant User
    participant MaliciousSite as Malicious Site
    participant YourBank as Your Bank App

    User->>YourBank: Login (Session + CSRF Token created)

    alt CSRF Attack (No CSRF Token)
        User->>MaliciousSite: Visits site
        MaliciousSite->>User: Sends hidden form to User's browser
        User->>YourBank: Browser auto-submits POST /transfer (NO CSRF TOKEN)
        YourBank-->>User: HTTP 403 Forbidden (CSRF Check Fails!)
    end

    alt Legitimate Action (With CSRF Token)
        User->>YourBank: Fills transfer form (form has token)
        User->>YourBank: Submits POST /transfer (WITH CSRF TOKEN)
        YourBank-->>User: HTTP 200 OK (CSRF Check Passes!)
    end
```

---

## ✅ Quick Checks

*   Spring Security, ye HTTP methods ni default ga CSRF nunchi kapadutundi?
*   Thymeleaf tho CSRF token ni form lo ela add chestam?
*   Stateless REST APIs ki CSRF protection enduku avasaram ledu?

---

## 🚀 What's Next?

Manam ippudu URL-level security ni chusam. Kani konni sarlu, manam inka lothuga velli, individual methods ni kuda secure cheyalsi untundi. Deenine "Method Security" antaru. Vache adhyayamlo, manam daani gurinchi nerchukuntam.
