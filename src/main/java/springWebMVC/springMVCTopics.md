# Spring Web MVC / REST — Complete Learning Roadmap

## 1. Web and HTTP Fundamentals

[fundamentals](./webFundamentals.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Client-Server Architecture | ⭐⭐⭐⭐ |
| 2 | HTTP Request and Response | ⭐⭐⭐⭐⭐ |
| 3 | HTTP Methods (GET, POST, PUT, PATCH, DELETE) | ⭐⭐⭐⭐⭐ |
| 4 | HTTP Status Codes | ⭐⭐⭐⭐⭐ |
| 5 | HTTP Headers | ⭐⭐⭐⭐⭐ |
| 6 | Request Body and Response Body | ⭐⭐⭐⭐⭐ |
| 7 | Query Parameters and Path Parameters | ⭐⭐⭐⭐⭐ |
| 8 | JSON and XML | ⭐⭐⭐⭐ |
| 9 | REST Architecture and REST Constraints | ⭐⭐⭐⭐⭐ |
| 10 | Idempotency and Safe HTTP Methods | ⭐⭐⭐⭐⭐ |

## 2. Spring Web MVC Fundamentals
[Web MVC](./springMVC.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | What is Spring Web MVC? | ⭐⭐⭐⭐⭐ |
| 2 | Spring MVC Architecture | ⭐⭐⭐⭐⭐ |
| 3 | MVC Design Pattern | ⭐⭐⭐⭐ |
| 4 | DispatcherServlet | ⭐⭐⭐⭐⭐ |
| 5 | Front Controller Pattern | ⭐⭐⭐⭐ |
| 6 | HandlerMapping | ⭐⭐⭐⭐⭐ |
| 7 | HandlerAdapter | ⭐⭐⭐⭐ |
| 8 | ViewResolver | ⭐⭐ |
| 9 | Spring MVC Request Lifecycle | ⭐⭐⭐⭐⭐ |
| 10 | Spring Boot Web Auto-configuration | ⭐⭐⭐⭐⭐ |
| 11 | spring-boot-starter-web | ⭐⭐⭐⭐⭐ |

## 3. Controllers and Request Mapping
[Controller & Request mapping ](./ControllerAndRequestMapping.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | @Controller | ⭐⭐⭐⭐ |
| 2 | @RestController | ⭐⭐⭐⭐⭐ |
| 3 | @ResponseBody | ⭐⭐⭐⭐⭐ |
| 4 | @RequestMapping | ⭐⭐⭐⭐⭐ |
| 5 | @GetMapping | ⭐⭐⭐⭐⭐ |
| 6 | @PostMapping | ⭐⭐⭐⭐⭐ |
| 7 | @PutMapping | ⭐⭐⭐⭐⭐ |
| 8 | @PatchMapping | ⭐⭐⭐⭐⭐ |
| 9 | @DeleteMapping | ⭐⭐⭐⭐⭐ |
| 10 | @PathVariable | ⭐⭐⭐⭐⭐ |
| 11 | @RequestParam | ⭐⭐⭐⭐⭐ |
| 12 | @RequestBody | ⭐⭐⭐⭐⭐ |
| 13 | @RequestHeader | ⭐⭐⭐⭐ |
| 14 | @CookieValue | ⭐⭐⭐ |
| 15 | @RequestAttribute | ⭐⭐ |
| 16 | ResponseEntity | ⭐⭐⭐⭐⭐ |
| 17 | @ResponseStatus | ⭐⭐⭐⭐ |

## 4. Request and Response Data Handling

[Request & Response Data Handling](./RequestAndResponseDataHandling.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | DTO Fundamentals | ⭐⭐⭐⭐⭐ |
| 2 | Request DTO and Response DTO | ⭐⭐⭐⭐⭐ |
| 3 | Entity vs DTO | ⭐⭐⭐⭐⭐ |
| 4 | Entity-to-DTO Mapping | ⭐⭐⭐⭐⭐ |
| 5 | Manual Mapping | ⭐⭐⭐⭐⭐ |
| 6 | MapStruct | ⭐⭐⭐⭐ |
| 7 | Jackson Library | ⭐⭐⭐⭐⭐ |
| 8 | Serialization and Deserialization | ⭐⭐⭐⭐⭐ |
| 9 | @JsonProperty | ⭐⭐⭐⭐ |
| 10 | @JsonIgnore | ⭐⭐⭐⭐ |
| 11 | @JsonInclude | ⭐⭐⭐ |
| 12 | @JsonFormat | ⭐⭐⭐⭐ |
| 13 | Nested JSON Objects | ⭐⭐⭐⭐ |
| 14 | Collection Responses | ⭐⭐⭐⭐ |
| 15 | Date and Time Serialization | ⭐⭐⭐⭐ |

## 5. Validation
[Validation](./Validation.md)

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Jakarta Bean Validation | ⭐⭐⭐⭐⭐ |
| 2 | @Valid | ⭐⭐⭐⭐⭐ |
| 3 | @Validated | ⭐⭐⭐⭐⭐ |
| 4 | @NotNull | ⭐⭐⭐⭐⭐ |
| 5 | @NotBlank | ⭐⭐⭐⭐⭐ |
| 6 | @NotEmpty | ⭐⭐⭐⭐ |
| 7 | @Size | ⭐⭐⭐⭐⭐ |
| 8 | @Min and @Max | ⭐⭐⭐⭐ |
| 9 | @Email | ⭐⭐⭐⭐ |
| 10 | Custom Validation Annotations | ⭐⭐⭐⭐ |
| 11 | Validation Groups | ⭐⭐⭐ |
| 12 | BindingResult | ⭐⭐⭐ |
| 13 | Handling Validation Errors | ⭐⭐⭐⭐⭐ |

## 6. Exception Handling
[Exception handling](./ExceptionHandling.md)


| # | Topic | Importance |
|---:|---|:---:|
| 1 | Java Exceptions in REST APIs | ⭐⭐⭐⭐⭐ |
| 2 | Custom Exceptions | ⭐⭐⭐⭐⭐ |
| 3 | @ExceptionHandler | ⭐⭐⭐⭐⭐ |
| 4 | @ControllerAdvice | ⭐⭐⭐⭐ |
| 5 | @RestControllerAdvice | ⭐⭐⭐⭐⭐ |
| 6 | ResponseEntityExceptionHandler | ⭐⭐⭐⭐ |
| 7 | ProblemDetail | ⭐⭐⭐⭐ |
| 8 | Standard Error Response Structure | ⭐⭐⭐⭐⭐ |
| 9 | Validation Exception Handling | ⭐⭐⭐⭐⭐ |
| 10 | HTTP Status Mapping for Exceptions | ⭐⭐⭐⭐⭐ |

## 7. Pagination, Sorting and Filtering

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Pageable | ⭐⭐⭐⭐⭐ |
| 2 | PageRequest | ⭐⭐⭐⭐ |
| 3 | Page<T> | ⭐⭐⭐⭐⭐ |
| 4 | Slice<T> | ⭐⭐⭐⭐ |
| 5 | Sort | ⭐⭐⭐⭐⭐ |
| 6 | Dynamic Sorting | ⭐⭐⭐⭐ |
| 7 | Pagination through Request Parameters | ⭐⭐⭐⭐⭐ |
| 8 | Filtering through Query Parameters | ⭐⭐⭐⭐⭐ |
| 9 | JpaSpecificationExecutor | ⭐⭐⭐⭐ |
| 10 | Dynamic Search APIs | ⭐⭐⭐⭐⭐ |
| 11 | Combining Pagination, Sorting and Filtering | ⭐⭐⭐⭐⭐ |

## 8. Spring MVC Advanced Features

| # | Topic | Importance |
|---:|---|:---:|
| 1 | Servlet Filters | ⭐⭐⭐⭐⭐ |
| 2 | Filter Interface | ⭐⭐⭐⭐ |
| 3 | OncePerRequestFilter | ⭐⭐⭐⭐⭐ |
| 4 | HandlerInterceptor | ⭐⭐⭐⭐⭐ |
| 5 | preHandle() | ⭐⭐⭐⭐ |
| 6 | postHandle() | ⭐⭐⭐ |
| 7 | afterCompletion() | ⭐⭐⭐⭐ |
| 8 | Filter vs Interceptor | ⭐⭐⭐⭐⭐ |
| 9 | CORS Configuration | ⭐⭐⭐⭐⭐ |
| 10 | WebMvcConfigurer | ⭐⭐⭐⭐ |
| 11 | HTTP Message Converters | ⭐⭐⭐⭐⭐ |
| 12 | MappingJackson2HttpMessageConverter | ⭐⭐⭐ |
| 13 | Content Negotiation | ⭐⭐⭐ |
| 14 | File Upload using MultipartFile | ⭐⭐⭐⭐ |
| 15 | File Download | ⭐⭐⭐ |
| 16 | Resource Handling | ⭐⭐⭐ |
| 17 | Asynchronous Request Processing | ⭐⭐⭐ |
| 18 | Callable and DeferredResult | ⭐⭐ |

## 9. REST API Testing

| # | Topic | Importance |
|---:|---|:---:|
| 1 | JUnit 5 Integration | ⭐⭐⭐⭐⭐ |
| 2 | Mockito | ⭐⭐⭐⭐⭐ |
| 3 | MockMvc | ⭐⭐⭐⭐⭐ |
| 4 | @WebMvcTest | ⭐⭐⭐⭐⭐ |
| 5 | @SpringBootTest | ⭐⭐⭐⭐⭐ |
| 6 | @AutoConfigureMockMvc | ⭐⭐⭐⭐ |
| 7 | Controller Unit Testing | ⭐⭐⭐⭐⭐ |
| 8 | Integration Testing | ⭐⭐⭐⭐⭐ |
| 9 | Testing Validation and Exceptions | ⭐⭐⭐⭐⭐ |
| 10 | JSON Response Assertions | ⭐⭐⭐⭐ |

## 10. REST API Documentation and Design

| # | Topic | Importance |
|---:|---|:---:|
| 1 | OpenAPI | ⭐⭐⭐⭐⭐ |
| 2 | Swagger UI | ⭐⭐⭐⭐⭐ |
| 3 | API Documentation | ⭐⭐⭐⭐⭐ |
| 4 | REST Endpoint Naming Conventions | ⭐⭐⭐⭐⭐ |
| 5 | API Versioning | ⭐⭐⭐⭐ |
| 6 | Backward Compatibility | ⭐⭐⭐⭐⭐ |
| 7 | HTTP Caching Basics | ⭐⭐⭐⭐ |
| 8 | ETag and Cache-Control | ⭐⭐⭐ |
| 9 | Idempotency Keys | ⭐⭐⭐⭐ |
| 10 | API Design Best Practices | ⭐⭐⭐⭐⭐ |

## Importance Legend

| Rating | Priority | Study Approach |
|:---:|---|---|
| ⭐⭐⭐⭐⭐ | Must master | Learn deeply, implement and prepare interview questions |
| ⭐⭐⭐⭐ | Very important | Understand internals and implement practically |
| ⭐⭐⭐ | Useful | Understand concepts and basic implementation |
| ⭐⭐ | Basic awareness | Know the purpose and when it is used |

## Recommended Focus for Senior Java Preparation

- HTTP semantics and REST principles
- DispatcherServlet and Spring MVC internals
- DTO design and Jackson
- Validation and exception handling
- Filters vs Interceptors
- Pagination, sorting and dynamic filtering
- REST API testing
- API design and backward compatibility