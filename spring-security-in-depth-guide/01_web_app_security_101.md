
# 🎓 1. Web Application Security: 101

## Konchem Saaramsham (Summary)

Spring Security ni lothuga (in-depth) ardham chesukune mundu, manam moodu mukhyaమైన web security concepts ni telusukovali. Ee adhyayamlo, manam **Authentication**, **Authorization**, mariyu **Servlet Filters** ante ento, avi Spring Security ki ela foundation vesthayo chustam.

## Mukhyamaina Vishayalu (Key Points)

*   **Authentication**: User evaro (who they are) verify cheyadam. Sadharananga username mariyu password tho.
*   **Authorization**: Authenticate ayina user emi cheyagalaro (what they are allowed to do) check cheyadam. Idi permissions leda roles aadharanga untundi.
*   **Servlet Filters**: Spring Security yokka pradhaana (core) building block. Evi incoming HTTP requests ni, asalu application code (Controllers) ki chere mundu, process (intercept) chesthayi.

---

## Telugu Vivarana (Telugu Explanation)

Spring Security ni master cheyadaniki, manam ee moodu vishayalanu aipo pattali.

### 1. Authentication (Gurtimpu Dhrūvīkaraṇa)

Authentication ante, "Nenu ee vyakthini" ani oka user cheppinappudu, adi nijamena kada ani verify cheyadam. Idi mana intiki lock laantidi. Saraina key (password) unte tappa, evaru lopaliki raleru.
*   **User**: "Nenu 'admin' ni."
*   **Application**: "Ayithe, nee password cheppu."
*   **User**: "Naa password 'secret123'."
*   **Application**: "Correct. Welcome, admin!"

### 2. Authorization (Adhikāra Nirdhāraṇa)

Oka user login ayyaka, authentication aipotundi. Kani, login ayina prathi okkaru application lo anni panulu cheyalera? Cheyaleru. Ikkade authorization vastundi.
*   Oka normal user (`ROLE_USER`) kevalam products ni chudagalaడు.
*   Oka admin user (`ROLE_ADMIN`) products ni add cheyagalaడు, delete cheyagalaడు.

**Chivariga:** Authentication anedi "nuvvu evaru?" ani adugutundi. Authorization anedi "nuvvu emi cheyagalavu?" ani adugutundi.

### 3. Servlet Filters

Spring Security antha kuda ee **Servlet Filters** ane concept paina aadharapadi untundi. Java web applications lo, incoming HTTP requests anni `DispatcherServlet` ane okka central servlet ki velthayi. Ee servlet, aa request ni saraina `@Controller` ki pampistundi.

Security checks anni (authentication, authorization) ee controller lopalā rayadam manchi practice kadu. Anduke, manam ee `DispatcherServlet` ki mundu konni **filters** ni pedatham. Ee filters, request servlet ki chere mundu, daanini parikshisthayi (examine).

Spring Security anedi okkati kadu, chala filters kalayika. Veetini anni kalipi **FilterChain** antaru. Ee filter chain lo, prathi filter oka chinna security pani chestundi.

---

## ☕ Java Code Udaharanalu (Java Code Examples)

Manam Spring Security lekunda, oka aamaindi (naive) security filter ni ela rayavacho chudandi. Idi manaki filter concept ni ardham chesukovadaniki sahayam chestundi.

```java
import javax.servlet.*;
import javax.servlet.http.HttpFilter;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;

public class NaiveSecurityServletFilter extends HttpFilter {

    @Override
    protected void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain chain) throws IOException, ServletException {

        // 1. Request nunchi username/password ni extract cheyadam (e.g., Basic Auth header)
        // UsernamePasswordToken token = extractUsernameAndPasswordFrom(request);

        // 2. Authentication check: User credentials sarainava kada ani chudadam
        // if (notAuthenticated(token)) {
        //     response.setStatus(HttpServletResponse.SC_UNAUTHORIZED); // HTTP 401
        //     return; // Request ni ikkade aapeyadam
        // }

        // 3. Authorization check: Ee user ki ee URL ni access chese permission unda?
        // if (notAuthorized(token, request)) {
        //     response.setStatus(HttpServletResponse.SC_FORBIDDEN); // HTTP 403
        //     return; // Request ni ikkade aapeyadam
        // }

        // 4. Anni checks successful ayithe, request ni munduku pampadam (vere filters ki or servlet ki)
        chain.doFilter(request, response);
    }
}
```

---

## 📊 Mermaid Diagram

Servlet Filters ela pani chestayo ee diagram chupisthundi.

```mermaid
graph TD
    A[Browser Request] --> B{Security Filter 1};
    B --> C{Security Filter 2};
    C --> D[... more filters ...];
    D --> E[DispatcherServlet];
    E --> F[@Controller];

    subgraph "Tomcat/Servlet Container"
      subgraph "Spring Security FilterChain"
        B
        C
        D
      end
      E
      F
    end
```

---

## ✅ Quick Checks

*   Authentication ki mariyu Authorization ki madhya unna pradhana theda enti?
*   Spring Security lo Servlet Filters yokka paatra (role) enti?
*   `FilterChain` ante enti?

---

## 🚀 What's Next?

Vache adhyayamlo, manam Spring Security asalu FilterChain ni ela vaadutundo, mariyu daanini manam `WebSecurityConfigurerAdapter` tho ela configure cheyavacho nerchukuntam.
