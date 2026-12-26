# Spring Security — Complete Learning Roadmap

**Goal:** Professional Java Spring Boot preparation, job switching, practical REST API development and technical interviews.

**Recommended Stack:** Spring Boot 3+, Spring Security 6+, Java 17+.

## 1. Security Fundamentals
[fundamentals](./Fundamentals.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Application Security? | ⭐⭐⭐⭐ |
| 2 | Authentication vs Authorization | ⭐⭐⭐⭐⭐ |
| 3 | Principal, Credentials and Authorities | ⭐⭐⭐⭐⭐ |
| 4 | Session-Based Authentication | ⭐⭐⭐⭐⭐ |
| 5 | Token-Based Authentication | ⭐⭐⭐⭐⭐ |
| 6 | Stateful vs Stateless Authentication | ⭐⭐⭐⭐⭐ |
| 7 | Cookies and HTTP Sessions | ⭐⭐⭐⭐ |
| 8 | Common Security Vulnerabilities | ⭐⭐⭐⭐ |
| 9 | HTTPS and TLS Basics | ⭐⭐⭐⭐ |

## 2. Spring Security Fundamentals and Architecture
[Spring security fundamentals](./SpringSecurityFundamentals.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Spring Security? | ⭐⭐⭐⭐⭐ |
| 2 | Features of Spring Security | ⭐⭐⭐⭐ |
| 3 | Spring Security Architecture | ⭐⭐⭐⭐⭐ |
| 4 | How Spring Security Works Internally | ⭐⭐⭐⭐⭐ |
| 5 | Servlet Filter Fundamentals | ⭐⭐⭐⭐⭐ |
| 6 | DelegatingFilterProxy | ⭐⭐⭐⭐ |
| 7 | FilterChainProxy | ⭐⭐⭐⭐⭐ |
| 8 | SecurityFilterChain | ⭐⭐⭐⭐⭐ |
| 9 | SecurityContext | ⭐⭐⭐⭐⭐ |
| 10 | SecurityContextHolder | ⭐⭐⭐⭐⭐ |
| 11 | Authentication Interface | ⭐⭐⭐⭐⭐ |
| 12 | AuthenticationManager | ⭐⭐⭐⭐⭐ |
| 13 | AuthenticationProvider | ⭐⭐⭐⭐⭐ |
| 14 | UserDetails | ⭐⭐⭐⭐⭐ |
| 15 | UserDetailsService | ⭐⭐⭐⭐⭐ |
| 16 | GrantedAuthority | ⭐⭐⭐⭐⭐ |

## 3. Spring Security Configuration

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Adding Spring Security Dependency | ⭐⭐⭐⭐⭐ |
| 2 | Default Spring Security Configuration | ⭐⭐⭐⭐ |
| 3 | Understanding Default Security Behavior | ⭐⭐⭐⭐ |
| 4 | SecurityFilterChain Configuration | ⭐⭐⭐⭐⭐ |
| 5 | HttpSecurity | ⭐⭐⭐⭐⭐ |
| 6 | authorizeHttpRequests() | ⭐⭐⭐⭐⭐ |
| 7 | requestMatchers() | ⭐⭐⭐⭐⭐ |
| 8 | permitAll() | ⭐⭐⭐⭐⭐ |
| 9 | authenticated() | ⭐⭐⭐⭐⭐ |
| 10 | hasRole() | ⭐⭐⭐⭐⭐ |
| 11 | hasAuthority() | ⭐⭐⭐⭐⭐ |
| 12 | hasAnyRole() and hasAnyAuthority() | ⭐⭐⭐⭐ |
| 13 | denyAll() | ⭐⭐⭐⭐ |
| 14 | Custom Login Configuration | ⭐⭐⭐ |
| 15 | HTTP Basic Authentication | ⭐⭐⭐⭐ |
| 16 | Form-Based Authentication | ⭐⭐⭐ |
| 17 | Disabling Default Login Page | ⭐⭐⭐ |
| 18 | Multiple SecurityFilterChain Configurations | ⭐⭐⭐⭐ |
| 19 | Security Matcher and Request Matcher | ⭐⭐⭐⭐ |

## 4. Authentication

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Authentication? | ⭐⭐⭐⭐⭐ |
| 2 | Authentication Flow | ⭐⭐⭐⭐⭐ |
| 3 | UsernamePasswordAuthenticationToken | ⭐⭐⭐⭐⭐ |
| 4 | AuthenticationManager | ⭐⭐⭐⭐⭐ |
| 5 | AuthenticationProvider | ⭐⭐⭐⭐⭐ |
| 6 | DaoAuthenticationProvider | ⭐⭐⭐⭐⭐ |
| 7 | UserDetailsService Implementation | ⭐⭐⭐⭐⭐ |
| 8 | Custom UserDetails Implementation | ⭐⭐⭐⭐⭐ |
| 9 | Authentication Success and Failure | ⭐⭐⭐⭐ |
| 10 | AuthenticationEntryPoint | ⭐⭐⭐⭐⭐ |
| 11 | Custom Authentication Failure Handling | ⭐⭐⭐⭐ |

## 5. Password Security

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Why Password Encoding is Required | ⭐⭐⭐⭐⭐ |
| 2 | PasswordEncoder Interface | ⭐⭐⭐⭐⭐ |
| 3 | BCryptPasswordEncoder | ⭐⭐⭐⭐⭐ |
| 4 | DelegatingPasswordEncoder | ⭐⭐⭐⭐ |
| 5 | Password Hashing vs Encryption | ⭐⭐⭐⭐⭐ |
| 6 | Password Verification using matches() | ⭐⭐⭐⭐⭐ |
| 7 | Password Storage Best Practices | ⭐⭐⭐⭐⭐ |
| 8 | Password Upgrade and Rehashing | ⭐⭐⭐ |

## 6. Database-Based Authentication

| # | Topic | Importance |
|---:|---|:---:|
| 1 | In-Memory Authentication | ⭐⭐⭐ |
| 2 | JDBC Authentication | ⭐⭐⭐ |
| 3 | Database Authentication | ⭐⭐⭐⭐⭐ |
| 4 | Custom UserDetailsService with Spring Data JPA | ⭐⭐⭐⭐⭐ |
| 5 | Loading Users from Database | ⭐⭐⭐⭐⭐ |
| 6 | Loading Roles and Authorities from Database | ⭐⭐⭐⭐⭐ |
| 7 | User and Role Entity Relationship | ⭐⭐⭐⭐⭐ |
| 8 | Custom AuthenticationProvider | ⭐⭐⭐⭐ |
| 9 | Handling User Not Found | ⭐⭐⭐⭐ |
| 10 | Handling Disabled and Locked Accounts | ⭐⭐⭐⭐ |

## 7. Authorization and Role-Based Access Control

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Authorization? | ⭐⭐⭐⭐⭐ |
| 2 | Roles vs Authorities | ⭐⭐⭐⭐⭐ |
| 3 | hasRole() vs hasAuthority() | ⭐⭐⭐⭐⭐ |
| 4 | Role-Based Access Control (RBAC) | ⭐⭐⭐⭐⭐ |
| 5 | URL-Based Authorization | ⭐⭐⭐⭐⭐ |
| 6 | Public vs Protected Endpoints | ⭐⭐⭐⭐⭐ |
| 7 | Multiple Roles for an Endpoint | ⭐⭐⭐⭐ |
| 8 | Role Hierarchy | ⭐⭐⭐ |
| 9 | Custom Access Decision Logic | ⭐⭐⭐ |
| 10 | Resource-Based Authorization | ⭐⭐⭐⭐⭐ |

## 8. JWT Authentication

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is JWT? | ⭐⭐⭐⭐⭐ |
| 2 | Why JWT is Used | ⭐⭐⭐⭐⭐ |
| 3 | JWT Structure (Header, Payload, Signature) | ⭐⭐⭐⭐⭐ |
| 4 | JWT Claims | ⭐⭐⭐⭐⭐ |
| 5 | JWT Signature and Verification | ⭐⭐⭐⭐⭐ |
| 6 | Access Token and Refresh Token | ⭐⭐⭐⭐⭐ |
| 7 | JWT Authentication Flow | ⭐⭐⭐⭐⭐ |
| 8 | Generating JWT Tokens | ⭐⭐⭐⭐⭐ |
| 9 | Validating JWT Tokens | ⭐⭐⭐⭐⭐ |
| 10 | Extracting Username and Claims | ⭐⭐⭐⭐⭐ |
| 11 | Custom JWT Authentication Filter | ⭐⭐⭐⭐⭐ |
| 12 | OncePerRequestFilter | ⭐⭐⭐⭐⭐ |
| 13 | Adding JWT Filter to SecurityFilterChain | ⭐⭐⭐⭐⭐ |
| 14 | Stateless Session Management | ⭐⭐⭐⭐⭐ |
| 15 | JWT Expiration | ⭐⭐⭐⭐⭐ |
| 16 | Refresh Token Implementation | ⭐⭐⭐⭐⭐ |
| 17 | JWT Logout and Token Revocation | ⭐⭐⭐⭐ |
| 18 | JWT Security Best Practices | ⭐⭐⭐⭐⭐ |
| 19 | JWT Signing Algorithms (HMAC and RSA) | ⭐⭐⭐⭐ |
| 20 | JWT vs Session-Based Authentication | ⭐⭐⭐⭐⭐ |

## 9. Method-Level Security

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Method-Level Security? | ⭐⭐⭐⭐⭐ |
| 2 | Enabling Method Security with @EnableMethodSecurity | ⭐⭐⭐⭐⭐ |
| 3 | @PreAuthorize | ⭐⭐⭐⭐⭐ |
| 4 | @PostAuthorize | ⭐⭐⭐⭐ |
| 5 | @Secured | ⭐⭐⭐ |
| 6 | @RolesAllowed | ⭐⭐⭐ |
| 7 | SpEL Expressions in Security | ⭐⭐⭐⭐⭐ |
| 8 | hasRole() and hasAuthority() in Annotations | ⭐⭐⭐⭐⭐ |
| 9 | Accessing Method Parameters in Security Expressions | ⭐⭐⭐⭐ |
| 10 | Custom Permission Evaluator | ⭐⭐⭐ |
| 11 | @PreFilter and @PostFilter | ⭐⭐⭐ |

## 10. Security Filters and Exception Handling

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Servlet Filters Fundamentals | ⭐⭐⭐⭐⭐ |
| 2 | Spring Security Filter Chain | ⭐⭐⭐⭐⭐ |
| 3 | Filter Execution Order | ⭐⭐⭐⭐⭐ |
| 4 | GenericFilterBean | ⭐⭐⭐ |
| 5 | OncePerRequestFilter | ⭐⭐⭐⭐⭐ |
| 6 | Adding Custom Filters | ⭐⭐⭐⭐⭐ |
| 7 | addFilterBefore() | ⭐⭐⭐⭐⭐ |
| 8 | addFilterAfter() | ⭐⭐⭐⭐ |
| 9 | AuthenticationException | ⭐⭐⭐⭐⭐ |
| 10 | AccessDeniedException | ⭐⭐⭐⭐⭐ |
| 11 | AuthenticationEntryPoint | ⭐⭐⭐⭐⭐ |
| 12 | AccessDeniedHandler | ⭐⭐⭐⭐⭐ |
| 13 | Custom JSON Security Error Responses | ⭐⭐⭐⭐⭐ |
| 14 | Authentication vs Authorization Failure Handling | ⭐⭐⭐⭐⭐ |
| 15 | ExceptionTranslationFilter | ⭐⭐⭐⭐⭐ |

## 11. CSRF and CORS

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is CSRF? | ⭐⭐⭐⭐⭐ |
| 2 | How CSRF Attacks Work | ⭐⭐⭐⭐ |
| 3 | CSRF Protection in Spring Security | ⭐⭐⭐⭐⭐ |
| 4 | CSRF Token | ⭐⭐⭐⭐⭐ |
| 5 | Disabling CSRF for Stateless REST APIs | ⭐⭐⭐⭐⭐ |
| 6 | What is CORS? | ⭐⭐⭐⭐⭐ |
| 7 | Same-Origin Policy | ⭐⭐⭐⭐⭐ |
| 8 | Preflight Requests (OPTIONS) | ⭐⭐⭐⭐ |
| 9 | Global CORS Configuration | ⭐⭐⭐⭐⭐ |
| 10 | @CrossOrigin | ⭐⭐⭐⭐⭐ |
| 11 | CORS Configuration in SecurityFilterChain | ⭐⭐⭐⭐⭐ |
| 12 | CORS vs CSRF | ⭐⭐⭐⭐⭐ |

## 12. OAuth 2.0 and OpenID Connect

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is OAuth 2.0? | ⭐⭐⭐⭐⭐ |
| 2 | OAuth 2.0 Roles | ⭐⭐⭐⭐⭐ |
| 3 | OAuth 2.0 Grant Types | ⭐⭐⭐⭐ |
| 4 | Authorization Code Flow | ⭐⭐⭐⭐⭐ |
| 5 | Authorization Code Flow with PKCE | ⭐⭐⭐⭐⭐ |
| 6 | Client Credentials Flow | ⭐⭐⭐⭐ |
| 7 | Access Token and Refresh Token | ⭐⭐⭐⭐⭐ |
| 8 | Scopes and Permissions | ⭐⭐⭐⭐⭐ |
| 9 | OAuth 2.0 Login | ⭐⭐⭐⭐ |
| 10 | Google Login Integration | ⭐⭐⭐⭐ |
| 11 | What is OpenID Connect (OIDC)? | ⭐⭐⭐⭐ |
| 12 | OAuth 2.0 vs OpenID Connect | ⭐⭐⭐⭐ |
| 13 | OAuth 2.0 Resource Server | ⭐⭐⭐⭐⭐ |
| 14 | JWT Validation in Resource Server | ⭐⭐⭐⭐⭐ |
| 15 | OAuth 2.0 Client | ⭐⭐⭐ |
| 16 | JWT vs OAuth 2.0 | ⭐⭐⭐⭐⭐ |

## 13. Session Management

| # | Topic | Importance |
|---:|---|:---:|
| 1 | HTTP Session Management | ⭐⭐⭐⭐ |
| 2 | Session Creation Policies | ⭐⭐⭐⭐⭐ |
| 3 | SessionCreationPolicy.ALWAYS | ⭐⭐⭐ |
| 4 | SessionCreationPolicy.IF_REQUIRED | ⭐⭐⭐ |
| 5 | SessionCreationPolicy.NEVER | ⭐⭐⭐ |
| 6 | SessionCreationPolicy.STATELESS | ⭐⭐⭐⭐⭐ |
| 7 | Concurrent Session Control | ⭐⭐⭐ |
| 8 | Session Fixation Protection | ⭐⭐⭐⭐ |
| 9 | Session Timeout | ⭐⭐⭐ |
| 10 | Session-Based vs JWT-Based Security | ⭐⭐⭐⭐⭐ |

## 14. Testing Spring Security

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Spring Security Test Dependency | ⭐⭐⭐⭐⭐ |
| 2 | Testing Public Endpoints | ⭐⭐⭐⭐⭐ |
| 3 | Testing Protected Endpoints | ⭐⭐⭐⭐⭐ |
| 4 | @WithMockUser | ⭐⭐⭐⭐⭐ |
| 5 | @WithUserDetails | ⭐⭐⭐⭐ |
| 6 | @WithAnonymousUser | ⭐⭐⭐ |
| 7 | Testing Role-Based Authorization | ⭐⭐⭐⭐⭐ |
| 8 | Testing Authentication Failures | ⭐⭐⭐⭐ |
| 9 | Testing Access Denied Responses | ⭐⭐⭐⭐⭐ |
| 10 | MockMvc with Spring Security | ⭐⭐⭐⭐⭐ |
| 11 | Testing JWT Authentication | ⭐⭐⭐⭐⭐ |
| 12 | Testing CSRF Protection | ⭐⭐⭐⭐ |
| 13 | Testing Custom Security Filters | ⭐⭐⭐⭐ |

## 15. Production Security and Best Practices

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Secure REST API Design | ⭐⭐⭐⭐⭐ |
| 2 | Secure Password Storage | ⭐⭐⭐⭐⭐ |
| 3 | JWT Secret and Key Management | ⭐⭐⭐⭐⭐ |
| 4 | Access Token Expiration | ⭐⭐⭐⭐⭐ |
| 5 | Refresh Token Rotation | ⭐⭐⭐⭐ |
| 6 | Secure Cookie Configuration | ⭐⭐⭐⭐ |
| 7 | Rate Limiting | ⭐⭐⭐⭐ |
| 8 | Brute Force Protection | ⭐⭐⭐⭐ |
| 9 | Account Lockout | ⭐⭐⭐⭐ |
| 10 | HTTPS Enforcement | ⭐⭐⭐⭐⭐ |
| 11 | Security Headers | ⭐⭐⭐⭐ |
| 12 | Avoiding Sensitive Data Exposure | ⭐⭐⭐⭐⭐ |
| 13 | Dependency Vulnerability Management | ⭐⭐⭐⭐ |
| 14 | Secure Logging and Auditing | ⭐⭐⭐⭐ |
| 15 | Secrets Management | ⭐⭐⭐⭐⭐ |

## 16. Practical Projects

| # | Project | Concepts Covered | Importance |
|---:|---|---|:---:|
| 1 | Secure REST API | SecurityFilterChain, authentication, authorization | ⭐⭐⭐⭐⭐ |
| 2 | User Registration and Login | JPA, PasswordEncoder, UserDetailsService | ⭐⭐⭐⭐⭐ |
| 3 | JWT Authentication System | JWT generation, validation, filters | ⭐⭐⭐⭐⭐ |
| 4 | Role-Based Authorization | ADMIN, USER, role-based endpoints | ⭐⭐⭐⭐⭐ |
| 5 | Refresh Token System | Access tokens, refresh tokens, expiration | ⭐⭐⭐⭐⭐ |
| 6 | Google OAuth2 Login | OAuth2, OIDC, external login | ⭐⭐⭐⭐ |
| 7 | E-commerce API Security | Product, order and admin authorization | ⭐⭐⭐⭐⭐ |

## 17. Recommended Learning Priority

| Priority | Section | Focus |
|---:|---|---|
| 1 | Security Fundamentals | Authentication, authorization, sessions |
| 2 | Spring Security Architecture | Filters, SecurityContext, AuthenticationManager |
| 3 | Security Configuration | SecurityFilterChain, HttpSecurity, requestMatchers |
| 4 | Authentication | UserDetailsService, AuthenticationProvider |
| 5 | Password Security | BCryptPasswordEncoder |
| 6 | Database Authentication | JPA-based user authentication |
| 7 | Authorization | Roles, authorities, RBAC |
| 8 | JWT Authentication | Complete JWT implementation |
| 9 | Method-Level Security | @PreAuthorize, @EnableMethodSecurity |
| 10 | Security Filters and Exception Handling | Custom filters, JSON error responses |
| 11 | CORS and CSRF | Browser and API security |
| 12 | Testing | MockMvc and security testing |
| 13 | OAuth 2.0 and OIDC | External authentication and authorization |
| 14 | Session Management | Stateful and stateless sessions |
| 15 | Production Security | Token management and security best practices |

## 18. Recommended Technology Stack

| Component | Technology |
|---|---|
| Language | Java 17+ |
| Framework | Spring Boot 3+ |
| Security | Spring Security 6+ |
| Persistence | Spring Data JPA |
| Database | MySQL |
| Password Encoding | BCryptPasswordEncoder |
| Token Authentication | JWT |
| API Testing | Postman |
| Unit Testing | JUnit 5, Mockito |
| Integration Testing | Spring Boot Test, MockMvc |
| API Documentation | Springdoc OpenAPI / Swagger |
