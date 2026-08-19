# Infosys DSE/SP Interview — OOPS, OS, CN & DBMS

## 120 Interview Questions with Explanations and Real-World Scenarios

**Interview:** Infosys DSE/SP  
**Preparation focus:** OOPS, Operating Systems, Computer Networks, DBMS  
**Format:** Interviewer-style questions + explanations + scenarios + follow-ups

---

# PART 1 — OOPS: TOP 30 QUESTIONS

## 1. 🔥 What are the four pillars of OOP?

The four pillars are:

1. **Encapsulation**
2. **Abstraction**
3. **Inheritance**
4. **Polymorphism**

### Encapsulation

Binding data and methods together inside a class and controlling access to the data.

```cpp
class BankAccount {
private:
    double balance;

public:
    void deposit(double amount) {
        balance += amount;
    }
};
```

The user cannot directly modify `balance`.

### Abstraction

Showing only necessary details and hiding implementation.

Example: when you use an ATM, you know:

> Insert card → enter PIN → withdraw money

You don't need to know how the bank internally processes the transaction.

### Inheritance

One class acquiring properties/behavior of another.

```cpp
class Animal {
public:
    void eat() {}
};

class Dog : public Animal {
};
```

Dog inherits `eat()`.

### Polymorphism

Same interface, different behavior.

```cpp
Animal* a = new Dog();
a->sound();
```

The actual object's implementation can be called at runtime.

### Interview follow-up

**Which OOP principle is most useful for changing implementation without affecting users?**

→ **Abstraction + polymorphism**

---

## 2. 🔥 What is the difference between abstraction and encapsulation?

### Encapsulation

Focuses on:

> **How do I protect data?**

Example:

```cpp
class Employee {
private:
    int salary;
};
```

### Abstraction

Focuses on:

> **What should the user see?**

Example:

```cpp
class Payment {
public:
    virtual void pay() = 0;
};
```

The user only knows `pay()` exists. Internal payment processing is hidden.

### Easy way to remember

**Encapsulation = data hiding**

**Abstraction = implementation hiding**

---

## 3. 🔥 What is polymorphism?

Polymorphism means:

> **One interface, multiple implementations.**

There are two major forms.

### Compile-time polymorphism

Usually achieved through:

- Function overloading
- Operator overloading

```cpp
void print(int x);
void print(string x);
```

The compiler decides which function to call.

### Runtime polymorphism

Usually achieved using:

- Inheritance
- Virtual functions

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal";
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Bark";
    }
};
```

---

## 4. 🔥 Overloading vs Overriding

### Overloading

Same function name, different parameters.

```text
add(int, int)
add(double, double)
```

Usually compile-time polymorphism.

### Overriding

Child class provides its own implementation of a parent method.

```cpp
class Animal {
public:
    virtual void sound() {}
};

class Dog : public Animal {
public:
    void sound() override {}
};
```

| Overloading | Overriding |
|---|---|
| Same class usually | Parent-child |
| Different parameters | Same signature |
| Compile time | Runtime |
| No inheritance required | Requires inheritance |

---

## 5. 🔥 What is inheritance?

Inheritance allows a child class to acquire properties and behavior from a parent class.

```cpp
class Vehicle {
public:
    void start() {}
};

class Car : public Vehicle {
};
```

Car automatically gets `start()`.

### Types

- Single
- Multilevel
- Hierarchical
- Multiple
- Hybrid

---

## 6. What is multiple inheritance?

A class inherits from multiple classes.

```cpp
class A {};
class B {};

class C : public A, public B {};
```

C gets features from A and B.

### Problem

If A and B both contain the same method, ambiguity can occur.

This is one reason languages such as Java don't support traditional multiple class inheritance.

---

## 7. 🔥 What is the diamond problem?

Consider:

```text
        A
       / \
      B   C
       \ /
        D
```

D inherits from B and C, and both inherit from A.

D may receive **two copies of A**.

C++ solves this using **virtual inheritance**.

---

## 8. 🔥 What is an abstract class?

A class that cannot normally be instantiated and is designed to serve as a base class.

```cpp
class Animal {
public:
    virtual void sound() = 0;
};
```

`Animal` is abstract because `sound()` is pure virtual.

---

## 9. 🔥 Abstract class vs interface

### Abstract class

Can contain:

- Data
- Concrete methods
- Abstract methods
- Constructors

### Interface

Primarily defines a contract.

For example:

```text
Payment
 ├── UPI
 ├── CreditCard
 └── NetBanking
