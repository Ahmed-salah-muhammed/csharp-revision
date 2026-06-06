# .NET Prep — C#, LINQ & Entity Framework

A practical study summary to walk into a .NET course ready. Current as of 2026: **.NET 10 (LTS), C# 14, EF Core 10** — but everything here works the same on .NET 8/9/10. A new major .NET ships every November; even-numbered versions (8, 10) are LTS.

> **Coming from Python/JS?** I drop short "≈" notes mapping C# ideas to things you already know from Python and JavaScript.

---

## Contents

**Part 1 — C#**
1. The ecosystem & running code
2. Types: value vs reference, nullables
3. Variables, operators, strings
4. Control flow
5. Methods
6. Classes & objects (OOP)
7. Properties
8. Inheritance & polymorphism
9. Interfaces
10. Structs, records & enums
11. Generics
12. Collections
13. Delegates, lambdas & events
14. Exceptions & `IDisposable`
15. Null handling
16. Pattern matching
17. `async`/`await`
18. Modern C# features cheat list

**Part 2 — LINQ**

**Part 3 — Entity Framework Core**

**Appendix** — cheat tables + a study checklist

---

# Part 1 — C#

## 1. The ecosystem & running code

- **.NET** = the runtime (CLR) + base class library (BCL). **C#** = the main language that compiles to IL, which the CLR runs (JIT-compiled).
- **NuGet** = the package manager (≈ npm / pip).
- One SDK gives you the `dotnet` CLI:

```bash
dotnet --version
dotnet new console -o MyApp     # console app in ./MyApp
dotnet new webapi  -o MyApi     # ASP.NET Core Web API
dotnet run                      # build + run current project
dotnet build                    # compile
dotnet add package Newtonsoft.Json   # add a NuGet package
dotnet new sln                  # a solution that groups projects
```

A minimal program (modern "top-level statements" — no boilerplate `Main`):

```csharp
// Program.cs
Console.WriteLine("Hello, .NET!");

int x = 21, y = 21;
Console.WriteLine($"Sum = {x + y}");
```

