# What is Spring Security?

Spring Security is a powerful security framework in the Spring ecosystem that provides authentication, authorization, and protection against common security vulnerabilities in Java applications.

It integrates with Spring Boot and Spring MVC to secure web applications and REST APIs.

### Why do we need Spring Security?

Consider an e-commerce application with the following APIs:

| API                     | Security Requirement |
|-------------------------|----------------------|
| `GET /products`         | Public access        |
| `POST /products`        | ADMIN only           |
| `DELETE /products/{id}` | ADMIN only           |
| `GET /orders`           | Authenticated users  |
| `GET /users/profile`    | Authenticated users  |
| `GET /admin/dashboard`  | ADMIN only           |

Without Spring Security, developers would need to implement authentication, authorization, password verification, session management, and security protections manually.

Spring Security provides reusable infrastructure for these requirements.
Main responsibilities
1. Authenticate users.
2. Authorize access to APIs and application resources.
3. Secure passwords using password hashing.
4. Manage authenticated user information.
5. Manage HTTP sessions.
6. Support token-based authentication.
7. Protect against common attacks such as CSRF.
8. Integrate with OAuth2 and OpenID Connect.

Example

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}

```

Here:
- /public/** can be accessed without authentication.
- /admin/** requires the ADMIN role.
- All other endpoints require authentication.
- formLogin() enables form-based authentication.

**Important:** 

**@EnableWebSecurity** enables Spring Security's web security integration. In Spring Boot applications, 
security auto-configuration often provides the necessary infrastructure without requiring you to add this
annotation explicitly.

## **Features of Spring Security**

| Feature            | Description                                       | Important Component                |
|--------------------|---------------------------------------------------|------------------------------------|
| Authentication     | Verifies user identity                            | `AuthenticationManager`           |
| Authorization      | Checks user permissions                           | `AuthorizationManager`             |
| Password Encoding  | Securely hashes passwords                         | `PasswordEncoder`                  |
| User Management    | Loads user information                            | `UserDetailsService`               |
| Session Management | Controls HTTP sessions                            | `SessionManagementConfigurer`      |
| CSRF Protection    | Protects against CSRF attacks                     | `CsrfFilter`                       |
| Security Filters   | Intercepts incoming requests                      | `SecurityFilterChain`              |
| Method Security    | Secures service methods                           | `@PreAuthorize`, `@PostAuthorize`  |
| OAuth2 Support     | Supports OAuth2 authentication and authorization  | OAuth2 components                  |
| JWT Support        | Validates JWT bearer tokens                       | `JwtAuthenticationProvider`       |
| Security Context   | Stores current authentication information         | `SecurityContextHolder`            |
| Remember-Me        | Supports persistent login functionality           | Remember-me services               |

### 1. Authentication

Verifies user credentials.

Example:

    Username: john
    Password: password123


Spring Security validates these credentials through its authentication infrastructure.

### 2. Authorization

Controls which resources an authenticated user can access.

    .requestMatchers("/admin/**").hasRole("ADMIN")


### 3. Password Encoding

Spring Security provides PasswordEncoder implementations such as:
- BCryptPasswordEncoder
- Argon2PasswordEncoder
- Pbkdf2PasswordEncoder
- SCryptPasswordEncoder
  
Passwords should be stored using an appropriate password hashing algorithm, not plain text.

### 4. Method-Level Security

Security can be applied directly to service methods.

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
}


@Service
public class ProductService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteProduct(Long id) {
        // Delete product
    }
}

```

Only users with the ADMIN role can invoke this method successfully.

## Spring Security Architecture

Spring Security follows a filter-based architecture. It intercepts incoming HTTP requests before they reach the Spring MVC DispatcherServlet.

Its architecture mainly consists of the following components:

1. Servlet Filter
2. DelegatingFilterProxy
3. FilterChainProxy
4. SecurityFilterChain
5. Security Filters
6. AuthenticationManager
7. AuthenticationProvider
8. UserDetailsService
9. SecurityContextHolder
10. Authorization components

## High-level architecture

![img_4.png](img_4.png)

```json
             HTTP Request
                  |
                  v
       Servlet Container (Tomcat)
                  |
                  v
        DelegatingFilterProxy
                  |
                  v
           FilterChainProxy
                  |
                  v
          SecurityFilterChain
                  |
                  v
          Security Filters
                  |
          +-------+-------+
          |               |
          v               v
   Authentication     Authorization
          |               |
          v               v
 Authentication       Authorization
    Manager              Manager
          |
          v
 AuthenticationProvider
          |
          v
    UserDetailsService
          |
          v
       Database
                  |
                  v
        DispatcherServlet
                  |
                  v
             Controller
```
### How Spring Security Works Internally

