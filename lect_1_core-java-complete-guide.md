# Core Java: The Complete Guide

### From your first program to JVM internals, concurrency and JDBC

> **Who this guide is for:** beginners learning Java properly from the start, and experienced developers filling gaps before moving on to Spring Boot (the earlier guides in this series build on everything here).
>
> **How to use it:** each part starts with its learning objectives. Every section explains the theory, shows runnable code, and ends with key takeaways. Diagrams illustrate memory, control flow and internals. Exercises close each part.

---

## Java versions used

| Version | Status (December 2026) | Use in this guide |
| --- | --- | --- |
| **Java 25** | Current **LTS** (September 2025) | Baseline: all examples compile on Java 25 unless marked otherwise |
| Java 21 | Previous LTS | Most examples work; differences are noted |
| Java 26 | Feature release (March 2026) | Mentioned where relevant |
| Java 27 | Latest feature release (September 2026) | G1 default everywhere, compact object headers by default |
| Java 28 | Expected March 2027 | Not covered |

Preview features (still subject to change) are marked **(preview)** and need `--enable-preview`.

### Running examples

```bash
java --version                       # check your JDK
java Hello.java                      # run a single source file directly (no javac needed)
javac -d out src/com/shop/*.java && java -cp out com.shop.Main
jshell                               # interactive experiments
```

The running example throughout is a small **online shop** (products, orders, customers), the same domain as the ShopSphere microservices in the Spring Boot guides.

---

## Roadmap

| Part | Topic | Part | Topic |
| --- | --- | --- | --- |
| 1 | Introduction and setup | 9 | Collections Framework |
| 2 | Variables, data types, operators | 10 | Generics |
| 3 | Control flow | 11 | Java 8+ and modern Java |
| 4 | Methods | 12 | Multithreading and concurrency |
| 5 | Object-oriented programming | 13 | File handling and I/O |
| 6 | Packages and access modifiers | 14 | Memory management and JVM internals |
| 7 | Arrays and strings | 15 | Advanced core Java and JDBC |
| 8 | Exception handling | | |

---

# Part 1: Java Introduction and Environment Setup

**Learning objectives:** explain what Java is and how it runs; install a JDK and IntelliJ IDEA; compile, run and structure programs; use JShell; understand Java's release model.

## 1.1 Introduction to Java and Its Features

Java is a general-purpose, statically typed, object-oriented language created by James Gosling at Sun Microsystems (released 1995), now stewarded by Oracle and developed in the open through **OpenJDK**. Its founding promise was **"write once, run anywhere"**: source compiles to platform-neutral **bytecode** that runs on any JVM.

| Feature | Meaning | Example consequence |
| --- | --- | --- |
| Platform independent | Bytecode runs on any OS with a JVM | Same `.jar` on Windows, Linux, macOS |
| Object-oriented | Programs are built from classes and objects | Encapsulation, inheritance, polymorphism |
| Statically typed | Types checked at compile time | Many bugs caught before running |
| Strongly typed | No silent unsafe conversions | `int x = "5";` doesn't compile |
| Automatic memory management | Garbage collector frees unused objects | No `free()`/`delete`; fewer memory bugs |
| Robust | Exceptions, no pointer arithmetic, array bounds checks | Crashes become catchable errors |
| Secure | Bytecode verification, no direct memory access | Safer execution of code |
| Multithreaded | Threads built into the language and libraries | Virtual threads scale to millions of tasks |
| High performance | JIT compilation to native code | Hot code runs close to C++ speed |
| Huge ecosystem | Libraries, frameworks (Spring), tools | Solutions exist for most problems |
| Backward compatible | Old code keeps running on new JVMs | Upgrades are usually smooth |

### Where Java is used

Enterprise back ends and microservices (Spring Boot), Android (via its own runtime), big data (Kafka, Hadoop, Spark parts), financial systems, cloud-native services, desktop tools (IntelliJ itself), and embedded systems.

### Key takeaways

- Java compiles to bytecode that runs on the JVM anywhere.
- It is object-oriented, statically and strongly typed, garbage-collected and multithreaded.
- Its ecosystem and backward compatibility make it a long-term enterprise choice.

---

## 1.2 Java Editions: Java SE, Jakarta EE

| Edition | What it is | Contents |
| --- | --- | --- |
| **Java SE** (Standard Edition) | The core platform | Language, JVM, core libraries (`java.lang`, `java.util`, `java.io`, `java.net`, `java.time`, concurrency, JDBC) |
| **Jakarta EE** (formerly Java EE) | Enterprise specifications on top of SE, now at the Eclipse Foundation | Servlets, JPA, CDI, Bean Validation, JAX-RS, JMS; packages renamed `javax.*` → `jakarta.*` |
| Java ME (Micro Edition) | Subset for constrained devices | Largely legacy |
| Java Card | Smart cards | Niche |

```mermaid
flowchart TB
    JEE["Jakarta EE<br/>Servlet, JPA, CDI, JAX-RS, Validation"] --> SE["Java SE<br/>language + JVM + core libraries"]
    SPRING["Spring Boot<br/>uses SE + selected Jakarta specs"] --> SE
    SPRING -.-> JEE
```

Spring Boot is not Jakarta EE, but it uses several Jakarta specifications (Servlet, JPA, Bean Validation). This guide covers **Java SE**.

### Key takeaways

- Java SE is the core language and libraries; this guide covers it.
- Jakarta EE is the enterprise specification set (formerly Java EE) using `jakarta.*` packages.
- Spring Boot builds on Java SE and uses some Jakarta specs.

---

## 1.3 JDK, JRE, and JVM

```mermaid
flowchart TB
    subgraph JDK["JDK: Java Development Kit"]
        TOOLS["Tools: javac, java, jshell, jar, javadoc,<br/>jdb, jlink, jpackage, jcmd, jfr..."]
        subgraph JRE["Runtime (what a JRE used to be)"]
            LIBS["Class libraries<br/>java.base, java.sql, java.net.http..."]
            subgraph JVM["JVM: Java Virtual Machine"]
                CL[Class loader]
                RDA[Runtime data areas]
                EE["Execution engine<br/>interpreter + JIT + GC"]
            end
        end
    end
```

| Component | Role |
| --- | --- |
| **JVM** | Abstract machine that loads, verifies and executes bytecode; manages memory (GC) and threads; compiles hot code with the JIT |
| **JRE** | JVM + class libraries: everything needed to *run* Java |
| **JDK** | JRE + development tools: everything needed to *build* Java |

Since Java 11, vendors ship only the JDK; a minimal custom runtime for deployment is created with `jlink` (see the Docker guide). The JVM is a **specification**; HotSpot (in OpenJDK) is the main implementation, others include OpenJ9 and GraalVM.

### Key takeaways

- JVM executes bytecode; JRE = JVM + libraries; JDK = JRE + tools.
- Developers install a JDK; deployments can use a trimmed `jlink` runtime.
- HotSpot is the standard JVM implementation.

---

## 1.4 Installing and Configuring JDK

### Choose a distribution

All are builds of OpenJDK with the same features; they differ in licensing and support.

| Distribution | Notes |
| --- | --- |
| Eclipse Temurin (Adoptium) | Free, widely used default |
| Oracle JDK | Free under Oracle's terms for current releases; commercial support available |
| Amazon Corretto, Microsoft Build of OpenJDK, Azul Zulu, BellSoft Liberica, Red Hat build | Free builds with vendor support options |

### Install

```bash
# macOS (Homebrew)
brew install --cask temurin@25

# Linux with SDKMAN! (also macOS/WSL) — easy switching between versions
curl -s "https://get.sdkman.io" | bash
sdk list java
sdk install java 25-tem
sdk use java 21-tem          # switch in this shell

# Windows
winget install EclipseAdoptium.Temurin.25.JDK
```

### Configure

| Variable | Purpose | Example |
| --- | --- | --- |
| `JAVA_HOME` | Tools (Maven, Gradle, IDEs) find the JDK here | `/Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home` |
| `PATH` | Makes `java`/`javac` available in the terminal | `$JAVA_HOME/bin` prepended |

```bash
java --version
javac --version
echo $JAVA_HOME
```

### Key takeaways

- Any OpenJDK distribution works; Temurin is a common free choice.
- Set `JAVA_HOME` and put `$JAVA_HOME/bin` on `PATH`.
- SDKMAN! (or similar) makes switching JDK versions easy.

---

## 1.5 Setting up IntelliJ IDEA

1. Install IntelliJ IDEA (Community Edition is free; Ultimate adds Spring and web tooling).
2. **New Project** → Java → build system *Maven* (or Gradle/IntelliJ) → JDK: select or download JDK 25.
3. IntelliJ creates `src/main/java` and a `Main` class.

| Feature | Shortcut (Windows/Linux · macOS) |
| --- | --- |
| Run | Shift+F10 · Ctrl+R |
| Debug | Shift+F9 · Ctrl+D |
| Search everywhere | Double Shift |
| Generate (constructors, getters, equals/hashCode) | Alt+Insert · Cmd+N |
| Show intention actions / quick fixes | Alt+Enter · Option+Enter |
| Reformat code | Ctrl+Alt+L · Cmd+Option+L |
| Rename | Shift+F6 |
| Go to declaration | Ctrl+B · Cmd+B |

Set **Project Structure → Project → SDK and language level** to 25. Use the debugger early: breakpoints, step over/into, evaluate expressions; it's the best way to understand code.

### Key takeaways

- Create a Maven project with JDK 25 in IntelliJ.
- Learn run/debug/generate/quick-fix shortcuts early.
- Match the project language level to the JDK.

---

## 1.6 Compiling and Executing Java Programs

```java
// Hello.java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Shop!");
    }
}
```

```bash
javac Hello.java        # produces Hello.class (bytecode)
java Hello              # JVM loads Hello.class and runs main
java Hello.java         # source-file mode: compiles in memory and runs (Java 11+; multi-file since 22)
```

```mermaid
flowchart LR
    SRC["Hello.java<br/>(source)"] -->|javac| BC["Hello.class<br/>(bytecode)"]
    BC -->|java| JVM[JVM]
    JVM --> CL[Class loader] --> VER[Bytecode verifier] --> EXE["Interpreter / JIT"]
    EXE --> OUT["Hello, Shop!"]
```

### Packages and classpath

```bash
# src/com/shop/App.java declares: package com.shop;
javac -d out src/com/shop/App.java
java -cp out com.shop.App          # -cp (classpath) tells the JVM where classes live
jar --create --file shop.jar --main-class com.shop.App -C out .
java -jar shop.jar
```

### Key takeaways

- `javac` compiles `.java` to `.class` bytecode; `java` runs it on the JVM.
- Single-file programs can run directly with `java File.java`.
- The classpath tells the JVM where to find compiled classes and jars.

---

## 1.7 Understanding Java Program Structure

```java
// File: src/com/shop/OrderApp.java
package com.shop;                                // 1. package declaration (optional, first statement)

import java.time.LocalDate;                      // 2. imports
import java.util.List;

/**                                             // 3. Javadoc comment
 * Prints a small order summary.
 */
public class OrderApp {                          // 4. class declaration (public class name = file name)

    private static final double TAX_RATE = 0.19; // 5. fields (here a constant)

    public static void main(String[] args) {     // 6. entry point
        List<Double> prices = List.of(19.99, 5.50);
        double total = subtotal(prices) * (1 + TAX_RATE);
        System.out.printf("Order on %s: %.2f%n", LocalDate.now(), total);
    }

    static double subtotal(List<Double> prices) { // 7. other methods
        double sum = 0;
        for (double p : prices) sum += p;
        return sum;
    }
}
```

| Element | Rule |
| --- | --- |
| One `public` top-level class per file | Its name must match the file name |
| Package | Mirrors the directory path (`com/shop/`) |
| Statements | End with `;`; blocks use `{ }` |
| Comments | `//` line, `/* */` block, `/** */` Javadoc (Markdown `///` doc comments since Java 23) |
| Case-sensitive | `Main` ≠ `main` |

### Key takeaways

- A file has: package, imports, then type declarations.
- The public class name matches the file name; packages match directories.
- Methods and fields live inside classes.

---

## 1.8 main() Method

```java
public static void main(String[] args)
```

| Part | Why |
| --- | --- |
| `public` | The JVM must access it from outside |
| `static` | Called without creating an object |
| `void` | Returns nothing; use `System.exit(code)` for exit codes |
| `String[] args` | Command-line arguments |

```java
public class Greet {
    public static void main(String[] args) {
        String name = args.length > 0 ? args[0] : "customer";
        System.out.println("Welcome, " + name);
    }
}
```

```bash
java Greet.java Alice      # Welcome, Alice
```

### Simpler entry points (Java 25)

Java 25 finalized **compact source files and instance main methods**: small programs can skip the class declaration, `static`, and the parameter:

```java
// Hello.java (Java 25)
void main() {
    IO.println("Hello, Shop!");      // java.lang.IO: simple console I/O
}
```

The classic `public static void main(String[] args)` remains the standard for real applications and is what frameworks expect.

### Key takeaways

- `public static void main(String[] args)` is the classic entry point.
- `args` holds command-line arguments; use `System.exit` for exit codes.
- Java 25 allows compact `void main()` programs for learning and scripts.

---

## 1.9 Java Source Files and Bytecode

Bytecode is the instruction set of the JVM: compact, stack-based, platform-neutral. Inspect it with `javap`:

```java
public class Add {
    static int add(int a, int b) { return a + b; }
}
```

```bash
javac Add.java
javap -c Add
```

```
static int add(int, int);
  Code:
     0: iload_0        // push local variable 0 (a)
     1: iload_1        // push local variable 1 (b)
     2: iadd           // pop two ints, push their sum
     3: ireturn        // return int on top of stack
```

| `.class` file contains | Purpose |
| --- | --- |
| Magic number `CAFEBABE` + version | Identifies class files; the version says which JDK can run it |
| Constant pool | Names, strings, method references |
| Fields and methods | With bytecode and metadata |
| Attributes | Line numbers, annotations, generic signatures |

Compile for an older Java version with `javac --release 21 ...`, which checks against that version's API too. A class compiled for a newer version fails on an older JVM with `UnsupportedClassVersionError`.

### Key takeaways

- `javac` produces stack-based bytecode in `.class` files.
- `javap -c` shows bytecode, useful to understand what the compiler generates.
- Use `--release N` to target older JVMs safely.

---

## 1.10 JShell Introduction

JShell (Java 9+) is a REPL: type expressions and see results immediately.

```
$ jshell
jshell> int qty = 3
qty ==> 3
jshell> double price = 19.99
price ==> 19.99
jshell> qty * price
$3 ==> 59.97
jshell> String greet(String n) { return "Hi " + n; }
|  created method greet(String)
jshell> greet("Bob")
$5 ==> "Hi Bob"
jshell> import java.time.*
jshell> LocalDate.now().plusDays(3)
$7 ==> 2026-12-17
jshell> /vars
jshell> /methods
jshell> /exit
```

| Command | Effect |
| --- | --- |
| `/list` | Show entered snippets |
| `/vars`, `/methods`, `/types` | Show declarations |
| `/edit` | Edit a snippet |
| `/open file.jsh` | Load a script |
| `/help` | Help |

Semicolons are optional for single statements; checked exceptions don't need handling at the top level.

### Key takeaways

- JShell evaluates Java snippets interactively.
- Ideal for trying APIs and learning syntax.
- Use `/vars`, `/methods`, `/list` to inspect the session.

---

## 1.11 Understanding Java Versions and LTS Releases

Since Java 10 (2018), a new **feature release ships every six months** (March and September). Every two years one is designated **LTS** (long-term support) by vendors.

```mermaid
timeline
    title Java releases
    2014 : Java 8 (LTS) lambdas, streams
    2018 : Java 11 (LTS) var in lambdas, HTTP client
    2021 : Java 17 (LTS) records, sealed classes
    2023 : Java 21 (LTS) virtual threads, pattern matching for switch
    2025 : Java 25 (LTS) compact source files, scoped values
    2026 : Java 26 (March) and Java 27 (September)
```

| Type | Support | Who uses it |
| --- | --- | --- |
| LTS (8, 11, 17, 21, 25) | Years of updates from vendors | Most production systems |
| Feature releases (22, 23, 24, 26, 27) | Until the next release (~6 months) | Early adopters, teams that upgrade continuously |

### How features arrive

| Stage | Meaning |
| --- | --- |
| Incubator | Experimental API in a `jdk.incubator.*` module |
| Preview | Fully specified but may change; requires `--enable-preview` |
| Final | Permanent part of the platform |

Features evolve through JEPs (JDK Enhancement Proposals). Example: pattern matching for `switch` previewed in Java 17 to 20, final in 21.

### Key takeaways

- Feature releases every six months; LTS every two years (25 is the current LTS).
- Production usually runs LTS versions; keep up with patch updates.
- Preview features need `--enable-preview` and can change.

---

## Part 1 exercises

1. Install JDK 25, verify with `java --version`, and run `Hello.java` both with `javac`/`java` and directly in source-file mode.
2. Write a program that prints all command-line arguments with their index.
3. Use `javap -c` on a method with a loop and identify the jump instructions.
4. In JShell, explore `LocalDate`, `Math` and `String` methods for 10 minutes.

---

# Part 2: Variables, Data Types and Operators

**Learning objectives:** declare variables and constants; master primitive and reference types; understand variable kinds and conversions; use wrapper classes, autoboxing and `var`; apply every operator and know precedence rules.

## 2.1 Variables and Constants

A **variable** is a named storage location with a type. A **constant** is a variable whose value can't change after initialization (`final`).

```java
int quantity = 2;                     // declaration + initialization
double price;                         // declaration
price = 19.99;                        // assignment
quantity = quantity + 1;              // reassignment

final double TAX_RATE = 0.19;         // local constant
// TAX_RATE = 0.2;                    // compile error

public class Shop {
    public static final int MAX_ITEMS_PER_ORDER = 50;   // class constant
}
```

| Rule | Example |
| --- | --- |
| Names start with letter, `_` or `$`; then letters/digits | `orderTotal`, `item2` |
| Case-sensitive, no keywords | `class` is invalid |
| camelCase for variables and methods | `unitPrice` |
| UPPER_SNAKE_CASE for constants | `MAX_ITEMS_PER_ORDER` |
| Local variables must be assigned before use | Compiler enforces "definite assignment" |

`final` on a reference means the **reference** can't change; the object it points to may still be mutable (section 15.10).

### Key takeaways

- Variables have a type, a name and a value; constants are `final`.
- Use camelCase for variables, UPPER_SNAKE_CASE for `static final` constants.
- Locals must be definitely assigned before use.

---

## 2.2 Primitive Data Types

Java has eight primitive types: they store values directly, not references.

| Type | Size | Range / values | Default (fields) | Example |
| --- | --- | --- | --- | --- |
| `byte` | 8 bit | -128 to 127 | 0 | `byte b = 10;` |
| `short` | 16 bit | -32,768 to 32,767 | 0 | `short s = 1000;` |
| `int` | 32 bit | about ±2.1 billion | 0 | `int qty = 3;` |
| `long` | 64 bit | about ±9.2 × 10¹⁸ | 0L | `long id = 9_000_000_000L;` |
| `float` | 32 bit | ~7 decimal digits | 0.0f | `float f = 1.5f;` |
| `double` | 64 bit | ~15–16 decimal digits | 0.0 | `double d = 19.99;` |
| `char` | 16 bit | Unicode UTF-16 code unit `'\u0000'`–`'￿'` | `'\u0000'` | `char c = 'A';` |
| `boolean` | JVM-dependent | `true`, `false` | false | `boolean paid = true;` |

### Literals

```java
int million = 1_000_000;          // underscores for readability
int hex = 0xFF, bin = 0b1010, oct = 017;
long big = 10_000_000_000L;       // L suffix required beyond int range
float rate = 0.19f;               // f suffix; 0.19 alone is a double
char euro = '€';             // €
```

### Overflow and floating-point pitfalls

```java
int max = Integer.MAX_VALUE;
System.out.println(max + 1);                  // -2147483648: silent overflow
System.out.println(Math.addExact(max, 1));    // throws ArithmeticException

System.out.println(0.1 + 0.2);                // 0.30000000000000004
System.out.println(1.0 / 0);                  // Infinity
System.out.println(0.0 / 0);                  // NaN
```

**Never use `float`/`double` for money**: binary floating point can't represent most decimal fractions exactly. Use `BigDecimal` or integer cents (section 15.15).

### Key takeaways

- Eight primitives: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`.
- Integer arithmetic overflows silently; use `Math.*Exact` when it matters.
- Floating point is approximate: use `BigDecimal` for money.

---

## 2.3 Reference Data Types

Everything that isn't primitive is a **reference type**: classes, interfaces, arrays, enums, records. A reference variable holds a **reference** (pointer) to an object on the heap, or `null`.

```java
String name = "Alice";
int[] quantities = {1, 2, 3};
Product p = new Product("Mug", 12.90);
Product q = p;            // q and p refer to the same object
q.setPrice(9.90);
System.out.println(p.getPrice());   // 9.90: same object
Product none = null;      // refers to nothing
// none.getPrice();       // NullPointerException at runtime
```

```mermaid
flowchart LR
    subgraph stack["Stack (method frame)"]
        P["p (reference)"]
        Q["q (reference)"]
        QTY["qty = 3 (primitive value)"]
    end
    subgraph heap["Heap"]
        OBJ["Product<br/>name='Mug', price=9.90"]
    end
    P --> OBJ
    Q --> OBJ
```

| | Primitive | Reference |
| --- | --- | --- |
| Stores | The value | A reference to an object |
| Default (fields) | 0 / false | `null` |
| `==` compares | Values | Identity (same object?) |
| Can be `null` | No | Yes |
| Methods | No | Yes |

### Key takeaways

- Reference variables point to heap objects; primitives hold values directly.
- Copying a reference shares the object.
- `==` on references compares identity, not content (use `equals`).

---

## 2.4 Local, Instance, and Static Variables

```java
public class Cart {
    private static int cartsCreated = 0;          // static (class) variable: one per class
    private final List<String> items = new ArrayList<>();   // instance variable: one per object
    private double total;                         // instance variable, default 0.0

    public Cart() { cartsCreated++; }

    public void add(String item, double price) {  // parameters are local variables
        double discounted = price * 0.95;         // local variable: exists during this call
        items.add(item);
        total += discounted;
    }

    public static int cartsCreated() { return cartsCreated; }
}
```

| Kind | Declared | Lifetime | Default value | Stored |
| --- | --- | --- | --- | --- |
| Local | Inside a method/block | Until the block ends | **None**: must initialize | Stack frame |
| Instance | In the class, without `static` | As long as the object | 0/false/null | Heap (inside the object) |
| Static | In the class, with `static` | As long as the class is loaded | 0/false/null | With class data (heap) |

```mermaid
flowchart LR
    CLASS["Cart class data<br/>cartsCreated = 2"]
    C1["Cart object 1<br/>items, total"] --> CLASS
    C2["Cart object 2<br/>items, total"] --> CLASS
```

### Key takeaways

- Locals live in a method call and must be initialized.
- Instance variables belong to each object; static variables are shared by the class.
- Avoid mutable static state: it's global and complicates testing and concurrency.

---

## 2.5 Type Casting and Type Conversion

**Conversion** changes a value from one type to another. **Casting** is the explicit syntax `(type) value`.

```mermaid
flowchart LR
    B[byte] --> S[short] --> I[int] --> L[long] --> F[float] --> D[double]
    C[char] --> I
```

Arrows show **widening** conversions (automatic). The reverse direction is **narrowing** (needs a cast, may lose data).

| Conversion | Example | Notes |
| --- | --- | --- |
| Widening primitive | `long l = 42;` | Automatic, safe (except `long`→`float/double` may lose precision) |
| Narrowing primitive | `int i = (int) 3.99;` → 3 | Truncates toward zero |
| Narrowing with overflow | `byte b = (byte) 200;` → -56 | Keeps the low 8 bits |
| String to number | `Integer.parseInt("42")` | Throws `NumberFormatException` if invalid |
| Number to String | `String.valueOf(42)`, `"" + 42` | |
| Reference upcast | `Object o = "text";` | Automatic |
| Reference downcast | `String s = (String) o;` | Checked at runtime: `ClassCastException` if wrong |

```java
Object o = "Mug";
if (o instanceof String s) {          // pattern matching (Java 16+): test and cast in one step
    System.out.println(s.length());
}
```

### Key takeaways

- Widening is automatic; narrowing needs a cast and can lose data.
- Parse strings with `Integer.parseInt`/`Double.parseDouble` and handle errors.
- Prefer `instanceof` patterns over manual downcasts.

---

## 2.6 Implicit and Explicit Conversion

### Implicit (automatic)

```java
int qty = 3;
double price = 19.99;
double total = qty * price;     // qty promoted to double

byte a = 10, b = 20;
// byte c = a + b;              // compile error: a + b is int (binary numeric promotion)
int c = a + b;

short s = 10;
s += 5;                         // OK: compound assignment includes an implicit cast
char ch = 'A';
int code = ch + 1;              // 66
```

**Binary numeric promotion:** in arithmetic, `byte`, `short` and `char` become `int`; if either operand is `long`/`float`/`double`, both become the widest of those.

### Explicit (casts)

```java
double avg = 7 / 2;             // 3.0: integer division happens first!
double avg2 = (double) 7 / 2;   // 3.5
int percent = (int) (0.237 * 100);   // 23
long rounded = Math.round(2.5);      // 3 (use Math.round for rounding, not casts)
```

| Situation | Implicit or explicit |
| --- | --- |
| Smaller → larger numeric type | Implicit |
| Larger → smaller numeric type | Explicit cast |
| Constant fits target (`byte b = 10;`) | Implicit (compile-time constant) |
| Compound assignment (`+=`) | Implicit narrowing cast |
| Subclass → superclass reference | Implicit |
| Superclass → subclass reference | Explicit cast (or pattern) |

### Key takeaways

- Arithmetic promotes small integer types to `int`.
- Integer division truncates: cast before dividing when you need decimals.
- Compound assignments hide narrowing casts; watch for overflow.

---

## 2.7 Wrapper Classes

Each primitive has a wrapper class in `java.lang`, so values can be used where objects are required (collections, generics, `null`).

| Primitive | Wrapper | Useful methods |
| --- | --- | --- |
| `byte` | `Byte` | `parseByte` |
| `short` | `Short` | `parseShort` |
| `int` | `Integer` | `parseInt`, `valueOf`, `MAX_VALUE`, `compare`, `toBinaryString` |
| `long` | `Long` | `parseLong` |
| `float` | `Float` | `parseFloat`, `isNaN` |
| `double` | `Double` | `parseDouble`, `compare` |
| `char` | `Character` | `isDigit`, `isLetter`, `toUpperCase` |
| `boolean` | `Boolean` | `parseBoolean` |

```java
Integer stock = Integer.valueOf(15);
int n = Integer.parseInt("120");
String bits = Integer.toBinaryString(10);       // "1010"
boolean digit = Character.isDigit('7');         // true
Integer unknown = null;                         // wrappers can be null (e.g. "not set")
List<Integer> quantities = List.of(1, 2, 3);    // generics need objects
```

### Caching and equality

```java
Integer a = 127, b = 127;
System.out.println(a == b);        // true: values -128..127 are cached
Integer x = 128, y = 128;
System.out.println(x == y);        // false: different objects
System.out.println(x.equals(y));   // true: always compare wrappers with equals
```

### Key takeaways

- Wrappers turn primitives into objects for collections, generics and nullability.
- Use `parseXxx` and `valueOf` for conversion.
- Compare wrappers with `equals`, never `==`.

---

## 2.8 Autoboxing and Unboxing

**Autoboxing** converts a primitive to its wrapper automatically; **unboxing** does the reverse.

```java
List<Integer> qty = new ArrayList<>();
qty.add(5);                    // autoboxing: Integer.valueOf(5)
int first = qty.get(0);        // unboxing: qty.get(0).intValue()

Integer maybe = null;
// int bad = maybe;            // NullPointerException during unboxing
```

### Performance trap

```java
Long sum = 0L;                       // wrapper!
for (long i = 0; i < 1_000_000; i++) {
    sum += i;                        // unbox, add, box a new Long: a million objects
}
long fast = 0L;                      // primitive: no allocation
```

### Overloading surprise

```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
list.remove(1);                       // remove(int index): removes 20
list.remove(Integer.valueOf(10));     // remove(Object): removes 10
```

### Key takeaways

- The compiler inserts `valueOf`/`xxxValue` calls automatically.
- Unboxing `null` throws `NullPointerException`.
- Avoid wrappers in hot loops; watch overloads like `List.remove`.

---

## 2.9 var Keyword

`var` (Java 10+) lets the compiler infer a **local variable's** type from its initializer. The variable is still statically typed.

```java
var name = "Mug";                              // String
var prices = new ArrayList<Double>();          // ArrayList<Double>
var ordersByCustomer = new HashMap<String, List<Order>>();
for (var entry : ordersByCustomer.entrySet()) { /* Map.Entry<String, List<Order>> */ }
try (var reader = Files.newBufferedReader(path)) { /* BufferedReader */ }
```

| Allowed | Not allowed |
| --- | --- |
| Local variables with initializers | Fields, method parameters, return types |
| `for` loops, try-with-resources | `var x;` (no initializer) |
| Lambda parameters (`(var a, var b) -> ...`, Java 11) | `var x = null;` |
| | Array initializer `var a = {1, 2};` |

### Guidelines

| Use `var` when | Avoid when |
| --- | --- |
| The type is obvious from the right side (`new`, factory method name) | The type isn't clear (`var result = service.process(x);`) |
| Long generic types add noise | You rely on a specific interface type (`List` vs `ArrayList`) |

```java
var list = new ArrayList<String>();   // type is ArrayList<String>, not List<String>
var n = 10;                           // int; var l = 10L is long
```

### Key takeaways

- `var` infers local variable types; Java stays statically typed.
- Only for locals with initializers, loops, try-with-resources and lambda parameters.
- Use it where it improves readability, not where it hides important types.

---

## 2.10 Arithmetic Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition (and string concatenation) | `7 + 2` | 9 |
| `-` | Subtraction | `7 - 2` | 5 |
| `*` | Multiplication | `7 * 2` | 14 |
| `/` | Division (integer division truncates) | `7 / 2` · `7.0 / 2` | 3 · 3.5 |
| `%` | Remainder (sign follows the dividend) | `7 % 2` · `-7 % 2` | 1 · -1 |

```java
int items = 17, perBox = 5;
int boxes = items / perBox;                 // 3
int leftover = items % perBox;              // 2
int boxesNeeded = (items + perBox - 1) / perBox;   // 4 (ceiling division)
boolean even = items % 2 == 0;
int floorMod = Math.floorMod(-7, 3);        // 2 (always non-negative for positive divisor)
// int crash = 5 / 0;                       // ArithmeticException; 5.0 / 0 → Infinity
```

### Key takeaways

- `/` on integers truncates; `%` gives the remainder.
- Integer division by zero throws; floating-point division gives Infinity/NaN.
- Use `Math.floorMod` for always-positive modulo.

---

## 2.11 Relational Operators

| Operator | Meaning | Example |
| --- | --- | --- |
| `==` | Equal | `qty == 0` |
| `!=` | Not equal | `status != Status.PAID` |
| `>` `<` `>=` `<=` | Comparisons | `price >= 100` |
| `instanceof` | Type test | `obj instanceof Product p` |

```java
double a = 0.1 + 0.2;
System.out.println(a == 0.3);                      // false!
System.out.println(Math.abs(a - 0.3) < 1e-9);      // compare doubles with a tolerance

String s1 = new String("mug"), s2 = "mug";
System.out.println(s1 == s2);                      // false: different objects
System.out.println(s1.equals(s2));                 // true
```

### Key takeaways

- Relational operators produce `boolean`.
- Don't compare doubles with `==`; use a tolerance or `BigDecimal.compareTo`.
- Use `equals` for object content, `==` for identity and primitives.

---

## 2.12 Logical Operators

| Operator | Meaning | Short-circuit? |
| --- | --- | --- |
| `&&` | AND | Yes: right side skipped if left is false |
| `\|\|` | OR | Yes: right side skipped if left is true |
| `!` | NOT | — |
| `&`, `\|` (on booleans) | AND / OR | No: both sides always evaluated |
| `^` (on booleans) | XOR | No |

```java
Customer c = findCustomer(id);
if (c != null && c.isActive()) { ... }        // safe: isActive() not called when c is null

boolean freeShipping = total >= 50 || customer.isPremium();
boolean exactlyOneCoupon = hasPercentCoupon ^ hasFixedCoupon;
```

| A | B | A && B | A \|\| B | A ^ B |
| --- | --- | --- | --- | --- |
| T | T | T | T | F |
| T | F | F | T | T |
| F | T | F | T | T |
| F | F | F | F | F |

### Key takeaways

- `&&` and `||` short-circuit, which also protects against null dereferences.
- `&`/`|` evaluate both sides; use them only when that's intended.
- `^` is exclusive OR.

---

## 2.13 Assignment Operators

| Operator | Equivalent to |
| --- | --- |
| `=` | Assign |
| `+=` | `a = (T)(a + b)` |
| `-=`, `*=`, `/=`, `%=` | Same pattern |
| `&=`, `\|=`, `^=` | Bitwise/logical compound |
| `<<=`, `>>=`, `>>>=` | Shift compound |

```java
double total = 0;
total += 19.99;
total *= 1.19;          // add 19% tax
String log = "Order";
log += " #42";          // string concatenation
int a, b, c;
a = b = c = 0;          // assignment is an expression, right-associative
```

Compound assignments include an implicit cast to the left-hand type (section 2.6), which can hide overflow.

### Key takeaways

- Compound operators combine an operation with assignment and an implicit cast.
- `+=` on strings concatenates.
- Chained assignment works because assignment returns the assigned value.

---

## 2.14 Unary Operators

| Operator | Meaning |
| --- | --- |
| `+`, `-` | Unary plus, negation |
| `++` | Increment (prefix `++x` or postfix `x++`) |
| `--` | Decrement |
| `!` | Logical NOT |
| `~` | Bitwise complement |

```java
int x = 5;
int a = x++;   // a = 5, then x = 6 (postfix: use, then increment)
int b = ++x;   // x = 7, then b = 7 (prefix: increment, then use)
int c = -b;    // -7
boolean inStock = !soldOut;
int y = ~5;    // -6 (two's complement: ~n == -n - 1)
```

Avoid `++`/`--` inside larger expressions (`arr[i++] = i++;`): correct but hard to read.

### Key takeaways

- Prefix changes then uses the value; postfix uses then changes.
- `!` negates booleans; `~` flips bits.
- Keep increments as standalone statements for clarity.

---

## 2.15 Bitwise Operators

Bitwise operators work on the binary representation of integer types.

| Operator | Meaning | `6 op 3` (110, 011) |
| --- | --- | --- |
| `&` | AND | 2 (010) |
| `\|` | OR | 7 (111) |
| `^` | XOR | 5 (101) |
| `~` | NOT | `~6` = -7 |
| `<<` | Left shift (× 2ⁿ) | `6 << 1` = 12 |
| `>>` | Signed right shift (÷ 2ⁿ, keeps sign) | `-8 >> 1` = -4 |
| `>>>` | Unsigned right shift (fills with 0) | `-8 >>> 28` = 15 |

### Practical use: permission flags

```java
static final int READ = 1;        // 0001
static final int WRITE = 1 << 1;  // 0010
static final int REFUND = 1 << 2; // 0100

int perms = READ | WRITE;                         // grant: 0011
boolean canWrite = (perms & WRITE) != 0;          // check
perms &= ~WRITE;                                  // revoke: 0001
perms ^= REFUND;                                  // toggle
boolean isPowerOfTwo = n > 0 && (n & (n - 1)) == 0;
```

For readable flag sets, prefer `EnumSet<Permission>`, which uses bit vectors internally.

### Key takeaways

- `&`, `|`, `^`, `~` manipulate bits; shifts multiply/divide by powers of two.
- `>>>` shifts in zeros regardless of sign.
- `EnumSet` is the readable alternative to manual bit flags.

---

## 2.16 Ternary Operator

`condition ? valueIfTrue : valueIfFalse` is an expression that returns one of two values.

```java
double shipping = total >= 50 ? 0.0 : 4.99;
String label = stock == 0 ? "Sold out" : stock < 5 ? "Only " + stock + " left" : "In stock";
```

Nested ternaries quickly become unreadable; prefer `if`/`else` or a `switch` expression for more than two outcomes. Watch numeric promotion: `true ? 1 : 2.0` evaluates to `1.0` (double), and mixing `Integer` and `int` can unbox `null` and throw.

### Key takeaways

- The ternary returns a value based on a condition.
- Keep it to simple two-way choices.
- Both branches are promoted to a common type.

---

## 2.17 Operator Precedence and Associativity

**Precedence** decides which operator binds first; **associativity** decides the order for operators of equal precedence.

| Precedence (high → low) | Operators | Associativity |
| --- | --- | --- |
| 1 | Postfix `x++ x--` | Left |
| 2 | Unary `++x --x + - ! ~`, cast `(type)` | Right |
| 3 | Multiplicative `* / %` | Left |
| 4 | Additive `+ -` | Left |
| 5 | Shift `<< >> >>>` | Left |
| 6 | Relational `< > <= >= instanceof` | Left |
| 7 | Equality `== !=` | Left |
| 8 | Bitwise AND `&` | Left |
| 9 | Bitwise XOR `^` | Left |
| 10 | Bitwise OR `\|` | Left |
| 11 | Logical AND `&&` | Left |
| 12 | Logical OR `\|\|` | Left |
| 13 | Ternary `? :` | Right |
| 14 | Assignment `= += -= ...` | Right |
| 15 | Lambda `->` | Right |

```java
int r = 2 + 3 * 4;               // 14, not 20
boolean b = 5 > 3 == true;       // (5 > 3) == true
int x = 10 - 4 - 3;              // (10 - 4) - 3 = 3 (left associative)
System.out.println("Total: " + 2 + 3);    // "Total: 23" (string concatenation left to right)
System.out.println("Total: " + (2 + 3));  // "Total: 5"
if ((flags & MASK) == 0) { }     // parentheses required: == binds tighter than &
```

Use parentheses whenever precedence isn't obvious; readability beats memorization.

### Key takeaways

- Multiplicative before additive, relational before equality, `&&` before `||`, assignment last.
- Most binary operators are left-associative; assignment and ternary are right-associative.
- Parenthesize to make intent explicit, especially with bitwise operators and string concatenation.

---

## Part 2 exercises

1. Compute order totals with `double` and with `BigDecimal` for prices 0.10 × 3; compare the results.
2. Show integer overflow with `int`, then fix it with `Math.multiplyExact` and `long`.
3. Implement permission flags with bitwise operators, then rewrite them with `EnumSet`.
4. Predict, then verify in JShell: `"" + 1 + 2`, `1 + 2 + ""`, `(byte) 300`, `7 / 2 * 2.0`.

---

# Part 3: Control Flow Statements

**Learning objectives:** branch with `if` and `switch` (statements and expressions); loop with `for`, enhanced `for`, `while` and `do-while`; control loops with `break`, `continue` and `return`.

## 3.1 Conditional Statements

Control flow decides **which statements run** and **how often**. Java provides:

| Category | Statements |
| --- | --- |
| Selection | `if`, `if-else`, `else if`, `switch` (statement and expression) |
| Iteration | `for`, enhanced `for`, `while`, `do-while` |
| Jump | `break`, `continue`, `return`, `throw` |

```mermaid
flowchart TD
    S[Start] --> C{"stock > 0?"}
    C -->|true| A[Add to cart]
    C -->|false| N[Show 'sold out']
    A --> E[End]
    N --> E
```

Conditions must be `boolean`: unlike C, `if (count)` doesn't compile for an `int`.

### Key takeaways

- Selection, iteration and jump statements control execution.
- Conditions are strictly `boolean`.

---

## 3.2 if, else if, and else

```java
static double discountRate(double total, boolean premium) {
    if (total <= 0) {
        throw new IllegalArgumentException("Total must be positive");
    } else if (premium && total >= 100) {
        return 0.15;
    } else if (total >= 100) {
        return 0.10;
    } else if (total >= 50) {
        return 0.05;
    } else {
        return 0.0;
    }
}
```

Conditions are checked top to bottom; the first true branch runs. Always use braces, even for one-line bodies: it prevents bugs when lines are added later.

### Guard clauses

```java
static void ship(Order order) {
    if (order == null) return;
    if (!order.isPaid()) throw new IllegalStateException("Unpaid order");
    // main logic, not nested
    warehouse.ship(order);
}
```

Early returns for invalid cases keep the main path un-nested.

### Key takeaways

- `else if` chains test conditions in order; the first match wins.
- Always use braces.
- Prefer guard clauses to deep nesting.

---

## 3.3 Nested if Statements

```java
if (customer != null) {
    if (customer.isActive()) {
        if (cart.total() > 0) {
            checkout(customer, cart);
        } else {
            System.out.println("Cart is empty");
        }
    } else {
        System.out.println("Account inactive");
    }
}
```

Refactored with guards:

```java
if (customer == null) return;
if (!customer.isActive()) { System.out.println("Account inactive"); return; }
if (cart.total() <= 0) { System.out.println("Cart is empty"); return; }
checkout(customer, cart);
```

**Dangling else:** an `else` binds to the nearest unmatched `if`. Braces remove the ambiguity.

### Key takeaways

- Nesting works but hurts readability beyond two levels.
- Flatten with guard clauses or extracted methods.
- Braces avoid dangling-else bugs.

---

## 3.4 Switch Statements and Switch Expressions

### Switch statement (classic)

```java
switch (status) {
    case PENDING:
        System.out.println("Waiting for payment");
        break;
    case PAID:
    case PACKED:                               // grouped labels via fall-through
        System.out.println("Preparing");
        break;
    case SHIPPED:
        System.out.println("On the way");
        break;
    default:
        System.out.println("Unknown");
}
```

### Switch expression (Java 14+)

```java
String message = switch (status) {
    case PENDING -> "Waiting for payment";
    case PAID, PACKED -> "Preparing";
    case SHIPPED -> "On the way";
    case DELIVERED -> "Delivered";
    case CANCELLED -> {
        log.info("Cancelled order viewed");
        yield "Cancelled";                     // yield returns a value from a block
    }
};                                             // exhaustive over the enum: no default needed
```

| Selector types | |
| --- | --- |
| Classic | `byte`, `short`, `char`, `int`, their wrappers, `String`, enums |
| With patterns (Java 21+) | Any reference type (section 11.17) |

### Key takeaways

- Classic switch uses `case ...:` with `break` and falls through without it.
- Switch expressions use `->`, return values, combine labels and must be exhaustive.
- `yield` returns a value from a block in a switch expression.

---

## 3.5 Traditional Switch vs. Modern Switch

| | Traditional (`case X:`) | Modern (`case X ->`) |
| --- | --- | --- |
| Fall-through | Yes, unless `break` | No |
| Returns a value | No (statement only) | Yes, as an expression |
| Multiple labels | Stacked cases | `case A, B ->` |
| Exhaustiveness check | No | Yes for expressions (enums, sealed types) |
| Scope of variables | Whole switch block | Each case body |
| Patterns and `null` | No | `case null`, type patterns, guards (Java 21) |

```java
// Bug-prone traditional switch: missing break
switch (day) {
    case SATURDAY:
        rate = 1.5;            // falls through!
    case SUNDAY:
        rate = 2.0;
        break;
}

// Modern
double rate = switch (day) {
    case SATURDAY -> 1.5;
    case SUNDAY -> 2.0;
    default -> 1.0;
};
```

Prefer modern arrow syntax in new code: no accidental fall-through, values instead of assignments, and compiler-checked exhaustiveness.

### Key takeaways

- Arrow cases never fall through and keep variables scoped.
- Switch expressions must cover all cases: adding an enum constant breaks compilation where it's unhandled.
- Use the traditional form only when fall-through is genuinely needed.

---

## 3.6 For Loop

```java
for (initialization; condition; update) { body }
```

```mermaid
flowchart TD
    I["int i = 0"] --> C{"i < n?"}
    C -->|true| B[body]
    B --> U["i++"]
    U --> C
    C -->|false| E[exit]
```

```java
double[] prices = {19.99, 5.50, 12.00};
double total = 0;
for (int i = 0; i < prices.length; i++) {
    total += prices[i];
}

for (int i = prices.length - 1; i >= 0; i--) { }          // backwards
for (int i = 0, j = 10; i < j; i++, j--) { }               // two variables
for (;;) { if (done()) break; }                            // infinite loop with exit
```

Use the classic `for` when you need the index, step sizes other than 1, or to iterate backwards.

### Key takeaways

- `for` combines initialization, condition and update.
- The condition is checked before each iteration.
- Use it when indexes or custom steps matter.

---

## 3.7 Enhanced for Loop

```java
List<String> products = List.of("Mug", "Pen", "Notebook");
for (String product : products) {
    System.out.println(product);
}

int[] stock = {5, 0, 12};
for (int s : stock) { }
```

Works on arrays and anything implementing `Iterable`. Under the hood, collections use an `Iterator` (section 9.16).

| Limitation | Alternative |
| --- | --- |
| No index | Classic `for` or `IntStream.range` |
| Can't remove elements safely (ConcurrentModificationException) | `iterator.remove()` or `removeIf` |
| Can't replace array elements via the loop variable | Classic `for` with index |

### Key takeaways

- Enhanced `for` reads every element of arrays and `Iterable`s concisely.
- No index access and no structural modification during iteration.
- Prefer it whenever you just need each element.

---

## 3.8 While Loop

`while` checks the condition **before** each iteration; the body may run zero times.

```java
int attempts = 0;
boolean connected = false;
while (!connected && attempts < 3) {
    connected = tryConnect();
    attempts++;
}

Scanner in = new Scanner(System.in);
while (in.hasNextLine()) {
    String line = in.nextLine();
    if (line.equals("quit")) break;
    process(line);
}
```

Use `while` when the number of iterations isn't known in advance. Make sure something in the body changes the condition, or the loop never ends.

### Key takeaways

- `while` repeats while the condition is true; it may never execute.
- Ideal for unknown iteration counts (input, retries, polling).
- Ensure progress toward termination.

---

## 3.9 Do-While Loop

`do-while` runs the body **first**, then checks the condition: at least one execution.

```java
Scanner in = new Scanner(System.in);
int quantity;
do {
    System.out.print("Quantity (1-10): ");
    quantity = in.nextInt();
} while (quantity < 1 || quantity > 10);
```

```mermaid
flowchart TD
    B[body] --> C{condition?}
    C -->|true| B
    C -->|false| E[exit]
```

Typical uses: input validation menus, "try at least once" logic. Note the semicolon after `while (...)`.

### Key takeaways

- `do-while` executes at least once.
- Natural for prompting until input is valid.
- Remember the trailing semicolon.

---

## 3.10 Nested Loops

```java
// Multiplication table
for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 3; col++) {
        System.out.printf("%4d", row * col);
    }
    System.out.println();
}

// Find a pair of products whose prices sum to a budget
outer:
for (int i = 0; i < prices.length; i++) {
    for (int j = i + 1; j < prices.length; j++) {
        if (prices[i] + prices[j] == budget) {
            System.out.println(i + " and " + j);
            break outer;                        // exits both loops
        }
    }
}
```

Nested loops multiply work: two loops over n elements are O(n²). For large data, look for better algorithms (e.g. a `HashSet` makes the pair search O(n)).

### Key takeaways

- Inner loops run fully for each outer iteration.
- Labeled `break`/`continue` control outer loops.
- Watch complexity: nested loops are often O(n²).

---

## 3.11 Break and Continue

| Statement | Effect |
| --- | --- |
| `break` | Exits the nearest loop or switch |
| `continue` | Skips to the next iteration of the nearest loop |
| `break label` / `continue label` | Applies to the labeled outer loop |

```java
for (Order order : orders) {
    if (order.isCancelled()) continue;      // skip cancelled orders
    if (order.total() > 10_000) {
        flagForReview(order);
        break;                              // stop processing on the first suspicious order
    }
    process(order);
}
```

Overusing `break`/`continue` makes loops harder to follow; often a clearer condition or a stream (`filter`, `takeWhile`) is better.

### Key takeaways

- `break` leaves a loop; `continue` skips the rest of one iteration.
- Labels target outer loops.
- Use them sparingly and clearly.

---

## 3.12 Return Statement

`return` ends the current method, optionally returning a value.

```java
static Product findBySku(List<Product> products, String sku) {
    for (Product p : products) {
        if (p.sku().equals(sku)) {
            return p;                    // exits the method (and the loop) immediately
        }
    }
    return null;                         // better: return Optional<Product> (section 11.12)
}

static void log(String msg) {
    if (msg == null) return;             // void methods can return early
    System.out.println(msg);
}
```

Every path of a non-void method must return a value or throw; the compiler checks this. A `finally` block runs even when `return` executes (section 8.9).

### Key takeaways

- `return` exits a method, with a value for non-void methods.
- All paths must return or throw.
- Early returns simplify control flow.

---

## Part 3 exercises

1. Write a shipping cost calculator using `if/else if` and rewrite it as a switch expression over a `ShippingZone` enum.
2. Print a diamond of `*` characters with nested loops.
3. Read numbers until the user enters 0 with `do-while`; print sum, min and max.
4. Find the first duplicate SKU in an array using nested loops, then with a `HashSet`; compare.

---

# Part 4: Methods and Functions

**Learning objectives:** define and call methods; use parameters, return types, overloading and varargs; understand pass-by-value precisely; distinguish static and instance methods; write recursive methods; reason about scope, lifetime and signatures.

## 4.1 Defining and Calling Methods

A **method** is a named block of code that performs a task, optionally taking inputs and returning a result.

```java
[modifiers] returnType name(parameterList) [throws ExceptionList] {
    body
}
```

```java
public class PriceCalculator {

    public static double applyTax(double net, double rate) {      // definition
        return net * (1 + rate);
    }

    public static void main(String[] args) {
        double gross = applyTax(100.0, 0.19);                     // call
        System.out.println(gross);                                // 119.0
    }
}
```

```mermaid
sequenceDiagram
    participant M as main
    participant T as applyTax
    M->>T: applyTax(100.0, 0.19)
    Note over T: new stack frame: net=100.0, rate=0.19
    T-->>M: return 119.0
    Note over M: frame of applyTax discarded
```

Good methods do **one thing**, have descriptive verb names (`calculateTotal`, `isEligible`), and are short enough to read at a glance.

### Key takeaways

- Methods have modifiers, a return type, a name, parameters and a body.
- Each call creates a stack frame that disappears when the method returns.
- Keep methods small, focused and well named.

---

## 4.2 Method Parameters and Return Types

```java
static double lineTotal(int quantity, double unitPrice) {     // parameters
    return quantity * unitPrice;                              // return value
}

static void printReceipt(String customer, double total) {     // void: no value
    System.out.printf("%s owes %.2f%n", customer, total);
}

static boolean isFreeShipping(double total) { return total >= 50; }

static int[] minMax(int[] values) {                           // return several values via an array...
    int min = Integer.MAX_VALUE, max = Integer.MIN_VALUE;
    for (int v : values) { min = Math.min(min, v); max = Math.max(max, v); }
    return new int[] { min, max };
}

record Range(int min, int max) { }                            // ...or better, a record (section 11.15)
```

| Term | Meaning |
| --- | --- |
| Parameter | Variable in the method declaration (`quantity`) |
| Argument | Value passed at the call (`3`) |
| Return type | Type of the value returned, or `void` |

Arguments must match parameter types (after allowed conversions). A method can return any type, including arrays, objects, records and generic types.

### Key takeaways

- Parameters receive argument values; `return` sends a result back.
- Use `void` when nothing is returned.
- Return multiple values as a record (or object), not via output parameters.

---

## 4.3 Method Overloading

**Overloading:** several methods with the **same name** but **different parameter lists** in the same class.

```java
public class Notifier {
    void send(String email) { }
    void send(String email, String subject) { }            // different number
    void send(long customerId) { }                         // different type
    void send(String email, int priority) { }              // different types/order
    // int send(String email) { }                          // error: return type alone isn't enough
}
```

### Resolution order

The compiler picks the most specific applicable method, in phases:

1. Exact match or widening primitive conversion.
2. Boxing/unboxing.
3. Varargs.

```java
static void show(long x) { System.out.println("long"); }
static void show(Integer x) { System.out.println("Integer"); }
static void show(int... x) { System.out.println("varargs"); }

show(5);        // "long": widening beats boxing, which beats varargs
```

`println` is the classic overloaded method (`println(int)`, `println(String)`, `println(Object)`...).

### Key takeaways

- Overloads share a name but differ in parameter count, types or order.
- Return type alone doesn't distinguish overloads.
- Resolution prefers widening, then boxing, then varargs; avoid confusing overload sets.

---

## 4.4 Method Overriding Introduction

**Overriding:** a subclass provides its own implementation of an inherited instance method with the **same signature**.

```java
class Payment {
    double fee(double amount) { return 0; }
}

class CardPayment extends Payment {
    @Override
    double fee(double amount) { return amount * 0.015; }    // replaces the inherited behavior
}

Payment p = new CardPayment();
System.out.println(p.fee(100));   // 1.5: decided at runtime by the object's class
```

| | Overloading | Overriding |
| --- | --- | --- |
| Where | Same class (or inherited) | Subclass |
| Signature | Different parameters | Same parameters |
| Resolved | Compile time | Runtime (dynamic dispatch) |

Always use `@Override`: the compiler then reports a mistake (such as a typo creating an overload instead). Section 5.13 covers the full rules.

### Key takeaways

- Overriding replaces a superclass method in a subclass with the same signature.
- The runtime object's class decides which version runs.
- Annotate overrides with `@Override`.

---

## 4.5 Pass-by-Value in Java

Java is **always pass-by-value**. For primitives, the value is copied. For objects, the **reference** is copied: the method can modify the object through it, but can't make the caller's variable point elsewhere.

```java
static void increase(int qty) { qty += 10; }

static void rename(Product p) { p.setName("Renamed"); }      // modifies the shared object

static void replace(Product p) { p = new Product("New"); }   // only changes the local copy

public static void main(String[] args) {
    int q = 1;
    increase(q);
    System.out.println(q);                // 1

    Product mug = new Product("Mug");
    rename(mug);
    System.out.println(mug.getName());    // Renamed

    replace(mug);
    System.out.println(mug.getName());    // still Renamed
}
```

```mermaid
flowchart LR
    subgraph main["main frame"]
        MUG["mug: ref 1"]
    end
    subgraph replace["replace frame"]
        P["p: ref 1 → later ref 2"]
    end
    O1["Product 1 'Renamed'"]
    O2["Product 2 'New'"]
    MUG --> O1
    P -.->|initially| O1
    P -->|after p = new| O2
```

### Key takeaways

- Java copies argument values; for objects, the value is a reference.
- Methods can mutate objects they receive but can't rebind the caller's variable.
- Prefer returning new values over mutating arguments.

---

## 4.6 Variable Arguments (varargs)

```java
static double sum(double... prices) {          // prices is a double[]
    double total = 0;
    for (double p : prices) total += p;
    return total;
}

sum();                       // 0.0
sum(9.99);                   // 9.99
sum(9.99, 5.50, 12.00);      // 27.49
sum(new double[] { 1, 2 });  // an array works too

static String format(String pattern, Object... args) { return String.format(pattern, args); }
```

| Rule | |
| --- | --- |
| Only one varargs parameter | It must be the last |
| Inside the method | It's an array |
| Zero arguments allowed | The array is empty, not null |

Generic varargs (`T... items`) can trigger "heap pollution" warnings; library authors mark safe methods with `@SafeVarargs`. `List.of(...)` and `String.format(...)` are everyday varargs methods.

### Key takeaways

- `Type... name` accepts any number of arguments as an array.
- Varargs must be the last parameter.
- Avoid ambiguous overloads that mix varargs.

---

## 4.7 Static Methods

`static` methods belong to the **class**, not an object. They can't use `this` or instance fields directly.

```java
public final class Money {
    private Money() { }                                     // utility class: no instances

    public static long toCents(double amount) {
        return Math.round(amount * 100);
    }

    public static String format(long cents) {
        return String.format("%d.%02d", cents / 100, cents % 100);
    }
}

long c = Money.toCents(19.99);       // called on the class
```

| Good uses | Avoid |
| --- | --- |
| Pure utility functions (`Math.max`, `Integer.parseInt`) | Logic that depends on configurable collaborators (hard to replace in tests) |
| Factory methods (`List.of`, `Product.of(...)`) | Hidden global state |
| `main` | |

### Key takeaways

- Static methods are called on the class and have no `this`.
- Ideal for stateless utilities and factories.
- Instance behavior that needs collaborators belongs in instance methods.

---

## 4.8 Instance Methods

Instance methods operate on a specific object's state via `this`.

```java
public class Cart {
    private final List<Double> prices = new ArrayList<>();

    public void add(double price) {           // instance method: changes this cart
        prices.add(price);
    }

    public double total() {                   // reads this cart's state
        double t = 0;
        for (double p : prices) t += p;
        return t;
    }
}

Cart a = new Cart(), b = new Cart();
a.add(10);
b.add(99);
System.out.println(a.total());   // 10.0: each object has its own state
```

| | Static method | Instance method |
| --- | --- | --- |
| Called on | Class | Object |
| Access to instance fields | No (needs an object) | Yes |
| `this` | Not available | Available |
| Can be overridden | No (hidden instead) | Yes |

### Key takeaways

- Instance methods act on the object they're called on.
- They can read and change instance fields and be overridden.
- Static methods can't access instance state without an object.

---

## 4.9 Recursive Methods

A recursive method calls itself, with a **base case** that stops the recursion.

```java
static long factorial(int n) {
    if (n < 0) throw new IllegalArgumentException("n must be >= 0");
    if (n <= 1) return 1;            // base case
    return n * factorial(n - 1);     // recursive case
}
```

```mermaid
flowchart TB
    F4["factorial(4)"] --> F3["4 × factorial(3)"]
    F3 --> F2["3 × factorial(2)"]
    F2 --> F1["2 × factorial(1) = 2 × 1"]
    F1 -->|returns 2| R2["returns 6"]
    R2 --> R3["returns 24"]
```

### Recursion on hierarchical data

```java
record Category(String name, List<Category> children) { }

static int countCategories(Category c) {
    int count = 1;
    for (Category child : c.children()) count += countCategories(child);
    return count;
}
```

| Concern | Detail |
| --- | --- |
| Stack depth | Each call uses a stack frame; deep recursion → `StackOverflowError` (section 14.13) |
| No tail-call optimization | Java doesn't optimize tail calls; convert deep recursion to loops |
| Repeated work | Naive `fib(n)` is exponential; memoize or iterate |

```java
static long fib(int n) {                      // iterative: O(n), no stack growth
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }
    return a;
}
```

### Key takeaways

- Recursion needs a base case and progress toward it.
- It's natural for trees and divide-and-conquer.
- Watch stack depth and repeated computation; iterate or memoize when needed.

---

## 4.10 Method Scope and Lifetime

**Scope:** where a name is visible. **Lifetime:** how long the variable exists.

```java
public class ScopeDemo {
    private int count = 0;                       // field: visible in all instance methods; lives with the object

    void process(List<Integer> items) {          // parameter: method scope
        int total = 0;                           // local: from declaration to end of method
        for (int i = 0; i < items.size(); i++) { // i: only inside the loop
            int item = items.get(i);             // item: only inside the loop body
            total += item;
        }
        // System.out.println(i);                // error: i out of scope
        if (total > 100) {
            String msg = "big";                  // msg: only inside this block
        }
        count += total;
    }
}
```

| Variable | Scope | Lifetime |
| --- | --- | --- |
| Local / parameter | Declaration to end of enclosing block | One method invocation (stack frame) |
| Instance field | Whole class (via `this`) | Object lifetime |
| Static field | Whole class | Class lifetime |

A local variable can't shadow another local in an enclosing scope, but it can shadow a field (use `this.count` to reach the field). Lambdas and inner classes can capture locals only if they are **effectively final**.

### Key takeaways

- Locals are visible from declaration to the end of their block and die with the call.
- Declare variables in the smallest scope possible.
- Captured locals must be effectively final.

---

## 4.11 Method Signatures

A method **signature** is its **name plus parameter types** (in order). Return type, parameter names, modifiers and `throws` clauses are not part of it.

```java
double total(int qty, double price)          // signature: total(int, double)
double total(double price, int qty)          // different signature: total(double, int)
// int total(int q, double p)                // same signature as the first: compile error
```

| Part of the signature | Not part of it |
| --- | --- |
| Name | Return type |
| Parameter types and order | Parameter names |
| | Access modifiers, `static`, `final` |
| | `throws` clause |

Generic methods whose parameter types erase to the same type have the same erased signature and can't coexist (`void f(List<String>)` and `void f(List<Integer>)`, section 10.11).

Signatures matter for overloading (must differ) and overriding (must match).

### Key takeaways

- Signature = name + ordered parameter types.
- Overloads need different signatures; overrides need the same signature.
- Return types and erased generics can't distinguish signatures.

---

## Part 4 exercises

1. Write overloaded `area` methods for circle, rectangle and triangle.
2. Prove pass-by-value with a method that tries to swap two `Product` references.
3. Implement recursive and iterative binary search; compare stack usage on large arrays.
4. Write `average(double... values)` that throws `IllegalArgumentException` for zero arguments.

---

# Part 5: Object-Oriented Programming (OOP)

**Learning objectives:** model domains with classes and objects; use constructors, `this` and `static`; apply encapsulation, inheritance, polymorphism and abstraction; use abstract classes and interfaces (including default, static and private methods); choose composition over inheritance; implement `equals`, `hashCode` and `toString` correctly.

## 5.1 Introduction to OOP

**Object-oriented programming** organizes software around **objects** that combine **state** (data) and **behavior** (methods), modeled after domain concepts.

| Paradigm | Organizes around | Example |
| --- | --- | --- |
| Procedural | Functions operating on data | `calculateTotal(orderData)` |
| Object-oriented | Objects with data and behavior | `order.total()` |

### The four pillars

```mermaid
flowchart TB
    OOP((OOP)) --> E["Encapsulation<br/>hide state, expose behavior"]
    OOP --> I["Inheritance<br/>reuse and specialize"]
    OOP --> P["Polymorphism<br/>one interface, many forms"]
    OOP --> A["Abstraction<br/>model essentials, hide details"]
```

| Pillar | Shop example |
| --- | --- |
| Encapsulation | `Order` controls its own status changes; outsiders can't set `status` arbitrarily |
| Inheritance | `DigitalProduct` and `PhysicalProduct` extend `Product` |
| Polymorphism | `PaymentMethod.pay()` behaves differently for card, PayPal, voucher |
| Abstraction | `PaymentMethod` interface hides payment provider details |

### Key takeaways

- OOP bundles state and behavior into objects that model the domain.
- Four pillars: encapsulation, inheritance, polymorphism, abstraction.
- Good OOP reduces coupling and makes change local.

---

## 5.2 Classes and Objects

A **class** is a blueprint; an **object** (instance) is a concrete thing built from it.

```java
public class Product {
    // state (fields)
    private final String sku;
    private String name;
    private double price;
    private int stock;

    // constructor
    public Product(String sku, String name, double price, int stock) {
        this.sku = sku;
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    // behavior (methods)
    public boolean isAvailable() { return stock > 0; }

    public void sell(int qty) {
        if (qty <= 0 || qty > stock) throw new IllegalArgumentException("Invalid quantity " + qty);
        stock -= qty;
    }

    public String getName() { return name; }
    public double getPrice() { return price; }
}

Product mug = new Product("MUG-1", "Red mug", 12.90, 10);   // create an object
mug.sell(2);
System.out.println(mug.isAvailable());                       // true
```

```mermaid
classDiagram
    class Product {
        -String sku
        -String name
        -double price
        -int stock
        +Product(sku, name, price, stock)
        +isAvailable() boolean
        +sell(int qty) void
        +getName() String
        +getPrice() double
    }
```

`new` allocates memory on the heap, runs the constructor and returns a reference.

### Key takeaways

- Classes define fields (state) and methods (behavior); objects are instances.
- `new` creates an object and returns a reference to it.
- Objects should protect their own invariants (e.g. stock never negative).

---

## 5.3 Constructors and Constructor Overloading

A **constructor** initializes a new object. It has the class name and no return type.

```java
public class Customer {
    private final String email;
    private final String name;
    private final boolean premium;

    public Customer(String email, String name, boolean premium) {   // canonical constructor
        if (email == null || !email.contains("@")) throw new IllegalArgumentException("Invalid email");
        this.email = email;
        this.name = name;
        this.premium = premium;
    }

    public Customer(String email, String name) {                    // overload
        this(email, name, false);                                   // delegate: must be the first statement*
    }

    public Customer(String email) {
        this(email, email.substring(0, email.indexOf('@')));
    }
}
```

| Rule | Detail |
| --- | --- |
| Default constructor | Compiler adds a no-arg constructor **only if you declare none** |
| Overloading | Different parameter lists |
| Chaining | `this(...)` calls another constructor of the same class; `super(...)` calls the superclass's |
| Order | Superclass constructor runs before subclass field initializers and body |

\*Since Java 25 (flexible constructor bodies), statements that don't use `this` (such as argument validation) may appear **before** `this(...)`/`super(...)`.

```java
public PremiumCustomer(String email, String name) {
    if (name.isBlank()) throw new IllegalArgumentException("Name required");   // allowed before super() in Java 25
    super(email, name, true);
}
```

Many-parameter constructors become unreadable; use static factory methods or the **builder pattern** instead.

### Key takeaways

- Constructors initialize objects and enforce invariants.
- Overload constructors and chain them with `this(...)` to avoid duplication.
- Declaring any constructor removes the implicit default constructor.

---

## 5.4 this Keyword

`this` refers to the **current object**.

| Use | Example |
| --- | --- |
| Distinguish fields from parameters | `this.price = price;` |
| Call another constructor | `this(email, name, false);` |
| Pass the current object | `registry.register(this);` |
| Return the current object (fluent APIs) | `return this;` |

```java
public class OrderBuilder {
    private String customer;
    private final List<String> items = new ArrayList<>();

    public OrderBuilder customer(String customer) {
        this.customer = customer;
        return this;                              // enables chaining
    }

    public OrderBuilder item(String sku) {
        this.items.add(sku);
        return this;
    }
}

new OrderBuilder().customer("alice@example.com").item("MUG-1").item("PEN-2");
```

`this` isn't available in static methods. Avoid letting `this` escape from a constructor (e.g. registering a listener) before the object is fully built.

### Key takeaways

- `this` is the current object; use it to resolve shadowing and chain constructors.
- Returning `this` enables fluent builders.
- Static contexts have no `this`.

---

## 5.5 static Keyword

`static` members belong to the class rather than to instances.

```java
public class Order {
    private static final AtomicLong SEQUENCE = new AtomicLong(1000);   // shared by all orders
    private static final Map<String, Double> TAX_RATES;

    static {                                     // static initializer: runs once when the class is initialized
        TAX_RATES = Map.of("DE", 0.19, "FR", 0.20);
    }

    private final long id;

    public Order() { this.id = SEQUENCE.incrementAndGet(); }

    public static double taxRate(String country) {    // static method
        return TAX_RATES.getOrDefault(country, 0.0);
    }

    public static class Line { }                      // static nested class (section 15.6)
}
```

| Static member | Meaning |
| --- | --- |
| Field | One copy shared by all instances |
| Method | Called on the class; no `this` |
| Initializer block | Runs once at class initialization |
| Nested class | Doesn't hold a reference to an outer instance |
| Import | `import static` (section 6.4) |

Static mutable state is effectively global: it complicates testing and is shared across threads, so it needs synchronization. Prefer static for constants and pure functions.

### Key takeaways

- Static fields and methods belong to the class, not objects.
- Static initializers run once when the class is initialized.
- Keep static state immutable or thread-safe.

---

## 5.6 Encapsulation

**Encapsulation** hides an object's internal state and exposes behavior that keeps it valid.

```java
public class BankAccount {
    private BigDecimal balance = BigDecimal.ZERO;             // hidden
    private final List<String> history = new ArrayList<>();

    public void deposit(BigDecimal amount) {
        requirePositive(amount);
        balance = balance.add(amount);
        history.add("DEPOSIT " + amount);
    }

    public void withdraw(BigDecimal amount) {
        requirePositive(amount);
        if (balance.compareTo(amount) < 0) throw new IllegalStateException("Insufficient funds");
        balance = balance.subtract(amount);
        history.add("WITHDRAW " + amount);
    }

    public BigDecimal balance() { return balance; }            // read access only
    public List<String> history() { return List.copyOf(history); }   // defensive copy (section 15.11)

    private static void requirePositive(BigDecimal a) {
        if (a == null || a.signum() <= 0) throw new IllegalArgumentException("Amount must be positive");
    }
}
```

| Without encapsulation | With encapsulation |
| --- | --- |
| `account.balance = -500;` possible | Invalid states impossible |
| Every caller duplicates validation | Validation in one place |
| Changing representation breaks callers | Internals change freely |

Getters and setters for every field is **not** encapsulation; expose meaningful operations (`withdraw`) rather than raw setters (`setBalance`).

### Key takeaways

- Make fields private; expose behavior that maintains invariants.
- Return copies or unmodifiable views of internal collections.
- Prefer domain operations over blanket setters.

---

## 5.7 Inheritance

**Inheritance** lets a class (subclass) reuse and extend another class (superclass) with `extends`: an **is-a** relationship.

```java
public class Product {
    protected final String sku;
    protected final String name;
    protected final BigDecimal price;

    public Product(String sku, String name, BigDecimal price) {
        this.sku = sku; this.name = name; this.price = price;
    }

    public BigDecimal shippingCost() { return new BigDecimal("4.99"); }
    public String describe() { return name + " (" + sku + ")"; }
}

public class DigitalProduct extends Product {
    private final String downloadUrl;

    public DigitalProduct(String sku, String name, BigDecimal price, String downloadUrl) {
        super(sku, name, price);
        this.downloadUrl = downloadUrl;
    }

    @Override
    public BigDecimal shippingCost() { return BigDecimal.ZERO; }   // specialized behavior

    public String downloadUrl() { return downloadUrl; }             // new behavior
}
```

```mermaid
classDiagram
    Product <|-- DigitalProduct
    Product <|-- PhysicalProduct
    class Product {
        #String sku
        #String name
        #BigDecimal price
        +shippingCost() BigDecimal
        +describe() String
    }
    class DigitalProduct {
        -String downloadUrl
        +shippingCost() BigDecimal
    }
    class PhysicalProduct {
        -double weightKg
        +shippingCost() BigDecimal
    }
```

| Inherited | Not inherited |
| --- | --- |
| Public and protected members; package-private within the same package | Private members (they exist in the object but aren't accessible) |
| | Constructors |

Every class implicitly extends `java.lang.Object`. Mark classes `final` when they aren't designed for extension, or `sealed` to restrict subclasses (section 11.16).

### Key takeaways

- `extends` creates an is-a relationship and reuses superclass members.
- Subclasses can add members and override behavior.
- Design for inheritance deliberately, or prohibit it with `final`/`sealed`.

---

## 5.8 Types of Inheritance Supported by Java

```mermaid
flowchart TB
    subgraph single["Single"]
        A1[Product] --> B1[DigitalProduct]
    end
    subgraph multilevel["Multilevel"]
        A2[Product] --> B2[PhysicalProduct] --> C2[FragileProduct]
    end
    subgraph hier["Hierarchical"]
        A3[Product] --> B3[DigitalProduct]
        A3 --> C3[PhysicalProduct]
    end
    subgraph multi["Multiple (interfaces only)"]
        I1[Shippable] --> D4[PhysicalProduct]
        I2[Discountable] --> D4
    end
```

| Type | Supported for classes? | Notes |
| --- | --- | --- |
| Single | Yes | One direct superclass |
| Multilevel | Yes | Chains: A → B → C |
| Hierarchical | Yes | Many subclasses of one class |
| Multiple (of classes) | **No** | Avoids the diamond problem with state |
| Multiple (of interfaces) | **Yes** | `class X implements A, B` (section 5.19) |
| Hybrid | Only via interfaces | Combination of the above |

### The diamond problem

If `C` extended both `A` and `B`, each with a `fee()` method and fields, which `fee()` and which copy of the fields would `C` have? Java avoids it for classes; for interfaces with default methods, the compiler forces you to resolve conflicts explicitly (section 5.19).

### Key takeaways

- Java supports single, multilevel and hierarchical inheritance of classes.
- Multiple inheritance is allowed only through interfaces.
- Conflicting default methods must be resolved explicitly.

---

## 5.9 super Keyword

`super` refers to the superclass part of the current object.

| Use | Example |
| --- | --- |
| Call a superclass constructor | `super(sku, name, price);` |
| Call an overridden superclass method | `super.describe()` |
| Access a hidden superclass field | `super.name` (avoid hiding fields) |

```java
public class PhysicalProduct extends Product {
    private final double weightKg;

    public PhysicalProduct(String sku, String name, BigDecimal price, double weightKg) {
        super(sku, name, price);                 // initialize the Product part first
        this.weightKg = weightKg;
    }

    @Override
    public BigDecimal shippingCost() {
        BigDecimal base = super.shippingCost();  // reuse the parent logic
        return weightKg > 5 ? base.add(new BigDecimal("10.00")) : base;
    }

    @Override
    public String describe() {
        return super.describe() + ", " + weightKg + " kg";
    }
}
```

If a constructor doesn't call `super(...)` or `this(...)`, the compiler inserts `super()`; if the superclass has no no-arg constructor, compilation fails.

### Initialization order

```mermaid
sequenceDiagram
    participant N as new PhysicalProduct(...)
    participant O as Object()
    participant P as Product(...)
    participant PP as PhysicalProduct body
    N->>P: super(sku, name, price)
    P->>O: super()
    O-->>P: done
    P->>P: Product fields initialized, body runs
    P-->>PP: done
    PP->>PP: PhysicalProduct fields initialized, body runs
```

### Key takeaways

- `super(...)` calls the parent constructor; `super.method()` calls the parent's version.
- Without an explicit call, `super()` is inserted.
- Superclass initialization completes before subclass fields and body.

---

## 5.10 Polymorphism

**Polymorphism** ("many forms"): one interface, many implementations. Code written against a supertype works with any subtype.

```java
interface PaymentMethod {
    PaymentResult pay(BigDecimal amount);
}

class CardPayment implements PaymentMethod {
    public PaymentResult pay(BigDecimal amount) { /* charge card */ return PaymentResult.ok("card"); }
}

class PayPalPayment implements PaymentMethod {
    public PaymentResult pay(BigDecimal amount) { /* redirect to PayPal */ return PaymentResult.ok("paypal"); }
}

class Checkout {
    PaymentResult complete(Order order, PaymentMethod method) {   // works with any PaymentMethod
        return method.pay(order.total());
    }
}
```

```mermaid
classDiagram
    class PaymentMethod {
        <<interface>>
        +pay(BigDecimal) PaymentResult
    }
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. PayPalPayment
    PaymentMethod <|.. VoucherPayment
    Checkout --> PaymentMethod : uses
```

Adding `VoucherPayment` requires **no change** to `Checkout`: the open/closed principle in action.

| Kind | Mechanism | Decided |
| --- | --- | --- |
| Compile-time (static) | Method overloading | By the compiler |
| Runtime (dynamic) | Method overriding | By the JVM, from the object's actual class |

### Key takeaways

- Polymorphism lets one piece of code work with many types through a common supertype.
- Runtime polymorphism (overriding) is the core of extensible designs.
- Program to interfaces, not implementations.

---

## 5.11 Compile-Time Polymorphism

Also called **static polymorphism** or early binding: the compiler chooses the method from the **declared (static) types** of the arguments.

```java
class Printer {
    void print(Product p) { System.out.println("Product: " + p.describe()); }
    void print(DigitalProduct d) { System.out.println("Digital: " + d.downloadUrl()); }
}

Product p = new DigitalProduct("EB-1", "E-book", new BigDecimal("9.99"), "https://dl/eb1");
new Printer().print(p);      // "Product: ...": overload chosen by the static type Product
```

Overload selection ignores the runtime type of arguments. If behavior should depend on the runtime type, use overriding (runtime polymorphism) or pattern matching.

### Key takeaways

- Overloading is resolved at compile time from declared types.
- The runtime type of an argument doesn't influence overload choice.
- Use overriding or patterns for type-dependent behavior.

---

## 5.12 Runtime Polymorphism

Also called **dynamic dispatch** or late binding: the JVM chooses the overriding method from the **runtime class** of the object.

```java
List<Product> cart = List.of(
        new DigitalProduct("EB-1", "E-book", new BigDecimal("9.99"), "https://dl/eb1"),
        new PhysicalProduct("MUG-1", "Mug", new BigDecimal("12.90"), 0.4));

BigDecimal shipping = BigDecimal.ZERO;
for (Product p : cart) {
    shipping = shipping.add(p.shippingCost());   // DigitalProduct → 0, PhysicalProduct → 4.99
}
```

```mermaid
flowchart LR
    CALL["p.shippingCost()"] --> VT{"runtime class of p?"}
    VT -->|DigitalProduct| D["DigitalProduct.shippingCost()"]
    VT -->|PhysicalProduct| P["PhysicalProduct.shippingCost()"]
```

The JVM implements this with virtual method tables (vtables); the JIT often inlines calls when only one or two implementations are seen, so there's usually no performance penalty.

| Applies to | Doesn't apply to |
| --- | --- |
| Instance methods | Static methods (hidden, not overridden) |
| | Fields (resolved by static type) |
| | Private and final methods (not overridable) |

### Key takeaways

- Overridden instance methods are chosen by the object's runtime class.
- Static methods and fields are not polymorphic.
- Dynamic dispatch is efficient thanks to the JIT.

---

## 5.13 Method Overloading and Overriding

### Overriding rules

| Rule | Detail |
| --- | --- |
| Same signature | Name and parameter types identical |
| Return type | Same or a subtype (**covariant return**) |
| Access | Same or wider (`protected` → `public` OK, not narrower) |
| Checked exceptions | Same, narrower or none; no new broader checked exceptions |
| Can't override | `final`, `static` (hidden instead), `private` methods |
| Annotation | `@Override` (compiler-verified) |

```java
class Product {
    protected Product copy() { return new Product(sku, name, price); }
}

class DigitalProduct extends Product {
    @Override
    public DigitalProduct copy() {                // wider access, covariant return type
        return new DigitalProduct(sku, name, price, downloadUrl());
    }
}
```

### Side by side

| | Overloading | Overriding |
| --- | --- | --- |
| Purpose | Same operation, different inputs | Specialized behavior in a subtype |
| Parameters | Must differ | Must match |
| Return type | Any | Same or covariant |
| Binding | Compile time | Runtime |
| Inheritance needed | No | Yes |
| `static` methods | Can be overloaded | Hidden, not overridden |

### Key takeaways

- Overrides keep the signature, may widen access and narrow return types and exceptions.
- `final`, `static` and `private` methods can't be overridden.
- Overloading is compile-time; overriding is runtime.

---

## 5.14 Abstraction

**Abstraction** exposes what an object does while hiding how. Callers depend on a simplified model.

```java
// What a notification sender does, not how
public interface NotificationSender {
    void send(String recipient, String message);
}

// How: hidden in implementations
class SmtpEmailSender implements NotificationSender {
    public void send(String recipient, String message) { /* SMTP connection, MIME, retries */ }
}

class SmsSender implements NotificationSender {
    public void send(String recipient, String message) { /* provider HTTP API */ }
}
```

| Tool | Use |
| --- | --- |
| Interfaces | Pure contracts; multiple implementation (section 5.16) |
| Abstract classes | Partial implementations with shared state (section 5.15) |
| Encapsulation | Hides internal details of each implementation |

Abstraction vs encapsulation: abstraction is about **design-level simplification** (the contract); encapsulation is about **hiding implementation details and state** (the protection). They work together.

### Key takeaways

- Abstraction models essentials and hides details behind contracts.
- Implement it with interfaces and abstract classes.
- Callers depend on abstractions, enabling substitution and testing.

---

## 5.15 Abstract Classes

An **abstract class** can't be instantiated; it can have abstract methods (no body) and concrete methods and fields.

```java
public abstract class Report {
    private final LocalDate date;

    protected Report(LocalDate date) { this.date = date; }

    // Template method: fixed algorithm, variable steps
    public final String render() {
        return header() + "\n" + body() + "\n" + footer();
    }

    protected String header() { return "Report for " + date; }
    protected abstract String body();                     // subclasses must implement
    protected String footer() { return "-- end --"; }
}

public class SalesReport extends Report {
    private final BigDecimal revenue;

    public SalesReport(LocalDate date, BigDecimal revenue) {
        super(date);
        this.revenue = revenue;
    }

    @Override
    protected String body() { return "Revenue: " + revenue; }
}
```

| Can have | Can't |
| --- | --- |
| Constructors (called via `super`) | Be instantiated with `new` |
| Fields with any access | Be `final` (it must be extended) |
| Abstract and concrete methods | |
| Static methods | |

A subclass must implement all abstract methods or be abstract itself.

### Key takeaways

- Abstract classes provide shared state and partial implementations.
- Abstract methods force subclasses to supply specific steps (template method pattern).
- Use them when subclasses share state or code, otherwise prefer interfaces.

---

## 5.16 Interfaces

An **interface** defines a contract: methods implementing classes must provide.

```java
public interface Shippable {
    double weightKg();                                    // implicitly public abstract
    String destinationCountry();

    int MAX_WEIGHT_KG = 30;                               // implicitly public static final
}

public interface Discountable {
    BigDecimal discount(BigDecimal price);
}

public class PhysicalProduct extends Product implements Shippable, Discountable {
    @Override public double weightKg() { return weightKg; }
    @Override public String destinationCountry() { return "DE"; }
    @Override public BigDecimal discount(BigDecimal price) { return price.multiply(new BigDecimal("0.95")); }
}
```

| | Interface | Abstract class |
| --- | --- | --- |
| Instance fields | No (only constants) | Yes |
| Constructors | No | Yes |
| Multiple inheritance | A class can implement many | A class extends one |
| Methods | Abstract, default, static, private | Any |
| Access of members | Public (private helpers allowed) | Any |
| Use | Capabilities and contracts ("can do") | Shared base implementation ("is a") |

Interfaces enable dependency injection, testing with fakes, and flexible designs; Spring relies on them heavily.

### Key takeaways

- Interfaces define contracts; classes can implement many.
- Fields in interfaces are constants; methods are public unless private helpers.
- Prefer interfaces for types; abstract classes for shared implementation.

---

## 5.17 Default and Static Interface Methods

Java 8 added method bodies to interfaces:

```java
public interface PriceRule {
    BigDecimal apply(BigDecimal price);

    default PriceRule andThen(PriceRule next) {            // default: inherited by implementations
        return price -> next.apply(this.apply(price));
    }

    static PriceRule percentOff(int percent) {             // static: called on the interface
        BigDecimal factor = BigDecimal.valueOf(100 - percent).movePointLeft(2);
        return price -> price.multiply(factor);
    }

    static PriceRule identity() { return price -> price; }
}

PriceRule rule = PriceRule.percentOff(10).andThen(p -> p.subtract(BigDecimal.ONE));
rule.apply(new BigDecimal("20.00"));   // 17.0000
```

| | Default method | Static method |
| --- | --- | --- |
| Called on | Instances | The interface (`PriceRule.percentOff(10)`) |
| Inherited | Yes; can be overridden | No |
| Purpose | Evolve interfaces without breaking implementations; convenience behavior | Factories and helpers related to the interface |

Default methods let the JDK add `forEach`, `stream`, `removeIf` to `Collection` without breaking every existing implementation.

### Key takeaways

- Default methods add inherited behavior to interfaces.
- Static interface methods hold factories and helpers.
- Defaults enable interface evolution without breaking implementers.

---

## 5.18 Private Interface Methods

Java 9 allows `private` (and `private static`) methods in interfaces to share code between default and static methods without exposing it.

```java
public interface AuditLogger {
    default void info(String msg) { log("INFO", msg); }
    default void warn(String msg) { log("WARN", msg); }

    private void log(String level, String msg) {               // not visible to implementers or callers
        write(Instant.now() + " [" + level + "] " + msg);
    }

    void write(String line);                                    // the only abstract method
}
```

### Key takeaways

- Private interface methods remove duplication inside interfaces.
- They are invisible to implementing classes and callers.
- `private static` helpers can serve static methods.

---

## 5.19 Multiple Inheritance through Interfaces

```java
interface Trackable {
    default String status() { return "tracking available"; }
}

interface Returnable {
    default String status() { return "returnable for 30 days"; }
}

class Parcel implements Trackable, Returnable {
    @Override
    public String status() {                                    // must resolve the conflict
        return Trackable.super.status() + ", " + Returnable.super.status();
    }
}
```

### Resolution rules

| Rule | Example |
| --- | --- |
| 1. Classes win over interfaces | A method inherited from a superclass beats any default method |
| 2. More specific interface wins | If `B extends A` and both define the default, `B`'s wins |
| 3. Otherwise the class must override | And may call `X.super.method()` explicitly |

Interfaces have no instance state, so multiple inheritance of behavior is manageable: there is only one copy of each field (in the class).

### Key takeaways

- A class may implement many interfaces.
- Conflicting defaults must be overridden, optionally delegating with `Interface.super.method()`.
- Class methods take precedence over interface defaults.

---

## 5.20 Composition vs. Inheritance

| | Inheritance (is-a) | Composition (has-a) |
| --- | --- | --- |
| Relationship | `DigitalProduct` is a `Product` | `Order` has `OrderLine`s and a `PaymentMethod` |
| Coupling | Tight: subclass depends on superclass internals | Loose: depends on the component's interface |
| Change at runtime | No | Yes (swap components) |
| Reuse | Implementation inheritance | Delegation |
| Risk | Fragile base class problem | More classes/wiring |

### Fragile base class example

```java
// Inheritance misuse: counting additions by extending HashSet
class CountingSet<E> extends HashSet<E> {
    int added = 0;
    @Override public boolean add(E e) { added++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) { added += c.size(); return super.addAll(c); }
}
// addAll internally calls add → each element counted twice. Depends on HashSet internals!

// Composition: wrap and delegate
class CountingSet2<E> {
    private final Set<E> delegate = new HashSet<>();
    private int added = 0;
    public boolean add(E e) { added++; return delegate.add(e); }
    public boolean addAll(Collection<? extends E> c) { added += c.size(); return delegate.addAll(c); }
    public int added() { return added; }
}
```

### Guideline

**Favor composition over inheritance.** Use inheritance only for genuine is-a relationships where the subclass can substitute the parent everywhere (Liskov substitution principle), and the parent is designed for extension.

```mermaid
classDiagram
    class Order {
        -List~OrderLine~ lines
        -PaymentMethod payment
        -ShippingPolicy shipping
        +total() BigDecimal
    }
    Order *-- OrderLine
    Order --> PaymentMethod
    Order --> ShippingPolicy
```

### Key takeaways

- Inheritance couples subclasses to superclass implementation details.
- Composition assembles behavior from components and delegates to them.
- Default to composition; inherit only for true, substitutable is-a relationships.

---

## 5.21 Association, Aggregation, and Composition

All three describe relationships between objects, with increasing strength of ownership.

| Relationship | Meaning | Lifetime | Shop example | UML |
| --- | --- | --- | --- | --- |
| **Association** | Objects know/use each other | Independent | `Customer` places `Order`; `Order` references `Customer` | Plain line |
| **Aggregation** | Whole has parts, parts can exist independently | Independent | `Category` contains `Product`s (products exist without the category) | Hollow diamond |
| **Composition** | Whole owns parts; parts die with the whole | Dependent | `Order` owns `OrderLine`s | Filled diamond |

```mermaid
classDiagram
    Customer "1" -- "*" Order : places
    Category "1" o-- "*" Product : groups
    Order "1" *-- "1..*" OrderLine : owns
    OrderLine "*" --> "1" Product : refers to
```

```java
class Order {                                     // composition: lines created and owned by the order
    private final Customer customer;              // association
    private final List<OrderLine> lines = new ArrayList<>();

    Order(Customer customer) { this.customer = customer; }

    void addLine(Product product, int qty) {
        lines.add(new OrderLine(product, qty));   // created here, never shared
    }
}

class Category {                                  // aggregation: products passed in, shared elsewhere
    private final List<Product> products = new ArrayList<>();
    void add(Product p) { products.add(p); }
}
```

### Key takeaways

- Association: objects are related; aggregation: whole-part with independent parts; composition: whole-part with owned parts.
- Composition implies the whole controls the parts' lifecycle.
- These distinctions guide APIs, persistence cascades and immutability decisions.

---

## 5.22 Object Class Methods (toString, equals, hashCode)

Every class inherits from `java.lang.Object`:

| Method | Default behavior | Override when |
| --- | --- | --- |
| `toString()` | `ClassName@hexHash` | Always useful for logs/debugging |
| `equals(Object)` | Identity (`==`) | Objects with value semantics |
| `hashCode()` | Identity-based | Whenever `equals` is overridden |
| `getClass()` | Runtime class | (final) |
| `clone()` | Shallow copy (protected) | Rarely (section 15.12) |
| `wait/notify/notifyAll` | Thread coordination | (final, section 12.12) |
| `finalize()` | Deprecated for removal | Never: use try-with-resources/Cleaner |

### Correct implementation

```java
public final class Money {
    private final BigDecimal amount;
    private final String currency;

    public Money(BigDecimal amount, String currency) {
        this.amount = amount.setScale(2, RoundingMode.HALF_EVEN);
        this.currency = Objects.requireNonNull(currency);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                              // same object
        if (!(o instanceof Money other)) return false;           // type check (null-safe)
        return amount.equals(other.amount) && currency.equals(other.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(amount, currency);                   // same fields as equals
    }

    @Override
    public String toString() {
        return amount + " " + currency;
    }
}
```

### The `equals`/`hashCode` contract

| Property | Meaning |
| --- | --- |
| Reflexive | `x.equals(x)` |
| Symmetric | `x.equals(y)` ⇔ `y.equals(x)` |
| Transitive | `x.equals(y)` and `y.equals(z)` ⇒ `x.equals(z)` |
| Consistent | Same result while fields don't change |
| Non-null | `x.equals(null)` is false |
| **Hash rule** | Equal objects **must** have equal hash codes |

Breaking the hash rule makes objects "disappear" in `HashSet`/`HashMap` (section 9.19). Records (section 11.15) generate correct `equals`, `hashCode` and `toString` automatically.

### Key takeaways

- Override `toString` for readable output, and `equals` + `hashCode` together for value objects.
- Use the same fields in `equals` and `hashCode`; `Objects.hash` helps.
- Records generate all three correctly.

---

## Part 5 exercises

1. Model `Product`, `DigitalProduct`, `PhysicalProduct` with `shippingCost()` and compute a mixed cart's shipping polymorphically.
2. Implement a `PaymentMethod` interface with three implementations and a `Checkout` that doesn't change when you add a fourth.
3. Rewrite an inheritance-based `LoggingList extends ArrayList` using composition.
4. Write `equals`/`hashCode` for `Customer` by email; put customers in a `HashSet` and verify duplicates are rejected; then break `hashCode` and observe the bug.

---

# Part 6: Packages and Access Modifiers

**Learning objectives:** organize code in packages; import types and static members; control visibility with the four access levels; follow naming conventions; structure real applications.

## 6.1 Introduction to Packages

A **package** is a namespace that groups related types and controls access.

| Benefit | Example |
| --- | --- |
| Avoid name clashes | `java.util.Date` vs `java.sql.Date` |
| Organize code | `com.shop.order`, `com.shop.payment` |
| Access control | Package-private members visible only inside the package |
| Distribution | Packages map to directories inside jars |

```
src/main/java/
└── com/shop/
    ├── order/
    │   ├── Order.java          // package com.shop.order;
    │   └── OrderService.java
    └── payment/
        └── PaymentMethod.java  // package com.shop.payment;
```

The **fully qualified name** of a class includes its package: `com.shop.order.Order`. `java.lang` (String, Math, Integer, System...) is imported automatically.

### Key takeaways

- Packages are namespaces mapped to directories.
- They prevent name clashes and enable package-level access control.
- `java.lang` is always available without import.

---

## 6.2 Creating Custom Packages

```java
// src/main/java/com/shop/order/Order.java
package com.shop.order;                  // must be the first statement

public class Order {
    // ...
}
```

```bash
javac -d out src/main/java/com/shop/order/Order.java src/main/java/com/shop/App.java
java -cp out com.shop.App
```

`-d out` creates `out/com/shop/order/Order.class`, mirroring the package. Maven and Gradle do this automatically from `src/main/java`.

| Rule | Detail |
| --- | --- |
| One package declaration per file | First non-comment statement |
| Directory must match | `com/shop/order/` for `package com.shop.order;` |
| No declaration | "Unnamed package": only for experiments |
| Subpackages are separate | `com.shop` and `com.shop.order` have no special access to each other |

### Key takeaways

- Declare the package first; mirror it in the directory structure.
- Build tools compile packages into matching directory trees.
- Subpackages are independent packages for access control.

---

## 6.3 Import Statements

```java
package com.shop.app;

import com.shop.order.Order;              // single-type import
import com.shop.payment.*;                // on-demand: all public types in the package (not subpackages)
import java.util.List;
import java.util.Map;

public class App {
    Order order;
    PaymentMethod method;
    java.sql.Date sqlDate;                // fully qualified name when names clash
    java.util.Date utilDate;
}
```

| Kind | Example | Notes |
| --- | --- | --- |
| Single-type | `import java.util.List;` | Preferred: explicit |
| On-demand | `import java.util.*;` | Convenient; can cause ambiguity |
| Module import (Java 25) | `import module java.base;` | Imports all packages exported by a module; handy in small programs |
| None | `java.lang.*` | Implicit |

Imports are a compile-time convenience: they don't load classes or affect runtime performance.

### Key takeaways

- Imports let you use simple names for types in other packages.
- Prefer single-type imports; qualify names on conflicts.
- Imports have no runtime cost.

---

## 6.4 Static Imports

`import static` brings static members into scope so they can be used without the class name.

```java
import static java.lang.Math.max;
import static java.lang.Math.PI;
import static java.util.stream.Collectors.*;
import static org.assertj.core.api.Assertions.assertThat;    // common in tests

double area = PI * r * r;
int best = max(a, b);
var byCategory = products.stream().collect(groupingBy(Product::category, counting()));
assertThat(total).isEqualByComparingTo("19.99");
```

Use static imports for widely recognized members (assertions, `Collectors`, math constants). Overuse hides where names come from.

### Key takeaways

- Static imports remove the class prefix for static fields and methods.
- Great for test assertions and collector-heavy code.
- Use sparingly for readability.

---

## 6.5 Access Modifiers: Private, Default, Protected, Public

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
| --- | --- | --- | --- | --- |
| `private` | ✓ | ✗ | ✗ | ✗ |
| *(default / package-private)* | ✓ | ✓ | ✗ | ✗ |
| `protected` | ✓ | ✓ | ✓ (through inheritance) | ✗ |
| `public` | ✓ | ✓ | ✓ | ✓ |

```java
package com.shop.order;

public class Order {                              // public: usable from any package
    private BigDecimal total;                     // private: only Order
    List<OrderLine> lines;                        // package-private: com.shop.order only
    protected void onStatusChange() { }           // protected: package + subclasses
    public BigDecimal total() { return total; }   // public API
}
```

```mermaid
flowchart TB
    PUB["public: everyone"] --> PROT["protected: package + subclasses"]
    PROT --> DEF["default: same package"]
    DEF --> PRIV["private: same class"]
```

### Where modifiers apply

| Element | Allowed |
| --- | --- |
| Top-level class/interface | `public` or default |
| Members (fields, methods, constructors, nested types) | All four |
| Interface members | Implicitly `public` (methods may be `private`) |

`protected` subtlety: a subclass in another package can access a protected member only through references of its own type (or subtypes), not through arbitrary superclass instances.

**Rule of thumb:** start with the most restrictive level (`private`), and widen only when needed.

### Key takeaways

- Four levels: private, package-private (default), protected, public.
- Top-level types are public or package-private.
- Minimize accessibility; make APIs explicit.

---

## 6.6 Package-Level Access

Package-private (no modifier) is a powerful tool for hiding implementation details inside a package while sharing them among its classes.

```java
package com.shop.payment;

public interface PaymentGateway {                 // public API
    PaymentResult charge(BigDecimal amount, String token);
    static PaymentGateway create() { return new StripeGateway(new HttpClientWrapper()); }
}

class StripeGateway implements PaymentGateway {    // package-private implementation
    private final HttpClientWrapper http;
    StripeGateway(HttpClientWrapper http) { this.http = http; }
    public PaymentResult charge(BigDecimal amount, String token) { /* ... */ return null; }
}

class HttpClientWrapper { }                        // internal helper
```

Other packages see only `PaymentGateway`. Tests in the same package (same package name under `src/test/java`) can still access package-private classes.

The **Java Platform Module System** (`module-info.java`, Java 9) adds a stronger layer: only `exports`-ed packages are accessible to other modules, even if their classes are public.

```java
// module-info.java
module com.shop.payment {
    exports com.shop.payment;              // internal packages stay hidden
    requires java.net.http;
}
```

### Key takeaways

- Package-private hides implementation classes behind a public interface.
- Same-package tests can still reach package-private code.
- Modules add package-level encapsulation across jars.

---

## 6.7 Naming Conventions

| Element | Convention | Example |
| --- | --- | --- |
| Package | Lowercase, reversed domain | `com.shopsphere.order.api` |
| Class, interface, enum, record | PascalCase nouns | `OrderService`, `PaymentMethod`, `OrderStatus` |
| Method | camelCase verbs | `calculateTotal()`, `isPaid()`, `toDto()` |
| Variable, parameter | camelCase | `unitPrice`, `customerId` |
| Constant (`static final`) | UPPER_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` |
| Enum constant | UPPER_SNAKE_CASE | `OrderStatus.SHIPPED` |
| Type parameter | Single uppercase letter | `T`, `E`, `K`, `V`, `R` |
| Boolean getters | `is`/`has`/`can` prefix | `isActive()`, `hasStock()` |
| Test class | `<ClassUnderTest>Test` | `OrderServiceTest` |

Avoid abbreviations (`ordSvc`), Hungarian notation (`strName`), and generic names (`Manager`, `Util`, `Data`) without context.

### Key takeaways

- Packages lowercase; types PascalCase; members camelCase; constants UPPER_SNAKE_CASE.
- Names should reveal intent.
- Consistent naming is a team-wide readability multiplier.

---

## 6.8 Organizing Java Applications

### Package by layer vs by feature

```
# Package by layer                    # Package by feature (recommended)
com.shop                              com.shop
├── controller                        ├── order
│   ├── OrderController               │   ├── OrderController
│   └── ProductController             │   ├── OrderService
├── service                           │   ├── OrderRepository
│   ├── OrderService                  │   └── Order
│   └── ProductService                ├── product
├── repository                        │   ├── ProductController
└── model                             │   ├── ProductService
                                      │   └── Product
                                      └── shared
```

| | By layer | By feature |
| --- | --- | --- |
| Finding code for one feature | Spread across packages | One package |
| Package-private encapsulation | Hard (everything must be public) | Natural |
| Extracting a microservice later | Hard | Easier |

### Maven project layout

```
shop/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/shop/...         # production code
    │   └── resources/                # config files, templates
    └── test/
        ├── java/com/shop/...         # tests, same packages
        └── resources/
```

### Dependencies between packages

```mermaid
flowchart LR
    ORDER[com.shop.order] --> PRODUCT[com.shop.product]
    ORDER --> PAYMENT[com.shop.payment]
    ORDER --> SHARED[com.shop.shared]
    PRODUCT --> SHARED
    PAYMENT --> SHARED
```

Keep dependencies acyclic; tools like ArchUnit can enforce rules in tests.

### Key takeaways

- Prefer package-by-feature with package-private internals.
- Follow the standard Maven layout; tests mirror production packages.
- Keep package dependencies acyclic and enforce them.

---

## Part 6 exercises

1. Restructure a small shop application from package-by-layer into package-by-feature, making internals package-private.
2. Demonstrate each access level with classes in two packages and a subclass.
3. Create a `module-info.java` that exports only the API package of a payment module.
4. Use static imports to tidy a test class using AssertJ.

---

# Part 7: Arrays and Strings

**Learning objectives:** create, traverse, copy, sort and search arrays (including multidimensional and jagged); use the `Arrays` utility class; understand `String` immutability, the string pool and comparison; build strings efficiently; format text and use text blocks.

## 7.1 One-Dimensional Arrays

An **array** is a fixed-size, ordered container of elements of one type, stored contiguously and accessed by a zero-based index.

```java
int[] stock = new int[5];                 // [0, 0, 0, 0, 0]
stock[0] = 12;
stock[4] = 3;
System.out.println(stock.length);         // 5 (a field, not a method)
// stock[5] = 1;                          // ArrayIndexOutOfBoundsException

String[] skus = new String[3];            // [null, null, null]
double[] prices = {19.99, 5.50, 12.00};   // initializer
```

```mermaid
flowchart LR
    REF["prices (reference)"] --> ARR
    subgraph ARR["double[] on the heap (length 3)"]
        I0["[0] 19.99"] --- I1["[1] 5.50"] --- I2["[2] 12.00"]
    end
```

| Property | Detail |
| --- | --- |
| Fixed length | Set at creation; use `ArrayList` for growth |
| Default values | 0, 0.0, false, `'\u0000'`, null |
| Arrays are objects | Created with `new`, live on the heap, have `length` |
| Covariance | `Object[] o = new String[2]; o[0] = 1;` → `ArrayStoreException` at runtime |

### Key takeaways

- Arrays are fixed-size, indexed from 0, and bounds-checked.
- Elements get default values; `length` gives the size.
- Use collections when the size changes.

---

## 7.2 Multidimensional Arrays

A multidimensional array is an **array of arrays**.

```java
int[][] salesByStoreAndMonth = new int[3][12];      // 3 stores × 12 months
salesByStoreAndMonth[0][11] = 1500;                 // store 0, December

int[][] grid = {
    {1, 2, 3},
    {4, 5, 6}
};
System.out.println(grid.length);       // 2 rows
System.out.println(grid[0].length);    // 3 columns
System.out.println(grid[1][2]);        // 6
```

```mermaid
flowchart LR
    G["grid"] --> R["int[][] (rows)"]
    R --> R0["row 0 → int[] {1, 2, 3}"]
    R --> R1["row 1 → int[] {4, 5, 6}"]
```

Each row is a separate array object, which is why rows can have different lengths (section 7.3).

### Key takeaways

- `type[][]` is an array whose elements are arrays.
- Access with `a[row][col]`; `a.length` rows, `a[i].length` columns.
- Rows are independent array objects.

---

## 7.3 Jagged Arrays

Rows of different lengths:

```java
int[][] ordersPerDay = new int[3][];        // rows created later
ordersPerDay[0] = new int[] {5, 3};
ordersPerDay[1] = new int[] {8};
ordersPerDay[2] = new int[] {2, 7, 1, 4};

for (int[] day : ordersPerDay) {
    System.out.println(Arrays.toString(day) + " → " + Arrays.stream(day).sum());
}

// Triangle
int[][] triangle = new int[4][];
for (int i = 0; i < triangle.length; i++) triangle[i] = new int[i + 1];
```

Jagged arrays save memory when rows vary, such as per-customer order lists of different lengths (though a `List<List<Integer>>` is often clearer).

### Key takeaways

- Jagged arrays have rows of differing lengths.
- Create the outer array first, then each row.
- Always use `row.length`, never assume a fixed width.

---

## 7.4 Array Initialization and Traversal

```java
int[] a = new int[3];                     // defaults
int[] b = {1, 2, 3};                      // initializer (declaration only)
int[] c = new int[] {1, 2, 3};            // anonymous array: usable anywhere
int[] d = new int[5];
Arrays.fill(d, 7);                        // [7, 7, 7, 7, 7]
int[] squares = new int[5];
Arrays.setAll(squares, i -> i * i);       // [0, 1, 4, 9, 16]

// traversal
for (int i = 0; i < b.length; i++) System.out.println(i + ": " + b[i]);
for (int x : b) System.out.println(x);
Arrays.stream(b).forEach(System.out::println);
IntStream.range(0, b.length).filter(i -> b[i] > 1).forEach(System.out::println);

System.out.println(Arrays.toString(b));             // [1, 2, 3] (println(b) prints [I@1b6d3586)
System.out.println(Arrays.deepToString(new int[][] {{1, 2}, {3}}));   // [[1, 2], [3]]
```

### Key takeaways

- Initialize with defaults, literals, `fill` or `setAll`.
- Traverse with indexed `for`, enhanced `for`, or streams.
- Print with `Arrays.toString`/`deepToString`.

---

## 7.5 Array Copying and Sorting

### Copying

```java
int[] src = {5, 3, 9, 1};
int[] alias = src;                                   // NOT a copy: same array
int[] copy1 = src.clone();                           // shallow copy
int[] copy2 = Arrays.copyOf(src, src.length);        // copy (can also grow/truncate)
int[] bigger = Arrays.copyOf(src, 6);                // [5, 3, 9, 1, 0, 0]
int[] middle = Arrays.copyOfRange(src, 1, 3);        // [3, 9]
int[] dest = new int[4];
System.arraycopy(src, 0, dest, 0, src.length);       // fastest low-level copy
```

For arrays of objects, all of these copy **references** (shallow); the objects are shared.

### Sorting

```java
int[] nums = {5, 3, 9, 1};
Arrays.sort(nums);                                     // [1, 3, 5, 9] (dual-pivot quicksort for primitives)

String[] names = {"pen", "Mug", "book"};
Arrays.sort(names);                                    // [Mug, book, pen] (natural order: uppercase first)
Arrays.sort(names, String.CASE_INSENSITIVE_ORDER);     // [book, Mug, pen]

Product[] products = loadProducts();
Arrays.sort(products, Comparator.comparing(Product::getPrice).reversed());   // stable TimSort for objects
Arrays.parallelSort(nums);                             // parallel for very large arrays
```

### Key takeaways

- Assignment copies the reference; use `clone`, `copyOf` or `arraycopy` to copy.
- Copies of object arrays are shallow.
- `Arrays.sort` sorts primitives (quicksort) and objects (stable TimSort with comparators).

---

## 7.6 Searching Arrays

```java
int[] skus = {104, 230, 312, 450, 987};                // must be sorted for binary search

// Linear search: O(n), works on unsorted data
static int indexOf(int[] a, int key) {
    for (int i = 0; i < a.length; i++) if (a[i] == key) return i;
    return -1;
}

// Binary search: O(log n), requires sorted data
int pos = Arrays.binarySearch(skus, 312);              // 2
int missing = Arrays.binarySearch(skus, 300);          // negative: -(insertionPoint) - 1 = -3
```

```mermaid
flowchart LR
    S["search 312 in [104, 230, 312, 450, 987]"] --> M1["mid = 312 → found"]
    S2["search 450"] --> A["mid = 312 < 450 → right half [450, 987]"] --> B["mid = 450 → found"]
```

Manual binary search (note overflow-safe midpoint):

```java
static int binarySearch(int[] a, int key) {
    int low = 0, high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) >>> 1;          // avoids int overflow of (low + high) / 2
        if (a[mid] < key) low = mid + 1;
        else if (a[mid] > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

### Key takeaways

- Linear search works on any array in O(n).
- Binary search is O(log n) but needs sorted data.
- A negative result from `binarySearch` encodes the insertion point.

---

## 7.7 Arrays Utility Class

| Method | Purpose |
| --- | --- |
| `toString`, `deepToString` | Readable output |
| `sort`, `parallelSort` | Sorting (with optional comparator/range) |
| `binarySearch` | Search sorted arrays |
| `fill`, `setAll` | Initialize |
| `copyOf`, `copyOfRange` | Copy/resize |
| `equals`, `deepEquals` | Content comparison (`==` compares references) |
| `hashCode`, `deepHashCode` | Content-based hash |
| `asList` | Fixed-size `List` view backed by the array |
| `stream` | Stream over the array |
| `compare`, `mismatch` | Lexicographic comparison, first differing index |

```java
int[] a = {1, 2, 3}, b = {1, 2, 3};
System.out.println(a == b);                    // false
System.out.println(a.equals(b));               // false (Object.equals)
System.out.println(Arrays.equals(a, b));       // true

List<String> view = Arrays.asList("mug", "pen");
// view.add("cup");                            // UnsupportedOperationException: fixed size
view.set(0, "cup");                            // allowed, writes through to the array
List<String> copy = new ArrayList<>(Arrays.asList("mug", "pen"));   // modifiable
```

### Key takeaways

- `Arrays` provides sorting, searching, filling, copying, comparing and printing.
- Compare arrays with `Arrays.equals`, not `==` or `equals`.
- `Arrays.asList` is a fixed-size view; copy it for a growable list.

---

## 7.8 String Class

`String` represents an immutable sequence of characters (UTF-16 code units internally, stored compactly as Latin-1 bytes when possible since Java 9).

```java
String a = "Hello";                        // literal (pooled)
String b = new String("Hello");            // new object (rarely needed)
char[] chars = {'S', 'h', 'o', 'p'};
String c = new String(chars);
String d = String.valueOf(42);             // "42"
String e = String.join(", ", "mug", "pen");   // "mug, pen"
String f = "ab".repeat(3);                 // "ababab"
int len = a.length();                      // 5
char first = a.charAt(0);                  // 'H'
```

`String` is `final`, implements `CharSequence` and `Comparable<String>`, and is used everywhere: keys in maps, identifiers, messages, I/O.

### Key takeaways

- Strings are immutable character sequences with compact internal storage.
- Create them from literals, `valueOf`, `join`, `repeat` or char arrays.
- `String` is final and comparable.

---

## 7.9 String Immutability

Once created, a `String` never changes. "Modifying" methods return **new** strings.

```java
String s = "mug";
s.toUpperCase();                 // result discarded!
System.out.println(s);           // "mug"
s = s.toUpperCase();             // reassign the variable to the new string
System.out.println(s);           // "MUG"
```

```mermaid
flowchart LR
    V["s"] -.->|before| A["'mug'"]
    V -->|after reassignment| B["'MUG' (new object)"]
```

| Why immutable | Benefit |
| --- | --- |
| Safe sharing | Many references to one string without defensive copies |
| String pool | Literals can be shared safely |
| Thread safety | No synchronization needed |
| Security | File paths, URLs, class names can't change after validation |
| Hash caching | `hashCode` computed once; fast as map keys |

Cost: repeated modification creates garbage; use `StringBuilder` (section 7.13).

### Key takeaways

- String methods return new strings; the original never changes.
- Immutability enables pooling, safe sharing, thread safety and cached hashes.
- Build strings incrementally with `StringBuilder`.

---

## 7.10 String Pool

The JVM keeps a **string pool** (in the heap) of unique string literals. Identical literals share one object.

```java
String a = "mug";
String b = "mug";                 // same pooled object
String c = new String("mug");     // new heap object
String d = c.intern();            // pooled instance

System.out.println(a == b);       // true
System.out.println(a == c);       // false
System.out.println(a == d);       // true
System.out.println(a.equals(c));  // true

String e = "m" + "ug";            // compile-time constant → pooled: a == e is true
String part = "m";
String f = part + "ug";           // computed at runtime → new object: a == f is false
```

```mermaid
flowchart LR
    subgraph heap["Heap"]
        subgraph pool["String pool"]
            P1["'mug'"]
        end
        OBJ["String object 'mug' (new)"]
    end
    A[a] --> P1
    B[b] --> P1
    D[d] --> P1
    C[c] --> OBJ
```

The pool is an optimization detail: never rely on `==` for string equality.

### Key takeaways

- Literals and compile-time constants are pooled and shared.
- `new String(...)` and runtime concatenation create new objects.
- `intern()` returns the pooled instance; always compare with `equals`.

---

## 7.11 String Comparison

```java
String s1 = "Mug", s2 = "mug";
s1.equals(s2);                    // false: case-sensitive content
s1.equalsIgnoreCase(s2);          // true
s1.compareTo(s2);                 // negative: 'M' (77) < 'm' (109)
s1.compareToIgnoreCase(s2);       // 0
"apple".compareTo("banana");      // negative
Objects.equals(maybeNull, "mug"); // null-safe
"mug".equals(input);              // literal first: no NPE when input is null
s1.contentEquals(new StringBuilder("Mug"));   // compare with any CharSequence
```

| Method | Compares | Returns |
| --- | --- | --- |
| `==` | Identity | boolean (almost never what you want) |
| `equals` | Content, case-sensitive | boolean |
| `equalsIgnoreCase` | Content, ignoring case | boolean |
| `compareTo` | Lexicographic (UTF-16 values) | negative / 0 / positive |
| `Collator.getInstance(locale).compare` | Language-aware order (é vs e) | negative / 0 / positive |

For user-facing sorting (names with accents), use `java.text.Collator`.

### Key takeaways

- Use `equals`/`equalsIgnoreCase` for content, never `==`.
- `compareTo` orders strings lexicographically by character codes.
- Use `Objects.equals` or literal-first calls for null safety; `Collator` for locale-aware sorting.

---

## 7.12 String Concatenation

```java
String name = "Alice";
int items = 3;
String msg = "Hello " + name + ", you have " + items + " items";   // + with any type
String s = "Total: " + 1 + 2;          // "Total: 12" (left to right)
String t = 1 + 2 + " items";           // "3 items"
String joined = String.join(" | ", List.of("mug", "pen", "cup"));
String viaConcat = "a".concat("b");
```

Since Java 9, `+` compiles to an efficient `invokedynamic` (`StringConcatFactory`) call, so a single expression with many `+` is fine. **Loops** are the problem:

```java
// Bad: creates a new String each iteration → O(n²) copying
String csv = "";
for (String sku : skus) csv += sku + ",";

// Good
StringBuilder sb = new StringBuilder();
for (String sku : skus) sb.append(sku).append(',');
String csv2 = sb.toString();

// Best for this case
String csv3 = String.join(",", skus);
String csv4 = skus.stream().collect(Collectors.joining(","));
```

### Key takeaways

- `+` concatenates any values with strings; evaluation is left to right.
- Single expressions are optimized; concatenation in loops is not.
- Use `StringBuilder`, `String.join` or `Collectors.joining` for repeated building.

---

## 7.13 StringBuilder

`StringBuilder` is a **mutable**, resizable character sequence for efficient string building.

```java
StringBuilder receipt = new StringBuilder(256);       // optional initial capacity
receipt.append("Order #").append(42).append('\n');
receipt.append(String.format("%-10s %6.2f%n", "Mug", 12.90));
receipt.insert(0, "=== RECEIPT ===\n");
receipt.replace(0, 3, "***");
receipt.deleteCharAt(receipt.length() - 1);
receipt.reverse();                                   // in place
receipt.setLength(0);                                // clear
String result = receipt.toString();
```

| Method | Effect |
| --- | --- |
| `append(x)` | Add at the end (overloaded for all types) |
| `insert(i, x)` | Insert at index |
| `delete(start, end)`, `deleteCharAt(i)` | Remove |
| `replace(start, end, s)` | Replace a range |
| `reverse()` | Reverse in place |
| `setCharAt`, `setLength` | Modify |
| `capacity`, `ensureCapacity` | Internal buffer management |

It grows its internal array automatically (roughly doubling). `StringBuilder` is **not thread-safe**; it's meant for local use.

### Key takeaways

- `StringBuilder` mutates in place and avoids creating many strings.
- Methods return `this`, enabling chaining.
- Use it for loops and incremental building within one thread.

---

## 7.14 StringBuffer

`StringBuffer` has the same API as `StringBuilder` but its methods are `synchronized`.

| | `String` | `StringBuilder` | `StringBuffer` |
| --- | --- | --- | --- |
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (synchronized methods) |
| Performance | Fine for few changes | Fastest for building | Slower (locking) |
| Since | 1.0 | 5 | 1.0 |
| Use today | Values | Local string building | Legacy APIs only |

Sharing one mutable buffer across threads is rarely a good design even when synchronized; build strings per thread and combine results. In new code, use `StringBuilder`.

### Key takeaways

- `StringBuffer` is the synchronized, older sibling of `StringBuilder`.
- Its locking costs performance and is rarely needed.
- Prefer `StringBuilder` for new code.

---

## 7.15 String Formatting

```java
String name = "Alice";
double total = 1234.5;
int items = 3;

String.format("%s bought %d items for %.2f EUR", name, items, total);  // "Alice bought 3 items for 1234.50 EUR"
"%s owes %,.2f".formatted(name, total);                                 // "Alice owes 1,234.50" (Java 15+)
System.out.printf("%-10s|%8.2f|%n", "Mug", 12.9);                       // "Mug       |   12.90|"
String.format("%05d", 42);                                              // "00042"
String.format("%x", 255);                                               // "ff"
String.format(Locale.GERMANY, "%,.2f", total);                          // "1.234,50"
```

| Specifier | Meaning |
| --- | --- |
| `%s` | String (calls `toString`) |
| `%d` | Integer |
| `%f`, `%.2f` | Floating point, 2 decimals |
| `%e` | Scientific notation |
| `%x`, `%o` | Hex, octal |
| `%c`, `%b` | Char, boolean |
| `%n` | Platform line separator |
| `%%` | Literal `%` |
| Flags | `-` left-align, `0` zero-pad, `,` grouping, `+` sign; width e.g. `%10s` |

For currencies and locale-aware numbers, use `NumberFormat.getCurrencyInstance(locale)`; for dates, `DateTimeFormatter` (section 11.14).

### Key takeaways

- `String.format`, `formatted` and `printf` use `%` specifiers with width, precision and flags.
- Pass a `Locale` when formatting numbers for users.
- Use `NumberFormat` for currencies and `DateTimeFormatter` for dates.

---

## 7.16 Text Blocks

Text blocks (Java 15+) are multi-line string literals delimited by `"""`.

```java
String json = """
        {
          "sku": "MUG-1",
          "name": "Red mug",
          "price": 12.90
        }
        """;

String sql = """
        SELECT o.id, o.total
        FROM orders o
        WHERE o.customer_id = ?
          AND o.status = 'PAID'
        ORDER BY o.created_at DESC
        """;

String html = """
        <p>Hello, %s!</p>
        """.formatted(name);
```

| Rule | Detail |
| --- | --- |
| Opening `"""` | Must be followed by a line break |
| Indentation | Common leading whitespace is removed (based on the least-indented line, including the closing `"""`) |
| Line endings | Normalized to `\n` |
| Escapes | `\` at line end joins lines; `\s` keeps a trailing space; `\"""` for literal triple quotes |
| Trailing newline | Included if the closing `"""` is on its own line |

Text blocks are still plain `String`s; combine with `formatted` for values (and use `PreparedStatement` parameters, not formatting, for SQL values).

### Key takeaways

- Text blocks make multi-line strings (JSON, SQL, HTML) readable.
- Incidental indentation is stripped automatically.
- Use `formatted` for interpolation; parameters for SQL.

---

## 7.17 String Methods and Manipulation

| Category | Methods |
| --- | --- |
| Inspect | `length`, `isEmpty`, `isBlank` (11), `charAt`, `codePointAt`, `chars` |
| Search | `indexOf`, `lastIndexOf`, `contains`, `startsWith`, `endsWith`, `matches` |
| Extract | `substring`, `split`, `lines` (11), `toCharArray` |
| Transform | `toUpperCase`, `toLowerCase`, `trim`, `strip` (11, Unicode-aware), `stripLeading`, `stripTrailing`, `replace`, `replaceAll`, `repeat` (11), `indent` (12), `translateEscapes` |
| Compare | `equals`, `equalsIgnoreCase`, `compareTo`, `regionMatches` |
| Build | `join`, `valueOf`, `formatted`, `concat` |

```java
String raw = "  Red Mug, Blue Mug ,Green Cup  ";
String cleaned = raw.strip();                                 // "Red Mug, Blue Mug ,Green Cup"
String[] items = cleaned.split("\\s*,\\s*");                  // ["Red Mug", "Blue Mug", "Green Cup"]
boolean hasMug = cleaned.contains("Mug");                     // true
int firstMug = cleaned.indexOf("Mug");                        // 4
String sku = "mug-001".toUpperCase().replace("-", "_");       // "MUG_001"
String initials = Arrays.stream("Alice Mary Jones".split(" "))
        .map(w -> w.substring(0, 1)).collect(Collectors.joining());   // "AMJ"
boolean validSku = "MUG-001".matches("[A-Z]{3}-\\d{3}");     // true
long vowels = "Notebook".toLowerCase().chars().filter(ch -> "aeiou".indexOf(ch) >= 0).count();  // 4
"line1\nline2".lines().forEach(System.out::println);
String padded = "%-8s".formatted("Mug");                       // "Mug     "
```

**Case conversion and locales:** `"TITLE".toLowerCase()` uses the default locale; in Turkish, `I` lowercases to a dotless `ı`. For identifiers and protocol values use `toLowerCase(Locale.ROOT)`.

**Unicode:** `length()` counts UTF-16 code units; emojis and some characters use two (surrogate pairs). Use `codePointCount` or `codePoints()` when counting user-visible characters matters.

### Key takeaways

- String methods cover inspection, search, extraction, transformation and comparison.
- `strip`, `isBlank`, `lines`, `repeat` are modern Unicode-aware helpers.
- Use `Locale.ROOT` for non-user-facing case conversion; be aware of surrogate pairs.

---

## Part 7 exercises

1. Write a method that rotates an array by k positions using `System.arraycopy`.
2. Store weekly sales for 4 stores in a 2D array and print totals per store and per day.
3. Build a receipt with `StringBuilder` and `String.format`, aligned in columns.
4. Explain the output of `==` and `equals` for six string pairs created with literals, `new`, concatenation and `intern`.

---

# Part 8: Exception Handling

**Learning objectives:** understand what exceptions are and the hierarchy; distinguish checked, unchecked and errors; handle exceptions with try-catch-finally and try-with-resources; throw and declare exceptions; create custom exceptions; follow propagation; apply best practices.

## 8.1 Introduction to Exceptions

An **exception** is an event that disrupts normal program flow, represented as an object carrying information about the problem (type, message, stack trace, cause).

```java
int[] stock = {5, 3};
System.out.println(stock[5]);
```

```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 2
    at com.shop.Demo.main(Demo.java:6)
```

| Without exceptions (error codes) | With exceptions |
| --- | --- |
| Every call returns a status to check | Normal path stays clean |
| Easy to ignore errors silently | Unhandled exceptions stop the thread visibly |
| Error details lost | Type, message, stack trace, cause chain |
| Handling mixed with logic | Handling separated in `catch` blocks, possibly far up the stack |

```mermaid
flowchart TD
    A[Statement] --> B{Exception thrown?}
    B -->|no| C[Next statement]
    B -->|yes| D{"Matching catch<br/>in this method?"}
    D -->|yes| E[Handle]
    D -->|no| F["Propagate to caller<br/>(stack unwinds)"]
    F --> G{"Reached top of thread?"}
    G -->|yes| H["Thread terminates,<br/>stack trace printed"]
```

### Key takeaways

- Exceptions are objects describing abnormal events.
- They separate error handling from normal logic and can't be ignored silently.
- Unhandled exceptions propagate up the call stack.

---

## 8.2 Exception Hierarchy

```mermaid
classDiagram
    Throwable <|-- Error
    Throwable <|-- Exception
    Error <|-- OutOfMemoryError
    Error <|-- StackOverflowError
    Exception <|-- IOException
    Exception <|-- SQLException
    Exception <|-- InterruptedException
    Exception <|-- RuntimeException
    IOException <|-- FileNotFoundException
    RuntimeException <|-- NullPointerException
    RuntimeException <|-- IllegalArgumentException
    RuntimeException <|-- IllegalStateException
    RuntimeException <|-- IndexOutOfBoundsException
    RuntimeException <|-- ArithmeticException
    RuntimeException <|-- ClassCastException
    IllegalArgumentException <|-- NumberFormatException
```

| Branch | Checked by compiler? | Meaning |
| --- | --- | --- |
| `Throwable` | — | Root of everything throwable |
| `Error` | No | Serious JVM problems; don't catch normally |
| `Exception` (except `RuntimeException`) | **Yes** (checked) | Recoverable conditions outside program control |
| `RuntimeException` | No (unchecked) | Programming errors or invalid state/arguments |

`Throwable` provides `getMessage()`, `getCause()`, `printStackTrace()`, `getStackTrace()`, `addSuppressed()`.

### Key takeaways

- `Throwable` splits into `Error` and `Exception`; `RuntimeException` is a special subtree.
- Checked exceptions are `Exception` subclasses outside `RuntimeException`.
- Catch the most specific type that you can actually handle.

---

## 8.3 Checked Exceptions

Checked exceptions must be **caught** or **declared** with `throws`; the compiler enforces it.

```java
// Compile error: unreported exception IOException
// String content = Files.readString(Path.of("prices.csv"));

// Option 1: handle
try {
    String content = Files.readString(Path.of("prices.csv"));
} catch (IOException e) {
    System.err.println("Cannot read price list: " + e.getMessage());
}

// Option 2: declare
public String loadPrices() throws IOException {
    return Files.readString(Path.of("prices.csv"));
}
```

| Common checked exceptions | When |
| --- | --- |
| `IOException`, `FileNotFoundException` | File and network I/O |
| `SQLException` | JDBC |
| `InterruptedException` | A waiting thread was interrupted |
| `ClassNotFoundException`, `ReflectiveOperationException` | Reflection |
| `TimeoutException`, `ExecutionException` | Concurrency |

Checked exceptions represent conditions a caller can reasonably be expected to recover from. They don't compose well with lambdas (functional interfaces don't declare them), which is why modern frameworks (Spring) tend to wrap them in unchecked exceptions.

### Key takeaways

- The compiler forces checked exceptions to be caught or declared.
- They model recoverable external failures (I/O, database).
- Wrap them in unchecked exceptions when callers can't reasonably handle them.

---

## 8.4 Unchecked Exceptions

Subclasses of `RuntimeException` (and `Error`) don't need to be caught or declared.

| Exception | Typical cause |
| --- | --- |
| `NullPointerException` | Calling a method on `null` (helpful messages since Java 14 name the null expression) |
| `IllegalArgumentException` | Invalid method argument |
| `IllegalStateException` | Method called at the wrong time (e.g. shipping an unpaid order) |
| `IndexOutOfBoundsException` | Bad index |
| `ArithmeticException` | Integer division by zero, `Math.*Exact` overflow |
| `ClassCastException` | Invalid downcast |
| `NumberFormatException` | Parsing invalid numbers |
| `UnsupportedOperationException` | Modifying an immutable collection |
| `ConcurrentModificationException` | Modifying a collection while iterating |

```java
public void ship(Order order) {
    Objects.requireNonNull(order, "order must not be null");          // NPE with a clear message
    if (order.status() != OrderStatus.PAID) {
        throw new IllegalStateException("Order " + order.id() + " is not paid");
    }
    // ...
}
```

They usually indicate **bugs** or contract violations; fix the cause rather than catching them everywhere.

### Key takeaways

- Unchecked exceptions don't need declaring or catching.
- They signal programming errors and contract violations.
- Validate inputs early with clear messages (`requireNonNull`, `IllegalArgumentException`).

---

## 8.5 Errors vs. Exceptions

| | `Error` | `Exception` |
| --- | --- | --- |
| Represents | Serious problems in the JVM or environment | Conditions applications may handle |
| Examples | `OutOfMemoryError`, `StackOverflowError`, `NoClassDefFoundError`, `ExceptionInInitializerError` | `IOException`, `IllegalArgumentException` |
| Recoverable | Usually not | Often |
| Catch it? | Generally no (maybe log and exit at the top level) | Yes, where meaningful |

```java
// Don't do this in normal code:
try { process(); } catch (Throwable t) { /* swallows OutOfMemoryError too */ }
```

Catching `Throwable` or `Error` hides catastrophic states. At the top level of a thread or application, log and terminate, letting the process restart cleanly (as containers do with `-XX:+ExitOnOutOfMemoryError`).

### Key takeaways

- Errors are severe JVM/environment problems; exceptions are application-level conditions.
- Don't catch `Error` or `Throwable` in business code.
- Let the process fail fast and restart on fatal errors.

---

## 8.6 Try-Catch Blocks

```java
try {
    int qty = Integer.parseInt(input);              // code that may throw
    cart.add(sku, qty);
} catch (NumberFormatException e) {                 // handler for that type (and subclasses)
    System.out.println("Quantity must be a number: " + input);
}
```

```mermaid
flowchart TD
    T[try block] -->|no exception| AFTER[continue after try-catch]
    T -->|NumberFormatException| C[catch block] --> AFTER
    T -->|other exception| UP[propagate to caller]
```

| Rule | Detail |
| --- | --- |
| Statements after the throwing line in `try` | Skipped |
| Catch parameter | Holds the exception object |
| No matching catch | Exception propagates |
| Handled exception | Execution continues after the try-catch |

Keep `try` blocks small, so it's clear which statement can fail.

### Key takeaways

- `try` wraps risky code; `catch` handles matching exception types.
- After handling, execution continues after the block.
- Keep try blocks narrow and handle only what you can recover from.

---

## 8.7 Multiple Catch Blocks

```java
try {
    Order order = repository.load(orderId);          // may throw IOException
    payment.charge(order);                           // may throw PaymentDeclinedException
} catch (FileNotFoundException e) {                  // most specific first
    log.warn("Order file missing: {}", orderId);
} catch (IOException e) {                            // more general after
    log.error("Storage error", e);
} catch (PaymentDeclinedException | PaymentTimeoutException e) {   // multi-catch (Java 7)
    notifyCustomer(e.getMessage());
}
```

| Rule | Detail |
| --- | --- |
| Order | Subclasses before superclasses; otherwise compile error (unreachable catch) |
| First match wins | Only one catch block runs |
| Multi-catch | `catch (A \| B e)`; A and B can't be subclass-related; `e` is effectively final |

### Key takeaways

- Order catch blocks from specific to general.
- Only the first matching catch runs.
- Multi-catch shares one handler for unrelated exception types.

---

## 8.8 Nested Try Blocks

```java
try {
    List<String> lines = Files.readAllLines(Path.of("orders.csv"));
    for (String line : lines) {
        try {
            orders.add(parseOrder(line));                        // inner: handle per-line problems
        } catch (IllegalArgumentException e) {
            log.warn("Skipping invalid line: {}", line);
        }
    }
} catch (IOException e) {                                        // outer: handle file-level problems
    log.error("Cannot read orders file", e);
}
```

An exception not caught by the inner block propagates to the outer one. Nesting is useful when different scopes need different handling (skip a bad record vs abort the whole import), but deep nesting hurts readability; extract the inner part into a method.

### Key takeaways

- Inner try blocks handle local problems; outer blocks handle broader failures.
- Uncaught inner exceptions propagate outward.
- Extract methods instead of nesting deeply.

---

## 8.9 Finally Block

`finally` runs **whether or not** an exception occurs, typically for cleanup.

```java
Lock lock = inventoryLock;
lock.lock();
try {
    reserveStock(order);
} finally {
    lock.unlock();                     // always released, even if reserveStock throws
}
```

```mermaid
flowchart TD
    T[try] -->|success| F[finally]
    T -->|exception caught| C[catch] --> F
    T -->|exception not caught| F2[finally] --> P[propagate]
    F --> N[next statement]
```

| Situation | finally runs? |
| --- | --- |
| Normal completion | Yes |
| Exception caught | Yes (after catch) |
| Exception not caught | Yes (before propagating) |
| `return` in try | Yes (before returning) |
| `System.exit()` or JVM crash | No |

**Don't `return` or throw from `finally`**: it overrides the original result or swallows the original exception. For resources implementing `AutoCloseable`, use try-with-resources (section 8.12) instead.

### Key takeaways

- `finally` always runs for cleanup (locks, counters, resources).
- Never return or throw from `finally`.
- Prefer try-with-resources for closing resources.

---

## 8.10 Throw and Throws

| Keyword | Where | Purpose |
| --- | --- | --- |
| `throw` | Inside a method body | Throws an exception object now |
| `throws` | Method signature | Declares exceptions the method may propagate |

```java
public void withdraw(BigDecimal amount) {
    if (amount.signum() <= 0) {
        throw new IllegalArgumentException("Amount must be positive: " + amount);   // throw
    }
}

public Product loadProduct(Path file) throws IOException {                          // throws
    String json = Files.readString(file);
    return parse(json);
}
```

### Rethrowing and wrapping

```java
try {
    gateway.charge(card, amount);
} catch (IOException e) {
    throw new PaymentException("Payment provider unreachable", e);   // wrap, preserving the cause
}
```

Always pass the original exception as the **cause**; otherwise the root stack trace is lost.

### Key takeaways

- `throw` raises an exception; `throws` declares checked exceptions in the signature.
- Wrap low-level exceptions in domain exceptions with the cause attached.
- Include useful context in messages.

---

## 8.11 Custom Exceptions

```java
// Unchecked domain exception
public class InsufficientStockException extends RuntimeException {
    private final String sku;
    private final int requested;
    private final int available;

    public InsufficientStockException(String sku, int requested, int available) {
        super("Insufficient stock for %s: requested %d, available %d".formatted(sku, requested, available));
        this.sku = sku;
        this.requested = requested;
        this.available = available;
    }

    public String sku() { return sku; }
    public int requested() { return requested; }
    public int available() { return available; }
}

// Checked exception with cause
public class PaymentException extends Exception {
    public PaymentException(String message, Throwable cause) { super(message, cause); }
}
```

```mermaid
classDiagram
    RuntimeException <|-- ShopException
    ShopException <|-- InsufficientStockException
    ShopException <|-- OrderNotFoundException
    ShopException <|-- InvalidOrderStateException
```

| Guideline | Why |
| --- | --- |
| Extend `RuntimeException` unless callers must handle it | Less boilerplate; works with lambdas |
| Name ends with `Exception` | Convention |
| Provide message and cause constructors | Context and chaining |
| Add fields for structured data | Handlers can react (e.g. API error codes) |
| A small hierarchy (`ShopException`) | Catch all domain errors in one place |

### Key takeaways

- Custom exceptions express domain problems precisely.
- Prefer unchecked; include context fields, message and cause.
- A shallow hierarchy lets handlers catch domain errors uniformly.

---

## 8.12 Try-with-Resources

Resources implementing `AutoCloseable` declared in `try (...)` are closed automatically, in reverse order, even when exceptions occur.

```java
// Before Java 7: verbose and error-prone
BufferedReader reader = null;
try {
    reader = new BufferedReader(new FileReader("orders.csv"));
    // ...
} finally {
    if (reader != null) {
        try { reader.close(); } catch (IOException ignored) { }
    }
}

// Java 7+
try (BufferedReader reader = Files.newBufferedReader(Path.of("orders.csv"));
     BufferedWriter writer = Files.newBufferedWriter(Path.of("orders-clean.csv"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        writer.write(line.strip());
        writer.newLine();
    }
}   // writer closed first, then reader
```

### Suppressed exceptions

If the body throws and `close()` also throws, the body's exception is propagated and the close exception is attached as **suppressed** (`e.getSuppressed()`), so nothing is lost.

### Your own resources

```java
public class TimedOperation implements AutoCloseable {
    private final long start = System.nanoTime();
    private final String name;
    public TimedOperation(String name) { this.name = name; }
    @Override public void close() {
        System.out.printf("%s took %d ms%n", name, (System.nanoTime() - start) / 1_000_000);
    }
}

try (var t = new TimedOperation("import")) {
    importOrders();
}
```

Java 9 allows effectively final variables in the resource list: `try (reader) { ... }`.

### Key takeaways

- try-with-resources closes `AutoCloseable` resources automatically in reverse order.
- Close exceptions are added as suppressed, not lost.
- Implement `AutoCloseable` for your own cleanup needs.

---

## 8.13 Exception Propagation

An uncaught exception travels **up the call stack**, frame by frame, until a matching handler is found.

```java
void controller() {
    try {
        service();
    } catch (OrderNotFoundException e) {
        respond404(e.getMessage());        // handled here
    }
}
void service() { repository(); }           // no handler: propagates
void repository() { throw new OrderNotFoundException(42); }
```

```mermaid
sequenceDiagram
    participant C as controller()
    participant S as service()
    participant R as repository()
    C->>S: call
    S->>R: call
    R--xS: throws OrderNotFoundException
    Note over S: no catch → frame popped
    S--xC: propagates
    Note over C: catch matches → handled
```

| Type | Propagation rule |
| --- | --- |
| Unchecked | Propagates automatically |
| Checked | Each method in the chain must catch or declare it (`throws`) |

Handle exceptions at the level that has enough **context to decide** what to do (often the boundary: controller, message listener, batch job), not at every layer.

### Key takeaways

- Exceptions unwind the stack until caught; uncaught ones terminate the thread.
- Checked exceptions must be declared along the propagation path.
- Handle at the layer that can make a meaningful decision.

---

## 8.14 Best Practices for Exception Handling

| Do | Don't |
| --- | --- |
| Catch specific exceptions you can handle | `catch (Exception e)` everywhere |
| Preserve the cause when wrapping | `throw new MyException(e.getMessage())` (loses stack) |
| Fail fast: validate inputs early | Let invalid data travel deep before failing |
| Log once, at the handling boundary, with context | Log and rethrow at every layer (duplicate logs) |
| Use try-with-resources | Manual `close()` in `finally` |
| Use exceptions for exceptional cases | Exceptions for normal control flow (e.g. loop termination) |
| Write clear messages with identifiers | "Error occurred" |
| Restore the interrupt flag on `InterruptedException` | Swallow it |
| Translate exceptions at layer boundaries | Leak `SQLException` to the UI |

```java
// Anti-pattern: swallowing
try { process(order); } catch (Exception e) { }            // silent failure

// Anti-pattern: log and rethrow
catch (IOException e) { log.error("failed", e); throw e; }   // logged again upstream

// Correct InterruptedException handling
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();                       // keep the interrupt status
    throw new IllegalStateException("Interrupted while waiting", e);
}
```

### Key takeaways

- Catch narrowly, wrap with causes, log once at the boundary.
- Never swallow exceptions silently; never use exceptions for normal flow.
- Restore interrupts and translate exceptions at layer boundaries.

---

## Part 8 exercises

1. Parse a CSV of orders, skipping invalid lines (inner try) and aborting on I/O errors (outer try); report counts.
2. Create `ShopException` with three subclasses and handle them in one place in a simple command-line app.
3. Implement an `AutoCloseable` that throws in `close()`; demonstrate suppressed exceptions.
4. Find and fix five exception anti-patterns in a provided snippet (swallowing, lost cause, broad catch, log-and-rethrow, return in finally).

---

# Part 9: Collections Framework

**Learning objectives:** understand the collection hierarchy and its interfaces; use and compare every major implementation; iterate, sort and compare correctly; understand hashing, fail-fast iteration and immutability; choose the right collection with complexity in mind.

## 9.1 Introduction to the Collections Framework

The **Java Collections Framework** (JCF, `java.util`) is a unified architecture for storing and manipulating groups of objects.

| Part | Examples |
| --- | --- |
| Interfaces | `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map`, `SequencedCollection` |
| Implementations | `ArrayList`, `HashSet`, `HashMap`, `ArrayDeque`, `TreeMap`... |
| Algorithms | `Collections.sort`, `binarySearch`, `shuffle`, `reverse`, `frequency`, `max` |
| Utilities | `Arrays`, `Collections`, `List.of`, `Map.of` |

| Arrays | Collections |
| --- | --- |
| Fixed size | Grow and shrink |
| Primitives and objects | Objects only (primitives are boxed) |
| Few built-in operations | Rich APIs, streams, algorithms |
| Covariant, runtime-checked | Generic, compile-time checked |

```java
List<String> cart = new ArrayList<>();      // program to the interface type
cart.add("MUG-1");
cart.add("PEN-2");
cart.remove("PEN-2");
System.out.println(cart.contains("MUG-1")); // true
```

Declare variables by **interface** (`List`, `Set`, `Map`) and choose the implementation at creation: switching later is a one-line change.

### Key takeaways

- The JCF offers interfaces, implementations and algorithms for groups of objects.
- Collections grow dynamically and hold objects (with autoboxing for primitives).
- Program to interfaces, instantiate implementations.

---

## 9.2 Collection Hierarchy

```mermaid
classDiagram
    Iterable <|-- Collection
    Collection <|-- SequencedCollection
    Collection <|-- Set
    Collection <|-- Queue
    SequencedCollection <|-- List
    SequencedCollection <|-- Deque
    SequencedCollection <|-- SequencedSet
    Set <|-- SequencedSet
    SequencedSet <|-- SortedSet
    SortedSet <|-- NavigableSet
    Queue <|-- Deque
    List <|.. ArrayList
    List <|.. LinkedList
    List <|.. Vector
    Vector <|-- Stack
    Deque <|.. LinkedList
    Deque <|.. ArrayDeque
    Set <|.. HashSet
    HashSet <|-- LinkedHashSet
    SequencedSet <|.. LinkedHashSet
    NavigableSet <|.. TreeSet
    Queue <|.. PriorityQueue
```

```mermaid
classDiagram
    Map <|-- SequencedMap
    SequencedMap <|-- SortedMap
    SortedMap <|-- NavigableMap
    Map <|.. HashMap
    HashMap <|-- LinkedHashMap
    SequencedMap <|.. LinkedHashMap
    NavigableMap <|.. TreeMap
    Map <|.. Hashtable
    Map <|.. ConcurrentHashMap
```

| Interface | Characteristics |
| --- | --- |
| `Collection` | Basic operations: add, remove, contains, size, iterator, stream |
| `List` | Ordered, indexed, duplicates allowed |
| `Set` | No duplicates |
| `Queue` / `Deque` | Processing order (FIFO, priority, both ends) |
| `Map` | Key-value pairs, unique keys (not a `Collection`) |
| `SequencedCollection` / `SequencedMap` (Java 21) | Defined encounter order: `getFirst`, `getLast`, `addFirst`, `addLast`, `reversed()` |

```java
List<String> skus = new ArrayList<>(List.of("A", "B", "C"));
skus.getFirst();          // "A" (Java 21; before: skus.get(0))
skus.getLast();           // "C"
skus.reversed();          // view: [C, B, A]
```

### Key takeaways

- `Collection` branches into `List`, `Set`, `Queue`; `Map` is a separate hierarchy.
- Sequenced interfaces (Java 21) unify first/last/reversed operations.
- Each implementation adds specific ordering and performance characteristics.

---

## 9.3 List Interface and ArrayList

`List`: ordered, index-based, allows duplicates and nulls (most implementations).

`ArrayList`: backed by a **resizable array**.

```java
List<String> cart = new ArrayList<>();
cart.add("MUG-1");                    // append: amortized O(1)
cart.add(0, "PEN-2");                 // insert at index: O(n) shift
cart.set(1, "CUP-3");                 // replace: O(1)
String first = cart.get(0);           // random access: O(1)
cart.remove("PEN-2");                 // by value: O(n)
cart.indexOf("CUP-3");                // O(n)
cart.sort(Comparator.naturalOrder());
List<String> sub = cart.subList(0, 1);   // view of a range
cart.removeIf(s -> s.startsWith("X"));
cart.replaceAll(String::toUpperCase);
```

```mermaid
flowchart LR
    subgraph AL["ArrayList (size 4, capacity 6)"]
        A0["[0] MUG"] --- A1["[1] PEN"] --- A2["[2] CUP"] --- A3["[3] BAG"] --- A4["[4] -"] --- A5["[5] -"]
    end
    G["add when full → new array ×1.5, copy"] -.-> AL
```

| Aspect | Detail |
| --- | --- |
| Growth | When full, allocates ~1.5× larger array and copies (amortized O(1) appends) |
| Default capacity | 10 on first add; pass an initial capacity if size is known |
| Strengths | Fast indexed access, cache-friendly iteration, compact |
| Weaknesses | Inserting/removing in the middle shifts elements |
| Thread safety | Not synchronized |

`ArrayList` is the default list choice in almost all code.

### Key takeaways

- `List` is ordered and indexed; `ArrayList` uses a growable array.
- O(1) get/set and amortized append; O(n) middle inserts and removals.
- Default to `ArrayList`; presize it when the size is known.

---

## 9.4 LinkedList

`LinkedList` is a **doubly linked list** implementing both `List` and `Deque`.

```mermaid
flowchart LR
    H[head] --> N1["MUG"]
    N1 <--> N2["PEN"]
    N2 <--> N3["CUP"]
    N3 --> T[tail]
```

```java
LinkedList<String> recent = new LinkedList<>();
recent.addFirst("MUG");          // O(1)
recent.addLast("PEN");           // O(1)
recent.removeFirst();            // O(1)
recent.get(500);                 // O(n): walks the nodes
```

| Operation | ArrayList | LinkedList |
| --- | --- | --- |
| `get(i)` | O(1) | O(n) |
| Add/remove at ends | Amortized O(1) at end; O(n) at start | O(1) |
| Insert/remove in the middle (given iterator position) | O(n) | O(1) after reaching the position (reaching it is O(n)) |
| Memory per element | Reference in array | Node object with two extra references (~3-4× more) |
| CPU cache friendliness | High | Low |

In practice `ArrayList` usually wins even for many insertions, and `ArrayDeque` beats `LinkedList` as a queue/stack. `LinkedList` is rarely the best choice.

### Key takeaways

- `LinkedList` is a doubly linked list implementing `List` and `Deque`.
- O(1) at the ends, O(n) indexed access, high memory overhead.
- Prefer `ArrayList` for lists and `ArrayDeque` for queues/stacks.

---

## 9.5 Vector and Stack

`Vector` is a legacy (Java 1.0) synchronized growable array; `Stack` extends `Vector` with LIFO methods.

```java
Vector<String> v = new Vector<>();       // every method synchronized
v.add("MUG");

Stack<String> undo = new Stack<>();
undo.push("add MUG");
undo.push("add PEN");
undo.peek();                             // "add PEN"
undo.pop();                              // "add PEN"
```

| Legacy class | Problem | Modern replacement |
| --- | --- | --- |
| `Vector` | Synchronizes every call (slow, and compound operations still aren't atomic) | `ArrayList`; `Collections.synchronizedList` or `CopyOnWriteArrayList` when sharing |
| `Stack` | Extends `Vector` (inherits index-based methods that break LIFO) | `Deque<String> stack = new ArrayDeque<>(); stack.push(x); stack.pop();` |

```java
Deque<String> undo2 = new ArrayDeque<>();
undo2.push("add MUG");
undo2.push("add PEN");
undo2.pop();                             // "add PEN"
```

### Key takeaways

- `Vector` and `Stack` are legacy, synchronized classes.
- Use `ArrayList` instead of `Vector`, `ArrayDeque` instead of `Stack`.
- Synchronizing each method doesn't make compound operations thread-safe.

---

## 9.6 Set Interface and HashSet

`Set`: no duplicate elements (as defined by `equals`).

`HashSet`: backed by a `HashMap` (elements are keys); **no ordering guarantee**.

```java
Set<String> tags = new HashSet<>();
tags.add("sale");
tags.add("new");
boolean added = tags.add("sale");     // false: already present
tags.contains("new");                 // O(1) average
tags.remove("sale");

Set<String> a = new HashSet<>(Set.of("mug", "pen", "cup"));
Set<String> b = Set.of("pen", "bag");
Set<String> union = new HashSet<>(a); union.addAll(b);           // [mug, pen, cup, bag]
Set<String> intersection = new HashSet<>(a); intersection.retainAll(b);   // [pen]
Set<String> difference = new HashSet<>(a); difference.removeAll(b);       // [mug, cup]

List<String> withDuplicates = List.of("mug", "pen", "mug");
Set<String> unique = new HashSet<>(withDuplicates);              // deduplicate
```

Elements must implement `equals` and `hashCode` consistently (section 9.19). Don't mutate an element's hash-relevant fields while it's in the set.

### Key takeaways

- Sets reject duplicates based on `equals`/`hashCode`.
- `HashSet` gives O(1) average add/contains/remove with no order.
- Set algebra: `addAll` (union), `retainAll` (intersection), `removeAll` (difference).

---

## 9.7 LinkedHashSet

`LinkedHashSet` = `HashSet` + a linked list through entries: **insertion order is preserved**.

```java
Set<String> viewed = new LinkedHashSet<>();
viewed.add("MUG"); viewed.add("PEN"); viewed.add("MUG"); viewed.add("CUP");
System.out.println(viewed);                 // [MUG, PEN, CUP] in insertion order

// Remove duplicates while keeping order
List<String> skus = List.of("B", "A", "B", "C", "A");
List<String> dedup = new ArrayList<>(new LinkedHashSet<>(skus));   // [B, A, C]

// Sequenced (Java 21)
((LinkedHashSet<String>) viewed).getFirst();   // "MUG"
```

Performance is close to `HashSet`, with slightly more memory. Use it when predictable iteration order matters (output, tests, "recently viewed" lists).

### Key takeaways

- `LinkedHashSet` keeps insertion order with HashSet-like performance.
- Perfect for order-preserving deduplication.
- It implements `SequencedSet` (first/last/reversed).

---

## 9.8 TreeSet

`TreeSet` keeps elements **sorted** (natural order or a `Comparator`), backed by a red-black tree (`TreeMap`).

```java
TreeSet<Integer> prices = new TreeSet<>(List.of(30, 10, 50, 20, 40));
System.out.println(prices);              // [10, 20, 30, 40, 50]
prices.first();                          // 10
prices.last();                           // 50
prices.floor(35);                        // 30: greatest ≤ 35
prices.ceiling(35);                      // 40: smallest ≥ 35
prices.headSet(30);                      // [10, 20]
prices.tailSet(30, true);                // [30, 40, 50]
prices.subSet(15, 45);                   // [20, 30, 40]
prices.descendingSet();                  // [50, 40, 30, 20, 10]
prices.pollFirst();                      // removes and returns 10

TreeSet<String> names = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
names.addAll(List.of("bob", "Alice", "carol"));   // [Alice, bob, carol]
```

| Aspect | Detail |
| --- | --- |
| Operations | O(log n) add, remove, contains |
| Ordering | Natural (`Comparable`) or comparator |
| Equality | Determined by `compareTo`/`compare` returning 0, not `equals` |
| Nulls | Not allowed with natural ordering |

If a comparator treats two different objects as equal (returns 0), the set keeps only one: make comparators consistent with `equals` or include a tie-breaker.

### Key takeaways

- `TreeSet` stores elements sorted with O(log n) operations.
- Navigation methods (`floor`, `ceiling`, `headSet`, `tailSet`) answer range queries.
- Uniqueness follows the comparator, so make it consistent with equals.

---

## 9.9 Queue Interface and PriorityQueue

`Queue`: elements processed in a specific order, typically FIFO.

| Operation | Throws on failure | Returns special value |
| --- | --- | --- |
| Insert | `add(e)` | `offer(e)` → false |
| Remove head | `remove()` | `poll()` → null |
| Examine head | `element()` | `peek()` → null |

`PriorityQueue`: a **binary heap**; the head is always the smallest element (by natural order or comparator), not the oldest.

```java
record Ticket(String id, int priority, Instant created) { }

PriorityQueue<Ticket> support = new PriorityQueue<>(
        Comparator.comparingInt(Ticket::priority).thenComparing(Ticket::created));
support.offer(new Ticket("T1", 3, Instant.now()));
support.offer(new Ticket("T2", 1, Instant.now()));
support.offer(new Ticket("T3", 2, Instant.now()));
support.poll().id();     // T2 (priority 1)
support.poll().id();     // T3
```

```mermaid
flowchart TB
    R["1 (root = head)"] --> L["3"]
    R --> RR["2"]
    L --> LL["5"]
    L --> LR["4"]
```

| Operation | Complexity |
| --- | --- |
| `offer`, `poll` | O(log n) |
| `peek` | O(1) |
| `contains`, `remove(Object)` | O(n) |

Iterating a `PriorityQueue` (or printing it) does **not** yield sorted order; only repeated `poll()` does. Useful for task scheduling, top-k problems and Dijkstra's algorithm.

### Key takeaways

- `Queue` offers throwing (`add/remove/element`) and non-throwing (`offer/poll/peek`) methods.
- `PriorityQueue` is a heap: the head is the minimum by its ordering.
- Iteration order isn't sorted; poll repeatedly for sorted retrieval.

---

## 9.10 ArrayDeque

`ArrayDeque` is a **resizable circular array** implementing `Deque`: efficient insertion and removal at both ends.

```java
Deque<String> deque = new ArrayDeque<>();

// As a queue (FIFO)
deque.offerLast("order-1");
deque.offerLast("order-2");
deque.pollFirst();                 // order-1

// As a stack (LIFO)
deque.push("page-A");              // addFirst
deque.push("page-B");
deque.pop();                       // page-B (removeFirst)
deque.peek();                      // page-A
```

```mermaid
flowchart LR
    subgraph circ["circular buffer"]
        S0["[0] C"] --- S1["[1] D"] --- S2["[2] -"] --- S3["[3] -"] --- S4["[4] A"] --- S5["[5] B"]
    end
    HEAD["head → index 4"] -.-> S4
    TAIL["tail → index 2"] -.-> S2
```

| | ArrayDeque | LinkedList | Stack |
| --- | --- | --- | --- |
| Ends operations | O(1) amortized | O(1) | O(1) at top |
| Memory | Compact | Node per element | Array |
| Null elements | Not allowed | Allowed | Allowed |
| Synchronized | No | No | Yes |

`ArrayDeque` is the recommended stack and queue implementation for single-threaded use.

### Key takeaways

- `ArrayDeque` is a circular-array deque with O(1) operations at both ends.
- Use it for stacks (`push/pop`) and queues (`offer/poll`).
- It's faster and leaner than `Stack` and `LinkedList`; nulls aren't allowed.

---

## 9.11 Map Interface and HashMap

`Map<K, V>`: key-value pairs with unique keys.

```java
Map<String, Integer> stock = new HashMap<>();
stock.put("MUG-1", 10);
stock.put("PEN-2", 0);
stock.put("MUG-1", 12);                         // replaces: keys are unique
stock.get("MUG-1");                             // 12
stock.getOrDefault("CUP-3", 0);                 // 0
stock.containsKey("PEN-2");                     // true
stock.remove("PEN-2");
stock.putIfAbsent("CUP-3", 5);
stock.merge("MUG-1", 3, Integer::sum);          // 15
stock.computeIfAbsent("BAG-4", k -> loadStock(k));
stock.compute("MUG-1", (k, v) -> v == null ? 1 : v - 1);

for (Map.Entry<String, Integer> e : stock.entrySet()) {
    System.out.println(e.getKey() + " → " + e.getValue());
}
stock.forEach((sku, qty) -> System.out.println(sku + "=" + qty));

// Counting words
Map<String, Integer> counts = new HashMap<>();
for (String w : words) counts.merge(w, 1, Integer::sum);
```

### How HashMap works

```mermaid
flowchart TB
    K["put('MUG-1', 12)"] --> H["hash = spread(key.hashCode())"]
    H --> IDX["bucket index = hash & (capacity - 1)"]
    IDX --> B3
    subgraph table["table (capacity 16)"]
        B0["[0] empty"]
        B3["[3] MUG-1=12 → CUP-3=5 (collision chain)"]
        B7["[7] PEN-2=0"]
        B9["[9] tree bin (≥ 8 entries: red-black tree)"]
    end
```

| Concept | Detail |
| --- | --- |
| Buckets | Array of bins; index from the key's hash |
| Collisions | Linked list per bin; converted to a balanced tree when a bin exceeds 8 entries (and capacity ≥ 64): worst case O(log n) |
| Load factor | 0.75 by default: resize (double) when size > capacity × 0.75 |
| Resize | Rehashes all entries: O(n), amortized away |
| Null | One null key and null values allowed |
| Order | None (may change after resize) |
| Thread safety | None: use `ConcurrentHashMap` for concurrent access |

Average `get`/`put`/`remove`: **O(1)**, assuming good `hashCode` distribution. Never mutate fields of a key used in `hashCode` while it's in the map.

### Key takeaways

- `HashMap` maps unique keys to values with O(1) average operations.
- It hashes keys into buckets, chains collisions and treeifies large bins.
- Use `merge`, `compute*`, `getOrDefault`, `putIfAbsent` for concise updates.

---

## 9.12 LinkedHashMap

`LinkedHashMap` = `HashMap` + doubly linked list of entries: predictable iteration in **insertion order** (or **access order**).

```java
Map<String, Integer> cart = new LinkedHashMap<>();
cart.put("MUG", 1); cart.put("PEN", 2); cart.put("CUP", 1);
System.out.println(cart);                     // {MUG=1, PEN=2, CUP=1}

// LRU cache with access order
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxEntries;
    LruCache(int maxEntries) {
        super(16, 0.75f, true);               // accessOrder = true
        this.maxEntries = maxEntries;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > maxEntries;           // evict least recently used
    }
}

LruCache<String, Product> cache = new LruCache<>(2);
cache.put("A", a); cache.put("B", b);
cache.get("A");                               // A becomes most recent
cache.put("C", c);                            // evicts B
```

Java 21 adds `SequencedMap` methods: `firstEntry()`, `lastEntry()`, `pollFirstEntry()`, `putFirst()`, `reversed()`.

### Key takeaways

- `LinkedHashMap` preserves insertion (or access) order.
- Access order + `removeEldestEntry` gives a simple LRU cache.
- It implements `SequencedMap`.

---

## 9.13 TreeMap

`TreeMap` keeps keys **sorted** in a red-black tree; it implements `NavigableMap`.

```java
TreeMap<LocalDate, BigDecimal> dailyRevenue = new TreeMap<>();
dailyRevenue.put(LocalDate.of(2026, 12, 3), new BigDecimal("1200"));
dailyRevenue.put(LocalDate.of(2026, 12, 1), new BigDecimal("900"));
dailyRevenue.put(LocalDate.of(2026, 12, 2), new BigDecimal("1500"));

dailyRevenue.firstKey();                                     // 2026-12-01
dailyRevenue.lastEntry();                                    // 2026-12-03=1200
dailyRevenue.headMap(LocalDate.of(2026, 12, 3));             // Dec 1 and 2
dailyRevenue.floorKey(LocalDate.of(2026, 12, 10));           // 2026-12-03
dailyRevenue.descendingMap();

// Price tiers: find the tier for an order total
TreeMap<BigDecimal, String> tiers = new TreeMap<>(Map.of(
        BigDecimal.ZERO, "standard", new BigDecimal("100"), "silver", new BigDecimal("500"), "gold"));
tiers.floorEntry(new BigDecimal("250")).getValue();          // "silver"
```

| Aspect | HashMap | TreeMap |
| --- | --- | --- |
| Order | None | Sorted keys |
| get/put/remove | O(1) average | O(log n) |
| Range queries | No | Yes (`subMap`, `headMap`, `floorKey`...) |
| Null keys | One allowed | Not with natural ordering |

### Key takeaways

- `TreeMap` keeps keys sorted with O(log n) operations.
- Navigation and range methods solve "nearest", "range" and "tier" lookups.
- Use `HashMap` unless you need ordering or range queries.

---

## 9.14 Hashtable

`Hashtable` is the legacy (Java 1.0) synchronized hash map.

| | Hashtable | HashMap | ConcurrentHashMap |
| --- | --- | --- | --- |
| Synchronized | Every method (one lock) | No | Fine-grained, mostly lock-free reads |
| Null keys/values | Not allowed | Allowed | Not allowed |
| Iteration | Enumeration + fail-fast iterators | Fail-fast | Weakly consistent |
| Use today | Legacy APIs only | Single-threaded | Concurrent |

```java
Hashtable<String, Integer> legacy = new Hashtable<>();
legacy.put("MUG", 1);
// legacy.put(null, 1);    // NullPointerException
```

`Properties` (section 13.13) extends `Hashtable`, which is why you still see it.

### Key takeaways

- `Hashtable` is a legacy, fully synchronized map without nulls.
- Use `HashMap` for single-threaded code and `ConcurrentHashMap` for concurrency.
- `Properties` is its most common surviving subclass.

---

## 9.15 ConcurrentHashMap

`ConcurrentHashMap` is a thread-safe, high-performance map for concurrent access.

```java
ConcurrentHashMap<String, LongAdder> views = new ConcurrentHashMap<>();

// Many threads calling this concurrently:
void recordView(String sku) {
    views.computeIfAbsent(sku, k -> new LongAdder()).increment();   // atomic per key
}

ConcurrentHashMap<String, Integer> stock = new ConcurrentHashMap<>(Map.of("MUG", 10));
stock.merge("MUG", -1, Integer::sum);                                 // atomic update
stock.compute("MUG", (k, v) -> v != null && v > 0 ? v - 1 : v);
long total = stock.reduceValuesToLong(1, Integer::longValue, 0, Long::sum);   // parallel bulk op
```

| Design | Detail |
| --- | --- |
| Reads | Mostly lock-free (volatile reads) |
| Writes | CAS for empty bins; synchronize on the bin's first node otherwise |
| Atomic compound operations | `putIfAbsent`, `compute*`, `merge`, `replace(k, old, new)` |
| Iteration | Weakly consistent: no `ConcurrentModificationException` |
| Nulls | Not allowed (null would be ambiguous with "absent") |
| `size()` | An estimate under concurrent updates |

```java
// Wrong: check-then-act race even with a concurrent map
if (!map.containsKey(k)) map.put(k, v);
// Right
map.putIfAbsent(k, v);
```

### Key takeaways

- `ConcurrentHashMap` scales concurrent reads and writes without one global lock.
- Use its atomic compound methods, never check-then-act sequences.
- Iteration is weakly consistent; nulls are not permitted.

---

## 9.16 Iterator and ListIterator

`Iterator` traverses any collection and can **safely remove** the last returned element.

```java
List<String> cart = new ArrayList<>(List.of("MUG", "EXPIRED-1", "PEN", "EXPIRED-2"));
Iterator<String> it = cart.iterator();
while (it.hasNext()) {
    String sku = it.next();
    if (sku.startsWith("EXPIRED")) it.remove();     // safe removal during iteration
}
// modern equivalent: cart.removeIf(s -> s.startsWith("EXPIRED"));
```

`ListIterator` adds bidirectional movement, indexes, `set` and `add`:

```java
ListIterator<String> li = cart.listIterator();
while (li.hasNext()) {
    int idx = li.nextIndex();
    String sku = li.next();
    li.set(sku.toLowerCase());                      // replace current element
    if (sku.equals("MUG")) li.add("MUG-LID");       // insert after current
}
while (li.hasPrevious()) System.out.println(li.previous());   // backwards
```

| | Iterator | ListIterator |
| --- | --- | --- |
| Collections | All | Lists |
| Direction | Forward | Both |
| Modify | `remove` | `remove`, `set`, `add` |
| Index info | No | `nextIndex`, `previousIndex` |

The enhanced `for` loop uses an iterator internally but hides `remove`, so modifying the list inside it throws `ConcurrentModificationException`.

### Key takeaways

- `Iterator` gives uniform traversal and safe removal.
- `ListIterator` adds backward traversal, replacement and insertion.
- Use `removeIf` for simple conditional removals.

---

## 9.17 Comparable and Comparator

| | `Comparable<T>` | `Comparator<T>` |
| --- | --- | --- |
| Package | `java.lang` | `java.util` |
| Method | `compareTo(T other)` | `compare(T a, T b)` |
| Defines | The **natural order**, inside the class | **External** orders, any number |
| Used by | `Collections.sort(list)`, `TreeSet`, `TreeMap` by default | `list.sort(cmp)`, `new TreeSet<>(cmp)` |

Return negative if the first is "less", zero if equal, positive if greater.

```java
public record Product(String sku, String name, BigDecimal price, double rating)
        implements Comparable<Product> {
    @Override
    public int compareTo(Product other) {          // natural order: by SKU
        return sku.compareTo(other.sku);
    }
}

Comparator<Product> byPrice = Comparator.comparing(Product::price);
Comparator<Product> byRatingDesc = Comparator.comparingDouble(Product::rating).reversed();
Comparator<Product> catalogOrder = byRatingDesc
        .thenComparing(Product::price)
        .thenComparing(Product::name, String.CASE_INSENSITIVE_ORDER);
Comparator<Product> nullSafe = Comparator.nullsLast(byPrice);
```

**Never subtract** to compare (`return a.qty - b.qty;`): it overflows for large values. Use `Integer.compare(a, b)` or `Comparator.comparingInt`.

### Key takeaways

- `Comparable` defines one natural order inside the class; `Comparator` defines external orders.
- Compose comparators with `comparing`, `thenComparing`, `reversed`, `nullsFirst/Last`.
- Use `Integer.compare` instead of subtraction.

---

## 9.18 Sorting Collections

```java
List<Product> products = new ArrayList<>(catalog);

Collections.sort(products);                                     // natural order (Comparable)
products.sort(Comparator.comparing(Product::price));           // by price
products.sort(Comparator.comparing(Product::price).reversed()); // descending
products.sort(null);                                           // natural order

List<Product> top3 = products.stream()                         // new sorted list, original unchanged
        .sorted(Comparator.comparingDouble(Product::rating).reversed())
        .limit(3)
        .toList();

Collections.reverse(products);
Collections.shuffle(products);
Product cheapest = Collections.min(products, Comparator.comparing(Product::price));
```

| Algorithm | Properties |
| --- | --- |
| `List.sort` / `Collections.sort` | TimSort: stable, O(n log n), very fast on partially sorted data |
| `Arrays.sort(int[])` | Dual-pivot quicksort (not stable, irrelevant for primitives) |
| Stream `sorted` | Stable; produces a new stream |

**Stable** means equal elements keep their relative order, which lets you sort by secondary key first, then primary key.

### Key takeaways

- `list.sort(comparator)` sorts in place; `stream().sorted()` produces a new order.
- Object sorting is stable TimSort, O(n log n).
- `Collections` offers `reverse`, `shuffle`, `min`, `max`, `frequency`.

---

## 9.19 Hashing and Equality (equals() and hashCode())

Hash-based collections (`HashMap`, `HashSet`, `ConcurrentHashMap`) locate elements by `hashCode()` then confirm with `equals()`.

```mermaid
flowchart LR
    L["set.contains(x)"] --> H["x.hashCode() → bucket"]
    H --> E{"any element e in bucket<br/>with e.equals(x)?"}
    E -->|yes| T[true]
    E -->|no| F[false]
```

### What goes wrong

```java
class Customer {                                    // equals overridden, hashCode NOT overridden
    private final String email;
    Customer(String email) { this.email = email; }
    @Override public boolean equals(Object o) {
        return o instanceof Customer c && c.email.equals(email);
    }
}

Set<Customer> set = new HashSet<>();
set.add(new Customer("a@x.com"));
set.contains(new Customer("a@x.com"));              // false! different identity hash codes → different buckets
```

```java
// Mutable key problem
Set<List<String>> set2 = new HashSet<>();
List<String> key = new ArrayList<>(List.of("MUG"));
set2.add(key);
key.add("PEN");                                     // hashCode changes while in the set
set2.contains(key);                                 // false: looks in the wrong bucket
```

| Rule | Consequence of breaking it |
| --- | --- |
| Equal objects → equal hash codes | Duplicates in sets, lookups fail |
| Use the same fields in both methods | Inconsistent behavior |
| Keys must not change hash-relevant state | Entries become unreachable (memory leak) |
| Good distribution of hash codes | Many collisions → slower operations |

Use records or IDE-generated implementations (`Objects.hash`, `Objects.equals`) to get it right.

### Key takeaways

- Hash collections use `hashCode` to find a bucket and `equals` to match.
- Always override both together, consistently.
- Use immutable keys; records are ideal.

---

## 9.20 Fail-Fast vs. Fail-Safe Iteration

| | Fail-fast | Fail-safe / weakly consistent |
| --- | --- | --- |
| Collections | `ArrayList`, `HashMap`, `HashSet`, most `java.util` classes | `ConcurrentHashMap`, `CopyOnWriteArrayList`, `ConcurrentLinkedQueue` |
| Structural modification during iteration (not via iterator) | Throws `ConcurrentModificationException` (best effort) | Allowed |
| Mechanism | `modCount` checked on each `next()` | Snapshot (copy-on-write) or concurrent-aware traversal |
| Sees concurrent changes? | N/A (throws) | Maybe (weakly consistent) or never (snapshot) |

```java
List<String> list = new ArrayList<>(List.of("A", "B", "C"));
for (String s : list) {
    if (s.equals("B")) list.remove(s);      // ConcurrentModificationException (well, usually)
}

List<String> cow = new CopyOnWriteArrayList<>(List.of("A", "B", "C"));
for (String s : cow) {
    if (s.equals("B")) cow.remove(s);       // fine: iterating over a snapshot
}
```

Fail-fast behavior is a bug detector, not a concurrency mechanism; it isn't guaranteed. To modify during iteration, use `Iterator.remove`, `removeIf`, or collect changes and apply them after.

### Key takeaways

- Fail-fast iterators throw `ConcurrentModificationException` on unexpected modification.
- Concurrent collections iterate weakly consistently or over snapshots.
- Modify through the iterator or with `removeIf`.

---

## 9.21 Immutable Collections

| Factory | Mutable? | Nulls | Notes |
| --- | --- | --- | --- |
| `List.of`, `Set.of`, `Map.of`, `Map.ofEntries` (Java 9) | **Immutable** | Not allowed | `Set.of`/`Map.of` reject duplicates; iteration order unspecified |
| `List.copyOf`, `Set.copyOf`, `Map.copyOf` (Java 10) | Immutable copy | Not allowed | Returns the argument if already immutable |
| `stream.toList()` (Java 16) | Unmodifiable | Allowed | |
| `Collections.unmodifiableList(list)` | Unmodifiable **view** | As underlying | Changes to the underlying list show through |
| `Arrays.asList` | Fixed-size, settable | Allowed | Backed by the array |

```java
List<String> skus = List.of("MUG", "PEN");
// skus.add("CUP");                         // UnsupportedOperationException

List<String> internal = new ArrayList<>(List.of("A"));
List<String> view = Collections.unmodifiableList(internal);
internal.add("B");
System.out.println(view);                    // [A, B]: views are not snapshots

List<String> snapshot = List.copyOf(internal);   // true immutable copy
```

Immutable collections are thread-safe, can be shared freely and make APIs safer. Note that **elements** may still be mutable objects.

### Key takeaways

- `List.of`/`Set.of`/`Map.of` and `copyOf` create immutable collections without nulls.
- Unmodifiable views reflect changes to the backing collection.
- Prefer immutable collections in APIs and for shared data.

---

## 9.22 Choosing the Right Collection

```mermaid
flowchart TD
    START{Key-value pairs?} -->|yes| MAPQ{Ordering needed?}
    MAPQ -->|no| CONC1{Concurrent?}
    CONC1 -->|no| HM[HashMap]
    CONC1 -->|yes| CHM[ConcurrentHashMap]
    MAPQ -->|insertion/access order| LHM[LinkedHashMap]
    MAPQ -->|sorted / ranges| TM[TreeMap]
    START -->|no| DUP{Duplicates allowed?}
    DUP -->|no| SETQ{Ordering?}
    SETQ -->|none| HS[HashSet]
    SETQ -->|insertion| LHS[LinkedHashSet]
    SETQ -->|sorted| TS[TreeSet]
    DUP -->|yes| PROC{Processing order?}
    PROC -->|"FIFO / LIFO / both ends"| AD[ArrayDeque]
    PROC -->|by priority| PQ[PriorityQueue]
    PROC -->|"index / general list"| AL[ArrayList]
```

| Need | Choice |
| --- | --- |
| General list | `ArrayList` |
| Stack or queue | `ArrayDeque` |
| Priority processing | `PriorityQueue` |
| Unique items, fast lookup | `HashSet` |
| Unique, ordered by insertion | `LinkedHashSet` |
| Unique, sorted | `TreeSet` |
| Lookup by key | `HashMap` |
| Key order preserved / LRU | `LinkedHashMap` |
| Sorted keys, ranges | `TreeMap` |
| Concurrent map | `ConcurrentHashMap` |
| Read-mostly concurrent list | `CopyOnWriteArrayList` |
| Producer-consumer | `BlockingQueue` (section 12.19) |
| Enum keys/elements | `EnumMap`, `EnumSet` (fast, compact) |
| Fixed data | `List.of`, `Set.of`, `Map.of` |

### Key takeaways

- Decide by: key-value vs elements, duplicates, ordering, and concurrency.
- Defaults: `ArrayList`, `HashSet`, `HashMap`, `ArrayDeque`.
- Specialized: `TreeMap`/`TreeSet` for sorting, `EnumMap`/`EnumSet` for enums, concurrent variants for threads.

---

## 9.23 Time Complexity of Common Collection Operations

| Collection | add | remove | get / contains | Iteration | Notes |
| --- | --- | --- | --- | --- | --- |
| `ArrayList` | O(1)* end, O(n) middle | O(n) | get O(1), contains O(n) | O(n) | *amortized |
| `LinkedList` | O(1) ends | O(1) ends, O(n) by value | get O(n), contains O(n) | O(n) | |
| `ArrayDeque` | O(1)* ends | O(1) ends | contains O(n) | O(n) | |
| `HashSet` | O(1) | O(1) | O(1) | O(capacity + n) | average; worst O(log n) with tree bins |
| `LinkedHashSet` | O(1) | O(1) | O(1) | O(n) | |
| `TreeSet` | O(log n) | O(log n) | O(log n) | O(n) | sorted |
| `PriorityQueue` | O(log n) | poll O(log n), remove(Object) O(n) | peek O(1), contains O(n) | O(n) | |
| `HashMap` | O(1) | O(1) | O(1) | O(capacity + n) | average |
| `LinkedHashMap` | O(1) | O(1) | O(1) | O(n) | |
| `TreeMap` | O(log n) | O(log n) | O(log n) | O(n) | sorted keys |
| `ConcurrentHashMap` | O(1) | O(1) | O(1) | O(n) | average, concurrent |
| `CopyOnWriteArrayList` | O(n) | O(n) | get O(1) | O(n) | copies on each write |

### Practical meaning

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) |
| --- | --- | --- | --- | --- | --- |
| 1,000 | 1 | 10 | 1,000 | 10,000 | 1,000,000 |
| 1,000,000 | 1 | 20 | 1,000,000 | 20,000,000 | 10¹² (too slow) |

`list.contains(x)` inside a loop over another list is O(n²); converting one list to a `HashSet` first makes it O(n).

### Key takeaways

- Hash structures are O(1) average; trees O(log n); list searches O(n).
- Watch hidden O(n) operations (`contains`, `remove(Object)`) inside loops.
- Big-O guides choice; measure for real performance (memory and cache effects matter).

---

## Part 9 exercises

1. Count word frequencies in a text with `HashMap.merge`, then print the top 10 with a `PriorityQueue`.
2. Implement an LRU cache of products with `LinkedHashMap` and test eviction.
3. Find customers who bought both product A and B using set intersection.
4. Break `hashCode` on a class and show a `HashSet` containing "duplicates"; fix it with a record.
5. Benchmark `ArrayList` vs `LinkedList` for 100,000 middle insertions (using JMH if possible) and explain the result.

---

# Part 10: Generics

**Learning objectives:** write and use generic classes, interfaces and methods; constrain type parameters with bounds; use wildcards correctly with the PECS principle; understand generic inheritance and type erasure.

## 10.1 Introduction to Generics

**Generics** (Java 5) let classes, interfaces and methods operate on types specified as **parameters**, giving compile-time type safety without casts.

```java
// Before generics
List items = new ArrayList();
items.add("MUG");
items.add(42);                         // compiles: anything goes
String s = (String) items.get(1);      // ClassCastException at runtime

// With generics
List<String> skus = new ArrayList<>();
skus.add("MUG");
// skus.add(42);                       // compile error
String first = skus.get(0);            // no cast
```

| Benefit | Detail |
| --- | --- |
| Type safety | Errors at compile time instead of runtime |
| No casts | Cleaner code |
| Reusable algorithms | One `sort`, `max`, `Box<T>` for all types |
| Self-documenting APIs | `Map<String, List<Order>>` says what it holds |

The `<>` "diamond" (Java 7) lets the compiler infer the type arguments on the right side.

### Key takeaways

- Generics parameterize types for compile-time safety.
- They remove casts and make APIs expressive.
- Use the diamond operator to avoid repeating type arguments.

---

## 10.2 Generic Classes

```java
public class Box<T> {                         // T: type parameter
    private T value;

    public Box(T value) { this.value = value; }
    public T get() { return value; }
    public void set(T value) { this.value = value; }
    public boolean isEmpty() { return value == null; }
}

Box<String> name = new Box<>("Mug");          // T = String
Box<Integer> qty = new Box<>(3);              // T = Integer
String n = name.get();
```

Multiple type parameters:

```java
public class Pair<K, V> {
    private final K key;
    private final V value;
    public Pair(K key, V value) { this.key = key; this.value = value; }
    public K key() { return key; }
    public V value() { return value; }
}

// As a record (Java 16)
public record Result<T>(T value, String error) {
    public static <T> Result<T> ok(T value) { return new Result<>(value, null); }
    public static <T> Result<T> fail(String error) { return new Result<>(null, error); }
    public boolean isOk() { return error == null; }
}
```

| Convention | Meaning |
| --- | --- |
| `T` | Type |
| `E` | Element (collections) |
| `K`, `V` | Key, value |
| `R` | Return/result |
| `S`, `U` | Additional types |

Type arguments must be reference types: `Box<int>` isn't allowed; use `Box<Integer>`.

### Key takeaways

- A generic class declares type parameters (`<T>`) used in fields and methods.
- Callers supply type arguments; the compiler enforces them.
- Primitives must be boxed as type arguments.

---

## 10.3 Generic Methods

A generic method declares its own type parameters, before the return type.

```java
public final class CollectionUtils {

    public static <T> T firstOrDefault(List<T> list, T defaultValue) {
        return list.isEmpty() ? defaultValue : list.get(0);
    }

    public static <K, V> Map<V, K> invert(Map<K, V> map) {
        Map<V, K> result = new HashMap<>();
        map.forEach((k, v) -> result.put(v, k));
        return result;
    }

    public static <T> void swap(T[] array, int i, int j) {
        T tmp = array[i]; array[i] = array[j]; array[j] = tmp;
    }
}

String s = CollectionUtils.firstOrDefault(List.of("a", "b"), "none");   // T inferred as String
Integer n = CollectionUtils.<Integer>firstOrDefault(List.of(), 0);      // explicit type argument
```

Generic methods work in non-generic classes and are inferred from arguments and the target type. Static methods can't use a class's type parameter, so they declare their own.

### Key takeaways

- Generic methods declare `<T>` before the return type.
- Type arguments are usually inferred.
- Static utilities are typically generic methods.

---

## 10.4 Generic Interfaces

```java
public interface Repository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void deleteById(ID id);
}

public class InMemoryProductRepository implements Repository<Product, String> {   // concrete type args
    private final Map<String, Product> store = new ConcurrentHashMap<>();
    public Optional<Product> findById(String sku) { return Optional.ofNullable(store.get(sku)); }
    public List<Product> findAll() { return List.copyOf(store.values()); }
    public Product save(Product p) { store.put(p.sku(), p); return p; }
    public void deleteById(String sku) { store.remove(sku); }
}

public class InMemoryRepository<T, ID> implements Repository<T, ID> {            // stays generic
    private final Map<ID, T> store = new ConcurrentHashMap<>();
    private final Function<T, ID> idOf;
    public InMemoryRepository(Function<T, ID> idOf) { this.idOf = idOf; }
    public Optional<T> findById(ID id) { return Optional.ofNullable(store.get(id)); }
    public List<T> findAll() { return List.copyOf(store.values()); }
    public T save(T e) { store.put(idOf.apply(e), e); return e; }
    public void deleteById(ID id) { store.remove(id); }
}
```

Spring Data's `CrudRepository<T, ID>` is exactly this idea. `Comparable<T>`, `Comparator<T>`, `Function<T, R>` are JDK generic interfaces.

### Key takeaways

- Generic interfaces define contracts over type parameters.
- Implementations fix the type arguments or remain generic.
- Repositories, comparators and functional interfaces are classic examples.

---

## 10.5 Type Parameters

Type parameters can appear in:

| Location | Example |
| --- | --- |
| Class/interface | `class Cache<K, V>` |
| Method | `<T> T first(List<T> list)` |
| Constructor | `<T> Builder(T seed)` (rare) |
| Record | `record Pair<A, B>(A a, B b)` |

### Restrictions (because of erasure, section 10.12)

```java
class Container<T> {
    // T value = new T();                  // can't instantiate a type parameter
    // T[] arr = new T[10];                // can't create generic arrays
    // static T shared;                    // static fields can't use the class's T
    // if (obj instanceof T) { }           // can't test against T

    private final Supplier<T> factory;     // workaround: pass a factory
    Container(Supplier<T> factory) { this.factory = factory; }
    T create() { return factory.get(); }

    @SuppressWarnings("unchecked")
    T[] newArray(Class<T> type, int size) { return (T[]) Array.newInstance(type, size); }
}
```

### Key takeaways

- Type parameters can be declared on types, methods, constructors and records.
- You can't instantiate `T`, create `T[]`, use `T` in static fields or `instanceof T`.
- Pass `Supplier<T>` or `Class<T>` when you need to create instances.

---

## 10.6 Bounded Type Parameters

Bounds restrict which types can be used, and unlock the bound's methods.

```java
public static <T extends Comparable<T>> T max(List<T> list) {    // T must be comparable to itself
    T best = list.get(0);
    for (T item : list) if (item.compareTo(best) > 0) best = item;
    return best;
}

public static <N extends Number> double sum(List<N> numbers) {    // can call doubleValue()
    double total = 0;
    for (N n : numbers) total += n.doubleValue();
    return total;
}

max(List.of(3, 9, 4));                 // 9
sum(List.of(1, 2.5, 3L));              // 6.5
// max(List.of(new Object()));         // compile error: Object isn't Comparable
```

`extends` in bounds means "is a subtype of", for both classes and interfaces. The JDK's real signature is more flexible: `<T extends Comparable<? super T>> T max(...)` (section 10.13).

### Key takeaways

- `<T extends Bound>` restricts type arguments and allows calling the bound's methods.
- `extends` covers both classes and interfaces in bounds.
- Bounds express requirements like "comparable" or "numeric".

---

## 10.7 Multiple Bounds

```java
interface Identifiable { String id(); }
interface Auditable { Instant lastModified(); }

public static <T extends Identifiable & Auditable> String describe(T item) {
    return item.id() + " modified " + item.lastModified();
}

public static <T extends Number & Comparable<T>> T clampMax(T value, T max) {
    return value.compareTo(max) > 0 ? max : value;
}
```

| Rule | Detail |
| --- | --- |
| Syntax | `T extends A & B & C` |
| At most one class | And it must come first (`T extends Number & Comparable<T>`) |
| Interfaces | Any number |
| Erasure | `T` erases to the first bound |

### Key takeaways

- Multiple bounds require a type to satisfy all of them.
- List the class bound first, then interfaces.
- Erasure uses the first bound.

---

## 10.8 Wildcards

The wildcard `?` represents an **unknown type**. It's used in variable and parameter types, not when declaring type parameters.

**Generics are invariant:** `List<Integer>` is **not** a `List<Number>`, even though `Integer` is a `Number`.

```java
List<Integer> ints = List.of(1, 2);
// List<Number> nums = ints;               // compile error
List<? extends Number> nums = ints;        // OK with a wildcard
```

Why invariance? If it were allowed, you could add a `Double` to a `List<Integer>` through the `List<Number>` reference.

| Wildcard | Meaning | Read | Write |
| --- | --- | --- | --- |
| `<?>` | Any type | As `Object` | Only `null` |
| `<? extends T>` | T or a subtype | As `T` | Only `null` |
| `<? super T>` | T or a supertype | As `Object` | `T` and subtypes |

```java
static void printAll(Collection<?> items) {          // unbounded: works for any collection
    for (Object o : items) System.out.println(o);
}
```

### Key takeaways

- Generic types are invariant: `List<Integer>` isn't a `List<Number>`.
- Wildcards add flexibility: `?`, `? extends T`, `? super T`.
- Use unbounded `?` when only `Object` methods are needed.

---

## 10.9 Upper-Bounded Wildcards

`<? extends T>` accepts `T` or any subtype: ideal for **reading** (producers).

```java
static double totalValue(List<? extends Product> products) {
    double sum = 0;
    for (Product p : products) sum += p.getPrice();      // safe to read as Product
    return sum;
}

List<DigitalProduct> ebooks = loadEbooks();
List<PhysicalProduct> mugs = loadMugs();
totalValue(ebooks);      // OK
totalValue(mugs);        // OK

static void addSomething(List<? extends Product> list) {
    // list.add(new DigitalProduct(...));   // compile error: actual type might be List<PhysicalProduct>
}
```

### Key takeaways

- `? extends T` lets a method accept lists of `T` or any subtype.
- You can read elements as `T` but not add (except `null`).
- Use it for parameters you only read from.

---

## 10.10 Lower-Bounded Wildcards

`<? super T>` accepts `T` or any supertype: ideal for **writing** (consumers).

```java
static void addDefaultProducts(List<? super DigitalProduct> target) {
    target.add(new DigitalProduct("EB-1", "Guide", new BigDecimal("9.99"), "https://dl/1"));   // OK
    Object o = target.get(0);                         // reading only gives Object
}

List<DigitalProduct> digital = new ArrayList<>();
List<Product> all = new ArrayList<>();
List<Object> anything = new ArrayList<>();
addDefaultProducts(digital);     // OK
addDefaultProducts(all);         // OK
addDefaultProducts(anything);    // OK

Comparator<Object> byToString = Comparator.comparing(Object::toString);
List<String> names = new ArrayList<>(List.of("b", "a"));
names.sort(byToString);          // sort(Comparator<? super String>) accepts Comparator<Object>
```

### Key takeaways

- `? super T` accepts `T` or any supertype.
- You can add `T` values; reads return `Object`.
- Use it for parameters you write into, and for comparators/consumers.

---

## 10.11 Generic Inheritance

Subtyping applies to the **generic class**, not the **type arguments**.

```mermaid
flowchart TB
    subgraph yes["Subtypes ✓"]
        AL["ArrayList‹Integer›"] --> L["List‹Integer›"] --> C["Collection‹Integer›"]
    end
    subgraph no["Not subtypes ✗"]
        LI["List‹Integer›"] -.->|"not a subtype"| LN["List‹Number›"]
    end
    subgraph wild["Via wildcards ✓"]
        LI2["List‹Integer›"] --> LE["List‹? extends Number›"] --> LQ["List‹?›"]
    end
```

```java
class Shelf<T> { }
class FragileShelf<T> extends Shelf<T> { }            // generic subclass
class MugShelf extends Shelf<Mug> { }                  // fixes the type argument
class LabeledShelf<T, L> extends Shelf<T> { }          // adds a parameter

Shelf<Mug> s1 = new FragileShelf<Mug>();               // OK
Shelf<Mug> s2 = new MugShelf();                        // OK
// Shelf<Product> s3 = new FragileShelf<Mug>();        // error: invariant
```

### Bridge methods

When a subclass fixes a type parameter and overrides a method, the compiler generates a **bridge method** to preserve polymorphism after erasure (visible with `javap`). You rarely notice them, except in reflection.

### Key takeaways

- `ArrayList<T>` is a subtype of `List<T>`, but `List<Integer>` isn't a subtype of `List<Number>`.
- Use wildcards to relate generic types with different arguments.
- Subclasses may keep, fix or add type parameters.

---

## 10.12 Type Erasure

Java generics are implemented by **erasure**: the compiler checks types, then removes them, replacing type parameters with their bounds (or `Object`) and inserting casts.

```java
// Source
public class Box<T extends Comparable<T>> {
    private T value;
    public T get() { return value; }
}
Box<String> b = new Box<>();
String s = b.get();

// After erasure (conceptually)
public class Box {
    private Comparable value;
    public Comparable get() { return value; }
}
Box b = new Box();
String s = (String) b.get();          // cast inserted by the compiler
```

| Consequence | Example |
| --- | --- |
| No runtime type arguments | `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` is true |
| No `instanceof List<String>` | Only `instanceof List<?>` |
| No `new T()` or `new T[]` | Type unknown at runtime |
| Overloads that erase to the same signature clash | `void f(List<String>)` and `void f(List<Integer>)` |
| Primitives not allowed as type arguments | Erasure to `Object` needs references |
| Heap pollution with raw types and generic varargs | Unchecked warnings |

Generic type information **is** kept in class metadata for declarations (fields, method signatures, superclasses), which is how frameworks such as Jackson and Spring read `List<Order>` through reflection (`ParameterizedType`, "super type tokens").

**Raw types** (`List` without `<>`) exist only for pre-Java 5 compatibility; never use them in new code.

### Key takeaways

- Generics are a compile-time feature; type arguments are erased at runtime.
- Erasure explains the restrictions on `new T()`, arrays, `instanceof` and overloads.
- Declared generic signatures remain available via reflection.

---

## 10.13 PECS Principle

**PECS: Producer `extends`, Consumer `super`.**

| Parameter role | Use | Why |
| --- | --- | --- |
| **Producer** (you read `T`s from it) | `? extends T` | Accepts collections of `T` or subtypes |
| **Consumer** (you write `T`s into it) | `? super T` | Accepts collections of `T` or supertypes |
| Both | Exact `T` | Must read and write the same type |

```java
// From java.util.Collections
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (int i = 0; i < src.size(); i++) dest.set(i, src.get(i));
}

List<Number> numbers = new ArrayList<>(Arrays.asList(0.0, 0.0));
List<Integer> ints = List.of(1, 2);
Collections.copy(numbers, ints);          // src produces Integers, dest consumes Numbers

// Comparable is a consumer of T → ? super T
public static <T extends Comparable<? super T>> T max(Collection<? extends T> items) {
    Iterator<? extends T> it = items.iterator();
    T best = it.next();
    while (it.hasNext()) {
        T next = it.next();
        if (next.compareTo(best) > 0) best = next;
    }
    return best;
}
```

```mermaid
flowchart LR
    SRC["source: List‹? extends T›<br/>(producer: read)"] -->|"T values"| M["method"]
    M -->|"T values"| DST["destination: List‹? super T›<br/>(consumer: write)"]
```

`Comparable<? super T>` allows `max` to work for `java.sql.Date`, whose `compareTo` is inherited from `java.util.Date` (it is `Comparable<java.util.Date>`, a supertype).

### Key takeaways

- Read from producers declared `? extends T`; write to consumers declared `? super T`.
- Comparators and comparables consume, so use `? super T`.
- Apply PECS to public API parameters for maximum flexibility; return types should not use wildcards.

---

## Part 10 exercises

1. Write a generic `Cache<K, V>` with a maximum size and a `Function<K, V>` loader.
2. Implement `static <T> void addAll(Collection<? super T> target, T... items)` and explain its signature.
3. Write `<T extends Comparable<? super T>> List<T> topN(Collection<? extends T>, int n)`.
4. Show with `getClass()` and reflection which generic information survives erasure.

---

# Part 11: Java 8+ Features and Modern Java

**Learning objectives:** write lambdas and method references; use the core functional interfaces; process data with streams and collectors; use `Optional` well; work with `java.time`; model data with records and sealed types; apply pattern matching and switch expressions; know the key features from Java 9 to 25.

## 11.1 Lambda Expressions

A **lambda** is an anonymous function: a concise implementation of a **functional interface** (an interface with one abstract method).

```java
// Before Java 8: anonymous class
Comparator<Product> byPrice = new Comparator<Product>() {
    @Override
    public int compare(Product a, Product b) {
        return a.price().compareTo(b.price());
    }
};

// Lambda
Comparator<Product> byPrice2 = (a, b) -> a.price().compareTo(b.price());
```

### Syntax

| Form | Example |
| --- | --- |
| No parameters | `() -> System.out.println("hi")` |
| One parameter (parentheses optional) | `p -> p.price()` |
| Several parameters | `(a, b) -> a + b` |
| Typed parameters | `(String s, int n) -> s.repeat(n)` |
| Block body | `order -> { validate(order); return save(order); }` |
| `var` parameters (Java 11) | `(var a, var b) -> a + b` |
| Unnamed parameter (Java 22) | `(_, value) -> value` |

### Capturing variables

```java
double taxRate = 0.19;                                  // effectively final
Function<Double, Double> gross = net -> net * (1 + taxRate);
// taxRate = 0.2;                                       // would make the lambda invalid
```

Lambdas can capture **effectively final** local variables (never reassigned) and access fields freely. `this` inside a lambda refers to the enclosing instance (unlike anonymous classes).

### Key takeaways

- Lambdas implement functional interfaces concisely.
- Parameters' types are inferred; bodies can be expressions or blocks.
- Captured locals must be effectively final.

---

## 11.2 Functional Interfaces

A **functional interface** has exactly one abstract method (it may have default and static methods). `@FunctionalInterface` makes the compiler verify this.

```java
@FunctionalInterface
public interface DiscountPolicy {
    BigDecimal apply(Order order);                          // the single abstract method

    default DiscountPolicy orElse(DiscountPolicy other) {   // defaults are allowed
        return order -> {
            BigDecimal d = apply(order);
            return d.signum() > 0 ? d : other.apply(order);
        };
    }
}

DiscountPolicy loyalty = order -> order.customer().isPremium()
        ? order.total().multiply(new BigDecimal("0.10")) : BigDecimal.ZERO;
DiscountPolicy bigBasket = order -> order.items().size() >= 10 ? new BigDecimal("5.00") : BigDecimal.ZERO;
DiscountPolicy policy = loyalty.orElse(bigBasket);
```

Older JDK interfaces such as `Runnable`, `Callable`, `Comparator` and `ActionListener` are functional interfaces too, so lambdas work with them.

### Key takeaways

- Functional interfaces have one abstract method; lambdas and method references implement them.
- Annotate custom ones with `@FunctionalInterface`.
- Default methods allow composition (`andThen`, `orElse`).

---

## 11.3 Built-in Functional Interfaces

`java.util.function` provides 43 standard interfaces. The core five:

| Interface | Method | Shape | Example |
| --- | --- | --- | --- |
| `Predicate<T>` | `boolean test(T)` | T → boolean | `p -> p.stock() > 0` |
| `Function<T, R>` | `R apply(T)` | T → R | `Product::name` |
| `Consumer<T>` | `void accept(T)` | T → void | `System.out::println` |
| `Supplier<T>` | `T get()` | () → T | `ArrayList::new` |
| `BiFunction<T, U, R>` | `R apply(T, U)` | (T, U) → R | `(qty, price) -> price * qty` |

```java
Predicate<Product> inStock = p -> p.stock() > 0;
Predicate<Product> cheap = p -> p.price().compareTo(new BigDecimal("20")) < 0;
Predicate<Product> deal = inStock.and(cheap).and(Predicate.not(Product::discontinued));

Function<Product, String> name = Product::name;
Function<Product, String> label = name.andThen(String::toUpperCase);

Consumer<Order> audit = o -> log.info("order {}", o.id());
Consumer<Order> notify = o -> mail.send(o.customer().email(), "Thanks!");
audit.andThen(notify).accept(order);

Supplier<Cart> newCart = Cart::new;
BiFunction<Integer, BigDecimal, BigDecimal> lineTotal = (qty, price) -> price.multiply(BigDecimal.valueOf(qty));
```

### Other useful ones

| Interface | Shape |
| --- | --- |
| `UnaryOperator<T>` | T → T |
| `BinaryOperator<T>` | (T, T) → T (e.g. `BigDecimal::add`) |
| `BiPredicate<T, U>`, `BiConsumer<T, U>` | Two-argument versions |
| `IntPredicate`, `ToIntFunction<T>`, `IntUnaryOperator`, `IntSupplier`... | Primitive specializations: no boxing |

### Key takeaways

- `Predicate`, `Function`, `Consumer`, `Supplier`, `BiFunction` cover most needs.
- They compose: `and`, `or`, `negate`, `andThen`, `compose`.
- Use primitive specializations to avoid boxing in hot code.

---

## 11.4 Method References

A **method reference** is shorthand for a lambda that just calls an existing method.

| Kind | Syntax | Lambda equivalent |
| --- | --- | --- |
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance method of a particular object | `System.out::println` | `x -> System.out.println(x)` |
| Instance method of an arbitrary object of a type | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` (section 11.5) |

```java
List<String> raw = List.of("3", "1", "2");
List<Integer> nums = raw.stream().map(Integer::parseInt).toList();     // static
nums.forEach(System.out::println);                                     // particular object
List<String> upper = raw.stream().map(String::toUpperCase).toList();   // arbitrary object
products.sort(Comparator.comparing(Product::price));                   // arbitrary object (getter)

PriceService prices = new PriceService();
products.stream().map(prices::discountedPrice).toList();               // bound instance method
```

Prefer method references when they read naturally; use lambdas when arguments must be rearranged or combined.

### Key takeaways

- Method references replace lambdas that only call one method.
- Four kinds: static, bound instance, unbound instance, constructor.
- Use them for readability, not at its expense.

---

## 11.5 Constructor References

`ClassName::new` refers to a constructor; which one depends on the target functional interface.

```java
Supplier<List<String>> listFactory = ArrayList::new;                  // new ArrayList<>()
Function<String, Customer> byEmail = Customer::new;                   // new Customer(String)
BiFunction<String, String, Customer> byEmailAndName = Customer::new;  // new Customer(String, String)
IntFunction<int[]> arrayFactory = int[]::new;                         // new int[n]

List<Customer> customers = Stream.of("a@x.com", "b@x.com").map(Customer::new).toList();
String[] skuArray = skus.stream().toArray(String[]::new);
Set<String> sorted = skus.stream().collect(Collectors.toCollection(TreeSet::new));
```

### Key takeaways

- `Type::new` references constructors, including array constructors.
- The functional interface's parameters select the constructor overload.
- Common uses: `map(Customer::new)`, `toArray(String[]::new)`, `toCollection(TreeSet::new)`.

---

## 11.6 Stream API

A **stream** is a sequence of elements supporting functional-style operations, processed in a **pipeline**: source → intermediate operations → terminal operation.

```java
BigDecimal revenueFromMugs = orders.stream()                       // source
        .filter(o -> o.status() == OrderStatus.PAID)               // intermediate
        .flatMap(o -> o.lines().stream())                          // intermediate
        .filter(line -> line.sku().startsWith("MUG"))              // intermediate
        .map(OrderLine::total)                                     // intermediate
        .reduce(BigDecimal.ZERO, BigDecimal::add);                 // terminal
```

```mermaid
flowchart LR
    SRC["Source<br/>orders.stream()"] --> F1["filter<br/>PAID"] --> FM["flatMap<br/>lines"] --> F2["filter<br/>MUG"] --> M["map<br/>total"] --> R["reduce<br/>sum (terminal)"]
```

| Property | Meaning |
| --- | --- |
| Not a data structure | Doesn't store elements; pulls them from a source |
| Lazy | Intermediate operations run only when a terminal operation starts |
| Single use | A stream can be consumed once |
| Non-interfering | Don't modify the source during the pipeline |
| Possibly parallel | `parallelStream()` / `.parallel()` (section 11.11) |

### Creating streams

```java
list.stream();
Arrays.stream(array);
Stream.of("a", "b");
IntStream.range(0, 10);                       // 0..9
IntStream.rangeClosed(1, 5);                  // 1..5
Stream.iterate(1, n -> n * 2).limit(10);      // 1, 2, 4, ...
Stream.iterate(1, n -> n < 1000, n -> n * 2); // with a stop condition (Java 9)
Stream.generate(UUID::randomUUID).limit(3);
Files.lines(path);                            // lazily read lines (close it!)
map.entrySet().stream();
"text".chars();                               // IntStream of chars
```

### Key takeaways

- Streams describe pipelines: source, lazy intermediate steps, one terminal step.
- They don't store data and can be consumed once.
- Create them from collections, arrays, ranges, generators and files.

---

## 11.7 Intermediate and Terminal Operations

| Intermediate (lazy, return a stream) | Terminal (eager, produce a result or side effect) |
| --- | --- |
| `filter`, `map`, `flatMap`, `mapMulti` | `collect`, `toList` |
| `distinct`, `sorted`, `peek` | `forEach`, `forEachOrdered` |
| `limit`, `skip`, `takeWhile`, `dropWhile` | `reduce`, `count`, `min`, `max` |
| `mapToInt`, `mapToObj`, `boxed` | `anyMatch`, `allMatch`, `noneMatch` |
| `gather` (Java 24, stream gatherers) | `findFirst`, `findAny`, `toArray` |

### Laziness and short-circuiting

```java
Optional<Product> firstCheapMug = products.stream()
        .peek(p -> System.out.println("checking " + p.sku()))   // debug only
        .filter(p -> p.sku().startsWith("MUG"))
        .filter(p -> p.price().compareTo(BigDecimal.TEN) < 0)
        .findFirst();                                           // stops at the first match
```

```mermaid
sequenceDiagram
    participant T as findFirst
    participant F2 as filter price
    participant F1 as filter MUG
    participant S as source
    T->>F2: need one element
    F2->>F1: need one
    F1->>S: next
    S-->>F1: PEN-1 (rejected)
    F1->>S: next
    S-->>F1: MUG-1
    F1-->>F2: MUG-1 (price 12, rejected)
    F2->>F1: need one
    F1->>S: next
    S-->>F1: MUG-2
    F1-->>F2: MUG-2 (price 8)
    F2-->>T: MUG-2 → done, remaining elements never read
```

Elements flow one at a time through the whole pipeline (vertical processing), except for stateful operations like `sorted` and `distinct` that need to see elements before passing them on.

### Stream gatherers (Java 24)

```java
List<List<Integer>> windows = Stream.of(1, 2, 3, 4, 5)
        .gather(Gatherers.windowSliding(3))       // [[1,2,3],[2,3,4],[3,4,5]]
        .toList();
```

Gatherers let you define custom intermediate operations (windowing, scanning, folding with state).

### Key takeaways

- Intermediate operations are lazy and return streams; terminal operations trigger processing.
- Short-circuiting terminals (`findFirst`, `anyMatch`, `limit`) stop early.
- Gatherers (Java 24) add custom intermediate operations.

---

## 11.8 Filtering, Mapping, Sorting, and Reducing

```java
record OrderLine(String sku, int qty, BigDecimal unitPrice) {
    BigDecimal total() { return unitPrice.multiply(BigDecimal.valueOf(qty)); }
}

// Filtering
List<Order> bigOrders = orders.stream().filter(o -> o.total().compareTo(new BigDecimal("100")) > 0).toList();
List<String> distinctSkus = lines.stream().map(OrderLine::sku).distinct().toList();

// Mapping
List<String> emails = customers.stream().map(Customer::email).map(String::toLowerCase).toList();
List<OrderLine> allLines = orders.stream().flatMap(o -> o.lines().stream()).toList();   // flatten
int totalQty = allLines.stream().mapToInt(OrderLine::qty).sum();                         // primitive stream

// Sorting
List<Product> sorted = products.stream()
        .sorted(Comparator.comparing(Product::price).reversed().thenComparing(Product::name))
        .toList();
List<Product> top5 = sorted.stream().limit(5).toList();

// Reducing
BigDecimal revenue = allLines.stream().map(OrderLine::total).reduce(BigDecimal.ZERO, BigDecimal::add);
Optional<Product> priciest = products.stream().max(Comparator.comparing(Product::price));
IntSummaryStatistics qtyStats = allLines.stream().mapToInt(OrderLine::qty).summaryStatistics();
qtyStats.getAverage(); qtyStats.getMax(); qtyStats.getCount();
boolean anyOutOfStock = products.stream().anyMatch(p -> p.stock() == 0);
long count = products.stream().filter(Product::active).count();
```

| `reduce` form | Use |
| --- | --- |
| `reduce(identity, accumulator)` | Sum, product, concatenation with a neutral element |
| `reduce(accumulator)` | Returns `Optional` (empty stream has no result) |
| `reduce(identity, accumulator, combiner)` | Accumulating to a different type, parallel streams |

Prefer specialized terminals (`sum`, `count`, `max`, `collect`) when they exist; they're clearer and often faster.

### Key takeaways

- `filter` keeps matching elements; `map`/`flatMap` transform and flatten.
- `sorted` with composed comparators orders elements; `limit`/`skip` slice.
- `reduce` folds elements; prefer `sum`, `max`, `count` and collectors where available.

---

## 11.9 Collectors

`collect(Collector)` accumulates elements into a result container. `Collectors` provides the standard ones.

```java
List<String> names = products.stream().map(Product::name).collect(Collectors.toList());     // or .toList()
Set<String> categories = products.stream().map(Product::category).collect(Collectors.toSet());
TreeSet<String> sortedCats = products.stream().map(Product::category)
        .collect(Collectors.toCollection(TreeSet::new));

Map<String, Product> bySku = products.stream()
        .collect(Collectors.toMap(Product::sku, Function.identity()));            // duplicate keys → exception
Map<String, BigDecimal> priceByName = products.stream()
        .collect(Collectors.toMap(Product::name, Product::price, BigDecimal::max)); // merge duplicates

String csv = products.stream().map(Product::sku).collect(Collectors.joining(", ", "[", "]"));
BigDecimal sum = lines.stream().map(OrderLine::total)
        .collect(Collectors.reducing(BigDecimal.ZERO, BigDecimal::add));
double avgPrice = products.stream().collect(Collectors.averagingDouble(p -> p.price().doubleValue()));
long n = products.stream().collect(Collectors.counting());
List<String> unmodifiable = products.stream().map(Product::sku).collect(Collectors.toUnmodifiableList());
var stats = products.stream().collect(Collectors.teeing(                         // two collectors at once (Java 12)
        Collectors.counting(),
        Collectors.averagingDouble(p -> p.price().doubleValue()),
        (count, avg) -> "count=" + count + ", avg=" + avg));
```

`stream.toList()` (Java 16) returns an unmodifiable list and is the simplest choice; `Collectors.toList()` makes no mutability guarantee.

### Key takeaways

- Collectors turn streams into lists, sets, maps, strings and statistics.
- `toMap` needs a merge function when keys can repeat.
- `teeing` combines two collectors; `toList()` is the concise default.

---

## 11.10 Grouping and Partitioning

```java
// Group products by category
Map<String, List<Product>> byCategory = products.stream()
        .collect(Collectors.groupingBy(Product::category));

// Count per category
Map<String, Long> countByCategory = products.stream()
        .collect(Collectors.groupingBy(Product::category, Collectors.counting()));

// Revenue per customer, sorted map
Map<String, BigDecimal> revenueByCustomer = orders.stream()
        .collect(Collectors.groupingBy(o -> o.customer().email(), TreeMap::new,
                Collectors.reducing(BigDecimal.ZERO, Order::total, BigDecimal::add)));

// Names per category
Map<String, Set<String>> namesByCategory = products.stream()
        .collect(Collectors.groupingBy(Product::category,
                Collectors.mapping(Product::name, Collectors.toSet())));

// Most expensive product per category
Map<String, Optional<Product>> priciestByCategory = products.stream()
        .collect(Collectors.groupingBy(Product::category,
                Collectors.maxBy(Comparator.comparing(Product::price))));

// Multi-level grouping: category → in stock?
Map<String, Map<Boolean, List<Product>>> nested = products.stream()
        .collect(Collectors.groupingBy(Product::category,
                Collectors.partitioningBy(p -> p.stock() > 0)));

// Partitioning: exactly two groups, true and false
Map<Boolean, List<Order>> paidVsUnpaid = orders.stream()
        .collect(Collectors.partitioningBy(o -> o.status() == OrderStatus.PAID));
```

```mermaid
flowchart LR
    P["products"] --> G{"groupingBy(category)"}
    G --> K1["kitchen → [Mug, Plate]"]
    G --> K2["office → [Pen, Notebook]"]
    G --> K3["bags → [Tote]"]
    P --> PT{"partitioningBy(stock > 0)"}
    PT --> T["true → in stock"]
    PT --> F["false → sold out"]
```

| | `groupingBy` | `partitioningBy` |
| --- | --- | --- |
| Keys | Any classifier result | `true` / `false` |
| Empty groups | Absent | Both keys always present |
| Downstream collectors | Yes | Yes |

### Key takeaways

- `groupingBy` builds maps of groups by a key; downstream collectors aggregate each group.
- `partitioningBy` splits into exactly two groups by a predicate.
- Combine with `counting`, `mapping`, `reducing`, `maxBy` and custom map factories.

---

## 11.11 Parallel Streams

`parallelStream()` splits work across the common **ForkJoinPool** (section 12.22).

```java
long primes = LongStream.rangeClosed(2, 5_000_000).parallel()
        .filter(PrimeUtils::isPrime)
        .count();
```

| Parallel streams help when | They hurt when |
| --- | --- |
| Large data (hundreds of thousands+ elements) | Small collections (overhead dominates) |
| CPU-heavy, independent per-element work | I/O or blocking calls (block the common pool) |
| Easily splittable sources (arrays, `ArrayList`, ranges) | `LinkedList`, `Stream.iterate`, I/O streams |
| Stateless, associative operations | Shared mutable state, ordering requirements (`forEachOrdered`, `limit`) |

```java
// WRONG: race condition on a shared list
List<Integer> result = new ArrayList<>();
IntStream.range(0, 1000).parallel().forEach(result::add);      // lost updates, exceptions

// RIGHT: let the collector handle it
List<Integer> safe = IntStream.range(0, 1000).parallel().boxed().toList();
```

Measure before and after; in server applications (already running many requests in parallel), parallel streams often don't help. For concurrent I/O, use virtual threads (section 12.23) instead.

### Key takeaways

- Parallel streams use the common ForkJoinPool to split CPU-bound work.
- Gains need large, splittable data and independent, stateless operations.
- Never mutate shared state from parallel pipelines; measure first.

---

## 11.12 Optional Class

`Optional<T>` is a container that may or may not hold a value: an explicit way to say "this result may be absent" in **return types**.

```java
public Optional<Customer> findByEmail(String email) {
    return Optional.ofNullable(customersByEmail.get(email));
}

// Consuming
String name = repo.findByEmail(e).map(Customer::name).orElse("Guest");
Customer c = repo.findByEmail(e).orElseThrow(() -> new CustomerNotFoundException(e));
repo.findByEmail(e).ifPresent(cust -> mail.sendWelcomeBack(cust));
repo.findByEmail(e).ifPresentOrElse(this::greet, this::askToRegister);
Optional<String> premiumEmail = repo.findByEmail(e).filter(Customer::isPremium).map(Customer::email);
Optional<Address> addr = repo.findByEmail(e).flatMap(Customer::defaultAddress);   // when the mapper returns Optional
Customer lazy = repo.findByEmail(e).orElseGet(() -> createGuest());              // computed only if empty
Stream<Customer> s = repo.findByEmail(e).stream();                               // 0 or 1 element
```

| Do | Don't |
| --- | --- |
| Return `Optional` from methods that may find nothing | Use `Optional` for fields, parameters or collections |
| Chain `map`, `filter`, `flatMap`, `orElse*` | Call `get()` without checking (use `orElseThrow()`) |
| Use `orElseGet` for expensive defaults | `orElse(expensiveCall())`: always evaluated |
| Return empty collections instead of `Optional<List>` | `Optional.of(null)` (throws; use `ofNullable`) |

Primitive variants avoid boxing: `OptionalInt`, `OptionalLong`, `OptionalDouble`.

### Key takeaways

- `Optional` makes possible absence explicit in return types.
- Transform with `map`/`flatMap`/`filter`; finish with `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`.
- Don't use it for fields, parameters or collections.

---

## 11.13 Default and Static Interface Methods

Covered in depth in section 5.17. In the context of Java 8's functional features, they made the new APIs possible:

```java
// Added to existing interfaces in Java 8 without breaking implementations
default void forEach(Consumer<? super T> action)            // Iterable
default boolean removeIf(Predicate<? super E> filter)       // Collection
default Stream<E> stream()                                  // Collection
default void sort(Comparator<? super E> c)                  // List
default V getOrDefault(Object key, V defaultValue)          // Map

// Composition defaults on functional interfaces
predicate.and(other); function.andThen(next); comparator.thenComparing(key);

// Static factories on interfaces
Comparator.comparing(Product::price); Function.identity(); Predicate.not(p); Stream.of(...); List.of(...);
```

### Key takeaways

- Default methods let Java 8 add stream and lambda support to existing collection interfaces.
- Functional interfaces use defaults for composition.
- Static interface methods provide factories (`Comparator.comparing`, `List.of`).

---

## 11.14 Date and Time API

`java.time` (Java 8, JSR-310) replaced the mutable, error-prone `Date`/`Calendar`. Its types are **immutable** and thread-safe.

| Type | Represents | Example |
| --- | --- | --- |
| `LocalDate` | Date without time or zone | 2026-12-14 (a birthday) |
| `LocalTime` | Time without date or zone | 09:30 (store opening) |
| `LocalDateTime` | Date and time without zone | 2026-12-14T09:30 |
| `ZonedDateTime` | Date-time with a time zone (rules, DST) | 2026-12-14T09:30+01:00[Europe/Berlin] |
| `OffsetDateTime` | Date-time with a fixed UTC offset | 2026-12-14T09:30+01:00 |
| `Instant` | A point on the UTC timeline | 2026-12-14T08:30:00Z (event timestamps) |
| `Duration` | Time-based amount | PT2H30M |
| `Period` | Date-based amount | P1M2D |
| `ZoneId` | Time zone | `Europe/Berlin` |
| `DateTimeFormatter` | Formatting/parsing | `dd.MM.yyyy` |

```java
LocalDate today = LocalDate.now();
LocalDate delivery = today.plusDays(3);
boolean isWeekend = delivery.getDayOfWeek().getValue() >= 6;
LocalDate returnDeadline = delivery.plus(Period.ofDays(30));

Instant placedAt = Instant.now();                                  // store timestamps as Instant (UTC)
ZonedDateTime berlin = placedAt.atZone(ZoneId.of("Europe/Berlin")); // display in the user's zone
Duration processing = Duration.between(placedAt, Instant.now());

DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd.MM.yyyy HH:mm", Locale.GERMANY);
String shown = berlin.format(fmt);
LocalDate parsed = LocalDate.parse("2026-12-24");                  // ISO-8601 by default

long daysUntilChristmas = ChronoUnit.DAYS.between(today, LocalDate.of(2026, 12, 25));
```

Section 15.17 goes deeper (zones and DST, clocks for testing, temporal adjusters, legacy conversion).

### Key takeaways

- `java.time` types are immutable and clearly separate dates, times, zones and instants.
- Store timestamps as `Instant`; convert to zones only for display.
- Use `Duration` for time amounts, `Period` for calendar amounts, `DateTimeFormatter` for text.

---

## 11.15 Records

A **record** (Java 16) is a concise, immutable data carrier. The compiler generates the constructor, accessors, `equals`, `hashCode` and `toString`.

```java
public record OrderLine(String sku, int qty, BigDecimal unitPrice) {

    public OrderLine {                                          // compact canonical constructor: validation
        Objects.requireNonNull(sku, "sku");
        if (qty <= 0) throw new IllegalArgumentException("qty must be positive");
        unitPrice = unitPrice.setScale(2, RoundingMode.HALF_EVEN);   // normalize before assignment
    }

    public BigDecimal total() {                                 // extra methods allowed
        return unitPrice.multiply(BigDecimal.valueOf(qty));
    }

    public static OrderLine of(String sku, int qty, String price) {   // static factories allowed
        return new OrderLine(sku, qty, new BigDecimal(price));
    }
}

OrderLine line = OrderLine.of("MUG-1", 2, "12.90");
line.sku();                       // accessor (not getSku())
line.total();                     // 25.80
System.out.println(line);         // OrderLine[sku=MUG-1, qty=2, unitPrice=12.90]
line.equals(OrderLine.of("MUG-1", 2, "12.90"));   // true
```

| Records | Can't |
| --- | --- |
| Are implicitly `final`, fields `private final` | Extend other classes (they extend `java.lang.Record`) |
| Can implement interfaces | Declare instance fields beyond components |
| Can have static fields/methods, nested types | Be mutable (components are final; contained objects may still be mutable) |
| Can be generic, local, nested | |

Use records for DTOs, value objects, method return tuples, map keys, and events. Combined with sealed interfaces they model algebraic data types (section 11.16). A "wither" pattern creates modified copies: `line.withQty(3)` implemented as `new OrderLine(sku, 3, unitPrice)`.

### Key takeaways

- Records are immutable data classes with generated constructor, accessors, `equals`, `hashCode`, `toString`.
- Validate and normalize in the compact constructor.
- Ideal for DTOs, value objects and keys; elements inside them should also be immutable.

---

## 11.16 Sealed Classes

A **sealed** class or interface (Java 17) restricts which classes may extend or implement it.

```java
public sealed interface PaymentResult permits Approved, Declined, Pending { }

public record Approved(String transactionId, BigDecimal amount) implements PaymentResult { }
public record Declined(String reason) implements PaymentResult { }
public record Pending(String redirectUrl) implements PaymentResult { }
```

| Subclass modifier | Meaning |
| --- | --- |
| `final` | No further subclasses (records are implicitly final) |
| `sealed` | Further restricted subclasses |
| `non-sealed` | Open again for extension |

```mermaid
classDiagram
    class PaymentResult {
        <<sealed interface>>
    }
    PaymentResult <|.. Approved
    PaymentResult <|.. Declined
    PaymentResult <|.. Pending
```

### Exhaustive switches

Because the compiler knows all subtypes, a `switch` over a sealed type needs no `default`:

```java
String message = switch (result) {
    case Approved a -> "Paid " + a.amount() + " (tx " + a.transactionId() + ")";
    case Declined d -> "Payment declined: " + d.reason();
    case Pending p -> "Complete payment at " + p.redirectUrl();
};   // adding a new subtype makes this a compile error until handled
```

Permitted subclasses must be in the same module (or the same package in the unnamed module); `permits` can be omitted if they're in the same file.

### Key takeaways

- Sealed types fix the set of subtypes at compile time.
- Subclasses are `final`, `sealed` or `non-sealed`.
- Sealed interfaces + records + switch patterns give exhaustive, type-safe modeling of alternatives.

---

## 11.17 Pattern Matching

Pattern matching tests a value's shape and extracts parts in one step.

### `instanceof` patterns (Java 16)

```java
if (obj instanceof Product p && p.stock() > 0) {     // p in scope where the match is guaranteed
    System.out.println(p.name());
}
```

### Switch patterns with guards (Java 21)

```java
static BigDecimal shippingCost(Object item) {
    return switch (item) {
        case null -> throw new IllegalArgumentException("item is null");
        case DigitalProduct d -> BigDecimal.ZERO;
        case PhysicalProduct p when p.weightKg() > 20 -> new BigDecimal("29.99");
        case PhysicalProduct p -> new BigDecimal("4.99");
        default -> throw new IllegalArgumentException("Unknown item " + item);
    };
}
```

### Record patterns (Java 21)

```java
record Point(int x, int y) { }
record Shipment(String id, Point from, Point to) { }

static int distance(Object o) {
    if (o instanceof Shipment(var id, Point(var x1, var y1), Point(var x2, var y2))) {   // nested deconstruction
        return Math.abs(x2 - x1) + Math.abs(y2 - y1);
    }
    return 0;
}

String describe = switch (result) {
    case Approved(String tx, BigDecimal amount) when amount.compareTo(new BigDecimal("1000")) > 0 -> "Large payment " + tx;
    case Approved(var tx, var amount) -> "Payment " + tx;
    case Declined(var reason) -> "Declined: " + reason;
    case Pending _ -> "Pending";                     // unnamed pattern (Java 22)
};
```

| Feature | Version |
| --- | --- |
| `instanceof` type patterns | 16 |
| Switch type patterns, guards (`when`), `case null` | 21 |
| Record patterns (deconstruction, nesting) | 21 |
| Unnamed variables and patterns (`_`) | 22 |
| Primitive types in patterns, `instanceof` and `switch` | Preview (Java 23 to 27) |

### Key takeaways

- `instanceof` patterns test and bind in one step.
- Switch patterns with guards and record deconstruction replace long `if/else` chains.
- Combined with sealed types, the compiler checks that every case is handled.

---

## 11.18 Switch Expressions

Covered in sections 3.4 and 3.5; here is how they fit modern Java.

```java
enum Size { S, M, L, XL }

int shippingBoxCm = switch (size) {
    case S, M -> 30;
    case L -> 45;
    case XL -> {
        log.debug("Oversize box");
        yield 60;
    }
};
```

| Capability | Since |
| --- | --- |
| Arrow labels, expression form, `yield` | 14 |
| Exhaustiveness for enums in expressions | 14 |
| Pattern labels, guards, `case null` | 21 |
| Exhaustiveness over sealed hierarchies | 21 |

Switch expressions are the idiomatic way to map values to results, and with patterns they act as a type-safe "match" for sealed hierarchies.

### Key takeaways

- Switch expressions return values, never fall through and check exhaustiveness.
- With patterns they work on any type and deconstruct records.
- Use them instead of chained `if/else` for multi-way decisions.

---

## 11.19 Text Blocks

Covered in section 7.16. Typical modern uses: JSON test fixtures, SQL, HTML templates, multi-line log or error messages.

```java
@Test
void serializesOrder() {
    String expected = """
            {"id":42,"status":"PAID","total":25.80}""";
    assertThat(mapper.writeValueAsString(order)).isEqualTo(expected);
}
```

### Key takeaways

- Text blocks make multi-line literals readable and remove escaping noise.
- Indentation is normalized; `\` joins lines, `\s` preserves spaces.
- Combine with `formatted()` for templates.

---

## 11.20 Modern Java Features across Java 9–25

| Version | Highlights |
| --- | --- |
| **9** | Module system (JPMS), JShell, `List.of`/`Set.of`/`Map.of`, private interface methods, `Optional.ifPresentOrElse`/`or`/`stream`, `Stream.takeWhile`/`dropWhile`/`iterate` with predicate, compact strings |
| **10** | `var` for local variables, `List.copyOf`, `Collectors.toUnmodifiableList` |
| **11 (LTS)** | Standard HTTP client (`java.net.http`), `String.isBlank/strip/lines/repeat`, `Files.readString/writeString`, run single-file sources, `var` in lambdas |
| **12** | `Collectors.teeing`, `String.indent/transform` |
| **14** | Switch expressions (final), helpful NullPointerException messages |
| **15** | Text blocks |
| **16** | Records, `instanceof` pattern matching, `Stream.toList()` |
| **17 (LTS)** | Sealed classes, strong encapsulation of JDK internals, new random generators |
| **18** | UTF-8 by default, simple web server (`jwebserver`) |
| **19–20** | Previews of virtual threads, record patterns, structured concurrency |
| **21 (LTS)** | **Virtual threads**, pattern matching for switch, record patterns, sequenced collections, generational ZGC |
| **22** | Unnamed variables and patterns (`_`), Foreign Function & Memory API, multi-file source programs |
| **23** | Markdown documentation comments, ZGC generational mode by default |
| **24** | Stream gatherers, virtual threads no longer pinned by `synchronized`, Security Manager permanently disabled, ahead-of-time class loading (Project Leyden) |
| **25 (LTS)** | Compact source files and instance `main` methods, module import declarations, flexible constructor bodies, scoped values, compact object headers (opt-in), AOT method profiling |
| 26 | HTTP/3 in the HTTP client, ahead-of-time object caching with any GC, "prepare to make final mean final" warnings, Applet API removed |
| 27 | G1 the default GC in all environments, compact object headers by default, post-quantum hybrid key exchange for TLS 1.3 |

Still in preview as of Java 27: structured concurrency, primitive types in patterns, lazy constants; the Vector API is still incubating.

### Java 25 examples

```java
// Module import (Java 25): imports all packages exported by java.base
import module java.base;

// Flexible constructor bodies: validate before super()
class PremiumOrder extends Order {
    PremiumOrder(Customer c) {
        if (!c.isPremium()) throw new IllegalArgumentException("Not premium");
        super(c);
    }
}

// Scoped values (final in Java 25): immutable, inheritable context for a bounded execution
static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();
ScopedValue.where(REQUEST_ID, "req-42").run(() -> handleRequest());   // REQUEST_ID.get() inside
```

### Key takeaways

- Java evolves every six months; LTS releases (11, 17, 21, 25) bundle the stable features.
- Major modern features: records, sealed types, pattern matching, virtual threads, text blocks, gatherers.
- Keep an eye on preview features (structured concurrency, primitive patterns) as they finalize.

---

## Part 11 exercises

1. Given a list of orders, compute with streams: revenue per month, top 3 customers by revenue, and average items per order.
2. Model `Shape` as a sealed interface with `Circle`, `Rectangle`, `Triangle` records and compute areas with an exhaustive switch.
3. Refactor a method returning `null` into one returning `Optional`, and update all callers.
4. Compute business days between two dates using `java.time`, excluding weekends and a list of holidays.
5. Measure a sequential vs parallel stream summing the squares of 50 million numbers; then of 1,000 numbers.

---

# Part 12: Multithreading and Concurrency

**Learning objectives:** create and coordinate threads; understand the thread lifecycle; prevent race conditions and deadlocks with synchronization, volatile, atomics and locks; use executors, `CompletableFuture`, concurrent collections and synchronizers; apply the Fork/Join framework; use virtual threads and understand structured concurrency.

## 12.1 Introduction to Threads

A **thread** is an independent path of execution within a program. Java programs start with the `main` thread; the JVM also runs background threads (GC, JIT compiler).

```mermaid
gantt
    title One request handled sequentially vs concurrently
    dateFormat X
    axisFormat %L ms
    section Sequential
    Load customer  :0, 100
    Load orders    :100, 200
    Load recommendations :200, 300
    section Concurrent
    Load customer  :0, 100
    Load orders    :0, 100
    Load recommendations :0, 100
```

| Why threads | Example |
| --- | --- |
| Responsiveness | UI stays responsive while saving a file |
| Throughput | A server handles many requests at once |
| Parallelism | Use all CPU cores for computation |
| Latency | Call three services concurrently instead of one after another |

| Concurrency vs parallelism | |
| --- | --- |
| Concurrency | Structuring a program as independent tasks that can make progress in overlapping time (even on one core) |
| Parallelism | Actually executing tasks simultaneously on multiple cores |

Concurrency introduces hard problems: race conditions, deadlocks, visibility. The rest of this part shows how to handle them, preferably with high-level tools (executors, concurrent collections, virtual threads) rather than raw threads.

### Key takeaways

- Threads are independent execution paths sharing the process's memory.
- They improve responsiveness, throughput and latency.
- Shared memory brings races and deadlocks; prefer high-level concurrency utilities.

---

## 12.2 Process vs. Thread

| | Process | Thread |
| --- | --- | --- |
| Definition | Running program with its own address space | Execution path inside a process |
| Memory | Separate heap and resources | Shares the process heap; own stack and registers |
| Creation cost | High | Lower (platform threads) / very low (virtual threads) |
| Communication | IPC: sockets, pipes, files | Shared objects in memory |
| Failure isolation | A crash doesn't affect other processes | An unhandled error in shared state can affect all threads |
| Java | One JVM = one OS process | Many threads per JVM |

```mermaid
flowchart TB
    subgraph proc["JVM process"]
        HEAP[("Shared heap<br/>objects, class data")]
        T1["main thread<br/>own stack"]
        T2["worker-1<br/>own stack"]
        T3["worker-2<br/>own stack"]
        T1 --> HEAP
        T2 --> HEAP
        T3 --> HEAP
    end
```

### Key takeaways

- Processes are isolated; threads share their process's heap.
- Each thread has its own stack and program counter.
- Shared heap = easy communication, but requires synchronization.

---

## 12.3 Creating Threads

```java
// 1. Runnable lambda (preferred for plain threads)
Thread t1 = new Thread(() -> System.out.println("Sending email in " + Thread.currentThread().getName()));
t1.start();

// 2. Builder API (Java 21): platform or virtual threads
Thread t2 = Thread.ofPlatform().name("report-", 0).start(() -> generateReport());
Thread t3 = Thread.ofVirtual().start(() -> callInventoryService());

// 3. Subclass Thread (avoid: couples task and mechanism)
class Mailer extends Thread {
    @Override public void run() { sendEmails(); }
}
new Mailer().start();

t1.join();      // wait for t1 to finish
```

**`start()` vs `run()`:** `start()` creates a new thread that calls `run()`. Calling `run()` directly just executes it in the current thread.

| Thread property | Method |
| --- | --- |
| Name | `setName`, builder `name(...)` (helps in logs and thread dumps) |
| Daemon | `setDaemon(true)`: JVM may exit while daemon threads still run |
| Uncaught exception handler | `setUncaughtExceptionHandler(...)` |
| Interrupt | `interrupt()`, `isInterrupted()` |

In real applications you rarely create threads directly: you submit tasks to executors (section 12.15) or use virtual threads.

### Key takeaways

- Create threads with a `Runnable` (lambda) or the Java 21 builders; call `start()`, not `run()`.
- `join()` waits for completion.
- Prefer executors and virtual threads over manual thread management.

---

## 12.4 Thread Class and Runnable Interface

| | `Thread` | `Runnable` |
| --- | --- | --- |
| What it is | The execution mechanism | The task (`void run()`) |
| Returns a value | No | No |
| Throws checked exceptions | No | No |
| Reuse | One-time: can't restart a finished thread | Can be submitted many times |

```java
Runnable task = () -> {
    for (int i = 0; i < 3; i++) {
        System.out.println(Thread.currentThread().getName() + " processing batch " + i);
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();       // restore and stop
            return;
        }
    }
};

Thread a = new Thread(task, "importer-A");
Thread b = new Thread(task, "importer-B");
a.start(); b.start();
a.join(); b.join();
```

### Interruption: cooperative cancellation

```java
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        processNextItem();
    }
    System.out.println("Stopped cleanly");
});
worker.start();
// later
worker.interrupt();       // a request, not a forced stop
```

Blocking methods (`sleep`, `wait`, `join`, `BlockingQueue.take`) throw `InterruptedException` when interrupted and clear the flag. `Thread.stop()` is gone (it was unsafe).

### Key takeaways

- `Runnable` describes work; `Thread` executes it.
- Separate tasks from threads so tasks can run on executors.
- Cancel threads cooperatively with interruption.

---

## 12.5 Callable and Future

`Callable<V>` is a task that **returns a value** and may **throw checked exceptions**. Submitting it to an executor returns a `Future<V>`.

```java
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {     // ExecutorService is AutoCloseable (Java 19)
    Callable<BigDecimal> priceTask = () -> pricingService.priceFor("MUG-1");
    Callable<Integer> stockTask = () -> inventory.stockOf("MUG-1");

    Future<BigDecimal> price = pool.submit(priceTask);
    Future<Integer> stock = pool.submit(stockTask);

    BigDecimal p = price.get(2, TimeUnit.SECONDS);    // blocks up to 2 s
    int s = stock.get();                              // blocks until done
    System.out.println(p + " / " + s);
} catch (ExecutionException e) {
    Throwable cause = e.getCause();                   // the exception thrown inside the task
} catch (TimeoutException e) {
    // took too long
}
```

| `Future` method | Purpose |
| --- | --- |
| `get()`, `get(timeout, unit)` | Wait for the result (throws `ExecutionException` wrapping task failures) |
| `isDone()` | Completed (normally, exceptionally or cancelled) |
| `cancel(mayInterrupt)` | Attempt cancellation |
| `resultNow()`, `exceptionNow()`, `state()` (Java 19) | Inspect completed futures without checked exceptions |

`Future` is blocking and can't be composed; `CompletableFuture` (section 12.18) solves that.

### Key takeaways

- `Callable` returns a value and can throw; `Future` represents its pending result.
- `get` blocks and wraps task exceptions in `ExecutionException`.
- Use timeouts and prefer `CompletableFuture` for composition.

---

## 12.6 Thread Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NEW : new Thread(...)
    NEW --> RUNNABLE : start()
    RUNNABLE --> BLOCKED : waiting to enter synchronized
    BLOCKED --> RUNNABLE : lock acquired
    RUNNABLE --> WAITING : wait(), join(), LockSupport.park()
    WAITING --> RUNNABLE : notify(), thread ends, unpark()
    RUNNABLE --> TIMED_WAITING : sleep(ms), wait(ms), join(ms)
    TIMED_WAITING --> RUNNABLE : timeout / notify
    RUNNABLE --> TERMINATED : run() completes or throws
    TERMINATED --> [*]
```

| State (`Thread.State`) | Meaning |
| --- | --- |
| `NEW` | Created, not started |
| `RUNNABLE` | Running or ready to run (the OS scheduler decides) |
| `BLOCKED` | Waiting for a monitor lock |
| `WAITING` | Waiting indefinitely for another thread's action |
| `TIMED_WAITING` | Waiting with a timeout |
| `TERMINATED` | Finished |

```java
Thread t = new Thread(() -> sleepQuietly(500));
System.out.println(t.getState());   // NEW
t.start();
Thread.sleep(50);
System.out.println(t.getState());   // TIMED_WAITING
t.join();
System.out.println(t.getState());   // TERMINATED
```

Thread dumps (`jcmd <pid> Thread.print`, `jstack`) show these states for every thread: the first tool for diagnosing hangs and deadlocks.

### Key takeaways

- Threads move through NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
- RUNNABLE includes both running and ready.
- Thread dumps reveal states when diagnosing hangs.

---

## 12.7 Thread Priorities

```java
Thread background = new Thread(this::reindexSearch);
background.setPriority(Thread.MIN_PRIORITY);       // 1
Thread urgent = new Thread(this::processPayments);
urgent.setPriority(Thread.MAX_PRIORITY);           // 10 (NORM_PRIORITY = 5)
```

Priorities are **hints** to the OS scheduler. Their effect varies by platform (Linux largely ignores them for normal threads), and they're ignored for virtual threads. Never rely on priorities for correctness or ordering; use proper coordination (queues, locks, separate executors with sized pools) instead.

### Key takeaways

- Priorities range from 1 to 10 (default 5).
- They're platform-dependent hints, not guarantees.
- Control resource use with executors and queues, not priorities.

---

## 12.8 Synchronization

`synchronized` provides **mutual exclusion** (one thread at a time in a critical section) and **visibility** (changes made inside are visible to the next thread that acquires the same lock).

```java
public class Inventory {
    private final Map<String, Integer> stock = new HashMap<>();

    public synchronized boolean reserve(String sku, int qty) {     // locks on 'this'
        int available = stock.getOrDefault(sku, 0);
        if (available < qty) return false;
        stock.put(sku, available - qty);
        return true;
    }

    public synchronized void restock(String sku, int qty) {
        stock.merge(sku, qty, Integer::sum);
    }
}

public class Counter {
    private final Object lock = new Object();                     // private lock object
    private long count;

    public void increment() {
        synchronized (lock) {                                       // synchronized block: smaller critical section
            count++;
        }
    }
}
```

| Form | Lock |
| --- | --- |
| `synchronized` instance method | `this` |
| `synchronized static` method | The `Class` object |
| `synchronized (obj) { }` | `obj` |

```mermaid
sequenceDiagram
    participant A as Thread A
    participant M as Monitor (inventory)
    participant B as Thread B
    A->>M: enter reserve() — lock acquired
    B->>M: enter reserve() — BLOCKED
    A->>M: exit — lock released
    M-->>B: lock acquired
```

Locks are **reentrant**: a thread holding a lock can enter other blocks guarded by the same lock. Keep critical sections short, and never call unknown code (callbacks, I/O) while holding a lock.

### Key takeaways

- `synchronized` gives mutual exclusion and memory visibility.
- Lock on private objects and keep critical sections small.
- All accesses to shared mutable state must use the same lock.

---

## 12.9 Race Conditions

A **race condition** occurs when correctness depends on the timing of threads accessing shared state.

```java
class UnsafeCounter {
    int count;
    void increment() { count++; }       // read → add → write: three steps
}

UnsafeCounter c = new UnsafeCounter();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 100_000; i++) pool.submit(c::increment);
}
System.out.println(c.count);            // often less than 100000: lost updates
```

```mermaid
sequenceDiagram
    participant A as Thread A
    participant V as count (= 5)
    participant B as Thread B
    A->>V: read 5
    B->>V: read 5
    A->>V: write 6
    B->>V: write 6
    Note over V: two increments, value only +1
```

| Race type | Example | Fix |
| --- | --- | --- |
| Read-modify-write | `count++` | `AtomicLong`, `synchronized` |
| Check-then-act | `if (!map.containsKey(k)) map.put(k, v)` | `putIfAbsent`, `computeIfAbsent`, locks |
| Lazy initialization | `if (instance == null) instance = new X()` | Holder idiom, `volatile` + double-checked locking |
| Compound invariant | Updating `balance` and `history` separately | One lock around both |

### Key takeaways

- Races happen when threads interleave non-atomic operations on shared state.
- Typical shapes: read-modify-write and check-then-act.
- Fix with atomics, locks, concurrent collections, or by avoiding shared mutable state.

---

## 12.10 Deadlocks

A **deadlock** occurs when threads wait forever for each other's locks.

```java
class Account { final Object lock = new Object(); BigDecimal balance; }

void transfer(Account from, Account to, BigDecimal amount) {
    synchronized (from.lock) {
        synchronized (to.lock) {               // Thread 1: A→B locks A then B; Thread 2: B→A locks B then A
            from.balance = from.balance.subtract(amount);
            to.balance = to.balance.add(amount);
        }
    }
}
```

```mermaid
flowchart LR
    T1["Thread 1<br/>holds A, wants B"] -->|waits for| B[(Lock B)]
    T2["Thread 2<br/>holds B, wants A"] -->|waits for| A[(Lock A)]
    A -.->|held by| T1
    B -.->|held by| T2
```

### The four conditions (all needed)

| Condition | Break it by |
| --- | --- |
| Mutual exclusion | Lock-free structures where possible |
| Hold and wait | Acquire all locks at once |
| No preemption | `tryLock` with timeout (section 12.20) |
| Circular wait | **Global lock ordering** |

```java
void transferSafe(Account from, Account to, BigDecimal amount) {
    Account first = from.id() < to.id() ? from : to;      // consistent order by id
    Account second = first == from ? to : from;
    synchronized (first.lock) {
        synchronized (second.lock) {
            from.balance = from.balance.subtract(amount);
            to.balance = to.balance.add(amount);
        }
    }
}
```

Detect deadlocks with a thread dump: `jcmd <pid> Thread.print` reports "Found one Java-level deadlock" with the involved threads.

### Key takeaways

- Deadlocks need mutual exclusion, hold-and-wait, no preemption and circular wait.
- Consistent lock ordering and timeouts prevent them.
- Thread dumps detect them.

---

## 12.11 Thread Communication

Threads often need to coordinate: one produces data, another consumes it; one waits for a condition another establishes.

| Mechanism | Level | Section |
| --- | --- | --- |
| `wait` / `notify` / `notifyAll` | Low-level, on object monitors | 12.12 |
| `Condition` with `ReentrantLock` | Low-level, multiple conditions per lock | 12.20 |
| `BlockingQueue` | High-level producer-consumer | 12.19 |
| `CountDownLatch`, `Semaphore`, `CyclicBarrier`, `Phaser` | High-level synchronizers | 12.21 |
| `CompletableFuture` | Async results and composition | 12.18 |
| `Exchanger` | Swap data between two threads | — |

```java
// Producer-consumer with a BlockingQueue: no explicit locks or wait/notify
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

Thread producer = Thread.ofPlatform().start(() -> {
    for (Order o : incomingOrders()) {
        try { queue.put(o); } catch (InterruptedException e) { Thread.currentThread().interrupt(); return; }
    }
});

Thread consumer = Thread.ofPlatform().start(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        try { fulfil(queue.take()); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
});
```

### Key takeaways

- Threads coordinate through shared monitors, conditions, queues and synchronizers.
- Prefer high-level tools (`BlockingQueue`, latches) to raw `wait/notify`.
- `BlockingQueue` implements producer-consumer with backpressure.

---

## 12.12 wait(), notify(), and notifyAll()

These `Object` methods coordinate threads using an object's monitor. They must be called while **holding that object's lock**.

```java
public class BoundedBuffer<T> {
    private final Queue<T> items = new ArrayDeque<>();
    private final int capacity;

    public BoundedBuffer(int capacity) { this.capacity = capacity; }

    public synchronized void put(T item) throws InterruptedException {
        while (items.size() == capacity) {   // ALWAYS a loop: spurious wakeups, re-check after waking
            wait();                           // releases the lock and waits
        }
        items.add(item);
        notifyAll();                          // wake consumers
    }

    public synchronized T take() throws InterruptedException {
        while (items.isEmpty()) {
            wait();
        }
        T item = items.remove();
        notifyAll();                          // wake producers
        return item;
    }
}
```

| Method | Effect |
| --- | --- |
| `wait()` | Release the lock, sleep until notified/interrupted, then re-acquire the lock |
| `notify()` | Wake one waiting thread (arbitrary) |
| `notifyAll()` | Wake all waiting threads (they compete for the lock) |

| Rule | Why |
| --- | --- |
| Call inside `synchronized` on the same object | Otherwise `IllegalMonitorStateException` |
| Wait in a `while` loop checking the condition | Spurious wakeups; condition may have changed |
| Prefer `notifyAll` | `notify` can wake the "wrong" kind of waiter |

In new code, use `BlockingQueue` or `Lock`/`Condition`; this pattern is how they're built.

### Key takeaways

- `wait` releases the monitor and suspends; `notify/notifyAll` wake waiters.
- Always hold the lock and wait in a loop on the condition.
- Prefer higher-level utilities in application code.

---

## 12.13 Volatile Keyword

`volatile` guarantees **visibility** and **ordering** for a variable: a write by one thread is visible to subsequent reads by others, and isn't reordered with surrounding operations. It does **not** make compound operations atomic.

```java
public class Poller implements Runnable {
    private volatile boolean running = true;    // without volatile, the loop might never see the change

    public void stop() { running = false; }

    @Override
    public void run() {
        while (running) {
            poll();
        }
    }
}
```

| Use `volatile` for | Not for |
| --- | --- |
| Status flags (`running`, `shutdownRequested`) | Counters (`count++` is still a race) |
| Publishing an immutable object reference | Check-then-act sequences |
| Double-checked locking (with care) | Multi-variable invariants |

```java
// Double-checked locking (correct only with volatile)
private static volatile Config instance;
static Config get() {
    Config c = instance;
    if (c == null) {
        synchronized (Config.class) {
            c = instance;
            if (c == null) instance = c = loadConfig();
        }
    }
    return c;
}
// Simpler and preferred: the holder idiom (class initialization is thread-safe and lazy)
private static final class Holder { static final Config INSTANCE = loadConfig(); }
static Config get2() { return Holder.INSTANCE; }
```

Section 14.19 explains the memory model behind this (happens-before).

### Key takeaways

- `volatile` ensures visibility and ordering, not atomicity.
- Use it for flags and safe publication of references.
- For counters and compound updates, use atomics or locks.

---

## 12.14 Atomic Variables

`java.util.concurrent.atomic` classes provide **lock-free, atomic** operations using CPU compare-and-swap (CAS).

```java
AtomicLong orderSequence = new AtomicLong(1000);
long nextId = orderSequence.incrementAndGet();          // atomic ++

AtomicInteger stock = new AtomicInteger(10);
boolean reserved = stock.getAndUpdate(s -> s > 0 ? s - 1 : s) > 0;   // atomic conditional update

AtomicReference<BigDecimal> exchangeRate = new AtomicReference<>(new BigDecimal("1.08"));
exchangeRate.set(new BigDecimal("1.09"));

// High-contention counters: LongAdder spreads updates across cells
LongAdder pageViews = new LongAdder();
pageViews.increment();
long views = pageViews.sum();
```

### Compare-and-swap loop

```mermaid
flowchart TD
    R["read current value v"] --> C["compute new = f(v)"]
    C --> CAS{"CAS(v → new)<br/>still v?"}
    CAS -->|yes| DONE[done]
    CAS -->|"no (another thread changed it)"| R
```

| Class | Use |
| --- | --- |
| `AtomicInteger`, `AtomicLong`, `AtomicBoolean` | Counters, flags, sequences |
| `AtomicReference<V>` | Atomically swap immutable objects |
| `LongAdder`, `LongAccumulator` | Very frequent updates from many threads (statistics) |
| `AtomicIntegerArray`, field updaters | Arrays, memory-efficient field updates |

Atomics handle **single variables**. Invariants across several variables still need locks (or one `AtomicReference` holding an immutable object with all the values).

### Key takeaways

- Atomic classes give lock-free atomic updates via CAS.
- Use `updateAndGet`/`accumulateAndGet` for functional updates; `LongAdder` for hot counters.
- Multi-variable invariants need locks or an atomic reference to an immutable snapshot.

---

## 12.15 ExecutorService

`ExecutorService` decouples **task submission** from **execution**: you submit tasks; a pool of threads runs them.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<?> f = pool.submit(() -> sendInvoice(order));           // Runnable
    Future<Receipt> r = pool.submit(() -> chargeCard(order));      // Callable

    List<Callable<Quote>> tasks = carriers.stream()
            .<Callable<Quote>>map(c -> () -> c.quote(parcel)).toList();
    List<Future<Quote>> quotes = pool.invokeAll(tasks, 3, TimeUnit.SECONDS);   // wait for all (with timeout)
    Quote fastest = pool.invokeAny(tasks);                                     // first successful result
} finally {
    pool.shutdown();                                       // no new tasks; finish queued ones
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
        pool.shutdownNow();                                // interrupt running tasks
    }
}

// Java 19+: try-with-resources calls close(), which shuts down and waits
try (ExecutorService exec = Executors.newFixedThreadPool(4)) {
    exec.submit(() -> sendInvoice(order));
}
```

```mermaid
flowchart LR
    C1[Caller] -->|submit| Q[("Work queue")]
    C2[Caller] -->|submit| Q
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    Q --> W4[Worker 4]
```

| Method | Purpose |
| --- | --- |
| `execute(Runnable)` | Fire and forget (exceptions go to the uncaught handler) |
| `submit(...)` | Returns a `Future` (exceptions captured in it) |
| `invokeAll`, `invokeAny` | Batch execution |
| `shutdown`, `shutdownNow`, `awaitTermination`, `close` | Lifecycle |

Always shut executors down; non-daemon pool threads keep the JVM alive.

### Key takeaways

- Executors run submitted tasks on managed threads.
- `submit` returns futures; `invokeAll`/`invokeAny` handle batches.
- Shut executors down (try-with-resources in Java 19+).

---

## 12.16 Thread Pools

| Factory | Behavior | Use |
| --- | --- | --- |
| `newFixedThreadPool(n)` | n threads, unbounded queue | CPU-bound work, bounded concurrency |
| `newCachedThreadPool()` | Creates threads as needed, reuses idle ones | Many short tasks (risk: unbounded threads) |
| `newSingleThreadExecutor()` | One thread, tasks in order | Sequential background work |
| `newScheduledThreadPool(n)` | Delayed/periodic tasks | Section 12.17 |
| `newWorkStealingPool()` | ForkJoinPool | Recursive/parallel tasks |
| `newVirtualThreadPerTaskExecutor()` | A new virtual thread per task | I/O-bound tasks at scale (section 12.23) |

### Custom ThreadPoolExecutor

Factory methods hide important choices (unbounded queues can exhaust memory). Production code often configures pools explicitly:

```java
ThreadPoolExecutor exportPool = new ThreadPoolExecutor(
        4,                                          // core pool size
        8,                                          // maximum pool size
        60, TimeUnit.SECONDS,                       // idle time before extra threads die
        new ArrayBlockingQueue<>(500),              // bounded queue: backpressure
        Thread.ofPlatform().name("export-", 0).factory(),
        new ThreadPoolExecutor.CallerRunsPolicy()); // when saturated, the caller runs the task (slows producers)
```

```mermaid
flowchart TD
    NEW[New task] --> CORE{"running < core?"}
    CORE -->|yes| START[start new thread]
    CORE -->|no| QUEUE{"queue full?"}
    QUEUE -->|no| ENQ[enqueue]
    QUEUE -->|yes| MAX{"running < max?"}
    MAX -->|yes| START2[start extra thread]
    MAX -->|no| REJ["rejection policy<br/>(Abort, CallerRuns, Discard, DiscardOldest)"]
```

### Sizing

| Workload | Rule of thumb |
| --- | --- |
| CPU-bound | ≈ number of cores (`Runtime.getRuntime().availableProcessors()`) |
| I/O-bound (platform threads) | cores × (1 + wait time / compute time) |
| I/O-bound (Java 21+) | Virtual threads instead of large pools |

### Key takeaways

- Pools reuse threads; factory methods cover common cases.
- Configure `ThreadPoolExecutor` explicitly for bounded queues and rejection policies.
- Size CPU pools to cores; use virtual threads for I/O-heavy work.

---

## 12.17 ScheduledExecutorService

Runs tasks after a delay or periodically.

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Once, after 10 seconds
scheduler.schedule(() -> sendAbandonedCartReminder(cartId), 10, TimeUnit.SECONDS);

// Every 5 minutes, measured from the START of each run (runs may queue up if slow)
scheduler.scheduleAtFixedRate(this::refreshExchangeRates, 0, 5, TimeUnit.MINUTES);

// 1 minute after the END of each run (no overlap)
scheduler.scheduleWithFixedDelay(this::cleanupExpiredReservations, 1, 1, TimeUnit.MINUTES);
```

| Method | Timing |
| --- | --- |
| `schedule` | Once after delay |
| `scheduleAtFixedRate` | Fixed period between starts |
| `scheduleWithFixedDelay` | Fixed delay between end and next start |

**Pitfall:** if a periodic task throws, subsequent executions are **silently cancelled**. Catch exceptions inside the task:

```java
scheduler.scheduleWithFixedDelay(() -> {
    try {
        cleanupExpiredReservations();
    } catch (Exception e) {
        log.error("Cleanup failed; will retry next run", e);
    }
}, 1, 1, TimeUnit.MINUTES);
```

In Spring, `@Scheduled` builds on this; across multiple instances, use a distributed lock (ShedLock) so jobs run once.

### Key takeaways

- `ScheduledExecutorService` runs delayed and periodic tasks.
- Fixed rate measures start-to-start; fixed delay end-to-start.
- Catch exceptions inside periodic tasks or they stop running.

---

## 12.18 CompletableFuture

`CompletableFuture<T>` represents an asynchronous result that can be **composed**, **combined** and **handled** without blocking.

```java
ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();

CompletableFuture<Customer> customerF = CompletableFuture.supplyAsync(() -> customers.load(id), io);
CompletableFuture<List<Order>> ordersF = CompletableFuture.supplyAsync(() -> orders.forCustomer(id), io);
CompletableFuture<List<Product>> recsF = CompletableFuture.supplyAsync(() -> recommendations.forCustomer(id), io)
        .completeOnTimeout(List.of(), 300, TimeUnit.MILLISECONDS)          // fallback if slow (Java 9)
        .exceptionally(ex -> List.of());                                   // fallback on error

CompletableFuture<Dashboard> dashboard = customerF
        .thenCombine(ordersF, (c, o) -> new Partial(c, o))                 // combine two results
        .thenCombine(recsF, (p, r) -> new Dashboard(p.customer(), p.orders(), r));

Dashboard d = dashboard.orTimeout(2, TimeUnit.SECONDS).join();
```

```mermaid
flowchart LR
    C[customer] --> CMB1{thenCombine}
    O[orders] --> CMB1
    CMB1 --> CMB2{thenCombine}
    R["recommendations<br/>timeout → []"] --> CMB2
    CMB2 --> D[Dashboard]
```

| Method | Purpose |
| --- | --- |
| `supplyAsync`, `runAsync` | Start async work (pass an executor; the default is the common ForkJoinPool) |
| `thenApply` | Transform the result (like `map`) |
| `thenCompose` | Chain another async call (like `flatMap`) |
| `thenCombine` | Combine two independent futures |
| `thenAccept`, `thenRun` | Consume the result / run afterwards |
| `allOf`, `anyOf` | Wait for all / the first |
| `exceptionally`, `handle`, `whenComplete` | Error handling and side effects |
| `orTimeout`, `completeOnTimeout` | Timeouts |
| `join` / `get` | Block for the result (`join` throws unchecked `CompletionException`) |

```java
CompletableFuture<Receipt> receipt = CompletableFuture
        .supplyAsync(() -> validate(order), io)
        .thenCompose(valid -> payments.chargeAsync(valid))        // returns CompletableFuture<Payment>
        .thenApply(payment -> receipts.create(order, payment))
        .whenComplete((r, ex) -> { if (ex != null) log.warn("Checkout failed", ex); });
```

With virtual threads, plain blocking code in parallel tasks is often simpler than long `CompletableFuture` chains; both are valid.

### Key takeaways

- `CompletableFuture` composes async steps (`thenApply`, `thenCompose`, `thenCombine`, `allOf`).
- Handle errors and timeouts explicitly; pass an executor for blocking work.
- `join` blocks only at the end, if at all.

---

## 12.19 Concurrent Collections

| Collection | Use | Notes |
| --- | --- | --- |
| `ConcurrentHashMap` | Shared maps, caches, counters | Section 9.15 |
| `ConcurrentSkipListMap` / `Set` | Sorted concurrent map/set | O(log n), navigable |
| `CopyOnWriteArrayList` / `Set` | Read-mostly lists (listeners, configuration) | Every write copies the array |
| `ConcurrentLinkedQueue` / `Deque` | Non-blocking queues | Lock-free |
| `ArrayBlockingQueue` | Bounded producer-consumer | Fixed capacity, optional fairness |
| `LinkedBlockingQueue` | Optionally bounded producer-consumer | Separate put/take locks |
| `PriorityBlockingQueue` | Priority-ordered blocking queue | Unbounded |
| `DelayQueue` | Elements available after a delay | Scheduling |
| `SynchronousQueue` | Direct hand-off, no capacity | Used by cached thread pools |
| `LinkedTransferQueue` | Producers can wait for consumers | |

```java
CopyOnWriteArrayList<OrderListener> listeners = new CopyOnWriteArrayList<>();
listeners.add(event -> mail.send(event));
for (OrderListener l : listeners) l.onOrder(event);     // safe while others add/remove

BlockingQueue<Job> jobs = new LinkedBlockingQueue<>(1_000);
jobs.offer(job, 1, TimeUnit.SECONDS);                     // wait up to 1 s if full
Job next = jobs.poll(5, TimeUnit.SECONDS);                // wait up to 5 s if empty
```

`Collections.synchronizedList(...)` wraps with a single lock: iteration still requires manual synchronization, and throughput is lower. Prefer dedicated concurrent collections.

### Key takeaways

- Concurrent collections provide thread-safe access without external locking.
- Choose by access pattern: maps, read-mostly lists, non-blocking or blocking queues.
- Prefer them over synchronized wrappers.

---

## 12.20 Locks and ReentrantLock

`java.util.concurrent.locks.Lock` offers more control than `synchronized`.

```java
public class StockService {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition restocked = lock.newCondition();
    private int stock;

    public void reserve(int qty) throws InterruptedException {
        lock.lockInterruptibly();                 // can be interrupted while waiting
        try {
            while (stock < qty) {
                if (!restocked.await(5, TimeUnit.SECONDS)) {      // wait with timeout
                    throw new IllegalStateException("Timed out waiting for stock");
                }
            }
            stock -= qty;
        } finally {
            lock.unlock();                        // ALWAYS in finally
        }
    }

    public void restock(int qty) {
        lock.lock();
        try {
            stock += qty;
            restocked.signalAll();
        } finally {
            lock.unlock();
        }
    }

    public boolean tryQuickReserve(int qty) {
        if (lock.tryLock()) {                     // don't wait if busy
            try { if (stock >= qty) { stock -= qty; return true; } return false; }
            finally { lock.unlock(); }
        }
        return false;
    }
}
```

| Feature | `synchronized` | `ReentrantLock` |
| --- | --- | --- |
| Automatic release | Yes (block exit) | No: `unlock()` in `finally` |
| Try without blocking / timeout | No | `tryLock()`, `tryLock(timeout)` |
| Interruptible acquisition | No | `lockInterruptibly()` |
| Multiple wait conditions | One per monitor | Many `Condition`s |
| Fairness option | No | `new ReentrantLock(true)` |
| Read/write split | No | `ReentrantReadWriteLock` |

```java
ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
// many concurrent readers, exclusive writers
rw.readLock().lock();  try { return cache.get(key); } finally { rw.readLock().unlock(); }
rw.writeLock().lock(); try { cache.put(key, value); } finally { rw.writeLock().unlock(); }
```

`StampedLock` adds optimistic reads for read-heavy, low-contention data. Since Java 24, `synchronized` no longer pins virtual threads, so both are fine with virtual threads.

### Key takeaways

- `ReentrantLock` adds tryLock, timeouts, interruptibility, fairness and multiple conditions.
- Always unlock in `finally`.
- Use read-write locks for read-heavy shared data.

---

## 12.21 Semaphore and CountDownLatch

### Semaphore: limit concurrent access

```java
Semaphore paymentProviderSlots = new Semaphore(10);        // at most 10 concurrent calls

PaymentResult charge(Order order) throws InterruptedException {
    if (!paymentProviderSlots.tryAcquire(2, TimeUnit.SECONDS)) {
        throw new IllegalStateException("Payment provider busy");
    }
    try {
        return provider.charge(order);
    } finally {
        paymentProviderSlots.release();
    }
}
```

### CountDownLatch: wait for N events

```java
CountDownLatch ready = new CountDownLatch(3);              // three services must start

for (String svc : List.of("inventory", "payment", "shipping")) {
    Thread.ofVirtual().start(() -> {
        connect(svc);
        ready.countDown();
    });
}

if (!ready.await(30, TimeUnit.SECONDS)) throw new IllegalStateException("Startup timed out");
System.out.println("All services connected");
```

```mermaid
sequenceDiagram
    participant M as main (await)
    participant L as Latch (count 3)
    participant A as inventory
    participant B as payment
    participant C as shipping
    A->>L: countDown → 2
    B->>L: countDown → 1
    C->>L: countDown → 0
    L-->>M: released
```

| Synchronizer | Purpose | Reusable |
| --- | --- | --- |
| `Semaphore` | Limit concurrent access to N permits | Yes |
| `CountDownLatch` | Wait until N events happened | No (one-shot) |
| `CyclicBarrier` | N threads wait for each other at a point, repeatedly | Yes |
| `Phaser` | Flexible, dynamic multi-phase barrier | Yes |
| `Exchanger` | Two threads swap objects | Yes |

### Key takeaways

- `Semaphore` limits concurrency (bulkheads, rate-limited resources).
- `CountDownLatch` waits for a fixed number of events, once.
- Use `CyclicBarrier`/`Phaser` for repeated rendezvous points.

---

## 12.22 Fork/Join Framework

Fork/Join splits a large task into smaller subtasks recursively (divide and conquer), using **work stealing** to keep all threads busy.

```java
class SumRevenue extends RecursiveTask<BigDecimal> {
    private static final int THRESHOLD = 10_000;
    private final List<Order> orders;
    private final int from, to;

    SumRevenue(List<Order> orders, int from, int to) { this.orders = orders; this.from = from; this.to = to; }

    @Override
    protected BigDecimal compute() {
        if (to - from <= THRESHOLD) {                          // small enough: compute directly
            BigDecimal sum = BigDecimal.ZERO;
            for (int i = from; i < to; i++) sum = sum.add(orders.get(i).total());
            return sum;
        }
        int mid = (from + to) >>> 1;
        SumRevenue left = new SumRevenue(orders, from, mid);
        SumRevenue right = new SumRevenue(orders, mid, to);
        left.fork();                                           // run asynchronously
        BigDecimal rightResult = right.compute();              // compute in this thread
        return left.join().add(rightResult);                   // wait for the forked half
    }
}

BigDecimal total = ForkJoinPool.commonPool().invoke(new SumRevenue(orders, 0, orders.size()));
```

```mermaid
flowchart TB
    T["0..1M"] --> L["0..500k"]
    T --> R["500k..1M"]
    L --> LL["0..250k"]
    L --> LR["250k..500k"]
    R --> RL["500k..750k"]
    R --> RR["750k..1M"]
```

| Concept | Detail |
| --- | --- |
| `RecursiveTask<V>` / `RecursiveAction` | Subtask with / without a result |
| Work stealing | Idle workers steal tasks from the tails of others' deques |
| Common pool | Shared by parallel streams and `CompletableFuture` defaults; size ≈ cores - 1 |
| Threshold | Too small → overhead; too large → poor balance |

Parallel streams use Fork/Join internally, so most code benefits without writing tasks directly. Don't block inside Fork/Join tasks (I/O), which starves the shared pool.

### Key takeaways

- Fork/Join recursively splits CPU-bound work and balances it with work stealing.
- Fork one half, compute the other, then join.
- Parallel streams use it; keep tasks CPU-bound and non-blocking.

---

## 12.23 Virtual Threads

**Virtual threads** (Java 21, Project Loom) are lightweight threads managed by the JVM, not the OS. Millions can exist at once; blocking a virtual thread is cheap.

```mermaid
flowchart TB
    subgraph jvm["JVM"]
        VT1[vthread 1] & VT2[vthread 2] & VT3[vthread 3] & VT4["... 1,000,000 vthreads"]
        SCH["Scheduler (ForkJoinPool)"]
    end
    VT1 & VT2 & VT3 & VT4 -.->|mounted when runnable| SCH
    SCH --> C1["carrier (platform) thread 1"]
    SCH --> C2["carrier thread 2"]
    SCH --> CN["carrier thread N (≈ cores)"]
```

When a virtual thread blocks on I/O, `sleep`, a lock or a queue, it **unmounts** from its carrier thread, which then runs another virtual thread. When the I/O completes, the virtual thread is remounted.

```java
// One virtual thread per task: simple blocking code, massive concurrency
try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Quote>> quotes = carriers.stream()
            .map(c -> exec.submit(() -> c.quote(parcel)))        // each call blocks on HTTP: fine
            .toList();
    for (Future<Quote> q : quotes) System.out.println(q.get());
}

Thread.startVirtualThread(() -> processOrder(order));
Thread vt = Thread.ofVirtual().name("order-", 0).start(task);
```

| | Platform threads | Virtual threads |
| --- | --- | --- |
| Managed by | OS | JVM |
| Memory | ~1 MB stack reserved | Small, grows on the heap |
| Count | Thousands | Millions |
| Blocking cost | Ties up an OS thread | Cheap: unmounts |
| Pooling | Pools needed | **Don't pool**: create one per task |
| Best for | CPU-bound work | I/O-bound, high-concurrency work |

### Guidelines

| Do | Avoid |
| --- | --- |
| Write straightforward blocking code | Pooling virtual threads |
| Limit access to scarce resources with `Semaphore`s, not pool sizes | Large `ThreadLocal` caches per thread (millions of copies) |
| Use for request-per-thread servers (Spring Boot: `spring.threads.virtual.enabled=true`) | Long CPU-bound computations (no benefit) |
| | Native calls that pin carrier threads for long |

Before Java 24, blocking inside `synchronized` **pinned** the carrier thread; Java 24 removed this limitation for `synchronized`.

### Key takeaways

- Virtual threads are cheap JVM-managed threads that unmount while blocking.
- Use one per task for I/O-bound concurrency; don't pool them.
- Limit concurrency to external resources with semaphores.

---

## 12.24 Structured Concurrency Concepts

**Structured concurrency** treats a group of related concurrent tasks as **one unit of work** with a clear scope: tasks start and finish within a block, failures cancel siblings, and no thread leaks out.

```mermaid
flowchart TB
    REQ["handle request"] --> SCOPE["scope opened"]
    SCOPE --> F1["fork: load customer"]
    SCOPE --> F2["fork: load orders"]
    F1 --> J["join: wait for both"]
    F2 --> J
    J --> CLOSE["scope closed — all subtasks done or cancelled"]
    F2 -.->|"fails"| CANCEL["cancel load customer"]
```

| Unstructured (executors/futures) | Structured |
| --- | --- |
| Subtasks may outlive the method | Subtasks can't outlive their scope |
| A failure doesn't cancel siblings automatically | Failure policy cancels the others |
| Thread dumps show unrelated threads | Thread dumps show the task hierarchy |
| Cancellation must be wired manually | Cancelling the parent cancels children |

### The API (preview)

`StructuredTaskScope` is still a **preview API** (seventh preview in Java 27); compile and run with `--enable-preview`. The shape in recent previews:

```java
record CustomerView(Customer customer, List<Order> orders) { }

CustomerView load(long id) throws InterruptedException {
    try (var scope = StructuredTaskScope.open()) {               // default: all must succeed, else fail fast
        Subtask<Customer> customer = scope.fork(() -> customers.load(id));
        Subtask<List<Order>> orders = scope.fork(() -> orderService.forCustomer(id));

        scope.join();                                              // waits; throws if any subtask failed
        return new CustomerView(customer.get(), orders.get());
    }                                                              // all subtasks finished or cancelled here
}
```

Other joiners (policies) include "first successful result wins" (`Joiner.anySuccessfulResultOrThrow()`). Check the JEP for your JDK version: the API has changed between previews.

### Scoped values (final in Java 25)

Structured concurrency pairs with **scoped values**: immutable, bounded context (request ID, user) automatically visible to subtasks, a safer alternative to `ThreadLocal` with virtual threads.

```java
static final ScopedValue<String> USER = ScopedValue.newInstance();

ScopedValue.where(USER, "alice").run(() -> {
    // USER.get() == "alice" here and in subtasks forked within structured scopes
    processCheckout();
});
```

### Key takeaways

- Structured concurrency scopes concurrent subtasks to a block, with joint failure and cancellation.
- `StructuredTaskScope` is still in preview (Java 27); the API may change.
- Scoped values (final in Java 25) share immutable context with subtasks safely.

---

## 12.25 Choosing a Concurrency Tool

| Problem | Tool |
| --- | --- |
| Run independent I/O-bound tasks | Virtual threads (`newVirtualThreadPerTaskExecutor`) |
| CPU-bound parallel computation | Parallel streams, Fork/Join, fixed pool sized to cores |
| Compose async results | `CompletableFuture` (or structured concurrency) |
| Periodic jobs | `ScheduledExecutorService` |
| Shared counter | `AtomicLong` / `LongAdder` |
| Shared map | `ConcurrentHashMap` |
| Producer-consumer | `BlockingQueue` |
| Limit concurrent access | `Semaphore` |
| Wait for N events | `CountDownLatch` |
| Complex invariants | `synchronized` or `ReentrantLock` |
| Stop a thread | Interruption |
| Avoid all of the above | Immutable objects and message passing |

### Key takeaways

- Choose the highest-level tool that solves the problem.
- Immutability and confinement avoid most concurrency bugs.
- Virtual threads simplify I/O concurrency; Fork/Join and streams serve CPU parallelism.

---

## Part 12 exercises

1. Reproduce the lost-update race with 8 threads; fix it three ways (`synchronized`, `AtomicLong`, `LongAdder`) and compare throughput.
2. Write a deadlocking transfer, capture a thread dump with `jcmd`, then fix it with lock ordering.
3. Fetch prices from 100 simulated slow services (`Thread.sleep(200)`) with a fixed pool of 10 platform threads, then with virtual threads; compare durations.
4. Build a dashboard loader with `CompletableFuture` that tolerates a failing recommendation service.
5. Limit concurrent calls to a simulated payment provider to 5 with a `Semaphore`.

---

# Part 13: File Handling and I/O

**Learning objectives:** understand Java's I/O model (streams vs readers, blocking vs NIO); read and write files with byte and character streams and with `java.nio.file`; serialize objects (and know the risks); manage directories, watch for changes, and use properties files.

## 13.1 Java I/O Fundamentals

Java I/O moves data between a program and **sources/destinations** (files, network sockets, memory, the console) through **streams** of bytes or characters.

```mermaid
flowchart LR
    subgraph input["Input"]
        F1[File] --> IS[InputStream / Reader]
        N1[Socket] --> IS
    end
    IS --> P[Your program]
    P --> OS[OutputStream / Writer]
    subgraph output["Output"]
        OS --> F2[File]
        OS --> N2[Socket]
    end
```

| Package | Contents | Since |
| --- | --- | --- |
| `java.io` | Streams, readers/writers, `File`, serialization | 1.0 |
| `java.nio` | Buffers, channels, selectors (non-blocking I/O) | 1.4 |
| `java.nio.file` (NIO.2) | `Path`, `Files`, directory walking, file attributes, watch service | 7 |

| | Byte streams | Character streams |
| --- | --- | --- |
| Base classes | `InputStream`, `OutputStream` | `Reader`, `Writer` |
| Unit | Bytes | Characters (with a charset) |
| For | Binary data: images, PDFs, archives | Text: CSV, JSON, logs |

### The decorator pattern

`java.io` classes wrap each other to add features:

```java
BufferedReader reader = new BufferedReader(          // adds buffering + readLine
        new InputStreamReader(                        // bytes → chars (charset)
                new FileInputStream("orders.csv"),    // raw bytes from file
                StandardCharsets.UTF_8));
```

In modern code, `Files.newBufferedReader(path, UTF_8)` builds this chain for you.

### Key takeaways

- I/O uses byte streams for binary data and readers/writers for text.
- `java.io` classes are composed as decorators.
- NIO.2 (`Path`, `Files`) is the modern API for files.

---

## 13.2 Byte Streams

```java
// Copy a binary file (e.g. a product image) with a buffer
try (InputStream in = new FileInputStream("mug.jpg");
     OutputStream out = new FileOutputStream("mug-copy.jpg")) {
    byte[] buffer = new byte[8192];
    int read;
    while ((read = in.read(buffer)) != -1) {          // -1 = end of stream
        out.write(buffer, 0, read);
    }
}

// Shorter (Java 9)
try (InputStream in = new FileInputStream("mug.jpg");
     OutputStream out = new FileOutputStream("mug-copy.jpg")) {
    in.transferTo(out);
}

byte[] all = Files.readAllBytes(Path.of("mug.jpg"));  // small files only
```

| Class | Purpose |
| --- | --- |
| `FileInputStream` / `FileOutputStream` | Files |
| `ByteArrayInputStream` / `ByteArrayOutputStream` | In-memory bytes |
| `BufferedInputStream` / `BufferedOutputStream` | Buffering (fewer system calls) |
| `DataInputStream` / `DataOutputStream` | Primitives in binary form |
| `ObjectInputStream` / `ObjectOutputStream` | Serialization (section 13.8) |
| `GZIPInputStream` / `ZipInputStream` | Compression |

Reading one byte at a time from an unbuffered stream makes a system call per byte: always buffer or read into arrays.

### Key takeaways

- Byte streams read and write raw bytes; `read()` returns -1 at the end.
- Use buffers (`byte[]`, `Buffered*`) and `transferTo` for efficiency.
- Close streams with try-with-resources.

---

## 13.3 Character Streams

Character streams convert between bytes and characters using a **charset**.

```java
try (Reader reader = new InputStreamReader(new FileInputStream("notes.txt"), StandardCharsets.UTF_8);
     Writer writer = new OutputStreamWriter(new FileOutputStream("notes-upper.txt"), StandardCharsets.UTF_8)) {
    char[] buf = new char[4096];
    int n;
    while ((n = reader.read(buf)) != -1) {
        writer.write(new String(buf, 0, n).toUpperCase());
    }
}

try (PrintWriter pw = new PrintWriter(Files.newBufferedWriter(Path.of("report.txt")))) {
    pw.printf("%-10s %8.2f%n", "Mug", 12.90);
}
```

| Class | Purpose |
| --- | --- |
| `InputStreamReader` / `OutputStreamWriter` | Bridge bytes ↔ chars with a charset |
| `FileReader` / `FileWriter` | Convenience for files (pass a charset, Java 11+) |
| `BufferedReader` / `BufferedWriter` | Buffering, `readLine`, `newLine` |
| `StringReader` / `StringWriter` | In-memory text |
| `PrintWriter` | `print`, `printf`, `println` |

**Always specify the charset.** Since Java 18 the default is UTF-8 on all platforms, but explicit `StandardCharsets.UTF_8` documents intent and protects against older runtimes.

### Key takeaways

- Readers and writers handle text and charsets.
- Use explicit UTF-8.
- `PrintWriter` offers formatted text output.

---

## 13.4 File and Path APIs

| | `java.io.File` (legacy) | `java.nio.file.Path` + `Files` (modern) |
| --- | --- | --- |
| Error reporting | Booleans (`delete()` returns false) | Exceptions with reasons |
| Symbolic links, attributes, permissions | Limited | Full support |
| Directory walking | Manual | `Files.walk`, `Files.list`, `Files.find` |
| File systems | Default only | Pluggable (zip file systems) |

```java
Path dir = Path.of("data", "orders");                 // relative: data/orders
Path file = dir.resolve("2026-12.csv");               // data/orders/2026-12.csv
Path abs = file.toAbsolutePath().normalize();
file.getFileName();                                   // 2026-12.csv
file.getParent();                                     // data/orders
Path relative = Path.of("/shop/data").relativize(Path.of("/shop/data/orders/x.csv"));   // orders/x.csv

Files.exists(file);
Files.isDirectory(dir);
Files.size(file);
Files.getLastModifiedTime(file);
Files.createDirectories(dir);                          // like mkdir -p
Files.copy(file, dir.resolve("backup.csv"), StandardCopyOption.REPLACE_EXISTING);
Files.move(file, dir.resolve("archived.csv"), StandardCopyOption.ATOMIC_MOVE);
Files.deleteIfExists(dir.resolve("tmp.csv"));
Path tmp = Files.createTempFile("export-", ".csv");

File legacy = file.toFile();                           // interoperability
Path back = legacy.toPath();
```

### Key takeaways

- Use `Path` to represent paths and `Files` to operate on them.
- `resolve`, `relativize`, `normalize` manipulate paths safely across platforms.
- `File` remains only for legacy APIs; convert with `toPath()`/`toFile()`.

---

## 13.5 BufferedReader and BufferedWriter

Buffering collects data in memory and reads/writes it in chunks, dramatically reducing system calls.

```java
record OrderRow(long id, String email, BigDecimal total) { }

List<OrderRow> readOrders(Path csv) throws IOException {
    List<OrderRow> rows = new ArrayList<>();
    try (BufferedReader reader = Files.newBufferedReader(csv, StandardCharsets.UTF_8)) {
        String header = reader.readLine();                    // skip header
        String line;
        while ((line = reader.readLine()) != null) {
            String[] f = line.split(",");
            rows.add(new OrderRow(Long.parseLong(f[0]), f[1], new BigDecimal(f[2])));
        }
    }
    return rows;
}

void writeReport(Path out, List<OrderRow> rows) throws IOException {
    try (BufferedWriter writer = Files.newBufferedWriter(out, StandardCharsets.UTF_8,
            StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING)) {
        writer.write("id,email,total");
        writer.newLine();
        for (OrderRow r : rows) {
            writer.write(r.id() + "," + r.email() + "," + r.total());
            writer.newLine();
        }
    }   // close() flushes the buffer
}
```

Forgetting to close (or `flush`) a `BufferedWriter` loses buffered data. Real CSV has quoted fields and embedded commas: use a library (Apache Commons CSV, OpenCSV, Jackson CSV) for production parsing.

### Key takeaways

- Buffered readers/writers batch I/O; `readLine` and `newLine` handle lines.
- Close or flush writers, or data is lost.
- Use a CSV library for real-world CSV.

---

## 13.6 FileInputStream and FileOutputStream

The basic byte streams for files.

```java
// Append binary audit records
try (DataOutputStream out = new DataOutputStream(
        new BufferedOutputStream(new FileOutputStream("audit.bin", true)))) {   // true = append
    out.writeLong(System.currentTimeMillis());
    out.writeUTF("ORDER_CREATED");
    out.writeInt(42);
}

try (DataInputStream in = new DataInputStream(
        new BufferedInputStream(new FileInputStream("audit.bin")))) {
    while (true) {
        long ts;
        try { ts = in.readLong(); } catch (EOFException end) { break; }
        System.out.println(ts + " " + in.readUTF() + " " + in.readInt());
    }
}
```

| Constructor option | Effect |
| --- | --- |
| `new FileOutputStream(name)` | Create or truncate |
| `new FileOutputStream(name, true)` | Append |
| `FileNotFoundException` | File missing, a directory, or no permission |

Modern equivalents: `Files.newInputStream(path)` and `Files.newOutputStream(path, options...)`.

### Key takeaways

- `FileInputStream`/`FileOutputStream` read and write raw file bytes.
- Wrap them with buffered and data streams for efficiency and structure.
- Prefer `Files.newInputStream`/`newOutputStream` in new code.

---

## 13.7 Reading and Writing Files

`Files` offers one-liners for common cases:

```java
Path p = Path.of("products.txt");

// Whole file (small files)
String text = Files.readString(p);                              // UTF-8 default (Java 11)
List<String> lines = Files.readAllLines(p);
byte[] bytes = Files.readAllBytes(p);

Files.writeString(p, "MUG-1\nPEN-2\n");                         // create or overwrite
Files.write(p, List.of("CUP-3"), StandardOpenOption.APPEND);    // append lines

// Large files: stream lazily (close the stream!)
try (Stream<String> stream = Files.lines(Path.of("huge-orders.csv"))) {
    long paid = stream.skip(1).filter(l -> l.endsWith(",PAID")).count();
}
```

| Size | Approach |
| --- | --- |
| Small (KB to a few MB) | `readString`, `readAllLines` |
| Large (hundreds of MB+) | `Files.lines` (lazy), `BufferedReader` |
| Binary, large | Streams with buffers, or `FileChannel`/memory mapping |

| `StandardOpenOption` | Meaning |
| --- | --- |
| `CREATE`, `CREATE_NEW` | Create if missing / fail if exists |
| `TRUNCATE_EXISTING` | Overwrite |
| `APPEND` | Add to the end |
| `WRITE`, `READ` | Access mode |
| `SYNC`, `DSYNC` | Force writes to storage |

### Writing safely

Write to a temporary file and atomically move it into place, so readers never see half-written files:

```java
Path target = Path.of("catalog.json");
Path tmp = Files.createTempFile(target.getParent(), "catalog", ".tmp");
Files.writeString(tmp, json);
Files.move(tmp, target, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
```

### Key takeaways

- `Files.readString`/`writeString` cover small text files in one line.
- Stream large files lazily with `Files.lines` inside try-with-resources.
- Write-to-temp then atomic move avoids partial files.

---

## 13.8 Serialization and Deserialization

**Java serialization** converts an object graph into bytes (`ObjectOutputStream`) and back (`ObjectInputStream`). Classes opt in with `Serializable`.

```java
public class Cart implements Serializable {
    @Serial private static final long serialVersionUID = 1L;   // version of the serialized form
    private final String customerEmail;
    private final List<String> skus = new ArrayList<>();
    private transient BigDecimal cachedTotal;                   // not serialized

    public Cart(String customerEmail) { this.customerEmail = customerEmail; }
    public void add(String sku) { skus.add(sku); cachedTotal = null; }
}
```

| Concept | Meaning |
| --- | --- |
| `Serializable` | Marker interface enabling serialization |
| `serialVersionUID` | Version identifier; mismatch → `InvalidClassException` |
| `transient` | Field excluded (restored as default value) |
| Object graph | Referenced objects are serialized too (they must be `Serializable`) |
| Constructors | **Not called** on deserialization (for the serializable classes) |

### Security warning

Deserializing **untrusted data** with `ObjectInputStream` has led to many remote code execution vulnerabilities ("gadget chains"). Rules:

- **Never** deserialize data from untrusted sources with Java serialization.
- Use JSON (Jackson), Protocol Buffers or Avro for data exchange and persistence.
- If you must, apply an `ObjectInputFilter` allowlist (`jdk.serialFilter`).

Java serialization survives mainly in legacy systems, some caches and session replication.

### Key takeaways

- Serialization turns object graphs into bytes; `transient` fields are skipped.
- Declare `serialVersionUID` to control compatibility.
- Never deserialize untrusted data; prefer JSON or Protobuf.

---

## 13.9 ObjectInputStream and ObjectOutputStream

```java
Path file = Path.of("cart.ser");

// Write
try (ObjectOutputStream out = new ObjectOutputStream(new BufferedOutputStream(Files.newOutputStream(file)))) {
    Cart cart = new Cart("alice@example.com");
    cart.add("MUG-1");
    out.writeObject(cart);
}

// Read, with a filter allowing only expected classes
try (ObjectInputStream in = new ObjectInputStream(new BufferedInputStream(Files.newInputStream(file)))) {
    in.setObjectInputFilter(ObjectInputFilter.Config.createFilter(
            "com.shop.Cart;java.util.ArrayList;java.lang.String;java.math.BigDecimal;!*"));
    Cart restored = (Cart) in.readObject();
}
```

### Custom serialization hooks

```java
@Serial
private void writeObject(ObjectOutputStream out) throws IOException {
    out.defaultWriteObject();                     // non-transient fields
    out.writeUTF(maskedEmail());                  // extra data
}

@Serial
private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
    in.defaultReadObject();
    if (skus == null) throw new InvalidObjectException("skus missing");   // validate invariants
}
```

Records serialize through their canonical constructor, so validation in the compact constructor runs on deserialization too, making records the safest choice if Java serialization is needed.

### Key takeaways

- `writeObject`/`readObject` serialize and restore object graphs.
- Filter allowed classes with `ObjectInputFilter`.
- Custom hooks can add data and validate invariants; records deserialize through their constructor.

---

## 13.10 NIO and NIO.2

| | Classic I/O (`java.io`) | NIO (`java.nio`, Java 1.4) | NIO.2 (`java.nio.file`, Java 7) |
| --- | --- | --- | --- |
| Model | Streams, blocking | Buffers, channels; blocking or non-blocking with selectors | File system API |
| Key types | `InputStream`, `Reader` | `ByteBuffer`, `FileChannel`, `SocketChannel`, `Selector` | `Path`, `Files`, `WatchService`, `FileVisitor` |
| Use | Simple sequential I/O | High-performance file and network I/O | All file operations |

### Buffers and channels

```java
try (FileChannel channel = FileChannel.open(Path.of("orders.bin"), StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(4096);
    while (channel.read(buffer) > 0) {
        buffer.flip();                     // switch from writing into the buffer to reading from it
        while (buffer.hasRemaining()) process(buffer.get());
        buffer.clear();                    // ready for the next read
    }
}
```

```mermaid
flowchart LR
    W["write mode<br/>position → limit = capacity"] -->|flip| R["read mode<br/>position 0, limit = data end"]
    R -->|clear / compact| W
```

### Memory-mapped files and fast copies

```java
try (FileChannel ch = FileChannel.open(Path.of("index.dat"), StandardOpenOption.READ)) {
    MappedByteBuffer map = ch.map(FileChannel.MapMode.READ_ONLY, 0, ch.size());   // OS pages file into memory
    int firstRecord = map.getInt(0);
}

try (FileChannel src = FileChannel.open(Path.of("big.iso"));
     FileChannel dst = FileChannel.open(Path.of("copy.iso"), StandardOpenOption.CREATE, StandardOpenOption.WRITE)) {
    src.transferTo(0, src.size(), dst);    // may use zero-copy in the OS
}
```

Non-blocking sockets with `Selector` power frameworks such as Netty (used by Spring WebFlux and Kafka clients). With virtual threads, simple blocking I/O scales well for most applications, so direct selector programming is rarely needed.

### Key takeaways

- NIO adds buffers, channels, memory mapping and non-blocking I/O; NIO.2 adds the file system API.
- Remember the buffer `flip`/`clear` cycle.
- Frameworks use selectors; applications usually use `Files` and blocking I/O (with virtual threads).

---

## 13.11 Directory and File Operations

```java
Path root = Path.of("data");

// List one level
try (Stream<Path> entries = Files.list(root)) {
    entries.filter(Files::isRegularFile).forEach(System.out::println);
}

// Walk recursively
try (Stream<Path> all = Files.walk(root)) {
    List<Path> csvFiles = all.filter(p -> p.toString().endsWith(".csv")).toList();
}

// Find with attributes
try (Stream<Path> big = Files.find(root, 5,
        (path, attrs) -> attrs.isRegularFile() && attrs.size() > 10_000_000)) {
    big.forEach(p -> System.out.println("Large file: " + p));
}

// Glob matching
try (DirectoryStream<Path> ds = Files.newDirectoryStream(root, "orders-*.{csv,json}")) {
    for (Path p : ds) System.out.println(p);
}

// Delete a directory tree (deepest first)
try (Stream<Path> walk = Files.walk(Path.of("tmp-export"))) {
    walk.sorted(Comparator.reverseOrder()).forEach(p -> {
        try { Files.delete(p); } catch (IOException e) { throw new UncheckedIOException(e); }
    });
}

// Attributes and permissions
BasicFileAttributes attrs = Files.readAttributes(root.resolve("a.csv"), BasicFileAttributes.class);
attrs.creationTime(); attrs.size();
Files.setPosixFilePermissions(root.resolve("secret.key"), PosixFilePermissions.fromString("rw-------"));
```

For complex traversals (copy trees, skip subtrees), implement `FileVisitor`/`SimpleFileVisitor` with `Files.walkFileTree`.

Security: when building paths from user input, `normalize()` and check `startsWith(baseDir)` to prevent path traversal (`../../etc/passwd`).

### Key takeaways

- `Files.list`, `walk`, `find` and `newDirectoryStream` explore directories; close the streams.
- Delete trees deepest-first; use `walkFileTree` for complex logic.
- Validate user-supplied paths against a base directory.

---

## 13.12 Watching File-System Changes

`WatchService` notifies you about created, modified and deleted entries in directories.

```java
Path inbox = Path.of("imports/inbox");
try (WatchService watcher = FileSystems.getDefault().newWatchService()) {
    inbox.register(watcher, StandardWatchEventKinds.ENTRY_CREATE, StandardWatchEventKinds.ENTRY_MODIFY);

    while (!Thread.currentThread().isInterrupted()) {
        WatchKey key = watcher.take();                         // blocks until events arrive
        for (WatchEvent<?> event : key.pollEvents()) {
            if (event.kind() == StandardWatchEventKinds.OVERFLOW) continue;   // events lost; rescan
            Path created = inbox.resolve((Path) event.context());
            System.out.println(event.kind().name() + ": " + created);
            if (created.toString().endsWith(".csv")) importOrders(created);
        }
        if (!key.reset()) break;                               // directory no longer accessible
    }
}
```

| Caveat | Detail |
| --- | --- |
| Not recursive | Register each subdirectory |
| Platform-dependent | Native on Linux; may poll elsewhere (delays) |
| Partial files | A "create" event may arrive before writing finishes; wait for stability or use a rename-into-place convention |
| Overflow | Events can be lost; rescan the directory |

### Key takeaways

- `WatchService` delivers directory change events.
- Always `reset()` keys and handle `OVERFLOW`.
- Guard against partially written files.

---

## 13.13 Working with Properties Files

`.properties` files store key-value configuration.

```properties
# shop.properties
shop.name=ShopSphere
shop.currency=EUR
shop.free-shipping-threshold=50.00
db.url=jdbc:postgresql://localhost:5432/shop
```

```java
Properties props = new Properties();
try (Reader reader = Files.newBufferedReader(Path.of("shop.properties"), StandardCharsets.UTF_8)) {
    props.load(reader);
}
String name = props.getProperty("shop.name");
BigDecimal threshold = new BigDecimal(props.getProperty("shop.free-shipping-threshold", "0"));

// From the classpath (src/main/resources)
try (InputStream in = Shop.class.getResourceAsStream("/shop.properties")) {
    props.load(in);       // InputStream: ISO-8859-1 by default (use a Reader for UTF-8)
}

props.setProperty("shop.currency", "USD");
try (Writer w = Files.newBufferedWriter(Path.of("shop-out.properties"))) {
    props.store(w, "Updated settings");
}

System.getProperty("user.home");          // JVM system properties (-Dkey=value)
System.getenv("DB_PASSWORD");             // environment variables
```

`Properties` extends `Hashtable<Object, Object>`; use `getProperty` and `setProperty` for string access. `ResourceBundle` uses properties files for localized messages (`messages_de.properties`). Spring Boot's `application.properties`/`.yaml` builds on this idea with profiles and type-safe binding.

### Key takeaways

- `Properties` loads and stores key-value configuration files.
- Load from files or the classpath; use a `Reader` for UTF-8.
- Keep secrets out of properties files (use environment variables or secret stores).

---

## Part 13 exercises

1. Read a 1 GB CSV with `Files.lines`, computing revenue per status without loading it all into memory.
2. Write a safe file writer that writes to a temp file and atomically moves it into place.
3. Build a directory watcher that imports new `.csv` files only after they've been unchanged for 2 seconds.
4. Serialize a record and a regular class; tamper with the bytes and observe which one rejects invalid data.

---

# Part 14: Java Memory Management and JVM Internals

**Learning objectives:** describe the JVM's architecture and class loading; understand runtime data areas (heap, stacks, metaspace); explain garbage collection and choose collectors; use reference types; diagnose leaks, `StackOverflowError` and `OutOfMemoryError`; tune and monitor the JVM; understand the JIT, the Java Memory Model and escape analysis.

## 14.1 JVM Architecture

```mermaid
flowchart TB
    CF[".class files / jars"] --> CLS
    subgraph JVM["JVM"]
        CLS["Class loader subsystem<br/>load → link (verify, prepare, resolve) → initialize"]
        subgraph RDA["Runtime data areas"]
            HEAP[("Heap<br/>objects, arrays")]
            META[("Metaspace<br/>class metadata")]
            subgraph PT["Per thread"]
                STK["JVM stack<br/>frames"]
                PC["PC register"]
                NSTK["Native stack"]
            end
        end
        subgraph EE["Execution engine"]
            INT[Interpreter]
            JIT["JIT compilers<br/>C1, C2"]
            GC[Garbage collector]
        end
        JNI["Native interface (JNI / FFM)"]
    end
    CLS --> RDA
    RDA <--> EE
    EE --> JNI --> NL[Native libraries]
```

| Subsystem | Role |
| --- | --- |
| Class loader | Finds, loads, verifies and initializes classes |
| Runtime data areas | Memory used while running |
| Execution engine | Interprets bytecode, JIT-compiles hot code, collects garbage |
| Native interface | Calls native code (JNI, Foreign Function & Memory API) |

### Key takeaways

- The JVM has three parts: class loading, runtime memory areas, execution engine.
- Execution mixes interpretation and JIT compilation; GC manages the heap.
- Native interfaces bridge to OS libraries.

---

## 14.2 Class Loading Mechanism

Classes are loaded **lazily**, on first active use, in three phases:

```mermaid
flowchart LR
    L["Loading<br/>find bytes, create Class object"] --> V["Verification<br/>bytecode is safe and valid"]
    V --> P["Preparation<br/>allocate static fields with defaults"]
    P --> R["Resolution<br/>symbolic refs → direct refs (often lazy)"]
    R --> I["Initialization<br/>run static initializers, assign static fields"]
    subgraph link["Linking"]
        V
        P
        R
    end
```

| Trigger for initialization | Example |
| --- | --- |
| `new` | `new Order()` |
| Static method call | `Order.create()` |
| Static field access (non-constant) | `Order.counter` |
| Reflection | `Class.forName("com.shop.Order")` |
| Subclass initialization | Initializes the superclass first |
| `main` class | At startup |

```java
class Config {
    static { System.out.println("Config initialized"); }      // runs once, on first use
    static final String NAME = "shop";                         // compile-time constant: inlined, no initialization
    static final Instant STARTED = Instant.now();               // accessing this triggers initialization
}
```

Initialization is thread-safe: the JVM guarantees static initializers run once, which is why the holder idiom works (section 12.13). An exception in a static initializer causes `ExceptionInInitializerError`, and later uses throw `NoClassDefFoundError`.

### Key takeaways

- Classes load lazily: loading, linking (verify, prepare, resolve), initialization.
- Static initializers run once, thread-safely, on first active use.
- Initialization failures surface as `ExceptionInInitializerError`/`NoClassDefFoundError`.

---

## 14.3 ClassLoader Hierarchy

```mermaid
flowchart TB
    BOOT["Bootstrap class loader<br/>(native) java.base: java.lang, java.util..."] --> PLAT["Platform class loader<br/>java.sql, java.net.http, other JDK modules"]
    PLAT --> APP["Application (system) class loader<br/>your classpath / module path"]
    APP --> CUSTOM["Custom class loaders<br/>plugins, app servers, Spring Boot's LaunchedClassLoader"]
```

### Parent delegation

When asked to load a class, a loader first **delegates to its parent**; it loads the class itself only if the parent can't.

```java
System.out.println(String.class.getClassLoader());               // null (bootstrap)
System.out.println(java.sql.Connection.class.getClassLoader());  // platform loader
System.out.println(Order.class.getClassLoader());                // app loader
```

| Why delegation | Effect |
| --- | --- |
| Security | Your code can't replace `java.lang.String` |
| Consistency | Core classes loaded once |

A class's identity is **its name + its class loader**: the same class loaded by two loaders gives two distinct types (`ClassCastException: Order cannot be cast to Order`), a classic issue in app servers and with hot reloading (Spring DevTools uses a restart class loader).

| Error | Meaning |
| --- | --- |
| `ClassNotFoundException` | Explicit loading (`Class.forName`) couldn't find the class |
| `NoClassDefFoundError` | Class existed at compile time but not at runtime (or failed to initialize) |

### Key takeaways

- Bootstrap → platform → application loaders, with parent-first delegation.
- Class identity includes the loader.
- `ClassNotFoundException` vs `NoClassDefFoundError` point to different classpath problems.

---

## 14.4 Bytecode Execution

The JVM is a **stack machine**: bytecode instructions push and pop values on each frame's operand stack.

```java
int lineTotal(int qty, int price) {
    int total = qty * price;
    return total + 5;      // shipping
}
```

```
0: iload_1        // push qty
1: iload_2        // push price
2: imul           // pop 2, push product
3: istore_3       // pop into local 'total'
4: iload_3        // push total
5: iconst_5       // push 5
6: iadd           // pop 2, push sum
7: ireturn
```

```mermaid
flowchart LR
    S0["[]"] -->|iload_1| S1["[3]"] -->|iload_2| S2["[3, 10]"] -->|imul| S3["[30]"] -->|istore_3| S4["[] total=30"] -->|iload_3, iconst_5| S5["[30, 5]"] -->|iadd| S6["[35]"]
```

| Instruction family | Examples |
| --- | --- |
| Load/store | `iload`, `aload`, `istore` |
| Arithmetic | `iadd`, `dmul`, `lcmp` |
| Object | `new`, `getfield`, `putfield` |
| Method calls | `invokevirtual`, `invokestatic`, `invokeinterface`, `invokespecial`, `invokedynamic` (lambdas, string concatenation) |
| Control | `if_icmpgt`, `goto`, `tableswitch` |

Execution starts in the **interpreter**; frequently executed methods are compiled to native code by the JIT (section 14.18).

### Key takeaways

- Bytecode runs on an operand stack per frame.
- `invokedynamic` powers lambdas and string concatenation.
- Interpretation starts execution; the JIT compiles hot code.

---

## 14.5 Runtime Data Areas

| Area | Shared? | Contents | Error when exhausted |
| --- | --- | --- | --- |
| **Heap** | All threads | Objects, arrays (and the string pool) | `OutOfMemoryError: Java heap space` |
| **Metaspace** | All threads | Class metadata, method bytecode, constant pools | `OutOfMemoryError: Metaspace` |
| Code cache | All threads | JIT-compiled native code | JIT stops compiling (warning) |
| **JVM stack** | Per thread | Frames: local variables, operand stack, return address | `StackOverflowError` |
| PC register | Per thread | Current instruction address | — |
| Native method stack | Per thread | Native code frames | — |
| Direct memory | All | `ByteBuffer.allocateDirect`, NIO buffers | `OutOfMemoryError: Direct buffer memory` |

```java
public class Demo {
    static List<Order> cache = new ArrayList<>();       // reference in class data (metaspace holds class info),
                                                        // the ArrayList object itself on the heap
    void handle(long id) {                              // frame on this thread's stack
        int qty = 3;                                    // primitive local: in the frame
        Order o = new Order(id);                        // reference in the frame, object on the heap
        cache.add(o);
    }
}
```

### Key takeaways

- Heap and metaspace are shared; stacks and PC registers are per thread.
- Each area has its own failure mode.
- Container memory must cover heap plus metaspace, stacks, code cache and direct memory.

---

## 14.6 Heap Memory

The heap stores all objects. Most collectors divide it into **generations**, based on the observation that **most objects die young**.

```mermaid
flowchart LR
    subgraph young["Young generation"]
        EDEN["Eden<br/>new objects"]
        S0["Survivor 0"]
        S1["Survivor 1"]
    end
    OLD["Old generation<br/>long-lived objects"]
    EDEN -->|"survive minor GC"| S0
    S0 <-->|"copy between survivors"| S1
    S1 -->|"after N GCs (tenuring)"| OLD
```

| Region | Holds | Collected by |
| --- | --- | --- |
| Eden | Newly allocated objects | Minor (young) GC: frequent, fast |
| Survivor spaces | Objects that survived recent minor GCs | Minor GC |
| Old (tenured) | Objects that survived many GCs, large objects | Major/mixed/full GC |

G1 divides the heap into equal-sized **regions** assigned dynamically to eden, survivor, old and humongous roles; ZGC is region-based too and generational since Java 21.

### Sizing

```bash
java -Xms512m -Xmx2g -jar app.jar                 # initial and maximum heap
java -XX:MaxRAMPercentage=75 -jar app.jar          # % of container/machine memory (containers)
```

Allocation itself is very fast: each thread has a **TLAB** (thread-local allocation buffer) in eden, so allocating an object is usually just a pointer bump.

### Key takeaways

- All objects live on the heap, split into young (eden, survivors) and old generations.
- Most objects die young, so young collections are cheap and frequent.
- Size the heap with `-Xmx` or `MaxRAMPercentage` in containers.

---

## 14.7 Stack Memory

Each thread has its own stack of **frames**, one per active method call.

```mermaid
flowchart TB
    subgraph stack["Thread 'main' stack (top = current)"]
        F3["frame: calculateTax(total)<br/>locals: total, rate · operand stack"]
        F2["frame: checkout(cart)<br/>locals: cart, total, order(ref)"]
        F1["frame: main(args)<br/>locals: args, cart(ref)"]
    end
    F2 -.->|order ref| H[("Heap: Order object")]
    F1 -.->|cart ref| H2[("Heap: Cart object")]
```

| Stack | Heap |
| --- | --- |
| Per thread | Shared by all threads |
| Frames with locals, parameters, return addresses | Objects |
| Allocated/freed automatically with method calls (LIFO) | Freed by GC |
| Small (default ~512 KB–1 MB for platform threads; `-Xss`) | Large |
| No synchronization needed | Shared access needs synchronization |
| `StackOverflowError` | `OutOfMemoryError` |

Local primitives live entirely in the frame; local references live in the frame but point to heap objects. Virtual threads keep their stack frames on the heap when unmounted, which is why they're cheap.

### Key takeaways

- Each thread has a stack of frames for method calls; frames vanish on return.
- Locals and references live on the stack; objects on the heap.
- Deep recursion exhausts the stack (`StackOverflowError`).

---

## 14.8 Metaspace

**Metaspace** (Java 8+, replacing PermGen) stores class metadata in native memory: class structures, method bytecode, constant pools, annotations.

| | PermGen (≤ Java 7) | Metaspace (Java 8+) |
| --- | --- | --- |
| Location | Fixed part of the heap | Native memory |
| Default size | Fixed, often too small | Grows as needed (bounded by `-XX:MaxMetaspaceSize` if set) |
| Typical error | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace` |

Metaspace grows with the number of loaded classes: frameworks generating proxies (Spring, Hibernate), many dependencies, dynamic scripting. Classes are unloaded only when their **class loader** becomes unreachable, so class loader leaks (redeploying web apps, hot reloading) are the classic cause of metaspace exhaustion.

```bash
java -XX:MaxMetaspaceSize=256m -jar app.jar
jcmd <pid> VM.metaspace          # metaspace usage report
```

### Key takeaways

- Metaspace holds class metadata in native memory and grows dynamically.
- Its size depends on the number of loaded classes.
- Leaked class loaders prevent class unloading and exhaust metaspace.

---

## 14.9 Garbage Collection

The **garbage collector** reclaims memory of objects that are no longer **reachable** from **GC roots**.

```mermaid
flowchart LR
    subgraph roots["GC roots"]
        R1[Thread stacks: local variables]
        R2[Static fields]
        R3[JNI references]
    end
    R1 --> A[Order]
    A --> B[Customer]
    R2 --> C[Cache]
    C --> D[Product]
    E[Old Cart] --> F[Old Product]
    style E stroke-dasharray: 5 5
    style F stroke-dasharray: 5 5
```

`Old Cart` and `Old Product` reference each other or nothing reachable: they're **garbage**, even with references between them (no reference counting).

### Core algorithms

| Phase/technique | Meaning |
| --- | --- |
| Mark | Traverse from roots, marking reachable objects |
| Sweep | Free unmarked memory |
| Compact | Move live objects together to avoid fragmentation |
| Copy | Copy live objects to another space (young generation), leaving dead ones behind |
| Generational | Collect the young generation often, the old rarely |
| Concurrent | Do most marking/compaction while application threads run |
| Stop-the-world (STW) pause | Application threads halted for some GC phases |

GC trades **throughput** (total work done), **latency** (pause times) and **footprint** (memory overhead). Collectors (section 14.10) choose different balances.

### Key takeaways

- Objects unreachable from GC roots are garbage, even if they reference each other.
- Collectors mark, sweep, compact or copy, mostly generationally and concurrently.
- GC balances throughput, latency and memory footprint.

---

## 14.10 Garbage Collector Types

| Collector | Flag | Design | Best for |
| --- | --- | --- | --- |
| **G1** (default) | `-XX:+UseG1GC` | Region-based, generational, mostly concurrent marking, pause-time target (`-XX:MaxGCPauseMillis=200`) | General-purpose servers |
| **ZGC** | `-XX:+UseZGC` | Concurrent, region-based, generational (Java 21+, only mode since 24), sub-millisecond pauses | Large heaps, low latency |
| Shenandoah | `-XX:+UseShenandoahGC` | Concurrent compaction, low pauses (generational mode added recently) | Low latency (in many OpenJDK builds) |
| Parallel | `-XX:+UseParallelGC` | Multi-threaded STW, maximum throughput | Batch jobs where pauses don't matter |
| Serial | `-XX:+UseSerialGC` | Single-threaded STW | Tiny heaps, single-CPU containers |
| Epsilon | `-XX:+UseEpsilonGC` | No collection at all | Testing, very short-lived jobs |

```mermaid
quadrantChart
    title Collector trade-offs (qualitative)
    x-axis Low throughput --> High throughput
    y-axis Long pauses --> Short pauses
    quadrant-1 Balanced
    quadrant-2 Latency-focused
    quadrant-3 Simple
    quadrant-4 Throughput-focused
    Serial: [0.25, 0.2]
    Parallel: [0.85, 0.15]
    G1: [0.7, 0.6]
    ZGC: [0.6, 0.92]
    Shenandoah: [0.55, 0.88]
```

The JVM picks G1 by default on server-class machines; Java 27 makes G1 the default in **all** environments (previously small machines got Serial). Start with the default, measure with GC logs, and switch to ZGC when pause times matter on large heaps.

### Key takeaways

- G1 is the default balanced collector; ZGC and Shenandoah target very low pauses; Parallel maximizes throughput.
- Choose based on measured latency and throughput needs.
- Java 27 uses G1 by default everywhere.

---

## 14.11 Minor, Major, and Full GC

| GC event | Collects | Typical cost |
| --- | --- | --- |
| **Minor (young) GC** | Young generation (eden + survivors) | Short STW pause (ms), frequent |
| **Major / old GC** | Old generation (in G1: concurrent marking + **mixed** collections of young + some old regions) | Mostly concurrent; short pauses |
| **Full GC** | Entire heap (and often metaspace), compacting | Long STW pause; a sign of trouble in G1/ZGC |

```mermaid
sequenceDiagram
    participant App as Application threads
    participant GC as G1
    App->>GC: eden full
    GC->>App: pause (young GC, ~10 ms)
    Note over GC: live objects → survivor/old
    App->>App: run
    Note over GC: old occupancy > threshold → concurrent marking (app keeps running)
    GC->>App: short pauses: remark, cleanup
    GC->>App: mixed GCs reclaim old regions
    Note over GC: if allocation outpaces collection → Full GC (long pause)
```

### Reading GC logs

```bash
java -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar
```

```
[12.345s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 512M->128M(1024M) 8.123ms
[98.765s][info][gc] GC(97) Pause Full (G1 Compaction Pause) 1010M->980M(1024M) 2345.678ms   ← trouble
```

Frequent full GCs with little memory reclaimed mean the heap is too small or there's a leak.

### Key takeaways

- Minor GCs collect young objects quickly and often.
- Old-generation collection in G1 is mostly concurrent (mixed GCs).
- Full GCs are long STW pauses that signal undersized heaps or leaks; enable GC logging.

---

## 14.12 Strong, Weak, Soft, and Phantom References

| Reference type | Collected when | Use |
| --- | --- | --- |
| **Strong** (normal) | Never while reachable | Everyday references |
| **Soft** (`SoftReference`) | Only when memory is low | Memory-sensitive caches (use with care) |
| **Weak** (`WeakReference`) | At the next GC if only weakly reachable | Canonicalizing maps, metadata keyed by objects (`WeakHashMap`) |
| **Phantom** (`PhantomReference`) | After finalization; `get()` always null | Post-mortem cleanup (`Cleaner`) |

```java
Product product = new Product("MUG-1", "Mug", 12.90, 5);     // strong
WeakReference<Product> weak = new WeakReference<>(product);
product = null;                                              // only the weak reference remains
System.gc();                                                 // hint only
System.out.println(weak.get());                              // probably null

// Metadata attached to objects without preventing their collection
Map<Order, AuditInfo> audit = new WeakHashMap<>();           // entries vanish when the Order key is collected

// Cleaner (Java 9): replacement for finalize()
private static final Cleaner CLEANER = Cleaner.create();
class NativeBuffer implements AutoCloseable {
    private final Cleaner.Cleanable cleanable;
    NativeBuffer(long address) {
        this.cleanable = CLEANER.register(this, () -> freeNative(address));   // must not capture 'this'
    }
    @Override public void close() { cleanable.clean(); }    // explicit close; Cleaner is the safety net
}
```

Soft references for caches are unpredictable (eviction depends on GC heuristics); prefer a real cache with size limits (Caffeine).

### Key takeaways

- Strong references keep objects alive; weak, soft and phantom references let GC reclaim them.
- `WeakHashMap` and `Cleaner` are the practical uses.
- Use bounded caches instead of soft references.

---

## 14.13 Memory Leaks

A Java **memory leak** is an object that's no longer needed but still **reachable**, so the GC can't free it.

| Cause | Example | Fix |
| --- | --- | --- |
| Unbounded static collections/caches | `static Map<String, Report> CACHE` growing forever | Bounded cache (Caffeine) with eviction |
| Listeners never removed | Registering per request without unregistering | Unregister; weak listeners |
| `ThreadLocal` in pooled threads | Values survive across requests | `remove()` in `finally` |
| Unclosed resources | Streams, connections, statements | try-with-resources |
| Mutable keys in hash collections | Key's hash changes → unreachable entry | Immutable keys |
| Inner class holding outer instance | Long-lived anonymous listener keeps a big outer object alive | Static nested classes |
| Class loader leaks | Redeployments keep old classes | Clean up threads/drivers/ThreadLocals on undeploy |

```java
// Leak: request-scoped data in a static map
public class SessionTracker {
    private static final Map<String, List<Event>> EVENTS = new HashMap<>();   // never cleaned
    public static void track(String sessionId, Event e) {
        EVENTS.computeIfAbsent(sessionId, k -> new ArrayList<>()).add(e);
    }
}

// ThreadLocal hygiene
private static final ThreadLocal<RequestContext> CTX = new ThreadLocal<>();
void handle(Request r) {
    CTX.set(new RequestContext(r));
    try { process(); } finally { CTX.remove(); }    // essential with thread pools
}
```

### Finding leaks

1. Watch the heap after GC over time (rising baseline = leak).
2. Take heap dumps: `jcmd <pid> GC.heap_dump /tmp/heap.hprof` (or `-XX:+HeapDumpOnOutOfMemoryError`).
3. Analyze with Eclipse MAT or VisualVM: dominator tree, "path to GC roots" of the biggest retained objects.

### Key takeaways

- Leaks are unwanted references keeping objects reachable.
- Common causes: unbounded caches, listeners, ThreadLocals, unclosed resources.
- Diagnose with heap-after-GC trends and heap dump analysis.

---

## 14.14 StackOverflowError

Thrown when a thread's stack has no room for another frame, almost always due to **unbounded or very deep recursion**.

```java
static int depth(Category c) {
    return 1 + depth(c.parent());      // missing base case → StackOverflowError
}

// Accidental recursion in toString/equals between bidirectional relationships
class Order { Customer customer; public String toString() { return "Order(" + customer + ")"; } }
class Customer { List<Order> orders; public String toString() { return "Customer(" + orders + ")"; } }
```

| Fix | Detail |
| --- | --- |
| Add/verify base cases | Every recursion needs termination |
| Convert to iteration | Explicit `Deque` stack for tree traversal |
| Break cycles in `toString`/`equals`/JSON | Print IDs, not whole related objects |
| Increase stack size (last resort) | `-Xss2m` or `new Thread(group, task, name, stackSize)` |

```java
// Iterative tree traversal with an explicit stack
static int countNodes(Category root) {
    int count = 0;
    Deque<Category> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        Category c = stack.pop();
        count++;
        c.children().forEach(stack::push);
    }
    return count;
}
```

The stack trace shows the repeating frames that identify the recursion.

### Key takeaways

- `StackOverflowError` means the thread's stack is exhausted, usually by runaway recursion.
- Fix the recursion (base case, iteration, breaking cycles) rather than enlarging stacks.
- Bidirectional `toString`/`equals` are a common hidden cause.

---

## 14.15 OutOfMemoryError

| Message | Meaning | Typical fix |
| --- | --- | --- |
| `Java heap space` | Heap full of live objects | Fix leaks, process data in chunks, increase `-Xmx` |
| `GC overhead limit exceeded` | Spending almost all time in GC, reclaiming little | Same as above |
| `Metaspace` | Too many classes / class loader leak | Fix leaks, raise `MaxMetaspaceSize` |
| `Direct buffer memory` | NIO direct buffers exhausted | Release buffers, raise `-XX:MaxDirectMemorySize` |
| `unable to create native thread` | OS thread limit or native memory exhausted | Fewer threads (use pools/virtual threads), raise limits |
| `Requested array size exceeds VM limit` | Array too large | Redesign |
| Container `OOMKilled` (no Java error) | Process exceeded the container limit (heap + non-heap) | Lower heap percentage, raise limit (see the Kubernetes guide) |

```bash
# Production essentials
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps \
     -XX:+ExitOnOutOfMemoryError \
     -Xlog:gc*:file=/logs/gc.log -jar app.jar
```

```java
// Classic cause: loading everything at once
List<Order> all = orderRepository.findAll();          // millions of rows → OOM
// Fix: stream/paginate
try (Stream<Order> orders = orderRepository.streamAll()) {
    orders.forEach(this::export);
}
```

After an `OutOfMemoryError` the JVM may be in an inconsistent state; exit and restart (`ExitOnOutOfMemoryError`) rather than trying to continue.

### Key takeaways

- The OOM message identifies the exhausted area.
- Capture heap dumps on OOM and exit so the platform restarts the process.
- Most heap OOMs come from leaks or loading too much data at once.

---

## 14.16 JVM Tuning Basics

Tune only after **measuring**; defaults are good for most applications.

| Goal | Settings |
| --- | --- |
| Heap size | `-Xms`, `-Xmx`, or `-XX:InitialRAMPercentage`/`-XX:MaxRAMPercentage` in containers |
| Collector | `-XX:+UseG1GC` (default), `-XX:+UseZGC` for low latency |
| Pause target (G1) | `-XX:MaxGCPauseMillis=100` |
| Diagnostics | `-Xlog:gc*`, `-XX:+HeapDumpOnOutOfMemoryError`, `-XX:+ExitOnOutOfMemoryError` |
| Thread stack size | `-Xss` |
| Startup | Class Data Sharing / AOT cache (Java 24+), CRaC (some distributions) |
| Memory footprint | Compact object headers (`-XX:+UseCompactObjectHeaders`, opt-in in 25, default in 27) |

### Process

```mermaid
flowchart LR
    G["Define goals<br/>latency p99, throughput, memory"] --> M["Measure<br/>GC logs, JFR, metrics"]
    M --> H["Hypothesis<br/>e.g. heap too small"]
    H --> C["Change one setting"]
    C --> V["Re-measure under realistic load"]
    V --> M
```

| Container rule | Why |
| --- | --- |
| Use percentages, not `-Xmx` | Follows container limits |
| Leave 25–40% for non-heap | Metaspace, threads, code cache, direct buffers |
| Set CPU requests realistically | GC and JIT thread counts derive from available CPUs |

Many performance problems are application issues (N+1 queries, excessive allocation, contention), not JVM settings.

### Key takeaways

- Measure first, change one thing at a time, re-measure.
- Heap sizing, collector choice and diagnostic flags cover most tuning.
- In containers, size the heap as a percentage and leave room for non-heap memory.

---

## 14.17 JVM Monitoring Tools

| Tool | What it does |
| --- | --- |
| `jps` | List running JVMs |
| `jcmd <pid> help` | Swiss-army knife: `Thread.print`, `GC.heap_info`, `GC.heap_dump`, `VM.flags`, `VM.native_memory`, `JFR.start` |
| `jstat -gcutil <pid> 1s` | Live GC statistics |
| `jstack <pid>` | Thread dump (same as `jcmd Thread.print`) |
| `jmap -histo <pid>` | Object histogram |
| **JDK Flight Recorder (JFR)** | Low-overhead production profiling: CPU, allocation, locks, GC, I/O events |
| **JDK Mission Control (JMC)** | Analyze JFR recordings |
| VisualVM | GUI monitoring, sampling profiler, heap dump analysis |
| Eclipse MAT | Heap dump analysis (leaks, dominators) |
| async-profiler | CPU/allocation flame graphs |
| Micrometer + Prometheus/Grafana | JVM metrics in production (see the observability guide) |

```bash
jcmd 12345 JFR.start duration=120s filename=/tmp/checkout.jfr settings=profile
jcmd 12345 GC.heap_info
jcmd 12345 Thread.print > threads.txt
jstat -gcutil 12345 1000 10
```

JFR is built in and cheap enough (typically ~1% overhead) to run continuously in production, giving you data when incidents happen.

### Key takeaways

- `jcmd` covers thread dumps, heap dumps, flags and JFR control.
- JFR + JMC is the primary production profiling toolset.
- Export JVM metrics continuously with Micrometer.

---

## 14.18 JIT Compiler

The **Just-In-Time compiler** compiles frequently executed bytecode to optimized native machine code at runtime.

```mermaid
flowchart LR
    BC[Bytecode] --> L0["Level 0<br/>Interpreter<br/>(collects profiles)"]
    L0 -->|"hot (invocation/loop counters)"| C1["C1 compiler<br/>quick, light optimization"]
    C1 -->|"very hot, profiled"| C2["C2 compiler<br/>aggressive optimization"]
    C2 -.->|"assumption broken<br/>(new subclass loaded)"| DEOPT[Deoptimize → interpreter]
```

| Optimization | Effect |
| --- | --- |
| **Inlining** | Replaces calls with the method body (the "mother of all optimizations") |
| Escape analysis | Avoids allocations for non-escaping objects (section 14.20) |
| Loop unrolling, range-check elimination | Faster loops |
| Devirtualization | Calls on interfaces with one observed implementation become direct |
| Dead code elimination, constant folding | Less work |
| Intrinsics | Special CPU instructions for `Math`, `String`, `System.arraycopy`, crypto |

### Consequences

- **Warm-up:** code is slow at first and fast after compilation. Benchmarks must warm up (use **JMH**).
- **Speculative optimizations** rely on observed behavior; changes trigger deoptimization.
- Startup-sensitive apps use AOT caches (Project Leyden, Java 24+), CRaC, or GraalVM native images.

```bash
java -XX:+PrintCompilation -jar app.jar | head      # watch methods being compiled
```

### Key takeaways

- The JIT compiles hot code with tiered compilers (C1 then C2) using runtime profiles.
- Inlining, escape analysis and devirtualization make idiomatic Java fast.
- Account for warm-up; benchmark with JMH.

---

## 14.19 Java Memory Model (JMM)

The **Java Memory Model** defines when writes by one thread are **guaranteed visible** to other threads. Without proper synchronization, compilers and CPUs may reorder operations and threads may see stale values.

### Happens-before

If action A **happens-before** B, then A's effects are visible to B.

| Rule | Happens-before relationship |
| --- | --- |
| Program order | Each action in a thread happens-before later actions in that thread |
| Monitor lock | Unlocking a monitor happens-before every later lock of the same monitor |
| `volatile` | A write to a volatile field happens-before every later read of it |
| Thread start | `thread.start()` happens-before actions in the started thread |
| Thread join | All actions in a thread happen-before another thread returns from `join()` on it |
| Final fields | Values assigned in a constructor are visible to any thread that obtains the reference after construction (if `this` didn't escape) |
| Transitivity | A hb B and B hb C ⇒ A hb C |
| Concurrency utilities | e.g. putting into a `BlockingQueue` happens-before taking it; `Future` completion happens-before `get()` returns |

```mermaid
sequenceDiagram
    participant W as Writer thread
    participant V as volatile ready
    participant R as Reader thread
    W->>W: data = 42 (plain write)
    W->>V: ready = true (volatile write)
    R->>V: reads ready == true (volatile read)
    R->>R: reads data → guaranteed 42 (happens-before via volatile)
```

```java
class Publisher {
    int data;                     // plain field
    volatile boolean ready;       // publication flag

    void publish() { data = 42; ready = true; }
    void consume() { if (ready) System.out.println(data); }   // always 42 if ready is true
}
```

Without `volatile`, the reader might see `ready == true` but `data == 0`, or never see `ready` change at all.

### Data races

A **data race** is two threads accessing the same variable, at least one writing, without a happens-before ordering. Programs free of data races behave as if sequentially consistent (the JMM's key guarantee); racy programs can behave in surprising ways.

### Key takeaways

- The JMM defines visibility and ordering between threads through happens-before.
- Locks, volatile, thread start/join, final fields and concurrency utilities create happens-before edges.
- Avoid data races; then programs behave sequentially consistently.

---

## 14.20 Escape Analysis and Object Allocation

**Escape analysis** (in C2) determines whether an object can be accessed outside the method or thread that created it.

| Escape state | Meaning | Optimization |
| --- | --- | --- |
| No escape | Object used only inside the compiled method (after inlining) | **Scalar replacement**: fields become local variables; no heap allocation |
| Arg escape | Passed to callees but not stored globally | Lock elision |
| Global escape | Stored in a field, returned, or shared | Normal heap allocation |

```java
double distance(double x1, double y1, double x2, double y2) {
    Point a = new Point(x1, y1);          // doesn't escape: after inlining, may never be allocated
    Point b = new Point(x2, y2);
    return a.distanceTo(b);
}

String describe(Order o) {
    StringBuilder sb = new StringBuilder();       // local, unshared: candidate for optimization
    sb.append(o.id()).append(':').append(o.total());
    return sb.toString();                          // the String escapes; the builder may not
}
```

### Allocation in practice

| Fact | Implication |
| --- | --- |
| Allocation in TLABs is a pointer bump | Allocating short-lived objects is cheap |
| Young GC cost depends on **live** objects, not dead ones | Many short-lived objects are fine |
| Escape analysis can remove allocations entirely | Small value objects (records) in hot loops can be free |
| Optimization depends on inlining | Huge methods or megamorphic calls defeat it |

Write clear code with small objects and records; optimize allocation only when a profiler (JFR allocation profiling) shows it matters. Project Valhalla (value classes, previewing toward future releases) aims to make such objects flat and identity-free by design.

### Key takeaways

- Escape analysis can eliminate allocations of non-escaping objects (scalar replacement) and locks.
- Short-lived allocations are cheap thanks to TLABs and generational GC.
- Prefer clarity; optimize allocations only with profiling evidence.

---

## Part 14 exercises

1. Write a program with a deliberate leak (static map), run it with a small heap, capture the heap dump on OOM, and find the leak in Eclipse MAT.
2. Run the same service with G1 and ZGC under load; compare p99 latency and GC logs.
3. Use `jcmd` to take thread dumps of a deadlocked program and identify the lock cycle.
4. Write a JMH benchmark showing JIT warm-up effects and the cost of autoboxing in a loop.
5. Demonstrate a visibility bug with a non-volatile flag, then fix it.

---

# Part 15: Advanced Core Java Concepts

**Learning objectives:** inspect and invoke code with reflection; create and process annotations; use enums and all nested class forms; apply functional programming and immutability; copy objects safely; create dynamic proxies; use regular expressions, `BigDecimal`, `BigInteger`, `UUID` and `java.time` in depth; access databases with JDBC, transactions and connection pools.

## 15.1 Reflection API

**Reflection** lets a program inspect and use classes, methods, fields and constructors at runtime. Frameworks (Spring, Hibernate, Jackson, JUnit) are built on it.

```java
Class<?> clazz = Class.forName("com.shop.Product");          // or Product.class / obj.getClass()

System.out.println(clazz.getSimpleName());
for (Field f : clazz.getDeclaredFields()) {
    System.out.println(Modifier.toString(f.getModifiers()) + " " + f.getType().getSimpleName() + " " + f.getName());
}

Constructor<?> ctor = clazz.getConstructor(String.class, String.class, double.class, int.class);
Object product = ctor.newInstance("MUG-1", "Mug", 12.90, 5);

Method isAvailable = clazz.getMethod("isAvailable");
boolean available = (boolean) isAvailable.invoke(product);

Field price = clazz.getDeclaredField("price");
price.setAccessible(true);                                    // bypass private (subject to module rules)
price.set(product, 9.90);

// Records
for (RecordComponent rc : OrderLine.class.getRecordComponents()) {
    System.out.println(rc.getName() + " = " + rc.getAccessor().invoke(line));
}
```

| Class | Represents |
| --- | --- |
| `Class<T>` | A type |
| `Field`, `Method`, `Constructor` | Members |
| `Modifier` | Decode modifier flags |
| `Parameter`, `RecordComponent`, `Array` | Parameters, record components, arrays |
| `MethodHandles` (java.lang.invoke) | Faster, typed alternative for invoking members |

| Cost | Detail |
| --- | --- |
| Performance | Slower than direct calls (improved via method handles internally since Java 18) |
| Safety | No compile-time checks; errors at runtime |
| Encapsulation | `setAccessible` breaks it; strong encapsulation (Java 17) blocks access to JDK internals; Java 26 warns on mutating `final` fields via reflection |
| Maintainability | Refactoring tools miss string-based names |

Use reflection for frameworks and tooling, not ordinary application logic.

### Key takeaways

- Reflection inspects and manipulates types at runtime through `Class`, `Field`, `Method`, `Constructor`.
- Frameworks depend on it; application code rarely should.
- It's slower, unchecked and constrained by module encapsulation.

---

## 15.2 Annotations

**Annotations** attach metadata to code elements. They don't change behavior by themselves; the compiler, tools or frameworks interpret them.

```java
@Entity                                         // JPA: map to a table
@Table(name = "orders")
public class Order {
    @Id @GeneratedValue private Long id;
    @NotNull @Size(max = 254) private String email;  // Bean Validation
    @Deprecated(since = "2.0", forRemoval = true)
    public BigDecimal legacyTotal() { return null; }
}

@RestController                                 // Spring
class OrderController {
    @GetMapping("/orders/{id}") OrderDto get(@PathVariable long id) { ... }
}
```

| Processed by | Example | When |
| --- | --- | --- |
| Compiler | `@Override`, `@FunctionalInterface`, `@SuppressWarnings` | Compile time |
| Annotation processors | Lombok, MapStruct, JPA metamodel | Compile time (generate code) |
| Frameworks via reflection | Spring, JPA, JUnit, Jackson | Runtime |

Annotations can be placed on classes, methods, fields, parameters, local variables, packages, modules, type uses (`List<@NonNull String>`) and record components.

### Key takeaways

- Annotations are metadata read by compilers, processors or frameworks.
- They power declarative programming in Spring, JPA, validation and testing.
- They can target many program elements, including type uses.

---

## 15.3 Built-in Annotations

| Annotation | Purpose |
| --- | --- |
| `@Override` | Verify a method overrides a supertype method |
| `@Deprecated(since, forRemoval)` | Mark obsolete APIs; compiler warnings for users |
| `@SuppressWarnings("unchecked")` | Silence specific warnings (narrowest scope possible) |
| `@FunctionalInterface` | Verify exactly one abstract method |
| `@SafeVarargs` | Assert a generic varargs method is safe |
| `@Serial` (Java 14) | Mark serialization members for checking |

### Meta-annotations (annotations for annotations)

| Meta-annotation | Purpose |
| --- | --- |
| `@Retention` | `SOURCE` (discarded), `CLASS` (in bytecode, default), `RUNTIME` (readable via reflection) |
| `@Target` | Allowed element types (`TYPE`, `METHOD`, `FIELD`, `PARAMETER`, `TYPE_USE`...) |
| `@Documented` | Appear in Javadoc |
| `@Inherited` | Class annotations inherited by subclasses |
| `@Repeatable` | Allow repeating the annotation |

```java
@SuppressWarnings("unchecked")
List<String> names = (List<String>) rawObject;     // narrowest possible scope: the declaration
```

### Key takeaways

- `@Override`, `@Deprecated`, `@SuppressWarnings`, `@FunctionalInterface`, `@SafeVarargs` help the compiler help you.
- Meta-annotations define retention, targets, inheritance and repeatability.
- Suppress warnings as narrowly as possible.

---

## 15.4 Custom Annotations

```java
@Retention(RetentionPolicy.RUNTIME)                 // needed for reflection at runtime
@Target(ElementType.METHOD)
@Documented
public @interface Audited {
    String action();                                // element (required)
    Level level() default Level.INFO;               // element with default
    enum Level { INFO, WARN }
}

public class OrderService {
    @Audited(action = "ORDER_CANCELLED", level = Audited.Level.WARN)
    public void cancel(long orderId) { /* ... */ }
}

// A tiny processor using reflection
public final class AuditRunner {
    public static void invoke(Object target, String methodName, Object... args) throws Exception {
        Method m = Arrays.stream(target.getClass().getMethods())
                .filter(x -> x.getName().equals(methodName)).findFirst().orElseThrow();
        Audited audited = m.getAnnotation(Audited.class);
        if (audited != null) {
            System.out.printf("[%s] %s args=%s%n", audited.level(), audited.action(), Arrays.toString(args));
        }
        m.invoke(target, args);
    }
}
```

| Element types allowed | Primitives, `String`, `Class`, enums, other annotations, and arrays of these |
| --- | --- |
| Special element | `value()` can be set without its name: `@Tag("fast")` |

In real applications, annotations like `@Audited` are processed by AOP (Spring aspects) or dynamic proxies (section 15.13), so callers don't need special invocation code. Compile-time processing uses the annotation processing API (`javax.annotation.processing`).

### Key takeaways

- Declare annotations with `@interface`, choosing retention and targets.
- Elements may have defaults; `value` has shorthand syntax.
- Process them at runtime with reflection/AOP or at compile time with processors.

---

## 15.5 Enum Types

An **enum** is a type with a fixed set of named constants. Enums are full classes: they can have fields, constructors, methods and implement interfaces.

```java
public enum OrderStatus {
    PENDING("Waiting for payment") {
        @Override public boolean canTransitionTo(OrderStatus next) { return next == PAID || next == CANCELLED; }
    },
    PAID("Paid") {
        @Override public boolean canTransitionTo(OrderStatus next) { return next == SHIPPED || next == CANCELLED; }
    },
    SHIPPED("On the way") {
        @Override public boolean canTransitionTo(OrderStatus next) { return next == DELIVERED; }
    },
    DELIVERED("Delivered"),
    CANCELLED("Cancelled");

    private final String label;

    OrderStatus(String label) { this.label = label; }       // constructors are implicitly private

    public String label() { return label; }
    public boolean canTransitionTo(OrderStatus next) { return false; }   // default: terminal states
}

OrderStatus s = OrderStatus.valueOf("PAID");             // from a name (IllegalArgumentException if unknown)
s.name();                                                // "PAID"
s.ordinal();                                             // 1 (don't persist ordinals!)
OrderStatus[] all = OrderStatus.values();
s.canTransitionTo(OrderStatus.SHIPPED);                  // true
```

```java
EnumMap<OrderStatus, Long> countByStatus = new EnumMap<>(OrderStatus.class);   // array-backed, fast
EnumSet<OrderStatus> open = EnumSet.of(OrderStatus.PENDING, OrderStatus.PAID);
EnumSet<OrderStatus> closed = EnumSet.complementOf(open);
```

| Property | Detail |
| --- | --- |
| Singletons | Each constant is one instance; compare with `==` |
| Type-safe | No invalid values (unlike `int` constants) |
| Switch | Works with classic and arrow switches, exhaustive in expressions |
| Serialization | By name, safely |
| Singleton pattern | A single-element enum is the simplest robust singleton |

Persist enums by **name** (e.g. JPA `@Enumerated(EnumType.STRING)`), never by ordinal: reordering constants would corrupt data.

### Key takeaways

- Enums are type-safe constant sets with fields, methods and constant-specific behavior.
- Use `EnumMap` and `EnumSet` for enum-keyed data.
- Compare with `==`; persist by name, not ordinal.

---

## 15.6 Nested and Inner Classes

| Kind | Declared | Has outer instance? | Typical use |
| --- | --- | --- | --- |
| **Static nested class** | `static class X` inside a class | No | Helpers tightly related to the outer class (builders, entries, DTOs) |
| **Inner class** (non-static) | `class X` inside a class | Yes (`Outer.this`) | Objects that need the outer object's state (iterators) |
| Local class | Inside a method | Captures effectively final locals (and outer instance if non-static context) | Section 15.8 |
| Anonymous class | Expression `new Type() { ... }` | Same as local | Section 15.7 |

```java
public class Order {
    private final List<Line> lines = new ArrayList<>();
    private final String currency = "EUR";

    public static class Builder {                          // static nested: no Order instance needed
        private final List<Line> lines = new ArrayList<>();
        public Builder line(String sku, int qty) { lines.add(new Line(sku, qty)); return this; }
        public Order build() { Order o = new Order(); o.lines.addAll(lines); return o; }
    }

    public record Line(String sku, int qty) { }            // nested records are implicitly static

    public class Summary {                                 // inner: tied to an Order instance
        public String describe() {
            return lines.size() + " lines in " + currency;  // accesses outer fields directly
        }
    }
}

Order order = new Order.Builder().line("MUG-1", 2).build();
Order.Summary summary = order.new Summary();               // inner instances need an outer instance
```

**Memory pitfall:** every inner class instance holds a hidden reference to its outer instance. A long-lived inner object (listener, task) keeps the whole outer object alive. Prefer `static` nested classes unless you need the outer instance.

### Key takeaways

- Static nested classes are independent; inner classes are bound to an outer instance.
- Nested records, enums and interfaces are implicitly static.
- Default to static nested classes to avoid hidden references and leaks.

---

## 15.7 Anonymous Classes

An **anonymous class** declares and instantiates a one-off class in a single expression.

```java
Comparator<Product> byStockThenName = new Comparator<>() {
    @Override
    public int compare(Product a, Product b) {
        int c = Integer.compare(a.stock(), b.stock());
        return c != 0 ? c : a.name().compareTo(b.name());
    }
};

TimerTask reminder = new TimerTask() {          // abstract class: lambdas can't implement these
    private int runs = 0;                       // anonymous classes can have state
    @Override public void run() {
        if (++runs > 3) cancel();
        System.out.println("Reminder " + runs);
    }
};
```

| Anonymous class | Lambda |
| --- | --- |
| Can extend classes (including abstract) or implement any interface | Only functional interfaces |
| Can have fields and multiple methods | Single function, no state |
| `this` = the anonymous instance | `this` = enclosing instance |
| Creates a separate `.class` file (`Outer$1.class`) | Uses `invokedynamic` |

Use lambdas for functional interfaces; anonymous classes only when you need state, several methods or an abstract superclass.

### Key takeaways

- Anonymous classes define and instantiate a class inline.
- They can extend abstract classes and hold state, unlike lambdas.
- Prefer lambdas for single-method interfaces.

---

## 15.8 Local Classes

A **local class** is declared inside a block (usually a method) and is visible only there. Local records, enums and interfaces are also allowed (Java 16+).

```java
public Map<String, BigDecimal> revenueByCategory(List<Order> orders) {
    record CategoryAmount(String category, BigDecimal amount) { }     // local record: a named tuple

    return orders.stream()
            .flatMap(o -> o.lines().stream())
            .map(l -> new CategoryAmount(l.category(), l.total()))
            .collect(Collectors.groupingBy(CategoryAmount::category,
                    Collectors.reducing(BigDecimal.ZERO, CategoryAmount::amount, BigDecimal::add)));
}

void validateAll(List<Order> orders, BigDecimal maxTotal) {
    class Validator {                                    // local class capturing maxTotal (effectively final)
        boolean valid(Order o) { return o.total().compareTo(maxTotal) <= 0; }
    }
    Validator v = new Validator();
    orders.stream().filter(o -> !v.valid(o)).forEach(o -> log.warn("Order {} exceeds limit", o.id()));
}
```

Local records are especially handy for intermediate results in stream pipelines, replacing `Object[]` or `Map.Entry` hacks.

### Key takeaways

- Local classes, records, enums and interfaces live inside a method's scope.
- They can capture effectively final local variables.
- Local records give names to intermediate stream results.

---

## 15.9 Functional Programming Concepts

| Concept | Meaning | Java support |
| --- | --- | --- |
| **Pure functions** | Output depends only on input; no side effects | Write static/instance methods without shared state |
| **Immutability** | Data never changes after creation | Records, `final`, `List.of`, `java.time` |
| **First-class functions** | Functions as values | Lambdas, method references, functional interfaces |
| **Higher-order functions** | Functions taking/returning functions | `map(Function)`, `Comparator.comparing`, `andThen` |
| **Function composition** | Build functions from functions | `Function.andThen/compose`, `Predicate.and/or` |
| **Declarative style** | Describe *what*, not *how* | Streams, collectors |
| **Lazy evaluation** | Compute only when needed | Streams, `Supplier`, `Optional.orElseGet` |
| **Algebraic data types** | Sum and product types | Sealed interfaces (sum) + records (product) |

```java
// Pure functions composed into a pricing pipeline
static Function<BigDecimal, BigDecimal> percentOff(int pct) {           // higher-order: returns a function
    BigDecimal factor = BigDecimal.valueOf(100 - pct).movePointLeft(2);
    return price -> price.multiply(factor).setScale(2, RoundingMode.HALF_EVEN);
}
static final Function<BigDecimal, BigDecimal> addVat =
        p -> p.multiply(new BigDecimal("1.19")).setScale(2, RoundingMode.HALF_EVEN);

Function<BigDecimal, BigDecimal> blackFriday = percentOff(20).andThen(addVat);
blackFriday.apply(new BigDecimal("100.00"));       // 95.20

// Side effects pushed to the edges
List<Order> paid = orders.stream().filter(Order::isPaid).toList();     // pure
paid.forEach(mailer::sendReceipt);                                     // effect at the end
```

Java is not a purely functional language, but functional techniques reduce bugs: fewer mutable variables, fewer shared states, easier testing and safer concurrency.

### Key takeaways

- Functional programming favors pure functions, immutable data and composition.
- Java supports it via lambdas, streams, records, sealed types and `Optional`.
- Keep side effects at the edges of your code.

---

## 15.10 Immutability

An **immutable** object's state can't change after construction.

```java
public final class Address {                                   // 1. final class: no mutable subclasses
    private final String street;                               // 2. private final fields
    private final String city;
    private final List<String> deliveryNotes;

    public Address(String street, String city, List<String> deliveryNotes) {
        this.street = Objects.requireNonNull(street);
        this.city = Objects.requireNonNull(city);
        this.deliveryNotes = List.copyOf(deliveryNotes);       // 3. defensive copy of mutable inputs
    }

    public String street() { return street; }                  // 4. no setters
    public List<String> deliveryNotes() { return deliveryNotes; }   // already immutable

    public Address withCity(String newCity) {                  // 5. "modification" returns a new object
        return new Address(street, newCity, deliveryNotes);
    }
}

// The same as a record
public record AddressRecord(String street, String city, List<String> deliveryNotes) {
    public AddressRecord {
        deliveryNotes = List.copyOf(deliveryNotes);
    }
}
```

| Benefit | Why |
| --- | --- |
| Thread safety | No synchronization needed for sharing |
| Safe as map keys / set elements | Hash codes never change |
| Simpler reasoning | No unexpected changes from other code |
| Cacheable and shareable | Reuse instances freely |
| Failure atomicity | Invalid states are never visible |

Cost: creating new objects for changes (usually cheap; use builders for objects with many fields). JDK examples: `String`, wrapper classes, `BigDecimal`, `java.time` types, `List.of`.

### Key takeaways

- Immutable classes: final class, private final fields, no setters, defensive copies, "with" methods.
- Records give immutability with little code (copy mutable components).
- Immutability makes code thread-safe and easier to reason about.

---

## 15.11 Defensive Copying

**Defensive copying** protects an object's invariants from callers who hold references to mutable inputs or outputs.

```java
public final class Promotion {
    private final Date start;                          // java.util.Date is mutable (prefer Instant!)
    private final List<String> skus;

    public Promotion(Date start, List<String> skus) {
        this.start = new Date(start.getTime());        // copy IN, before validation
        this.skus = new ArrayList<>(skus);
        if (this.start.before(new Date(0))) throw new IllegalArgumentException("Invalid start");
    }

    public Date start() { return new Date(start.getTime()); }     // copy OUT
    public List<String> skus() { return Collections.unmodifiableList(skus); }   // read-only view
}

Date d = new Date();
Promotion p = new Promotion(d, skuList);
d.setTime(0);                // doesn't affect p: it copied the date
p.start().setTime(0);        // doesn't affect p either
```

| Rule | Detail |
| --- | --- |
| Copy mutable parameters before validating them | Prevents time-of-check/time-of-use attacks from other threads |
| Don't use `clone()` on parameters of non-final types | A subclass could return a malicious object |
| Return copies or unmodifiable views | Callers can't change internal state |
| Avoid when inputs are immutable | `String`, `Instant`, `List.of`: no copy needed |

The best defense is to use **immutable types** (`Instant` instead of `Date`, `List.copyOf` instead of `ArrayList`) so copies become unnecessary.

### Key takeaways

- Copy mutable inputs on the way in and outputs on the way out.
- Copy before validating; avoid `clone()` on untrusted types.
- Prefer immutable types, which make defensive copies unnecessary.

---

## 15.12 Cloning and Cloneable

`Object.clone()` creates a field-by-field (**shallow**) copy, but only for classes implementing the `Cloneable` marker interface (otherwise `CloneNotSupportedException`).

```java
public class Cart implements Cloneable {
    private List<String> skus = new ArrayList<>();

    @Override
    public Cart clone() {
        try {
            Cart copy = (Cart) super.clone();            // shallow: copy.skus == this.skus
            copy.skus = new ArrayList<>(this.skus);      // deep-copy mutable fields manually
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);                 // can't happen: we implement Cloneable
        }
    }
}
```

```mermaid
flowchart LR
    subgraph shallow["Shallow copy"]
        A1[original] --> L1[(skus list)]
        A2[clone] --> L1
    end
    subgraph deep["Deep copy"]
        B1[original] --> L2[(skus list)]
        B2[clone] --> L3[(new skus list)]
    end
```

### Problems with `Cloneable`

| Problem | Detail |
| --- | --- |
| `Cloneable` has no methods | `clone()` is on `Object`, protected |
| Constructors aren't called | Invariants established in constructors are skipped |
| Incompatible with `final` fields | Can't reassign them for deep copies |
| Checked exception noise | `CloneNotSupportedException` |

### Better alternatives

```java
public Cart(Cart other) { this.skus = new ArrayList<>(other.skus); }   // copy constructor
public static Cart copyOf(Cart other) { return new Cart(other); }      // static factory
```

Arrays are the exception: `array.clone()` is the idiomatic way to copy an array.

### Key takeaways

- `clone()` makes shallow copies and requires `Cloneable`.
- Deep copies need manual copying of mutable fields.
- Prefer copy constructors or factories (and immutability); use `clone()` for arrays.

---

## 15.13 Dynamic Proxies

A **dynamic proxy** is a class created at runtime that implements given interfaces and routes every call to an `InvocationHandler`. It enables cross-cutting behavior (logging, timing, transactions, retries) without modifying the target.

```java
public interface PaymentGateway {
    String charge(String card, BigDecimal amount);
}

public class TimingHandler implements InvocationHandler {
    private final Object target;
    public TimingHandler(Object target) { this.target = target; }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        long start = System.nanoTime();
        try {
            return method.invoke(target, args);                    // delegate to the real object
        } catch (InvocationTargetException e) {
            throw e.getCause();                                     // rethrow the original exception
        } finally {
            System.out.printf("%s took %d µs%n", method.getName(), (System.nanoTime() - start) / 1_000);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T> T wrap(T target, Class<T> iface) {
        return (T) Proxy.newProxyInstance(iface.getClassLoader(), new Class<?>[] { iface }, new TimingHandler(target));
    }
}

PaymentGateway gateway = TimingHandler.wrap(new StripeGateway(), PaymentGateway.class);
gateway.charge("4242...", new BigDecimal("19.99"));        // timed transparently
```

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as Proxy (implements PaymentGateway)
    participant H as InvocationHandler
    participant T as StripeGateway
    C->>P: charge(card, amount)
    P->>H: invoke(proxy, charge, args)
    H->>H: start timer
    H->>T: method.invoke(target, args)
    T-->>H: result
    H-->>P: result (after logging)
    P-->>C: result
```

| JDK dynamic proxies | Class-based proxies (ByteBuddy, CGLIB) |
| --- | --- |
| Interfaces only | Can proxy classes (subclassing) |
| Built into the JDK | Libraries |
| Used by Spring for interface-based beans | Used by Spring for class-based beans, Hibernate lazy loading, Mockito |

This is how Spring's `@Transactional`, `@Cacheable` and `@Async` work, and why calling an annotated method from the same class (self-invocation) bypasses the proxy.

### Key takeaways

- `Proxy.newProxyInstance` creates runtime implementations of interfaces that delegate to an `InvocationHandler`.
- Proxies add cross-cutting behavior transparently.
- Frameworks use JDK and bytecode proxies for transactions, caching and mocking.

---

## 15.14 Regular Expressions

`java.util.regex` (`Pattern`, `Matcher`) matches text against patterns.

```java
Pattern SKU = Pattern.compile("^[A-Z]{3}-\\d{3,5}$");                  // compile once, reuse (thread-safe)
SKU.matcher("MUG-001").matches();                                      // true

Pattern ORDER_REF = Pattern.compile("ORD-(?<year>\\d{4})-(?<seq>\\d+)");
Matcher m = ORDER_REF.matcher("Ref: ORD-2026-00042, see also ORD-2025-00007");
while (m.find()) {
    System.out.println(m.group("year") + " / " + Integer.parseInt(m.group("seq")));
}

String cleaned = "  too   many    spaces ".trim().replaceAll("\\s+", " ");   // "too many spaces"
String[] parts = "mug; pen ;cup".split("\\s*;\\s*");                        // [mug, pen, cup]
String masked = "4242424242424242".replaceAll("\\d(?=\\d{4})", "*");        // ************4242
List<String> emails = Pattern.compile("[\\w.+-]+@[\\w-]+\\.[\\w.]+")
        .matcher(text).results().map(MatchResult::group).toList();           // Java 9
```

| Syntax | Meaning |
| --- | --- |
| `.` `\d` `\w` `\s` | Any char, digit, word char, whitespace (`\D` `\W` `\S` negations) |
| `[abc]` `[^abc]` `[a-z]` | Character classes |
| `*` `+` `?` `{n,m}` | Quantifiers (greedy); add `?` for lazy (`*?`) |
| `^` `$` `\b` | Start, end, word boundary |
| `( )` `(?<name> )` `(?: )` | Capturing, named, non-capturing groups |
| `\|` | Alternation |
| `(?=...)` `(?!...)` `(?<=...)` | Lookahead, negative lookahead, lookbehind |
| Flags | `Pattern.CASE_INSENSITIVE`, `MULTILINE`, `DOTALL`, inline `(?i)` |

In Java string literals, backslashes are doubled (`"\\d"`). Beware of **catastrophic backtracking** (e.g. `(a+)+$` on long input): it can freeze a thread, a denial-of-service risk with user input. Keep patterns simple, anchor them, and limit input length. Validate structured formats (emails, URLs) with dedicated parsers when precision matters.

### Key takeaways

- Compile patterns once with `Pattern.compile`; use `Matcher` for `matches`, `find`, groups.
- Named groups and `results()` make extraction readable.
- Escape backslashes and avoid patterns prone to catastrophic backtracking.

---

## 15.15 BigInteger and BigDecimal

### BigDecimal: exact decimal arithmetic

```java
System.out.println(0.1 + 0.2);                                         // 0.30000000000000004
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2")));  // 0.3

BigDecimal price = new BigDecimal("19.99");                 // from String: exact
BigDecimal wrong = new BigDecimal(19.99);                    // from double: 19.989999999999998436805981327779591083526611328125
BigDecimal fromDouble = BigDecimal.valueOf(19.99);           // uses Double.toString: 19.99

BigDecimal qty = BigDecimal.valueOf(3);
BigDecimal net = price.multiply(qty);                        // 59.97
BigDecimal vat = net.multiply(new BigDecimal("0.19")).setScale(2, RoundingMode.HALF_EVEN);   // 11.39
BigDecimal gross = net.add(vat);                             // 71.36

BigDecimal perPerson = gross.divide(BigDecimal.valueOf(3), 2, RoundingMode.HALF_UP);   // 23.79
// gross.divide(BigDecimal.valueOf(3));                      // ArithmeticException: non-terminating decimal

new BigDecimal("2.0").equals(new BigDecimal("2.00"));        // false: scale differs
new BigDecimal("2.0").compareTo(new BigDecimal("2.00"));     // 0: numerically equal
```

| Concept | Detail |
| --- | --- |
| Unscaled value + scale | `19.99` = 1999 × 10⁻² |
| Immutable | Operations return new objects: assign the result! |
| Rounding | `RoundingMode.HALF_EVEN` (banker's), `HALF_UP`, `DOWN`, `CEILING`... |
| Division | Specify scale and rounding (or a `MathContext`) |
| Equality | `equals` compares value **and** scale; use `compareTo` for numeric equality |

For money, also track the currency (a `Money` value object, or the JSR 354 Moneta library).

### BigInteger: arbitrary-precision integers

```java
BigInteger factorial = BigInteger.ONE;
for (int i = 2; i <= 50; i++) factorial = factorial.multiply(BigInteger.valueOf(i));
System.out.println(factorial);    // 30414093201713378043612608166064768844377641568960512000000000000

BigInteger big = new BigInteger("123456789012345678901234567890");
big.mod(BigInteger.valueOf(97));
big.pow(3);
big.isProbablePrime(20);
BigInteger.TWO.modPow(BigInteger.valueOf(100), BigInteger.valueOf(1_000_000_007));   // cryptography-style math
```

### Key takeaways

- Use `BigDecimal` (created from strings) for money and exact decimal arithmetic.
- Always specify scale and rounding for division; compare with `compareTo`.
- `BigInteger` handles integers beyond `long`.

---

## 15.16 UUID

A **UUID** (universally unique identifier) is a 128-bit identifier, practically unique without central coordination.

```java
UUID id = UUID.randomUUID();                                 // version 4 (random)
String s = id.toString();                                    // "3f2b8c1e-9a4d-4e7b-8f21-0c6d5a9b1e44"
UUID parsed = UUID.fromString(s);
UUID nameBased = UUID.nameUUIDFromBytes("order:42".getBytes(StandardCharsets.UTF_8));   // version 3 (MD5): deterministic
id.version();                                                // 4
```

| Version | Based on | Use |
| --- | --- | --- |
| 1 | Timestamp + MAC address | Legacy; leaks host info |
| 3 / 5 | Hash of a namespace + name (MD5 / SHA-1) | Deterministic IDs from names (idempotency keys) |
| 4 | Random | General-purpose unique IDs |
| 7 | Unix timestamp + random | **Time-ordered**: much better as database primary keys (index locality) |

The JDK generates versions 3 and 4 (and parses all); for version 7, use a library such as `java-uuid-generator` or `uuid-creator`, or generate in the database.

| UUID vs sequential ID | |
| --- | --- |
| Generated anywhere (no DB round trip) | ✓ UUID |
| Doesn't reveal counts (order #1043 tells competitors volume) | ✓ UUID |
| Index-friendly, compact (8 bytes) | ✓ sequence (UUIDv7 narrows the gap) |
| Human-friendly | ✓ sequence |

### Key takeaways

- `UUID.randomUUID()` gives random version-4 IDs; `nameUUIDFromBytes` gives deterministic ones.
- Prefer time-ordered UUIDv7 (via a library) for database keys.
- UUIDs avoid coordination and don't leak business volumes.

---

## 15.17 Date and Time API in Depth

Section 11.14 introduced `java.time`; this section covers the details that cause production bugs.

### Time zones and daylight saving time

```java
ZoneId berlin = ZoneId.of("Europe/Berlin");

// DST gap: 2026-03-29 02:30 doesn't exist in Berlin (clocks jump 02:00 → 03:00)
ZonedDateTime gap = ZonedDateTime.of(LocalDateTime.of(2026, 3, 29, 2, 30), berlin);
System.out.println(gap);              // 2026-03-29T03:30+02:00[Europe/Berlin] (shifted forward)

// Adding a day vs 24 hours across DST
ZonedDateTime before = ZonedDateTime.of(2026, 3, 28, 12, 0, 0, 0, berlin);
before.plusDays(1);                   // 2026-03-29T12:00+02:00 (same wall-clock time)
before.plusHours(24);                 // 2026-03-29T13:00+02:00 (24 real hours)

// Same instant in different zones
Instant flash = Instant.parse("2026-11-27T08:00:00Z");
flash.atZone(ZoneId.of("America/New_York"));    // 03:00 local
flash.atZone(ZoneId.of("Asia/Tokyo"));          // 17:00 local
```

| Rule | Why |
| --- | --- |
| Store and transmit `Instant` (UTC) | Unambiguous |
| Store the user's `ZoneId` separately if local time matters | "Deliver at 9:00 local time" |
| Convert to zones only for display and local-time rules | DST handled by `ZonedDateTime` |
| Use region IDs (`Europe/Berlin`), not fixed offsets | Offsets change with DST and law |

### Testable time with `Clock`

```java
public class PromotionService {
    private final Clock clock;
    public PromotionService(Clock clock) { this.clock = clock; }

    public boolean isActive(Promotion p) {
        Instant now = Instant.now(clock);                   // never Instant.now() directly in logic
        return !now.isBefore(p.start()) && now.isBefore(p.end());
    }
}

// Test
Clock fixed = Clock.fixed(Instant.parse("2026-11-27T10:00:00Z"), ZoneOffset.UTC);
assertTrue(new PromotionService(fixed).isActive(blackFriday));
```

### Adjusters, queries and units

```java
LocalDate today = LocalDate.of(2026, 12, 14);
today.with(TemporalAdjusters.lastDayOfMonth());                  // 2026-12-31
today.with(TemporalAdjusters.next(DayOfWeek.FRIDAY));            // 2026-12-18
today.with(TemporalAdjusters.firstInMonth(DayOfWeek.MONDAY));    // 2026-12-07
YearMonth billing = YearMonth.from(today);                       // 2026-12
billing.lengthOfMonth();                                         // 31
today.isLeapYear();

Period age = Period.between(LocalDate.of(1990, 5, 20), today);  // P36Y6M24D
long hours = ChronoUnit.HOURS.between(start, end);
Duration.ofMinutes(90).toHours();                                // 1
```

### Formatting and parsing

```java
DateTimeFormatter iso = DateTimeFormatter.ISO_OFFSET_DATE_TIME;  // 2026-12-14T09:30:00+01:00
DateTimeFormatter custom = DateTimeFormatter.ofPattern("EEEE, d. MMMM uuuu", Locale.GERMAN);
today.format(custom);                                            // Montag, 14. Dezember 2026
LocalDate parsed = LocalDate.parse("14.12.2026", DateTimeFormatter.ofPattern("dd.MM.uuuu"));
```

Formatters are immutable and thread-safe (unlike `SimpleDateFormat`). Use `uuuu` (proleptic year) rather than `yyyy` (year-of-era) with strict resolving, and never `YYYY` (week-based year) unless you mean it: `YYYY` gives the wrong year in the last days of December.

### Legacy interoperability

```java
Date legacy = Date.from(Instant.now());
Instant fromLegacy = legacy.toInstant();
java.sql.Timestamp ts = java.sql.Timestamp.from(instant);
LocalDate fromSql = java.sql.Date.valueOf("2026-12-14").toLocalDate();
```

### Key takeaways

- Store instants in UTC; convert to zones for display; let `ZonedDateTime` handle DST.
- Inject a `Clock` for testable time-dependent logic.
- Use adjusters for calendar rules, immutable formatters for text, and `uuuu`/`yyyy` (never `YYYY` by accident).

---

## 15.18 JDBC Fundamentals

**JDBC** (Java Database Connectivity) is the standard API for relational databases. JPA/Hibernate, Spring's `JdbcClient` and jOOQ are all built on it.

```mermaid
flowchart LR
    APP[Java application] --> API["JDBC API<br/>java.sql / javax.sql"]
    API --> DM["DriverManager or DataSource"]
    DM --> DRV["JDBC driver<br/>(e.g. PostgreSQL)"]
    DRV -->|"database protocol over TCP"| DB[(PostgreSQL)]
```

| Interface | Role |
| --- | --- |
| `DataSource` / `DriverManager` | Obtain connections (prefer `DataSource`) |
| `Connection` | A session with the database; transactions |
| `Statement` | Execute static SQL (avoid with user input) |
| `PreparedStatement` | Precompiled SQL with parameters |
| `CallableStatement` | Stored procedures |
| `ResultSet` | Rows returned by a query (cursor) |
| `SQLException` | Errors, with `getSQLState()` and `getErrorCode()` |

### Typical flow

```java
String sql = "SELECT id, email, total FROM orders WHERE status = ?";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, "PAID");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            long id = rs.getLong("id");
            String email = rs.getString("email");
            BigDecimal total = rs.getBigDecimal("total");
            System.out.printf("%d %s %s%n", id, email, total);
        }
    }
}   // closed in reverse order: ResultSet, PreparedStatement, Connection
```

### Key takeaways

- JDBC defines connections, statements and result sets; drivers implement the protocol.
- Always close resources with try-with-resources.
- Higher-level tools (JPA, Spring JDBC) build on JDBC.

---

## 15.19 JDBC Drivers

A **JDBC driver** implements the JDBC interfaces for a specific database.

| Database | Maven dependency | URL format |
| --- | --- | --- |
| PostgreSQL | `org.postgresql:postgresql` | `jdbc:postgresql://host:5432/shop` |
| MySQL | `com.mysql:mysql-connector-j` | `jdbc:mysql://host:3306/shop` |
| MariaDB | `org.mariadb.jdbc:mariadb-java-client` | `jdbc:mariadb://host:3306/shop` |
| Oracle | `com.oracle.database.jdbc:ojdbc11` | `jdbc:oracle:thin:@//host:1521/service` |
| SQL Server | `com.microsoft.sqlserver:mssql-jdbc` | `jdbc:sqlserver://host:1433;databaseName=shop` |
| H2 (in-memory) | `com.h2database:h2` | `jdbc:h2:mem:shop` |

```xml
<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
  <version>${postgresql.version}</version>
  <scope>runtime</scope>             <!-- code depends only on java.sql interfaces -->
</dependency>
```

| Driver type (historical) | Description |
| --- | --- |
| Type 1 | JDBC-ODBC bridge (removed in Java 8) |
| Type 2 | Native-API partly Java |
| Type 3 | Network protocol via middleware |
| **Type 4** | Pure Java, speaks the database protocol directly: what modern drivers are |

Drivers register automatically via the `ServiceLoader` mechanism (`META-INF/services/java.sql.Driver`) since JDBC 4; `Class.forName("org.postgresql.Driver")` is no longer needed.

### Key takeaways

- Drivers implement JDBC for a specific database; modern ones are pure-Java Type 4.
- Add the driver as a runtime dependency; it registers itself.
- Code against `java.sql` interfaces so databases can be swapped.

---

## 15.20 Connecting Java to Databases

```java
// 1. DriverManager: simple, opens a new physical connection every time (fine for scripts/tests)
String url = "jdbc:postgresql://localhost:5432/shop";
try (Connection conn = DriverManager.getConnection(url, "shop_app", System.getenv("DB_PASSWORD"))) {
    System.out.println(conn.getMetaData().getDatabaseProductVersion());
}

// 2. DataSource: standard for applications (usually a pooled implementation, section 15.23)
HikariConfig config = new HikariConfig();
config.setJdbcUrl(url);
config.setUsername("shop_app");
config.setPassword(System.getenv("DB_PASSWORD"));
DataSource dataSource = new HikariDataSource(config);
```

### A small repository with JDBC

```java
public class JdbcProductRepository {
    private final DataSource ds;
    public JdbcProductRepository(DataSource ds) { this.ds = ds; }

    public Optional<Product> findBySku(String sku) {
        String sql = "SELECT sku, name, price, stock FROM products WHERE sku = ?";
        try (Connection c = ds.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, sku);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(map(rs)) : Optional.empty();
            }
        } catch (SQLException e) {
            throw new DataAccessException("Failed to load product " + sku, e);   // unchecked wrapper
        }
    }

    public long insert(Product p) {
        String sql = "INSERT INTO products (sku, name, price, stock) VALUES (?, ?, ?, ?)";
        try (Connection c = ds.getConnection();
             PreparedStatement ps = c.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, p.sku());
            ps.setString(2, p.name());
            ps.setBigDecimal(3, p.price());
            ps.setInt(4, p.stock());
            ps.executeUpdate();
            try (ResultSet keys = ps.getGeneratedKeys()) {
                keys.next();
                return keys.getLong(1);
            }
        } catch (SQLException e) {
            throw new DataAccessException("Failed to insert " + p.sku(), e);
        }
    }

    private static Product map(ResultSet rs) throws SQLException {
        return new Product(rs.getString("sku"), rs.getString("name"), rs.getBigDecimal("price"), rs.getInt("stock"));
    }
}
```

| Practice | Why |
| --- | --- |
| Credentials from environment/secret stores | Never hard-code passwords |
| Use `DataSource` + pool | Connections are expensive to create |
| Map `SQLException` to unchecked domain exceptions | Callers don't handle SQL details (Spring does this automatically) |
| Use `getBigDecimal` for money, `getObject(col, LocalDate.class)` for dates | Exact types (JDBC 4.2 supports `java.time`) |

### Key takeaways

- `DriverManager` opens raw connections; applications use a pooled `DataSource`.
- Map rows to records/objects in one place; wrap `SQLException`.
- Keep credentials out of code.

---

## 15.21 PreparedStatement and CallableStatement

### PreparedStatement

Precompiled SQL with `?` placeholders. **Always use it for user-supplied values.**

```java
// SQL injection with string concatenation
String email = "x' OR '1'='1";
String bad = "SELECT * FROM customers WHERE email = '" + email + "'";   // returns ALL customers!

// Safe: parameters are sent separately and never interpreted as SQL
try (PreparedStatement ps = conn.prepareStatement("SELECT * FROM customers WHERE email = ?")) {
    ps.setString(1, email);
    try (ResultSet rs = ps.executeQuery()) { /* ... */ }
}
```

| Benefit | Detail |
| --- | --- |
| SQL injection protection | Values are bound, not concatenated |
| Performance | Statement can be parsed/planned once and reused |
| Type handling | `setBigDecimal`, `setObject(i, localDate)`, `setNull` |
| Batching | Many rows in one round trip |

```java
// Batch insert
String sql = "INSERT INTO order_lines (order_id, sku, qty, unit_price) VALUES (?, ?, ?, ?)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    for (OrderLine line : lines) {
        ps.setLong(1, orderId);
        ps.setString(2, line.sku());
        ps.setInt(3, line.qty());
        ps.setBigDecimal(4, line.unitPrice());
        ps.addBatch();
    }
    int[] counts = ps.executeBatch();               // one round trip (driver-dependent)
}
```

| Execute method | Returns | For |
| --- | --- | --- |
| `executeQuery` | `ResultSet` | `SELECT` |
| `executeUpdate` | Row count | `INSERT`, `UPDATE`, `DELETE`, DDL |
| `execute` | `boolean` (result set or not) | Unknown statements |
| `executeBatch` | `int[]` counts | Batches |

Identifiers (table/column names, sort direction) can't be parameters: validate them against an allowlist.

### CallableStatement

Calls stored procedures and functions.

```sql
-- PostgreSQL procedure
CREATE PROCEDURE reserve_stock(IN p_sku TEXT, IN p_qty INT, INOUT p_remaining INT)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE products SET stock = stock - p_qty WHERE sku = p_sku AND stock >= p_qty RETURNING stock INTO p_remaining;
END $$;
```

```java
try (CallableStatement cs = conn.prepareCall("CALL reserve_stock(?, ?, ?)")) {
    cs.setString(1, "MUG-1");
    cs.setInt(2, 2);
    cs.setNull(3, Types.INTEGER);
    cs.registerOutParameter(3, Types.INTEGER);
    cs.execute();
    int remaining = cs.getInt(3);
}

try (CallableStatement cs = conn.prepareCall("{ ? = call calculate_discount(?) }")) {   // function escape syntax
    cs.registerOutParameter(1, Types.NUMERIC);
    cs.setLong(2, customerId);
    cs.execute();
    BigDecimal discount = cs.getBigDecimal(1);
}
```

### Key takeaways

- `PreparedStatement` binds parameters safely, preventing SQL injection, and supports batching.
- Choose `executeQuery`, `executeUpdate` or `executeBatch` by statement type.
- `CallableStatement` calls procedures and functions with IN/OUT parameters.

---

## 15.22 Transactions using JDBC

A **transaction** groups operations into an atomic unit: all succeed or none do (ACID: atomicity, consistency, isolation, durability).

```java
public void placeOrder(Order order) {
    try (Connection conn = dataSource.getConnection()) {
        conn.setAutoCommit(false);                              // start a transaction (default is auto-commit)
        try {
            long orderId = insertOrder(conn, order);
            for (OrderLine line : order.lines()) {
                insertLine(conn, orderId, line);
                int updated = decrementStock(conn, line.sku(), line.qty());
                if (updated == 0) throw new InsufficientStockException(line.sku(), line.qty(), 0);
            }
            conn.commit();                                      // make all changes permanent
        } catch (Exception e) {
            conn.rollback();                                    // undo everything
            throw e instanceof RuntimeException re ? re : new DataAccessException("Order failed", e);
        } finally {
            conn.setAutoCommit(true);                           // restore before returning to the pool
        }
    } catch (SQLException e) {
        throw new DataAccessException("Connection problem", e);
    }
}

static int decrementStock(Connection c, String sku, int qty) throws SQLException {
    try (PreparedStatement ps = c.prepareStatement(
            "UPDATE products SET stock = stock - ? WHERE sku = ? AND stock >= ?")) {   // conditional update: no oversell
        ps.setInt(1, qty); ps.setString(2, sku); ps.setInt(3, qty);
        return ps.executeUpdate();
    }
}
```

All statements in a transaction must use the **same `Connection`**.

### Isolation levels

| Level | Dirty read | Non-repeatable read | Phantom read |
| --- | --- | --- | --- |
| `READ_UNCOMMITTED` | Possible | Possible | Possible |
| `READ_COMMITTED` (PostgreSQL default) | Prevented | Possible | Possible |
| `REPEATABLE_READ` (MySQL InnoDB default) | Prevented | Prevented | Possible (prevented in practice by some engines) |
| `SERIALIZABLE` | Prevented | Prevented | Prevented |

```java
conn.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ);
Savepoint sp = conn.setSavepoint("before-coupon");
try { applyCoupon(conn, order); } catch (SQLException e) { conn.rollback(sp); }   // partial rollback
```

Higher isolation reduces anomalies but increases locking/conflicts (serialization failures must be retried). In Spring, `@Transactional` manages all of this declaratively.

### Key takeaways

- Disable auto-commit, then commit on success and roll back on failure, using one connection.
- Choose isolation levels deliberately; savepoints allow partial rollbacks.
- Restore connection state before returning it to a pool; frameworks automate this.

---

## 15.23 Connection Pooling Concepts

Opening a database connection is expensive (TCP, TLS, authentication, session setup: often 10–100 ms). A **connection pool** keeps open connections and lends them out.

```mermaid
sequenceDiagram
    participant T1 as Request thread 1
    participant P as Pool (max 10)
    participant DB as Database
    Note over P,DB: pool pre-opens connections at startup
    T1->>P: getConnection()
    P-->>T1: idle connection 3, no network setup
    T1->>DB: queries
    T1->>P: close() → returned to pool, not closed
    Note over P: if all 10 busy, next caller waits up to connectionTimeout
```

### HikariCP (Spring Boot's default)

```java
HikariConfig cfg = new HikariConfig();
cfg.setJdbcUrl("jdbc:postgresql://db:5432/shop");
cfg.setUsername("shop_app");
cfg.setPassword(System.getenv("DB_PASSWORD"));
cfg.setMaximumPoolSize(10);                   // max connections
cfg.setMinimumIdle(10);                       // fixed-size pool recommended
cfg.setConnectionTimeout(3_000);              // wait for a free connection (ms)
cfg.setMaxLifetime(1_800_000);                // retire connections before DB/network timeouts
cfg.setLeakDetectionThreshold(10_000);        // log connections held > 10 s
cfg.setPoolName("shop-pool");
HikariDataSource ds = new HikariDataSource(cfg);
```

```yaml
# Spring Boot equivalent
spring:
  datasource:
    url: jdbc:postgresql://db:5432/shop
    hikari:
      maximum-pool-size: 10
      connection-timeout: 3000
      max-lifetime: 1800000
```

### Sizing

| Insight | Consequence |
| --- | --- |
| Databases have limited connections and cores | Total connections = instances × pool size must fit the DB limit |
| More connections ≠ more throughput | Small pools (often 10–20) outperform huge ones |
| Long transactions hold connections | Keep transactions short; no remote calls inside them |
| Virtual threads can create huge demand | Pool size (or a semaphore) limits concurrent DB access |

A common starting formula for the pool size per instance is about `(cores × 2) + effective disk spindles`, then measure. Monitor `hikaricp_connections_pending` and `active` metrics.

### Key takeaways

- Pools reuse expensive connections; `close()` returns them to the pool.
- Keep pools small, transactions short, and the total within database limits.
- HikariCP is the standard; monitor pending and active connections.

---

## Part 15 exercises

1. Write a mini dependency-injection container that scans a package for classes annotated `@Component` and injects constructor dependencies via reflection.
2. Implement a `@Retry(times = 3)` annotation processed by a dynamic proxy.
3. Model order states as an enum with transition rules and test all valid/invalid transitions.
4. Build an immutable `Money` value object with `BigDecimal` and currency, including arithmetic and rounding rules.
5. Implement `placeOrder` with JDBC transactions against PostgreSQL in Testcontainers; prove rollback on insufficient stock and show SQL injection being prevented by `PreparedStatement`.

---

# Appendix A: Java Keywords at a Glance

| Category | Keywords |
| --- | --- |
| Types | `boolean byte char short int long float double void var` |
| Classes and objects | `class interface enum record extends implements new this super instanceof` |
| Modifiers | `public protected private static final abstract sealed non-sealed permits synchronized volatile transient native strictfp default` |
| Control flow | `if else switch case default yield for while do break continue return` |
| Exceptions | `try catch finally throw throws assert` |
| Packages and modules | `package import module requires exports opens uses provides` |
| Literals (reserved) | `true false null` |
| Unused but reserved | `const goto` |
| Contextual | `var`, `yield`, `record`, `sealed`, `permits`, `when`, `_` (unnamed) |

---

# Appendix B: Common Mistakes

| Mistake | Correct approach | Section |
| --- | --- | --- |
| `==` to compare strings or wrappers | `equals` | 2.7, 7.11 |
| `double` for money | `BigDecimal` from strings | 2.2, 15.15 |
| Integer division when decimals were intended | Cast before dividing | 2.6 |
| Missing `break` in classic switch | Arrow switch | 3.5 |
| Overriding `equals` without `hashCode` | Override both / use records | 5.22, 9.19 |
| Inheritance for code reuse | Composition | 5.20 |
| String concatenation in loops | `StringBuilder` / `joining` | 7.12 |
| Swallowing exceptions | Handle, wrap with cause, or propagate | 8.14 |
| Modifying a list in a for-each loop | `Iterator.remove`, `removeIf` | 9.16, 9.20 |
| `LinkedList`/`Stack`/`Vector` by default | `ArrayList`, `ArrayDeque` | 9.4, 9.5 |
| Raw types | Generics | 10.12 |
| `Optional` fields/parameters, `get()` without check | Return types only; `orElseThrow` | 11.12 |
| Shared mutable state in parallel streams | Collectors, no side effects | 11.11 |
| `count++` from many threads | `AtomicLong`/`LongAdder` | 12.9 |
| Pooling virtual threads | One virtual thread per task | 12.23 |
| Unclosed streams/connections | try-with-resources | 8.12, 15.18 |
| Deserializing untrusted data | JSON/Protobuf, filters | 13.8 |
| Unbounded static caches, `ThreadLocal` without `remove` | Bounded caches, cleanup | 14.13 |
| `YYYY` in date patterns, `Date`/`SimpleDateFormat` | `java.time`, `uuuu` | 15.17 |
| SQL built by concatenation | `PreparedStatement` | 15.21 |

---

# Sources and Further Reading

- The Java Language Specification and JVM Specification (Java SE 25): https://docs.oracle.com/javase/specs/
- Java SE API documentation: https://docs.oracle.com/en/java/javase/25/docs/api/
- OpenJDK JEP index (feature history and previews): https://openjdk.org/jeps/0
- JDK 27 project page: https://openjdk.org/projects/jdk/27
- The arrival of Java 27 (Oracle blog): https://blogs.oracle.com/java/the-arrival-of-java-27
- The arrival of Java 26 (Oracle blog): https://blogs.oracle.com/java/post/the-arrival-of-java-26
- Dev.java tutorials (official learning site): https://dev.java/learn/
- Java Concurrency in Practice (Goetz et al.), and the `java.util.concurrent` package documentation
- Effective Java, 3rd edition (Joshua Bloch)
- HotSpot garbage collection tuning guide: https://docs.oracle.com/en/java/javase/25/gctuning/
- JDK Flight Recorder and Mission Control: https://docs.oracle.com/en/java/java-components/jdk-mission-control/
- JDBC API tutorial: https://docs.oracle.com/javase/tutorial/jdbc/
- HikariCP: https://github.com/brettwooldridge/HikariCP