The classic full form (you'll still see it everywhere; a course may require it):

```csharp
using System;

namespace MyApp;          // file-scoped namespace (C# 10+)

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello, .NET!");
    }
}
```

---

## 2. Types: value vs reference, nullables

C# is **statically & strongly typed**. Every variable has a compile-time type.

**Value types** hold the data directly; assigning copies the value. **Reference types** hold a reference to an object on the heap; assigning copies the reference (both point to the same object).

| Category | Examples |
|---|---|
| Value types | `int`, `long`, `double`, `decimal`, `float`, `bool`, `char`, `enum`, `struct`, `DateTime` |
| Reference types | `string`, `object`, arrays, classes, `record class`, interfaces, delegates |

```csharp
int a = 5;            // value
int b = a;            // copy — b is independent
b = 10;               // a is still 5

int[] xs = {1, 2, 3}; // reference
int[] ys = xs;        // same array
ys[0] = 99;           // xs[0] is now 99 too
```

Common built-in types: `int` (32-bit), `long` (64-bit), `double` (default for decimals), `decimal` (money — exact base-10), `bool`, `char` (single UTF-16), `string`, `byte`, `object` (root of everything).

**`var`** = let the compiler infer the type. It's still static typing, not dynamic:

```csharp
var name = "Ahmed";   // string
var count = 42;       // int
var list = new List<int>();
```

**Nullable value types** — a value type that can also be `null`: `int?` is `Nullable<int>`.

```csharp
int? age = null;
if (age.HasValue) Console.WriteLine(age.Value);
int safe = age ?? 0;          // 0 if null
```

**Nullable reference types (NRT)** — modern C# tracks whether a *reference* may be null, to prevent `NullReferenceException`. With NRT enabled (default in new projects):

```csharp
string  name  = "Ali";   // must never be null
string? maybe = null;    // explicitly nullable; compiler warns if you deref unsafely
```

> ≈ Like TypeScript's `string | null` vs `string`, enforced by the compiler as warnings.

---

## 3. Variables, operators, strings

```csharp
const double Pi = 3.14159;     // compile-time constant
readonly int id;               // set once (in a constructor)
```

Operators are the usual set: arithmetic `+ - * / %`, comparison `== != < > <= >=`, logical `&& || !`, bitwise `& | ^ ~ << >>`, assignment `= += -= *= ...`, ternary `cond ? a : b`.

**Strings** are immutable reference types.

```csharp
string first = "Ahmed", last = "Salah";

string full = $"{first} {last}";              // interpolation
string path = @"C:\data\egypt.shp";           // verbatim — backslashes literal
string both = $@"{first}'s path: C:\maps";    // verbatim + interpolation

// Common members
full.Length;                 // 11
full.ToUpper(); full.ToLower();
full.Contains("Sal");        // true
full.StartsWith("Ah"); full.EndsWith("ah");
full.Replace("a", "A");
full.Substring(0, 5);        // "Ahmed"
full.Split(' ');             // ["Ahmed","Salah"]
" hi ".Trim();
string.IsNullOrEmpty(s); string.IsNullOrWhiteSpace(s);
string.Join(", ", new[] {"a","b","c"});   // "a, b, c"
int.Parse("42"); int.TryParse("42", out int n);   // safe parse
```

For lots of concatenation in a loop, use `StringBuilder` (strings are immutable, so `+=` in a loop is wasteful):

```csharp
var sb = new System.Text.StringBuilder();
for (int i = 0; i < 5; i++) sb.Append(i).Append(',');
string result = sb.ToString();
```

---

## 4. Control flow

```csharp
// if / else if / else
if (score >= 90) grade = "A";
else if (score >= 80) grade = "B";
else grade = "C";

// classic switch
switch (day)
{
    case "Sat":
    case "Sun":
        Console.WriteLine("Weekend");
        break;
    default:
        Console.WriteLine("Weekday");
        break;
}

// switch EXPRESSION (C# 8+) — returns a value, very common in modern C#
string label = day switch
{
    "Sat" or "Sun" => "Weekend",
    "Fri"          => "Friday",
    _              => "Weekday",   // _ = default
};
```

Loops:

```csharp
for (int i = 0; i < 5; i++) { }

int i = 0;
while (i < 5) { i++; }

do { i--; } while (i > 0);

foreach (var item in collection) { }   // ≈ for..of (JS) / for..in (Python)

// break; continue; work as expected
```

---

## 5. Methods

```csharp
int Add(int a, int b) => a + b;        // expression-bodied

void Greet(string name = "world")      // optional/default parameter
    => Console.WriteLine($"Hi {name}");

// Named arguments
Greet(name: "Ahmed");

// params — variable number of args (≈ *args / rest params)
int Sum(params int[] nums)
{
    int total = 0;
    foreach (var n in nums) total += n;
    return total;
}
Sum(1, 2, 3, 4);

// ref / out / in
void Increment(ref int x) => x++;         // pass by reference (read+write)
bool TryGet(string key, out int value)    // out = method must assign it
{
    value = 0;
    return false;
}
// in = pass by readonly reference (perf for big structs)
```

**Overloading** — same name, different parameter lists:

```csharp
double Area(double r) => Math.PI * r * r;
double Area(double w, double h) => w * h;
```

**Local functions** — a method inside a method (handy for recursion/helpers):

```csharp
int Factorial(int n)
{
    return Go(n);
    int Go(int k) => k <= 1 ? 1 : k * Go(k - 1);
}
```

---

## 6. Classes & objects (OOP)

```csharp
public class Person
{
    // fields (usually private)
    private int _age;

    // constructor
    public Person(string name, int age)
    {
        Name = name;
        _age = age;
    }

    // property (see §7)
    public string Name { get; set; }

    // method
    public void Birthday() => _age++;

    public override string ToString() => $"{Name} ({_age})";
}

var p = new Person("Ahmed", 25);
p.Birthday();
Console.WriteLine(p);            // calls ToString()
```

**Access modifiers:** `public` (anywhere), `private` (this class only — default for members), `protected` (this class + subclasses), `internal` (same assembly/project — default for top-level types), `protected internal`, `private protected`.

**Primary constructors (C# 12+)** — declare ctor parameters on the class line:

```csharp
public class Point(double x, double y)
{
    public double X { get; } = x;
    public double Y { get; } = y;
    public double DistanceTo(Point o) => Math.Sqrt((X-o.X)*(X-o.X) + (Y-o.Y)*(Y-o.Y));
}
```

**Static members** belong to the type, not an instance:

```csharp
public class MathHelper
{
    public static double TwoPi => Math.PI * 2;     // static property
    public static int Square(int n) => n * n;      // static method
}
MathHelper.Square(5);   // call on the type, no instance
```

`this` = current instance. `new` creates an object. Objects are garbage-collected (no manual `free`).

---

## 7. Properties

Properties look like fields but are backed by `get`/`set` accessors (encapsulation).

```csharp
public class Account
{
    // auto-property — compiler makes the backing field
    public string Owner { get; set; }

    // read-only outside, settable in ctor
    public decimal Balance { get; private set; }

    // init-only — settable only during object creation (C# 9+)
    public string Id { get; init; }

    // computed (no backing field)
    public bool IsEmpty => Balance == 0;

    // full property with logic / validation
    private int _age;
    public int Age
    {
        get => _age;
        set => _age = value < 0 ? 0 : value;   // 'value' is the incoming value
    }
}

// object initializer syntax
var acc = new Account { Owner = "Ahmed", Id = "A1" };
```

**`required` members (C# 11+)** force the caller to set them:

```csharp
public class City
{
    public required string Name { get; init; }
    public required double Lat  { get; init; }
}
var c = new City { Name = "Cairo", Lat = 30.04 };   // omitting either = compile error
```

---

## 8. Inheritance & polymorphism

```csharp
public class Shape
{
    public string Name { get; set; } = "shape";
    public virtual double Area() => 0;      // virtual = can be overridden
}

public class Circle : Shape                 // Circle inherits Shape
{
    public double R { get; set; }
    public Circle(double r) { R = r; Name = "circle"; }
    public override double Area() => Math.PI * R * R;   // override
}

Shape s = new Circle(2);    // polymorphism: a Circle treated as a Shape
Console.WriteLine(s.Area()); // calls Circle.Area() at runtime → 12.57
```

- `base.Method()` / `base(...)` calls the parent.
- `abstract class` can't be instantiated; `abstract` members have no body and **must** be overridden.
- `sealed` prevents further inheritance/overriding.

```csharp
public abstract class Animal
{
    public abstract string Speak();         // no body
}
public class Dog : Animal
{
    public override string Speak() => "Woof";
}
```

C# has **single inheritance** for classes (one base class) but a class can implement **many interfaces**.

---

## 9. Interfaces

A contract of members a type promises to provide (≈ TS `interface`, but also enforced at runtime).

```csharp
public interface IRepository<T>
{
    T? GetById(int id);
    IEnumerable<T> GetAll();
    void Add(T item);
}

public class CityRepository : IRepository<City>
{
    private readonly List<City> _items = new();
    public City? GetById(int id) => _items.ElementAtOrDefault(id);
    public IEnumerable<City> GetAll() => _items;
    public void Add(City item) => _items.Add(item);
}

IRepository<City> repo = new CityRepository();   // program to the interface
```

- Interface names conventionally start with `I`.
- Members are `public` by default.
- A type can implement multiple interfaces: `class X : IA, IB { }`.
- Interfaces can have **default implementations** (C# 8+), but you usually keep them abstract.
- Common BCL interfaces you'll meet: `IEnumerable<T>`, `IDisposable`, `IComparable<T>`, `IEquatable<T>`.

---

## 10. Structs, records & enums

**`struct`** = a value type. Use for small, immutable-ish data; copied on assignment.

```csharp
public struct Coordinate
{
    public double Lon { get; }
    public double Lat { get; }
    public Coordinate(double lon, double lat) { Lon = lon; Lat = lat; }
}
```

**`record`** (C# 9+) = a reference type (or `record struct`) built for **immutable data** with **value-based equality** and concise syntax. Great for DTOs and models.

```csharp
public record CityDto(string Name, double Lat, double Lon);   // positional record

var a = new CityDto("Cairo", 30.04, 31.24);
var b = new CityDto("Cairo", 30.04, 31.24);
Console.WriteLine(a == b);        // True — value equality (classes compare by reference!)

var moved = a with { Lat = 30.1 }; // non-destructive copy with one change
Console.WriteLine(a);             // CityDto { Name = Cairo, Lat = 30.04, Lon = 31.24 } (nice ToString)
```

> Records auto-implement `Equals`, `GetHashCode`, `ToString`, and deconstruction. Use `class` when you need mutable state/identity; use `record` for value-like data.

**`enum`** = a named set of integer constants.

```csharp
public enum Region { Cairo, Delta, Canal, Upper }

Region r = Region.Delta;
if (r == Region.Delta) { }
string txt = r.ToString();              // "Delta"
Region parsed = Enum.Parse<Region>("Canal");

// [Flags] enum for bit combinations
[Flags] public enum Days { None=0, Mon=1, Tue=2, Wed=4 }
var d = Days.Mon | Days.Wed;            // combine
bool hasMon = d.HasFlag(Days.Mon);      // true
```

---

## 11. Generics

Write code parameterized by type — type-safe and reusable (≈ TS generics).

```csharp
public class Box<T>
{
    private T _value;
    public Box(T value) => _value = value;
    public T Get() => _value;
}
var b = new Box<int>(42);

// generic method
T Max<T>(T a, T b) where T : IComparable<T>   // constraint
    => a.CompareTo(b) >= 0 ? a : b;

Max(3, 7);            // type inferred → int
Max("a", "b");        // string
```

**Constraints** (`where`): `where T : class` (reference type), `: struct` (value type), `: new()` (has parameterless ctor), `: SomeBaseClass`, `: ISomeInterface`, `: notnull`.

---

## 12. Collections

`using System.Collections.Generic;`

```csharp
// Array — fixed size
int[] arr = { 1, 2, 3 };
int[] zeros = new int[5];

// List<T> — resizable (≈ Python list / JS array)
var nums = new List<int> { 1, 2, 3 };
nums.Add(4); nums.Remove(2); nums.Count; nums[0]; nums.Contains(3);

// Dictionary<TKey,TValue> — hash map (≈ dict / Map)
var pops = new Dictionary<string, int> { ["Cairo"] = 9_500_000, ["Giza"] = 4_400_000 };
pops["Alex"] = 5_200_000;
if (pops.TryGetValue("Cairo", out int pop)) { }
foreach (var (city, p) in pops) Console.WriteLine($"{city}: {p}");

// HashSet<T> — unique items, fast lookup (≈ set)
var seen = new HashSet<string> { "a", "b" };
seen.Add("a");          // ignored (already present)

// Queue<T> (FIFO), Stack<T> (LIFO)
var q = new Queue<int>(); q.Enqueue(1); q.Dequeue();
var st = new Stack<int>(); st.Push(1); st.Pop();
```

`1_000_000` underscores are just digit separators for readability.

Collection expressions (C# 12+) give a unified `[ ]` literal:

```csharp
int[] xs = [1, 2, 3];
List<string> names = ["Ahmed", "Sara"];
int[] joined = [..xs, 4, 5];      // spread
```

---

## 13. Delegates, lambdas & events

A **delegate** is a type that holds a reference to a method (≈ a function pointer / a typed callback).

```csharp
public delegate int Operation(int a, int b);   // custom delegate type
Operation op = Add;                              // point to a method
int r = op(2, 3);
```

In practice you use the built-in generic delegates instead of declaring your own:

- **`Func<...,TResult>`** — returns a value: `Func<int,int,int>` takes two ints, returns int.
- **`Action<...>`** — returns void: `Action<string>` takes a string, returns nothing.
- **`Predicate<T>`** — returns bool: `Predicate<int>` takes int, returns bool.

**Lambdas** are inline anonymous functions (≈ arrow functions / Python lambdas):

```csharp
Func<int, int> square = x => x * x;
Func<int, int, int> add = (a, b) => a + b;
Action<string> log = msg => Console.WriteLine(msg);
Predicate<int> isEven = n => n % 2 == 0;

square(5);  // 25

// multi-statement lambda
Func<int, string> describe = n =>
{
    if (n > 0) return "positive";
    return n < 0 ? "negative" : "zero";
};
```

Lambdas are the engine of LINQ (Part 2).

**Events** = a publish/subscribe mechanism built on delegates:

```csharp
public class Button
{
    public event EventHandler? Clicked;          // the event
    public void Press() => Clicked?.Invoke(this, EventArgs.Empty);  // raise it
}

var btn = new Button();
btn.Clicked += (sender, e) => Console.WriteLine("clicked!");   // subscribe
btn.Press();
```

---

## 14. Exceptions & `IDisposable`

```csharp
try
{
    int x = int.Parse("not a number");   // throws FormatException
}
catch (FormatException ex)
{
    Console.WriteLine($"Bad format: {ex.Message}");
}
catch (Exception ex)                     // catch-all (least specific last)
{
    Console.WriteLine(ex);
}
finally
{
    Console.WriteLine("always runs");    // cleanup
}

// throwing
if (age < 0) throw new ArgumentException("age must be >= 0", nameof(age));

// custom exception
public class NotFoundException : Exception
{
    public NotFoundException(string msg) : base(msg) { }
}
```

Common exception types: `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`, `NullReferenceException`, `FormatException`, `KeyNotFoundException`, `IndexOutOfRangeException`.

**`IDisposable` + `using`** — deterministically release resources (files, DB connections, sockets). `using` calls `Dispose()` automatically at the end of scope:

```csharp
using (var reader = new StreamReader("data.txt"))
{
    string content = reader.ReadToEnd();
}   // reader.Dispose() called here, even on exception

// "using declaration" (C# 8+) — disposed at end of the enclosing block
using var conn = new SqlConnection(cs);
// ... conn disposed when the method/block ends
```

> EF's `DbContext` is `IDisposable` — you'll wrap it in `using` (or let DI manage its lifetime).

---

## 15. Null handling

```csharp
string? name = GetName();

int? len = name?.Length;            // null-conditional: null if name is null
string display = name ?? "unknown"; // null-coalescing: fallback if null
name ??= "default";                 // assign only if currently null

// chain safely
int city = person?.Address?.City?.Length ?? 0;

// null-forgiving ! — "trust me, it's not null" (suppresses the warning)
string definitely = name!;
```

| Operator | Meaning |
|---|---|
| `?.` | call/access only if not null, else `null` |
| `??` | use right side if left is null |
| `??=` | assign right side only if left is null |
| `!` | tell compiler "not null here" (no runtime effect) |

---

## 16. Pattern matching

A powerful way to test shape/type/values. Heavily used in modern C#.

```csharp
// type pattern with 'is'
if (shape is Circle c)
    Console.WriteLine(c.R);          // c is the typed value

// switch expression with patterns
decimal Fee(object x) => x switch
{
    int n when n > 100   => 0m,       // 'when' guard
    int n                => 5m,
    string s             => 1m,
    null                 => 0m,
    _                    => 2m,
};

// property pattern
string Tier(City c) => c switch
{
    { Lat: > 30, Name: "Cairo" } => "capital-north",
    { Lat: > 30 }                => "north",
    _                            => "south",
};

// relational + logical patterns
string Size(int n) => n switch
{
    < 0          => "negative",
    0            => "zero",
    > 0 and < 10 => "small",
    _            => "large",
};

// positional pattern (records / deconstructable types)
var quadrant = point switch
{
    (0, 0)            => "origin",
    ( > 0, > 0)       => "Q1",
    _                 => "other",
};
```

---

## 17. `async`/`await`

For non-blocking I/O (DB calls, HTTP, files). Almost identical to JS `async`/`await`. EF's data methods are async.

```csharp
async Task<string> DownloadAsync(string url)
{
    using var http = new HttpClient();
    string body = await http.GetStringAsync(url);   // await unwraps the Task
    return body;
}

// caller
string html = await DownloadAsync("https://example.com");
```

- `async` methods return **`Task`** (void-like), **`Task<T>`** (returns a `T`), or `ValueTask<T>`. Use `Task`, not `async void`, except for event handlers.
- `await` suspends until the awaited task completes, without blocking the thread.
- Convention: async methods end with `Async`.
- Run in parallel with `Task.WhenAll`:

```csharp
var t1 = DownloadAsync(a);
var t2 = DownloadAsync(b);
string[] results = await Task.WhenAll(t1, t2);
```

> ≈ `Task<T>` is C#'s `Promise<T>`. `Task.WhenAll` ≈ `Promise.all`.

---

## 18. Modern C# features cheat list

Things you'll see in current codebases (C# 9–14):

- **Top-level statements** — no `Main` boilerplate.
- **File-scoped namespaces** — `namespace X;` (no braces).
- **Records** — `record City(string Name);` value-equality data types.
- **Primary constructors** — `class Point(int x, int y) { }`.
- **`init` / `required`** — immutable-after-construction & mandatory members.
- **Target-typed `new`** — `List<int> xs = new();` (type from the left).
- **Pattern matching** + `switch` expressions.
- **Tuples & deconstruction:**
  ```csharp
  (string name, int age) = ("Ahmed", 25);
  (double min, double max) Range(int[] a) => (a.Min(), a.Max());
  var (lo, hi) = Range(xs);
  ```
- **Collection expressions** — `int[] xs = [1, 2, 3];` and spread `[..xs, 4]`.
- **Raw string literals** (great for JSON/SQL — no escaping):
  ```csharp
  string json = """
      { "city": "Cairo", "lat": 30.04 }
      """;
  ```
- **Global usings** — put common `using`s in one file: `global using System.Linq;`.

---

# Part 2 — LINQ

**LINQ** (Language-Integrated Query) lets you query collections with a uniform, readable syntax — like SQL over objects. It works over anything that is `IEnumerable<T>` (in-memory lists) or `IQueryable<T>` (databases via EF — see Part 3).

> ≈ Think Python comprehensions / `map`/`filter`, or JS array methods (`.map`, `.filter`, `.reduce`), but unified and lazy.

`using System.Linq;`

## Two syntaxes — same result

```csharp
var cities = new[]
{
    new { Name = "Cairo",  Pop = 9_500_000, Region = "Cairo" },
    new { Name = "Alex",   Pop = 5_200_000, Region = "Coast" },
    new { Name = "Giza",   Pop = 4_400_000, Region = "Cairo" },
    new { Name = "Luxor",  Pop =   500_000, Region = "Upper" },
};

// METHOD syntax (most common) — lambdas chained
var big1 = cities
    .Where(c => c.Pop > 1_000_000)
    .OrderByDescending(c => c.Pop)
    .Select(c => c.Name);

// QUERY syntax — SQL-like keywords
var big2 = from c in cities
           where c.Pop > 1_000_000
           orderby c.Pop descending
           select c.Name;
```

Both compile to the same thing. Method syntax is more common and more flexible; use whichever reads better. (`new { ... }` above is an **anonymous type**.)

## Deferred vs immediate execution (important!)

A LINQ query is **lazy** — it doesn't run when defined, but when you **iterate** it (`foreach`, or a materializing call like `ToList`). This is *deferred execution*.

```csharp
var query = cities.Where(c => c.Pop > 1_000_000);  // nothing runs yet
// ... if 'cities' changes here, the query sees the change
var list = query.ToList();   // NOW it executes and snapshots the result
```

**Materialize** (force execution) with `ToList()`, `ToArray()`, `ToDictionary()`, `Count()`, `First()`, etc. Do this once when you need the results — especially before leaving a `using`/DB scope.

## Core operators

**Filtering**
```csharp
.Where(c => c.Pop > 1_000_000)
```

**Projection** — shape the output
```csharp
.Select(c => c.Name)
.Select(c => new { c.Name, Millions = c.Pop / 1_000_000.0 })   // to anonymous type
.Select((c, index) => $"{index}: {c.Name}")                    // with index
.SelectMany(c => c.Tags)   // flatten nested collections (≈ flatMap)
```

**Ordering**
```csharp
.OrderBy(c => c.Region).ThenByDescending(c => c.Pop)
.OrderByDescending(c => c.Pop)
```

**Grouping**
```csharp
var byRegion = cities.GroupBy(c => c.Region);
foreach (var g in byRegion)
{
    Console.WriteLine($"{g.Key}: {g.Count()} cities");   // g.Key = the group value
    foreach (var c in g) Console.WriteLine($"   {c.Name}");
}

// group + aggregate into a result
var summary = cities
    .GroupBy(c => c.Region)
    .Select(g => new { Region = g.Key, Total = g.Sum(c => c.Pop), Count = g.Count() });
```

**Joining**
```csharp
var joined = cities.Join(
    regions,                  // inner sequence
    c => c.Region,            // outer key
    r => r.Code,              // inner key
    (c, r) => new { c.Name, RegionName = r.FullName });   // result
```

## Aggregation

```csharp
cities.Count();                       // number of items
cities.Count(c => c.Pop > 1_000_000); // with predicate
cities.Sum(c => c.Pop);
cities.Average(c => c.Pop);
cities.Min(c => c.Pop);  cities.Max(c => c.Pop);
cities.MaxBy(c => c.Pop);             // the ITEM with the max (C# 10+)
cities.Aggregate(0, (acc, c) => acc + c.Pop);   // custom fold (≈ reduce)
```

## Elements & quantifiers

```csharp
cities.First();                        // first — throws if empty
cities.First(c => c.Region == "Cairo");
cities.FirstOrDefault(c => c.Pop > 99_000_000);  // null/default if none — SAFER
cities.Single(c => c.Name == "Cairo"); // exactly one — throws if 0 or >1
cities.SingleOrDefault(...);
cities.Last(); cities.LastOrDefault();
cities.ElementAt(2); cities.ElementAtOrDefault(99);

cities.Any();                          // is there anything? (≈ len>0 / .some)
cities.Any(c => c.Pop > 5_000_000);    // does any match?
cities.All(c => c.Pop > 0);            // do all match? (≈ .every)
cities.Contains(someCity);
```

> Prefer the **`...OrDefault`** variants when "no match" is normal — they return `null`/default instead of throwing.

## Partitioning & set operations

```csharp
cities.Take(2);              // first 2
cities.Skip(2);              // all but first 2
cities.Skip(10).Take(10);    // paging (page 2, size 10)
cities.Take(2..5);           // range (C# 12+)
cities.TakeWhile(c => c.Pop > 1_000_000);
cities.Chunk(100);           // batches of 100

names.Distinct();
cities.DistinctBy(c => c.Region);   // unique by key (C# 6/.. via MoreLinq or EF)
a.Union(b); a.Intersect(b); a.Except(b);
```

## Converting / materializing

```csharp
.ToList();  .ToArray();
.ToDictionary(c => c.Name, c => c.Pop);     // → Dictionary
.ToLookup(c => c.Region);                    // → one-to-many lookup
.AsEnumerable();  .AsQueryable();
```

## `IEnumerable<T>` vs `IQueryable<T>` — the one to remember for EF

- **`IEnumerable<T>`** — LINQ-to-Objects. Runs **in memory**, in C#, using delegates. Used on `List`, arrays, etc.
- **`IQueryable<T>`** — LINQ-to-Entities (EF). Builds an **expression tree** that the provider **translates to SQL** and runs **in the database**. Filtering/sorting happen server-side; only results come back.

```csharp
// EF: this becomes a SQL query — WHERE/ORDER BY run on the DB server
IQueryable<City> q = db.Cities.Where(c => c.Pop > 1_000_000).OrderBy(c => c.Name);
var rows = await q.ToListAsync();   // SQL runs here

// PITFALL: calling ToList() too early drops you into memory and pulls the WHOLE table:
var bad = db.Cities.ToList().Where(c => c.Pop > 1_000_000);  // ❌ loads everything, filters in C#
```

> Rule of thumb with EF: **keep the query as `IQueryable` and only materialize (`ToListAsync`) at the very end**, so the database does the heavy lifting.

---

# Part 3 — Entity Framework Core

**EF Core** is the standard **ORM** (Object-Relational Mapper) for .NET: you work with C# classes and LINQ, and EF generates the SQL, maps rows to objects, and tracks changes. It supports SQL Server, PostgreSQL, SQLite, MySQL, Azure Cosmos DB, and more via providers.

> ≈ Like Django ORM / SQLAlchemy (Python) or Prisma/TypeORM (Node), but tightly LINQ-integrated.

## Two workflows

- **Code-First** (most common): you write C# entity classes → EF creates/updates the database via **migrations**.
- **Database-First**: you have an existing DB → scaffold C# classes from it (`dotnet ef dbcontext scaffold`).

This summary focuses on Code-First.

## Setup

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer   # or .Sqlite / .PostgreSQL (Npgsql)
dotnet add package Microsoft.EntityFrameworkCore.Design      # for migrations/tools
dotnet tool install --global dotnet-ef                       # the EF CLI (once per machine)
```

## The model: entities + `DbContext`

An **entity** is a plain C# class mapped to a table. The **`DbContext`** is your session/gateway to the DB; each `DbSet<T>` maps to a table.

```csharp
using Microsoft.EntityFrameworkCore;

public class City
{
    public int Id { get; set; }            // convention: 'Id' or 'CityId' → primary key
    public string Name { get; set; } = "";
    public int Population { get; set; }

    // relationship: a City has many Landmarks
    public List<Landmark> Landmarks { get; set; } = new();
}

public class Landmark
{
    public int Id { get; set; }
    public string Title { get; set; } = "";

    // foreign key + navigation property (belongs to one City)
    public int CityId { get; set; }
    public City? City { get; set; }
}

public class AppDbContext : DbContext
{
    public DbSet<City> Cities => Set<City>();
    public DbSet<Landmark> Landmarks => Set<Landmark>();

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseSqlServer("Server=.;Database=EgyptGis;Trusted_Connection=True;TrustServerCertificate=True");
    // (in real apps the connection string comes from config/DI, not hard-coded)
}
```

## Conventions, Data Annotations & Fluent API

EF infers a lot by **convention** (e.g., a property named `Id`/`<Type>Id` is the key; `CityId` + `City` is a foreign key). You override/refine with either:

**Data Annotations** (attributes on the class):
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("Cities")]
public class City
{
    [Key] public int Id { get; set; }

    [Required, MaxLength(100)]
    public string Name { get; set; } = "";

    [Column("pop")] public int Population { get; set; }

    [NotMapped] public string DisplayName => $"{Name} ({Population:N0})";
}
```

**Fluent API** (in `OnModelCreating`) — more powerful, keeps entities clean:
```csharp
protected override void OnModelCreating(ModelBuilder mb)
{
    mb.Entity<City>(e =>
    {
        e.ToTable("Cities");
        e.HasKey(c => c.Id);
        e.Property(c => c.Name).IsRequired().HasMaxLength(100);
        e.HasIndex(c => c.Name).IsUnique();
    });

    // relationships
    mb.Entity<Landmark>()
      .HasOne(l => l.City)
      .WithMany(c => c.Landmarks)
      .HasForeignKey(l => l.CityId)
      .OnDelete(DeleteBehavior.Cascade);
}
```

## Relationships

| Type | Shape |
|---|---|
| One-to-many | `City` has `List<Landmark>`; `Landmark` has `CityId` + `City` |
| Many-to-many | `Student` has `List<Course>` and `Course` has `List<Student>` (EF Core creates the join table automatically) |
| One-to-one | `User` ↔ `Profile`, each with a reference navigation |

**Navigation properties** let you traverse relationships in C# (`city.Landmarks`, `landmark.City`).

## Migrations

Migrations turn model changes into versioned DB schema changes.

```bash
dotnet ef migrations add InitialCreate    # generate a migration from current model
dotnet ef database update                  # apply pending migrations to the DB
dotnet ef migrations add AddPopulationIndex
dotnet ef database update
dotnet ef migrations remove                # undo the last (unapplied) migration
dotnet ef migrations list
```

## CRUD

```csharp
using var db = new AppDbContext();

// CREATE
var cairo = new City { Name = "Cairo", Population = 9_500_000 };
db.Cities.Add(cairo);
await db.SaveChangesAsync();          // INSERT runs here; cairo.Id is populated

// READ
var all     = await db.Cities.ToListAsync();
var byId     = await db.Cities.FindAsync(1);                  // by primary key (checks cache first)
var one      = await db.Cities.FirstOrDefaultAsync(c => c.Name == "Cairo");
var big      = await db.Cities.Where(c => c.Population > 1_000_000)
                              .OrderByDescending(c => c.Population)
                              .ToListAsync();

// UPDATE — modify a tracked entity, then save
cairo.Population = 10_000_000;
await db.SaveChangesAsync();          // EF detects the change → UPDATE

// DELETE
db.Cities.Remove(cairo);
await db.SaveChangesAsync();          // DELETE
```

`SaveChanges`/`SaveChangesAsync` wraps all pending changes in a **transaction**.

## Querying = LINQ, translated to SQL

Everything in Part 2 works here — but on `IQueryable`, so it runs as SQL on the server:

```csharp
var page = await db.Cities
    .Where(c => c.Population > 500_000)
    .OrderBy(c => c.Name)
    .Skip(20).Take(10)                 // SQL paging
    .Select(c => new CityDto(c.Name, c.Population))   // projection → only these columns
    .ToListAsync();
```

Projecting with `Select` to a DTO is good practice: EF fetches only the columns you need.

## Loading related data

```csharp
// EAGER loading — fetch related rows in the same query
var withLandmarks = await db.Cities
    .Include(c => c.Landmarks)              // JOIN landmarks
        .ThenInclude(l => l.Photos)         // and their photos
    .ToListAsync();

// EXPLICIT loading — load later, on demand
var city = await db.Cities.FindAsync(1);
await db.Entry(city).Collection(c => c.Landmarks).LoadAsync();

// LAZY loading — auto-load on first access (needs proxies + virtual navs; off by default)
```

## Tracking vs no-tracking

By default EF **tracks** entities it returns, so it can detect changes for `SaveChanges`. For read-only queries, disable tracking for speed/memory:

```csharp
var readOnly = await db.Cities.AsNoTracking().ToListAsync();   // faster, can't be updated+saved
```

## Async methods

Use the async variants for all DB I/O: `ToListAsync`, `FirstOrDefaultAsync`, `SingleOrDefaultAsync`, `FindAsync`, `AnyAsync`, `CountAsync`, `SumAsync`, `SaveChangesAsync`. (`using Microsoft.EntityFrameworkCore;` brings the async LINQ extensions.)

## Common pitfalls (interview/exam favorites)

- **N+1 queries** — accessing a navigation inside a loop fires one query per row. Fix with `Include` (or a projection that pulls what you need).
- **Materializing too early** — `ToList()` then `Where()` loads the whole table into memory. Keep it `IQueryable`, filter first, materialize last.
- **Forgetting `SaveChanges`** — changes aren't persisted until you call it.
- **Tracking on big read-only queries** — use `AsNoTracking`.
- **Untranslatable LINQ** — if a method can't become SQL, EF throws (or, badly, evaluates client-side). Keep query lambdas to things SQL understands; do C#-only logic after materializing.
- **One `DbContext` per unit of work** — it's not thread-safe and shouldn't be long-lived/shared. In ASP.NET Core, register it scoped via DI.

```csharp
// ASP.NET Core dependency injection (Program.cs)
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
// then inject AppDbContext into controllers/services via the constructor
```

---

# Appendix

## A. `dotnet` & EF CLI cheat sheet

```bash
dotnet new console -o App        dotnet run         dotnet build
dotnet add package <Name>        dotnet restore     dotnet test
dotnet ef migrations add <Name>  dotnet ef database update
dotnet ef migrations remove      dotnet ef dbcontext scaffold "<conn>" Microsoft.EntityFrameworkCore.SqlServer
```

## B. Naming conventions

| Element | Convention | Example |
|---|---|---|
| Class, method, property, enum | PascalCase | `CityRepository`, `GetAll`, `Population` |
| Local variable, parameter | camelCase | `cityName`, `pageSize` |
| Private field | `_camelCase` | `_items` |
| Interface | `I` + PascalCase | `IRepository` |
| Constant | PascalCase | `MaxRetries` |
| Async method | …`Async` | `SaveChangesAsync` |

## C. LINQ ↔ SQL quick map

| LINQ | SQL |
|---|---|
| `Where` | `WHERE` |
| `Select` | `SELECT` (columns) |
| `OrderBy` / `ThenBy` | `ORDER BY` |
| `GroupBy` | `GROUP BY` |
| `Join` | `INNER JOIN` |
| `Skip(n).Take(m)` | `OFFSET n ROWS FETCH NEXT m` |
| `Count` / `Sum` / `Avg` | `COUNT` / `SUM` / `AVG` |
| `Any` | `EXISTS` |
| `Distinct` | `DISTINCT` |

## D. Study checklist — practice these to be ready

1. Scaffold and run a console app and a Web API with `dotnet new`.
2. Write a class with properties, a constructor, a method; make a `record` and see value equality + `with`.
3. Use `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>` for a small dataset.
4. Rewrite a `foreach`-loop transformation as a LINQ chain (`Where` → `OrderBy` → `Select`), in both syntaxes.
5. `GroupBy` a list and produce a summary (count + sum per group).
6. Build an EF Code-First model with a one-to-many relationship; run `migrations add` + `database update`.
7. Do full CRUD with `SaveChangesAsync`; query with LINQ + `Include`; try `AsNoTracking`.
8. Cause an N+1, then fix it with `Include` — and watch the generated SQL.
9. Make every DB call `async`/`await`.
10. Reproduce the "`ToList()` too early" pitfall and correct it.

> **One line to remember:** *C# gives you the types & objects, LINQ gives you the queries, EF Core turns those queries into SQL and your classes into tables.*