Let's understand the complete request lifecycle using a practical login example.

Suppose John wants to access:

    GET /admin/dashboard


His account contains:

    Username: john
    Password: encoded password
    Authority: ROLE_ADMIN


Step-by-step internal flow
#### Step 1: Client sends an HTTP request

The browser sends an HTTP request to the Spring Boot application.

    GET /admin/dashboard

---
#### Step 2: Request reaches the Servlet Container

The embedded Tomcat server receives the request.

Before the request reaches DispatcherServlet, servlet filters are executed.

---

#### Step 3: DelegatingFilterProxy intercepts the request

**DelegatingFilterProxy** delegates the request to Spring Security's filter infrastructure.

---

#### Step 4: FilterChainProxy receives the request

FilterChainProxy determines which SecurityFilterChain matches the incoming request.

---

#### Step 5: Security filters execute

The selected security filter chain executes its configured filters.

Depending on the authentication mechanism, filters may:
- Extract username and password.
- Extract a session identifier.
- Extract a JWT from the Authorization header.
- Load existing authentication information.
- Perform authentication.
- Apply authorization rules.

---

#### Step 6: Authentication happens

For username/password authentication:

```json
UsernamePasswordAuthenticationFilter
                |
                v
       AuthenticationManager
                |
                v
       AuthenticationProvider
                |
                v
       UserDetailsService
                |
                v
             Database
```


The provider verifies the submitted credentials against the loaded user information.

---

#### Step 7: SecurityContext is updated

After successful authentication, Spring Security stores the authenticated Authentication object in the SecurityContext.

---

#### Step 8: Authorization happens

Spring Security checks whether John has the required authority.

For example:

    .requestMatchers("/admin/**").hasRole("ADMIN")


If John has ROLE_ADMIN, access is granted.

---

#### Step 9: Request reaches the Controller

If all required security checks pass, the request proceeds to Spring MVC.
```json
@RestController
@RequestMapping("/admin")
public class AdminController {

    @GetMapping("/dashboard")
    public String dashboard() {
        return "Welcome to Admin Dashboard";
    }
}
```
---

#### Step 10: Response returns to the client

The controller processes the request and returns the response.

If authentication fails, Spring Security may return an authentication error or initiate a login flow. If authentication succeeds but authorization fails, access is denied.

### Servlet Filter Fundamentals

Before understanding Spring Security's internal components, you must understand Servlet Filters.

#### What is a Servlet Filter?

A Servlet Filter is a Java component that intercepts HTTP requests and responses before or after they reach a servlet.

Filters are part of the Java Servlet API.

They are commonly used for:
- Authentication.
- Authorization.
- Logging.
- Request validation.
- CORS handling.
- Compression.
- Request and response modification.

#### How Servlet Filters work

![img_5.png](img_5.png)

#### Request flow:

    Client
    |
    v
    Filter 1
    |
    v
    Filter 2
    |
    v
    Filter 3
    |
    v
    Servlet / Controller


#### Response flow:

    Servlet / Controller
    |
    v
    Filter 3
    |
    v
    Filter 2
    |
    v
    Filter 1
    |
    v
    Client


The doFilter() method passes control to the next filter or the target resource.
### Filter interface

Servlet API provides the Filter interface.

```java
public interface Filter {

    void init(FilterConfig filterConfig)
            throws ServletException;

    void doFilter(
            ServletRequest request,
            ServletResponse response,
            FilterChain chain)
            throws IOException, ServletException;

    void destroy();
}
```
```json
Method	        Responsibility
init()	        Initializes the filter
doFilter()	Processes requests and responses
destroy()	Performs cleanup before filter removal
```

### Custom Servlet Filter example
Suppose we want to log incoming requests.

```java
@Component
public class RequestLoggingFilter implements Filter {

    @Override
    public void doFilter(
            ServletRequest request,
            ServletResponse response,
            FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpRequest =
            (HttpServletRequest) request;

        System.out.println(
            "Request URI: " + httpRequest.getRequestURI()
        );

        chain.doFilter(request, response);

        System.out.println("Response processing completed");
    }
}

```
### What is FilterChain?
FilterChain is an interface that allows the current filter to pass control to the next filter.

    chain.doFilter(request, response);