```

Each must implement:

```text
pay()
```

### Interview answer

Use an interface when different unrelated classes need to follow the same contract.

Use an abstract class when classes share common state/implementation.

---

## 10. 🔥 What is a virtual function?

A virtual function allows **runtime polymorphism**.

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal";
    }
};
```

If:

```cpp
Animal* a = new Dog();
a->sound();
```

the `Dog` implementation is called.

Without `virtual`, behavior can be resolved based on the pointer/reference type instead.

---

## 11. What is a pure virtual function?

A virtual function declared with `= 0`.

```cpp
virtual void sound() = 0;
```

It forces derived classes to provide an implementation.

A class containing a pure virtual function becomes abstract.

---

## 12. What is a constructor?

A constructor initializes an object.

```cpp
class Student {
public:
    Student() {
        cout << "Created";
    }
};
```

It has:

- Same name as class
- No return type
- Automatically called when object is created

---

## 13. What is a destructor?

A destructor is called when an object is destroyed.

```cpp
~Student() {
}
```

It's commonly used for resource cleanup.

For example:

```text
Object owns file
Object destroyed
       ↓
File closed
```

---

## 14. 🔥 What is a copy constructor?

It creates an object using another object.

```cpp
Student(Student &s) {
    name = s.name;
}
```

Used when objects need to be copied.

Important follow-up:

> What happens if the object contains pointers?

That's where **shallow vs deep copy** comes in.

---

## 15. 🔥 Shallow copy vs deep copy

Suppose:

```cpp
int *p;
```

### Shallow copy

Copies the pointer.

```text
Object A ──→ Memory X
Object B ──→ Memory X
```

Both point to the same memory.

Potential problem:

> One object deletes it → other pointer becomes invalid.

### Deep copy

Copies the actual data.

```text
Object A ──→ Memory X

Object B ──→ Memory Y
```

---

## 16. What is the `this` pointer?

`this` points to the current object.

```cpp
class Student {
    int age;

public:
    void setAge(int age) {
        this->age = age;
    }
};
```

The first `age` is the member variable.

The second is the parameter.

---

## 17. Can a static function use `this`?

**No.**

Because `this` belongs to a particular object.

A static method belongs to the class itself.

```cpp
Student::show();
```

There isn't necessarily a specific object associated with the call.

---

## 18. 🔥 Composition vs inheritance

### Inheritance

**IS-A**

```text
Dog IS-A Animal
```

### Composition

**HAS-A**

```text
Car HAS-A Engine
```

Usually composition is preferred when objects are built from other objects.

---

## 19. What is association?

Association represents a relationship between objects.

Example:

```text
Teacher ───── Student
```

A teacher interacts with students but doesn't necessarily own them.

---

## 20. Aggregation vs composition

Both represent HAS-A relationships.

### Aggregation

Weak ownership.

```text
Department → Professor
```

Professor can exist independently.

### Composition

Strong ownership.

```text
House → Rooms
```

If the house is destroyed, its rooms conceptually belong to that composition.

---

## 21. 🔥 What are access modifiers?

Three major C++ modifiers:

### public

Accessible from anywhere.

### private

Accessible only inside class/friends.

### protected

Accessible inside class and derived classes.

---

## 22. What is data hiding?

Preventing direct access to internal data.

```cpp
class Account {
private:
    double balance;
};
```

The user must interact through controlled methods.

---

## 23. What is a friend function?

A friend function can access private/protected members of a class.

```cpp
class A {
private:
    int x;

friend void display(A);
};
```

Use it carefully because it weakens encapsulation.

---

## 24. 🔥 What is dynamic binding?

Binding means deciding which implementation a function call refers to.

### Static binding

Compile time.

### Dynamic binding

Runtime.

Virtual functions enable dynamic dispatch in C++.

---

## 25. What is coupling?

Coupling measures how dependent one component is on another.

### High coupling

Components strongly depend on each other.

Bad for maintainability.

### Low coupling

Components are relatively independent.

Generally desirable.

---

## 26. What is cohesion?

Cohesion measures how closely related responsibilities inside a module/class are.

High cohesion is desirable.

Example:

```text
PaymentService
 ├── processPayment()
 ├── refundPayment()
 └── validatePayment()
```

These responsibilities are related.

---

## 27. 🔥 What are SOLID principles?

### S — Single Responsibility

One class should have one reason to change.

### O — Open/Closed

Open for extension, closed for modification.

### L — Liskov Substitution

