# Controller and Request Mapping

### 1. @Controller

   @Controller is a Spring stereotype annotation used to identify a class as a Spring MVC controller.

It is responsible for handling incoming HTTP requests and returning responses, typically in the form of view names.
- It is a specialized form of @Component.
- Spring detects it during component scanning.
- Controller methods are generally mapped using @RequestMapping or its specialized annotations.
- It is commonly used in traditional MVC applications where the server returns HTML views.
  
Package:
  
    org.springframework.stereotype.Controller


1.2 Example
```java
@Controller
public class UserController {

    @GetMapping("/users")
    public String getUsers(Model model) {

        model.addAttribute("name", "Rahul");

        return "users";
    }
}
```

### 2. @RestController
2.1 Introduction
@RestController is a specialized controller annotation used to develop RESTful web services.

It combines two annotations:

* @Controller
* @ResponseBody

```java
Internally:
@RestController
public class UserController {
}

```

is equivalent to:
```java
@Controller
@ResponseBody
public class UserController {
}
```

Package:

    org.springframework.web.bind.annotation.RestController


#### Why @RestController?
In REST APIs, we generally return data instead of HTML views.

For example:
- JSON.
- XML.
- String.
- Java objects.
- Collections.

@RestController makes response-body handling the default for all controller methods.

```java
  @RestController
  @RequestMapping("/api/users")
  public class UserController {

  @GetMapping
  public List<String> getUsers() {

        return List.of("Rahul", "Amit", "John");
  }
  }

```

Request:

    GET /api/users


Response:
```json
[
"Rahul",
"Amit",
"John"
]
```

### @Controller vs @RestController

| Feature | @Controller | @RestController |
|---|---|---|
| Purpose | Traditional MVC applications | REST APIs |
| Combination | `@Component` specialization | `@Controller` + `@ResponseBody` |
| Default return handling | View name or `ModelAndView` | HTTP response body |
| JSON conversion | Requires `@ResponseBody` or equivalent | Automatic response-body handling |
| ViewResolver | Commonly used | Generally not used |
| HTML rendering | Supported | Not the default behavior |

**Interview Point:** `@RestController` is not a separate request-processing mechanism. It is a convenient combination of `@Controller` and `@ResponseBody`.

### @ResponseBody

@ResponseBody tells Spring MVC to write a controller method's return value directly into the HTTP response body instead of interpreting it as a view name.

Spring uses HttpMessageConverter implementations to convert the return value into the appropriate response format.

```java
@Controller
public class UserController {

    @GetMapping("/user")
    @ResponseBody
    public User getUser() {

        return new User(101, "Rahul");
    }
}
```


Response:
```json
{
"id": 101,
"name": "Rahul"
}

```

Without @ResponseBody, Spring would normally interpret the returned object as a model attribute for view rendering, rather than automatically returning it as JSON.

#### Where Can We Use @ResponseBody?
It can be applied at:

    Level   	Behavior
    Method level	Applies to a specific controller method
    Class level	Applies to all request-handling methods in that class

### @RequestMapping

@RequestMapping is used to map HTTP requests to controller classes or handler methods.

It can define mapping conditions such as:
- URL path.
- HTTP method.
- Request parameters.
- Request headers.
- Consumed media types.
- Produced media types.

Package:

     org.springframework.web.bind.annotation.RequestMapping


#### a. Class-Level Mapping
Class-level mapping defines a common base URL for all methods inside the controller.
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public String getUsers() {
        return "All Users";
    }

    @GetMapping("/{id}")
    public String getUser() {
        return "Single User";
    }
}
```


Resulting endpoints:

HTTP Method	URL

    GET	/api/users
    GET	/api/users/

### b. Method-Level Mapping
Method-level mapping defines the specific URL and request conditions for a handler method.
```java
@GetMapping("/active")
public String getActiveUsers() {
return "Active Users";
}
```

Full URL:

    /api/users/active

### Important Attributes of @RequestMapping

| Attribute | Purpose | Example |
|---|---|---|
| `value` | Specifies URL mapping | `value = "/users"` |
| `path` | Specifies URL mapping; alias of `value` | `path = "/users"` |
| `method` | Restricts the HTTP method | `method = RequestMethod.GET` |
| `params` | Defines request parameter conditions | `params = "status=active"` |
| `headers` | Defines request header conditions | `headers = "X-API-VERSION=1"` |
| `consumes` | Specifies accepted request media types | `consumes = "application/json"` |
| `produces` | Specifies response media types | `produces = "application/json"` |

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @RequestMapping(
        value = "/active",
        method = RequestMethod.GET,
        produces = "application/json"
    )
    public List<String> getActiveUsers() {

        return List.of("Rahul", "Amit");
    }

    @RequestMapping(
        value = "/users",
        method = RequestMethod.POST,
        consumes = "application/json",
        produces = "application/json"
    )
    public String createUser(@RequestBody User user) {

        return "User Created";
    }
}
```
### 1. @GetMapping

