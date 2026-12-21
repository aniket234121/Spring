# Validation in Spring Web MVC

## Jakarta Bean Validation 
### What is Jakarta Bean Validation?
Jakarta Bean Validation is a Java specification that provides a standard way to validate object data using annotations.

It allows us to define validation rules directly on DTO fields instead of writing manual validation logic.

For example, consider a registration API where:
- Name must not be blank.
- Email must have a valid email format.
- Age must be at least 18.
- Password must contain at least 8 characters.
  Without Bean Validation, we would write manual if-else conditions.

With Bean Validation, we can use annotations such as @NotBlank, @Email, and @Size.

Important:
- Jakarta Bean Validation is a specification, not an implementation.
- Hibernate Validator is its commonly used implementation.
- Spring Boot integrates validation with Spring MVC.

**Dependency**
For Spring Boot 3.x, add:
```xml
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```


Spring Boot 3 uses jakarta.validation packages instead of the older javax.validation packages.

For example:

    import jakarta.validation.Valid;
    import jakarta.validation.constraints.NotBlank;
    import jakarta.validation.constraints.Email;


## 1. @Valid ⭐⭐⭐⭐⭐
### What is @Valid?
@Valid is used to trigger validation on an object based on the validation annotations defined on its fields.

It is commonly used in Spring MVC controllers to validate incoming request bodies.

Example:
```java
public class UserDTO {

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Invalid email format")
    @NotBlank(message = "Email is required")
    private String email;

    @Min(value = 18, message = "Age must be at least 18")
    private int age;

    // Getters and Setters
}
```


Controller:
```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public String createUser(@Valid @RequestBody UserDTO userDTO) {

        return "User created successfully";
    }
}
```


How it works:
1. Client sends a POST request with JSON data.
2. Spring converts JSON into a UserDTO object using Jackson.
3. @Valid triggers Bean Validation.
4. Validation annotations are checked.
5. If validation succeeds, the controller method executes.
6. If validation fails, Spring MVC raises a MethodArgumentNotValidException by default.

### Nested Object Validation
Suppose UserDTO contains an AddressDTO object.

To validate the fields inside AddressDTO, we need to use @Valid on the nested object.
```java
public class AddressDTO {

    @NotBlank(message = "City is required")
    private String city;

    @NotBlank(message = "Pincode is required")
    private String pincode;

    // Getters and Setters
}
```


```java
public class UserDTO {

    @NotBlank(message = "Name is required")
    private String name;

    @Valid
    private AddressDTO address;

    // Getters and Setters
}
```


Important: @Valid on a nested field triggers cascading validation. It does not automatically make the nested object mandatory. Use @NotNull if the nested object itself must be present.

## 2. @Validated ⭐⭐⭐⭐⭐
### What is @Validated?
@Validated is a Spring-specific annotation used to trigger validation.

It supports validation groups and can also be used for method-level validation through Spring's method validation infrastructure.

Common use cases:
- Validating method parameters in service classes.
- Validating method return values.
- Applying validation groups.
- Validating controller method parameters.

Example:

```java

  @Service
  @Validated
  public class UserService {

  public void getUser(
  @Min(value = 1, message = "ID must be positive")
  Long id) {

        System.out.println("User ID: " + id);
  }
  }
```

With method validation configured, calling getUser(0L) causes a constraint violation.

For Spring Boot 3, method validation is commonly enabled through the validation starter and Spring's method validation infrastructure. In Spring Framework 6.1+, MVC also has built-in method validation for controller methods, with some differences in behavior.

## 3. @NotNull 
### What is @NotNull?
@NotNull ensures that a field must not contain a null value.

It does not check whether a String is empty or contains only whitespace.

Example:
```java
public class UserDTO {

    @NotNull(message = "Age is required")
    private Integer age;

}

```
## 4. @NotBlank 
### What is @NotBlank?
@NotBlank ensures that a String:
- Is not null.
- Contains at least one non-whitespace character.
  It is commonly used for mandatory text fields.

Example:
```java
@NotBlank(message = "Name cannot be blank")
private String name;

```

    Value	        Result

    null	        Invalid
    """"""	        Invalid
    """   """	Invalid

## 5. @NotEmpty 
### What is @NotEmpty?
@NotEmpty ensures that a field is neither null nor empty.

It can be used with:
- String
- Collection
- Map
- Array

Example:

      @NotEmpty(message = "Skills cannot be empty")
      private List<String> skills;

## 6. @Size 
### What is @Size?
@Size checks whether the size or length of a value falls within a specified minimum and maximum range.

It supports:
- String
- Collection
- Map
- Array

Syntax:

     @Size(min = 2, max = 50)


Example:
```java
@Size(min = 3, max = 20,
message = "Username must contain 3 to 20 characters")
private String username;

```
## 7 @Min and @Max 
### What are @Min and @Max?
These annotations validate the minimum and maximum numeric values allowed for a field.

