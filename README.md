# SPRING BOOT COGNITIVE SKILLS ASSESSMENT

**Student Name:** Sadia Kabir Mou  
**Student ID:** IT24016  
**Department:** ICT  
**Topic:** Spring Boot Cognitive Skills Assessment

**GitHub Repository URL:** https://github.com/iammoubee/SpringBoot-Assignment/tree/main

---

## Introduction

This assessment focuses on identifying and correcting common errors in Spring Boot applications. It covers Spring Framework, JPA, Annotations, Dependency Injection, Inversion of Control (IoC), JDBC, and REST APIs.

The objective is to understand common programming mistakes, explain why they occur, and provide appropriate solutions using correct Spring Boot practices.

---

# Q1. FRAMEWORK BASICS (MAIN CLASS)

### Given Code

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

### Errors Identified

1. The `@SpringBootApplication` annotation is missing.
2. The `SpringApplication` class has not been imported.
3. The `run()` method should receive `args` as its second argument.

### Explanation

The `@SpringBootApplication` annotation is required to mark the main class as a Spring Boot application. It combines configuration, auto-configuration, and component scanning.

Without this annotation, Spring Boot will not perform the normal application configuration and component scanning.

Also, the `SpringApplication` class must be imported from the Spring Boot package.

### Corrected Code

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### Conclusion

The application can start correctly after adding the `@SpringBootApplication` annotation, importing the required class, and passing command-line arguments to the `run()` method.

---

# Q2. ANNOTATION: STEREOTYPES

### Given Code

```java
@Repository
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

### Errors Identified

1. The `@Repository` annotation is incorrectly used on `OrderService`.
2. The `OrderRepository` class has no Spring stereotype annotation, so Spring does not automatically register it as a Bean.
3. The `@Service` annotation should be used for the service layer.
4. Required imports and the `Order` model class are assumed to exist.

### Explanation

In Spring Boot, stereotype annotations identify different application layers.

- `@Controller` is used for the presentation layer.
- `@Service` is used for the business logic layer.
- `@Repository` is used for the data access layer.

The `OrderService` class should use `@Service`, while `OrderRepository` should use `@Repository`.

Since `OrderRepository` is not registered as a Spring Bean in the given code, Spring cannot inject it into `OrderService`. This may cause a `NoSuchBeanDefinitionException` during application startup.

### Corrected Code

**OrderService.java**

```java
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**OrderRepository.java**

```java
import org.springframework.stereotype.Repository;
import java.util.ArrayList;
import java.util.List;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

### Conclusion

Using `@Service` and `@Repository` correctly allows Spring to detect and manage the classes as Beans. Dependency Injection can then work properly.

---

# Q3. DEPENDENCY INJECTION

### Given Code

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```

### Errors Identified

1. The `gateway` field is accessed inside the constructor before dependency injection occurs.
2. Field injection happens after the constructor executes.
3. Therefore, `gateway` is still null when `gateway.init()` is called.

### Explanation

Spring first creates the object by calling its constructor. After that, field injection takes place.

In this example, the constructor tries to access `gateway` before Spring injects the dependency.

As a result, a `NullPointerException` occurs during object creation, and application startup may fail.

### Solution 1: Constructor Injection

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Explanation:** Constructor injection ensures that the dependency is available when the constructor executes.

### Solution 2: Using @PostConstruct

```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

**Explanation:** The `@PostConstruct` method executes after Spring completes dependency injection. Therefore, the gateway is available when `initialize()` runs.

### Conclusion

Constructor injection and `@PostConstruct` are two ways to ensure that dependencies are initialized before they are used.

---

# Q4. DEPENDENCY INJECTION: AMBIGUITY

### Given Code

```java
public interface Notifier {
    void send(String msg);
}

@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        // email
    }
}

@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) {
        // sms
    }
}

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

### Errors Identified

1. Two classes implement the same `Notifier` interface.
2. Both `EmailNotifier` and `SmsNotifier` are registered as Spring Beans.
3. Spring finds multiple matching Beans for the `Notifier` dependency.
4. No primary Bean or qualifier is specified.

### Explanation

