# Spring Boot Exception Handling — Complete Notes

**Preparation Level:** Professional / Job Switch  
**Framework:** Spring Boot 2.7 (Java 8 compatible)  
**Module:** Spring Web MVC / REST API

---

# 1. Java Exceptions in REST APIs

## 1.1 What is Exception Handling?

An exception is an unexpected event that occurs during program execution and interrupts the normal flow of the application.

Exception handling is the mechanism used to detect and handle these unexpected situations so that the application can respond properly instead of terminating unexpectedly.

In a Spring Boot REST API, exceptions can occur in different layers:

| Layer | Possible Exception | Example |
|---|---|---|
| Controller | `MethodArgumentNotValidException` | Invalid request body |
| Service | `UserNotFoundException` | Requested user does not exist |
| Repository | `DataAccessException` | Database operation fails |
| Database | `DataIntegrityViolationException` | Duplicate unique value |
| JSON Processing | `HttpMessageNotReadableException` | Invalid JSON request |
| Security | `AccessDeniedException` | User does not have permission |

### Why do we need exception handling in REST APIs?

Consider a User Management API.

The client requests:

`GET /users/100`

Suppose user ID 100 does not exist in the database.

Without proper exception handling, the application might return an unstructured error response or expose internal exception information.

Instead, we want to return:

**HTTP Status: 404 Not Found**

```json
{
    "status": 404,
    "error": "Not Found",
    "message": "User not found with ID: 100",
    "path": "/users/100"
}
```

This provides the client with:

- A meaningful HTTP status code.
- A readable error message.
- The API endpoint where the error occurred.
- A predictable response structure.

The frontend can use this information to display an appropriate message.

## 1.2 Java Exception Hierarchy

Java provides a hierarchy of throwable objects.

```text
                    Throwable
                        |
              ---------------------
              |                   |
            Error              Exception
                                    |
                           -------------------
                           |                 |
                      IOException      RuntimeException
                      SQLException     NullPointerException
                                       IllegalArgumentException
```

| Type | Explanation | Examples |
|---|---|---|
| Error | Serious problems generally outside normal application recovery. | `OutOfMemoryError`, `StackOverflowError` |
| Checked Exception | Compiler requires handling or declaration. | `IOException`, `SQLException` |
| Unchecked Exception | Compiler does not require mandatory handling. | `NullPointerException`, `IllegalArgumentException` |
| Custom Exception | Developer-defined exception representing application-specific failures. | `UserNotFoundException` |

## 1.3 Checked vs Unchecked Exceptions

### Checked Exceptions

Checked exceptions are exceptions checked by the compiler.

The developer must either:

1. Handle them using `try-catch`.
2. Declare them using `throws`.

Example:

```java
public void readFile() throws IOException {

    FileReader reader = new FileReader("data.txt");

}
```

Here, `FileReader` may throw `IOException`.

The compiler requires us to handle or declare it.

### Unchecked Exceptions

Unchecked exceptions are subclasses of `RuntimeException`.

They do not require mandatory `try-catch` or `throws` declarations.

Example:

```java
public void validateAge(int age) {

    if (age < 18) {
        throw new IllegalArgumentException(
            "Age must be at least 18"
        );
    }
}
```

If the condition is true, an exception is thrown immediately.

### Comparison

| Feature | Checked Exception | Unchecked Exception |
|---|---|---|
| Parent | `Exception` excluding RuntimeException subclasses | `RuntimeException` |
| Compile-time checking | Yes | No |
| Mandatory try-catch or throws | Yes | No |
| Common examples | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |
| Common use | Recoverable external failures | Programming errors and business-rule failures |

## 1.4 How Exceptions Propagate in Spring Boot

Consider the following architecture:

```text
Client
  |
  v
DispatcherServlet
  |
  v
Controller
  |
  v
Service
  |
  v
Repository
  |
  v
Database
```

Suppose the controller calls a service method, and the service throws an exception.

```java
@Service
public class UserService {

    public User getUser(Long id) {

        throw new RuntimeException("User not found");

    }
}
```

The exception propagates back through the calling methods.

If nobody handles it, Spring MVC's exception resolution mechanism attempts to resolve it and generate an HTTP response.

Spring MVC uses components such as `HandlerExceptionResolver` to resolve exceptions raised during request processing.

**Important:** Exception handling does not mean that we should write try-catch blocks in every controller and service method. We can centralize common exception handling using `@RestControllerAdvice`.

---

# 2. Custom Exceptions

## 2.1 What are Custom Exceptions?

Custom exceptions are exceptions created by developers to represent specific application or business errors.

Java already provides exceptions such as:

- `NullPointerException`
- `IllegalArgumentException`
- `IllegalStateException`
- `RuntimeException`

However, these general exceptions do not always clearly describe what went wrong in a business application.

Consider an e-commerce application.

Possible business failures include:

- Requested product does not exist.
- Email is already registered.
- Account has insufficient balance.
- Product is out of stock.
- Order cannot be cancelled.

We can create separate exceptions for these situations.

For example:

`UserNotFoundException`

`EmailAlreadyExistsException`

`InsufficientBalanceException`

This makes the application easier to understand, debug, and maintain.

## 2.2 Creating a Custom Exception

Let's create an exception for a user who does not exist.

### Step 1: Create the exception class

```java
public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

Explanation:

- `UserNotFoundException` is our custom exception.
- It extends `RuntimeException`, making it unchecked.
- Its constructor accepts an error message.
- `super(message)` passes that message to the parent exception class.

### Step 2: Throw the exception from Service

```java
@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;

    public User getUser(Long id) {

        return userRepository.findById(id)
                .orElseThrow(() ->
                    new UserNotFoundException(
                        "User not found with ID: " + id
                    )
                );
    }
}
```

Explanation:

1. `findById(id)` searches for the user.
2. It returns an `Optional<User>`.
3. If the user exists, the User object is returned.
4. If the user does not exist, `orElseThrow()` creates and throws `UserNotFoundException`.

The exception is now propagated to the caller.

### Step 3: Throw the exception manually

We can also throw an exception directly:

```java
throw new UserNotFoundException("User does not exist");
```

The `throw` keyword is used to explicitly throw an exception object.

## 2.3 Custom Exception with Additional Information

Sometimes an error message alone is not sufficient.

For example, we may want to store the user ID associated with the exception.

```java
public class UserNotFoundException extends RuntimeException {

    private Long userId;

    public UserNotFoundException(Long userId) {

        super("User not found with ID: " + userId);

        this.userId = userId;
    }

    public Long getUserId() {
        return userId;
    }
}
```

Usage:

```java
throw new UserNotFoundException(100L);
```

Now the exception contains both:

- An error message.
- The user ID.

The exception handler can access this information through `getUserId()`.

## 2.4 Checked vs Unchecked Custom Exceptions

We can create custom exceptions using either `Exception` or `RuntimeException`.

| Type | Implementation | When to Use |
|---|---|---|
| Checked custom exception | Extends `Exception` | When callers are expected to handle or declare the failure |
| Unchecked custom exception | Extends `RuntimeException` | Business-rule failures and application errors |

Example:

```java
public class PaymentException extends Exception {

    public PaymentException(String message) {
        super(message);
    }
}
```

This is a checked custom exception.

```java
public class InsufficientBalanceException
        extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

This is an unchecked custom exception.

**Interview Point:**

Custom business exceptions commonly extend `RuntimeException` in Spring Boot applications because they do not force every method in the calling hierarchy to handle or declare them.

---

# 3. @ExceptionHandler

## 3.1 What is @ExceptionHandler?

`@ExceptionHandler` is a Spring MVC annotation used to handle specific exceptions.

It tells Spring:

"When this particular exception occurs, execute this method to generate the response."

For example, when `UserNotFoundException` occurs, we want to return HTTP 404 instead of a generic server error.

## 3.2 Local Exception Handling

Local exception handling means defining an exception handler inside the same controller where the exception may occur.

Example:

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {

        throw new UserNotFoundException(
            "User not found with ID: " + id
        );
    }

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

### How does it work?

1. Client requests `/users/100`.
2. `getUser()` executes.
3. The controller throws `UserNotFoundException`.
4. Spring finds the matching `@ExceptionHandler` method.
5. `handleUserNotFound()` executes.
6. It returns HTTP 404 with the exception message.

Response:

```http
404 Not Found
```

```text
User not found with ID: 100
```

### Important

A local exception handler is associated with its controller.

If another controller throws the same exception, this local handler does not automatically handle that exception.

## 3.3 Handling Multiple Exceptions

One `@ExceptionHandler` method can handle multiple exception classes.

Example:

```java
@ExceptionHandler({
    IllegalArgumentException.class,
    IllegalStateException.class
})
public ResponseEntity<String> handleBadRequest(
        RuntimeException ex) {

    return ResponseEntity
            .badRequest()
            .body(ex.getMessage());
}
```

Both exception types are handled by this method.

This is useful when multiple exceptions should produce the same HTTP response.

## 3.4 Important @ExceptionHandler Attributes

| Attribute | Purpose |
|---|---|
| `value` | Specifies exception classes to handle |
| `exception` | Alias for `value` |