Child objects should be usable wherever parent objects are expected.

### I — Interface Segregation

Don't force classes to implement unnecessary methods.

### D — Dependency Inversion

Depend on abstractions rather than concrete implementations.

---

## 28. Explain Liskov Substitution Principle with an example.

Suppose:

```text
Bird
 └── Penguin
```

If `Bird` requires:

```cpp
fly()
```

Penguin cannot properly satisfy that abstraction.

So the abstraction is wrong.

The child should be substitutable for its parent without breaking expected behavior.

---

## 29. 🔥 Design a payment system using OOP.

A good design:

```text
Payment
   |
   +-- UPI
   +-- CreditCard
   +-- NetBanking
   +-- Wallet
```

Define common behavior:

```cpp
class Payment {
public:
    virtual void pay(double amount) = 0;
};
```

Each payment method implements `pay()`.

Now adding:

```text
CryptoPayment
```

doesn't require changing existing payment logic.

That's **polymorphism + abstraction + Open/Closed Principle**.

---

## 30. 🔥 Design a parking lot using OOP.

Possible objects:

```text
ParkingLot
Floor
ParkingSpot
Vehicle
Ticket
Payment
```

Vehicle could have:

```text
Car
Bike
Truck
```

Parking spots could have:

```text
BikeSpot
CarSpot
TruckSpot
```

The interviewer is testing whether you can convert a real-world problem into **classes, objects, relationships and responsibilities**.

---

# PART 2 — OPERATING SYSTEMS: TOP 30 QUESTIONS

## 1. 🔥 What is an operating system?

An OS is software that manages:

- CPU
- Memory
- Files
- Devices
- Processes
- Security

It acts as an intermediary between applications and hardware.

```text
Application
     ↓
Operating System
     ↓
Hardware
```

---

## 2. 🔥 Process vs Program

### Program

Passive code stored on disk.

### Process

A program currently executing.

Example:

```text
Chrome executable → Program
Running Chrome → Process
```

---

## 3. 🔥 Process vs Thread

### Process

Has its own address space/resources.

### Thread

Execution unit inside a process.

Threads of the same process generally share:

- Code
- Data
- Heap

but each thread has its own:

- Stack
- Registers
- Program counter

---

## 4. Why are threads faster than processes?

Creating and switching between threads generally requires fewer resources because threads share the process's address space/resources.

Processes have stronger isolation but greater overhead.

---

## 5. 🔥 What happens when you execute a program?

Example:

```bash
./app
```

Roughly:

```text
Executable
 ↓
OS loads program
 ↓
Creates process
 ↓
Allocates virtual address space
 ↓
Creates execution context
 ↓
Scheduler assigns CPU
 ↓
Instructions execute
```

---

## 6. 🔥 What is a PCB?

PCB = **Process Control Block**.

The OS stores process information such as:

- Process ID
- Process state
- CPU registers
- Program counter
- Scheduling information
- Memory-management information

Think of it as the OS's record for a process.

---

## 7. 🔥 What are process states?

Common states:

```text
New
 ↓
Ready
 ↓
Running
 ↓
Waiting/Blocked
 ↓
Ready
 ↓
Terminated
```

For example, a process waiting for disk I/O moves from running to waiting.

---

## 8. 🔥 What is context switching?

Suppose CPU executes:

```text
Process A
```

OS interrupts it and switches to:

```text
Process B
```

The OS saves A's state and loads B's state.

That's context switching.

It has overhead because the CPU isn't doing useful application work during the switch itself.

---

## 9. 🔥 What is CPU scheduling?

Multiple processes compete for CPU.

The scheduler decides:

> Which process should execute next?

Goals include:

- High CPU utilization
- High throughput
- Low waiting time
- Low response time
- Fairness

---

## 10. 🔥 FCFS scheduling

First Come First Serve.

The process that arrives first executes first.

### Advantage

Simple.

### Disadvantage

**Convoy effect.**

A long process can make many short processes wait.

---

## 11. SJF scheduling

Shortest Job First executes the process with the shortest expected CPU burst.

Can minimize average waiting time under ideal assumptions.

Problem:

> How do we know the future CPU burst length?

Also, long jobs can suffer starvation.

---

## 12. 🔥 Round Robin

Each process receives a time quantum.

Example:

```text
P1 → 10ms
P2 → 10ms
P3 → 10ms
P1 → ...
```

Good for interactive systems.

If quantum is too small:

> Too many context switches.

If too large:

> It starts behaving like FCFS.

---

## 13. Priority scheduling

Processes have priorities.

Highest priority runs first.

Problem:

> Low-priority processes may starve.

Solution:

**Aging**

Gradually increase the priority of waiting processes.

---

## 14. 🔥 What is starvation?

A process waits indefinitely because other processes continuously get preference.

Example:

```text
High-priority jobs keep arriving.
Low-priority job never executes.
```

---

## 15. Starvation vs deadlock

### Starvation

A process waits indefinitely because it doesn't get resources/CPU.

### Deadlock

Processes wait for each other and none can proceed.

---

## 16. 🔥 What is a race condition?

Suppose:

```cpp
counter++;
```

Two threads execute it simultaneously.

Internally it may involve:

```text
Read
Modify
Write
```

Two threads can interleave these operations and produce an incorrect result.

---

## 17. 🔥 What is a critical section?

A portion of code accessing shared resources.

Example:

```cpp
lock();

counter++;

unlock();
```

`counter++` is protected because multiple threads shouldn't modify it simultaneously.

---

## 18. 🔥 What is a mutex?

Mutex = Mutual Exclusion.

It allows only one thread at a time to enter a protected critical section.

```text
Thread A → locks mutex
Thread B → waits
Thread A → unlocks
Thread B → proceeds
```

---

## 19. 🔥 Mutex vs semaphore

### Mutex

Usually used for mutual exclusion.

One owner locks/unlocks it.

### Semaphore

A counter used for controlling access/signaling.

Example:

```text
10 database connections
```

A semaphore can have value:

```text
10
```

allowing up to 10 users to acquire a permit.

---

## 20. 🔥 What is deadlock?

Deadlock occurs when processes/threads wait indefinitely for resources held by each other.

Example:

```text
Thread A
holds Lock 1
waits for Lock 2

Thread B
holds Lock 2
waits for Lock 1
```

Both are stuck.

---

## 21. 🔥 Four conditions for deadlock

All four must hold:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

---

## 22. How can deadlock be prevented?

Break at least one of the four conditions.

For example:

Always acquire locks in a fixed order.

```text
Lock A
then
Lock B
```

instead of allowing:

```text
Thread 1: A → B
Thread 2: B → A
```

---

## 23. 🔥 What is virtual memory?

Virtual memory allows processes to use a virtual address space that is mapped to physical memory.

It gives applications the abstraction that they have their own large memory space.

It can also use disk as backing storage when RAM is insufficient, although disk is much slower than RAM.

---

## 24. 🔥 What is paging?

Memory is divided into fixed-size:

```text
Pages → virtual memory
Frames → physical memory
```

The OS maps pages to frames.

---

## 25. What is a page fault?

A process accesses a page that isn't currently in physical RAM.

The OS must load it from secondary storage.

This is expensive compared with RAM access.

---

## 26. What is a page table?

It maps:

```text
Virtual Page Number
        ↓
Physical Frame Number
```

The OS/MMU uses it to translate virtual addresses.

---

## 27. 🔥 What is TLB?

TLB = Translation Lookaside Buffer.

It's a small, fast cache containing recent virtual-to-physical address translations.

Without it, the system may need to access the page table repeatedly.

---

## 28. What is fragmentation?

### Internal fragmentation

Allocated memory contains unused space inside an allocated block.

### External fragmentation

Enough total free memory exists, but it's scattered into small pieces.

---

## 29. Stack vs Heap

### Stack

Typically contains:

- Function call frames
- Local variables
- Return information

Usually automatically managed.

### Heap

Used for dynamic memory allocation.

```cpp
int* p = new int(10);
```

The allocated integer is on the heap.

---

## 30. 🔥 What is a system call?

A system call is a controlled interface through which a user program requests OS services.

Examples:

```text
open()
read()
write()
fork()
exec()
```

For example, `read()` may request the OS to read data from a file/device.

---

# PART 3 — COMPUTER NETWORKS: TOP 30 QUESTIONS

## 1. 🔥 What happens when you type google.com?

This is probably the **single most important CN question**.

Simplified flow:

```text
Browser
 ↓
DNS lookup
 ↓
IP address
 ↓
TCP connection
 ↓
TLS handshake
 ↓
HTTP request
 ↓
Server
 ↓
HTTP response
 ↓
Browser renders page
```

You should be able to explain each stage.

---

## 2. 🔥 What is a computer network?

A collection of interconnected devices that communicate and exchange data.

Examples:

- LAN
- WAN
- Internet

---

## 3. 🔥 What is the OSI model?

Seven layers:

```text
7 Application
6 Presentation
5 Session
4 Transport
3 Network
2 Data Link
1 Physical
```

Mnemonic:

> **All People Seem To Need Data Processing**

---

## 4. What is TCP/IP model?

Commonly represented as:

```text
Application
Transport
Internet
Link
```

It is the practical architecture underlying the Internet.

---

## 5. 🔥 TCP vs UDP

### TCP

- Connection-oriented
- Reliable
- Ordered
- Flow control
- Congestion control

### UDP

- Connectionless
- No guaranteed delivery
- Lower overhead
- Useful when timeliness matters

---

## 6. 🔥 Where would you use UDP?

Examples:

- Video conferencing
- Online gaming
- DNS
- Real-time streaming

Why?

Because sometimes receiving the newest data quickly is more important than retransmitting every lost packet.

---

## 7. Where would you use TCP?

Examples:

- Web applications
- File transfers
- Email
- Database connections

When reliable ordered delivery matters.

---

## 8. 🔥 What is TCP three-way handshake?

```text
Client → SYN
Server → SYN + ACK
Client → ACK
```

It establishes the connection and allows both sides to synchronize sequence numbers and confirm communication capability.

---

## 9. What is TCP four-way termination?

A typical graceful close involves:

```text
FIN
ACK
FIN
ACK
```

Each direction is closed independently.

---

## 10. 🔥 What is DNS?

DNS translates domain names into IP addresses.

```text
google.com
     ↓
IP address
```

Humans prefer names.

Networks need addresses.

---

## 11. What happens if DNS doesn't work?

You may not be able to resolve:

```text
google.com
```

into its IP address.

However, existing connections or cached DNS results may continue working for some time.

---

## 12. 🔥 What is HTTP?

HTTP is an application-layer protocol used for communication between clients and servers.

Example:

```http
GET /users/123
```

Server:

```text
HTTP 200
```

with response data.

---

## 13. 🔥 HTTP vs HTTPS

HTTPS is HTTP over TLS.

HTTPS provides:

- Encryption
- Integrity
- Server authentication

A certificate helps establish trust in the server's identity.

---

## 14. 🔥 What is an HTTP status code?

Important ones:

```text
200 → OK
201 → Created
400 → Bad Request
401 → Unauthorized
403 → Forbidden
404 → Not Found
500 → Internal Server Error
```

---

## 15. GET vs POST

### GET

Used to retrieve data.

Should generally be safe/idempotent.

### POST

Used to submit data or create/process a resource.

Example:

```text
GET /products
POST /orders
```

---

## 16. 🔥 What is REST?

REST is an architectural style for designing networked APIs.

A RESTful API typically treats things as resources.

Example:

```text
GET /users
GET /users/10
POST /users
DELETE /users/10
```

---

## 17. 🔥 What is an IP address?

An IP address identifies a network interface/address at the IP layer.

IPv4 uses:

```text
32 bits
```

IPv6 uses:

```text
128 bits
```

---

## 18. Public vs private IP

### Private IP

Used within private networks.

Examples:

```text
192.168.x.x
10.x.x.x
172.16.x.x – 172.31.x.x
```

### Public IP

Globally routable on the Internet.

---

## 19. 🔥 What is NAT?

NAT = Network Address Translation.

It allows private network devices to communicate through a public IP.

```text
Laptop
192.168.1.5
    ↓
Router/NAT
    ↓
Public IP
    ↓
Internet
```

---

## 20. Router vs Switch

### Switch

Connects devices within a local network and forwards frames based primarily on MAC addresses.

### Router

Connects different networks and forwards packets based on IP addresses.

---

## 21. Hub vs switch

### Hub

Broadcasts incoming data to all ports.

### Switch

Learns MAC addresses and forwards traffic to the appropriate port.

Therefore switches are much more efficient.

---

## 22. 🔥 What is MAC address?

A MAC address is a link-layer hardware/interface address used within local network communication.

IP addresses operate at the network layer.

---

## 23. What is ARP?

ARP maps:

```text
IP address
    ↓
MAC address
```

within an IPv4 local network.

Example:

> “Who has 192.168.1.10?”

The device owning it replies with its MAC address.

---

## 24. 🔥 What is a port?

A port identifies a service/process endpoint at the transport layer.

Examples:

```text
HTTP  → 80
HTTPS → 443
DNS   → 53
SSH   → 22
```