Spring cannot decide which implementation should be injected into `AlertService`.

Therefore, it throws a `NoUniqueBeanDefinitionException` during application startup.

### Solution 1: Using @Primary

```java
@Component
@Primary
public class EmailNotifier implements Notifier {

    public void send(String msg) {
        // email
    }
}
```

**AlertService.java**

```java
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Explanation:** The `@Primary` annotation tells Spring to choose `EmailNotifier` as the default implementation when multiple matching Beans exist.

### Solution 2: Using @Qualifier

```java
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(
        @Qualifier("smsNotifier") Notifier notifier) {

        this.notifier = notifier;
    }
}
```

**Explanation:** The `@Qualifier` annotation explicitly identifies which Bean should be injected. Here, Spring injects `SmsNotifier`.

### Conclusion

The `@Primary` and `@Qualifier` annotations solve dependency ambiguity by helping Spring select the correct Bean.

---

# Q5. IoC: BEAN CONFIGURATION

### Given Code

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {

    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```

### Errors Identified

1. The `AppConfig` class is manually instantiated using the `new` keyword.
2. The `dataSource()` method is called directly instead of obtaining the Bean from the Spring Container.
3. The code violates the Inversion of Control (IoC) principle.
4. Creating objects manually can produce multiple instances and bypass Spring's dependency management.

### Explanation

In Spring Boot, the Spring Container manages object creation, configuration, and dependency injection.

The `@Bean` annotation registers the returned object in the Spring Container.

However, `new AppConfig()` creates a normal Java object outside the Spring Container. Calling its method directly can create another `DataSource` instance instead of using the managed Bean.

This may result in unnecessary object creation and resource management problems.

### Corrected Code

**AppConfig.java**

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**ReportService.java**

```java
import org.springframework.stereotype.Service;
import javax.sql.DataSource;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        DataSource ds = dataSource;
        // use ds
    }
}
```

### Conclusion

Dependency Injection should be used instead of manually creating objects. This allows the Spring Container to manage Beans and maintain the IoC principle.

---

# Q6. JPA: ENTITY MAPPING

### Given Code

```java
@Entity
public class Student {

    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```

### Errors Identified

1. The `id` field has no `@Id` annotation.
2. The `email` declaration is missing a semicolon.
3. The `@Column` annotation is used, but the entity has no primary key mapping.
4. The entity should have an accessible no-argument constructor. A public or protected constructor is recommended.
5. The `@GeneratedValue` annotation is missing if the ID is intended to be generated automatically.

### Explanation

In JPA, every entity must have a primary key. The `@Id` annotation identifies the primary key field.

The `@GeneratedValue` annotation can be used to generate primary key values automatically.

Java statements must end with semicolons. Without the semicolon after the email field declaration, the code will produce a compilation error.