Important:
- If chain.doFilter() is called, processing continues.
- If it is not called, the request does not proceed to subsequent filters or the target servlet through that chain.
- Filters can execute additional logic before and after calling it.

### **Servlet Filter vs Spring Security Filter**

| Parameter  | Servlet Filter                                      | Spring Security Filter                         |
|------------|-----------------------------------------------------|------------------------------------------------|
| API        | Servlet API                                         | Usually Servlet Filter API                     |
| Purpose    | General request/response processing                 | Application security                           |
| Managed by | Servlet container or registered Spring integration | Spring Security filter infrastructure          |
| Examples   | LoggingFilter, CompressionFilter                    | CsrfFilter, BasicAuthenticationFilter          |
| Execution  | Servlet filter chain                                | Security filter chain within servlet filtering |

**Important:** Spring Security filters are servlet filters, but they are organized and managed through Spring Security's own filter-chain infrastructure.

### DelegatingFilterProxy

DelegatingFilterProxy is a Servlet Filter provided by Spring Framework.

Its main responsibility is to delegate incoming requests to a Spring-managed Filter bean.
#### Why do we need DelegatingFilterProxy?
Servlet filters are traditionally managed by the servlet container.

However, Spring Security filters are managed by the Spring IoC container.

We need a bridge between these two environments.

That bridge is DelegatingFilterProxy.
#### Internal working

```java
       Servlet Container
              |
              v
      DelegatingFilterProxy
              |
              | Delegates to Spring bean
              v
        FilterChainProxy
              |
              v
       Security Filters
```
How does it work?
1. Servlet container receives an HTTP request.
2. DelegatingFilterProxy intercepts the request.
3. It locates the configured Spring-managed filter bean.
4. It delegates filter processing to that bean.
5. The delegated filter processes the request.

In the standard Spring Security setup, the target bean is named:

**springSecurityFilterChain**

This bean is an instance of **FilterChainProxy**.

### FilterChainProxy

FilterChainProxy is the central entry point into Spring Security's servlet filter infrastructure.

It is a Spring-managed servlet filter that manages one or more SecurityFilterChain instances.

#### Why do we need FilterChainProxy?

An application may have multiple security requirements.

| Endpoint     | Security Requirement      |
|--------------|---------------------------|
| `/api/**`    | JWT authentication        |
| `/admin/**`  | Form-based authentication |
| `/public/**` | Public access             |

Different endpoints may need different security filters.

FilterChainProxy manages the selection and execution of these security filter chains.
#### Internal working

```json
             HTTP Request
                  |
                  v
        DelegatingFilterProxy
                  |
                  v
           FilterChainProxy
                  |
                  v
       Select matching SecurityFilterChain
                  |
          +-------+-------+
          |               |
          v               v
    SecurityFilter     SecurityFilter
       Chain 1            Chain 2
          |               |
          v               v
       Filters           Filters
```

Responsibilities of FilterChainProxy
1. Manages multiple SecurityFilterChain instances.
2. Selects the first matching security filter chain.
3. Executes the filters belonging to the selected chain.
4. Applies Spring Security's security infrastructure.
5. Integrates with security context handling and other shared infrastructure.

Important concept: First matching chain

```java
@Bean
@Order(1)
public SecurityFilterChain apiSecurity(
        HttpSecurity http) throws Exception {

    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );

    return http.build();
}
```

```java
@Bean
@Order(2)
public SecurityFilterChain webSecurity(
        HttpSecurity http) throws Exception {

    http
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        )
        .formLogin(Customizer.withDefaults());

    return http.build();
}
```