Example:

```java
@ExceptionHandler(value = UserNotFoundException.class)
```

This is equivalent to:

```java
@ExceptionHandler(UserNotFoundException.class)
```

## 3.5 How Does Spring Select an Exception Handler?

Suppose we have two handlers:

```java
@ExceptionHandler(RuntimeException.class)
public ResponseEntity<String> handleRuntimeException(
        RuntimeException ex) {
    return ResponseEntity.internalServerError().body("Runtime error");
}

@ExceptionHandler(UserNotFoundException.class)
public ResponseEntity<String> handleUserNotFound(
        UserNotFoundException ex) {
    return ResponseEntity.notFound().build();
}
```

If `UserNotFoundException` occurs, Spring selects the more specific matching exception handler.

This is because `UserNotFoundException` is more specific than `RuntimeException`.

**Interview Point:** Spring prefers a more specific matching exception handler over a general parent exception handler.

---

# 4. @ControllerAdvice

## 4.1 What is @ControllerAdvice?

`@ControllerAdvice` is a class-level Spring annotation that provides centralized controller-related functionality across multiple controllers.

It allows us to avoid repeating common controller logic.

Its main uses are:

1. Global exception handling.
2. Global data binding using `@InitBinder`.
3. Global model attributes using `@ModelAttribute`.

For REST API development, its most common use is centralized exception handling.

## 4.2 Why Do We Need @ControllerAdvice?

Consider an application with three controllers:

```text
UserController
ProductController
OrderController
```

Suppose all three controllers can throw `ResourceNotFoundException`.

Without centralized handling, we may need to write the same exception handling method in all three controllers.

This creates code duplication.

With `@ControllerAdvice`, we write the common handler only once.

## 4.3 Example

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

Now matching exceptions thrown from multiple controllers can be handled by this class.

### How does it work?

1. A request reaches any controller.
2. An exception occurs during request processing.
3. Spring looks for a suitable local or global exception handler.
4. The matching handler method executes.
5. The response is returned to the client.

## 4.4 Restricting ControllerAdvice Scope

By default, `@ControllerAdvice` applies globally.

However, we can restrict it.

| Attribute | Purpose |
|---|---|
| `basePackages` | Applies advice to controllers in specified packages |
| `basePackageClasses` | Applies advice based on specified package marker classes |
| `assignableTypes` | Applies advice to specified controller types |
| `annotations` | Applies advice to controllers having specified annotations |

Example:

```java
@ControllerAdvice(basePackages = "com.example.user")
public class UserExceptionHandler {
}
```

This advice applies only to controllers within the specified package.

## 4.5 Other Uses of ControllerAdvice

Apart from exception handling, it can also provide common model attributes.

Example:

```java
@ControllerAdvice
public class GlobalModelAdvice {

    @ModelAttribute("applicationName")
    public String applicationName() {

        return "User Management Application";
    }
}
```

This model attribute becomes available to applicable MVC controller methods.

**Important:** `@ControllerAdvice` is not limited to REST APIs. It also supports traditional MVC applications that return views.

---

# 5. @RestControllerAdvice

## 5.1 What is @RestControllerAdvice?

`@RestControllerAdvice` is a specialized form of `@ControllerAdvice` designed for REST APIs.

It combines:

```java
@ControllerAdvice
@ResponseBody
```

`@ResponseBody` tells Spring to write the handler method's return value directly into the HTTP response body instead of interpreting it as a view name.

Therefore, `@RestControllerAdvice` is commonly used to create global JSON exception handlers.

## 5.2 Practical Example

Suppose our application contains:

- UserController
- ProductController
- OrderController

All these controllers may throw different custom exceptions.

