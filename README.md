# 🚀 Comprehensive Struts to Spring Boot Migration Plan

This guide walks you through migrating a Struts Java web application to Spring Boot + Spring Web MVC. It assumes you're familiar with Java and JSP, but not necessarily with Spring. Every concept is explained from scratch, and every step includes concrete "before vs after" code examples.

---

## Table of Contents

1. [Phase 0 — Understand What You're Migrating](#phase-0)
2. [Phase 1 — Set Up the Spring Boot Project](#phase-1)
3. [Phase 2 — Choose Your Migration Strategy](#phase-2)
4. [Phase 3 — Migrate Configuration Files](#phase-3)
5. [Phase 4 — Migrate ActionForms to DTOs](#phase-4)
6. [Phase 5 — Migrate Actions to Controllers](#phase-5)
7. [Phase 6 — Migrate JSP Pages and Taglibs](#phase-6)
8. [Phase 7 — Migrate Validation](#phase-7)
9. [Phase 8 — Migrate Tiles Layouts](#phase-8)
10. [Phase 9 — Migrate Internationalization (i18n)](#phase-9)
11. [Phase 10 — Migrate Interceptors, Filters, and Exception Handling](#phase-10)
12. [Phase 11 — Migrate Service / DAO Layers](#phase-11)
13. [Phase 12 — Special Cases and Edge Scenarios](#phase-12)
14. [Phase 13 — Handle the Jakarta EE Namespace Change](#phase-13)
15. [Phase 14 — Testing](#phase-14)
16. [Phase 15 — Deployment](#phase-15)
17. [Complete Migration Checklist](#checklist)
18. [Key Mental Model Shift (Summary)](#summary)

---

<a name="phase-0"></a>
## Phase 0 — Understand What You're Migrating

### 0.1 Identify Your Struts Version

| Feature | Struts 1.x | Struts 2.x |
|---|---|---|
| Action class | Extends `org.apache.struts.action.Action` | Extends `com.opensymphony.xwork2.ActionSupport` (or just POJO) |
| Config file | `struts-config.xml` | `struts.xml` (or conventions plugin) |
| Form bean | `ActionForm` (framework class, must extend) | POJO with getters/setters |
| Front controller | `ActionServlet` | `StrutsPrepareAndExecuteFilter` |
| Taglib URI | `http://struts.apache.org/tags-html` | `http://struts.apache.org/tags` (`s:` prefix) |
| Validation | `validation.xml` or `validate()` in ActionForm | `validate()` in Action class |

> **⚠️ Important:** Struts 1.x has been End-of-Life since 2013. If you're on Struts 1.x, this migration is urgent from a security perspective. Spring Boot 3.x (the current generation) requires Java 17 and the Jakarta EE 9+ namespace.

### 0.2 Build an Inventory

Before writing any code, create a spreadsheet with these columns:

| URL Pattern | Action Class | Form Bean | JSP Page(s) | Taglibs Used | Validation Rules | Calls Which Service? | Scope (request/session) |
|---|---|---|---|---|---|---|---|

Quick discovery commands:

```bash
# Find all Struts configuration
find . -name "struts-config.xml" -o -name "struts.xml"

# Find all Action classes
find . -name "*.java" | xargs grep -l "extends.*Action\|ActionSupport"

# Find all ActionForm classes
find . -name "*.java" | xargs grep -l "extends.*ActionForm\|extends.*ValidatorForm"

# List all taglib declarations in JSP files
grep -rhE "<%@ taglib" --include="*.jsp" | sort -u

# Count total actions (gives you migration scope)
grep -c "<action" WEB-INF/struts-config.xml
```

### 0.3 Audit Dependencies

List every JAR in `WEB-INF/lib/`. For each, identify whether it has a modern Maven Central equivalent or needs to be replaced entirely. Common mappings:

| Old JAR | Modern Replacement |
|---|---|
| `struts.jar` | `spring-boot-starter-web` |
| `struts-tiles.jar` | `thymeleaf-layout-dialect` or keep `tiles-jakarta` |
| Old Hibernate 3 | `spring-boot-starter-data-jpa` |
| `commons-dbcp.jar` | `spring-boot-starter-data-jpa` (includes HikariCP) |
| `xalan.jar` | Removed (use built-in Java XSLT) |

---

<a name="phase-1"></a>
## Phase 1 — Set Up the Spring Boot Project

### 1.1 Generate the Project

Go to [start.spring.io](https://start.spring.io) and select:

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2.x (latest stable) |
| Java | 17 |
| Packaging | JAR (recommended) or WAR |
| Dependencies | Spring Web, Validation, Thymeleaf (if migrating templates), Spring Data JPA (if database exists) |

### 1.2 Project Structure Comparison

```
OLD (Struts)                               NEW (Spring Boot)
=================================           ================================
WEB-INF/web.xml                            (no web.xml needed)
WEB-INF/struts-config.xml                  application.yml + annotations
WEB-INF/validation.xml                     Jakarta Bean Validation annotations on DTOs
WEB-INF/validator-rules.xml                (built into jakarta.validation)
WEB-INF/classes/ApplicationResources.*     src/main/resources/messages/messages.*
WEB-INF/lib/*.jar                          pom.xml (Maven dependencies)

src/com/company/action/LoginAction.java    src/main/java/com/company/web/LoginController.java
src/com/company/form/LoginForm.java        src/main/java/com/company/dto/LoginRequest.java
src/com/company/dao/UserDAO.java           src/main/java/com/company/repository/UserRepository.java
src/com/company/service/UserService.java   src/main/java/com/company/service/UserService.java

jsp/login.jsp                              src/main/resources/templates/login.html (Thymeleaf)
                                       OR  src/main/webapp/WEB-INF/views/login.jsp (if keeping JSP)
```

### 1.3 Application Entry Point

```java
package com.company;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 1.4 If Keeping JSPs (Short-Term Strategy)

Spring Boot's embedded Tomcat has limited JSP support. If you decide to keep JSPs during migration:

```xml
<!-- pom.xml -->
<packaging>war</packaging>
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.apache.tomcat.embed</groupId>
        <artifactId>tomcat-embed-jasper</artifactId>
        <scope>provided</scope>
    </dependency>
    <!-- Jakarta EE JSTL (note: jakarta.servlet.jsp.jstl, NOT javax.servlet) -->
    <dependency>
        <groupId>jakarta.servlet.jsp.jstl</groupId>
        <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
    </dependency>
    <dependency>
        <groupId>org.glassfish.web</groupId>
        <artifactId>jakarta.servlet.jsp.jstl</artifactId>
    </dependency>
</dependencies>
```

```yaml
# application.yml
spring:
  mvc:
    view:
      prefix: /WEB-INF/views/
      suffix: .jsp
```

---

<a name="phase-2"></a>
## Phase 2 — Choose Your Migration Strategy

### The Strangler Fig Pattern (Recommended)

**Do NOT attempt a "big bang" rewrite.** Instead, run old and new code side-by-side and migrate one feature at a time.

```
                    ┌─────────────────┐
                    │  Reverse Proxy  │ (Nginx / Apache)
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                              ▼
    ┌──────────────────┐          ┌──────────────────┐
    │  Legacy Struts    │          │  Spring Boot App │
    │  (Port 8081)      │          │  (Port 8080)     │
    └──────────────────┘          └──────────────────┘
```

**Nginx configuration example:**

```nginx
server {
    listen 80;

    # Routes already migrated to Spring Boot
    location ~ ^/(login|dashboard|user/.*) {
        proxy_pass http://localhost:8080;
    }

    # Everything else still goes to Struts
    location / {
        proxy_pass http://localhost:8081;
    }
}
```

### Migration Order

```
Phase 1 (Weeks 1–2):  Infrastructure — set up project, configure DB, migrate service layer
Phase 2 (Weeks 3–4):  Simple read-only pages (login, dashboard, list pages)
Phase 3 (Weeks 5–7):  Form submission pages (single-entity forms first, then complex ones)
Phase 4 (Weeks 8–10): Complex business logic (multi-step wizards, reports)
Phase 5 (Weeks 11–12): Cleanup — remove Struts deps, final testing, go live
```

### Dependency Injection Bridge (Coexistence Tactic)

During migration, you can configure Spring component scanning to include your legacy packages. This lets you `@Autowired` shared services into both old Struts Actions and new Spring Controllers, avoiding code duplication:

```java
@Configuration
@ComponentScan(basePackages = {"com.company.service", "com.company.dao"})
public class AppConfig { }
```

---

<a name="phase-3"></a>
## Phase 3 — Migrate Configuration Files

### 3.1 `web.xml` → Spring Boot Auto-Configuration

| web.xml Element | Spring Boot Equivalent |
|---|---|
| `<servlet>` (ActionServlet) | `DispatcherServlet` (auto-configured) |
| `<servlet-mapping>` for `*.do` | `@RequestMapping` annotations (no `.do` suffix) |
| `<filter>` | `@Component` implementing `Filter` or `FilterRegistrationBean` |
| `<listener>` | `@EventListener` or auto-configured |
| `<context-param>` | `application.yml` |
| `<welcome-file-list>` | Static `index.html` in `src/main/resources/static/` |
| `<error-page>` | `@ControllerAdvice` with `@ExceptionHandler` |

**Before:**
```xml
<web-app>
    <servlet>
        <servlet-name>action</servlet-name>
        <servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
        <init-param>
            <param-name>config</param-name>
            <param-value>/WEB-INF/struts-config.xml</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>action</servlet-name>
        <url-pattern>*.do</url-pattern>
    </servlet-mapping>
</web-app>
```

**After:** No `web.xml` needed at all.

### 3.2 `struts-config.xml` → Annotations + application.yml

This is the most critical translation to understand:

| struts-config.xml Section | Spring Boot Replacement |
|---|---|
| `<data-sources>` | `spring.datasource.*` in `application.yml` |
| `<form-beans>` | POJO classes with `@ModelAttribute` in controllers |
| `<global-forwards>` | `return "redirect:/login"` or `@ExceptionHandler` |
| `<action-mappings>` | `@GetMapping` / `@PostMapping` methods on `@Controller` classes |
| `<message-resources>` | `spring.messages.basename= messages/messages` |
| `<plug-in>` (Validator) | Jakarta Bean Validation (auto-configured with `spring-boot-starter-validation`) |
| `<plug-in>` (Tiles) | Thymeleaf Layout Dialect or `TilesConfigurer` bean |

**Complete Before → After example:**

**Before (struts-config.xml):**
```xml
<struts-config>
    <form-beans>
        <form-bean name="loginForm" type="com.company.form.LoginForm"/>
    </form-beans>

    <global-forwards>
        <forward name="error" path="/error.jsp"/>
    </global-forwards>

    <action-mappings>
        <action path="/login"
                type="com.company.action.LoginAction"
                name="loginForm"
                scope="request"
                validate="true"
                input="/login.jsp">
            <forward name="success" path="/dashboard.jsp"/>
            <forward name="failure" path="/login.jsp"/>
        </action>
    </action-mappings>

    <message-resources parameter="ApplicationResources"/>
</struts-config>
```

**After (Spring Boot application.yml + annotations):**

```yaml
spring:
  messages:
    basename: messages/messages
    encoding: UTF-8
```

```java
@Controller
public class LoginController {

    @GetMapping("/login")
    public String showForm(Model model) {
        model.addAttribute("loginRequest", new LoginRequest());
        return "login";    // templates/login.html (Thymeleaf) or /WEB-INF/views/login.jsp
    }

    @PostMapping("/login")
    public String process(@Valid @ModelAttribute("loginRequest") LoginRequest form,
                          BindingResult result, Model model) {
        if (result.hasErrors()) {
            return "login";        // ← replaces input="/login.jsp"
        }
        boolean ok = authService.authenticate(form.getUsername(), form.getPassword());
        if (!ok) {
            model.addAttribute("error", "Invalid credentials");
            return "login";        // ← replaces forward="failure"
        }
        return "redirect:/dashboard"; // ← replaces forward="success"
    }
}
```

### 3.3 Handling Legacy `.do` URLs

Struts apps typically use URLs like `/login.do`. During migration, you need to handle these:

**Option A — Redirect controller (preferred):**

```java
@Controller
public class LegacyUrlController {
    @GetMapping("/**/*.do")
    public String redirectLegacy(HttpServletRequest request) {
        String path = request.getRequestURI()
            .replace(".do", "")
            .replace(request.getContextPath(), "");
        return "redirect:" + path;
    }
}
```

**Option B — For DispatchAction-style URLs** (e.g., `/user.do?method=save`):

```java
@GetMapping("/user.do")
public String handleLegacyDispatch(@RequestParam("method") String method) {
    return switch (method) {
        case "save"   -> "redirect:/user/save";
        case "list"   -> "redirect:/user/list";
        case "delete" -> "redirect:/user/delete";
        default       -> "redirect:/error";
    };
}
```

---

<a name="phase-4"></a>
## Phase 4 — Migrate ActionForms to DTOs

### 4.1 The Core Principle

**Struts ActionForms must extend a framework class. Spring Boot uses plain Java objects (POJOs) — no inheritance needed.**

**Before (Struts 1.x ActionForm):**
```java
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionErrors;
import org.apache.struts.action.ActionMapping;
import org.apache.struts.action.ActionMessage;
import javax.servlet.http.HttpServletRequest;

public class LoginForm extends ActionForm {
    private String username;
    private String password;

    // getters and setters...

    @Override
    public ActionErrors validate(ActionMapping mapping, HttpServletRequest request) {
        ActionErrors errors = new ActionErrors();
        if (username == null || username.trim().isEmpty()) {
            errors.add("username", new ActionMessage("error.username.required"));
        }
        if (password == null || password.trim().isEmpty()) {
            errors.add("password", new ActionMessage("error.password.required"));
        }
        return errors;
    }

    @Override
    public void reset(ActionMapping mapping, HttpServletRequest request) {
        username = "";
        password = "";
    }
}
```

**After (Spring Boot DTO):**
```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class LoginRequest {

    @NotBlank(message = "{error.username.required}")
    private String username;

    @NotBlank(message = "{error.password.required}")
    @Size(min = 6, message = "{error.password.minlength}")
    private String password;

    // Getters and setters — NO framework methods needed
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
}
```

### 4.2 Key Differences

| Struts ActionForm | Spring Boot DTO |
|---|---|
| Must `extends ActionForm` | Plain Java class — no inheritance |
| `validate()` returns `ActionErrors` | Annotations like `@NotBlank`, `@Email`, `@Size` |
| `reset()` method to clear fields | Constructor or field initializers |
| Tied to Servlet API (`HttpServletRequest` parameter) | No Servlet dependency |
| Configured in `struts-config.xml` `<form-beans>` | Used via `@ModelAttribute("name")` |

### 4.3 Migration Steps for Every Form Bean

```
For EACH ActionForm class in your project:
  1. Create a new POJO in the com.company.dto package
  2. Copy all private fields (keep same names)
  3. Copy getters and setters
  4. Remove "extends ActionForm" (or "extends ValidatorForm")
  5. Remove the validate() method (keep the rules in memory for Phase 7)
  6. Remove the reset() method
  7. Add Jakarta Bean Validation annotations (covered in Phase 7)
  8. Update the controller to reference the new DTO
```

### 4.4 Handling Session-Scoped Forms

**Struts (`scope="session"`):**
```xml
<action path="/wizard" name="wizardForm" scope="session" ...>
```

**Spring Boot:**
```java
@Controller
@SessionAttributes("wizardRequest")    // ← replaces scope="session"
public class WizardController {

    // Initializes the session attribute on first access
    @ModelAttribute("wizardRequest")
    public WizardRequest init() {
        return new WizardRequest();
    }

    @PostMapping("/wizard/step1")
    public String step1(@Valid @ModelAttribute("wizardRequest") WizardRequest form,
                        BindingResult result) {
        if (result.hasErrors()) return "wizard/step1";
        return "redirect:/wizard/step2";
    }

    @GetMapping("/wizard/complete")
    public String complete(SessionStatus status) {
        status.setComplete();   // Clean up session when wizard is done
        return "redirect:/dashboard";
    }
}
```

### 4.5 Replacing DynaActionForm

If you used `DynaActionForm` (dynamic forms with no Java class, defined only in XML), you must now create explicit DTO classes:

```xml
<!-- Old: no Java class for the form -->
<form-bean name="userForm" type="org.apache.struts.action.DynaActionForm">
    <form-property name="username" type="java.lang.String"/>
    <form-property name="email"    type="java.lang.String"/>
</form-bean>
```

Replace with:
```java
public class UserFormDto {
    private String username;
    private String email;
    // getters and setters
}
```

---

<a name="phase-5"></a>
## Phase 5 — Migrate Actions to Controllers

### 5.1 The Mental Model Shift

| Struts Concept | Spring Boot Equivalent |
|---|---|
| One Action class per URL | One Controller class per feature area; multiple methods for different URLs |
| `execute()` method handles all HTTP methods | `@GetMapping` for display, `@PostMapping` for form submission |
| `mapping.findForward("success")` | `return "viewName"` (forward) or `return "redirect:/url"` (redirect) |
| `request.getParameter("x")` | Add `@RequestParam String x` to method parameters |
| `request.setAttribute("list", data)` | `model.addAttribute("list", data)` |
| Action instantiated by framework, new instance per request | Singleton controller with `@Service` dependencies injected once |

### 5.2 Complete Before → After Example

**Before (Struts Action):**
```java
import org.apache.struts.action.*;
import javax.servlet.http.*;
import com.company.form.UserForm;
import com.company.dao.UserDAO;

public class SaveUserAction extends Action {

    private UserDAO userDAO = new UserDAO();  // Manual instantiation

    @Override
    public ActionForward execute(ActionMapping mapping, ActionForm form,
                                  HttpServletRequest request,
                                  HttpServletResponse response) {
        UserForm userForm = (UserForm) form;

        userDAO.saveUser(userForm.getUsername(), userForm.getEmail());
        request.setAttribute("message", "User saved successfully");
        return mapping.findForward("success");
    }
}
```

**After (Spring Controller):**
```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;
import jakarta.validation.Valid;
import com.company.dto.UserRequest;
import com.company.service.UserService;

@Controller
@RequestMapping("/user")
public class UserController {

    private final UserService userService;

    // Constructor injection — no manual "new"
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/form")
    public String showForm(Model model) {
        model.addAttribute("userRequest", new UserRequest());
        return "user/form";
    }

    @PostMapping("/save")
    public String save(@Valid @ModelAttribute("userRequest") UserRequest form,
                       BindingResult result,
                       RedirectAttributes redirectAttributes) {
        if (result.hasErrors()) {
            return "user/form";
        }

        userService.saveUser(form.getUsername(), form.getEmail());

        // Flash attributes survive a redirect (replaces request.setAttribute)
        redirectAttributes.addFlashAttribute("message", "User saved successfully");
        return "redirect:/user/list";   // Replaces mapping.findForward("success")
    }

    @GetMapping("/list")
    public String list(Model model) {
        model.addAttribute("users", userService.findAllUsers());
        return "user/list";
    }
}
```

### 5.3 Migrating DispatchAction (Struts 1.x) / Multi-Method Actions (Struts 2.x)

**Struts DispactAction allowed one Action class with multiple methods, accessed via `?method=save`:**

```xml
<action path="/user" type="com.company.action.UserDispatchAction"
        name="userForm" parameter="method" ...>
```

In Spring, this is the default model — just use separate `@GetMapping`/`@PostMapping` methods on one controller:

```
Old: /user.do?method=save   →  New: @PostMapping("/user/save")
Old: /user.do?method=list   →  New: @GetMapping("/user/list")
Old: /user.do?method=delete →  New: @PostMapping("/user/{id}/delete")
```

### 5.4 Accessing Servlet Objects (When You Absolutely Must)

| Struts | Spring Boot |
|---|---|
| `execute(mapping, form, request, response)` — always available | Inject as method parameters only when needed |
| `request.getParameter("x")` | `@RequestParam String x` |
| `request.getAttribute("x")` | `model.addAttribute("x", value)` |
| `request.getSession()` | `HttpSession session` parameter or `@SessionAttributes` |
| `response.sendRedirect(url)` | `return "redirect:" + url` |
| `request.getParameterValues("x")` | `@RequestParam List<String> x` |

If you absolutely need the raw Servlet objects:
```java
@GetMapping("/something")
public String handle(HttpServletRequest request,
                     HttpServletResponse response,
                     HttpSession session) {
    // Use sparingly — prefer @RequestParam, Model, etc.
}
```

---

<a name="phase-6"></a>
## Phase 6 — Migrate JSP Pages and Taglibs

This is the most labor-intensive phase because you must touch every JSP. You have two paths:

| Factor | Keep JSP (quick migration) | Migrate to Thymeleaf (modern long-term) |
|---|---|---|
| Speed | ✅ Faster initially | ❌ Slower (rewrite each template) |
| Long-term support | ❌ JSP is legacy; embedded server has limited support | ✅ First-class Spring Boot support |
| Learning curve | ✅ If you already know JSP | Moderate |
| Template preview | ❌ Needs running server | ✅ Can open in browser |
| Recommendation | Short-term bridge during migration | Long-term target |

**Recommended approach:** Keep JSPs initially for speed, then migrate to Thymeleaf page-by-page after the controllers are stable.

### 6.1 Taglib Translation Table

| Struts HTML Tag | Spring Form Tag (JSP) | Thymeleaf Equivalent |
|---|---|---|
| `<html:form action="/login">` | `<form:form action="/login" modelAttribute="loginRequest">` | `<form th:action="@{/login}" th:object="${loginRequest}">` |
| `<html:text property="username"/>` | `<form:input path="username"/>` | `<input type="text" th:field="*{username}">` |
| `<html:password property="password"/>` | `<form:password path="password"/>` | `<input type="password" th:field="*{password}">` |
| `<html:select property="country">` | `<form:select path="country">` | `<select th:field="*{country}">` |
| `<html:checkbox property="active"/>` | `<form:checkbox path="active"/>` | `<input type="checkbox" th:field="*{active}">` |
| `<html:textarea property="notes"/>` | `<form:textarea path="notes"/>` | `<textarea th:field="*{notes}">` |
| `<html:hidden property="id"/>` | `<form:hidden path="id"/>` | `<input type="hidden" th:field="*{id}">` |
| `<html:errors/>` | `<form:errors path="*"/>` | `<span th:errors="*{*}">` |
| `<html:submit>Save</html:submit>` | `<button type="submit">Save</button>` | `<button type="submit">Save</button>` |
| `<html:link action="/user/list">` | `<a href="<c:url value='/user/list'/>">` | `<a th:href="@{/user/list}">` |

| Struts Logic Tag | JSTL Equivalent | Thymeleaf Equivalent |
|---|---|---|
| `<logic:equal name="x" value="y">` | `<c:if test="${x eq 'y'}">` | `<span th:if="${x == 'y'}">` |
| `<logic:notEqual>` | `<c:if test="${x ne 'y'}">` | `<span th:if="${x != 'y'}">` |
| `<logic:present name="x">` | `<c:if test="${not empty x}">` | `<span th:if="${x != null}">` |
| `<logic:notPresent name="x">` | `<c:if test="${empty x}">` | `<span th:if="${x == null}">` |
| `<logic:iterate id="item" name="list">` | `<c:forEach var="item" items="${list}">` | `<span th:each="item : ${list}">` |
| `<logic:redirect action="/path">` | (Handled in controller) | (Handled in controller) |

| Struts Bean Tag | JSTL/EL Equivalent | Thymeleaf Equivalent |
|---|---|---|
| `<bean:write name="user" property="name"/>` | `${user.name}` | `<span th:text="${user.name}">` or `[[${user.name}]]` |
| `<bean:message key="label.username"/>` | `<spring:message code="label.username"/>` | `<span th:text="#{label.username}">` |
| `<bean:include page="/header.jsp"/>` | `<jsp:include page="/header.jsp"/>` | `<div th:replace="~{fragments/header :: header}">` |

### 6.2 Complete JSP Before → After

**Before (Struts JSP):**
```jsp
<%@ taglib uri="http://struts.apache.org/tags-html" prefix="html" %>
<%@ taglib uri="http://struts.apache.org/tags-bean" prefix="bean" %>
<%@ taglib uri="http://struts.apache.org/tags-logic" prefix="logic" %>

<html:form action="/user/save">
    <html:errors/>

    <p>
        <bean:message key="label.username"/>:
        <html:text property="username"/>
    </p>

    <logic:present name="user" property="id">
        <html:hidden property="id"/>
    </logic:present>

    <html:submit>
        <bean:message key="button.save"/>
    </html:submit>
</html:form>
```

**After (Spring JSP + JSTL):**
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>

<c:set var="ctx" value="${pageContext.request.contextPath}"/>

<form:form action="${ctx}/user/save" modelAttribute="userRequest">
    <form:errors path="*" cssClass="error"/>

    <p>
        <spring:message code="label.username"/>:
        <form:input path="username"/>
        <form:errors path="username" cssClass="error"/>
    </p>

    <c:if test="${not empty userRequest.id}">
        <form:hidden path="id"/>
    </c:if>

    <button type="submit">
        <spring:message code="button.save"/>
    </button>
</form:form>
```

**After (Thymeleaf):**
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <form th:action="@{/user/save}" th:object="${userRequest}" method="post">
        <div th:if="${#fields.hasErrors('*')}" class="error">
            <ul>
                <li th:each="err : ${#fields.errors('*')}" th:text="${err}"></li>
            </ul>
        </div>

        <p>
            <label th:text="#{label.username}">Username</label>:
            <input type="text" th:field="*{username}">
            <span th:errors="*{username}" class="error"></span>
        </p>

        <input type="hidden" th:if="*{id != null}" th:field="*{id}">

        <button type="submit" th:text="#{button.save}">Save</button>
    </form>
</body>
</html>
```

### 6.3 Migration Steps for Each JSP

```
For EACH JSP file:
  1. Make a copy (keep original as reference)
  2. Remove old Struts <%@ taglib %> declarations
  3. Add new taglib declarations (JSTL + Spring tags, or Thymeleaf namespace)
  4. Replace <html:xxx> → <form:xxx> (or standard HTML with th:field)
  5. Replace <logic:xxx> → <c:xxx> (or th:if / th:each)
  6. Replace <bean:xxx> → EL expressions or <spring:message> (or th:text / #{})
  7. Ensure all form actions use ${ctx} or @{...} for context path
  8. Test the page renders correctly
```

---

<a name="phase-7"></a>
## Phase 7 — Migrate Validation

### 7.1 Struts Validator → Jakarta Bean Validation

| Struts Validator Rule | Jakarta Bean Validation Annotation |
|---|---|
| `required` | `@NotNull` or `@NotBlank` (for strings) |
| `minlength` | `@Size(min=n)` |
| `maxlength` | `@Size(max=n)` |
| `email` | `@Email` |
| `url` | `@URL` (Hibernate Validator) |
| `date` | `@Past`, `@Future`, or `@Pattern` |
| `integer` | `@Digits(integer=n, fraction=0)` |
| `range` | `@Min(n)` + `@Max(m)` |
| `creditCard` | `@CreditCardNumber` (Hibernate Validator) |
| `mask` (regex) | `@Pattern(regexp="...")` |
| `validwhen` | Custom validator or `@AssertTrue` |

**Before (validation.xml):**
```xml
<form name="loginForm">
    <field property="username" depends="required,minlength">
        <arg0 key="label.username"/>
        <var>
            <var-name>minlength</var-name>
            <var-value>3</var-value>
        </var>
    </field>
    <field property="email" depends="required,email">
        <arg0 key="label.email"/>
    </field>
</form>
```

**After (DTO annotation):**
```java
public class LoginRequest {
    @NotBlank(message = "{error.username.required}")
    @Size(min = 3, message = "{error.username.minlength}")
    private String username;

    @NotBlank(message = "{error.email.required}")
    @Email(message = "{error.email.invalid}")
    private String email;
}
```

### 7.2 Custom Cross-Field Validation

**Before (Struts ActionForm.validate()):**
```java
public ActionErrors validate(ActionMapping mapping, HttpServletRequest request) {
    ActionErrors errors = new ActionErrors();
    if (!password.equals(confirmPassword)) {
        errors.add("confirmPassword", new ActionMessage("error.password.mismatch"));
    }
    return errors;
}
```

**After (Bean Validation — `@AssertTrue` approach):**
```java
public class RegistrationRequest {
    private String password;
    private String confirmPassword;

    // No annotation needed on this — it's a computed check
    @AssertTrue(message = "Passwords must match")
    public boolean isPasswordMatching() {
        return password != null && password.equals(confirmPassword);
    }
}
```

**Or with a custom class-level annotation:**
```java
@PasswordMatch  // Custom constraint
public class RegistrationRequest {
    private String password;
    private String confirmPassword;
}
```

### 7.3 Triggering Validation in the Controller

The `@Valid` annotation triggers validation. `BindingResult` captures any errors:

```java
@PostMapping("/register")
public String register(@Valid @ModelAttribute("form") RegistrationRequest form,
                       BindingResult result) {
    if (result.hasErrors()) {
        return "register";    // Re-displays form with error messages
    }
    userService.register(form);
    return "redirect:/success";
}
```

---

<a name="phase-8"></a>
## Phase 8 — Migrate Tiles Layouts

### 8.1 If You Have Apache Tiles

**Before (Struts tiles-defs.xml):**
```xml
<definition name=".mainLayout" template="/layout/mainLayout.jsp">
    <put name="header" value="/common/header.jsp"/>
    <put name="footer" value="/common/footer.jsp"/>
    <put name="menu"   value="/common/menu.jsp"/>
</definition>

<definition name=".user.list" extends=".mainLayout">
    <put name="body" value="/user/list.jsp"/>
</definition>
```

### 8.2 Option A — Keep Tiles (Quickest)

Add the dependency and configure:

```xml
<dependency>
    <groupId>org.apache.tiles</groupId>
    <artifactId>tiles-jakarta</artifactId>
    <version>3.0.8</version>
</dependency>
```

```java
@Configuration
public class TilesConfig {
    @Bean
    public TilesConfigurer tilesConfigurer() {
        TilesConfigurer configurer = new TilesConfigurer();
        configurer.setDefinitions("/WEB-INF/tiles-defs.xml");
        return configurer;
    }

    @Bean
    public TilesViewResolver tilesViewResolver() {
        return new TilesViewResolver();
    }
}
```

> **⚠️ Note:** Tiles is effectively dead technology. Use this only as a temporary bridge.

### 8.3 Option B — Thymeleaf Layout Dialect (Recommended)

Add dependency:
```xml
<dependency>
    <groupId>nz.net.ultraq.thymeleaf</groupId>
    <artifactId>thymeleaf-layout-dialect</artifactId>
</dependency>
```

**Main layout (`templates/layout/main.html`):**
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout">
<head>
    <title th:text="${pageTitle}">App</title>
</head>
<body>
    <header th:replace="~{fragments/header :: header}"></header>
    <nav    th:replace="~{fragments/menu   :: menu}"></nav>
    <main   layout:fragment="content">
        <!-- Page-specific content injected here -->
    </main>
    <footer th:replace="~{fragments/footer :: footer}"></footer>
</body>
</html>
```

**Content page (`templates/user/list.html`):**
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{layout/main}">
<head>
    <title>User List</title>
</head>
<body>
    <div layout:fragment="content">
        <h1>Users</h1>
        <table>
            <tr th:each="user : ${users}">
                <td th:text="${user.username}">username</td>
                <td th:text="${user.email}">email</td>
            </tr>
        </table>
    </div>
</body>
</html>
```

### 8.4 Simple JSP Includes

If your Tiles usage was just simple includes:

```jsp
<!-- Old: Tiles replace with <jsp:include> -->
<jsp:include page="/common/header.jsp"/>
<!-- Content here -->
<jsp:include page="/common/footer.jsp"/>
```

---

<a name="phase-9"></a>
## Phase 9 — Migrate Internationalization (i18n)

### 9.1 Message Properties

This is one of the easiest migrations — the actual `.properties` files barely change.

**Before (struts-config.xml + ApplicationResources.properties):**
```xml
<message-resources parameter="ApplicationResources"/>
```
```
# ApplicationResources.properties
label.username=Username
error.required={0} is required.
```

**After (Spring Boot):**

Move the files:
```
src/main/resources/messages/messages.properties
src/main/resources/messages/messages_fr.properties
src/main/resources/messages/messages_de.properties
```

```yaml
spring:
  messages:
    basename: messages/messages
    encoding: UTF-8
```

Usage:
- **Thymeleaf:** `<label th:text="#{label.username}">Username</label>`
- **JSP:** `<spring:message code="label.username"/>`
- **Java:** `@Autowired MessageSource messageSource; messageSource.getMessage("label.username", null, locale);`

### 9.2 Locale Configuration

```java
@Configuration
public class I18nConfig implements WebMvcConfigurer {

    @Bean
    public LocaleResolver localeResolver() {
        SessionLocaleResolver resolver = new SessionLocaleResolver();
        resolver.setDefaultLocale(Locale.ENGLISH);
        return resolver;
    }

    @Bean
    public LocaleChangeInterceptor localeChangeInterceptor() {
        LocaleChangeInterceptor interceptor = new LocaleChangeInterceptor();
        interceptor.setParamName("lang");   // ?lang=fr switches language
        return interceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(localeChangeInterceptor());
    }
}
```

---

<a name="phase-10"></a>
## Phase 10 — Migrate Interceptors, Filters, and Exception Handling

### 10.1 Struts RequestProcessor → Spring HandlerInterceptor

If you overrode `RequestProcessor` for auth checks:

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) throws Exception {
        if (request.getSession().getAttribute("user") == null) {
            response.sendRedirect(request.getContextPath() + "/login");
            return false;
        }
        return true;
    }
}
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final AuthInterceptor authInterceptor;

    public WebConfig(AuthInterceptor authInterceptor) {
        this.authInterceptor = authInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/secure/**")
                .excludePathPatterns("/login", "/public/**");
    }
}
```

### 10.2 Servlet Filters

Any `<filter>` from `web.xml` becomes a Spring bean:

```java
@Bean
public FilterRegistrationBean<CharacterEncodingFilter> encodingFilter() {
    FilterRegistrationBean<CharacterEncodingFilter> reg = new FilterRegistrationBean<>();
    reg.setFilter(new CharacterEncodingFilter("UTF-8"));
    reg.addUrlPatterns("/*");
    reg.setOrder(1);
    return reg;
}
```

### 10.3 Exception Handling

**Before (struts-config.xml `<global-exceptions>`):**
```xml
<global-exceptions>
    <exception type="com.company.exception.DataAccessException"
               key="error.data.access"
               path="/error.jsp"/>
</global-exceptions>
```

**After (Spring `@ControllerAdvice`):**
```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(DataAccessException.class)
    public String handleDataAccess(DataAccessException ex, Model model) {
        model.addAttribute("errorMessage", "Database error. Please try again.");
        return "error/database-error";
    }

    @ExceptionHandler(Exception.class)
    public String handleGeneral(Exception ex, Model model) {
        model.addAttribute("errorMessage", "An unexpected error occurred.");
        return "error/general";
    }
}
```

### 10.4 Duplicate Form Submission Prevention

**Struts had `saveToken(request)` / `isTokenValid(request)`. In Spring:**

```java
@Controller
public class FormController {

    @GetMapping("/form")
    public String showForm(Model model, HttpSession session) {
        // Generate a token
        String token = UUID.randomUUID().toString();
        session.setAttribute("formToken", token);
        model.addAttribute("formToken", token);
        return "form";
    }

    @PostMapping("/form")
    public String submit(@RequestParam String formToken,
                         HttpSession session,
                         Model model) {
        String sessionToken = (String) session.getAttribute("formToken");
        if (!formToken.equals(sessionToken)) {
            model.addAttribute("error", "Form already submitted.");
            return "form";
        }
        session.removeAttribute("formToken");
        // Process form...
        return "redirect:/success";
    }
}
```

In your Thymeleaf template:
```html
<input type="hidden" th:value="${formToken}" name="formToken">
```

---

<a name="phase-11"></a>
## Phase 11 — Migrate Service / DAO Layers

### 11.1 The Good News

Your business logic in service and DAO classes should migrate with **minimal changes**. The main improvements are:

| Old Pattern | New Pattern |
|---|---|
| `new UserService()` in Action | `@Service` + constructor injection |
| Manual JDBC with try-catch-finally | `JdbcTemplate` or Spring Data JPA |
| Manual transaction management | `@Transactional` |
| Hardcoded connection strings | `application.yml` properties |
| JNDI lookups for DataSource | Auto-configured DataSource |

### 11.2 DAO → JdbcTemplate Example

**Before:**
```java
public class UserDAO {
    public User findById(Long id) {
        Connection conn = null;
        PreparedStatement stmt = null;
        ResultSet rs = null;
        try {
            InitialContext ctx = new InitialContext();
            DataSource ds = (DataSource) ctx.lookup("java:comp/env/jdbc/myDB");
            conn = ds.getConnection();
            stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
            stmt.setLong(1, id);
            rs = stmt.executeQuery();
            if (rs.next()) {
                return mapRow(rs);
            }
            return null;
        } finally {
            if (rs != null) rs.close();
            if (stmt != null) stmt.close();
            if (conn != null) conn.close();
        }
    }
}
```

**After:**
```java
@Repository
public class UserRepositoryImpl {

    private final JdbcTemplate jdbcTemplate;

    public UserRepositoryImpl(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public Optional<User> findById(Long id) {
        List<User> users = jdbcTemplate.query(
            "SELECT * FROM users WHERE id = ?",
            new BeanPropertyRowMapper<>(User.class),
            id
        );
        return users.isEmpty() ? Optional.empty() : Optional.of(users.get(0));
    }
}
```

### 11.3 Spring Data JPA (Even Simpler)

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    List<User> findByEmailContainingIgnoreCase(String email);
    // Spring Data generates findById, findAll, save, delete automatically!
}

@Service
@Transactional
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public Optional<User> findById(Long id) {
        return userRepository.findById(id);
    }

    public void save(User user) {
        userRepository.save(user);
    }
}
```

### 11.4 Database Migration Management

If your migration involves schema changes, use Flyway or Liquibase:

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

Place SQL migration scripts in `src/main/resources/db/migration/`:
```
V1__initial_schema.sql
V2__add_user_table.sql
V3__migrate_legacy_data.sql
```

Spring Boot auto-detects Flyway and runs migrations on startup.

---

<a name="phase-12"></a>
## Phase 12 — Special Cases and Edge Scenarios

### 12.1 File Upload

**Before (Struts ActionForm with FormFile):**
```java
public class UploadForm extends ActionForm {
    private FormFile file;
    // ...
}
```

**After (Spring MultipartFile):**
```java
@PostMapping("/upload")
public String upload(@RequestParam("file") MultipartFile file,
                     RedirectAttributes redirectAttributes) {
    if (!file.isEmpty()) {
        String filename = file.getOriginalFilename();
        Files.copy(file.getInputStream(),
                   Paths.get("/uploads/" + filename));
        redirectAttributes.addFlashAttribute("message", "Uploaded: " + filename);
    }
    return "redirect:/admin";
}
```

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 20MB
```

### 12.2 File Download

**Struts used `StreamResult`. In Spring:**
```java
@GetMapping("/download/{filename}")
public ResponseEntity<Resource> download(@PathVariable String filename) {
    Path path = Paths.get("/storage/" + filename);
    Resource resource = new UrlResource(path.toUri());

    return ResponseEntity.ok()
        .header(HttpHeaders.CONTENT_DISPOSITION,
                "attachment; filename=\"" + resource.getFilename() + "\"")
        .body(resource);
}
```

### 12.3 JSON / AJAX Endpoints

**Struts 2 had JSONPlugin. In Spring, it's built-in and simpler:**
```java
@RestController
@RequestMapping("/api")
public class UserApiController {

    @GetMapping("/users")
    public List<User> listUsers() {
        return userService.findAllUsers();   // Automatically converted to JSON
    }

    @GetMapping("/users/{id}")
    public ResponseEntity<?> getUser(@PathVariable Long id) {
        return userService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}
```

### 12.4 Multiple Struts Modules

If your Struts app used multiple modules (multiple `struts-config.xml` files with different prefixes), those become separate `@Controller` classes with their own `@RequestMapping` prefixes:

```
Module /admin/*  → @Controller @RequestMapping("/admin") + AdminController
Module /store/*  → @Controller @RequestMapping("/store") + StoreController
```

### 12.5 Custom Taglibs

If you have custom in-house Struts taglibs:
1. Catalog every custom tag and what it does
2. Determine if it can be replaced with a Thymeleaf fragment, a JSTL custom tag, or a Spring `@Component` + EL function
3. If the logic is complex, consider creating a Thymeleaf Dialect or writing a simple View Helper bean:

```java
@Component
public class ViewHelpers {
    public String formatCurrency(BigDecimal amount) {
        return NumberFormat.getCurrencyInstance().format(amount);
    }
}
```

```html
<!-- Usage in Thymeleaf -->
<span th:text="${@viewHelpers.formatCurrency(product.price)}">$0.00</span>
```

### 12.6 Struts Chain / Command Pattern

If your app uses `org.apache.struts.chain`, you're dealing with a Chain of Responsibility pattern. Map this to:
- Spring `HandlerInterceptor` chains (for cross-cutting concerns)
- `@Service` methods calling each other (for business logic chains)
- Spring `@EventListener` / Application Events (for asynchronous processing)

### 12.7 CGI / Binary Content

If your app serves binary content through Actions:
```java
@GetMapping("/image/{id}")
@ResponseBody
public byte[] getImage(@PathVariable Long id) {
    return imageService.getImageBytes(id);
}
```

### 12.8 Struts 2 ValueStack / OGNL Migration

**Struts 2 puts everything on a ValueStack accessible via OGNL expressions. Spring uses the Model explicitly:**

- `getText("key")` in Action → `messageSource.getMessage("key", null, locale)` in service or `#{key}` in Thymeleaf
- OGNL expressions like `user.name` → `${user.name}` (EL) or `${user.name}` (Thymeleaf)
- `ActionContext.getContext().getSession()` → inject `HttpSession` as method parameter

---

<a name="phase-13"></a>
## Phase 13 — Handle the Jakarta EE Namespace Change

**⚠️ This is a critical step that many guides miss.** Spring Boot 3.x requires Jakarta EE 9+, which means the `javax.*` namespace has been renamed to `jakarta.*`.

### What Must Change

| Old Import (Struts / old Java EE) | New Import (Jakarta EE / Spring Boot 3) |
|---|---|
| `javax.servlet.http.HttpServletRequest` | `jakarta.servlet.http.HttpServletRequest` |
| `javax.servlet.http.HttpServletResponse` | `jakarta.servlet.http.HttpServletResponse` |
| `javax.servlet.http.HttpSession` | `jakarta.servlet.http.HttpSession` |
| `javax.servlet.jsp.JspWriter` | `jakarta.servlet.jsp.JspWriter` |
| `javax.validation.constraints.NotBlank` | `jakarta.validation.constraints.NotBlank` |
| `javax.persistence.Entity` | `jakarta.persistence.Entity` |
| `javax.xml.bind.annotation` | `jakarta.xml.bind.annotation` |

### How to Fix

1. **Global find-and-replace** across your entire codebase:
   ```
   Find:    javax.servlet
   Replace: jakarta.servlet

   Find:    javax.validation
   Replace: jakarta.validation

   Find:    javax.persistence
   Replace: jakarta.persistence
   ```

2. **JSP `taglib` URIs** must also be updated:
   ```jsp
   <!-- Old -->
   <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

   <!-- New -->
   <%@ taglib uri="jakarta.tags.core" prefix="c" %>
   ```

   Full JSTL URI mappings:
   ```
   http://java.sun.com/jsp/jstl/core       → jakarta.tags.core
   http://java.sun.com/jsp/jstl/fmt        → jakarta.tags.fmt
   http://java.sun.com/jsp/jstl/sql        → jakarta.tags.sql
   http://java.sun.com/jsp/jstl/functions  → jakarta.tags.functions
   ```

3. **Dependencies** must use the Jakarta variants:
   ```xml
   <dependency>
       <groupId>jakarta.servlet.jsp.jstl</groupId>
       <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
   </dependency>
   <dependency>
       <groupId>org.glassfish.web</groupId>
       <artifactId>jakarta.servlet.jsp.jstl</artifactId>
   </dependency>
   ```

---

<a name="phase-14"></a>
## Phase 14 — Testing

### 14.1 The Advantage

Struts testing required `StrutsTestCase`, mock ActionServlets, and complicated setup. Spring testing is dramatically simpler.

### 14.2 Controller Unit Tests

Add this dependency for testing:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private UserService userService;

    @Test
    void shouldDisplayUserList() throws Exception {
        when(userService.findAllUsers())
            .thenReturn(List.of(new User("Alice", "alice@example.com")));

        mockMvc.perform(get("/user/list"))
            .andExpect(status().isOk())
            .andExpect(view().name("user/list"))
            .andExpect(model().attributeExists("users"))
            .andExpect(content().string(containsString("Alice")));
    }

    @Test
    void shouldRedirectAfterSuccessfulSave() throws Exception {
        mockMvc.perform(post("/user/save")
                .param("username", "Bob")
                .param("email", "bob@example.com"))
            .andExpect(status().is3xxRedirection())
            .andExpect(redirectedUrl("/user/list"));
    }

    @Test
    void shouldShowFormAgainOnValidationError() throws Exception {
        mockMvc.perform(post("/user/save")
                .param("username", "")       // Invalid — blank
                .param("email", "invalid"))  // Invalid — not an email
            .andExpect(status().isOk())
            .andExpect(view().name("user/form"))
            .andExpect(model().attributeHasErrors("userRequest"));
    }
}
```

### 14.3 Service Layer Tests

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldFindUserById() {
        User user = new User("Alice", "alice@example.com");
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        Optional<User> result = userService.findById(1L);

        assertThat(result).isPresent();
        assertThat(result.get().getUsername()).isEqualTo("Alice");
    }
}
```

### 14.4 Integration Tests

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UserIntegrationTest {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldAccessLoginPage() {
        ResponseEntity<String> response = restTemplate.getForEntity(
            "http://localhost:" + port + "/login", String.class);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).contains("Login");
    }
}
```

### 14.5 Automated Comparison Testing

During migration, compare output from old and new endpoints:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class MigrationComparisonTest {

    @LocalServerPort
    private int newPort;

    private RestTemplate oldApp = new RestTemplate();   // points to Struts at localhost:8081
    private RestTemplate newApp = new RestTemplate();

    @Test
    void loginPagesShouldBeSemanticallyEquivalent() {
        String oldHtml = oldApp.getForObject(
            "http://localhost:8081/login.do", String.class);
        String newHtml = newApp.getForObject(
            "http://localhost:" + newPort + "/login", String.class);

        // Strip dynamic elements (CSRF tokens, timestamps, etc.)
        assertThat(normalizeHtml(oldHtml)).contains("Username");
        assertThat(normalizeHtml(newHtml)).contains("Username");
    }

    private String normalizeHtml(String html) {
        return html.replaceAll("\\s+", " ")
                    .replaceAll("<input[^>]*_csrf[^>]*>", "");
    }
}
```

### 14.6 Performance Regression Testing

Establish baseline metrics from the Struts app and compare against the Spring Boot app:

```java
@Test
void loginShouldPerformWithinBaseline() {
    long start = System.currentTimeMillis();
    for (int i = 0; i < 100; i++) {
        restTemplate.postForEntity("/login",
            new LoginRequest("user", "password"), String.class);
    }
    long duration = System.currentTimeMillis() - start;
    assertThat(duration).isLessThan(5000);   // 100 logins under 5 seconds
}
```

---

<a name="phase-15"></a>
## Phase 15 — Deployment

### 15.1 Modern Way — Embedded JAR (Recommended)

```bash
mvn clean package
java -jar target/application.jar
```

No external Tomcat installation needed. The JAR contains everything.

### 15.2 Traditional Way — External Tomcat WAR

```xml
<!-- pom.xml -->
<packaging>war</packaging>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
```

```java
@SpringBootApplication
public class Application extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return builder.sources(Application.class);
    }
}
```

### 15.3 Docker

```dockerfile
FROM eclipse-temurin:17-jre
COPY target/application.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 15.4 Monitoring with Spring Boot Actuator

Add for production monitoring:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Accessible endpoints:
- `/actuator/health` — Is the app alive?
- `/actuator/metrics` — Performance metrics
- `/actuator/env` — Configuration properties
- `/actuator/loggers` — Dynamic log level changes

### 15.5 Zero-Downtime Cutover

For production cutover with no downtime:

1. **Session persistence:** Configure Spring Session with Redis/JDBC so user sessions survive the redirect change:
```xml
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-jdbc</artifactId>
</dependency>
```

2. **Blue-green deployment:** Run both apps behind the reverse proxy. When ready, swap the Nginx routing for one URL prefix at a time.

3. **Canary testing:** Route 5% of traffic to Spring Boot first, monitor errors for 1 hour, then 25%, then 100%.

4. **Rollback plan:** Keep the Struts WAR on standby for at least 1 week after full cutover.

---

<a name="checklist"></a>
## Complete Migration Checklist

### Phase 0 — Discovery
- [ ] Identify Struts version (1.x or 2.x)
- [ ] Create full inventory spreadsheet (URLs → Actions → Forms → JSPs)
- [ ] List all taglibs used
- [ ] List all validation rules
- [ ] List all Tiles definitions
- [ ] List all message resource bundles
- [ ] Document all database queries
- [ ] Set up version control branch

### Phase 1 — Project Setup
- [ ] Generate Spring Boot project
- [ ] Configure database connection in `application.yml`
- [ ] Verify empty app starts
- [ ] Configure JSP view resolver or Thymeleaf
- [ ] Set up Jakarta EE namespace (javax → jakarta)

### Phase 2 — Non-Web Layer
- [ ] Migrate DAO classes to `@Repository` or Spring Data JPA interfaces
- [ ] Migrate Service classes to `@Service` with constructor injection
- [ ] Set up Flyway/Liquibase for database migrations
- [ ] Write unit tests for services

### Phase 3 — Configuration
- [ ] Create `@Configuration` classes
- [ ] Migrate message resources to `messages.properties`
- [ ] Configure i18n (`LocaleResolver`, `LocaleChangeInterceptor`)
- [ ] Set up Spring Security (if app has authentication)
- [ ] Migrate `web.xml` filters to `FilterRegistrationBean`

### Phase 4 — Migrate Module by Module
For each module (Login, User Management, Reports, etc.):

- [ ] Create DTO class(es) replacing ActionForm
- [ ] Add Jakarta Bean Validation annotations
- [ ] Create `@Controller` class with `@GetMapping`/`@PostMapping` methods
- [ ] Extract business logic into `@Service` classes
- [ ] Replace JSP taglibs (Struts → Spring + JSTL, or → Thymeleaf)
- [ ] Write `@WebMvcTest` for the controller
- [ ] Manual visual comparison with old page
- [ ] Update reverse proxy routing

### Phase 5 — Global Concerns
- [ ] Migrate Tiles layouts → Thymeleaf Layout Dialect or Tiles 3
- [ ] Migrate exception handling → `@ControllerAdvice`
- [ ] Set up file upload configuration
- [ ] Handle legacy `.do` URL redirects
- [ ] Set up CSRF protection (or temporarily disable)
- [ ] Add Spring Boot Actuator for monitoring

### Phase 6 — Testing & Deployment
- [ ] Run all tests
- [ ] Page-by-page visual comparison
- [ ] Test all form submissions (valid + invalid data)
- [ ] Test i18n (language switching)
- [ ] Test authentication/authorization
- [ ] Performance benchmark vs baseline
- [ ] Deploy to staging
- [ ] Configure reverse proxy
- [ ] Smoke tests on production
- [ ] Monitor for 48 hours
- [ ] Decommission Struts application

---

<a name="summary"></a>
## Key Mental Model Shift (Summary)

| Old Struts Thinking | New Spring Boot Thinking |
|---|---|
| Everything configured in XML files | Everything configured with annotations and `application.yml` |
| One Action class handles one URL + all HTTP methods | One Controller class handles many URLs; methods separated by `@GetMapping`/`@PostMapping` |
| `ActionForm` extends framework class | Plain POJO; no inheritance needed |
| `execute()` method with if/else for different operations | Separate method for each operation |
| `mapping.findForward("name")` | `return "viewName"` string |
| `new Service()` to get business logic | `@Autowired` / constructor injection |
| Custom tag libraries in every JSP | Standard HTML + `th:*` attributes (Thymeleaf) or JSTL |
| `request.setAttribute()` / `request.getParameter()` | `Model.addAttribute()` / `@RequestParam` |
| Deploy WAR to external Tomcat | Run as standalone JAR with embedded server |

**The single most important concept:** In Struts, the framework controls your code (it instantiates Actions, populates Forms, calls validate()). In Spring, **your code is in charge** — you tell Spring what to do through annotations and configuration. The controller is a thin dispatcher; the real work happens in `@Service` classes that know nothing about HTTP.

---

Good luck with your migration! Start with the simplest screen (like a static "About" page or the login page), get the full pipeline working end-to-end, and then tackle the complex modules one by one. The Strangler Fig approach means you can make mistakes on one module without bringing down the entire application.