IP identifies the host/network interface.

Port helps identify the service.

---

## 25. What is a socket?

A socket is an endpoint for network communication.

Conceptually:

```text
IP + Port + Protocol
```

identifies a communication endpoint.

---

## 26. 🔥 What is a load balancer?

It distributes incoming traffic across multiple servers.

```text
Users
  ↓
Load Balancer
  ↓
----------------
↓       ↓      ↓
S1      S2     S3
```

Benefits:

- Scalability
- Availability
- Fault tolerance
- Better traffic distribution

---

## 27. What is a proxy?

A proxy acts as an intermediary between client and destination.

```text
Client
 ↓
Proxy
 ↓
Server
```

It can provide:

- Caching
- Filtering
- Access control
- Anonymity
- Routing

---

## 28. 🔥 Reverse proxy vs forward proxy

### Forward proxy

Acts on behalf of clients.

```text
Client → Forward Proxy → Internet
```

### Reverse proxy

Acts on behalf of servers.

```text
Internet → Reverse Proxy → Backend
```

Nginx is commonly used as a reverse proxy.

---

## 29. 🔥 What is latency vs bandwidth?

### Latency

Time required for data to travel from source to destination.

### Bandwidth

Maximum amount of data that can be transmitted per unit time.

Think:

> Latency = how long the road takes.

> Bandwidth = how many vehicles the road can carry.

---

## 30. 🔥 How would you design a network for millions of users?

You would potentially use:

```text
Users
 ↓
DNS
 ↓
CDN
 ↓
Load Balancer
 ↓
Multiple Application Servers
 ↓
Cache
 ↓
Database
```

Now you are combining **CN + OS + DBMS + System Design**.

---

# PART 4 — DBMS: TOP 30 QUESTIONS

## 1. 🔥 What is DBMS?

A DBMS is software that allows applications to:

- Store data
- Retrieve data
- Update data
- Delete data
- Manage concurrency
- Provide security
- Recover from failures

Examples:

- MySQL
- PostgreSQL
- Oracle
- SQL Server

---

## 2. DBMS vs file system

Files can store data, but DBMS provides:

- Querying
- Transactions
- Concurrency control
- Constraints
- Indexing
- Recovery
- Security

For a banking system, simply storing account information in files would be inadequate.

---

## 3. 🔥 DBMS vs RDBMS

RDBMS is a type of DBMS based on the relational model.

Data is represented using:

```text
Tables
Rows
Columns
Relationships
```

Examples:

```text
MySQL
PostgreSQL
Oracle
```

---

## 4. What is a table?

A table stores data in rows and columns.

Example:

```text
Student

ID | Name | Age
1  | Ravi | 21
2  | John | 22
```

---

## 5. 🔥 What is a primary key?

A primary key uniquely identifies each row.

Properties:

- Unique
- Not NULL

---

## 6. 🔥 What is a foreign key?

A foreign key references a key in another table.

Example:

```text
Student
---------
student_id

Order
---------
order_id
student_id ← FK
```

It establishes relationships and can enforce referential integrity.

---

## 7. Primary key vs unique key

A primary key:

- Uniquely identifies rows
- Cannot be NULL
- One primary key constraint per table

A table can generally have multiple unique constraints, depending on DBMS behavior.

---

## 8. 🔥 What is normalization?

Normalization organizes data to reduce unnecessary redundancy and anomalies.

Example of bad design:

```text
OrderID
CustomerName
CustomerPhone
Product
```

Customer information gets repeated for every order.

Normalization separates entities into related tables.

---

## 9. 🔥 Explain 1NF.

First Normal Form generally means:

- Atomic values
- No repeating groups

Bad:

```text
PhoneNumbers = "9876, 8765, 7654"
```

Better:

Separate values into rows/related structure depending on the model.

---

## 10. 🔥 Explain 2NF.

A relation is in 2NF when:

- It is in 1NF
- No non-key attribute depends on only part of a composite candidate key

This removes **partial dependency**.

---

## 11. 🔥 Explain 3NF.

A relation is in 3NF when:

- It is in 2NF
- Non-key attributes don't depend transitively on another non-key attribute

In simple terms:

> Non-key attributes should depend on the key, the whole key, and nothing but the key.

---

## 12. What is denormalization?

Intentionally introducing redundancy to improve performance or simplify reads.

For example, duplicating frequently accessed information so that an expensive join isn't needed.

Trade-off:

```text
More redundancy
     ↓
Potentially faster reads
     ↓
Harder updates / consistency management
```

---

## 13. 🔥 What are joins?

Joins combine rows from tables based on related columns.

Major types:

- INNER
- LEFT
- RIGHT
- FULL OUTER
- CROSS
- SELF

---

## 14. 🔥 INNER JOIN

Returns matching rows from both tables.

```sql
SELECT *
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.id;
```

Only employees with matching departments are returned.

---

## 15. 🔥 LEFT JOIN

Returns:

> All rows from left table + matching rows from right table.

If no match exists, right-side columns are NULL.

Very useful for:

> Finding entities that have no corresponding record.

---

## 16. What is a self join?

Joining a table with itself.

Example:

```text
Employee
---------
id
name
manager_id
```

To find:

```text
Employee → Manager
```

you can join Employee to itself.

---

## 17. 🔥 WHERE vs HAVING

### WHERE

Filters rows before grouping.

### HAVING

Filters groups after aggregation.

Example:

```sql
SELECT department, COUNT(*)
FROM employees
WHERE salary > 50000
GROUP BY department
HAVING COUNT(*) > 5;
```

First employees with salary > 50k are selected.

Then grouped.

Then groups with more than 5 employees are retained.

---

## 18. 🔥 DELETE vs TRUNCATE vs DROP

### DELETE

Removes rows.

Can include:

```sql
WHERE
```

### TRUNCATE

Removes all rows efficiently in systems that support it.

### DROP

Removes the table/object itself.

---

## 19. 🔥 What is a transaction?

A transaction is a logical unit of database work.

Example:

```text
Transfer ₹10,000
```

Operations:

```text
Debit A
Credit B
```

Both should succeed or neither should take effect.

---

## 20. 🔥 Explain ACID.

### Atomicity

All or nothing.

### Consistency

Transaction moves DB between valid states according to constraints.

### Isolation

Concurrent transactions shouldn't improperly interfere with each other.

### Durability

Committed data survives failures according to the database's durability guarantees.

---

## 21. 🔥 What happens if a bank transaction crashes halfway?

Suppose:

```text
A = ₹50,000
B = ₹20,000

Debit A
CRASH
Credit B never happens
```

The database uses transactional mechanisms such as logging/recovery to ensure the incomplete transaction does not leave the database in an invalid state.

This demonstrates:

**Atomicity**

---

## 22. 🔥 What is concurrency control?

When multiple transactions execute simultaneously, the DBMS must ensure that their interaction doesn't violate correctness.

Example:

```text
T1 → withdraw ₹10,000
T2 → withdraw ₹10,000
```

Both may read the same balance incorrectly without proper control.

---

## 23. 🔥 What is a dirty read?

Transaction T1 reads data written by T2 before T2 commits.

If T2 rolls back, T1 read data that never actually became committed.

---

## 24. What is a non-repeatable read?

A transaction reads the same row twice and gets different values because another committed transaction modified it between the reads.

---

## 25. What is a phantom read?

A transaction repeats a query and finds additional/missing rows because another transaction inserted/deleted rows matching the query condition.

---

## 26. 🔥 What are isolation levels?

Common SQL isolation levels:

```text
Read Uncommitted
Read Committed
Repeatable Read
Serializable
```

Generally:

```text
More isolation
      ↓
More consistency
      ↓
Potentially less concurrency
```

Exact behavior varies by DBMS.

---

## 27. 🔥 What is an index?

An index is a data structure that helps the database locate rows more efficiently.

Without index:

```text
Scan millions of rows
```

With a suitable index:

```text
Use index
   ↓
Find matching entries
   ↓
Fetch rows
```

Common implementations include **B-tree/B+ tree variants** and hash indexes depending on DBMS/use case.

---

## 28. 🔥 What is the disadvantage of indexes?

Indexes aren't free.

They:

- Consume storage
- Increase write/update/delete cost
- Need maintenance

If you have:

```text
100 indexes
```

every insert/update may need to maintain many index structures.

Therefore:

> Don't blindly index every column.

---

## 29. 🔥 SQL vs NoSQL

### SQL

Good when you need:

- Strong relational structure
- Complex joins
- Transactions
- Strong consistency requirements

Examples:

```text
PostgreSQL
MySQL
Oracle
```

### NoSQL

Useful when you need:

- Flexible schema
- Certain high-scale access patterns
- Very high throughput
- Distributed data models

Examples:

```text
MongoDB
DynamoDB
Cassandra
```

