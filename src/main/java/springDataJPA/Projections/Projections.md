# Projection
Spring Data JPA Projection is a mechanism for retrieving only the data required by an application instead of loading the complete entity.

It is primarily used when the application needs a read-oriented view of an entity, such as displaying a list, summary, search result, dashboard, or API response.

## What is Projection?

A projection defines a view of an entity containing only a selected set of its properties.

For example, suppose we have:
````java

@Entity
public class Employee {


    @Id
    private Long id;


    private String name;


    private String email;


    private String department;


    private double salary;


    private String address;


    // getters and setters
}
````

If the application only needs:

    id
    name
    email

there is no need to work with the complete Employee object.

A projection can represent exactly the required data:

```java
public interface EmployeeSummary {


    Long getId();


    String getName();


    String getEmail();
}
```

Repository:

```java
public interface EmployeeRepository
extends JpaRepository<Employee, Long> {


    List<EmployeeSummary> findByDepartment(String department);
}
```

The application can then retrieve:

    id     name        email
    101    Aniket      aniket@example.com
    102    Rahul       rahul@example.com

instead of retrieving the complete Employee entity.

## Why Use Projections?

The main reason to use projections is:

Retrieve only the data that the use case actually requires.

Consider an entity containing 20 properties:

    Employee
    ├── id
    ├── name
    ├── email
    ├── phone
    ├── department
    ├── salary
    ├── address
    ├── dateOfBirth
    ├── joiningDate
    ├── manager
    ├── ...

A screen may need only:

    name
    email
    department

Loading the complete entity is unnecessary for such a read operation.

### Benefits
| Benefit                          | Explanation                                                      |
| -------------------------------- | ---------------------------------------------------------------- |
| **Partial data retrieval**       | Fetch only required properties                                   |
| **Reduced data transfer**        | Less data travels from database to application                   |
| **Read-oriented design**         | Useful for list views, search results and summaries              |
| **Cleaner API responses**        | Expose only required fields                                      |
| **Reduced object overhead**      | Avoid creating fully populated entity objects when unnecessary   |
| **Potential query optimization** | Depending on projection/query type, SQL can select fewer columns |
| **Separation of read shape**     | The returned structure can differ from the entity model          |


## Interface Projection
Interface-based projection is one of the most commonly used projection mechanisms in Spring Data JPA.

It allows you to define the properties you want to retrieve through an interface, without creating a separate DTO class.

An interface projection is an interface that declares getter methods for the properties required from an entity.
Suppose the entity is:
```java

@Entity
public class Employee {


    @Id
    private Long id;


    private String name;


    private String email;


    private String department;


    private double salary;


    // getters and setters
}
```

Suppose the application only needs:

    id
    name
    email

Create a projection interface:

```java
public interface EmployeeSummary {


    Long getId();


    String getName();


    String getEmail();
}
```

Repository:

```java
public interface EmployeeRepository
extends JpaRepository<Employee, Long> {


    List<EmployeeSummary> findByDepartment(String department);
}
```

Usage:

    List<EmployeeSummary> employees =
    employeeRepository.findByDepartment("IT");
The result contains the projection:

    EmployeeSummary
    ├── id
    ├── name
    └── email

The complete Employee object is not exposed to the calling code.

## Closed projection
A closed projection is an interface-based projection where every method in the projection interface corresponds directly to a property of the underlying entity.

Because Spring Data JPA knows exactly which entity properties are required, it can potentially optimize the query to retrieve only those properties.

This makes closed projections particularly useful for simple, read-only, partial-data queries.

Consider an entity:

```java
@Entity
public class Employee {


    @Id
    private Long id;


    private String name;


    private String email;


    private String department;


    private double salary;


    private String address;


    // getters and setters
}
```

Suppose the application needs only:

    id
    name
    email

Define:

```java
public interface EmployeeSummary {


    Long getId();


    String getName();


    String getEmail();
}
```

This is a closed projection because every getter maps directly to a property of Employee:

    getId()       → Employee.id
    getName()     → Employee.name
    getEmail()    → Employee.email

There is no additional calculated or unrelated property.

Definition

A closed projection is a projection interface whose accessor methods all correspond to properties of the target entity.

The important characteristic is that Spring Data JPA can determine the required properties from the projection interface itself.

## Nested Projections
Nested projections allow a projection to expose not only properties of the root entity but also selected properties of an associated entity.

They are useful when the application needs a partial view of an entity together with a partial view of one of its relationships.
For example:

    Employee
    ├── id
    ├── name
    ├── email
    └── department
    ├── id
    └── name

