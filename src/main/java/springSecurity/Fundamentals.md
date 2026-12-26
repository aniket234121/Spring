# Spring Security

## What is Application Security?

Application Security is the practice of protecting an application, its data, and its resources against unauthorized access, attacks, and security vulnerabilities.

In a Spring Boot application, security ensures that:
- Only authenticated users can access protected resources.
- Users can access only resources for which they have permission.
- Sensitive information is protected.
- APIs cannot be easily exploited by attackers.
- Communication between clients and servers is secure.
  
### Why do we need application security?

Consider an e-commerce application:

| Scenario            | Security Requirement                                                   |
|---------------------|------------------------------------------------------------------------|
| User login          | Verify username and password                                           |
| View products       | Allow public access or authenticated access, depending on requirements |
| Place order         | Only authenticated users                                               |
| View own orders     | Users can access their own orders                                      |
| Admin dashboard     | Only users with ADMIN authority                                        |
| Update product      | Only authorized administrators                                         |
| Payment information | Protect sensitive financial information                                |

Without application security, an attacker might:
- Access another user's account.
- Read confidential information.
- Modify or delete someone else's data.
- Perform unauthorized administrative operations.
- Steal authentication credentials.

### What is Spring Security?

Spring Security is a framework that provides authentication, authorization, and protection against common security attacks for Java applications.

It integrates with Spring MVC and Spring Boot.

**Major features:**

| Feature            | Description                                                              |
|--------------------|--------------------------------------------------------------------------|
| Authentication     | Verifies user identity                                                   |
| Authorization      | Determines what an authenticated user can access                        |
| Password Encoding  | Securely hashes passwords                                                |
| Session Management | Manages authenticated user sessions                                     |
| CSRF Protection    | Protects against Cross-Site Request Forgery                              |
| Security Filters   | Intercepts and processes incoming HTTP requests                          |
| Method Security    | Secures individual service methods                                       |
| OAuth2             | Supports OAuth2 authentication and authorization                        |
| JWT Integration    | Supports token-based authentication through resource-server capabilities |

### How Spring Security works internally
Spring Security primarily works through a chain of servlet filters called SecurityFilterChain.

![img.png](img.png)

### Basic request flow:
1. Client sends an HTTP request.
2. Request reaches the servlet container.
3. DelegatingFilterProxy delegates to Spring Security's FilterChainProxy.
4. FilterChainProxy selects the applicable SecurityFilterChain.
5. Security filters perform authentication and other security checks.
6. Authorization checks whether the request is permitted.
7. If permitted, the request proceeds to the DispatcherServlet and controller.
8. Otherwise, Spring Security returns an appropriate security response.

| Class                    | Responsibility                                                           |
|--------------------------|--------------------------------------------------------------------------|
| `DelegatingFilterProxy`  | Connects servlet container filter processing with Spring-managed filters |
| `FilterChainProxy`       | Entry point into Spring Security's filter chains                         |
| `SecurityFilterChain`    | Defines security filters applicable to requests                          |
| `Authentication`        | Represents authenticated identity and authentication details             |
| `SecurityContext`        | Holds the current authentication information                             |
| `AuthenticationManager`  | Coordinates authentication                                               |
| `AuthenticationProvider` | Performs a specific authentication mechanism                             |
| `UserDetailsService`     | Loads user information                                                   |
| `PasswordEncoder`        | Encodes and verifies passwords                                           |

## Authentication vs Authorization

These are two fundamental concepts in application security.
### Authentication
Authentication is the process of verifying the identity of a user.

It answers:

Who are you?

Example:

A user enters:
Username: john
Password: password123


The application verifies the credentials against the stored user information.

If the credentials are valid, authentication succeeds.
Authorization
Authorization is the process of determining whether an authenticated user has permission to perform a particular operation or access a particular resource.

It answers:

What are you allowed to do?

Example:

Suppose an application has two roles:

- USER
- ADMIN


      Operation     	        USER	ADMIN
      View products 	        Yes	Yes
      View own orders	        Yes	Yes
      Create products	        No	Yes
      Delete products	        No	Yes
      Access admin dashboard	No	Yes

### **Authentication vs Authorization**

