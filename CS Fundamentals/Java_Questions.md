# Java Questions

A few Java questions from preparation notes and interviews. Java's `HashMap`, `Hashtable` and `Vector` are compared in [CSharp.md](../C%23%20.Net/CSharp.md#11-more-collections--linq); `wait`/`notify` and latches are in [Concurrency.md](Concurrency.md#3-coordinating-threads).

---

### Q: What is the maximum size of a String created with `new String()`?
- `length()` returns an `int`, so the theoretical limit is `Integer.MAX_VALUE` = 2³¹ − 1 characters (about 2.1 billion). In practice the heap and the JVM's maximum array size make it a little lower.
- A string **literal** in source code is limited to 65,535 bytes in the class file.
- In C#, a string object is limited to about 1 billion characters (2 GB of memory).

### Q: What is a `ConcurrentModificationException`, and how do you avoid it?
- Thrown when a collection is changed while it is being iterated, e.g. calling `list.remove()` inside a for-each loop. It can happen with a single thread.
- To avoid it:
  - Use `Iterator.remove()` or `list.removeIf(...)`.
  - Collect the changes and apply them after the loop.
  - Use concurrent collections (`CopyOnWriteArrayList`, `ConcurrentHashMap`).
- In C#, changing a `List<T>` inside `foreach` throws `InvalidOperationException`.

### Q: How do you map a many-to-many relationship in Hibernate?
- Use `@ManyToMany` with a **join table** that holds both foreign keys:
```java
@Entity
public class Student {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany
    @JoinTable(name = "student_course",
               joinColumns = @JoinColumn(name = "student_id"),
               inverseJoinColumns = @JoinColumn(name = "course_id"))
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}
```
- If the link has its own data (such as an enrolment date), make it a separate entity with two `@ManyToOne` fields.

### Q: Which design patterns are used in JSF?
- **MVC**: `FacesServlet` is the controller, Facelets pages the view, managed beans the model.
- **Front Controller**: every request goes through `FacesServlet`.
- **Composite**: the tree of UI components.
- **Observer**: event listeners. **Singleton**: application-scoped beans. **Template Method**: the request life cycle phases.

### Q: What are annotations in Spring, and why are they important?
*Asked at: Deloitte*
- Metadata in the code that tells Spring how to create, connect and handle classes. They replace most XML configuration.

| Annotation | Purpose |
|---|---|
| `@Component`, `@Service`, `@Repository`, `@Controller` | Register a class as a Spring bean |
| `@Autowired` | Inject a dependency (constructor injection is preferred, and needs no annotation when there is one constructor) |
| `@Configuration`, `@Bean` | Define beans in Java code |
| `@RestController`, `@GetMapping`, `@PostMapping` | Build REST endpoints |
| `@Transactional` | Run a method in a transaction |
| `@SpringBootApplication` | Enable auto-configuration and component scanning |