Instead of loading complete Employee and Department objects, a nested projection can represent:

    EmployeeSummary
    ├── id
    ├── name
    └── department
    ├── id
    └── name

Example

```java
@Entity
public class Department {

    @Id
    private Long id;

    private String name;

    private String location;

    private String manager;

    // getters and setters
}
```
```java
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    private String email;

    @ManyToOne
    private Department department;

    // getters and setters
}
```
document projection
```java
public interface DepartmentSummary {

    Long getId();

    String getName();
}
```
```java
public interface EmployeeSummary {

    Long getId();

    String getName();

    DepartmentSummary getDepartment();
}
```
### One-to-One Association

Nested projections can be used with a @OneToOne relationship.

```java
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    @OneToOne
    private EmployeeProfile profile;

    // getters and setters
}
```
```java
@Entity
public class EmployeeProfile {

    @Id
    private Long id;

    private String phone;

    private String address;

    private String city;

    // getters and setters
}
```
projections
```java
public interface ProfileSummary {

    String getPhone();

    String getCity();
}
public interface EmployeeSummary {

    Long getId();

    String getName();

    ProfileSummary getProfile();
}
```
### Many-to-One Association

**@ManyToOne** is one of the most common relationships for nested projections.

Consider:

    Employee
    │
    │ Many
    ▼
    Department
    │
    │ One

Entity:

```java
@Entity
public class Employee {


    @Id
    private Long id;


    private String name;


    @ManyToOne
    private Department department;


    // getters and setters
}

```
Projection:

```java
public interface DepartmentSummary {


    Long getId();


    String getName();
}

```
Root projection:

```java
public interface EmployeeSummary {


    Long getId();


    String getName();


    DepartmentSummary getDepartment();
}
```

Repository:

```java
public interface EmployeeRepository
extends JpaRepository<Employee, Long> {


    List<EmployeeSummary> findByDepartmentName(String name);
}
```
## Class-based projection
Class-based projection, commonly called a DTO projection, uses a Java class to represent the selected data returned by a Spring Data JPA query.

Unlike interface-based projections, where Spring Data works with an interface and getter methods, DTO projections use a concrete class whose constructor defines the result structure.

```java
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    private String email;

    private String department;

    private double salary;

    private String address;

    // getters and setters
}
```

Suppose an API only needs:

    id
    name
    email

Instead of returning:

    Employee

we can define a DTO:

```java
public class EmployeeSummary {


    private final Long id;
    private final String name;
    private final String email;


    public EmployeeSummary(
            Long id,
            String name,
            String email) {


        this.id = id;
        this.name = name;
        this.email = email;
    }


    public Long getId() {
        return id;
    }


    public String getName() {
        return name;
    }


    public String getEmail() {
        return email;
    }
}

```
The DTO represents:

        EmployeeSummary
        ├── id
        ├── name
        └── email

rather than the complete entity.

### DTO Projection Structure

A DTO generally contains:

* Required fields
* Constructor
* Getters
* No need for @Entity


 The constructor is important because Spring Data JPA uses it to create the DTO.
```java
public class EmployeeDTO {

    private Long id;
    private String name;
    private String department;

    public EmployeeDTO(Long id, String name, String department) {
        this.id = id;
        this.name = name;
        this.department = department;
    }

    // getters
}
```

Example:-
Entity
```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String department;
    private Double salary;

    // constructors, getters and setters
}
```
DTO
```java
public class EmployeeDTO {

    private Long id;
    private String name;
    private String department;

    public EmployeeDTO(Long id, String name, String department) {
        this.id = id;
        this.name = name;
        this.department = department;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    @Override
    public String toString() {
        return "EmployeeDTO{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", department='" + department + '\'' +
                '}';
    }
}
```
Repository

For a DTO projection with JPQL, use a constructor expression:
```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    @Query("""
           SELECT new com.example.dto.EmployeeDTO(
               e.id,
               e.name,
               e.department
           )
           FROM Employee e
           """)
    List<EmployeeDTO> findEmployeeDTOs();
}
```
Service Layer
```java
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public List<EmployeeDTO> getEmployees() {
        return repository.findEmployeeDTOs();
    }
}
```
CommandLineRunner
```java
@Bean
CommandLineRunner runner(EmployeeRepository repository) {

    return args -> {

        List<EmployeeDTO> employees =
                repository.findEmployeeDTOs();

        employees.forEach(System.out::println);
    };
}
```