We create one centralized handler.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneralException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong");
    }
}
```

Now we do not need to write these handlers separately inside every controller.

## 5.3 @ControllerAdvice vs @RestControllerAdvice

| Feature | @ControllerAdvice | @RestControllerAdvice |
|---|---|---|
| Purpose | Global controller advice | Global REST controller advice |
| Response body | Not automatic | Automatic |
| View resolution | Possible | Handler return values use response-body semantics |
| Exception handling | Supported | Supported |
| REST API usage | Possible with additional response-body configuration | Preferred |
| Traditional MVC usage | Common | Less common |

**Interview Point:**

For REST APIs, `@RestControllerAdvice` is generally preferred because it automatically applies response-body semantics to handler methods.

---

# 6. ResponseEntityExceptionHandler

## 6.1 What is ResponseEntityExceptionHandler?

`ResponseEntityExceptionHandler` is an abstract base class provided by Spring MVC.

It contains predefined exception-handling methods for common Spring MVC exceptions.

Instead of manually implementing handlers for every standard web exception, we can extend this class and override the required methods.

## 6.2 Why Do We Need It?

Consider these situations:

| Situation | Exception |
|---|---|
| Invalid request JSON | `HttpMessageNotReadableException` |
| Missing required request parameter | `MissingServletRequestParameterException` |
| Invalid DTO validation | `MethodArgumentNotValidException` |
| Unsupported HTTP method | `HttpRequestMethodNotSupportedException` |
| Unsupported Content-Type | `HttpMediaTypeNotSupportedException` |

Spring MVC already provides default handling for these exceptions.

But the default response may not follow our application's error response structure.

`ResponseEntityExceptionHandler` allows us to customize those responses centrally.

## 6.3 Example: Customizing Validation Errors

```java
@RestControllerAdvice
public class GlobalExceptionHandler
        extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatus status,
            WebRequest request) {

        Map<String, String> errors = new HashMap<>();

        ex.getBindingResult().getFieldErrors().forEach(error -> {

            errors.put(
                error.getField(),
                error.getDefaultMessage()
            );

        });

        return new ResponseEntity<Object>(
                errors,
                headers,
                HttpStatus.BAD_REQUEST
        );
    }
}
```

This example uses the Spring Boot 2.7 / Spring Framework 5.3 method signature.

### Explanation

- We extend `ResponseEntityExceptionHandler`.
- We override `handleMethodArgumentNotValid()`.
- Spring calls this method when the corresponding MVC validation exception is resolved through this exception-handling mechanism.
- We extract field names and validation messages.
- We return a customized HTTP 400 response.

## 6.4 Important Methods

| Method | Purpose |
|---|---|
| `handleMethodArgumentNotValid()` | Handles DTO validation failures |
| `handleHttpMessageNotReadable()` | Handles invalid or unreadable request bodies |
| `handleMissingServletRequestParameter()` | Handles missing required request parameters |
| `handleHttpRequestMethodNotSupported()` | Handles unsupported HTTP methods |
| `handleHttpMediaTypeNotSupported()` | Handles unsupported request media types |
| `handleTypeMismatch()` | Handles type conversion failures |
| `handleExceptionInternal()` | Provides a common internal response-handling method |

Exact method signatures depend on the Spring Framework version.

## 6.5 @ExceptionHandler vs ResponseEntityExceptionHandler

| Feature | @ExceptionHandler | ResponseEntityExceptionHandler |
|---|---|---|
| Type | Method-level annotation | Abstract base class |
| Usage | Annotate a method | Extend the class |
| Purpose | Handle selected exception types | Customize standard Spring MVC exception handling |
| Customization | Write your own method | Override predefined methods |
| Best suited for | Custom application exceptions | Standard framework exceptions |

**Interview Point:**

Use `@ExceptionHandler` for application-specific exceptions and `ResponseEntityExceptionHandler` when you want to customize Spring MVC's existing exception-handling behavior.

---

# 7. ProblemDetail

## 7.1 What is ProblemDetail?

`ProblemDetail` is a Spring Framework class used to represent errors in a standardized REST API response structure.

It is based on the IETF Problem Details standard.

The original standard was RFC 7807 and was subsequently updated by RFC 9457.

It is available in Spring Framework 6 and Spring Boot 3.

**Version note:** It is not available in Spring Boot 2.7, which is compatible with Java 8.

## 7.2 Why Do We Need ProblemDetail?

Suppose an application has multiple APIs.

Without a standardized structure:

API 1:

```json
{
    "message": "User not found"
}
```

API 2:

```json
{
    "error": "Invalid request",
    "code": 400
}
```

API 3:

```json
{
    "description": "Product unavailable",
    "status": 404
}
```

Different response structures make it difficult for frontend applications to process errors consistently.

`ProblemDetail` provides a standard set of properties.

## 7.3 Important Properties

| Property | Purpose | Example |
|---|---|---|
| `type` | URI identifying the problem type | `https://api.example.com/errors/user-not-found` |
| `title` | Short description of the problem | `User Not Found` |
| `status` | HTTP status code | `404` |
| `detail` | Detailed explanation | `User with ID 100 does not exist` |
| `instance` | URI identifying the specific occurrence | `/users/100` |
| Additional properties | Application-specific information | `errorCode: USER_001` |

## 7.4 Creating ProblemDetail

```java
ProblemDetail problem = ProblemDetail.forStatus(
        HttpStatus.NOT_FOUND
);

problem.setTitle("User Not Found");

problem.setDetail("User with ID 100 does not exist");

problem.setType(
        URI.create("https://api.example.com/errors/user-not-found")
);
```