| Parameter       | Authentication                        | Authorization                                  |
|-----------------|---------------------------------------|------------------------------------------------|
| Meaning         | Verifies identity                     | Checks permissions                             |
| Question        | Who are you?                          | What can you access?                           |
| When            | Before authorization                  | After authentication                           |
| Input           | Credentials, token, certificate, etc. | Roles, authorities, permissions                |
| Result          | Authenticated identity                | Access granted or denied                       |
| Example         | Login using username/password         | Only ADMIN can delete products                 |
| Spring Security | AuthenticationManager                 | AuthorizationManager and authorization filters |

## Principal, Credentials and Authorities

These three concepts are important when understanding Spring Security's authentication architecture.

Spring Security represents authentication information using the Authentication interface.
```
public interface Authentication {

    Collection<? extends GrantedAuthority> getAuthorities();

    Object getCredentials();

    Object getDetails();

    Object getPrincipal();

    boolean isAuthenticated();
}
```


### 1. Principal
   A Principal represents the identity of the user attempting to access the application.

Example:

    Username: john
    User ID: 101
    Email: john@gmail.com


In Spring Security, the principal is commonly represented by a UserDetails object or another application-specific user object.
### 2. Credentials
   Credentials are the information used to prove the user's identity.

Examples:
- Password
- OTP
- Authentication secret


During username/password authentication, the credentials usually contain the submitted password.

**Important:**

After successful authentication, Spring Security authentication providers commonly erase sensitive credentials from the resulting authentication object to reduce exposure.

### 3. Authorities
   Authorities represent permissions granted to an authenticated user.

Example:

    ROLE_ADMIN
    ROLE_USER
    PRODUCT_READ
    PRODUCT_WRITE


Spring Security represents authorities using the **GrantedAuthority interface**.
```java
public interface GrantedAuthority {

    String getAuthority();
}

```
### **Principal vs Credentials vs Authorities**

| Parameter   | Principal        | Credentials          | Authorities                    |
|-------------|------------------|----------------------|--------------------------------|
| Meaning     | User identity    | Proof of identity    | User permissions               |
| Represents  | Who the user is  | What proves identity | What user can do               |
| Example     | john             | Password             | ROLE_ADMIN                     |
| Spring type | Object           | Object               | Collection of GrantedAuthority |
| Used for    | Identifying user | Authentication       | Authorization                  |


### Understanding Authentication object
Suppose John logs in successfully.

    Authentication
    |
    |-- Principal
    |      |
    |      |-- Username: john
    |
    |-- Credentials
    |      |
    |      |-- Password: Usually erased after authentication
    |
    |-- Authorities
    |
    |-- ROLE_USER
    |-- PRODUCT_READ


SecurityContext
Spring Security stores the current authentication information inside a SecurityContext.

The relationship is:

    SecurityContextHolder
    |
    v
    SecurityContext
    |
    v
    Authentication
    |
    |-- Principal
    |-- Credentials
    |-- Authorities


Accessing the currently authenticated user:
```java
Authentication authentication =
SecurityContextHolder.getContext().getAuthentication();

String username = authentication.getName();

Collection<? extends GrantedAuthority> authorities =
authentication.getAuthorities();
```


| Class / Interface       | Responsibility                                 |
|-------------------------|------------------------------------------------|
| `Authentication`        | Represents authentication information          |
| `Principal`             | Represents user identity                       |
| `UserDetails`           | Provides Spring Security user information      |
| `GrantedAuthority`      | Represents an authority or permission          |
| `SecurityContext`       | Holds the current Authentication               |
| `SecurityContextHolder` | Provides access to the current SecurityContext |


## Session-Based Authentication

Session-based authentication is an authentication mechanism in which the server maintains the authenticated user's session.

It is commonly used in traditional web applications.
How session-based authentication works

![img_1.png](img_1.png)

Step-by-step flow:
1. User sends login credentials to the server.
2. Server validates the username and password.
3. If credentials are valid, the server creates an HTTP session.
4. Server stores authentication information in the session's security context.
5. Server sends a session identifier to the client, usually through a cookie.
6. Browser automatically sends that cookie with subsequent requests.
7. Server uses the session identifier to retrieve the session.
8. Spring Security identifies the authenticated user and performs authorization.