@GetMapping maps HTTP GET requests to a controller method.

It is commonly used to retrieve resources without modifying server-side state.

Internally, it is a shortcut for:

    @RequestMapping(method = RequestMethod.GET)


5.2 Example
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public List<User> getAllUsers() {

        return userService.getAllUsers();
    }

    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {

        return userService.getUserById(id);
    }
}
```


Endpoints:

    GET /api/users
    GET /api/users/101

### 2. @PostMapping

@PostMapping maps HTTP POST requests to controller methods.

It is commonly used to create new resources or perform operations that are not inherently safe or idempotent.

Internally:

    @RequestMapping(method = RequestMethod.POST)


6.2 Example
```java

@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping
    public ResponseEntity<User> createUser(
            @RequestBody User user) {

        User savedUser = userService.createUser(user);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(savedUser);
    }
}
```


Request:

    POST /api/users
    Content-Type: application/json
    
    
    Request body:
    {
    "name": "Rahul",
    "email": "rahul@gmail.com"
    }


Response:
201 Created

### 3. @PutMapping

@PutMapping maps HTTP PUT requests to controller methods.

It is commonly used to replace or completely update an existing resource.

Internally:

    @RequestMapping(method = RequestMethod.PUT)


7.2 Example
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PutMapping("/{id}")
    public User updateUser(
            @PathVariable Long id,
            @RequestBody User user) {

        return userService.updateUser(id, user);
    }
}
```

Request:

    PUT /api/users/101
    Content-Type: application/json


Request body:
```json
{
    "name": "Amit",
    "email": "amit@gmail.com"
}
```


The server typically treats the submitted representation as the new representation of the resource.

### 4. @PatchMapping

@PatchMapping maps HTTP PATCH requests to controller methods.

It is commonly used to partially update an existing resource.

Internally:

    @RequestMapping(method = RequestMethod.PATCH)


Example
Suppose the existing user is:
```json
{
"id": 101,
"name": "Rahul",
"email": "rahul@gmail.com",
"city": "Hyderabad"
}

```

The client wants to update only the city.

Request:

    PATCH /api/users/101
    Content-Type: application/json


Request body:
```json
{
"city": "Bangalore"
}
```


The server updates only the provided field.

8.3 Example Controller

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PatchMapping("/{id}")
    public User updateUser(
            @PathVariable Long id,
            @RequestBody Map<String, Object> updates) {

        return userService.partialUpdate(id, updates);
    }
}

```

The service must explicitly implement partial-update logic and validate which fields are allowed.

### 5. @DeleteMapping

@DeleteMapping maps HTTP DELETE requests to controller methods.

It is commonly used to delete an existing resource.

Internally:

    @RequestMapping(method = RequestMethod.DELETE)


9.2 Example

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(
            @PathVariable Long id) {

        userService.deleteUser(id);

        return ResponseEntity.noContent().build();
    }
}

```
Request:

    DELETE /api/users/101


Response:

    204 No Content

### @PathVariable

@PathVariable is used to extract values from URI path segments and bind them to controller method parameters.

It is commonly used when identifying a specific resource.
Example
```java

@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {

        return userService.getUserById(id);
    }
}

```

Request:

    GET /api/users/101


Spring extracts:

    id = 101


The value is converted to the required Java type.
#### Multiple Path Variables
```java
@GetMapping("/{userId}/orders/{orderId}")
public String getOrder(
@PathVariable Long userId,
@PathVariable Long orderId) {

    return "User: " + userId + ", Order: " + orderId;
}

```

Request:

     GET /api/users/101/orders/501


#### Explicit Variable Name
```java
@GetMapping("/{id}")
public User getUser(@PathVariable("id") Long userId) {

    return userService.getUserById(userId);
}
```


Here:
- URI variable name = id
- Java parameter name = userId
####  Required Attribute

By default, @PathVariable is required.
  
    @PathVariable(required = false)


However, making a path variable optional is generally not the preferred API design. Use separate mappings or another request parameter when appropriate.

### @RequestParam

@RequestParam is used to extract query parameters or form parameters from an HTTP request and bind them to controller method arguments.

It is commonly used for:
- Searching.
- Filtering.
- Sorting.
- Pagination.
- Optional request inputs.

Example

```java
  @RestController
  @RequestMapping("/api/users")
  public class UserController {

  @GetMapping
  public List<User> getUsers(
  @RequestParam String city) {

        return userService.getUsersByCity(city);
  }
  }

```

Request:

    GET /api/users?city=Hyderabad


Spring binds:

    city = Hyderabad

#### Required Parameter

```java
@GetMapping("/users")
public List<User> getUsers(
@RequestParam(required = true) String city) {

    return userService.getUsersByCity(city);
}
```