Explanation:

1. `forStatus()` creates a ProblemDetail object.
2. `setTitle()` defines the short error title.
3. `setDetail()` describes the specific failure.
4. `setType()` identifies the category of problem.

## 7.5 Using ProblemDetail in Exception Handling

This example is for Spring Boot 3 and Java 17+.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ProblemDetail handleUserNotFound(
            UserNotFoundException ex) {

        ProblemDetail problem = ProblemDetail.forStatus(
                HttpStatus.NOT_FOUND
        );

        problem.setTitle("User Not Found");
        problem.setDetail(ex.getMessage());

        problem.setProperty("errorCode", "USER_001");

        return problem;
    }
}
```

Expected response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

```json
{
    "type": "about:blank",
    "title": "User Not Found",
    "status": 404,
    "detail": "User not found with ID: 100",
    "errorCode": "USER_001"
}
```

The `instance` property is not automatically guaranteed when constructing a ProblemDetail manually. Set it explicitly if your API requires it.

## 7.6 Adding Custom Properties

```java
problem.setProperty("errorCode", "USER_001");

problem.setProperty("category", "BUSINESS_ERROR");
```

These properties become additional JSON fields.

## 7.7 ProblemDetail vs ResponseEntity

| Feature | ProblemDetail | ResponseEntity |
|---|---|---|
| Purpose | Represents a standardized error body | Represents the HTTP response |
| Status | Contains status | Defines status |
| Body | Problem information | Any response body |
| Headers | Not its primary responsibility | Supports headers |
| Common usage | Standard REST error responses | Success and error responses |

**Remember:** ProblemDetail defines the error representation. ResponseEntity controls the complete HTTP response.

---

# 8. Standard Error Response Structure

## 8.1 What is a Standard Error Response?

A standard error response is a predefined structure used by an application to return errors consistently across all REST endpoints.

For example, an application may have:

- User APIs.
- Product APIs.
- Order APIs.
- Payment APIs.

All these APIs should ideally return errors using the same response format.

This makes frontend integration and error processing easier.

## 8.2 Common Error Response Fields

| Field | Purpose | Example |
|---|---|---|
| `timestamp` | Time when the error occurred | `2026-12-17T10:30:00` |
| `status` | HTTP status code | `404` |
| `error` | HTTP error name | `Not Found` |
| `message` | Description of the error | `User not found` |
| `path` | API endpoint | `/users/100` |
| `errors` | Field-level validation errors | `{"name":"Required"}` |
| `errorCode` | Application-specific error code | `USER_001` |

These are commonly used fields, not mandatory properties.

## 8.3 Creating a Standard Error DTO

Instead of creating a different response structure for each exception, we can create a reusable Java class.

```java
public class ApiError {

    private LocalDateTime timestamp;

    private int status;

    private String error;

    private String message;

    private String path;

    private Map<String, String> errors;

    public ApiError() {
    }

    public ApiError(
            LocalDateTime timestamp,
            int status,
            String error,
            String message,
            String path,
            Map<String, String> errors) {

        this.timestamp = timestamp;
        this.status = status;
        this.error = error;
        this.message = message;
        this.path = path;
        this.errors = errors;
    }

    // Getters and Setters
}
```

### Why create a separate DTO?

Without a common DTO, we may return different structures from different exception handlers.

For example:

```java
return ResponseEntity.notFound().build();
```

Another handler may return:

```java
return ResponseEntity.badRequest().body("Invalid input");
```

Another may return a Map.

This makes API error responses inconsistent.

Using a common DTO ensures that all exception handlers follow the same structure.

## 8.4 Using ApiError in Global Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ApiError> handleUserNotFound(
            UserNotFoundException ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
                LocalDateTime.now(),
                HttpStatus.NOT_FOUND.value(),
                HttpStatus.NOT_FOUND.getReasonPhrase(),
                ex.getMessage(),
                request.getRequestURI(),
                null
        );

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(error);
    }
}
```

### Explanation

- `LocalDateTime.now()` records when the error occurred.
- `HttpStatus.NOT_FOUND.value()` returns 404.
- `getReasonPhrase()` returns `Not Found`.
- `ex.getMessage()` returns the exception message.
- `request.getRequestURI()` returns the requested endpoint.
- `null` indicates that there are no field-level validation errors.

Expected response:

```json
{
    "timestamp": "2026-12-17T10:30:00",
    "status": 404,
    "error": "Not Found",
    "message": "User not found with ID: 100",
    "path": "/users/100",
    "errors": null
}
```

## 8.5 Benefits