Here:
- Requests matching /api/** use the first chain.
- Other requests can use the second chain.

**Important**: **FilterChainProxy** uses the first matching **SecurityFilterChain**, not every matching chain.

If no chain matches, Spring Security's configured security chains do not process that request.
This is why a fallback chain is important when the application intends to secure all requests.

### **FilterChainProxy vs DelegatingFilterProxy**

| Parameter      | DelegatingFilterProxy                  | FilterChainProxy                       |
|----------------|----------------------------------------|----------------------------------------|
| Responsibility | Delegates to Spring bean               | Manages security filter chains         |
| Managed by     | Servlet container registration         | Spring                                 |
| Main purpose   | Bridge Servlet and Spring               | Execute Spring Security infrastructure |
| Target         | Spring-managed Filter                  | SecurityFilterChain instances          |
| Position       | Entry point from servlet filter chain  | Internal Spring Security entry point  |

**Interview point:** `FilterChainProxy` is the main component that selects and executes the appropriate Spring Security filter chain.

### SecurityFilterChain

SecurityFilterChain represents a collection of security filters that should be applied to matching HTTP requests.

It is one of the most important concepts in modern Spring Security configuration.
#### Why do we need SecurityFilterChain?
Different parts of an application may require different authentication and authorization mechanisms.

For example:
- REST APIs may use JWT authentication.
- Web applications may use form login.
- Public APIs may not require authentication.
- Admin APIs may require stricter access controls.

**SecurityFilterChain** allows us to configure these requirements independently.

Important methods

```java
public interface SecurityFilterChain {

    boolean matches(HttpServletRequest request);

    List<Filter> getFilters();
}
```

| Method         | Description                                             |
|----------------|---------------------------------------------------------|
| `matches()`    | Determines whether the chain applies to an HTTP request |
| `getFilters()` | Returns the filters configured in the chain             |

### **Creating SecurityFilterChain**

Modern Spring Security configuration uses a `SecurityFilterChain` bean.
```java

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```
#### Multiple SecurityFilterChain example
Consider an application containing both REST APIs and a browser-based application.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    @Order(1)
    public SecurityFilterChain apiSecurity(
            HttpSecurity http) throws Exception {

        http
            .securityMatcher("/api/**")
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session
                .sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS
                )
            )
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }

    @Bean
    @Order(2)
    public SecurityFilterChain webSecurity(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

This example uses HTTP Basic for the API chain to illustrate separate chain configuration; it is not a JWT implementation.
Important distinction: securityMatcher vs requestMatchers

| Method             | Purpose                                                                  |
|--------------------|--------------------------------------------------------------------------|
| `securityMatcher()` | Determines which requests belong to a particular `SecurityFilterChain`  |
| `requestMatchers()`| Defines authorization rules inside a selected security chain            |

```java
http
    .securityMatcher("/api/**")
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/public/**").permitAll()
        .anyRequest().authenticated()
    );
```
Here:
- securityMatcher("/api/**") selects the chain for API requests.
- requestMatchers("/api/public/**") allows public access to matching API endpoints.

#### **SecurityFilterChain vs FilterChainProxy**

| Parameter      | SecurityFilterChain                  | FilterChainProxy                        |
|----------------|--------------------------------------|-----------------------------------------|
| Meaning        | Defines a security filter chain      | Manages multiple security filter chains |
| Purpose        | Contains filters and request matcher | Selects the applicable chain            |
| Quantity       | Can have multiple instances          | Usually one central instance            |
| Responsibility | Defines security behavior             | Coordinates security filter execution   |

**Important interview point:** In modern Spring Security, define security using a `SecurityFilterChain` bean rather than the deprecated `WebSecurityConfigurerAdapter` approach.

### SecurityContext

SecurityContext is an interface in Spring Security that holds the authentication information of the currently authenticated user.

It acts as a container for the Authentication object.
#### Why do we need SecurityContext?
After successful authentication, the application needs to maintain information about the authenticated user so that subsequent security operations can identify the user and check permissions.

Spring Security stores this information in SecurityContext.
#### Internal structure

```json
SecurityContextHolder
        |
        v
  SecurityContext
        |
        v
  Authentication
        |
        |-- Principal
        |      |
        |      |-- Username
        |      |-- User information
        |
        |-- Credentials
        |      |
        |      |-- Password (normally erased after authentication)
        |
        |-- Authorities
               |
               |-- ROLE_USER
               |-- ROLE_ADMIN
```
#### SecurityContext interface

```java
public interface SecurityContext
        extends Serializable {

    Authentication getAuthentication();

    void setAuthentication(Authentication authentication);
}
```
| Method                | Description                                |
|-----------------------|--------------------------------------------|
| `getAuthentication()` | Returns the current Authentication object |
| `setAuthentication()` | Sets the Authentication object             |

#### Accessing SecurityContext

    Authentication authentication =
    SecurityContextHolder.getContext().getAuthentication();
    
    String username = authentication.getName();
    
    System.out.println("Logged-in user: " + username);


#### Setting SecurityContext manually

This is useful when implementing a custom authentication mechanism.

    Authentication authentication =
    new UsernamePasswordAuthenticationToken(
    userDetails,
    null,
    userDetails.getAuthorities()
    );
    
    SecurityContext context =
    SecurityContextHolder.createEmptyContext();
    
    context.setAuthentication(authentication);
    
    SecurityContextHolder.setContext(context);

This code creates an authenticated token because the constructor with authorities is used. It should only be used after the identity and credentials have actually been verified.

In normal applications, Spring Security authentication filters and providers handle this process.

Important points
- SecurityContext holds the current authentication information.
- It does not directly authenticate users.
- It contains an Authentication object.
- It is accessed through SecurityContextHolder.
- It can be persisted across requests using a SecurityContextRepository.


### SecurityContextHolder

SecurityContextHolder is a utility class in Spring Security that provides access to the current SecurityContext.

It is the primary mechanism for accessing the currently authenticated user's security information.
#### Why do we need SecurityContextHolder?
Multiple components in an application may need information about the currently authenticated user.

For example:
- Controllers need the logged-in username.
- Services need the current user's identity.
- Authorization components need the user's authorities.
- Auditing components need to know who performed an operation.

Instead of passing the authentication object manually through every method, components can access it through SecurityContextHolder.

### Authentication Interface

Authentication is an interface in Spring Security that represents the authentication request or the authenticated user's identity.

It contains information such as:
- Principal
- Credentials
- Authorities
- Authentication status
- Additional authentication details

It plays a central role in Spring Security's authentication process.

Authentication interface
```java
  public interface Authentication
  extends Principal, Serializable {

  Collection<? extends GrantedAuthority>
  getAuthorities();

  Object getCredentials();

  Object getDetails();

  Object getPrincipal();

  boolean isAuthenticated();

  void setAuthenticated(boolean isAuthenticated);
  }
```
### Authentication lifecycle
One important concept is that the Authentication object can represent two different stages.

#### Stage 1: Before authentication

When a user submits login credentials:

```java
Authentication authentication =
new UsernamePasswordAuthenticationToken(
"john",
"password123"
);
```
#### Stage 2: After successful authentication

After the credentials are verified:

```java
Authentication authentication =
new UsernamePasswordAuthenticationToken(
userDetails,
null,
userDetails.getAuthorities()
);
```
### **Common Authentication implementations**

| Implementation                         | Purpose                                 |
|-----------------------------------------|-----------------------------------------|
| `UsernamePasswordAuthenticationToken`  | Username/password authentication        |
| `AnonymousAuthenticationToken`         | Represents anonymous authentication     |
| `RememberMeAuthenticationToken`         | Represents remember-me authentication   |
| `BearerTokenAuthentication`             | Represents bearer-token authentication |
| `JwtAuthenticationToken`                | Represents JWT authentication           |

### AuthenticationManager

AuthenticationManager is an interface responsible for coordinating the authentication process in Spring Security.

It receives an authentication request and attempts to authenticate it.
#### Why do we need AuthenticationManager?
Different applications can support different authentication mechanisms:
- Username/password authentication.
- LDAP authentication.
- Database-based authentication.
- Authentication using custom providers.
- Other authentication mechanisms.
  
Instead of implementing all authentication logic inside one component, Spring Security uses AuthenticationManager to coordinate authentication providers.

```java
public interface AuthenticationManager {

    Authentication authenticate(
        Authentication authentication
    ) throws AuthenticationException;
}   
```

#### How does it work?
Suppose John submits login credentials.

    Username: john
    Password: password123

The flow:

```json
Login Request
      |
      v
Authentication Filter
      |
      v
AuthenticationManager
      |
      v
AuthenticationProvider
      |
      v
UserDetailsService
      |
      v
Database  
```
1. Authentication filter extracts the submitted credentials.
2. It creates an unauthenticated Authentication object.
3. It passes the object to AuthenticationManager.
4. AuthenticationManager delegates authentication to a suitable provider.
5. Provider verifies credentials.
6. Authenticated Authentication is returned.
7. Security context is updated.

```java
AuthenticationManager authenticationManager =
    authenticationConfiguration.getAuthenticationManager();

Authentication authentication =
    authenticationManager.authenticate(
        new UsernamePasswordAuthenticationToken(
            username,
            password
        )
    );
```

Here, `authenticationManager` delegates authentication to the configured providers.

### **Important implementations**

| Component                     | Responsibility                                               |
|-------------------------------|--------------------------------------------------------------|
| `AuthenticationManager`       | Main authentication interface                                |
| `ProviderManager`             | Common AuthenticationManager implementation                 |
| `AuthenticationProvider`      | Performs specific authentication                             |
| `AuthenticationConfiguration` | Provides access to configured authentication infrastructure |

### ProviderManager
ProviderManager is the most commonly used implementation of AuthenticationManager.

It maintains a list of AuthenticationProvider instances.    

```json
       AuthenticationManager
                |
                v
          ProviderManager
                |
       +--------+--------+
       |        |        |
       v        v        v
   Provider1 Provider2 Provider3
```
### AuthenticationProvider

AuthenticationProvider is an interface responsible for performing a specific type of authentication.

While AuthenticationManager coordinates authentication, AuthenticationProvider performs the actual authentication logic.
Why do we need AuthenticationProvider?
An application may authenticate users using different mechanisms.

For example:
- Username and password stored in MySQL.
- LDAP authentication.
- JWT authentication.
- Custom authentication logic.

Each mechanism can have its own provider.
#### AuthenticationProvider interface
```java
public interface AuthenticationProvider {

    Authentication authenticate(
        Authentication authentication
    ) throws AuthenticationException;

    boolean supports(
        Class<?> authentication
    );
}   
```
#### How DaoAuthenticationProvider works
This is particularly important for Spring Boot applications using database-based login.

![img_6.png](img_6.png)

Step-by-step:
1. User submits username and password.
2. Authentication filter creates UsernamePasswordAuthenticationToken.
3. AuthenticationManager receives the authentication request.
4. ProviderManager selects DaoAuthenticationProvider.
5. DaoAuthenticationProvider calls UserDetailsService.loadUserByUsername().
6. UserDetailsService retrieves the user from the database.
7. PasswordEncoder verifies the submitted password against the stored encoded password.
8. If valid, provider returns an authenticated Authentication object.
9. Authentication is stored in the security context.

### Custom AuthenticationProvider
You can create a custom provider when the built-in authentication mechanisms do not meet application requirements.
```java
@Component
public class CustomAuthenticationProvider
implements AuthenticationProvider {

    @Override
    public Authentication authenticate(
            Authentication authentication) {

        String username =
            authentication.getName();

        String password =
            authentication.getCredentials().toString();

        // Implement secure credential verification here.

        return null;
    }

    @Override
    public boolean supports(Class<?> authentication) {

        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}

```

This is a structural example, not a complete working provider. A real implementation must verify credentials securely, return a fully authenticated token on success, and throw an appropriate AuthenticationException on failure.

Important interview point: supports() determines whether a provider can handle a particular authentication type. It does not determine whether the user's credentials are valid.

### UserDetails

UserDetails is an interface in Spring Security that represents the user information required for authentication and authorization.

It provides information such as:
- Username
- Password
- Authorities
- Account expiration status
- Account locking status
- Credential expiration status
- Account enabled status

####  Why do we need UserDetails?

A real-world application usually has its own User entity.

For example:
```java
User
 |
 |-- id
 |-- name
 |-- email
 |-- password
 |-- mobile
 |-- role
```
However, Spring Security needs a standard representation of user information.

UserDetails provides that standard representation.
**UserDetails interface**

```java
public interface UserDetails extends Serializable {

    Collection<? extends GrantedAuthority>
        getAuthorities();

    String getPassword();

    String getUsername();

    boolean isAccountNonExpired();

    boolean isAccountNonLocked();

    boolean isCredentialsNonExpired();

    boolean isEnabled();
}
```

UserDetails implementation
Suppose our application has a User entity.
```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private String password;

    private String role;

    private boolean enabled;

    // Getters and setters
}

```

We can create a class implementing UserDetails.

```java
public class CustomUserDetails implements UserDetails {

    private User user;

    public CustomUserDetails(User user) {
        this.user = user;
    }

    @Override
    public Collection<? extends GrantedAuthority>
            getAuthorities() {

        return Collections.singletonList(
            new SimpleGrantedAuthority(user.getRole())
        );
    }

    @Override
    public String getPassword() {
        return user.getPassword();
    }

    @Override
    public String getUsername() {
        return user.getUsername();
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return user.isEnabled();
    }
}
```
}


Here, we are adapting our application-specific User entity to Spring Security's UserDetails contract.

The example assumes that the stored role already contains the appropriate authority, such as ROLE_USER.
Built-in User class
Spring Security also provides a built-in User implementation of UserDetails.

Example:
UserDetails user =
org.springframework.security.core.userdetails.User
.withUsername("john")
.password(passwordEncoder.encode("password123"))
.roles("USER")
.build();


The .roles("USER") method automatically adds the ROLE_ prefix.

### UserDetailsService

UserDetailsService is an interface used to retrieve user information by username.

It is commonly used in database-based username/password authentication.
#### Why do we need UserDetailsService?
When a user logs in, Spring Security needs to retrieve the stored user information to verify the submitted password.

UserDetailsService provides a standard mechanism for loading that information.
UserDetailsService interface
```java
public interface UserDetailsService {

    UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException;
}
```

```json
User Login
    |
    v
AuthenticationManager
    |
    v
DaoAuthenticationProvider
    |
    v
UserDetailsService
    |
    v
loadUserByUsername("john")
    |
    v
UserRepository
    |
    v
Database
    |
    v
CustomUserDetails
    |
    v
DaoAuthenticationProvider
    |
    v
PasswordEncoder
    |
    v
Authentication Result
```

Custom UserDetailsService implementation
Suppose we have a Spring Data JPA repository.
```java
@Repository
public interface UserRepository
extends JpaRepository<User, Long> {

    Optional<User> findByUsername(String username);
}

```
Implement UserDetailsService:
```java
@Service
public class CustomUserDetailsService
implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(
            UserRepository userRepository) {

        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(
            String username)
            throws UsernameNotFoundException {

        User user = userRepository
            .findByUsername(username)
            .orElseThrow(() ->
                new UsernameNotFoundException(
                    "User not found: " + username
                )
            );

        return new CustomUserDetails(user);
    }
}
```
### GrantedAuthority

GrantedAuthority is an interface that represents a permission or authority granted to an authenticated user.

Spring Security uses authorities during authorization.

Examples:

    ROLE_ADMIN
    ROLE_USER
    PRODUCT_READ
    PRODUCT_WRITE
    ORDER_DELETE


#### Why do we need GrantedAuthority?
After authentication, the application needs to determine which operations the user is allowed to perform.

For this purpose, Spring Security associates authorities with the user's Authentication object.
#### GrantedAuthority interface
```java
public interface GrantedAuthority
        extends Serializable {

    String getAuthority();
}

```

    Important       method
    Method	        Description
    getAuthority()	Returns the authority represented by this object
#### SimpleGrantedAuthority
Spring Security provides SimpleGrantedAuthority, which is a built-in implementation of GrantedAuthority.

Example:

    GrantedAuthority authority =
    new SimpleGrantedAuthority("ROLE_ADMIN");

    System.out.println(authority.getAuthority());


Output:

    ROLE_ADMIN


#### Role vs Authority
This is a particularly important interview topic.

A role is commonly represented as a special type of authority.

For example:

    ROLE_ADMIN
    ROLE_USER


A fine-grained permission can be represented directly as an authority:

    PRODUCT_READ
    PRODUCT_WRITE
    ORDER_DELETE

### **hasRole() vs hasAuthority()**

| Parameter          | `hasRole()`                 | `hasAuthority()`                       |
|--------------------|-----------------------------|----------------------------------------|
| Purpose            | Checks a role               | Checks an exact authority              |
| Prefix             | Automatically adds `ROLE_` | Does not add a prefix                  |
| Example            | `hasRole("ADMIN")`          | `hasAuthority("ROLE_ADMIN")`           |
| Expected authority | `ROLE_ADMIN`                | `ROLE_ADMIN`                           |
| Common use         | Role-based access           | Role or fine-grained permission checks |

#### Example

```java
.authorizeHttpRequests(auth -> auth
.requestMatchers("/admin/**").hasRole("ADMIN")
.requestMatchers("/products/**").hasAuthority("PRODUCT_READ")
.anyRequest().authenticated()
)

```
#### Assigning authorities through UserDetails

```java
List<GrantedAuthority> authorities =
    new ArrayList<GrantedAuthority>();

authorities.add(
    new SimpleGrantedAuthority("ROLE_ADMIN")
);

authorities.add(
    new SimpleGrantedAuthority("PRODUCT_READ")
);
```

These authorities can be returned from:
```java
@Override
public Collection<? extends GrantedAuthority>
getAuthorities() {

    return authorities;
}
```