### Corrected Code

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Column;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    public Student(String name, String email) {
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

### Conclusion

The corrected entity contains a primary key, proper field declarations, and a no-argument constructor. It can now be mapped correctly by JPA.

---

# Q7. JPA: REPOSITORY

### Given Code

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {

    List<Student> findByNameAndAge(String name);
}
```

### Errors Identified

1. `JpaRepository` is an interface, so it should be extended by an interface rather than a class.
2. `JpaRepository` requires two generic types: the entity type and the primary key type.
3. The method `findByNameAndAge()` contains two conditions: name and age.
4. The method accepts only one parameter, but it requires two parameters.
5. The `Student` entity must contain an `age` property for this derived query method.

### Explanation

Spring Data JPA provides the `JpaRepository` interface to perform database operations.

The first generic parameter represents the entity class, and the second represents the primary key type.

Spring Data JPA derives queries from method names. Since the method name contains `NameAndAge`, it expects both `name` and `age` parameters.

### Corrected Code

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface StudentRepository
        extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

**Student.java must also contain:**

```java
private Integer age;
```

### Conclusion

Using an interface, providing the correct generic types, and matching method parameters with query conditions makes the repository work correctly.

---

# Q8. JDBC

### Given Code

```java
public List<String> getNames(String city) throws SQLException {

    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();

    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'"
    );

    List<String> names = new ArrayList<>();

    while (rs.next()) {
        names.add(rs.getString("name"));
    }

    return names;
}
```

### Errors Identified

**Problem 1: SQL Injection**

The query directly concatenates the user-provided `city` value into the SQL statement.

An attacker could manipulate the SQL query through malicious input.

**Problem 2: Resource Management**

The `Connection`, `Statement`, and `ResultSet` are not closed after use.

This can cause resource leaks and reduce database performance.

### Explanation

PreparedStatement should be used instead of Statement when handling user input.

It separates SQL commands from user-provided values and helps prevent SQL injection.

Try-with-resources automatically closes database resources after execution.

### Corrected Code

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {

    List<String> names = new ArrayList<>();

    String sql = "SELECT name FROM users WHERE city = ?";

    try (
        Connection conn = DriverManager.getConnection(url, user, pass);
        PreparedStatement pstmt = conn.prepareStatement(sql)
    ) {

        pstmt.setString(1, city);

        try (ResultSet rs = pstmt.executeQuery()) {

            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

### Conclusion

PreparedStatement protects against SQL injection, while try-with-resources ensures that database resources are closed automatically.

---

# Q9. REST API: CONTROLLER

### Given Code

```java
@Controller
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```

### Errors Identified

1. `@Controller` is used instead of `@RestController` for a REST API.
2. The `@PathVariable` annotation is missing from the `id` parameter.
3. The `@RequestBody` annotation is missing from the `User` parameter.
4. Without proper annotations, Spring will not bind the URL parameter and JSON request body as expected.

### Explanation

The `@RestController` annotation combines `@Controller` and `@ResponseBody`. It allows controller methods to return data directly as JSON or another suitable response format.

The `@PathVariable` annotation extracts values from the URL.

The `@RequestBody` annotation converts the incoming JSON request body into a Java object.

### Corrected Code

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.HttpStatus;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

### Conclusion

Using `@RestController`, `@PathVariable`, and `@RequestBody` ensures that GET and POST requests work correctly with URL parameters and JSON data.

---

# Q10. REST API: HTTP SEMANTICS AND ERROR HANDLING

### Given Code

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }

    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```

### Errors Identified

**Error 1: Improper Optional Handling**

The `findById()` method returns an `Optional<Product>`.

Using `.get()` directly without checking whether the product exists may cause a `NoSuchElementException`.

**Error 2: Incorrect HTTP Method and URI Convention**

The delete operation uses `@PostMapping("/delete/{id}")`.

The HTTP DELETE method should be used for deleting a resource.

A standard REST API uses the resource URI `/api/products/{id}` for deletion.

**Error 3: Incorrect HTTP Response Status Codes**

The delete operation returns a plain string with the default success status instead of an appropriate status code.

A successful deletion should generally return HTTP 204 No Content.

A missing product should return HTTP 404 Not Found.

### Explanation

REST APIs should follow standard HTTP methods and status codes.

- GET is used to retrieve resources.
- POST is used to create resources.
- PUT is used to update resources.
- DELETE is used to delete resources.

The `ResponseEntity` class allows developers to control HTTP response status codes and response bodies.

### Corrected Code

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {

        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() ->
                    ResponseEntity.notFound().build()
                );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {

        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }

        repo.deleteById(id);

        return ResponseEntity.noContent().build();
    }
}
```

### Conclusion

The corrected controller handles missing products safely, follows REST API conventions, and returns appropriate HTTP status codes.

---

# Overall Conclusion

This assessment helped identify and understand common errors in Spring Boot applications.

The key concepts covered include:

1. Spring Boot application configuration.
2. Stereotype annotations and Bean management.
3. Dependency Injection and object initialization.
4. Resolving multiple Bean dependencies.
5. Inversion of Control (IoC).
6. JPA entity mapping.
7. Spring Data JPA repositories.
8. JDBC security and resource management.
9. REST API request handling.
10. HTTP methods, Optional handling, and response status codes.

By understanding these concepts, developers can build more reliable, secure, maintainable, and well-structured Spring Boot applications.

**End of Assessment**

**Submitted by:** Sadia Kabir Mou  
**Student ID:** IT24016