If city is missing, Spring generally returns 400 Bad Request.
#### Optional Parameter

```java
@GetMapping("/users")
public List<User> getUsers(
@RequestParam(required = false) String city) {

    return userService.getUsers(city);
}
```
If the parameter is missing, its value is null for this reference-type argument.
#### Default Value

```java
@GetMapping("/users")
public List<User> getUsers(
@RequestParam(defaultValue = "Hyderabad") String city) {

    return userService.getUsersByCity(city);
}

```

If the parameter is missing or empty, the default value is used.

Important: Setting defaultValue implicitly makes the request parameter non-required.
#### Multiple Parameters
```java
@GetMapping("/users")
public List<User> searchUsers(
@RequestParam String city,
@RequestParam(defaultValue = "0") int page,
@RequestParam(defaultValue = "10") int size) {

    return userService.searchUsers(city, page, size);
}
```

Request:

    GET /api/users?city=Hyderabad&page=0&size=10


#### @RequestParam with Collections
```java
@GetMapping("/users")
public List<User> getUsers(
@RequestParam List<Long> ids) {

    return userService.getUsersByIds(ids);
}
```


Request:

    GET /api/users?ids=101,102,103


Spring can convert comma-separated parameter values into a List.

-----

### @RequestBody

@RequestBody binds the HTTP request body to a Java object.

Spring uses HttpMessageConverter implementations to deserialize the incoming request data into the required Java type.

It is commonly used with:
- POST requests.
- PUT requests.
- PATCH requests.

Example
  DTO:
```java
  public class UserRequest {

  private String name;
  private String email;

  // Getters and setters
  }
```


Controller:
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping
    public String createUser(
            @RequestBody UserRequest request) {

        return "User Created: " + request.getName();
    }
}
```


Request:

    POST /api/users
    Content-Type: application/json


Body:
```json
{
"name": "Rahul",
"email": "rahul@gmail.com"
}
```

Spring converts the JSON into a UserRequest object.

#### Required Attribute
By default:
**@RequestBody(required = true)**


If the request body is missing, Spring generally returns 400 Bad Request.

Optional request body:

    @RequestBody(required = false) UserRequest request


This allows a missing body, but application code must handle a possible null value.

### @RequestHeader

@RequestHeader is used to extract HTTP request header values and bind them to controller method parameters.

HTTP headers provide additional information about the request.

Examples:
- Authorization.
- Content-Type.
- Accept.
- User-Agent.
- Custom application headers.

Example

```java
  @RestController
  @RequestMapping("/api/users")
  public class UserController {

  @GetMapping
  public String getUsers(
  @RequestHeader("Authorization") String token) {

        return "Received Token: " + token;
  }
  }

```

Request:
    
    GET /api/users
Authorization: 

    Bearer abc123


Spring binds the header value to token.

### @CookieValue

@CookieValue is used to extract a specific cookie value from an incoming HTTP request.

Cookies are small pieces of data stored by the client and sent to the server with subsequent matching requests.

Common uses:
- Session identification.
- Remembering user preferences.
- Tracking information.
- Application-specific client state.

Example

```java
  @RestController
  public class UserController {

  @GetMapping("/profile")
  public String getProfile(
  @CookieValue("JSESSIONID") String sessionId) {

        return "Session ID: " + sessionId;
  }
  }

```

Example request:

    GET /profile
    Cookie: JSESSIONID=abc123


Spring extracts:

    sessionId = abc123

### ResponseEntity

ResponseEntity is a Spring class that represents the complete HTTP response.

It allows developers to control:
1. HTTP status code.
2. Response headers.
3. Response body.

It is commonly used in REST APIs when different requests require different response statuses or headers.

Package:

    org.springframework.http.ResponseEntity


#### Why ResponseEntity?

Consider a REST API that creates a user.

A successful creation should generally return:

    201 Created


If the user does not exist, an API might return:

    404 Not Found

ResponseEntity provides control over these response details.

Example
```java

@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(
@PathVariable Long id) {

    User user = userService.getUserById(id);

    return ResponseEntity.ok(user);
}


```
Here:
- ResponseEntity<User> represents the HTTP response.
- ok() sets status code 200 OK.
- body() can provide the response body.

### @ResponseStatus

@ResponseStatus is used to associate a specific HTTP status code with a controller method or an exception class.

It allows developers to define HTTP response statuses declaratively.

Package:

    org.springframework.web.bind.annotation.ResponseStatus


#### Method-Level Usage
```java
@RestController
public class UserController {

    @PostMapping("/users")
    @ResponseStatus(HttpStatus.CREATED)
    public User createUser(@RequestBody User user) {

        return userService.createUser(user);
    }
}

```

The response status will be:

    201 Created


The method can return the response body normally.