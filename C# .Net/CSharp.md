# C# Interview Notes

See also: [OOP_and_SOLID.md](../OOP%20&%20Design/OOP_and_SOLID.md) (general OOP theory), [DotNet_Framework.md](DotNet_Framework.md) (CLR, memory, GC).

---

## 1. Types: Struct, Class, Object

### Q: What is a struct?
*Struct vs Class asked at: Rave Technologies*
- Structure types are well suited for modelling mathematical, geometrical and other "atomic" entities in your application.
- A user-defined data type that can have any number of data fields and data members.
- A struct can be initialised with or without the `new` keyword:
  1. Without `new`: all data fields must be initialised, else a compile-time error.
  2. With `new`: uses the default constructor and sets data fields to default values.
- A struct can have a custom constructor, but it must set all the values.
- Can implement interfaces.
- Implicitly sealed.

### Q: What is a class?
- A class is a building block of an application.
- A user-defined data type with data fields and data members.
- Ideally a class should follow the Single Responsibility Principle (SRP).

### Q: What is the difference between a struct and a class?
- https://www.c-sharpcorner.com/UploadFile/yougerthen/what-really-make-difference-between-structures-and-classes/

### Q: What is an object?
- An instance of a class that resides on the managed heap.

### Q: What methods does a class inherit from `Object`?
- **Virtual members**
  1. `bool Equals(object obj)` – generic way of comparing two arbitrary objects for equality.
  2. `void Finalize()` – when overridden, called to free allocated resources before the object is destroyed.
  3. `int GetHashCode()` – returns an int that identifies a specific object instance.
  4. `string ToString()` – returns a string representation in `<namespace>.<type name>` format (fully qualified name).
- **Instance-level members**
  1. `Type GetType()` – gets the meta-information on the type of the current instance.
  2. `object MemberwiseClone()` – returns a member-by-member copy of the current object; often used when cloning.
- **Static members**
  1. `bool Equals(object objA, object objB)` – value-based equality.
  2. `bool ReferenceEquals(object objA, object objB)` – reference-based equality.

### Q: What are the different types of class members?
- Two types: **instance** members and **static** members.

### Q: What is an enum?
- A custom data type of name/value pairs.
- The underlying storage type is `int` by default, and can be controlled:
  ```csharp
  enum EmpType : byte
  {
      Manager = 10,
      Grunt = 1,
      Contractor = 100
  }
  ```
- Limited to `byte, sbyte, short, ushort, int, uint, long, ulong`.

### Q: What are Nullable types?
- A nullable type can represent all the values of its underlying type, plus `null`.
- Helpful when working with relational databases.
- The `?` suffix is shorthand for the generic `System.Nullable<T>` structure.
  1. Check with the `HasValue` property or the `!=` operator.
  2. Get the assigned value with the `Value` property.
- `??` (null-coalescing) operator:
  ```csharp
  // If GetIntFromDatabase() returns null, assign 100.
  int myData = dr.GetIntFromDatabase() ?? 100;
  ```
- https://www.c-sharpcorner.com/uploadfile/prasoonk/getting-started-with-nullable-types-in-C-Sharp/