Example

**Login request:**

    POST /login
    Content-Type: application/x-www-form-urlencoded
    
    username=john&password=password123


**Server response:**

    HTTP/1.1 200 OK
    Set-Cookie: JSESSIONID=ABC123; HttpOnly; Secure


**Subsequent request:**

    GET /user/profile
    Cookie: JSESSIONID=ABC123

The server identifies John using the session identifier.

| Component                              | Responsibility                         |
|----------------------------------------|----------------------------------------|
| `HttpSession`                          | Maintains the HTTP session             |
| `JSESSIONID`                           | Common session identifier cookie       |
| `SecurityContext`                      | Holds authentication information       |
| `SecurityContextRepository`             | Loads and saves the SecurityContext    |
| `HttpSessionSecurityContextRepository` | Stores SecurityContext in HTTP session |
| `SessionManagementConfigurer`          | Configures session management          |


```java
@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    http
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        )
        .formLogin(Customizer.withDefaults())
        .sessionManagement(session -> session
            .maximumSessions(1)
        );

    return http.build();
}
```
### Token-Based Authentication

Token-based authentication is an authentication mechanism in which the client sends an authentication token with each request.

The server validates the token to identify the user.

JWT (JSON Web Token) is a commonly used token format.
How token-based authentication works

![img_2.png](img_2.png)

Step-by-step flow:
1. Client sends username and password to the authentication server.
2. Server validates credentials.
3. Server generates an access token.
4. Server sends the token to the client.
5. Client stores the token securely.
6. Client sends the token with subsequent requests.
7. Server validates the token.
8. If valid, server identifies the user and checks their permissions.
9. Server processes the request if authorization succeeds.

Example

Login request:
    
    POST /auth/login
    Content-Type: application/json
    
    {
    "username": "john",
    "password": "password123"
    }


Login response:

    {
    "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
    "tokenType": "Bearer"
    }

    
Subsequent request:

    GET /user/profile
    Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

### What is JWT?
JWT stands for JSON Web Token.

It is a compact, URL-safe format for representing claims between two parties.

A JWT consists of three parts:

    Header.Payload.Signature


Example:

    xxxxx.yyyyy.zzzzz

| Component | Description                                            |
|-----------|--------------------------------------------------------|
| Header    | Contains token type and signing algorithm              |
| Payload   | Contains claims such as subject, expiration, and roles |
| Signature | Used to verify token integrity and authenticity        |

Example decoded payload

    {
    "sub": "john",
    "role": "USER",
    "iat": 1766650000,
    "exp": 1766653600
    }

### How does the server validate a JWT?

The server generally performs the following checks:
1. Extracts the token from the Authorization header.
2. Verifies the token's signature.
3. Checks token expiration.
4. Validates issuer and audience where applicable.
5. Extracts relevant claims.
6. Creates an authenticated security context.
7. Applies authorization rules.

### JWT integration with Spring Security
For a Spring Boot REST API acting as a JWT resource server, Spring Security provides built-in JWT support.

Example configuration:
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session
                .sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS
                )
            )
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(Customizer.withDefaults())
            );

        return http.build();
    }
}

