# Spring Web MVC?

Spring Web MVC is a web framework provided by the Spring Framework for developing web applications and RESTful web services using the **Model-View-Controller (MVC) design pattern**.

It is built on top of the Servlet API and provides a structured way to handle HTTP requests and generate HTTP responses.

It simplifies web development by providing features such as:
- Request handling and URL mapping.
- Controller development using annotations.
- Request parameter and request body handling.
- Data binding and validation.
- Exception handling.
- View rendering.
- REST API development.
- Integration with Spring IoC and Dependency Injection.

Suppose a client sends:

    GET /users/101


Spring MVC handles the request, finds the appropriate controller method, executes business logic, and returns the user information.

| Traditional Servlet Approach | Spring MVC Approach |
|---|---|
| Manual request handling | Annotation-based request handling |
| Manual URL mapping using `web.xml` or Servlet annotations | Annotation-based URL mapping using `@RequestMapping`, `@GetMapping`, etc. |
| Manual request parameter extraction | Automatic request parameter binding |
| Manual object creation and dependency management | Spring IoC and Dependency Injection (DI) |
| Manual response generation | View resolution and automatic response conversion |
| More boilerplate code | Less boilerplate code |
| Difficult separation of responsibilities | Clear separation of responsibilities using MVC architecture |

## Spring MVC Architecture
Spring MVC follows the Model-View-Controller architecture.

It uses a central component called DispatcherServlet, which coordinates the processing of incoming HTTP requests.

Instead of allowing clients to communicate directly with different controllers, requests first reach DispatcherServlet.

DispatcherServlet then coordinates with other Spring MVC components to process the request.

![img_2.png](img_2.png)

### 1. DispatcherServlet
It acts as the central request-processing component.

Responsibilities:
- Receives incoming HTTP requests.
- Finds the appropriate handler.
- Coordinates request processing.
- Processes the controller response.
- Coordinates view rendering when required.
- Returns the final HTTP response.

### 2. HandlerMapping
HandlerMapping is a Spring MVC infrastructure component responsible for identifying the appropriate handler for an incoming HTTP request.

A handler can be:
- Controller class.
- Controller method.
- Another supported request handler.

In annotation-based Spring MVC applications, HandlerMapping identifies the controller method based on request mapping information.
#### Why HandlerMapping?
  Suppose an application contains:
```java

@GetMapping("/users")
public String getUsers() {
    return "users";
}

@GetMapping("/products")
public String getProducts() {
return "products";
}

@GetMapping("/orders")
public String getOrders() {
return "orders";
}

```

When a request arrives:
GET /products


HandlerMapping identifies the getProducts() method as the matching handler.

DispatcherServlet then uses HandlerAdapter to execute it.

### 3. HandlerAdapter
Executes the handler selected by HandlerMapping.

It provides a common execution mechanism for different handler types.

### 4. Controller
Receives the request and coordinates application processing.

Example:

    @Controller
    public class ProductController {
    
        @GetMapping("/products")
        public String getProducts() {
            return "products";
        }
    }
### 5. Model
Carries application data from the controller to the view.

Example:

    @GetMapping("/products")
    public String getProducts(Model model) {
    
        model.addAttribute("name", "Laptop");
    
        return "products";
    }


Here, name is available to the view.

### 6. ViewResolver
Resolves the logical view name returned by the controller into an actual view.

For example:
Controller returns: products

ViewResolver resolves:

    templates/products.html


The exact resolution depends on the configured view technology.
### 7. View

Generates the final presentation, usually HTML.

Examples:
- Thymeleaf.
- JSP.
- FreeMarker.

## Spring Boot Web Auto-configuration

Spring Boot Web Auto-configuration automatically configures the infrastructure required to develop web applications using Spring MVC.

When we add the required web dependency, Spring Boot detects it and configures commonly required web components.

This reduces the need for manual configuration.

For example, Spring Boot can automatically configure:
- DispatcherServlet.
- DispatcherServlet registration.
- Embedded Tomcat.
- HandlerMapping.
- HandlerAdapter.
- HttpMessageConverters.
- Default error handling.
- Web-related infrastructure beans.

### Why Auto-configuration?
In traditional Spring MVC applications, developers often need to configure several components manually.

For example:
- DispatcherServlet registration.
- Servlet container configuration.
- MVC infrastructure.
- View resolution.
- Message converters.
  Spring Boot reduces this configuration by providing sensible defaults.
### How Auto-configuration Works
  Spring Boot uses:
 
     @SpringBootApplication


This annotation combines three important annotations:

    @SpringBootConfiguration
    @EnableAutoConfiguration
    @ComponentScan


The most relevant annotation here is:

    @EnableAutoConfiguration


It enables Spring Boot's auto-configuration mechanism.

### How DispatcherServlet Is Automatically Configured
When we add:

    <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    </dependency>


Spring Boot detects the web application dependencies.

It then:
1. Detects the servlet-based web application environment.
2. Configures an embedded servlet web server when using the standard executable application setup.
3. Registers DispatcherServlet.
4. Configures the DispatcherServlet mapping.
5. Configures Spring MVC infrastructure.
6. Configures suitable HTTP message converters.
   
We generally do not need to register DispatcherServlet manually.