| Benefit | Explanation |
|---|---|
| Consistency | All APIs follow the same error structure |
| Maintainability | Common response logic is reusable |
| Debugging | Error codes and messages help identify failures |
| Frontend integration | Clients can process errors consistently |
| Extensibility | Additional fields can be introduced when required |

## 8.6 Custom Error DTO vs ProblemDetail

| Feature | Custom Error DTO | ProblemDetail |
|---|---|---|
| Standard | Application-defined | IETF standard |
| Java 8 compatibility | Yes | No |
| Spring Boot 2.7 | Yes | No |
| Spring Boot 3 | Yes | Yes |
| Structure | Fully customizable | Standard properties |
| Custom fields | Add Java fields | Use `setProperty()` |

---

# 9. Validation Exception Handling

## 9.1 What is Validation Exception Handling?

Validation exception handling means capturing validation failures and returning meaningful error information to the client.

Consider a registration API.

The request DTO:

```java
public class UserDTO {

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;

    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    // Getters and Setters
}
```

Controller:

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public String createUser(
            @Valid @RequestBody UserDTO userDTO) {

        return "User created successfully";
    }
}
```

Suppose the client sends:

```json
{
    "name": "",
    "email": "invalid-email",
    "age": 15
}
```

Spring performs Bean Validation.

The validation rules fail, so the controller method is not executed.

For this type of request-body validation, Spring MVC raises `MethodArgumentNotValidException` by default when no immediately following `BindingResult` handles the errors.

## 9.2 MethodArgumentNotValidException

This exception represents validation failure for an object argument.

It is commonly generated when:

- The controller argument is annotated with `@Valid`.
- The request body is converted into a Java object.
- One or more Bean Validation constraints fail.

### Important Methods

| Method | Purpose |
|---|---|
| `getBindingResult()` | Returns validation and binding results |
| `getFieldErrors()` | Returns field-level errors |
| `getDefaultMessage()` | Returns the validation message |
| `getField()` | Returns the field name |
| `getAllErrors()` | Returns all validation errors |

## 9.3 Handling Validation Errors

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
            MethodArgumentNotValidException ex) {

        Map<String, String> errors = new HashMap<String, String>();

        ex.getBindingResult().getFieldErrors().forEach(error -> {

            errors.put(
                error.getField(),
                error.getDefaultMessage()
            );

        });

        return ResponseEntity
                .badRequest()
                .body(errors);
    }
}
```

### How does this code work?

1. Spring detects a validation failure.
2. It throws `MethodArgumentNotValidException`.
3. The global exception handler catches it.
4. `getBindingResult()` retrieves validation results.
5. `getFieldErrors()` retrieves individual field failures.
6. `getField()` returns the field name.
7. `getDefaultMessage()` returns the configured validation message.
8. The handler returns HTTP 400.

Response:

```json
{
    "name": "Name is required",
    "email": "Invalid email format",
    "age": "Age must be at least 18"
}
```

## 9.4 Handling Multiple Errors for One Field

Suppose username has two constraints:

```java
@NotBlank(message = "Username is required")
@Size(min = 3, max = 20,
      message = "Username must contain 3 to 20 characters")
private String username;
```

If username is empty, more than one constraint may fail.

A `Map<String, String>` stores only one message per field because the key must be unique.