```

This configuration assumes that JWT decoder configuration is available, such as an issuer URI or a configured JwtDecoder bean.

Important distinction:

Spring Security does not automatically generate JWT tokens just because you configure oauth2ResourceServer().jwt().
- JWT generation: Usually handled by your authentication service or an authorization server.
- JWT validation: Handled by Spring Security's resource server support.

### Stateful vs Stateless Authentication

This is an important concept for designing REST APIs and microservices.
Stateful Authentication
In stateful authentication, the server maintains authentication state between requests.

Example: Session-based authentication.

The server stores session information and associates it with the client through a session identifier.
Stateless Authentication
In stateless authentication, the server does not maintain per-client authentication session state between requests.

Instead, the client sends authentication information with each request.

**Example:**

JWT-based authentication.

The server validates the token independently for each request.

### **Stateful vs Stateless**

| Parameter            | Stateful                                      | Stateless                                      |
|----------------------|-----------------------------------------------|------------------------------------------------|
| Server-side session  | Maintained                                    | Not required                                   |
| Authentication state | Stored on server                              | Carried in token or request credentials        |
| Common mechanism     | Session ID                                    | JWT / Bearer token                             |
| Request              | Session cookie                                | Authorization header                          |
| Server storage       | Session information                           | No per-client session required                |
| Scalability          | Requires session management across instances  | Easier to scale horizontally                  |
| Logout               | Can invalidate server-side session            | Token revocation requires additional strategy |
| Expiration           | Session timeout                               | Token expiration                              |
| Common use case      | Traditional web applications                  | REST APIs and microservices                   |

Spring Security configuration
**Stateful configuration:**

```java
http
.sessionManagement(session -> session
.sessionCreationPolicy(
SessionCreationPolicy.IF_REQUIRED
)
);
```


**Stateless configuration:**
```java
http
.sessionManagement(session -> session
.sessionCreationPolicy(
SessionCreationPolicy.STATELESS
)
);
```
### **SessionCreationPolicy**

| Policy        | Meaning                                                           |
|---------------|-------------------------------------------------------------------|
| `ALWAYS`      | Always create an HTTP session                                     |
| `IF_REQUIRED` | Create a session only when required                               |
| `NEVER`       | Do not create a session, but use an existing one                  |
| `STATELESS`   | Never create or use an HTTP session to obtain the SecurityContext |

## Cookies and HTTP Sessions

### What is a Cookie?
A cookie is a small piece of data stored by the browser and sent to the server with matching HTTP requests.

Cookies are commonly used for:
- Session identification.
- Remember-me functionality.
- User preferences.
- Authentication tokens (where appropriate).

Example:

      Set-Cookie: JSESSIONID=ABC123; HttpOnly; Secure; SameSite=Lax

### **Important cookie attributes**

| Attribute  | Purpose                                       |
|------------|-----------------------------------------------|
| `HttpOnly` | Prevents JavaScript from accessing the cookie |
| `Secure`   | Sends the cookie only over HTTPS              |
| `SameSite` | Controls cross-site cookie sending            |
| `Max-Age`  | Defines cookie lifetime in seconds            |
| `Expires`  | Defines cookie expiration date                |
| `Domain`   | Specifies applicable domain                   |
| `Path`     | Specifies applicable URL path                 |

### What is an HTTP Session?
An HTTP session is a server-side mechanism used to maintain information across multiple HTTP requests.

HTTP is inherently stateless, meaning each request is independent.

Sessions help maintain user state between requests.

Example:

```java
HttpSession session = request.getSession();

session.setAttribute("username", "john");

