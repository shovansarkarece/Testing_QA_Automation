# 🏛️ JavaScript OOP (Object Oriented Programming)

> OOP means organising code around **objects**: data and actions kept together.
> Click **▶ Show output** under an example to see what it prints.

## 📚 Contents

1. [Object](#1-object)
2. [Class and object](#2-class-and-object)
3. [Constructor](#3-constructor)
4. [The this keyword](#4-the-this-keyword)
- [The four pillars of OOP](#the-four-pillars-of-oop)

5. [Encapsulation](#5-encapsulation)
6. [Getters and setters](#6-getters-and-setters)
7. [Inheritance](#7-inheritance)
8. [Overriding and super](#8-overriding-and-super)
9. [Overloading](#9-overloading)
10. [Polymorphism](#10-polymorphism)
11. [Abstraction](#11-abstraction)
12. [Static](#12-static)
13. [Built-in objects](#13-built-in-objects)
14. [Quick recap](#14-quick-recap)

```mermaid
flowchart TD
    A["OOP"] --> B["Class and Object"]
    A --> C["Encapsulation<br/>protect data"]
    A --> D["Inheritance<br/>reuse code"]
    A --> E["Polymorphism<br/>one action, many forms"]
    A --> F["Abstraction<br/>hide details"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c0
```

---

## 1. Object

An **object** holds **properties** (data) and **methods** (actions).

```mermaid
flowchart LR
    A["user object"] --> B["property<br/>name: Mukesh"]
    A --> C["property<br/>role: QA Trainer"]
    A --> D["method<br/>teach"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
```

### Way 1: Object literal `{ }`

```javascript
const user = {
    name: "Mukesh",
    role: "QA Trainer"
};
console.log(user.name + " - " + user.role);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Mukesh - QA Trainer
```

</details>

### Way 2: `new Object()`

```javascript
const person = new Object();
person.firstName = "Suva";
person.lastName = "Sarkar";
console.log(person);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
{ firstName: 'Suva', lastName: 'Sarkar' }
```

</details>

> ⚠️ Use `=` to add a property. `person.firstName: "Suva"` is an error.

### Way 3: Constructor function

```javascript
function Person() {
    this.firstName = "Suva";
    this.lastName = "Sarkar";
    this.getName = function () {
        return `${this.firstName} ${this.lastName}`;
    };
}
const p = new Person();
console.log(p.getName());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Suva Sarkar
```

</details>

---

## 2. Class and object

A **class** is a **blueprint**. An **object** (instance) is a real item made from it.

```mermaid
flowchart LR
    A["class Student<br/>blueprint"] -->|"new"| B["student1<br/>Navneet"]
    A -->|"new"| C["student2<br/>Sagarika"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class Person {
    firstName = "Jhon";
    lastName = "Dee";

    getName() {
        return `The name of the person is ${this.firstName} ${this.lastName}`;
    }
}
const person1 = new Person();
console.log(person1.getName());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
The name of the person is Jhon Dee
```

</details>

Inside a class, write properties **without** `let`, `const` or `var`.

### Practice: add properties after creating the object

**`Student.js`**

```javascript
// Student class acts as a blueprint for creating student objects
class Student
{
    // Method to represent assignment submission behaviour
    assignment()
    {
        console.log("Student can submit assignment");
    }

    // Method to represent attendance rule
    attendence()
    {
        console.log("Student have to attend every class");
    }

    // Method to represent interview process after course completion
    interview()
    {
        console.log("Student have to attend interview after batch ends");
    }
}

// Creating first object (instance) of Student class
let student1 = new Student();

// Adding properties dynamically to student1 object
student1.name = "Navneet";
student1.role = "SDET";
student1.phonenumber = [13245, 78945];

// Creating second object (instance) of Student class
let student2 = new Student();

// Adding properties dynamically to student2 object
student2.name = "Sagarika";
student2.role = "SDET2";
student2.phonenumber = [48594, 14592];

// Adding extra properties only to student2
student2.address = "Bangalore";
student2.salary = 10000;

// Accessing properties from different objects
console.log(student2.role + " " + student1.name);

// Accessing a property that does not exist on student1
// This will print undefined
console.log(student1.salary);

// Calling methods using object references
student1.attendence();
student2.interview();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
SDET2 Navneet
undefined
Student have to attend every class
Student have to attend interview after batch ends
```

</details>

```mermaid
flowchart TD
    A["class Student<br/>assignment, attendence, interview"] --> B["student1<br/>name, role, phonenumber"]
    A --> C["student2<br/>name, role, phonenumber, address, salary"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

- Each object has **its own properties**.
- All objects **share the methods** of the class.
- `student1.salary` was never added, so it is `undefined`.

### Class expression

A class can also be stored in a variable.

```javascript
const Animal = class {
    sound = "Woof";
};
console.log(new Animal().sound);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Woof
```

</details>

> ⚠️ Declaring the same class or `let` name twice gives a `SyntaxError`.

### Normal object vs class object

```mermaid
flowchart LR
    A{"How many similar objects?"} -->|"only one"| B["object literal<br/>config, API response"]
    A -->|"many"| C["class<br/>test users, page objects"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

| Normal object `{ }` | Class object |
|---|---|
| Created directly | Created with `new` |
| No class, no constructor | Uses class and constructor |
| Small, one-time data | Many objects from one blueprint |
| Not made for reuse | Reusable and scalable |

---

## 3. Constructor

The **constructor** is a special method. It **runs automatically** when you write `new`.

```mermaid
flowchart LR
    A["new User"] --> B["empty object is made"] --> C["constructor runs"] --> D["this.name is filled"] --> E["object is returned"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
```

```javascript
class User {
    constructor(name, role) {
        this.name = name;
        this.role = role;
    }
    teach() {
        console.log(`${this.name} is teaching Automation`);
    }
}
let user1 = new User("Mukesh", "Trainer");
let user2 = new User("Mahesh", "Student");
user1.teach();
user2.teach();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Mukesh is teaching Automation
Mahesh is teaching Automation
```

</details>

### Example from the class PDF

```javascript
class Student {
    constructor(name, role) {
        this.fname = name;
        this.userrole = role;
    }
    greet() {
        console.log("Hello " + this.fname + " " + this.userrole);
    }
}
let s1 = new Student("Ramesh", "Java");
s1.greet();
let s2 = new Student("Suresh", "JS");
s2.greet();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello Ramesh Java
Hello Suresh JS
```

</details>

### Practice: constructor with properties

**`Employee.js`**

```javascript
class Employee
{
    // properties
    empID;
    empName;

    // constructor → initialize object data
    constructor(empID, empName)
    {
        this.empID = empID;
        this.empName = empName;
    }

    // method → should use THIS object
    showEmployeeDetails()
    {
        console.log("Employee Name " + this.empName);
        console.log("Employee ID " + this.empID);
    }
}

// Creating objects
let emp1 = new Employee(111, "Gurmilan");
let emp2 = new Employee(222, "Archana");

// Calling methods
emp2.showEmployeeDetails();
emp1.showEmployeeDetails();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Employee Name Archana
Employee ID 222
Employee Name Gurmilan
Employee ID 111
```

</details>

### Practice: default values

If you send no value, the **default** is used.

**`Employee.js`**

```javascript
// Employee class is a blueprint to create employee objects
class Employee
{
    /*
     constructor is a special method
     It runs automatically when an object is created using 'new'
     this keyword refers to the current object
     Default values are used if no arguments are passed
    */
    constructor(empID = 0, empName = "Ramji", empEmail = "ram@email.com", empPhone = "0000")
    {
        this.employeeID = empID;
        this.employeeName = empName;
        this.employeeEmail = empEmail;
        this.employeePhone = empPhone;
    }

    // Method to display employee details
    showEmploeeDetails()
    {
        console.log("Employee Name " + this.employeeName);   // currentObject.employeeName
        console.log("Employee ID " + this.employeeID);
        console.log("Employee Email " + this.employeeEmail);
        console.log("Employee Phone " + this.employeePhone);
    }

    // Employee role related methods
    dev()
    {
        console.log("Dev Role");
    }

    qa()
    {
        console.log("QA Role");
    }

    devops()
    {
        console.log("DevOps Role");
    }
}

// Creating objects of Employee class with constructor values
let emp1 = new Employee(111, "Gurmilan", "gurmilan@gmail.com", 5645614);
let emp2 = new Employee(222, "Adinath", "adinath@gmail.com", 889966);
let emp3 = new Employee(111, "Bindu", "Bindu@gmail.com", 96969);

// Creating object without passing arguments
// Default constructor values will be used
let emp4 = new Employee();

/**/
 //Accessing properties directly (commented for reference)
 console.log(emp1.employeePhone);
 console.log(emp2.employeeID);
 console.log(emp3.employeeEmail);
 console.log(emp4.employeeEmail);


// Calling method using object reference
emp2.showEmploeeDetails();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5645614
222
Bindu@gmail.com
ram@email.com
Employee Name Adinath
Employee ID 222
Employee Email adinath@gmail.com
Employee Phone 889966
```

</details>

```mermaid
flowchart TD
    A{"Values sent to new Employee?"} -->|"yes"| B["emp1: 111, Gurmilan"]
    A -->|"no"| C["emp4: 0, Ramji, ram@email.com"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

> 💡 `emp1` and `emp3` both use ID `111`. JavaScript allows it, but a real employee ID should be unique.

### Set a name, then change it

```mermaid
flowchart LR
    A["new Person - Ajay"] --> B["this.name = Ajay"] -->|"person.name = Vikas"| C["this.name = Vikas"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class Person {
    constructor(name) {
        this.name = name;
    }
}

const person = new Person('Ajay');
console.log(person.name);

person.name = 'Vikas';
console.log(person.name);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Ajay
Vikas
```

</details>

The property is open, so **anyone can change it** to anything, even an empty value. Getters and setters (section 6) help with that.

### Change default properties with a constructor

```javascript
class Numbers {
    num1 = 10;
    num2 = 20;
    constructor(a = this.num1, b = this.num2) {
        this.num1 = a;
        this.num2 = b;
    }
    add() {
        return this.num1 + this.num2;
    }
}
console.log(new Numbers().add());
console.log(new Numbers(50, 50).add());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
30
100
```

</details>

### Constructor with parent and child

A child class that has its own constructor **must call `super()`** before using `this`.

```mermaid
flowchart LR
    A["new Son"] --> B["Son constructor starts"] --> C["super<br/>Father constructor runs"] --> D["rest of Son constructor"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
```

```javascript
class Father {
    constructor(msg) {
        console.log("Father got: " + msg);
    }
}
class Son extends Father {
    constructor(msg) {
        super(msg);
        console.log("Son got: " + msg);
    }
}
new Son("Hello");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Father got: Hello
Son got: Hello
```

</details>

| Who has a constructor? | What happens with `new Son()` |
|---|---|
| Only Father | Father constructor runs |
| Only Son | Son constructor runs (needs `super()`) |
| Both | `super()` runs Father first, then Son continues |

---

## 4. The `this` keyword

`this` means **the current object**, the one that called the method.

```mermaid
flowchart LR
    A["emp2.showEmployeeDetails"] --> B["this = emp2"] --> C["prints Archana, 222"]
    D["emp1.showEmployeeDetails"] --> E["this = emp1"] --> F["prints Gurmilan, 111"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c0
```

One method, different object, different result. See the `Employee` example above.

---

## The four pillars of OOP

```mermaid
flowchart TD
    A["OOP in JavaScript"] --> B["Encapsulation<br/>Yes"]
    A --> C["Inheritance<br/>Partially"]
    A --> D["Polymorphism<br/>Partially"]
    A --> E["Abstraction<br/>Partially"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
```

| Pillar | Definition | In JavaScript? |
|---|---|---|
| **Encapsulation** | Encapsulation in JavaScript is achieved by combining data and behaviour/methods in a class and restricting access using private fields. | ✅ Yes |
| **Inheritance** | Inheritance in JavaScript is achieved by allowing a child class to reuse properties and methods of a parent class using `extends`. | 🟡 Yes, partially |
| **Polymorphism** | Polymorphism in JavaScript is achieved when the same method name behaves differently based on the object that calls it. | 🟡 Yes, partially |
| **Abstraction** | Abstraction in JavaScript is achieved by exposing only essential methods and hiding implementation details using class design and conventions. | 🟡 Yes, partially |

**Why "partially"?** (a simple explanation)

- **Inheritance:** a class can `extends` only **one** class.
- **Polymorphism:** overriding works, but overloading does not.
- **Abstraction:** there is no `abstract` or `interface` keyword.

### Different words, same meaning

```mermaid
flowchart LR
    A["data variable, properties,<br/>data member, attribute"] --> B["variable"]
    C["behaviour, member method,<br/>method"] --> D["methods"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
```

---

## 5. Encapsulation

> 📘 **Definition:** Encapsulation in JavaScript is achieved by combining data and behaviour/methods in a class and restricting access using private fields.

**Encapsulation** means keeping data and actions together, and **protecting** the data.

```mermaid
flowchart LR
    A["outside code"] -->|"allowed"| B["public method<br/>showCredentials"]
    B -->|"can read"| C["private data<br/>#password"]
    A -.->|"blocked"| C
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Private field with `#`

**`Users.js`**

```javascript
class User
{
    // public property → accessible outside class
    username = "admin@email.com";

    // private property → accessible only inside class
    #password = "admin@123";

    showCredentials()
    {
        // private field can be used inside class
        console.log(`Credentials are ${this.username} and password is ${this.#password}`);
    }
}

let user1 = new User();

// public → allowed
console.log(user1.username);

// private → NOT allowed (undefined / error)
console.log(user1.password); 

// correct way to access private data
user1.showCredentials();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
admin@email.com
undefined
Credentials are admin@email.com and password is admin@123
```

</details>

- `user1.password` is `undefined`, because there is **no** public property called `password`.
- `user1.#password` outside the class is a `SyntaxError`.

> ⚠️ A real project must never print or hard-code passwords. This is only for learning.

### Private method with `#`

A method can be private too. It can be called **only inside** its class.

```mermaid
flowchart LR
    A["u.showProfile"] -->|"allowed"| B["showProfile<br/>public"] -->|"this.#35;logAccess"| C["#35;logAccess<br/>private"]
    D["u.#35;logAccess from outside"] -.->|"SyntaxError"| C
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
```

❌ Wrong: calling it from outside

```javascript
class User {
    #logAccess() {
        console.log("Private Logging...");
    }
    showProfile() {
        console.log("showProfile...");
    }
}
const u = new User();
u.#logAccess();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
SyntaxError: Private field '#logAccess' must be declared in an enclosing class
```

</details>

✅ Right: call it from inside with `this`

```javascript
class User {
    #logAccess() {
        console.log("Private Logging...");
    }
    showProfile() {
        console.log("showProfile...");
        this.#logAccess();
    }
}
const u = new User();
u.showProfile();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
showProfile...
Private Logging...
```

</details>

### Underscore `_` convention

`_name` only **tells** other developers "do not touch". It does **not** block access.

```javascript
class Account {
    _balance = 500;
}
const acc = new Account();
console.log(acc._balance);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
500
```

</details>

| `_name` | `#name` |
|---|---|
| Only an agreement | Really private |
| Can be read from outside | Cannot be read from outside |

### Encapsulation with a closure

```javascript
function createCounter() {
    let count = 0;
    return {
        increment() { count++; },
        decrement() { count--; },
        getCount() { return count; }
    };
}
const counter = createCounter();
counter.increment();
counter.increment();
counter.increment();
counter.decrement();
console.log(counter.getCount());
console.log(counter.count);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
2
undefined
```

</details>

### The same with a class

```javascript
class Counter {
    #count = 0;
    increment() { this.#count++; }
    decrement() { this.#count--; }
    getCount() { return this.#count; }
}
const c = new Counter();
c.increment();
c.increment();
c.decrement();
console.log(c.getCount());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
1
```

</details>

---

## 6. Getters and setters

A **getter** reads a value. A **setter** changes it, and can **check** it first.

```mermaid
flowchart LR
    A["p.price = 100"] --> B["setter runs"] --> C{"valid?"}
    C -->|"yes"| D["save it"]
    C -->|"no"| E["reject"]
    F["p.price"] --> G["getter runs"] --> H["returns value"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c0
    class G c1
    class H c2
```

```javascript
class Product {
    #price = 0;

    set price(value) {
        if (value < 0) {
            console.log("Price cannot be negative");
            return;
        }
        this.#price = value;
    }

    get price() {
        return this.#price;
    }
}
const p = new Product();
p.price = 100;
console.log(p.price);
p.price = -5;
console.log(p.price);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
100
Price cannot be negative
100
```

</details>

Use them **like properties**, without `()`.

### Getter and setter for a name

The real value is kept in `_name`. The outside world uses `name`.

```mermaid
flowchart TD
    A["person.name = value"] --> B["set name"] --> C{"value is empty?"}
    C -->|"no"| D["this._name = value"]
    C -->|"yes"| E["print: New Name cannot be empty<br/>old name stays"]
    F["console.log person.name"] --> G["get name"] --> H["return this._name"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c0
    class G c1
    class H c2
```

```javascript
class Person {
    constructor(name) {
        this._name = name;
    }
    get name() {
        return this._name;
    }
    set name(newName) {
        if (newName) {
            this._name = newName;
        } else {
            console.log("New Name cannot be empty");
        }
    }
}

const person = new Person('Ajay');
console.log(person.name);

person.name = 'vikas';   // calls the setter
console.log(person.name); // calls the getter

person.name = '';
console.log(person.name);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Ajay
vikas
New Name cannot be empty
vikas
```

</details>

| Line | What runs |
|---|---|
| `person.name` | getter |
| `person.name = 'vikas'` | setter |
| `person.name = ''` | setter, which rejects it |

---

## 7. Inheritance

> 📘 **Definition:** Inheritance in JavaScript is achieved by allowing a child class to reuse properties and methods of a parent class using `extends`.

A child class gets the properties and methods of a parent class with **`extends`**.

```mermaid
flowchart BT
    A["AutomationTestEngg<br/>writeAutomatedTest"] -->|"extends"| B["QA<br/>writeTestCases"]
    B -->|"extends"| C["Employee<br/>login"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Simple inheritance

```javascript
class Father {
    x = 10;
    y = 20;
    addTwo() {
        console.log(this.x + this.y);
    }
}
class Son extends Father { }

const son = new Son();
console.log(son.x, son.y);
son.addTwo();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
10 20
30
```

</details>

### Child uses the parent's constructor

```mermaid
flowchart LR
    A["new B - Ajay"] --> B["A constructor<br/>this.name = Ajay"] --> C["B getDetails<br/>Here is Ajay"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class A {
    constructor(name) {
        this.name = name;
    }
}
class B extends A {
    getDetails() {
        return `Here is ${this.name}`;
    }
}
const obj = new B("Ajay");
console.log(obj.getDetails());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Here is Ajay
```

</details>

Without `extends A`, the name is never saved:

```javascript
class B {
    getDetails() {
        return `Here is ${this.name}`;
    }
}
console.log(new B("Ajay").getDetails());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Here is undefined
```

</details>

### Three levels: A, B, C

```mermaid
flowchart TD
    A["class A<br/>SayA"] --> B["class B<br/>SayB"] --> C["class C<br/>SayC"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class A {
    SayA() { console.log("SayA"); }
}
class B extends A {
    SayB() { console.log("SayB"); }
}
class C extends B {
    SayC() { console.log("SayC"); }
}

const obj = new C();
obj.SayC();
obj.SayB();
obj.SayA();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
SayC
SayB
SayA
```

</details>

### Multiple inheritance is not allowed

A class can extend **only one** class.

```mermaid
flowchart TD
    A["A"] -.->|"not allowed"| C["C"]
    B["B"] -.->|"not allowed"| C
    D["A"] -->|"allowed: multilevel"| E["B"] --> F["C"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class C c1
    class B c2
    class D c3
    class E c4
    class F c0
```

```javascript
class A { }
class B { }
class C extends A, B { }
```

<details>
<summary><b>▶ Show output</b></summary>

```text
SyntaxError: Unexpected token ','
```

</details>

**Why this error?** After `extends A`, JavaScript expects `{`. It finds a comma `,` instead, so the code does not run at all.

### Mixin: the way to add extra abilities

A **mixin** is a function that takes a class and returns a **new class** with more methods.

```mermaid
flowchart TD
    A["Animal<br/>eat"] -->|"flyable adds fly"| B["unnamed class<br/>eat, fly"] -->|"extends"| C["Bird<br/>bird, eat, fly"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class Animal {
    eat() {
        console.log("Eating");
    }
}
const flyable = (Base) =>
    class extends Base {
        fly() {
            console.log("Flying");
        }
    };

class Bird extends flyable(Animal) {
    bird() {
        console.log("bird");
    }
}

const myBird = new Bird();
myBird.fly();
myBird.eat();
myBird.bird();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Flying
Eating
bird
```

</details>

### Practice: multilevel inheritance

**`Inheritance.js`**

```javascript
// Level 1 → Base class
class Employee
{
    login()
    {
        console.log("Emp have to login everyday Monday To Friday");
    }
}

// Level 2 → inherits Employee
class QA extends Employee
{
    writeTestCases()
    {
        console.log("QA needs to write TC everyday");
    }
}

// Level 3 → inherits QA (and indirectly Employee)
class AutomationTestEngg extends QA
{
    writeAutomatedTest()
    {
        console.log("Automation Test Engg needs to write Scripts everyday");
    }
}

// Creating object of lowest level
let obj1 = new AutomationTestEngg();

// Accessing methods from all levels
obj1.login();               // grand parent
obj1.writeTestCases();      // parent
obj1.writeAutomatedTest();  // child
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Emp have to login everyday Monday To Friday
QA needs to write TC everyday
Automation Test Engg needs to write Scripts everyday
```

</details>

### Practice: parent class in another file

```mermaid
flowchart LR
    A["Employes.js<br/>export class Employee"] -->|"import"| B["QA.js<br/>class QA extends Employee"] --> C["obj1.login"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**`Employes.js`**

```javascript
// Exporting Employee class so it can be used in other files
export class Employee
{
    // common behaviour for all employees
    login()
    {
        console.log("Emp needs to login");
    }
}
```

**`QA.js`**

```javascript
// importing Employee class from another file
import { Employee } from "./Employes.js";

// QA class inheriting features from Employee
class QA extends Employee
{
    writeTC()
    {
        console.log("Write TC everyday");
    }
}

// creating QA object
let obj1 = new QA();

// method coming from parent file
obj1.login();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Emp needs to login
```

</details>

> 💡 `import` and `export` need `"type": "module"` in `package.json`.

---

## 8. Overriding and super

**Overriding** means the child writes a method with the **same name** as the parent.

```mermaid
flowchart TD
    A{"Which object was created?"} -->|"new Employee"| B["Employee login runs"]
    A -->|"new QA"| C["QA login runs"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Practice: check which method runs

**`EmployeeExample.js`**

```javascript
class Employee
{
    login()
    {
        console.log("Emp need to login everyday");
    }
}

class QA extends Employee
{
    login()
    {
        // super.login()
        console.log("QA need to write TC everyday");
    }
}

let obj1 = new Employee();

obj1.login();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Emp need to login everyday
```

</details>

> ⚠️ `QA` overrides `login()`, but the object is `new Employee()`, so the **parent** method runs.

Now with a `QA` object, and `super.login()` to run the parent too:

```javascript
class Employee {
    login() {
        console.log("Emp need to login everyday");
    }
}
class QA extends Employee {
    login() {
        super.login();
        console.log("QA need to write TC everyday");
    }
}
new QA().login();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Emp need to login everyday
QA need to write TC everyday
```

</details>

### Practice: a chain of `super` calls

```mermaid
flowchart LR
    A["HDFCBank.kyc"] -->|"super"| B["RBI.kyc"] -->|"super"| C["Gov.kyc"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

The calls go **up** first, so the messages print from the **top parent down**.

**`Runtime.js`**

```javascript
// Parent class → highest authority
class Gov
{
    kyc()
    {
        console.log("Customer should be from India");
    }
}

// Child of Gov → regulatory authority
class RBI extends Gov
{
    emi()
    {
        console.log("EMI Calculated based on RBI Rates");
    }

    // overriding kyc
    kyc()
    {
        // calling parent logic first
        super.kyc();

        console.log("Customer needs to complete KYC before starting banking services");
    }
}

// Child of RBI → actual bank
class HDFCBank extends RBI
{
    // overriding again
    kyc()
    {
        // calling parent hierarchy
        super.kyc();

        console.log("Customer can submit KYC online, offline or using third party vendor too");
    }
}

// Creating object of lowest level
let obj1 = new HDFCBank();

// Method from RBI
obj1.emi();

// Overridden method chain
obj1.kyc();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
EMI Calculated based on RBI Rates
Customer should be from India
Customer needs to complete KYC before starting banking services
Customer can submit KYC online, offline or using third party vendor too
```

</details>

---

## 9. Overloading

**Overloading** means same method name with different parameters. **JavaScript does not support it.** The **last** method replaces the earlier ones.

```mermaid
flowchart LR
    A["add with 2 parameters"] -->|"replaced by"| B["add with 3 parameters"] --> C["only this one exists"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**`Calculator.js`**

```javascript
class Calculator
{
    // First method
    add(num1, num2)
    {
        return num1 + num2;
    }

    // Second method with same name
    // This will OVERRIDE the previous one
    add(num1, num2, num3)
    {
        return num1 + num2 + num3;
    }
}

// Creating object
let obj1 = new Calculator();

// Calling method
let result = obj1.add(12, 13, 2);

console.log(result);  // 27
```

<details>
<summary><b>▶ Show output</b></summary>

```text
27
```

</details>

With only two values, `obj1.add(12, 13)` gives `NaN`, because `num3` is `undefined`.

### How to get the same effect

```javascript
class MyClass {
    myMethod(...args) {
        if (args.length === 1) console.log("Received one:", ...args);
        else if (args.length === 2) console.log("Received two:", ...args);
        else console.log("Received", args.length);
    }
}
const obj = new MyClass();
obj.myMethod(10);
obj.myMethod(10, 20);
obj.myMethod(1, 2, 3);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Received one: 10
Received two: 10 20
Received 3
```

</details>

---

## 10. Polymorphism

> 📘 **Definition:** Polymorphism in JavaScript is achieved when the same method name behaves differently based on the object that calls it.

**Polymorphism** means **one method name, different behaviour**.

```mermaid
flowchart TD
    A["login"] --> B["Employee<br/>login every day"]
    A --> C["QA<br/>write test cases"]
    A --> D["Dev<br/>write code"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class D c3
```

```javascript
class Employee {
    login() { console.log("Employee logs in"); }
}
class QA extends Employee {
    login() { console.log("QA logs in and writes test cases"); }
}
class Dev extends Employee {
    login() { console.log("Dev logs in and writes code"); }
}
for (const e of [new Employee(), new QA(), new Dev()]) {
    e.login();
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Employee logs in
QA logs in and writes test cases
Dev logs in and writes code
```

</details>

---

## 11. Abstraction

> 📘 **Definition:** Abstraction in JavaScript is achieved by exposing only essential methods and hiding implementation details using class design and conventions.

**Abstraction** means showing **what** to do and hiding **how** it is done.

JavaScript has **no `abstract` keyword**. We can copy the idea like this:

```mermaid
flowchart TD
    A["Browser<br/>cannot be created directly"] --> B["Chrome<br/>must write open"]
    A --> C["Firefox<br/>must write open"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class Browser {
    constructor() {
        if (new.target === Browser) {
            throw new Error("Browser is abstract");
        }
    }
    open() {
        throw new Error("Child must write open()");
    }
}
class Chrome extends Browser {
    open() { console.log("Chrome is opening"); }
}
new Chrome().open();

try {
    new Browser();
} catch (e) {
    console.log(e.message);
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Chrome is opening
Browser is abstract
```

</details>

---

## 12. Static

A **static** property or method belongs to the **class**, not to an object. No `new` is needed.

```mermaid
flowchart LR
    A["class Person"] -->|"Person.getName works"| B["static method"]
    C["new Person object"] -.->|"cannot use it"| B
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

```javascript
class Person {
    static firstName = "Jhon";
    static lastName = "Dee";
    static getName() {
        return `${this.firstName} ${this.lastName}`;
    }
}
console.log(Person.getName());
console.log(typeof new Person().getName);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Jhon Dee
undefined
```

</details>

### Static methods are inherited too

```javascript
class Father {
    static greetParent() { return "Hello, I am the Father"; }
}
class Son extends Father {
    static greetChild() { return "Hello, I am the Son"; }
}
console.log(Son.greetParent());
console.log(Son.greetChild());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello, I am the Father
Hello, I am the Son
```

</details>

---

## 13. Built-in objects

JavaScript already has ready objects such as `Math`. You do not use `new` for it.

```mermaid
flowchart LR
    A["Math"] --> B["PI<br/>a property"]
    A --> C["max<br/>a method"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**`Doubt.js`**

```javascript
// Math is a built-in JavaScript object
// PI is a constant property of Math object
// It returns the value of π (pi)
console.log(Math.PI);

// Math.max() is a built-in method
// It returns the largest number from the given values
let result = Math.max(12, 24);

// Printing the maximum value
console.log(result);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
3.141592653589793
24
```

</details>

---

## 14. Quick recap

### 1️⃣ Object
Data (**properties**) and actions (**methods**) kept together.  
⚠️ *Remember:* add properties with `=`, not `:` outside the `{ }`.

### 2️⃣ Class and object
A **class** is a blueprint. An **object** is an instance made with `new`.  
⚠️ *Remember:* one class can create many objects.

### 3️⃣ Constructor
Runs **automatically** on `new` and sets the starting values.  
⚠️ *Remember:* a child constructor must call `super()` before `this`.

### 4️⃣ this
The **current object**, the one that called the method.  
⚠️ *Remember:* avoid arrow functions for methods that use `this`.

### 5️⃣ Encapsulation
Keep data and actions together and **protect** the data.  
⚠️ *Remember:* `#` is truly private (properties **and methods**), `_` is only an agreement.

### 6️⃣ Getter and setter
**get** reads a value, **set** changes it with a check.  
⚠️ *Remember:* use them without `()`.

### 7️⃣ Inheritance
A child reuses the parent's code with **extends**.  
⚠️ *Remember:* the parent cannot use the child's methods. A class extends **only one** class. Use a **mixin** to add more abilities.

### 8️⃣ Overriding
The child rewrites a parent method with the **same name**.  
⚠️ *Remember:* `super.method()` still runs the parent one.

### 9️⃣ Overloading
Same name, different parameters. JavaScript does **not** support it.  
⚠️ *Remember:* the last method wins.

### 🔟 Polymorphism
**One name, many behaviours**, mostly through overriding.

### 1️⃣1️⃣ Abstraction
Show what to do, hide how.  
⚠️ *Remember:* there is no `abstract` keyword in JavaScript.

### 1️⃣2️⃣ Static
Belongs to the **class**: `Person.getName()`.  
⚠️ *Remember:* an object cannot call a static method.