To preserve all errors, use `Map<String, List<String>>`.

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, List<String>>> handleValidationErrors(
        MethodArgumentNotValidException ex) {

    Map<String, List<String>> errors = new HashMap<String, List<String>>();

    ex.getBindingResult().getFieldErrors().forEach(error -> {

        errors.computeIfAbsent(
                error.getField(),
                key -> new ArrayList<String>()
        ).add(error.getDefaultMessage());

    });

    return ResponseEntity
            .badRequest()
            .body(errors);
}
```

Response:

```json
{
    "username": [
        "Username is required",
        "Username must contain 3 to 20 characters"
    ]
}
```

## 9.5 Other Validation-Related Exceptions

| Exception | When It Occurs |
|---|---|
| `MethodArgumentNotValidException` | Validation failure for an object argument, commonly `@Valid @RequestBody` |
| `ConstraintViolationException` | Constraint violation during programmatic validation or method validation |
| `HandlerMethodValidationException` | Spring MVC built-in method validation failure in Spring Framework 6.1+ |

### Important Spring Version Difference

Spring Framework 6.1 introduced built-in MVC method validation.

For example:

```java
@GetMapping("/users")
public String getUser(
        @RequestParam
        @Min(value = 1, message = "ID must be positive")
        Long id) {

    return "User ID: " + id;
}
```

With Spring Framework 6.1+ built-in MVC method validation, a violation may produce `HandlerMethodValidationException`.

In Spring Boot 2.7, method validation generally uses Spring's method-validation infrastructure and commonly raises `ConstraintViolationException`.

**Interview Point:** Do not assume all validation failures produce `MethodArgumentNotValidException`. The exception depends on what is being validated and the Spring version.

---

# 10. HTTP Status Mapping for Exceptions

## 10.1 What is HTTP Status Mapping?

HTTP status mapping means selecting the correct HTTP status code based on the type of error that occurred.

REST APIs use HTTP status codes to communicate the result of a request.

For example:

- User does not exist: 404.
- Invalid request: 400.
- Duplicate email: 409.
- Unexpected server failure: 500.

Correct status mapping helps the client understand whether the problem is related to the request, authentication, permissions, business rules, or the server.

## 10.2 Common HTTP Status Codes

| Code | Status | When to Use |
|---|---|---|
| 200 | OK | Request completed successfully |
| 201 | Created | Resource successfully created |
| 204 | No Content | Successful request without response body |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Requested resource does not exist |
| 405 | Method Not Allowed | HTTP method is unsupported |
| 409 | Conflict | Request conflicts with existing resource state |
| 415 | Unsupported Media Type | Unsupported request Content-Type |
| 422 | Unprocessable Content | Request is syntactically valid but semantically invalid |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Server temporarily unavailable |
| 504 | Gateway Timeout | Upstream response timed out |

## 10.3 Mapping Custom Exceptions

Consider an application with the following exceptions:

| Custom Exception | HTTP Status | Reason |
|---|---|---|
| `UserNotFoundException` | 404 | User does not exist |
| `EmailAlreadyExistsException` | 409 | Email already exists |
| `InvalidUserDataException` | 400 | Invalid request data |
| `InsufficientBalanceException` | 422 | Business operation cannot be completed |
| `UnauthorizedException` | 401 | Authentication is required or invalid |
| `AccessDeniedException` | 403 | User does not have permission |
| Unexpected exception | 500 | Internal server error |

The mapping depends on the actual business meaning and the API contract.

## 10.4 Using @ResponseStatus

`@ResponseStatus` associates a fixed HTTP status code with an exception or controller handler.

Example:

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

Now, when Spring resolves this exception through its standard exception handling mechanism, it can return HTTP 404.

We can also provide a reason:

```java
@ResponseStatus(
    value = HttpStatus.NOT_FOUND,
    reason = "User not found"
)
public class UserNotFoundException extends RuntimeException {
}
```

However, `reason` is not a replacement for a properly structured REST error response. For REST APIs, a global exception handler generally gives better control.

## 10.5 Using ResponseEntity

`ResponseEntity` allows us to dynamically define:

- HTTP status.
- Response headers.
- Response body.

Example:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }

    @ExceptionHandler(EmailAlreadyExistsException.class)
    public ResponseEntity<String> handleDuplicateEmail(
            EmailAlreadyExistsException ex) {

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(ex.getMessage());
    }
}
```

### @ResponseStatus vs ResponseEntity

| Feature | @ResponseStatus | ResponseEntity |
|---|---|---|
| Type | Annotation | Class |
| Purpose | Defines a fixed HTTP status | Represents complete HTTP response |
| Dynamic status | Not convenient | Supported |
| Custom headers | Limited | Supported |
| Response body | Limited control when used on exceptions | Full control |
| Common usage | Simple fixed status mapping | Flexible REST API responses |

---

# 11. Complete Exception Handling Flow

Consider a User Registration REST API.

The request flow:

```text
Client
  |
  v
DispatcherServlet
  |
  v
Controller
  |
  v
@Valid checks request DTO
  |
  v
Service Layer
  |
  v
Repository Layer
  |
  v
Database
```

If an exception occurs:

```text
Exception Occurs
       |
       v
Spring MVC Exception Resolution
       |
       v
Find Matching Exception Handler
       |
       v
@RestControllerAdvice
       |
       v
@ExceptionHandler
       |
       v
Create Error Response
       |
       v
Return HTTP Status + JSON Body
```

### Important

The exception handler does not execute the failed business operation again. It only converts the exception into an appropriate HTTP response.

---

# 12. Important Comparisons for Interviews

## 12.1 @ExceptionHandler vs @ControllerAdvice vs @RestControllerAdvice

| Feature | @ExceptionHandler | @ControllerAdvice | @RestControllerAdvice |
|---|---|---|---|
| Type | Method-level annotation | Class-level annotation | Class-level annotation |
| Purpose | Handles exceptions | Centralizes controller advice | Centralizes REST controller advice |
| Global handling | Not by itself | Yes | Yes |
| Response body | Depends on configuration | Not automatic | Automatic |
| Common usage | Local or global handler method | Traditional MVC | REST APIs |