String username =
(String) session.getAttribute("username");
```
### **Cookie vs HTTP Session**

| Parameter      | Cookie                           | HTTP Session                     |
|----------------|----------------------------------|----------------------------------|
| Storage        | Client/browser                   | Server                           |
| Data           | Stored directly in browser       | Stored on server                 |
| Size           | Limited                          | Depends on server resources      |
| Security       | Client can inspect cookie values | Session data remains server-side |
| Lifetime       | Based on cookie expiration       | Based on session configuration   |
| Common use     | Session ID, preferences           | User session data                |
| Identification | Cookie name/value                | Session identifier               |

### How are cookies and sessions related?
In a typical session-based application:

    Browser
        |
        | JSESSIONID=ABC123
        |
        v
    Spring Boot Application
    |
    |-- Finds session ABC123
    |
    |-- Retrieves SecurityContext
    |
    |-- Identifies authenticated user


The cookie usually stores only the session identifier, not the complete session data.

## Common Security Vulnerabilities
Importance: 4/5nderstanding common security vulnerabilities is important for backend developers because APIs frequently process sensitive user data.
### 1. SQL Injection
   SQL Injection occurs when an attacker manipulates SQL queries by injecting malicious input.

Vulnerable example:

    String sql =
    "SELECT * FROM users WHERE username = '"
    + username + "'";


An attacker may supply specially crafted input to alter the query.

Prevention:

Use parameterized queries.

    String sql =
    "SELECT * FROM users WHERE username = ?";
    
    PreparedStatement ps =
    connection.prepareStatement(sql);
    
    ps.setString(1, username);


Spring Data JPA and JdbcTemplate also support parameterized queries.
### 2. Cross-Site Scripting (XSS)
   XSS occurs when an attacker injects malicious scripts into content that is executed in another user's browser.

Example:

An application displays user-generated comments without proper output encoding.

Prevention:
- Encode untrusted output according to its context.
- Sanitize HTML when rich HTML is allowed.
- Use Content Security Policy (CSP).
- Avoid unsafe DOM manipulation.
### 3. Cross-Site Request Forgery (CSRF)
   CSRF occurs when an attacker tricks an authenticated user's browser into sending an unwanted request to an application.

Example:

A user is logged into a banking website.

An attacker tricks the user into visiting a malicious page that submits a transfer request to the banking website.

Because the browser automatically sends the session cookie, the request may be authenticated.

Prevention:
- Use CSRF tokens.
- Configure appropriate SameSite cookie attributes.
- Validate request origins where appropriate.
- Avoid relying solely on cookies for unsafe cross-origin requests.
  Spring Security enables CSRF protection by default for typical browser-based configurations.

Important: Do not blindly disable CSRF in every REST API. Evaluate how credentials are transported. APIs authenticated using automatically attached cookies may still require CSRF protection.
### 4. Broken Authentication
   Occurs when authentication mechanisms are implemented incorrectly.

Examples:
- Weak passwords.
- No rate limiting on login attempts.
- Poor session management.
- Insecure password storage.
- Predictable authentication tokens.
  Prevention:
- Use strong password hashing.
- Implement login rate limiting.
- Use secure session management.
- Implement MFA where appropriate.
- Use secure token expiration and rotation.
### 5. Broken Access Control
   Occurs when users can access resources or perform operations they are not authorized to access.

Example:

    GET /users/101/orders


An attacker changes the ID:

    GET /users/102/orders


If the application does not verify ownership, the attacker may access another user's orders.

This is commonly known as IDOR (Insecure Direct Object Reference), now generally discussed under Broken Access Control.

Prevention:
- Check resource ownership.
- Apply authorization at service level.
- Use role-based or permission-based access control.
- Never rely only on frontend restrictions.
- 
### 6. Sensitive Data Exposure

Occurs when confidential information is not properly protected.

Examples:
- Storing passwords as plain text.
- Exposing API keys.
- Sending sensitive information over HTTP.
- Returning internal details in error responses.
  Prevention:
- Use HTTPS.
- Store passwords using BCrypt, Argon2, or another suitable password hashing algorithm.
- Avoid exposing secrets in API responses.
- Secure environment variables and secret management.
- 
### 7. Security Misconfiguration
   Occurs when security settings are configured incorrectly.

Examples:
- Publicly exposing admin endpoints.
- Disabling CSRF without evaluating the risk.
- Leaving debug endpoints publicly accessible.
- Using default credentials.
- Permitting all requests unintentionally.
  Prevention:
- Follow secure defaults.
- Review Spring Security configuration.
- Restrict management endpoints.
- Keep dependencies updated

## HTTPS and TLS Basics

### What is HTTP?
HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and servers.

Example:

    GET /products HTTP/1.1
    Host: example.com


HTTP does not provide transport encryption by itself.

Therefore, data transmitted over plain HTTP can potentially be intercepted or modified by an attacker on the communication path.
### What is HTTPS?
HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected using TLS (Transport Layer Security).

Example:

    HTTP  -> Unencrypted HTTP communication
    HTTPS -> HTTP over TLS


### What is TLS?
 
TLS is a cryptographic protocol that provides secure communication between two endpoints.

It provides three major security properties:

| Property        | Meaning                                                      |
|-----------------|--------------------------------------------------------------|
| Confidentiality | Prevents unauthorized parties from reading transmitted data |
| Integrity       | Detects unauthorized modification of transmitted data       |
| Authentication  | Verifies the server's identity using certificates            |

![img_3.png](img_3.png)

Simplified TLS handshake:
1. Client initiates a TLS connection.
2. Client and server negotiate TLS parameters.
3. Server sends its digital certificate.
4. Client validates the certificate and server identity.
5. Client and server establish shared session keys using the negotiated key exchange.
6. Encrypted communication begins.

Modern TLS commonly uses asymmetric cryptography during key establishment and symmetric cryptography for application data encryption.
