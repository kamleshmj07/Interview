# Core Python & OOP Interview Guide

Core Python and OOP only. Libraries and frameworks: [Pandas_NumPy.md](Pandas_NumPy.md), [Django_Flask.md](Django_Flask.md).
General OOP theory and SOLID: [OOP_and_SOLID.md](../OOP%20&%20Design/OOP_and_SOLID.md).

**Study approach**: read a topic → code the example → explain it aloud → practise variations.
**Success metric**: you can explain every concept without notes, with a real code example.

## Contents
1. [Python basics](#1-python-basics)
2. [Data types and collections](#2-data-types-and-collections)
3. [Functions and scope](#3-functions-and-scope)
4. [Decorators](#4-decorators)
5. [Iterators and generators](#5-iterators-and-generators)
6. [OOP basics](#6-oop-basics)
7. [Inheritance and MRO](#7-inheritance-and-mro)
8. [Magic methods](#8-magic-methods)
9. [Properties and descriptors](#9-properties-and-descriptors)
10. [Abstract base classes](#10-abstract-base-classes)
11. [Memory and performance](#11-memory-and-performance)
12. [Files, exceptions and concurrency](#12-files-exceptions-and-concurrency)
13. [Advanced OOP and design patterns](#13-advanced-oop-and-design-patterns)
14. [Coding programs](#14-coding-programs)
15. [Final preparation and references](#15-final-preparation-and-references)

---

## 1. Python Basics

### What is a dynamically typed language?
- Typing refers to type-checking.
- **Strong vs weak**: in a strongly typed language such as Python, `"1" + 2` raises a `TypeError` because there is no implicit conversion (type coercion). Weakly typed JavaScript outputs `"12"`.
- **Static vs dynamic**: static languages check types before execution; dynamic languages check during execution.
- Python checks types at runtime, so it is **dynamically and strongly typed**.

### What are the strengths of Python?
*Asked at: Crimson Interactive*
- Readable syntax and fast development.
- Large standard library and ecosystem (pandas, Django, FastAPI, PySpark, ML libraries).
- Multi-paradigm (procedural, OOP, functional) and cross-platform.
- Easy integration with C/C++ for speed.
- Trade-offs: slower than compiled languages, and the GIL limits CPU-bound threads.

### Python vs C#
*Asked at: Versor*

| Python | C# |
|---|---|
| Dynamically typed | Statically typed |
| Compiled to bytecode, interpreted by the CPython VM | Compiled to IL, then JIT-compiled by the CLR |
| Slower execution, faster to write | Faster execution, more boilerplate |
| GIL limits CPU-bound threads | True multithreading |
| Multiple inheritance | Single class inheritance + interfaces |
| Data, ML, scripting, web APIs | Enterprise apps, Windows, games (Unity) |

### What is PEP 8 and why is it important?
- PEP stands for **Python Enhancement Proposal**: a design document that informs the community or describes a new feature or process.
- **PEP 8** is the style guide for Python code. It keeps code consistent and readable, and open-source projects generally expect it.

### What is the difference between .py and .pyc files?
- `.py` holds source code; `.pyc` holds the compiled **bytecode**.
- `.pyc` files are created for **imported** modules (in `__pycache__`), not for the script you run directly.
- On import, Python uses the `.pyc` if it is up to date; otherwise it recompiles the `.py`. This saves compilation time, not execution time.

### What's the Difference Between `is` and `==`?
- `==` compares **values**
- `is` compares **identity** (same object in memory)

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)  # True (same values)
print(a is b)  # False (different objects)
```

Use `is` only for singletons such as `None`. For mutable objects this matters more: if `a is b`, changing one changes the other; if only `a == b`, they are independent.

### `isinstance()` vs `type()`
- `type(x)` returns the exact class; `type(x) == Parent` is `False` for a child instance.
- `isinstance(x, Parent)` is also `True` for subclasses, and accepts a tuple of types. Prefer it for type checks.

### How do you make big numbers easier to read?
Since Python 3.6, underscores can group digits anywhere in a number literal:
```python
a = 1_00_00          # groups need not be 3 digits
b = 0xbad_c0ffee     # hex
c = 0b0101_0101      # binary
f = 1_000_00.0
```

---

## 2. Data Types and Collections

### Mutable vs Immutable in Python
Mutable: list, dict, set, bytearray, User-defined classes
Immutable: int, float, complex, string, tuple, frozenset, bytes

### What is the difference between a List and a Tuple?
Mutability: Lists are mutable (can be changed); tuples are immutable (cannot be changed after creation).

Performance: Tuples are slightly faster and consume less memory because their size is fixed.

Usage: Lists are generally used for collections of homogenous items (e.g., ['apple', 'banana']). Tuples are often used for heterogenous data structures (e.g., a database record like ('John', 25, 'Engineer')).

### Are tuples always immutable?
A tuple itself is immutable (you cannot add, remove, or replace its elements). However, if a tuple contains a mutable object (like a list), that list can still be modified. The tuple's identity remains the same because it still points to the same memory address of that list.

### What is the difference between Python arrays and lists?
- `array.array` holds elements of **one** data type. It is a thin wrapper around C arrays and uses far less memory.
- A `list` can hold mixed types, but uses more memory.

### What is slicing in Python?
- Taking part of a sequence: `[start : stop : step]`; `stop` is excluded.
- Works on strings, arrays, lists and tuples, e.g. `s[::-1]` reverses a string.

### `list.append()` vs `list.extend()`
- `append(x)` adds `x` as **one** element; `extend(iterable)` adds **each** element.
- For `a = [1]`: `a.append([2, 3])` makes it `[1, [2, 3]]`, while `a.extend([2, 3])` makes it `[1, 2, 3]`.

### What are list, dict and set comprehensions? What are the benefits?
*Asked at: AQR Capital*
- Syntactic sugar to build a list, dict or set from an iterable, with optional filtering.
- Benefits: concise, readable, and usually faster than a `for` loop with `append`.
- Avoid them for complex nested logic or side effects.
```python
squares = [x * x for x in range(5) if x % 2 == 0]   # [0, 4, 16]
lengths = {w: len(w) for w in ["a", "bb"]}          # {'a': 1, 'bb': 2}
```

### How does a Python Dictionary work internally?
Dictionaries are implemented as Hash Tables. When you add a key, Python applies a hash function to the key to calculate an index in an underlying array. This allows for O(1) (constant time) average complexity for lookups, insertions, and deletions.

Since Python 3.7, dictionaries also preserve insertion order.

### What is the difference between `dict.get('key')` and `dict['key']`?
dict['key']: Raises a KeyError if the key does not exist.

dict.get('key'): Returns None (or a default value you provide) if the key is missing, making it safer for handling uncertain data.

### What are hashable objects? Why can't a list be a dictionary key?
- An object is **hashable** if its hash never changes during its lifetime and it can be compared for equality (`__hash__` and `__eq__`).
- A list is mutable: if its contents changed, its hash would change and the dictionary could not find it. So lists are unhashable and raise `TypeError`.
- Use a tuple instead, as long as everything inside it is hashable.

### How do you merge two dictionaries in Python 3.9+?
- `merged = d1 | d2` creates a new dict; `d1 |= d2` updates in place. On duplicate keys, the right side wins.
- Before 3.9: `{**d1, **d2}`.

### What are the main characteristics of a Set?
- Uniqueness: Sets automatically remove duplicate elements.
- Unordered: Sets do not maintain the order of insertion.
- Hash-based: Like dictionaries, sets use hashing for O(1) membership testing (checking if an item exists using the in keyword).
- Mutable: You can add or remove items, but the items themselves must be hashable (immutable).

### What does the `collections` module provide?
**Counter**
- A dict subclass that stores elements as keys and their counts as values. Counts can be positive, zero or negative.
- https://realpython.com/python-counter/
- https://www.digitalocean.com/community/tutorials/python-counter-python-collections-counter

**deque**
- An optimised double-ended queue, for building queues and stacks with fast appends and pops at **both** ends.
- https://realpython.com/python-deque/

Also useful: `defaultdict` (default value for missing keys), `namedtuple` (tuple with named fields), `OrderedDict`, `ChainMap`.

### When should you use a deque instead of a list?
- When you add or remove at the **left** end: `deque.popleft()` is O(1), while `list.pop(0)` is O(n).
- Good for queues, BFS and sliding windows (`deque(maxlen=n)`). Use a list when you need fast access by index.

### Big O reference for list, set/dict and deque

| Operation | list | set / dict (average) | deque |
|---|---|---|---|
| Access by index / key | O(1) | O(1) by key | O(n) in the middle, O(1) at the ends |
| Search (`in`) | O(n) | O(1) | O(n) |
| Append right | O(1) amortised | O(1) insert | O(1) |
| Insert / pop left | O(n) | – | O(1) |
| Insert / delete in middle | O(n) | O(1) delete by key | O(n) |

Set and dict operations degrade to O(n) in the worst case (many hash collisions).

### How do you copy an object? Shallow vs deep copy
- `=` does **not** copy; it binds another name to the same object. Use the `copy` module.
- **Shallow copy** (`copy.copy`): a new outer object, but nested objects are shared.
- **Deep copy** (`copy.deepcopy`): recursively copies nested objects too. It also handles circular references.
- https://www.youtube.com/watch?v=Ezbitv-1paU
```python
import copy
a = [[1], [2]]
shallow, deep = copy.copy(a), copy.deepcopy(a)
a[0].append(9)
print(shallow)  # [[1, 9], [2]]
print(deep)     # [[1], [2]]
```

### What is string interning, and how does it relate to immutability?
- Python keeps one copy of some strings (identifiers, many literals) and reuses it, saving memory and making comparisons faster.
- It is safe only because strings are **immutable**: nobody can change the shared object.
- `sys.intern(s)` interns a string explicitly. Never rely on `is` to compare strings.

### What is pickling and unpickling?
- **Pickling** serialises a Python object into a byte stream: `pickle.dump()` to a file, `pickle.dumps()` to bytes.
- **Unpickling** rebuilds the object: `pickle.load()` / `pickle.loads()`.
- Pickle tracks objects it has already serialised, and its format is portable across Python versions. Not everything can be pickled (e.g. lambdas, open files).
- **Security**: never unpickle untrusted data; it can run arbitrary code. Use JSON for data exchange.
- `marshal` is a more primitive module that exists mainly to support `.pyc` files.

---

## 3. Functions and Scope

### How are arguments passed in Python?
- By **object reference** ("call by sharing"): the function receives a reference to the same object.
- Mutating the object is visible to the caller; rebinding the parameter name is not.

### What do `*args` and `**kwargs` mean?
- `*args` collects extra **positional** arguments into a tuple.
- `**kwargs` collects extra **keyword** arguments into a dictionary.
- Only the `*` / `**` matter; the names are conventions.
```python
def multiply(a, b, *args):
    result = a * b
    for num in args:
        result *= num
    return result

print(multiply(1, 2, 3, 4, 5))  # 120

def tell_arguments(**kwargs):
    for key, value in kwargs.items():
        print(key + ": " + value)

tell_arguments(arg1="argument 1", arg2="argument 2")
# arg1: argument 1
# arg2: argument 2
```

### Why should you avoid using mutable default arguments in functions?
In Python, default arguments are evaluated only once at the time the function is defined, not every time it is called. If you use a mutable object (like a list) as a default, that same list is shared across every call to the function.

Solution: Use None as the default and initialize the list inside the function.

```python
def add_item(item, target=[]):
    target.append(item)
    return target

print(add_item(1)) # [1]
print(add_item(2)) # [1, 2] - The list persisted!
```

### What is a lambda? Why is it used?
- An anonymous function with any number of arguments but a **single expression**. Used for short, throwaway functions, e.g. `sorted(items, key=lambda x: x[1])`.
```python
mul = lambda a, b: a * b
print(mul(2, 5))        # 10

def my_wrapper(n):
    return lambda a: a * n

mul_five = my_wrapper(5)
print(mul_five(2))      # 10
```

### What are map, filter and reduce?
- `map(func, seq)` applies the function to every item.
- `filter(func, seq)` keeps items for which the function returns true.
- `reduce(func, seq)` (from `functools`) combines all items into a single value.
- In Python 3, `map` and `filter` return lazy **iterators**, not lists; wrap them in `list()` if needed.
- https://www.youtube.com/watch?v=cKlnR-CB3tk
```python
from functools import reduce
nums = [1, 2, 3, 4]
print(list(map(lambda x: x * 2, nums)))         # [2, 4, 6, 8]
print(list(filter(lambda x: x % 2 == 0, nums))) # [2, 4]
print(reduce(lambda a, b: a + b, nums))         # 10
```

### What are first-class objects?
In Python, functions are first-class objects, so you can:
1. Treat a function as an instance of the `object` type.
2. Store it in a variable.
3. Pass it as a parameter to another function.
4. Return it from a function.
5. Store it in data structures such as lists and dicts.

### What is the LEGB rule? `global` vs `nonlocal`
- Python looks up names in this order: **L**ocal → **E**nclosing function → **G**lobal (module) → **B**uilt-in.
- `global x` lets a function rebind a module-level variable.
- `nonlocal x` lets a nested function rebind a variable of the enclosing function.

### What is a Closure in Python?
A closure is a function object that "remembers" values in its enclosing lexical scope even if that scope is no longer active.

For a closure to exist, three things must happen:
- There must be a nested function (a function inside a function).
- The nested function must refer to a variable defined in the enclosing function.
- The enclosing function must return the nested function.

```python
def counter():
    count = 0
    def increment():
        nonlocal count  # Allows modification of 'count'
        count += 1
        return count
    return increment

c = counter()
print(c()) # 1
print(c()) # 2
```

### What is the nonlocal keyword used for in a closure?
By default, variables in the outer scope are read-only within the nested function. If you try to modify an outer variable, Python treats it as a new local variable. The nonlocal keyword allows the nested function to modify a variable in the outer (enclosing) scope.

---

## 4. Decorators

Practice: [03_Python_decorators_Exercises.md](03_Python_decorators_Exercises.md)

### What is a Decorator?
A decorator is a design pattern that allows you to add new functionality to an existing object (usually a function or class) without modifying its structure. In Python, decorators are usually implemented as closures that take a function as an argument and return a "wrapped" version of that function.

- Written as `@decorator_name` above the function; applied once, when the function is **defined**.
- Built-in examples: `@staticmethod`, `@classmethod`, `@property`.
- https://realpython.com/primer-on-python-decorators/

### Implement a decorator in Python
*Asked at: AQR Capital*

A timer decorator, also a very common interview task:
```python
import functools
import time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__} took {time.perf_counter() - start:.4f}s")
    return wrapper

@timer
def add(a, b):
    return a + b

print(add(2, 3))  # 5
```

### Why use `functools.wraps`?
- Without it, the decorated function loses its identity: `__name__` and `__doc__` become those of the wrapper. `wraps` copies the metadata, which helps debugging, documentation and introspection.

### How do you write a decorator that accepts arguments?
To pass arguments to a decorator (e.g., @repeat(times=3)), you need three levels of nested functions:

- The outermost function accepts the decorator arguments.
- The middle function accepts the function to be decorated.
- The innermost function (the wrapper) handles the actual logic and arguments of the original function.

```python
import functools

def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def greet():
    print("Hi")

greet()  # prints Hi three times
```

### Can you apply multiple decorators to a single function?
Yes. This is called "chaining" or "stacking" decorators. They are applied from the bottom up (closest to the function first).

### How do you create a class-based decorator using `__call__`?
Useful when the decorator needs to keep state:
```python
import functools

class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.func(*args, **kwargs)

@CountCalls
def hello():
    return "hello"

hello(); hello()
print(hello.count)  # 2
```

---

## 5. Iterators and Generators

Practice: [04_Python_iterables_Exercises.md](04_Python_iterables_Exercises.md)

### What is the difference between an Iterable and an Iterator?
Iterable: An object capable of returning its members one at a time. It must implement the __iter__ method, which returns an iterator. Examples: list, str, tuple.

Iterator: An object representing a stream of data. it implements __next__, which returns the next item in the sequence, and __iter__, which returns the iterator object itself.

### Implement an iterator in Python
*Asked at: AQR Capital*

A reverse version of `range()` that never builds a list:
```python
class ReverseRange:
    def __init__(self, start, stop):
        self.current = start
        self.stop = stop

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= self.stop:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

print(list(ReverseRange(5, 0)))  # [5, 4, 3, 2, 1]
```

### What is a Generator, and how does it differ from a normal function?
A generator is a special type of iterator defined using a function. Instead of the return keyword, it uses yield. When a normal function is called, it executes from the first line to the return and terminates. When a generator is called, it returns a generator object without immediately executing. Each time next() is called on the generator, it runs until it hits yield, "pauses" its state, and returns the value.

- https://www.geeksforgeeks.org/generators-in-python/

### Why would you use a Generator instead of a List?
The primary reason is Memory Efficiency.
A List stores all its elements in memory (eager evaluation).

A Generator produces items one at a time only when requested (lazy evaluation). If you are processing a file with 10 million lines, a list would likely crash your memory, while a generator would only hold one line at a time.

### What is the purpose of the yield keyword?
yield is used to turn a function into a generator. It does two things:

It provides a value to the caller (like return).

It suspends the function's execution and saves all local variables and the instruction pointer. When next() is called again, the function resumes exactly where it left off.

### What happens when a generator or iterator runs out of items?
- `next()` raises `StopIteration`. A `for` loop catches it and ends quietly. `next(it, default)` returns the default instead.

### What are generator expressions?
- Like a list comprehension but with parentheses, and lazy: `total = sum(x * x for x in range(1_000_000))`. It never holds all the values in memory.

### What is `yield from` used for?
- Delegates to another iterable or generator, instead of looping and yielding each item. It also passes through `send()` and the sub-generator's return value.
```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]]])))  # [1, 2, 3, 4]
```

### Can you restart a generator?
- No. Once exhausted it stays exhausted. Call the generator function again to get a new one, or write a class whose `__iter__` returns a fresh iterator each time.

---

## 6. OOP Basics

Practice: [01_Python_OOP_Exercises.md](01_Python_OOP_Exercises.md)

### What is OOP and its 4 principles?
Object-Oriented Programming (OOP) is a programming "paradigm" or style that organizes software design around objects and its associated behaviours. The 4 principles are Encapsulation, Inheritance, Polymorphism, Abstraction.

- **Encapsulation**: This is the practice of keeping attributes and the behaviour bundled together inside a single unit i.e., the object. It also involves "hiding" the internal state of the object.
- **Inheritance**: Inheritance allows one class (a "child") to adopt the attributes and methods of another class (a "parent"). This helps avoid repeating code and promotes reusability of code.
- **Polymorphism**: In Polymorphism, the design allows different behavior/form in different classes under same representation.
- **Abstraction**: Abstraction is about hiding complex implementation details and only showing the necessary features of an object. It reduces complexity by letting you focus on what an object does rather than how it does it.

### Share some of your implementations of OOP concepts
Prepare a short story from your own project. Example structure:
- **Encapsulation**: a `Config` class validates settings through properties.
- **Inheritance / abstraction**: an abstract `BaseExtractor` with an `extract()` method.
- **Polymorphism**: `CsvExtractor` and `ApiExtractor` are used by the same pipeline code.

### Difference between class and object
A class is a logical entity; an abstraction. An object is a physical entity that exists in memory at runtime.

### `__init__()` constructor
It is the initializer for a class's new instances and is automatically called after an object has been created. It is commonly referred as "Constructor".

### `self` keyword and how it works
`self` refers to the current instance (object) of the class.

### What is `__del__`?
- The finaliser (often called the destructor), run when the object is about to be destroyed.
- `del obj` only removes one reference; `__del__` runs when the **last** reference is gone, and its timing is not guaranteed.
- For cleanup, prefer a context manager (`with`), or `weakref.finalize`, which registers a cleanup callback for when an object is garbage collected.

### What are public, protected and private attributes?
- **Global variables** are defined at module level; use the `global` keyword to rebind them inside a function.
- **Protected** (`_name`): a convention only. Still accessible from outside, but you shouldn't.
- **Private** (`__name`): triggers **name mangling**. Direct access from outside raises `AttributeError`.

### What is name mangling?
- Inside a class, `__balance` is renamed to `_ClassName__balance`, which avoids accidental clashes in subclasses.
- It is not real security: `obj._ClassName__balance` still works.

### What is the difference between an Instance Variable and a Class Variable?
Instance Variables: Are unique to each instance of a class. They are defined inside methods (usually __init__) using self.variable_name. Changing the variable in one instance does not affect others.

Class Variables: Are shared by all instances of a class. They are defined directly inside the class body (outside any methods). Changing a class variable affects every instance that hasn't overridden it.

A class variable is Python's equivalent of a **static variable**: https://www.scaler.com/topics/static-variable-in-python/

### What happens if you try to modify a Class Variable through an Instance?
This is a common "trick" question. If you use `instance.class_variable = value`, Python doesn't change the class variable. Instead, it creates a new instance variable with the same name that "shadows" (hides) the class variable for that specific instance. To change the actual class variable for everyone, you must use `ClassName.variable_name`.

### When should you use a Class Variable?
Class variables are best for:

- Constants: Values that should be the same for all objects (e.g., MAX_SPEED).
- Shared State: Tracking data across all instances, such as a counter for how many objects of that class have been created.
- Default Values: Providing a default that can be overridden by specific instances if needed.

### How do you track the number of instances created for a class?
```python
class User:
    count = 0

    def __init__(self):
        User.count += 1   # not self.count, which would create an instance variable

User(); User()
print(User.count)  # 2
```

### How does the __dict__ attribute differ between a class and its instance?
- instance.__dict__ contains only the data specific to that object (instance variables).

- Class.__dict__ contains class variables, methods, and metadata (like docstrings). This separation is why class variables are memory-efficient; the data is stored once in the class object rather than being duplicated in every single instance.

### What's the Difference Between Class and Static Methods?
The primary difference lies in bound data: a class method is bound to the class itself, while a static method is not bound to the class or the instance.
- **Instance method**: `def method(self)` - It has access to instance data
- **Class method**: `@classmethod def method(cls)` - It has access to the class's state and can modify it, which affects all instances of that class.
- **Static method**: `@staticmethod def method()` - It behaves like a plain function that lives inside the class's namespace. It is used when a function is logically related to the class but doesn't need to access any internal class data.

- https://www.scaler.com/topics/static-method-in-python/

A typical use of class methods is an **alternative constructor**:
```python
class Date:
    def __init__(self, y, m, d):
        self.y, self.m, self.d = y, m, d

    @classmethod
    def from_string(cls, text):       # alternative constructor
        return cls(*map(int, text.split("-")))

    @staticmethod
    def is_valid_month(m):            # helper; needs no class data
        return 1 <= m <= 12

print(Date.from_string("2026-12-20").y)  # 2026
print(Date.is_valid_month(13))           # False
```

### What is duck typing?
- "If it walks like a duck and quacks like a duck, it's a duck." Python cares about what an object **can do**, not its type.
- Any object with a `read()` method can be used where a file is expected.

### What is monkey patching?
- Changing the behaviour of a class, module or object at runtime, after it has been defined.
- Handy for mocking in tests (`unittest.mock.patch`); risky in production because it hides where behaviour comes from.
```python
class Dog:
    def speak(self):
        return "Woof"

Dog.speak = lambda self: "Meow"
print(Dog().speak())  # Meow
```

---

## 7. Inheritance and MRO

### What are the types of inheritance in Python?
*Asked at: Versor*

Inheritance lets one class derive the properties of another.
1. **Single**: a child derives from one parent.
2. **Multilevel**: A → B → C; A is the grandparent of C.
3. **Multiple**: a child derives from more than one parent.
4. **Hierarchical**: one parent has several children.

### `super()` function
The `super()` function returns a proxy that calls methods of the next class in the MRO (usually the parent). It does not create a separate parent object.
```python
class Robot:
    def __init__(self, name):
        self.name = name
        print(f"Robot {self.name} initialized.")

    def say_hello(self):
        print(f"Hello, I am {self.name}.")

class CleaningRobot(Robot):
    def __init__(self, name, battery_life):
        # Use super() to call the Parent's __init__ method
        super().__init__(name)
        
        # Add a new attribute specific to CleaningRobot
        self.battery_life = battery_life
        print(f"CleaningRobot {self.name} is ready with {self.battery_life}% battery.")

# Creating an instance
my_bot = CleaningRobot("Wall-E", 95)
my_bot.say_hello()

```
`super()` can also extend the functionality of any method from the parent class.

```python
class Bird:
    def fly(self):
        print("The bird flaps its wings.")

class Eagle(Bird):
    def fly(self):
        # Call the parent behavior first
        super().fly()
        # Add specific behavior
        print("The eagle soars high in the clouds!")

hawk = Eagle()
hawk.fly()
```

`super()` also supports  **dependency injection**  and more advanced patterns where the parent class might change dynamically.

```python
class MainWriter:
    def write(self, text):
        print(f"Here I write: {text}")

class UppercaseMixin:
    def write(self, text):
        # super() here acts like a placeholder. 
        # It will refer to whatever class is next in the MRO.
        super().write(text.upper())

class BoldMixin:
    def write(self, text):
        super().write(f"**{text}**")


# Scenario A: Just a normal writer
class NormalWriter(MainWriter):
    pass

# Scenario B: A writer that bolds and then uppercases
# MRO: [BoldUpperWriter -> BoldMixin -> UppercaseMixin -> MainWriter]
class BoldUpperWriter(BoldMixin, UppercaseMixin, MainWriter):
    pass

# Scenario C: Just an uppercase writer
# MRO: [OnlyUpperWriter -> UppercaseMixin -> MainWriter]
class OnlyUpperWriter(UppercaseMixin, MainWriter):
    pass

# Test them out
writer_obj_1 = BoldUpperWriter()
writer_obj_1.write("hello") # Output: Here I write: **HELLO**

writer_obj_2 = OnlyUpperWriter()
writer_obj_2.write("hello") # Output: Here I write: HELLO
```

### How do you access parent members in the child class?
1. By **parent class name**, as below.
2. With **`super()`** (preferred, because it follows the MRO): replace the marked line with `super().__init__(name)`.
```python
class Parent:
    def __init__(self, name):
        self.name = name

class Child(Parent):
    def __init__(self, name, age):
        Parent.__init__(self, name)   # explicit parent call
        self.age = age

obj = Child("Asha", 6)
print(obj.name, obj.age)  # Asha 6
```

### How do you check if a class is a child of another class?
- `issubclass(Child, Parent)` → `True`; `issubclass(Parent, Child)` → `False`.
- For objects, use `isinstance(obj, Parent)`.

### Method overriding and method overloading
- **Overriding**: the child redefines a parent method with the same name; call the parent's version with `super()`.
- **Overloading**: Python has no signature-based overloading; a later definition replaces the earlier one. Use default arguments, `*args`, or `functools.singledispatch`.
```python
def area(length, breadth=None):
    return length ** 2 if breadth is None else length * breadth

print(area(4), area(4, 5))  # 16 20
```

### What is the diamond problem? How does the MRO solve it?
- **Method Resolution Order (MRO)** is the order in which Python searches classes for a method or attribute.
- **Diamond**: B and C inherit from A, and D inherits from both B and C. If B and C both override `demo()`, which one does D use?
- Python uses **C3 linearisation**: children before parents, and parents in the order listed. For `class D(B, C)` the order is **D → B → C → A**, so B's `demo()` wins. (Plain depth-first search would visit A before C; only old Python 2 classes did that.)
- `class D(A, B, C)` fails with `TypeError: Cannot create a consistent method resolution order (MRO)`, because A would come before its own children. `class D(B, C, A)` works.
```python
class A:
    def demo(self): return "A"
class B(A):
    def demo(self): return "B"
class C(A):
    def demo(self): return "C"
class D(B, C):
    pass

print(D().demo())                          # B
print([k.__name__ for k in D.__mro__])     # ['D', 'B', 'C', 'A', 'object']
```

### What is the Method Resolution Order (MRO) in relation to variables?
When you access an attribute (e.g., obj.attr), Python follows a specific search order:

- Look in the Instance dictionary (obj.__dict__).
- If not found, look in the Class dictionary (Class.__dict__).
- If not found, look through the Parent Classes (following the MRO).
- If still not found, trigger __getattr__.

Exception: data descriptors on the class, such as properties, take priority over the instance dictionary.

---

## 8. Magic Methods

### What are "Magic Methods" in Python, and why are they used?
Magic methods are methods that emulate built-in behaviours (e.g., __init__, __str__).
- They are invoked internally by the Python interpreter to perform specific operations associated with Python syntax.
- They can be used for operator overloading to allow objects to interact non traditionally with Python's built-in syntax (+, >, <, >=, <=).

- Examples: `__add__()`, `__abs__()`, `__round__()`, `__floor__()`, `__str__()`, `__trunc__()`, `__lshift__()`.
- `number + 5` is evaluated through `number.__add__(5)`. Use the operator rather than calling the dunder directly: it is clearer and also handles fallbacks such as `__radd__`.

### What is the difference between `__init__` and `__new__`?
`__new__`: It creates and returns a new instance. It is rarely overridden unless you are working with immutable types (like int or str) or meta-programming. (example: creating a string class that always forces lowercase before the object even exists.)

`__init__`: It is called after the instance has been created by `__new__`. It populates the object with attributes.

Think of `__new__` as architect who is building the house and `__init__` as interior decorator who gives attribute and character to the house.

```python
class LowercaseString(str):
    def __new__(cls, value):
        # 1. Force the value to lowercase before creation
        lower_value = str(value).lower()

        # 2. Call the parent (str) __new__ to actually create the object
        # We pass the modified 'lower_value' instead of the original 'value'
        return super().__new__(cls, lower_value)

# Test it out
my_string = LowercaseString("HELLO World! 123")

print(my_string)         # Output: hello world! 123
print(type(my_string))   # Output: <class '__main__.LowercaseString'>
print(my_string.upper()) # Output: HELLO WORLD! 123 (Normal methods still work)
```

### How do `__str__` and `__repr__` differ?
Both return a string representation of an object, but they serve different purposes:

`__str__`: Aimed at the end-user. It should be readable and "informal." (Triggered by print() or str()).

`__repr__`: Aimed at developers. It should be unambiguous and, if possible, look like the Python code used to create the object. (Triggered by typing the variable in a shell or repr()).

Note: If `__str__` is not defined, Python will fall back to using `__repr__`.
```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year

    def __str__(self):
        # What the user sees
        return f"{self.year} {self.brand} {self.model}"

    def __repr__(self):
        # What the developer needs to recreate the object
        return f"Car(brand='{self.brand}', model='{self.model}', year={self.year})"

# Let's create an object
my_car = Car("Toyota", "Corolla", 2022)

# This calls __str__
print(str(my_car))   # Output: 2022 Toyota Corolla
print(my_car)        # Output: 2022 Toyota Corolla (print calls str by default)

# This calls __repr__
print(repr(my_car))  # Output: Car(brand='Toyota', model='Corolla', year=2022)
```

### Which magic method would you use to make an object "callable" like a function?
You use the `__call__` method. When this method is defined in a class, you can instantiate the class and then "call" that instance using parentheses.

```python
class Greeter:
    def __call__(self, name):
        return f"Hello, {name}!"

greet = Greeter()
print(greet("Alice")) # Works like a function
```

### What is the `with` statement designed for?
- Managing resources such as files, locks and database connections: setup and cleanup happen automatically, **even if an exception occurs**. It replaces `try` / `finally` boilerplate.

### How do you implement the "Context Manager" protocol (the with statement) in a class?
To make a class compatible with the with statement, you must implement:

`__enter__`: Executed when the execution flow enters the context. It usually returns the resource (like a file or a database connection).

`__exit__`: Executed when the flow leaves the context. It handles teardown logic, such as closing a file or releasing a lock, even if an exception occurred.

```python
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None

    def __enter__(self):
        print(f"--- Opening {self.filename} ---")
        self.file = open(self.filename, self.mode)
        return self.file  # This is what 'f' becomes in 'with ... as f'

    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"--- Closing {self.filename} ---")
        if self.file:
            self.file.close()
        # If an error occurred, exc_type will not be None
        if exc_type:
            print(f"An error occurred: {exc_val}")
        return False  # Let exceptions propagate; True would suppress them

# Using the context manager
with FileManager("test.txt", "w") as f:
    f.write("Hello, World!")
    print("Writing data...")

print("Done!")
```

#### The `__exit__` Parameters

The three arguments in `__exit__` are used to handle errors:

-   `exc_type`: The class of the exception (e.g., `ZeroDivisionError`).
-   `exc_val`: The instance of the exception (the error message).
-   `exc_tb`: The traceback object (the line numbers where it failed).

If `__exit__` returns `True`, Python swallows the error. If it returns `False` (the default), the error continues to bubble up.

### What are the magic methods for operator overloading?
Python maps standard operators to specific dunder methods. Common examples include:

**Arithmetic**
- `__add__` (+)
- `__sub__` (-)
- `__mul__` (*)
- `__truediv__` (/)

**Comparison**
- `__eq__` (==)
- `__lt__` (<)
- `__gt__` (>)
- `__ne__` (!=)

**Augmented Assignment**
- `__iadd__` (+=)
- `__isub__` (-=)

### How can you make a custom object behave like a container (list or dictionary)?
To implement container-like behavior, you use the following:

`__len__`: To support len(obj).

`__getitem__`: To support indexing/key lookup obj[key].

`__setitem__`: To support assignment obj[key] = value.

`__delitem__`: To support deleting items del obj[key].

`__iter__`: To support iteration (e.g., in a for loop).

---

## 9. Properties and Descriptors

### Properties and `@property` decorator
The `@property` decorator is a built-in way to implement getters and setters. It allows you to transform a method into a read-only attribute or add validation logic when a value is assigned.
The `@property` decorator is used to define "managed attributes." It allows you to define a method that can be accessed like a standard instance variable (without parentheses).

It is primarily used for:
- Encapsulation: Protecting data by adding validation logic.
- Computed Attributes: Calculating a value on the fly rather than storing it.
- Backwards Compatibility: Changing an attribute's implementation without changing the public API of the class.

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        """The Getter"""
        return self._radius

    @radius.setter
    def radius(self, value):
        """The Setter with validation"""
        if value < 0:
            raise ValueError("Radius cannot be negative")
        self._radius = value

    @radius.deleter
    def radius(self):
        """The Deleter"""
        del self._radius
```

### What is the difference between a Property and a regular Attribute?
Attributes: Store data directly in the object's __dict__. Accessing them is a simple memory lookup.

Properties: Act as "virtual" attributes. When you access a property, Python executes a specific method. This allows for logic (like logging or range checking) to occur automatically during access or assignment.

```python
class User:
    def __init__(self, age):
        self._age = age # Actual data stored here

    @property
    def age(self):
        print("Someone is checking the age!")
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Age cannot be negative!")
        self._age = value
```

### Why is using `@property` preferred over traditional `get_attr()` and `set_attr()` methods?
Python follows the principle that "Uniform Access" is better. In languages like Java, you must use getAge(). In Python, you start with a simple attribute person.age.

If you later need to add validation, you can turn it into a `@property` without changing the code that uses the class (i.e., the user still writes person.age = 30 instead of switching to person.set_age(30)). This prevents "breaking changes" in your codebase.

### Can a property be "Read-Only"?
Yes. If you define a method with the `@property` decorator but do not provide a corresponding `@property_name.setter`, the attribute becomes read-only. Any attempt to assign a value to it will raise an `AttributeError`.

### How do properties protect a "private" variable from accidental changes?
- Store the value in `_balance` and expose `balance` as a property. With no setter it can't be reassigned by mistake; with a setter, every change goes through validation.

### What are "Computed Properties"?
These are properties that don't necessarily store a value in an instance variable but calculate it based on other attributes.

```python
class Square:
    def __init__(self, side):
        self.side = side

    @property
    def area(self):
        return self.side ** 2  # Computed on the fly
```

If the calculation is expensive, `functools.cached_property` computes it once and stores the result.

### How does the `@property` decorator relate to Descriptors?
The `@property` decorator is actually a convenient "shortcut" for creating a Data Descriptor. Under the hood, Python's property mechanism uses the descriptor protocol (__get__, __set__, and __delete__ methods) to intercept attribute access.

### Explain the descriptor protocol in more detail
- A descriptor is an object, stored as a **class attribute**, that defines `__get__`, `__set__` or `__delete__`.
- **Data descriptor** (has `__set__` or `__delete__`): takes priority over the instance `__dict__`.
- **Non-data descriptor** (only `__get__`, e.g. functions): the instance `__dict__` wins.
- `__set_name__` tells the descriptor which attribute name it was assigned to.
- Properties, methods, `classmethod` and `staticmethod` are all built on descriptors. Main benefit: reusable validation.
- https://realpython.com/python-descriptors/#what-are-python-descriptors
```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name

    def __get__(self, obj, owner=None):
        return self if obj is None else getattr(obj, self.name)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()      # reusable on any attribute
    quantity = Positive()

    def __init__(self, price, quantity):
        self.price, self.quantity = price, quantity

print(Product(10, 2).price)  # 10
```

---

## 10. Abstract Base Classes

### What is an Abstract Base Class (ABC)?
An ABC is a class that cannot be instantiated on its own. Its primary purpose is to define a common interface (a set of methods and properties) that all its subclasses must follow. In Python, you create an ABC by inheriting from `abc.ABC` and using the `@abstractmethod` decorator.

### Why use ABCs instead of regular inheritance?
Regular inheritance allows you to override methods, but it doesn't force you to. ABCs provide a way to enforce a contract. If a subclass fails to implement even one `@abstractmethod`, Python will raise a TypeError the moment you try to create an instance of that subclass.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Square(Shape):
    def __init__(self, side):
        self.side = side
    
    def area(self): # Must implement this!
        return self.side ** 2
```

### Can an Abstract Method have code in it?
Yes! This is a common misconception. An abstract method can have a body. Subclasses are still required to override it, but they can call the parent's implementation using `super().method_name()`. This is useful for providing common setup logic.

```python
from abc import ABC, abstractmethod

class Report(ABC):
    @abstractmethod
    def build(self):
        return ["common header"]

class SalesReport(Report):
    def build(self):
        return super().build() + ["sales data"]

print(SalesReport().build())  # ['common header', 'sales data']
```

### Design a PaymentProcessor ABC. What happens if a subclass forgets `process_payment`?
```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):
    @abstractmethod
    def process_payment(self, amount): ...

class CreditCardProcessor(PaymentProcessor):
    def process_payment(self, amount):
        return f"Charged {amount} to card"

class BrokenProcessor(PaymentProcessor):
    pass

print(CreditCardProcessor().process_payment(100))
try:
    BrokenProcessor()
except TypeError as e:
    print(e)   # Can't instantiate abstract class BrokenProcessor ...
```
- Defining the subclass is fine; the `TypeError` comes when you **instantiate** it.

### What is the difference between an ABC and an interface (like in Java)?
- A Java interface is mainly a contract, and a class can implement many.
- A Python ABC can also hold state, constructors and concrete methods, and multiple inheritance lets a class use several.
- For structural typing without inheritance, use `typing.Protocol`.

### What are "Virtual Subclasses" (the register method)?
Python allows you to register a class as a "virtual subclass" of an ABC, even if it doesn't inherit from it. This is useful for third-party classes that follow the required interface but you cannot change their source code to add inheritance.

```python
from abc import ABC

class Shape(ABC): ...
class MyCustomObject: ...

Shape.register(MyCustomObject)
print(issubclass(MyCustomObject, Shape))  # True
```

Note: Python does not check that the registered class really implements the methods.

### What are the ABCs in `collections.abc`?
- Ready-made container interfaces: `Iterable`, `Iterator`, `Sized`, `Container`, `Collection`, `Sequence`, `MutableSequence`, `Set`, `Mapping`, `MutableMapping`, `Hashable`, `Callable`.
- Use them for `isinstance` checks or as base classes: implement a few methods and get the rest free. For example, `Mapping` needs only `__getitem__`, `__iter__` and `__len__`, and supplies `get`, `keys`, `items`, etc.

---

## 11. Memory and Performance

### Explain Memory Management in Python
It is an automated process that handles how memory is allocated for objects and reclaimed when they are no longer needed.

Python uses a private heap space and two primary mechanisms: Reference Counting and Generational Garbage Collection.

- Objects have reference count; when it reaches 0, memory is freed
- Garbage collector handles circular references using generational algorithm
- Objects divided into 3 generations; younger objects checked more frequently

- All objects live in a private heap managed by the **Python Memory Manager**; programmers do not access it directly.

### Reference counting vs garbage collection. What about circular references?
- **Reference counting** frees an object as soon as its count reaches 0. `sys.getrefcount(x)` shows the count.
- **Circular references** (A refers to B, B refers to A) never reach 0. The cyclic **garbage collector** finds and frees these groups; run it manually with `gc.collect()`.
- The collector is **generational**: most objects die young, so new objects are checked more often than long-lived ones.

### What are weak references?
- A reference that does **not** increase the reference count, so it does not keep the object alive.
- Used for caches (`WeakValueDictionary`), observers, and child → parent links that would otherwise form a cycle.
```python
import weakref

class Node: pass

n = Node()
ref = weakref.ref(n)
print(ref() is n)   # True
del n
print(ref())        # None (freed at once in CPython)
```

### What is the `__slots__` magic attribute?
While technically an attribute rather than a method, `__slots__` tells Python not to use a dynamic dictionary (`__dict__`) to store instance attributes. Instead, it allocates a fixed amount of space for a static set of attributes. This significantly reduces memory usage and slightly speeds up attribute access for classes with many instances. The class is called The Slotted Class.

```python
class SlottedPlayer:
    # Python will now reserve space ONLY for these two variables
    __slots__ = ['name', 'level']

    def __init__(self, name, level):
        self.name = name
        self.level = level

p2 = SlottedPlayer("Bob", 5)

# Attempting to add a new attribute will crash!
try:
    p2.health = 100
except AttributeError as e:
    print(f"Error: {e}") 
    # Output: 'SlottedPlayer' object has no attribute 'health'
```

### How do you profile and optimise Python code?
- **Measure first**: `timeit` for snippets, `cProfile` for functions, `tracemalloc` for memory.
- **Speed**: choose the right data structure (set/dict lookups), use built-ins and comprehensions, join strings with `"".join()`, cache with `functools.lru_cache`, vectorise with NumPy.
- **Memory**: generators instead of lists, `__slots__` for many small objects, `array` / NumPy for numeric data, process files in chunks.

---

## 12. Files, Exceptions and Concurrency

### File I/O operations
- Modes: `r` read, `w` write (overwrites), `a` append, `x` create (fails if it exists), `b` binary, `+` read and write.
- `read()` returns everything, `readline()` one line, `readlines()` a list. Looping over the file object is the memory-efficient way for large files.
```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("line 1\nline 2\n")

with open("notes.txt", encoding="utf-8") as f:
    for line in f:          # one line at a time
        print(line.strip())
```

### What is the Global Interpreter Lock (GIL)?
- A mutex in CPython that lets only **one thread execute Python bytecode at a time**.
- It limits CPU-bound threads, but not I/O-bound ones, because the GIL is released while waiting for I/O.
- Python 3.13 introduced an optional free-threaded build without the GIL; the standard build still has it.
- https://realpython.com/python-gil/

### Multiprocessing vs multithreading vs asyncio

| | Threads | Processes | asyncio |
|---|---|---|---|
| Best for | I/O-bound work | CPU-bound work | Very many I/O tasks |
| Parallel Python code | No (GIL) | Yes | No (one thread) |
| Memory | Shared | Separate per process | Shared |
| Cost | Low | High start-up; data is pickled between processes | Lowest |

```python
from concurrent.futures import ProcessPoolExecutor

def square(n):
    return n * n

if __name__ == "__main__":     # required on Windows and macOS
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(square, [1, 2, 3])))  # [1, 4, 9]
```
- Processes share data through `Queue`, `Pipe`, shared memory or a `Manager`.

---

## 13. Advanced OOP and Design Patterns

### How do you implement a Singleton in Python?
- Simplest: use a **module**; it is loaded only once. Otherwise, override `__new__`:
```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

print(Singleton() is Singleton())  # True
```
- Not thread-safe as written; add a lock if threads may create it. `__init__` also runs on every call.
- https://stackoverflow.com/questions/6760685/what-is-the-best-way-of-implementing-singleton-in-python
- https://refactoring.guru/design-patterns/singleton/python/example

### How do you implement a Factory in Python?
Classes are first-class objects, so a dictionary is often enough:
```python
class CsvReader: ...
class JsonReader: ...

READERS = {"csv": CsvReader, "json": JsonReader}

def create_reader(kind):
    try:
        return READERS[kind]()
    except KeyError:
        raise ValueError(f"Unknown reader: {kind}") from None

print(type(create_reader("csv")).__name__)  # CsvReader
```
Pattern theory: [Design_Patterns.md](../OOP%20&%20Design/Design_Patterns.md)

### What is a metaclass?
- The class of a class. Just as an object is an instance of a class, a class is an instance of a metaclass; the default is `type`.
- Used to customise class creation: registering plugins, enforcing rules, building ORMs (Django models).
- Often a class decorator or `__init_subclass__` is simpler, as below.
- Practice: [05_Python_metaclasses_Exercises.md](05_Python_metaclasses_Exercises.md)
```python
class Plugin:
    registry = {}

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        Plugin.registry[cls.__name__] = cls

class Exporter(Plugin): ...
print(list(Plugin.registry))  # ['Exporter']
```

### How do you design a scalable class hierarchy?
- Prefer **composition over inheritance**; keep hierarchies shallow.
- Depend on abstractions (ABCs or `Protocol`s) and inject dependencies.
- Use small **mixins** for optional behaviour, and call `super()` cooperatively in every class.
- Follow SOLID: [OOP_and_SOLID.md](../OOP%20&%20Design/OOP_and_SOLID.md#3-solid-principles)

---

## 14. Coding Programs

More practice: [Datastructures_01.md](From%20other%20Git%20Repos/Challenges/Datastructures_01.md), [Generators_01.md](From%20other%20Git%20Repos/Challenges/Generators_01.md)

### Fibonacci generator
```python
def fib(limit):
    a, b = 0, 1
    while a < limit:
        yield a
        a, b = b, a + b

x = fib(5)
print(next(x), next(x))   # 0 1
print(list(fib(5)))       # [0, 1, 1, 2, 3]
```

### Infinite Fibonacci iterator
```python
from itertools import islice

class Fibonacci:
    def __init__(self):
        self.a, self.b = 0, 1

    def __iter__(self):
        return self

    def __next__(self):
        value = self.a
        self.a, self.b = self.b, self.a + self.b
        return value          # never raises StopIteration

print(list(islice(Fibonacci(), 8)))  # [0, 1, 1, 2, 3, 5, 8, 13]
```

### Reverse the vowel sequence in a word efficiently
*Asked at: Datametica*

Example: `Practice` → `Prectica`. Two pointers, O(n) time.
```python
def reverse_vowels(word):
    chars, vowels = list(word), set("aeiouAEIOU")
    left, right = 0, len(chars) - 1
    while left < right:
        if chars[left] not in vowels:
            left += 1
        elif chars[right] not in vowels:
            right -= 1
        else:
            chars[left], chars[right] = chars[right], chars[left]
            left += 1
            right -= 1
    return "".join(chars)

print(reverse_vowels("Practice"))  # Prectica
```

### Combine overlapping intervals
*Asked at: Unify Technologies*

Example: `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`. Sort by start, then merge: O(n log n).
```python
def merge_intervals(intervals):
    merged = []
    for start, end in sorted(intervals):
        if merged and start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged

print(merge_intervals([[1, 3], [2, 6], [8, 10], [15, 18]]))
# [[1, 6], [8, 10], [15, 18]]
```

---

## 15. Final Preparation and References

**Intermediate (3–7 years)**
- [ ] Understand MRO and multiple inheritance
- [ ] Explain LEGB scope rules

**Senior / Lead (7+ years)**
- [ ] Design complex class hierarchies
- [ ] Explain descriptors and metaclasses
- [ ] Optimise memory with `__slots__`
- [ ] Understand weak references
- [ ] Explain generational garbage collection
- [ ] Design using OOP patterns (Singleton, Factory)
- [ ] Mentor on Python best practices

**Last days**: light review only, prepare 3–4 anecdotes from your projects, research the company and role.

**Interview day**: arrive early, take a deep breath, think before answering, ask clarifying questions.

**References**
- https://www.codementor.io/@sheena/essential-python-interview-questions-du107ozr6
- https://www.toptal.com/python/interview-questions
- https://docs.python.org/3/library/functools.html