## 12.2 Custom Exception vs Built-in Exception

| Feature | Custom Exception | Built-in Exception |
|---|---|---|
| Definition | Developer-defined | Java/framework-defined |
| Purpose | Business-specific failures | General errors |
| Example | `UserNotFoundException` | `IllegalArgumentException` |
| Clarity | Expresses business meaning | General-purpose meaning |

## 12.3 ResponseEntityExceptionHandler vs @ExceptionHandler

| Feature | ResponseEntityExceptionHandler | @ExceptionHandler |
|---|---|---|
| Type | Abstract base class | Annotation |
| Usage | Extend class | Annotate method |
| Purpose | Customize standard Spring MVC exception handling | Handle selected exception types |
| Best suited for | Framework web exceptions | Custom application exceptions |

## 12.4 ProblemDetail vs Custom Error DTO

| Feature | ProblemDetail | Custom Error DTO |
|---|---|---|
| Standard | IETF standard | Application-defined |
| Java 8 | Not available in Spring 6 | Supported |
| Spring Boot 2.7 | Not available | Supported |
| Spring Boot 3 | Supported | Supported |
| Customization | Standard properties + extensions | Fully customizable |

---

# 13. Interview Questions

| # | Question | Importance |
|---|---|---|
| 1 | What is exception handling in Spring Boot? | 5/5 |
| 2 | Explain the Java exception hierarchy. | 4/5 |
| 3 | Difference between checked and unchecked exceptions? | 5/5 |
| 4 | Why do we create custom exceptions? | 5/5 |
| 5 | Why do custom exceptions commonly extend RuntimeException? | 5/5 |
| 6 | What is @ExceptionHandler? | 5/5 |
| 7 | What is @ControllerAdvice? | 4/5 |
| 8 | Difference between @ControllerAdvice and @RestControllerAdvice? | 5/5 |
| 9 | How does global exception handling work? | 5/5 |
| 10 | What is ResponseEntityExceptionHandler? | 4/5 |
| 11 | How do you handle validation errors globally? | 5/5 |
| 12 | What is ProblemDetail? | 4/5 |
| 13 | Difference between ProblemDetail and ResponseEntity? | 4/5 |
| 14 | How do you design a standard error response? | 5/5 |
| 15 | Difference between @ResponseStatus and ResponseEntity? | 5/5 |
| 16 | Difference between HTTP 401 and 403? | 5/5 |
| 17 | Difference between HTTP 400 and 404? | 4/5 |
| 18 | How do you handle unexpected exceptions? | 5/5 |
| 19 | How does Spring MVC resolve exceptions? | 4/5 |
| 20 | Difference between MethodArgumentNotValidException and ConstraintViolationException? | 4/5 |

---

# 14. Practical Implementation Checklist

Build a User Management REST API and implement these scenarios:

- [ ] Create `UserNotFoundException`.
- [ ] Create `EmailAlreadyExistsException`.
- [ ] Throw exceptions from the service layer.
- [ ] Implement `@RestControllerAdvice`.
- [ ] Handle custom exceptions using `@ExceptionHandler`.
- [ ] Create a reusable `ApiError` DTO.
- [ ] Handle `MethodArgumentNotValidException`.
- [ ] Return field-level validation messages.
- [ ] Map exceptions to appropriate HTTP status codes.
- [ ] Handle unexpected exceptions without exposing internal details.
- [ ] Understand `ResponseEntityExceptionHandler`.
- [ ] Learn ProblemDetail for Spring Boot 3+ projects.

## 15. Preparation Priority

| Priority | Topic | Expected Practical Knowledge |
|---|---|---|
| 1 | @RestControllerAdvice | Implement global exception handling |
| 2 | @ExceptionHandler | Handle custom exceptions |
| 3 | Custom Exceptions | Create business-specific exceptions |
| 4 | HTTP Status Mapping | Select appropriate status codes |
| 5 | Validation Exception Handling | Return field-level validation errors |
| 6 | Standard Error Response | Design a reusable error DTO |
| 7 | ResponseEntityExceptionHandler | Customize Spring MVC exceptions |
| 8 | @ControllerAdvice | Understand centralized MVC advice |
| 9 | ProblemDetail | Understand standardized REST error responses |
| 10 | Java Exceptions | Understand exception hierarchy and propagation |

**Final takeaway:** For Spring Boot REST API interviews, you should be able to implement centralized exception handling from scratch, explain how exceptions travel from the service layer to the controller advice, and return consistent JSON error responses with correct HTTP status codes.