The choice depends on workload, access patterns, consistency, scale, and data model—not simply "SQL is better."

---

## 30. 🔥 How would you design the database for an e-commerce application?

Possible entities:

```text
Users
Products
Categories
Orders
OrderItems
Payments
Addresses
Inventory
Reviews
```

Relationships:

```text
User
 ↓
Orders
 ↓
OrderItems
 ↓
Products
```

You would then consider:

- Primary/foreign keys
- Normalization
- Indexes
- Transactions
- Constraints
- Concurrency
- Query patterns

For example, placing an order may involve multiple changes that should be handled transactionally.

---

# 🚨 TOP 20 TO MEMORIZE TONIGHT

If you have limited time, prioritize these **20**:

### OOP

1. 🔥 Four pillars
2. 🔥 Abstraction vs encapsulation
3. 🔥 Overloading vs overriding
4. 🔥 Runtime polymorphism / virtual functions
5. 🔥 Abstract class vs interface

### OS

6. 🔥 Process vs thread
7. 🔥 Context switching
8. 🔥 CPU scheduling
9. 🔥 Race condition + critical section
10. 🔥 Mutex vs semaphore
11. 🔥 Deadlock + four conditions
12. 🔥 Virtual memory + paging

### CN

13. 🔥 What happens when you type google.com?
14. 🔥 TCP vs UDP
15. 🔥 TCP 3-way handshake
16. 🔥 HTTP vs HTTPS
17. 🔥 DNS
18. 🔥 Load balancer / reverse proxy

### DBMS

19. 🔥 ACID + bank transaction scenario
20. 🔥 Joins + normalization + indexing

---

# 🎯 HOW TO ANSWER TOMORROW

Don't memorize every answer word-for-word.

Use this structure:

### 1. Definition

> "A process is a program in execution."

### 2. Why?

> "The OS uses processes to isolate and manage running programs."

### 3. Real-world example

> "Chrome, VS Code, and Spotify can each run as separate processes."

### 4. Internal working

Explain what actually happens.

### 5. Trade-off / follow-up

> "Why not use threads everywhere?"

This style demonstrates **understanding instead of memorization**.

---

# 🔥 CROSS-SUBJECT QUESTIONS TO EXPECT

An interviewer may deliberately connect subjects.

## Example 1 — Login System

> **"Design a login system. What happens when a user clicks Login?"**

You could discuss:

### CN
HTTP/HTTPS → TCP → DNS

### DBMS
Query user → Index → Transaction

### OOP
User / Authentication / Database classes

### OS
Server process/thread → CPU scheduling

---

## Example 2 — Millions of Users

> **"You have 1 crore users accessing your application simultaneously. What happens?"**

You are now moving toward System Design:

```text
Users
  ↓
DNS
  ↓
Load Balancer
  ↓
Multiple Servers
  ↓
Cache
  ↓
Database
  ↓
Replication
```

---

# 🚨 FINAL NIGHT-BEFORE STRATEGY

If your interview is tomorrow, don't attempt to learn 120 answers equally.

Focus on:

### OOP
**Pillars → polymorphism → virtual functions → inheritance → abstraction → composition → SOLID**

### OS
**Process/thread → scheduling → context switch → race condition → mutex/semaphore → deadlock → virtual memory**

### CN
**DNS → TCP/UDP → handshake → HTTP/HTTPS → IP → NAT → ports → load balancer → proxy**

### DBMS
**Keys → normalization → joins → SQL → transactions → ACID → isolation → indexes → SQL vs NoSQL**

For each topic, practice answering **out loud** and let the interviewer challenge your answer with follow-ups.

---

# 20 RAPID-FIRE QUESTIONS

Before sleeping, make sure you can answer these without looking:

1. What are the four pillars of OOP?
2. Abstraction vs encapsulation?
3. Overloading vs overriding?
4. Why do we need virtual functions?
5. Process vs thread?
6. What is a context switch?
7. What is a race condition?
8. Mutex vs semaphore?
9. What are the four conditions for deadlock?
10. What is virtual memory?
11. What happens when you type `google.com`?
12. TCP vs UDP?
13. Explain TCP 3-way handshake.
14. HTTP vs HTTPS?
15. What is DNS?
16. Primary key vs foreign key?
17. What is normalization?
18. Explain joins.
19. Explain ACID with a banking example.
20. What is an index and why can too many indexes be bad?

**If you can confidently explain these 20 and handle follow-up questions, you will have a strong fundamentals base for the interview.**
