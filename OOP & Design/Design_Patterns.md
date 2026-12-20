# Design Patterns & Software Design

See also: [OOP_and_SOLID.md](OOP_and_SOLID.md), [ASP.NET_and_MVC.md](../C%23%20.Net/ASP.NET_and_MVC.md) (MVC in practice).

---

## 1. Architecture

### Q: Architecture vs Framework
- A **framework** is a pre-built set of code libraries that developers can use to build applications more efficiently.
- An **architecture** consists of the guiding principles behind a given application. It is not strongly tied to a particular framework or library. It may define different components and their boundaries of functionality.

### Q: What is the MVC (Model-View-Controller) architecture?
- An architectural pattern separating three concerns:
  1. **Model** – classes / data
  2. **View** – look and feel
  3. **Controller** – handles the request
- ASP.NET MVC details: [ASP.NET_and_MVC.md](../C%23%20.Net/ASP.NET_and_MVC.md#2-aspnet-mvc-basics)

---

## 2. Creational Patterns

### Q: What is an Object Pool?
- https://www.c-sharpcorner.com/uploadfile/chinnasrihari/object-pool-design-pattern/
- https://www.c-sharpcorner.com/article/object-pooling-in-net/

---

### Q: What is a Singleton? Write code to create a singleton object.
*Asked at: Deloitte*
- Ensures a class has **only one instance** and provides a global access point to it. Used for loggers, configuration and caches.
```csharp
public sealed class Logger
{
    private static readonly Lazy<Logger> _instance = new Lazy<Logger>(() => new Logger());
    public static Logger Instance => _instance.Value;   // thread-safe, lazy

    private Logger() { }                                 // no outside construction

    public void Log(string msg) => Console.WriteLine(msg);
}

Logger.Instance.Log("Hello");
```
- Python version: [Core_Python_and_OOPs.md](../Python/Core_Python_and_OOPs.md)

### Q: What is the Factory pattern?
- A method/class decides **which concrete class to instantiate**, so the caller depends only on an interface.
```csharp
public interface INotifier { void Send(string msg); }
public class EmailNotifier : INotifier { public void Send(string m) { /* ... */ } }
public class SmsNotifier   : INotifier { public void Send(string m) { /* ... */ } }

public static class NotifierFactory
{
    public static INotifier Create(string type) => type switch
    {
        "email" => new EmailNotifier(),
        "sms"   => new SmsNotifier(),
        _       => throw new ArgumentException(type)
    };
}
```

---

## 3. Patterns in General

### Q: What are design patterns? Give examples of common ones.
- Proven, reusable solutions to recurring design problems (from the "Gang of Four" book). Three groups:
  - **Creational** (object creation): Singleton, Factory Method, Abstract Factory, Builder, Prototype.
  - **Structural** (composing objects): Adapter, Decorator, Facade, Proxy, Composite.
  - **Behavioural** (object interaction): Observer, Strategy, Command, Iterator, Template Method.
- Also common: Repository, Unit of Work, Dependency Injection, MVC.

### Q: Which design patterns have you used in your project? Explain.
*Asked at: Deloitte*
- Pick 2–3 you can defend. Typical ones from .NET/Python projects:
  - **Repository + Unit of Work** – data-access layer behind interfaces; business logic doesn't know about the database.
  - **Dependency Injection** – services get their dependencies through constructors; makes unit testing easy.
  - **Singleton** – logger or configuration reader.
  - **Factory / Strategy** – choose an implementation (e.g. file parser, payment method) at runtime.
  - **Observer** – C# events/delegates, Django signals.

---

## 4. Architecture Questions

### Q: What is your project's architecture? Why this architecture and not another? What was the methodology?
*Asked at: Deloitte*
- Answer structure:
  1. **Layers/components** – e.g. UI (MVC) → Web API → Service layer → Repository → SQL Server; external integrations through WCF/REST.
  2. **Why** – separation of concerns, testability, the team's skills, scale/performance needs, existing infrastructure.
  3. **Alternatives considered** – e.g. microservices rejected because of team size/operational overhead.
  4. **Methodology** – Agile/Scrum: 2-week sprints, stand-ups, code reviews, CI/CD.

### Q: How does MVC facilitate software development?
- **Separation of concerns** – UI, logic and data change independently.
- **Testability** – controllers and models can be unit-tested without a UI.
- **Parallel development** – designers work on views while developers work on controllers/models.
- **Reuse** – one model can serve several views; full control over HTML and clean URLs.

---

## 5. Object-Oriented Design Exercises

### Q: Design a coffee vending machine.
- Approach: clarify requirements → identify classes → define state transitions → apply patterns.
- **Classes**: `VendingMachine`, `Beverage` (Espresso, Latte, …), `Ingredient`, `Inventory`, `PaymentProcessor`, `Dispenser`.
- **State pattern** for the machine: `Idle → Selecting → Paying → Dispensing → Idle` (plus `OutOfService`).
- **Factory** to create the beverage; **Strategy** for payment (cash/card/UPI).
- Edge cases: insufficient ingredients, refunds/change, cancellation, concurrent orders.

### Q: Code a Deck and Card class.
```csharp
public enum Suit { Hearts, Diamonds, Clubs, Spades }
public enum Rank { Two = 2, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }

public record Card(Suit Suit, Rank Rank)
{
    public override string ToString() => $"{Rank} of {Suit}";
}

public class Deck
{
    private readonly List<Card> _cards;
    private static readonly Random _rng = new Random();

    public Deck() =>
        _cards = (from s in Enum.GetValues<Suit>()
                  from r in Enum.GetValues<Rank>()
                  select new Card(s, r)).ToList();

    public int Count => _cards.Count;

    public void Shuffle()                       // Fisher–Yates
    {
        for (int i = _cards.Count - 1; i > 0; i--)
        {
            int j = _rng.Next(i + 1);
            (_cards[i], _cards[j]) = (_cards[j], _cards[i]);
        }
    }

    public Card Deal()
    {
        if (_cards.Count == 0) throw new InvalidOperationException("Deck is empty");
        var top = _cards[^1];
        _cards.RemoveAt(_cards.Count - 1);
        return top;
    }
}
```
