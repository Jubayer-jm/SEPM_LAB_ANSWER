
UML diagram website link:https://jubayer-jm.github.io/sepm-diagram-website/

# Software Design – OBE Question Paper Solution

| | |
|---|---|
| **Name** | Jubayer Ahmed |
| **ID** | IT-24027 |
| **Course Code** | ICT-3107 |
| **Course** | Software Design |
| **Total Marks** | 40 |
| **Duration** | 1 Hour |

---

## Q1. Software Design Fundamentals [5 Marks]

**a) Define software design. [2]**

Software design is the process of transforming user requirements into a blueprint of the software system. It defines the structure, components, interfaces, data and behavior of the system so that developers can implement it and the result meets functional and quality needs.

**b) Architectural design vs. detailed design. [3]**

| Aspect | Architectural Design | Detailed Design |
|---|---|---|
| Level | High-level, system-wide | Low-level, component-wise |
| Focus | Major components, their relationships and overall structure | Internal logic of each module: classes, algorithms, data structures |
| Output | Architecture diagrams, chosen style (e.g., MVC, layered) | Class diagrams, pseudocode, interface specifications |
| Concern | Performance, scalability, security of the whole system | Correct implementation of individual units |

---

## Q2. Principles of Good Design [5 Marks]

**a) Define coupling and cohesion. [2]**

- **Coupling** is the degree of interdependence between modules; how much one module relies on the internals of another.
- **Cohesion** is the degree to which the elements inside a single module belong together and work toward one well-defined purpose.

**b) Why are low coupling and high cohesion desirable? [3]**

- **Maintainability:** a change in one module rarely ripples into others, so bugs are easier to locate and fix.
- **Reusability:** focused, independent modules can be reused in other systems.
- **Testability:** modules can be unit-tested in isolation without many dependencies.
- **Understandability and parallel work:** each module does one thing, so it is easy to read and teams can develop modules independently.

---

## Q3. Software Architecture [5 Marks]

**a) What is software architecture? [2]**

Software architecture is the fundamental organization of a system: its major components, the relationships among them and with the environment, and the principles that guide its design and evolution. It forms the high-level structure that satisfies quality attributes such as performance, security and scalability.

**b) Roles of Model, View and Controller in MVC. [3]**

- **Model:** holds the data and business logic; manages state and rules, and notifies the view when data changes.
- **View:** the presentation layer; displays model data to the user (UI) and shows updates.
- **Controller:** receives user input from the view, processes it, updates the model and selects the appropriate view; it acts as the intermediary.

Separating these three concerns allows independent development, easier testing and multiple views for the same model.

---

## Q4. Design Quality Metrics [5 Marks]

**a) What are software design metrics? [2]**

Software design metrics are quantitative measures applied to a design (or code structure) to assess its quality attributes such as complexity, coupling, cohesion, maintainability and reusability. They help detect design problems early and guide improvement.

**b) Purpose of any three metrics (CBO, LCOM, WMC). [3]**

- **CBO (Coupling Between Objects):** counts the number of other classes a class is coupled to. High CBO means high dependency, which reduces reusability and makes changes riskier.
- **LCOM (Lack of Cohesion of Methods):** measures how unrelated the methods of a class are (based on sharing instance variables). High LCOM indicates low cohesion; the class may need splitting.
- **WMC (Weighted Methods per Class):** sum of the complexities of a class's methods. A high value indicates a complex class that is harder to test and maintain.

---

## Q5. Object-Oriented Design Patterns [5 Marks]

**a) What is a design pattern? [2]**

A design pattern is a general, reusable, proven solution to a commonly occurring problem in software design within a given context. It is a template for solving the problem, not finished code, and provides a shared vocabulary for developers.

**b) Three GoF categories with one example each. [3]**

| Category | Purpose | Example |
|---|---|---|
| Creational | Deals with object creation mechanisms | Singleton (or Factory Method) |
| Structural | Deals with composition of classes and objects | Adapter (or Decorator) |
| Behavioral | Deals with object interaction and responsibility | Strategy (or Observer) |

---

## Q6. Selected Design Patterns [5 Marks]

**a) Intent of the Strategy pattern. [2]**

Strategy defines a family of algorithms, encapsulates each one in its own class, and makes them interchangeable. It lets the algorithm vary independently of the clients that use it (e.g., different payment or sorting strategies selected at runtime).

**b) How the Adapter pattern helps incompatible classes work together. [3]**

The Adapter acts as a wrapper between two incompatible interfaces. The client calls the *Target* interface it expects; the Adapter implements that interface and internally holds a reference to the *Adaptee* (the existing class with a different interface). It translates each client call into calls the Adaptee understands, converting data or method names as needed. As a result, the existing class is reused without modifying its source code, and the client stays unaware of the incompatibility. Example: a USB-to-Type-C adapter, or wrapping a legacy XML service for a JSON-based client.

---

## Q7. Enterprise Application Patterns [5 Marks]

**a) What is Object-Relational Mapping (ORM)? [2]**

ORM is a technique that maps objects in an object-oriented program to tables and rows in a relational database, so developers can store and retrieve data using objects instead of writing raw SQL. It bridges the object-relational impedance mismatch. Examples: Hibernate, Entity Framework, Django ORM.

**b) Role of Data Mapper (Repository/DAO). [3]**

- Moves data between domain objects and the database while keeping them independent of each other; domain objects need no knowledge of SQL or schema.
- Encapsulates all persistence logic (create, read, update, delete) in one layer, giving the business layer a clean, collection-like interface.
- Improves maintainability and testability: the database can be changed or mocked without altering business logic.

---

## Q8. User Interface Design [5 Marks]

**a) Three fundamental UI design principles. [3]**

- **Consistency:** similar elements and actions look and behave the same way throughout, reducing learning effort.
- **Feedback:** the system informs users about the result of their actions (messages, progress indicators, highlights).
- **Simplicity / Clarity:** keep the interface clean and uncluttered so users can focus on tasks and find options easily.

**b) Two UI interaction modalities. [2]**

- **Touch interaction:** users interact directly through taps, swipes and pinches on touchscreens (mobile and tablets).
- **Voice interaction:** users issue commands by speech (e.g., voice assistants), enabling hands-free and accessible use.

---

## Files
- `ICT-3107_Software_Design_Answers.pdf` – printable answer script
- `README.md` – this file

## Author
**Jubayer Ahmed** (ID: IT-24027) – Course: ICT-3107
