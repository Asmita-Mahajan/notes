Here’s a detailed list of the **most important annotations in Spring Boot** — grouped by category so you can see how they’re used in real projects and interviews.

---

## 🌱 Core Configuration
- **@SpringBootApplication** → Combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.  
- **@Configuration** → Marks a class as a source of bean definitions.  
- **@Bean** → Declares a bean inside a `@Configuration` class.  
- **@ComponentScan** → Tells Spring where to look for components.  
- **@EnableAutoConfiguration** → Enables Spring Boot’s auto-configuration.  

---

## 🧩 Component Stereotypes
- **@Component** → Generic Spring-managed bean.  
- **@Service** → Marks a service class.  
- **@Repository** → Marks a DAO class, adds exception translation.  
- **@Controller** → Marks a web controller. Controllers handle incoming HTTP requests and return responses.
- **@RestController** → Combines `@Controller` + `@ResponseBody`.  

---

## 🌐 Web & REST
- **@RequestMapping** → Maps HTTP requests to handler methods. General-purpose mapping for any HTTP method. 
- **@GetMapping**, **@PostMapping**, **@PutMapping**, **@DeleteMapping** → Shorthand for request mappings.  
- **@PathVariable** → Binds URL path variables,  Extracts values from the URL path. (/users/{id}).
- **@RequestParam** → Extracts/blinds query parameters. (/users?page=2).
- **@RequestBody** → Maps request JSON to objects.  
- **@ResponseBody** → Returns data directly as JSON/XML.  

---

## 🗄️ Data & Persistence
- **@Entity** → Marks a JPA entity.  
- **@Id** → Primary key in JPA.  
- **@GeneratedValue** → Auto-generates primary key values.  
- **@Table** → Maps entity to a database table.  
- **@Column** → Maps entity field to a column.  
- **@Transactional** → Manages transactions.  

---

## 🔐 Security
- **@EnableWebSecurity** → Enables Spring Security.  
- **@PreAuthorize** → Method-level security with SpEL.  
- **@Secured** → Restricts access to roles.  

---

## 🧪 Testing
- **@SpringBootTest** → Loads full application context for tests.  
- **@WebMvcTest** → Tests only web layer.  
- **@DataJpaTest** → Tests JPA repositories.  
- **@MockBean** → Creates mock beans for testing.  

---

## ⚙️ Lifecycle & Utility
- **@PostConstruct** → Runs after bean initialization.  
- **@PreDestroy** → Runs before bean destruction.  
- **@Value** → Injects values from properties.  
- **@Autowired** → Injects dependencies.  
- **@Qualifier** → Chooses between multiple beans.  

---


@Slf4j - Simple Logging Facade for Java. Lombok annotation that automatically generates a logger field in your class.


⚠️ Exception Handling
@ExceptionHandler → It is a method-level annotation used inside a controller (or inside a @ControllerAdvice class).
@ControllerAdvice → Global exception handling across all controllers.
ResponseEntity → Used to return custom HTTP status codes and error messages.
---

## 🚀 Summary
Spring Boot annotations fall into **five main groups**:  
- **Configuration** (bootstrapping beans and auto-config)  
- **Component stereotypes** (marking classes as beans)  
- **Web/REST** (controllers, request mappings)  
- **Data persistence** (JPA/Hibernate)  
- **Security, Testing, Lifecycle utilities**  

---

Would you like me to prepare a **Spring Boot annotations cheat sheet** in tabular form so you can quickly revise before interviews?

# Spring Boot Annotations Cheat Sheet

## Core

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@SpringBootApplication` | Bootstrap the app with default config, auto-config, component scan | Main class |
| `@ComponentScan` | Scan specific packages for Spring beans | Config/main class |
| `@Configuration` | Define Spring beans in Java config | Config class |
| `@Bean` | Declare and customize a bean manually | Method inside config class |
| `@Value` | Inject values from `application.properties` | Field, setter, constructor |
| `@PropertySource` | Load external properties file | Config class |

---

## Dependency Injection (DI)

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@Autowired` | Auto-inject dependencies by type | Field, setter, constructor |
| `@Qualifier` | Specify which bean to inject if multiple exist | Field, parameter |
| `@Primary` | Mark default bean when multiple types exist | Bean class or method |
| `@Inject` | Java standard alternative to `@Autowired` | Field |
| `@Resource` | Inject bean by name | Field |

