# .NET Framework Interview Notes

See also: [CSharp.md](CSharp.md), [ASP.NET_and_MVC.md](ASP.NET_and_MVC.md), [WCF.md](WCF.md).

---

## 1. Why .NET

### Q: Why was the .NET Framework introduced?
- Earlier, features and libraries were built using the Component Object Model (COM) architecture.
- COM libraries were interoperable, e.g. a C++ COM library could be used from Visual Basic.
- However, COM was plagued by complicated infrastructure and a fragile deployment model, and was limited to Windows.
- In 2002, C# and .NET were introduced to overcome these drawbacks.

### Q: Key benefits of .NET programming
- Interoperability between old COM components and new .NET applications.
- Multiple language support: C#, F#, Visual Basic, etc.
- A common engine to compile all .NET-aware languages.
- Cross-language integration.

---

## 2. Runtime

### Q: What is the CLR?
- The runtime layer is the **Common Language Runtime (CLR)**.
- Its primary role is to locate, load and manage .NET objects on your behalf.
- It also handles memory management, security checks, thread coordination and application hosting.

### Q: What are CTS and CLS?
*Asked at: Deloitte*
- **CTS** (Common Type System) fully describes all data types and programming constructs supported by the runtime, and how they interact.
- **CLS** (Common Language Specification) defines the subset of common types and constructs that all .NET languages agree on.

### Q: Managed vs unmanaged code
- **Managed code** is developed under the .NET Framework and executed by the CLR.
- **Unmanaged code** does not run under the control of the CLR.

### Q: What is JIT?
- The JIT compiler is part of the runtime; it improves performance by caching compiled code for faster execution.
- **Pre-JIT**: compiles the complete source code into native code in a single cycle at deployment.
- **Econo-JIT**: compiles only methods called at runtime; they are removed when no longer needed.
- **Normal-JIT**: compiles only methods called at runtime and caches them, so subsequent calls run from the cache.

---

## 3. Memory & Garbage Collection

### Q: Stack vs Heap
- Value types are usually allocated on the **stack**: created and destroyed quickly, with lifetime set by the defining scope.
- **Heap** data is monitored by the .NET garbage collector; its lifetime depends on many factors.
- `System.ValueType` overrides the virtual methods of `Object` to use value-based semantics.
- https://www.c-sharpcorner.com/article/C-Sharp-heaping-vs-stacking-in-net-part-i/
- Boxing/unboxing: see [CSharp.md](CSharp.md#q-boxing--unboxing--value-types--reference-types)

### Q: Can we suppress the garbage collector? If yes, why?
- Yes. The static method `GC.SuppressFinalize(obj)` takes the object whose finalisation should be suppressed.

### Q: Can we call `Finalize()` explicitly?
- No. The garbage collector calls it when the heap has no space to allocate a new object.

---

## 4. Ecosystem & Tooling

### Namespaces
- Namespaces nested within `Microsoft` (e.g. `Microsoft.CSharp`, `Microsoft.ManagementConsole`, `Microsoft.Win32`) contain types that interact with Windows-only services; don't assume they work on other .NET-enabled operating systems.

### Open-source distributions of the CLI
- **Mono** (http://www.mono-project.com/) targets Linux distributions, macOS, iOS, Android and Windows.
- **Portable.NET** (http://www.dotgnu.org/) runs on Windows, AIX, macOS, Solaris and major Linux distributions.

### WinRT
- Windows 8 apps use a new runtime layer, **Windows Runtime (WinRT)**. WinRT is not the .NET CLR, but offers similar services: garbage collection, multi-language support (including C#), etc.

### SharpDevelop
- An open-source IDE for building .NET assemblies in C#, VB, IronRuby, IronPython, C++, F# or Boo. Written entirely in C#. http://www.sharpdevelop.com

### Visual Studio templates
- Code expansion templates are XML descriptions of the code to generate.
- You can create your own: "Investigating Code Snippet Technology" — http://msdn.microsoft.com/en-US/library/ms379562

---

## 5. ADO.NET & Data Access
*ADO.NET questions asked at: Deloitte*

### Q: What is ADO.NET?
- The .NET library for talking to data sources (SQL Server, Oracle, …).
- Core objects:
  - `Connection` – opens a connection.
  - `Command` – executes SQL or a stored procedure.
  - `DataReader` – fast, forward-only reading.
  - `DataAdapter` – fills a `DataSet` / pushes changes back.
  - `DataSet` / `DataTable` – in-memory data.

### Q: `DataReader` vs `DataSet`

| `DataReader` | `DataSet` |
|---|---|
| Connected; needs an open connection | Disconnected; filled by a `DataAdapter` |
| Forward-only, read-only | Can navigate both ways, edit, hold several tables and relations |
| Fast, low memory | Heavier, more memory |
| Good for one-pass reads | Good for caching, binding, offline edits |

### Q: Connected vs disconnected architecture
- **Connected**: the connection stays open while you work with the data (`Connection` + `Command` + `DataReader`).
- **Disconnected**: the `DataAdapter` opens the connection, fills a `DataSet`, and closes it. You work offline and call `adapter.Update()` to save changes. Scales better.

### Q: `ExecuteReader` vs `ExecuteScalar` vs `ExecuteNonQuery`
- `ExecuteReader()` – runs a `SELECT` and returns a `DataReader` over the rows.
- `ExecuteScalar()` – returns **only the first column of the first row** as `object` (rest ignored). Used for `COUNT`, `MAX`, a new identity value.
- `ExecuteNonQuery()` – for `INSERT`/`UPDATE`/`DELETE`/DDL; returns the **number of rows affected** (-1 for statements that don't affect rows).

### Q: `SELECT COUNT(*) c1, COUNT(*) c2 FROM employees` returns two columns (100, 200). What does `ExecuteScalar` return?
- **100** — the first column of the first row.

### Q: Entity Framework: Database First approach
- An ORM. **Database First** generates the model classes and `DbContext` (an EDMX model) from an existing database.
- Advantage over SQL strings: LINQ queries are checked by the compiler, so a misspelt column is a compile-time error.
- Alternatives: **Code First** (classes → database through migrations) and **Model First**.
- https://www.c-sharpcorner.com/UploadFile/26b237/database-first-approach-in-entity-framework347/