Example:

    @Min(value = 18, message = "Minimum age must be 18")
    @Max(value = 60, message = "Maximum age must be 60")
    private Integer age;

## 8. @Email 
###  What is @Email?
@Email checks whether a String conforms to an email address format.

Example:

    @Email(message = "Invalid email address")
    private String email;

## Custom Validation Annotations 
### What is Custom Validation?
Custom validation allows us to create our own validation annotations when the built-in annotations do not satisfy business requirements.

**For example:**

Suppose a registration API accepts only Indian mobile numbers containing exactly 10 digits.

We can create a custom annotation called **@ValidMobile**.

There are three main steps.

**Step 1**: Create a custom annotation
```java
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = MobileValidator.class)
@Target({
ElementType.FIELD,
ElementType.PARAMETER
})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidMobile {

    String message() default "Invalid mobile number";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}


```
**Step 2**: Create the validator implementation
```java
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class MobileValidator
implements ConstraintValidator<ValidMobile, String> {

    @Override
    public boolean isValid(
            String mobile,
            ConstraintValidatorContext context) {

        if (mobile == null) {
            return true;
        }

        return mobile.matches("[0-9]{10}");
    }
}

```

ConstraintValidator connects the custom annotation to the validation logic.

    Method	        Purpose
    initialize()	Initializes the validator using annotation attributes.
    isValid()	Contains the actual validation logic.

Important: The example returns true for null. This keeps null checking separate from mobile format validation. Add @NotBlank if the mobile number is mandatory.

**Step 3**: Use the custom annotation
```java
public class UserDTO {

    @NotBlank(message = "Mobile number is required")
    @ValidMobile
    private String mobile;

}
```

## Validation Groups 
### What are Validation Groups?
Validation groups allow us to apply different validation rules depending on the operation being performed.

For example:
- During user registration, name and email are mandatory.
- During user update, only email is mandatory.
  Instead of creating separate DTOs, we can use validation groups.

**Step 1**: Create group interfaces
 ```JAVA
  public interface CreateGroup {
}

public interface UpdateGroup {
}

 ```

These are marker interfaces used to identify validation groups.

**Step 2**: Define validation rules
```java
public class UserDTO {

    @NotBlank(
        groups = CreateGroup.class,
        message = "Name is required"
    )
    private String name;

    @NotBlank(
        groups = {CreateGroup.class, UpdateGroup.class},
        message = "Email is required"
    )
    @Email(message = "Invalid email format")
    private String email;

}

```

Important: Constraints without an explicitly specified group belong to the Default group. Therefore, the @Email constraint above will not automatically execute when only CreateGroup or UpdateGroup is requested.

To apply it to both groups, explicitly specify:
```java
@Email(
groups = {CreateGroup.class, UpdateGroup.class},
message = "Invalid email format"
)
private String email;


```
**Step 3**: Use groups in Controller
```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public String createUser(
            @Validated(CreateGroup.class)
            @RequestBody UserDTO userDTO) {

        return "User created";
    }

    @PutMapping
    public String updateUser(
            @Validated(UpdateGroup.class)
            @RequestBody UserDTO userDTO) {

        return "User updated";
    }
}
```

## BindingResult 
### What is BindingResult?
BindingResult is a Spring MVC interface that stores binding and validation errors for a controller method argument.

It allows us to manually inspect validation errors instead of immediately allowing Spring to raise an exception.

Example:
```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public String createUser(
            @Valid @RequestBody UserDTO userDTO,
            BindingResult result) {

        if (result.hasErrors()) {

            return result.getFieldError().getDefaultMessage();
        }

        return "User created successfully";
    }
}

```

## Handling Validation Errors
### What happens when validation fails?
Consider this controller:
```java
@PostMapping
public String createUser(
@Valid @RequestBody UserDTO userDTO) {

    return "User created successfully";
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

Spring performs the following operations:
1. Converts JSON into the DTO.
2. Executes Bean Validation.
3. Finds constraint violations.
4. Throws MethodArgumentNotValidException.
5. Returns an HTTP 400 Bad Request response by default.

However, the default error response may not match the response structure required by your API.

We can customize it using global exception handling.

### Global Exception Handling using @RestControllerAdvice
@RestControllerAdvice is used to handle exceptions globally across REST controllers.

It combines @ControllerAdvice and @ResponseBody.

Example:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
            MethodArgumentNotValidException ex) {

        Map<String, String> errors = new HashMap<>();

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

#### Expected Response
If the client sends invalid data:
```json
{
"name": "",
"email": "invalid-email",
"age": 15
}
```


The API returns:

    HTTP 400 Bad Request
```json
{
"name": "Name is required",
"email": "Invalid email format",
"age": "Age must be at least 18"
}
```