---

## Stereotype

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@Component` | General-purpose Spring-managed bean | Class |
| `@Service` | Business logic layer bean | Class |
| `@Repository` | DAO class with exception translation | Class or interface |
| `@Controller` | MVC controller returning views | Class |
| `@RestController` | REST controller returning JSON/XML | Class |

---

## Web (MVC)

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@RequestMapping` | Map HTTP requests to methods | Class or method |
| `@GetMapping`, `@PostMapping`, etc. | Shorthand HTTP method mappings | Method |
| `@PathVariable` | Bind URI template variable | Method parameter |
| `@RequestParam` | Bind query param or form field | Method parameter |
| `@RequestBody` | Bind HTTP request body (JSON) to object | Method parameter |
| `@ResponseBody` | Return JSON/XML response body | Method |
| `@ModelAttribute` | Bind form data to model | Method parameter |
| `@CrossOrigin` | Allow CORS for APIs | Class or method |

---

## Validation

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@Valid` | Trigger validation on DTOs | Method parameter |
| `@NotNull`, `@Size`, etc. | Validate fields (JSR-303 / Jakarta Validation) | DTO field |

---

## JPA & Persistence

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@Entity` | Mark model class as DB entity | Model class |
| `@Table`, `@Column` | Customize DB table/column mappings | Class or field |
| `@Id`, `@GeneratedValue` | Primary key and auto ID generation | Field |
| `@Repository` | Mark DAO for exception handling | Interface or class |
| `@EnableJpaRepositories` | Enable repository scanning | Config class |
| `@Transactional` | Define transactional boundaries | Method or class |
| `@Modifying`, `@Query` | Custom JPA queries or update operations | Repository method |

---

## Scheduling & Async

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@EnableScheduling` | Enable `@Scheduled` task support | Config class |
| `@Scheduled` | Run method on cron or fixed time interval | Method |
| `@EnableAsync` | Enable `@Async` processing | Config class |
| `@Async` | Run method in a separate thread | Method |

---

## Caching

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@EnableCaching` | Enable caching system-wide | Config class |
| `@Cacheable` | Cache result of method | Method |
| `@CachePut` | Update cache with method result | Method |
| `@CacheEvict` | Remove cache entry | Method |

---

## Conditional

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@ConditionalOnProperty` | Load bean based on property value | Bean method or class |
| `@ConditionalOnClass` | Load bean if class is present on classpath | Bean method or class |

---

## Security

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@EnableWebSecurity` | Enable Spring Security configuration | Config class |
| `@PreAuthorize` | Pre-check access permissions using SpEL | Method |
| `@PostAuthorize` | Post-check access permissions using SpEL | Method |
| `@Secured` | Role-based access control (basic) | Method |
| `@WithMockUser` | Simulate authenticated user in tests | Test method |

---

## Testing

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@SpringBootTest` | Load full Spring context for integration testing | Test class |
| `@WebMvcTest` | Test web layer components (controllers) only | Test class |
| `@DataJpaTest` | Test JPA repositories only | Test class |
| `@MockBean` / `@MockitoBean` | Inject a mock into Spring context | Test field |
| `@TestConfiguration` | Define custom beans strictly for testing | Inner class / Config class |

---

## Miscellaneous

| Annotation | Use Case | Used On |
| --- | --- | --- |
| `@Profile` | Load bean only for specific active profiles (e.g., `dev`, `prod`) | Bean or class |
| `@Scope` | Define bean lifecycle scope (`singleton`, `prototype`, etc.) | Bean class |
| `@Import` | Import additional configuration classes | Config class |
| `@EnableConfigurationProperties` | Enable `@ConfigurationProperties` binding | Config class |
| `@ConfigurationProperties` | Map external grouped properties to a POJO | Class |

---

> **Note:** Certain annotations shown (such as `@Inject`, `@Resource`, or testing utilities like `@MockBean` vs Spring Boot 3.4+ `@MockitoBean`) depend on the specific Spring Framework/Spring Boot version and Jakarta EE/Java EE dependencies installed in your project setup.