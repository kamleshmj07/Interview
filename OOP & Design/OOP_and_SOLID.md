# OOP Concepts & SOLID Principles

Language-agnostic OOP theory. For C# specifics see [CSharp.md](../C%23%20.Net/CSharp.md); for Python see [Core_Python_and_OOPs.md](../Python/Core_Python_and_OOPs.md).

---

## 1. Pillars of OOP

### Q: What are the pillars of OOP? Explain each one.
*Asked at: Rave Technologies, Deloitte*

1. **Encapsulation** – How does the language hide an object's internal implementation details and preserve data integrity?
   - Method encapsulation, use of access modifiers.
2. **Inheritance** – How does the language promote code reuse?
   - Extend behaviour of a base type ("is-a"), or aggregation / "has-a" relationship.
3. **Polymorphism** – How does the language let you treat related objects in a similar way?
4. **Abstraction** – How does the language let you expose only what an object does, hiding how it does it?
   - Abstract classes and interfaces; callers depend on the contract, not the implementation.

### Q: What is an Interface?
- A class-like structure with no implementation.
- Used to achieve decoupling and enforce standardisation.
- C# details: [CSharp.md → Interfaces](../C%23%20.Net/CSharp.md#interfaces-and-testability)

---

## 2. Inheritance, Composition & Coupling

### Q: What is Inheritance?
- **Is-A** relationship.
- Benefits: code reuse and polymorphic behaviour.
- https://www.c-sharpcorner.com/UploadFile/e06010/playing-with-inheritance-in-C-Sharp-net/

### Q: What is Composition?
- **Has-A** relationship.
- Benefits: code reuse, flexibility and loose coupling.
- Example: use of DbMigrator, Logging.

### Q: Composition vs Inheritance
Problems with inheritance:
1. Easily abused by amateur developers.
2. Large hierarchies.
3. Fragility.
4. Tight coupling.

### Q: What is Coupling?
- Understand encapsulation, relationships between classes, and interfaces to implement a loosely coupled architecture.

---

## 3. SOLID Principles

### Q: What is SOLID? Explain each of its components.

| Principle | Summary | Video |
|---|---|---|
| **S**ingle Responsibility | A class should have only one reason to change, i.e. one job. | https://www.youtube.com/watch?v=5RwhyZnVRS8 |
| **O**pen/Closed | Open for extension, closed for modification: add behaviour with new classes, not by editing tested code. | https://www.youtube.com/watch?v=VFlk43QGEgc |
| **L**iskov Substitution | If S is a subtype of T, objects of T should be replaceable by S without breaking code. | https://www.youtube.com/watch?v=-3UXq2krhyw |
| **I**nterface Segregation | Clients should not be dependent on interfaces they do not use. | https://www.youtube.com/watch?v=y1JiMGP51NE |
| **D**ependency Inversion | High-level modules should not depend on low-level modules; both should depend on abstractions. | https://www.youtube.com/watch?v=NnZZMkwI6KI |

- SRP with C#: https://www.c-sharpcorner.com/article/solid-single-responsibility-principle-with-c-sharp/

---

## 4. Quick Answers

### Q: What is Object-Oriented Programming?
*Asked at: Rave Technologies*
- A paradigm that models software as **objects** that bundle data (state) and the methods that act on it (behaviour).
- Objects interact through well-defined interfaces, which makes code reusable, modular and easier to maintain.

### Q: How did you use OOP in your current project?
*Asked at: Rave Technologies*
- Prepare a 3–4 line story from your project. Template:
  - **Encapsulation** – domain classes expose properties/methods, keep fields private.
  - **Inheritance** – a base class (e.g. `BaseRepository`, `BaseController`) holds shared logic.
  - **Polymorphism** – an interface (e.g. `INotifier`) with several implementations (email, SMS) chosen at runtime.
  - **Abstraction** – services depend on interfaces, injected via DI, so they are testable.

### Q: Write an example on the board illustrating OOP concepts.
*Asked at: Deloitte*
```csharp
public abstract class Shape                     // Abstraction
{
    public string Name { get; private set; }    // Encapsulation
    protected Shape(string name) { Name = name; }
    public abstract double Area();
}

public class Circle : Shape                     // Inheritance
{
    private readonly double _r;
    public Circle(double r) : base("Circle") { _r = r; }
    public override double Area() => Math.PI * _r * _r;   // Polymorphism
}

public class Square : Shape
{
    private readonly double _s;
    public Square(double s) : base("Square") { _s = s; }
    public override double Area() => _s * _s;
}

foreach (Shape s in new Shape[] { new Circle(2), new Square(3) })
    Console.WriteLine($"{s.Name}: {s.Area()}");   // same call, different behaviour
```