### Q: Boxing & Unboxing / Value types & Reference types
- Value type → reference type is **boxing**.
- Reference type → value type is **unboxing**.
- https://www.c-sharpcorner.com/article/boxing-and-unboxing/
- Stack vs heap: see [DotNet_Framework.md](DotNet_Framework.md#q-stack-vs-heap)

### Q: What is the `System.Numerics` namespace?
- Defines `BigInteger`, and a structure named `Complex` for modelling mathematically complex numerical data (imaginary units, real data, hyperbolic tangents, …).

---

## 2. Constructors

### Q: What is a constructor?
*Asked at: Visible Alpha*
- A method called when an instance of a class is created, to put that instance in an early state.
- Same name as the class, no return type.
- Using `this(...)` you can call another constructor on instantiation (**constructor chaining**).
- From .NET 4.0 onward, optional arguments can replace traditional constructor chaining.

### Q: Is constructor overloading possible?
- Yes.

### Q: What are the types of constructors?
1. Default / parameterless constructor
2. Parameterised constructor

### Q: What is a static constructor?
- A class may define only a single static constructor, i.e. it cannot be overloaded.
- Takes no access modifier and no parameters.
- Executes exactly once, regardless of how many objects of the type are created.
- The runtime invokes it when it creates an instance of the class, or before the first static member is accessed.
- Executes before any instance-level constructors.
- Important: https://www.codeproject.com/Tips/1157683/Csharp-Inheritance-Interview-Point-of-View

### Q: Constructors in inheritance
- Base class constructors are always called first.
- `: base(...)` calls a parameterised base class constructor.

### Q: Can an abstract class have a constructor?
- Needed only when you must initialise fields of the abstract class before the child class is instantiated.
- Example: a Guid for derived classes (globally unique id).
- Use the `protected` access modifier.

### Q: What are object initializers?
- Syntax to set the early state of an object without a constructor.

---

## 3. Methods & Parameters

### Q: `out` modifier
- Returns a value to the caller; multiple values can be returned this way.
- The method must assign the `out` parameter before exiting, else a compile-time error.
- The `out` parameter need not be initialised before being passed.

### Q: `ref` modifier
- Passes a value type by reference.
- Reference type **passed by reference**: the callee may change the object's state data **and** the object it refers to.
- Reference type **passed by value**: the callee may change the object's state data, **but not** the object it refers to.

### Q: `params` modifier
- Passes a variable number of arguments to a method.
  ```csharp
  static double CalculateAverage(params double[] values) { ... }
  CalculateAverage(4.0, 3.2, 5.7, 64.22, 87.2);
  ```

### Q: Optional parameters
- Must be listed after the non-optional parameters.
- Must have a default value resolvable at compile time.
- Breaking either rule gives a compile-time error.

### Q: Method overloading
- A set of methods in one entity that differ in the number and/or type of parameters are overloaded. *(Note: the original notes also listed return type; return type alone does not distinguish overloads in C#.)*
- Generic methods take overloading to the next level.
- Idea for an article: building an overload alternative with generics and the `params` modifier.

### Q: Extension methods
- Add methods to existing types without creating a derived type, recompiling or modifying the original type.
- A special kind of static method, called as if it were an instance method on the extended type.
- Can be restricted to types that implement a specific interface.
- https://www.c-sharpcorner.com/uploadfile/puranindia/extension-methods-in-C-Sharp-3-0/

### Q: The `checked` keyword
- Handles overflow/underflow conditions that would otherwise not throw exceptions.

---

## 4. Modifiers, Fields & Properties

### Q: Access modifiers
- Types placed directly in a namespace default to `internal`.
- Types and members placed in a type (class or struct) default to `private`.
- In C# nothing is public unless stated.
- Types: `public`, `private`, `protected`, `internal`, `protected internal`.

### Q: `readonly` modifier
- A field initialised only once; can be initialised in a constructor.
- A `static readonly` field can be initialised in a static constructor.

### Q: `const` keyword
- Initialised at declaration; a compile-time constant.
- Implicitly static.
- https://stackoverflow.com/questions/55984/what-is-the-difference-between-const-and-readonly
- https://www.codeproject.com/Tips/803656/Practical-Difference-between-Const-ReadOnly

### Q: Properties
*Property vs normal field asked at: Rave Technologies*
- A class member that encapsulates a getter/setter for accessing a field.
- Auto-implemented properties need no field declaration; the CLR creates it.

### Q: Indexers
- A way to access elements of a class that represents a list of values.
- Declared like a property:
  ```csharp
  public string this[string key]
  {
      get { ... }
      set { ... }
  }
  ```
- Example: `HttpCookie`.

### Q: `sealed` keyword
- On a method: prevents overriding.
- On a class: prevents inheritance.

---

## 5. Inheritance & Polymorphism in C#

### Q: Abstract classes
- Defines common functionality for derived classes, but is never instantiated because it is too general a concept.
- Abstract members have no implementation.
- If a member is abstract, the containing class must be abstract too.
- If a method is `virtual` in a non-abstract class A, class B : A need not override it. To force it, make A abstract.
- Can have non-abstract members.
- Cannot be instantiated.

### Q: Method overriding
- Changing the implementation of an inherited method.
- Default implementation: `virtual`; new implementation: `override`.
- The overriding method can call the base implementation with `base`.

### Q: Member shadowing (`new` keyword)
- If a derived class defines a member identical to one in the base class, it **shadows** the parent's version. Most likely when subclassing a class you did not write (e.g. a third-party package).
- `new` hides the inherited member when you cannot change the parent and mark it `virtual`.
- Can be used with fields, properties, static members and consts.
- The base implementation can still be triggered with an explicit cast.

### Q: Upcasting & downcasting
*(Watch: Mosh, C# Classes/Interfaces/OOP, Part 15)*
- Derived → base is **upcasting**: `Base obj = childObj;`
  - e.g. `StreamReader` takes a `Stream`; `ArrayList` takes `object`.
- Base → derived is **downcasting**: `Child obj = (Child)baseObj;`

### Q: `as` and `is` keywords
- `as` avoids `InvalidCastException` when downcasting (returns `null` instead).
- `is` checks the object type.

---

## 6. Interfaces

### Interfaces and Testability
- A language construct similar to a class, but fundamentally different.
- Used to build loosely coupled architecture.
- Used for extensibility: change the application's behaviour without changing existing classes.
- A class can implement multiple interfaces.
- Interfaces can also contain events and indexers.
- Watch Mosh's *Interfaces and Testability*: P20 Introduction, P21 Testability, P22 Extensibility.

### Q: What is `IEnumerable<T>`?
- `IEnumerable` is the parent interface for all non-generic collections in `System.Collections` (`ArrayList`, `Hashtable`).
- `IEnumerable<T>` is the parent interface for all generic collections in `System.Collections.Generic`.
- It has a `GetEnumerator()` method that returns an `IEnumerator`.
- `IEnumerator` exposes `Current`, `MoveNext()` and `Reset()` to iterate the collection.
  - Without this interface, you can't use `foreach` or LINQ over the class.
```csharp
// Informs the caller that the object's subitems can be enumerated.
public interface IEnumerable
{
    IEnumerator GetEnumerator();
}

// Allows the caller to obtain a container's subitems.
public interface IEnumerator
{
    bool MoveNext();         // Advance the cursor.
    object Current { get; }  // Current item (read-only).
    void Reset();            // Reset the cursor before the first member.
}
```

### Q: `yield` keyword
- Another way to provide custom enumeration on a class: implement `GetEnumerator()` and return items with `yield return`.
```csharp
public IEnumerator GetEnumerator()
{
    foreach (Car c in carArray)
    {
        yield return c;
    }
}
```

### The ICloneable interface
- Lets a custom type return an identical copy of itself.
  ```csharp
  public interface ICloneable
  {
      object Clone();
  }
  ```
- Shallow copy (value types copied, reference types shared — not a true deep copy):
  ```csharp
  public object Clone() => this.MemberwiseClone();
  ```
- Filling the gaps for a deep copy:
  ```csharp
  public object Clone()
  {
      // First get a shallow copy.
      Point newPoint = (Point)this.MemberwiseClone();

      // Then fill in the gaps.
      PointDescription currentDesc = new PointDescription();
      currentDesc.PetName = this.desc.PetName;
      newPoint.desc = currentDesc;
      return newPoint;
  }
  ```

### Q: The `IComparable` interface
- Allows objects to be sorted on a specific key.
  ```csharp
  public interface IComparable
  {
      int CompareTo(object o);
  }

  Array.Sort(customTypes);
  ```

---

## 7. Exceptions

### Q: System vs application exceptions
- **System exceptions** are thrown by the .NET platform.
  - Derive from `System.SystemException`, which derives from `System.Exception`.
  - `SystemException` adds nothing beyond constructors; identify them with an "is-a" check.
- **Application-level exceptions**: custom exceptions derived from `System.ApplicationException`, which also adds only constructors.

### Q: How do you build a custom exception?
(Or simply use the Visual Studio code snippet.) The class:
- Derives from `Exception` / `ApplicationException`.
- Is marked `[System.Serializable]`.
- Defines a default constructor.
- Defines a constructor that sets the inherited `Message` property.
- Defines a constructor to handle inner exceptions.
- Defines a constructor to handle serialisation of your type.

### Q: Processing multiple exceptions
- Order catch blocks from the most specific (most derived) exception type first to the most general (`System.Exception`) last.

### Q: General catch and rethrowing
- **General catch**: a bare `catch { }` block with no exception variable.
- **Rethrowing**: a plain `throw;` inside a catch passes the exception up the call stack.

- Reference: https://www.c-sharpcorner.com/article/exception-handling-in-C-Sharp/

---

## 8. Generics & Collections

### Q: Generics
- Type-safe containers that let the same logic work across different types.
- Better performance: no boxing/unboxing penalty when storing value types.
- Type safe: contain only the type you specify.
- Reduce the need to build custom collection types.
- `<T>` is called a **type parameter** or placeholder.
- A non-generic class can have generic members.
- Only classes, structs, interfaces and delegates can be generic; enums cannot.

**Constraints**

| Constraint | Meaning |
|---|---|
| `where T : struct` | `T` must have `System.ValueType` in its inheritance chain. |
| `where T : class` | `T` must not have `System.ValueType` in its inheritance chain. |
| `where T : new()` | `T` must have a default constructor. Must be listed last. |
| `where T : BaseClass` | `T` must derive from `BaseClass`. |
| `where T : IInterface` | `T` must implement the interface (comma-separate multiple). |

### Q: Collections
- Two kinds: **non-generic** and **generic**.
- `List<T>` is generic; `ArrayList` is non-generic (`.Add`, `.Remove`, `.Contains`, `.Clear`).

**Generic interfaces (`System.Collections.Generic`)**

| Interface | Purpose |
|---|---|
| `ICollection<T>` | Size, enumeration and thread safety for all generic collections. |
| `IComparer<T>` | Compares two objects. |
| `IDictionary<TKey,TValue>` | Key/value pairs. |
| `IEnumerable<T>` | Returns `IEnumerator<T>`. |
| `IEnumerator<T>` | `foreach`-style iteration. |
| `IList<T>` | Add, remove and index items in a sequential list. |
| `ISet<T>` | Base abstraction for sets. |

**Generic classes**

| Class | Implements | Description |
|---|---|---|
| `Dictionary<TKey,TValue>` | `ICollection<T>`, `IDictionary<TKey,TValue>`, `IEnumerable<T>` | Collection of keys and values. |
| `LinkedList<T>` | `ICollection<T>`, `IEnumerable<T>` | Doubly linked list. |
| `List<T>` | `ICollection<T>`, `IEnumerable<T>`, `IList<T>` | Dynamically resizable list. |
| `Queue<T>` | `ICollection`, `IEnumerable<T>` | FIFO list. |
| `SortedDictionary<TKey,TValue>` | `ICollection<T>`, `IDictionary<TKey,TValue>`, `IEnumerable<T>` | Sorted key/value pairs. |
| `SortedSet<T>` | `ICollection<T>`, `IEnumerable<T>`, `ISet<T>` | Sorted, no duplicates. |
| `Stack<T>` | `ICollection`, `IEnumerable<T>` | LIFO list. |

### Q: If your most frequent operation is searching, which collection should you use?
- `HashSet<T>`.

---

## 9. Delegates & Events

### Q: What are delegates?
- A type-safe object that points to a method, or a list of methods.
- Every delegate can call its methods synchronously or asynchronously.
- The compiler generates a sealed class deriving from `System.MulticastDelegate`:
  1. `Invoke()` parameters and return type exactly match the delegate definition.
  2. `BeginInvoke()` takes the delegate's parameters plus `AsyncCallback` and `object`, used for asynchronous invocation.
```csharp
// Pseudo-code only!
public sealed class DelegateName : System.MulticastDelegate
{
    public delegateReturnValue Invoke(allDelegateInputRefAndOutParams);
    public IAsyncResult BeginInvoke(allDelegateInputRefAndOutParams, AsyncCallback cb, object state);
    public delegateReturnValue EndInvoke(allDelegateRefAndOutParams, IAsyncResult result);
}
```
- Generic delegate: `public delegate void MyGenericDelegate<T>(T arg);`
  1. `Action<>` – points to a method taking up to 16 arguments and returning `void`.
  2. `Func<>` – points to a method taking up to 16 arguments with a custom return value.
- https://www.c-sharpcorner.com/UploadFile/f954f5/delegate-in-C-Sharp/

### Q: The `event` keyword
- No need for custom methods to add/remove methods from a delegate's invocation list.
- Two steps: define a delegate type, then declare events in terms of it.
  ```csharp
  public delegate void CarEngineHandler(string msg);
  public event CarEngineHandler Exploded;
  public event CarEngineHandler AboutToBlow;
  ```

---

## 10. More Language Questions

### Q: What happens if two inherited interfaces have the same method name? (Explicit interface implementation)
- If the signatures match, one public method satisfies both.
- To give each its own behaviour, use **explicit interface implementation**: the member is callable only through that interface reference.
```csharp
interface IPrinter { void Print(); }
interface IScanner { void Print(); }

class Device : IPrinter, IScanner
{
    void IPrinter.Print() => Console.WriteLine("Printer");
    void IScanner.Print() => Console.WriteLine("Scanner");
}

((IPrinter)new Device()).Print();   // Printer
```

### Q: `==` vs `Equals()`
- For **reference types**, `==` checks reference equality by default; `Equals()` is virtual and can be overridden for value equality.
- `string` overloads both to compare values.
- For **value types**, `Equals()` compares values (via reflection unless overridden); `==` exists only if the struct defines the operator.
- `==` is resolved at compile time (static type); `Equals()` at runtime (virtual).
- Article: https://www.c-sharpcorner.com/UploadFile/3d39b4/difference-between-operator-and-equals-method-in-C-Sharp/

### Q: The static keyword and helper classes
*Asked at: Rave Technologies*
- A `static` member belongs to the type, not to an instance; one copy is shared.
- A **static class** can't be instantiated or inherited, and contains only static members. Ideal for stateless helpers/utilities (`Math`, `StringHelper`) and extension methods.
- Downsides: hard to mock in unit tests, and shared static state isn't thread-safe.

### Q: What is a lambda expression?
*Asked at: Deloitte*
- An anonymous function written inline: `(parameters) => expression`.
- Can be assigned to delegates (`Func<>`, `Action<>`) or expression trees; used heavily in LINQ.
  ```csharp
  Func<int, int> square = x => x * x;
  var evens = numbers.Where(n => n % 2 == 0);
  ```
- Can capture outer variables (closures).

### Q: Anonymous types
- Read-only, compiler-generated types created with `new { ... }`, usually for LINQ projections.
  ```csharp
  var p = new { Name = "Asha", Age = 30 };
  ```
- Properties are read-only, the type is local to the method, and equality is value-based.

### Q: Named and optional parameters
- **Optional**: give a default value; callers may skip it. `void Log(string msg, int level = 1)`
- **Named**: pass arguments by name, in any order. `Log(level: 2, msg: "Hi")`
- Together they reduce the need for many overloads.

### Q: Building a named iterator
- A method (not `GetEnumerator`) that returns `IEnumerable<T>` and uses `yield return`, so one class can expose several ways to iterate.
  ```csharp
  public IEnumerable<Car> GetTheCars(bool reverse)
  {
      if (reverse)
          for (int i = cars.Length - 1; i >= 0; i--) yield return cars[i];
      else
          foreach (var c in cars) yield return c;
  }
  ```

### Q: Overloading indexer methods
- A class can define several indexers that differ by parameter type/count:
  ```csharp
  public Person this[int index]     { get { ... } }
  public Person this[string name]   { get { ... } }
  public int    this[int row, int col] { get { ... } }   // multi-dimensional
  ```
- Example: `DataTable.Rows[0]["Name"]`.

### Q: Controlling the underlying storage for an enum
- Specify an integral type after a colon: `enum EmpType : byte { ... }`. Saves memory or matches a database/protocol type. See [enum](#q-what-is-an-enum).

### Q: Primitive / non-primitive (value / reference) types — tricky basics
- **Value types** (`int`, `double`, `bool`, `char`, `struct`, `enum`) hold the data directly; assignment copies the value.
- **Reference types** (`class`, `string`, arrays, delegates, `object`) hold a reference; assignment copies the reference.
- Tricky points:
  - `string` is a reference type but **immutable**, so it behaves like a value.
  - Value types can't be `null` unless `Nullable<T>`.
  - Value types inside a class live on the heap with the object.
  - Boxing allocates on the heap and costs performance.
  - `decimal` is 128-bit, base-10: use it for money; `double` has rounding errors (`0.1 + 0.2 != 0.3`).

### Q: String interning (string pool) and memory management for strings
*Asked at: Deloitte*
- Strings are **immutable**; every "modification" creates a new string.
- The CLR keeps an **intern pool**: identical string *literals* share one instance. `String.Intern()` adds runtime strings to it.
- Many concatenations in a loop create lots of garbage, so use `StringBuilder`.

### Q: Why do we need serialisation?
- Converts an object into a storable/transmittable format (JSON, XML, binary) and back again (deserialisation).
- Uses: sending data over a network (Web API, WCF), saving to file/cache/session, passing between processes, deep copying.
- In .NET: `System.Text.Json`, `Newtonsoft.Json`, `XmlSerializer`, `DataContractSerializer`.

---

## 11. More Collections & LINQ

### Q: What do all collection types have in common? Use of collections in the .NET Framework.
*Asked at: Deloitte*
- All implement **`IEnumerable` / `IEnumerable<T>`**, so all support `foreach` and LINQ. Most also implement `ICollection` (`Count`, `CopyTo`, `Add`/`Remove`).
- Use: store and manipulate groups of objects dynamically — lists, lookups, queues, sets, sorting, binding data to UI grids.

### Q: `IEnumerable` vs `IQueryable`

| `IEnumerable<T>` | `IQueryable<T>` |
|---|---|
| `System.Collections.Generic` | `System.Linq` |
| Queries run **in memory** (LINQ to Objects) | Builds an **expression tree** translated to SQL (LINQ to Entities) |
| Filtering after data is loaded | Filtering in the database |
| Good for in-memory collections | Good for remote data, paging, large tables |

### Q: `Hashtable` vs `Dictionary` (HashMap vs HashTable)
*Asked at: Deloitte*

| `Hashtable` | `Dictionary<TKey,TValue>` |
|---|---|
| Non-generic (`object` keys/values) | Generic, type-safe |
| Boxing for value types; slower | No boxing; faster |
| Missing key returns `null` | Missing key throws `KeyNotFoundException` (use `TryGetValue`) |
| Thread-safe for one writer + many readers | Not thread-safe |

- Java: `HashMap` (not synchronised, allows a null key) vs `Hashtable` (synchronised, no nulls). `Vector` vs `ArrayList` is the same idea: `Vector` is synchronised.

### Q: `ArrayList` vs `List<T>`; internal implementation of `ArrayList`
- `ArrayList` is non-generic (stores `object`, boxing, casting); `List<T>` is generic and type-safe. Prefer `List<T>`.
- Internally both wrap an **array**. When it's full, a new array of **double the capacity** is allocated and the items are copied. Add is amortised O(1); insert/remove in the middle is O(n); access by index is O(1).

### Q: Concurrent collections (C# counterpart of Java's ConcurrentHashMap)
- `System.Collections.Concurrent`: `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentStack`, `ConcurrentBag`, `BlockingCollection`.
- `ConcurrentDictionary` uses fine-grained locking (lock striping), so many threads can read/write safely without a global lock.
- Atomic helpers: `GetOrAdd`, `AddOrUpdate`, `TryRemove`.

### Q: What is an array? `Array.CopyTo()` vs `Array.Clone()`
- A fixed-size, contiguous, zero-indexed collection of elements of one type. O(1) access by index.
- `Clone()` creates a **new** array (shallow copy) and returns `object`.
- `CopyTo()` copies the elements into an **existing** destination array, starting at a given index.
- Both are shallow: reference elements are shared.

### Q: Which algorithm does `Array.Sort()` / `List.Sort()` use?
- **Introsort** (since .NET 4.5): quicksort, switching to heapsort when recursion gets too deep and to insertion sort for small partitions. O(n log n) worst case; **not stable**.
- For a stable sort use LINQ `OrderBy`.
- Java's `Collections.sort()` uses **TimSort** (stable).

### Q: Working with `ObservableCollection<T>`
- A collection that raises the `CollectionChanged` event when items are added, removed or moved (implements `INotifyCollectionChanged`).
- Used in WPF/MVVM data binding so the UI refreshes automatically.

### Q: LINQ basics
*Asked at: Deloitte, AQR Capital (complex LINQ queries)*
- **Language Integrated Query**: one query syntax for objects, SQL, XML, etc.
- Query syntax and method syntax:
  ```csharp
  var q1 = from e in employees where e.Salary > 50000 orderby e.Name select e.Name;
  var q2 = employees.Where(e => e.Salary > 50000).OrderBy(e => e.Name).Select(e => e.Name);
  ```
- **Deferred execution**: the query runs when enumerated; `ToList()` / `Count()` force execution.
- Complex queries to practise:
  ```csharp
  // Group + aggregate
  employees.GroupBy(e => e.Dept)
           .Select(g => new { Dept = g.Key, Avg = g.Average(e => e.Salary) });

  // Join
  from e in employees
  join d in departments on e.DeptId equals d.Id
  select new { e.Name, d.Name };

  // Second highest salary
  employees.Select(e => e.Salary).Distinct().OrderByDescending(s => s).Skip(1).First();
  ```

---

## 12. Resources

### Q: `Dispose` vs `Finalize`

| `Dispose()` | `Finalize()` |
|---|---|
| From `IDisposable`; called explicitly or by `using` | Called by the garbage collector |
| Deterministic | Non-deterministic |
| Releases unmanaged resources promptly (files, connections) | Safety net if `Dispose` wasn't called |
| Usually calls `GC.SuppressFinalize(this)` | Slows GC (objects survive an extra cycle) |

---

## Articles
- http://www.yoda.arachsys.com/csharp/
- https://www.c-sharpcorner.com/UploadFile/8ef97c/C-Sharp-net-interview-questions-and-answers/