### Q: Encapsulation vs abstraction
- **Encapsulation** hides *data/implementation* — wraps state and behaviour together and restricts access (private fields, public properties). It's about **how** you protect internals.
- **Abstraction** hides *complexity* — exposes only the essential features (abstract classes, interfaces). It's about **what** the object does.
- One-liner: abstraction is design-level (what to show), encapsulation is implementation-level (how to hide).

### Q: Explain inheritance with an example.
- A child class acquires the members of a parent class and can extend or override them ("is-a").
- Example: `SavingsAccount : Account` reuses `Deposit()`/`Withdraw()` and adds `AddInterest()`.

### Q: Types of inheritance
*Asked at: Versor*
- **Single** – one child, one parent.
- **Multilevel** – A → B → C.
- **Hierarchical** – several children from one parent.
- **Multiple** – one child, several parents. Not allowed for classes in C#/Java (use interfaces); allowed in Python and C++.
- **Hybrid** – a mix of the above.

### Q: Interface inheritance vs implementation inheritance
- **Implementation inheritance** – inherit code from a base class (`class B : A`). Reuses behaviour but couples the child to the parent.
- **Interface inheritance** – inherit only a contract (`class B : IA`); the class supplies all the behaviour. Looser coupling, and a class can implement many interfaces.

### Q: Aggregation vs composition
Both are "has-a" relationships:
- **Aggregation** – weak ownership; the part can live without the whole. A `Department` has `Employees`; delete the department and the employees still exist.
- **Composition** – strong ownership; the part's lifetime is tied to the whole. A `House` has `Rooms`; destroy the house and the rooms go with it.

### Q: Scenarios between base class and child class
*Asked at: Deloitte*
- `Base b = new Child();` → `b.VirtualMethod()` calls the **child's** override (runtime dispatch).
- If the child **hides** the method with `new` instead of `override`, `b.Method()` calls the **base** version.
- `Child c = new Base();` → compile error; downcasting needs an explicit cast and fails at runtime if the object isn't a `Child`.
- Constructors run base first, then child; destructors/finalizers run in reverse.
- A base reference can only see members declared on the base type.

### Q: What is polymorphism and how is it implemented?
*Asked at: Deloitte, AQR Capital*
- "Many forms": the same call behaves differently depending on the object.
- Implemented by **method overloading** (compile-time) and **method overriding** through virtual methods / interfaces (runtime).

### Q: Runtime vs compile-time polymorphism
*Asked at: Deloitte*

| | Compile-time (static) | Runtime (dynamic) |
|---|---|---|
| Mechanism | Method/operator overloading | Method overriding (`virtual`/`override`, interfaces) |
| Resolved | By the compiler, from the signature | At runtime, from the actual object type |
| Speed | Slightly faster | Virtual dispatch (v-table) |

### Q: Method overloading vs overriding

| Overloading | Overriding |
|---|---|
| Same name, different parameters | Same signature, redefined in a child class |
| Same class (or inherited) | Needs inheritance |
| Compile-time | Runtime |
| No special keyword | `virtual` + `override` in C# |

### Q: Abstract class vs interface — when to use which?
*Asked at: Visible Alpha, Versor; abstract class asked at: Rave Technologies*

| Abstract class | Interface |
|---|---|
| Can have fields, constructors, implemented and abstract members | A contract; members are implicitly public (C# 8+ allows default methods) |
| Single inheritance only | A class can implement many |
| "Is-a" for closely related classes | "Can-do" capability across unrelated classes |

- Use an **abstract class** to share code and state among related types.
- Use an **interface** to define a capability (e.g. `IComparable`, `IDisposable`), for multiple inheritance of type, or for loose coupling and testing.

### Q: What is cloning? Shallow vs deep copy.
- Cloning creates a copy of an object.
- **Shallow copy** – copies value fields; reference fields still point to the same objects (`MemberwiseClone()`).
- **Deep copy** – also copies every referenced object, so the clone is fully independent.
- C# implementation: [ICloneable](../C%23%20.Net/CSharp.md#the-icloneable-interface)

### Q: What is an immutable object? How do you make a class immutable?
*Asked at: Deloitte*
- An object whose state cannot change after creation (e.g. `string`).
- Steps:
  1. Make fields `private readonly` (Java: `private final`).
  2. Set everything through the constructor; provide no setters.
  3. Seal the class so subclasses can't add mutability.
  4. Return copies (or read-only views) of mutable members like lists.
  5. "Modifying" methods return a new instance.
- C# 9+: `record` types or `init`-only properties.

### Q: Procedural vs object-oriented programming

| Procedural | Object-oriented |
|---|---|
| Program = sequence of functions acting on data | Program = objects combining data and behaviour |
| Data and functions are separate | Data is encapsulated in objects |
| Top-down design | Bottom-up design |
| Harder to scale and reuse | Reuse through inheritance/composition |
| e.g. C | e.g. C#, Java |
