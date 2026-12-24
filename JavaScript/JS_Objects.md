# 🧩 JavaScript Objects

> Reference: [W3Schools: JavaScript Objects](https://www.w3schools.com/js/js_objects.asp)
> Click **▶ Show output** under an example to see what it prints.

## 📚 Contents

1. [What is an object](#1-what-is-an-object)
2. [Add, change and delete](#2-add-change-and-delete)
3. [Nested objects](#3-nested-objects)
4. [Array of objects](#4-array-of-objects)
5. [Methods and this](#5-methods-and-this)
6. [Display an object](#6-display-an-object)
7. [Constructors](#7-constructors)
8. [Advanced topics](#8-advanced-topics)

---

## 1. What is an object

An object stores data as **properties** (key and value pairs). **JSON** means JavaScript Object Notation.

```mermaid
flowchart LR
    U(("user")) --> N["name<br/>'Mukesh Otwani'"]
    U --> A["age<br/>37"]
    U --> S["skills<br/>'Automation Testing'"]
    U --> I["isAvailble<br/>false"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class U c0
    class N c1
    class A c2
    class S c3
    class I c4
```

Read a property with **dot notation** (`user.name`) or **bracket notation** (`user["name"]`).

```js
// JSON Object - JavaScript Object Notation

let user=
{
    "name":"Mukesh Otwani",
    "age":37,
    "skills":"Automation Testing",
    "isAvailble":false
}

console.log(user); 

console.log(user.name); // dot annotation

console.log(user["name"]); // bracket annotation
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{
  name: 'Mukesh Otwani',
  age: 37,
  skills: 'Automation Testing',
  isAvailble: false
}
Mukesh Otwani
Mukesh Otwani
```

</details>

> 💡 JSON is a **text** format. The `{ }` in your code is a JavaScript object written in a similar style. You can paste JSON text into [Online JSON Viewer](http://jsonviewer.stack.hu) to see it as a tree. Do not paste passwords or private data into online tools.

### Object intro: const and primitives

Declare objects with `const`. You can still change the properties, but you cannot assign a new object to the name.

```js
const car = { type: "Fiat", color: "white" };
car.color = "red";   // allowed
console.log(car.color);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
red
```

</details>

```mermaid
flowchart LR
    C(("const car")) --> Y["change a property<br/>allowed"]
    C --> N["car = new object<br/>TypeError"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class C c0
    class Y c2
    class N c4
```

All values except **primitives** are objects. The primitives are `string`, `number`, `boolean`, `bigint`, `null`, `undefined` and `symbol`.

### Ways to write an object

An object can be written on one line, over several lines, or started empty and filled later. All three give the same kind of object. The `{ }` literal is preferred over `new Object()`.

```js
const oneLine = { name: "hitesh", age: 35 };

const manyLines = {
    name: "hitesh",
    age: 35
};

const empty = {};
empty.name = "hitesh";
empty.age = 35;

const withNew = new Object({ name: "hitesh", age: 35 });

console.log(oneLine);
console.log(manyLines);
console.log(empty);
console.log(withNew);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{ name: 'hitesh', age: 35 }
{ name: 'hitesh', age: 35 }
{ name: 'hitesh', age: 35 }
{ name: 'hitesh', age: 35 }
```

</details>

```mermaid
flowchart LR
    R(("object")) --> A["one line"]
    R(("object")) --> B["several lines"]
    R(("object")) --> C["empty, then add"]
    R(("object")) --> D["new Object()"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
    class D c4
```

### Almost everything is an object

Arrays, dates, maps, sets, regular expressions and errors are all objects.

```js
console.log(typeof [1, 2]);
console.log(typeof new Date());
console.log(typeof new Map());
console.log(typeof new Set());
console.log(typeof /ab/);
console.log(typeof new Error("x"));
console.log(typeof "text");
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
object
object
object
object
object
object
string
```

</details>

```mermaid
flowchart LR
    R(("object")) --> A["Array"]
    R(("object")) --> B["Date"]
    R(("object")) --> C["Map and Set"]
    R(("object")) --> D["RegExp and Error"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
    class D c4
```

---

## 2. Add, change and delete

```mermaid
flowchart LR
    A["{ name }"] -->|add| B["{ name, age, location }"] -->|change| C["new location and name"] -->|delete age| D["{ name, location }"]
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

```js
let user={
            "name":"hitesh"
        }

console.log(user);

// adding another property using .
user.age=35

user.location="Gujrat"

console.log(user);

user.location="Delhi"

console.log(user);

user.name="Mitesh"

console.log(user);

delete user.age 

console.log(user);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{ name: 'hitesh' }
{ name: 'hitesh', age: 35, location: 'Gujrat' }
{ name: 'hitesh', age: 35, location: 'Delhi' }
{ name: 'Mitesh', age: 35, location: 'Delhi' }
{ name: 'Mitesh', location: 'Delhi' }
```

</details>

### Object properties: brackets and `in`

Use brackets when the property name is stored in a variable. The `in` operator checks whether a property exists.

```js
const user = { name: "hitesh", age: 35 };
const key = "name";
console.log(user[key]);
console.log("age" in user);
delete user.age;
console.log("age" in user);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
hitesh
true
false
```

</details>

```mermaid
flowchart LR
    K["key = 'name'"] --> B["user[key]"] --> V["'hitesh'"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class K c0
    class B c1
    class V c2
```

### Three ways to read a property

Use dot notation, bracket notation, or a variable inside brackets. Dot notation is easier to read. Brackets are needed for a variable or a name with spaces.

```js
const person = { firstName: "Mitesh", lastName: "Shah", age: 30 };
let x = "age";
console.log(person.age);
console.log(person["age"]);
console.log(person[x]);

console.log(person.firstName + " is " + person.age);
console.log(person["firstName"] + " is " + person["age"]);

let n1 = "firstName";
let n2 = "lastName";
console.log(person[n1] + " " + person[n2]);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
30
30
30
Mitesh is 30
Mitesh is 30
Mitesh Shah
```

</details>

```mermaid
flowchart LR
    R(("person.age")) --> A["person.age"]
    R(("person.age")) --> B["person['age']"]
    R(("person.age")) --> C["person[x]"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
```

### Change, add, delete and check

Assigning a value changes a property, or adds it if it is new. `delete` removes the property, so reading it gives `undefined`.

```js
const person = { firstName: "Mitesh", lastName: "Shah", age: 30 };
person.age = 10;
person.nationality = "Indian";
console.log(person);

delete person.age;
console.log(person.age);
delete person["lastName"];
console.log(person);
console.log("firstName" in person);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{
  firstName: 'Mitesh',
  lastName: 'Shah',
  age: 10,
  nationality: 'Indian'
}
undefined
{ firstName: 'Mitesh', nationality: 'Indian' }
true
```

</details>

```mermaid
flowchart LR
    A["change age"] --> B["add nationality"] --> C["delete age"] --> D["delete lastName"] --> E["check with in"]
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

---

## 3. Nested objects

An object can hold **arrays** and **other objects**.

```mermaid
flowchart TD
    U(("user")) --> P["phoneNumber<br/>array"]
    U --> A["address<br/>object"]
    P --> P2["[2] 89561"]
    A --> AR["area: 'Whitefield'"]
    A --> C["city: 'BLR'"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class U c0
    class P,P2 c1
    class A,AR,C c2
```

### The complex object

This file only creates the object, so it prints nothing.

```js
// JSON Object - JavaScript Object Notation

let user=
{
    "name":"Mukesh Otwani",
    "age":37,
    "skills":"Automation Testing",
    "isAvailble":false,
    "phoneNumber":[2233445566,564515,89561,121456145],
    "address":
                {
                    "apartment":"ABC",
                    "area":"Whitefield",
                    "pincode":560095,
                    "city":"BLR",
                    "state":"KA"
                }
}
```

### Reading nested values

```js
let user=
{
    "name":"Mukesh Otwani",
    "age":37,
    "skills":"Automation Testing",
    "isAvailble":false,
    "phoneNumber":[2233445566,564515,89561,121456145],
    "address": 
                {
                    "apartment":"ABC",
                    "area":"Whitefield",
                    "pincode":560095,
                    "city":"BLR",
                    "state":"KA"
                }
}

// . dot annotation
console.log(user.name);
console.log(user.skills);
console.log(user.phoneNumber[2]); // [] indexes
console.log(user.address);
console.log(user.address.area); // nested json objects .
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Mukesh Otwani
Automation Testing
89561
{
  apartment: 'ABC',
  area: 'Whitefield',
  pincode: 560095,
  city: 'BLR',
  state: 'KA'
}
Whitefield
```

</details>

### Four ways to reach a nested property

A property value can be another object. You can mix dot and bracket notation.

```js
const myObj = {
    name: "hitesh",
    myCars: { car1: "Ford", car2: "BMW", car3: "Fiat" }
};
let p1 = "myCars";
let p2 = "car2";

console.log(myObj.myCars.car2);
console.log(myObj.myCars["car2"]);
console.log(myObj["myCars"]["car2"]);
console.log(myObj[p1][p2]);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
BMW
BMW
BMW
BMW
```

</details>

```mermaid
flowchart LR
    A["myObj"] --> B["myCars"] --> C["car2"] --> D["BMW"]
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

### What is JSON?

**JSON** (JavaScript Object Notation) is a lightweight, text-based format for exchanging data that people can read. It is built from objects, arrays and values such as strings and numbers.

### View the object as a tree (JSON Viewer)

`JSON.stringify(user, null, 2)` turns the object into neatly indented JSON text. Copy the output, paste it into the **Text** tab of [Online JSON Viewer](http://jsonviewer.stack.hu), then open the **Viewer** tab to see it as a tree.

```js
let user = {
    name: "Mukesh Otwani",
    age: 37,
    skills: "Automation Testing",
    isAvailble: false,
    phoneNumber: [2233445566, 564515, 89561, 121456145],
    address: { apartment: "ABC", area: "Whitefield", pincode: 560095, city: "BLR", state: "KA" }
};

console.log(JSON.stringify(user, null, 2));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{
  "name": "Mukesh Otwani",
  "age": 37,
  "skills": "Automation Testing",
  "isAvailble": false,
  "phoneNumber": [
    2233445566,
    564515,
    89561,
    121456145
  ],
  "address": {
    "apartment": "ABC",
    "area": "Whitefield",
    "pincode": 560095,
    "city": "BLR",
    "state": "KA"
  }
}
```

</details>

```mermaid
flowchart LR
    U(("user")) --> N["name: Mukesh Otwani"]
    U --> A["age: 37"]
    U --> S["skills: Automation Testing"]
    U --> I["isAvailble: false"]
    U --> P["phoneNumber [ ]"]
    U --> D["address { }"]
    P --> P0["0: 2233445566"]
    P --> P1["1: 564515"]
    P --> P2["2: 89561"]
    P --> P3["3: 121456145"]
    D --> D1["apartment: ABC"]
    D --> D2["area: Whitefield"]
    D --> D3["pincode: 560095"]
    D --> D4["city: BLR"]
    D --> D5["state: KA"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class U c0
    class N,A,S,I c1
    class P,P0,P1,P2,P3 c2
    class D,D1,D2,D3,D4,D5 c3
```

> ⚠️ Do not paste passwords or personal data into online tools.

### JavaScript object compared with JSON

| | JavaScript object | JSON |
|---|---|---|
| Keys | Quotes usually optional | Double quotes required |
| Comments | Allowed in the code | Not allowed |
| `let user =` | Part of the code | Not included |
| Functions | Allowed | Not allowed |

### JSON example: objects inside an array

```json
{
  "firstName": "Mitesh",
  "age": 30,
  "address": { "city": "Berlin", "postalCode": "10115" },
  "phoneNumbers": [
    { "type": "home", "number": "000 111-2222" },
    { "type": "office", "number": "000 333-4444" }
  ]
}
```

```mermaid
flowchart LR
    R(("person")) --> F["firstName: Mitesh"]
    R --> G["age: 30"]
    R --> A["address { }"]
    R --> P["phoneNumbers [ ]"]
    A --> C["city: Berlin"]
    A --> Z["postalCode: 10115"]
    P --> H["0: home<br/>000 111-2222"]
    P --> O["1: office<br/>000 333-4444"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class F,G c1
    class A,C,Z c3
    class P,H,O c2
```

---

## 4. Array of objects

Use an **index** to pick the object, then a **property** name.

```mermaid
flowchart TD
    F(("friends")) --> Z["[0]"]
    F --> O["[1]"]
    Z --> ZN["name: 'hitesh'<br/>number: 456"]
    O --> ON["name: 'Nitesh'<br/>number: 123"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class F c0
    class Z,ZN c1
    class O,ON c3
```

```js
let user=[
            {
                "name":"hitesh",
                "number":456
            },
            {
                "name":"Nitesh",
                "number":123
            },
            {
                "name":"Sandesh",
                "number":888
            }
        ]

let friends=[{
                "name":"hitesh",
                "number":456
            },
            
            {
                "name":"Nitesh",
                "number":123
            }]

console.log(friends[0].number);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
456
```

</details>

---

## 5. Methods and this

A **method** is a function stored as a property. Inside it, `this` refers to the object that calls the method.

```js
let user = {
    name: "Mukesh",
    greet() {
        return "Hello " + this.name;
    }
};

console.log(user.greet());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Hello Mukesh
```

</details>

```mermaid
flowchart LR
    C["user.greet()"] --> T["this = user"] --> R["'Hello Mukesh'"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class C c0
    class T c1
    class R c2
```

### Object methods: calling and adding

With `()` a method runs. Without `()` you get the function itself. You can also add a method later.

```js
const user = { name: "hitesh" };
user.shout = function () { return this.name.toUpperCase(); };
console.log(user.shout());
console.log(typeof user.shout);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
HITESH
function
```

</details>

```mermaid
flowchart LR
    M(("user.shout")) -->|"with ()"| R["'HITESH'"]
    M -->|"without ()"| F["the function itself"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class M c0
    class R c2
    class F c3
```

### Object this: one method, many objects

`this` is the object that calls the method, so one function can serve different objects.

```js
function hello() { return "Hello " + this.name; }
const a = { name: "Mitesh", hello };
const b = { name: "Nitesh", hello };
console.log(a.hello());
console.log(b.hello());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Hello Mitesh
Hello Nitesh
```

</details>

```mermaid
flowchart LR
    H["hello()"] -->|"a.hello()"| A["this = a<br/>Hello Mitesh"]
    H -->|"b.hello()"| B["this = b<br/>Hello Nitesh"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class H c0
    class A c1
    class B c4
```

> 💡 Outside an object, `this` depends on where the code runs. In a browser script it is `window`, but at the top of a Node.js file it is not.

### fullName and getId methods

A method can combine properties or return one of them through `this`.

```js
const person = {
    firstName: "Mitesh",
    lastName: "Shah",
    id: 5566,
    fullName: function () { return this.firstName + " " + this.lastName; },
    getId: function () { return this.id; }
};

console.log(person.fullName());
console.log(person.getId());
console.log(person.fullName);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Mitesh Shah
5566
[Function: fullName]
```

</details>

```mermaid
flowchart LR
    R(("person")) --> A["fullName() gives Mitesh Shah"]
    R(("person")) --> B["getId() gives 5566"]
    R(("person")) --> C["fullName without () gives the function"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
```

### Add a method that uses a built-in

A new method can be added to an existing object, and it can use built-ins such as `toUpperCase()`.

```js
const person = { firstName: "Mitesh", lastName: "Shah", age: 30 };
person.name = function () {
    return this.firstName + " " + this.lastName;
};
console.log(person.name());

person.name = function () {
    return (this.firstName + " " + this.lastName).toUpperCase();
};
console.log(person.name());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Mitesh Shah
MITESH SHAH
```

</details>

```mermaid
flowchart LR
    A["person"] --> B["add name()"] --> C["toUpperCase()"] --> D["MITESH SHAH"]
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

### `this` on its own

Used alone, or in a normal function, `this` means the global object (`window` in a browser). Try this in the browser console:

```js
let x = this;
console.log(x);          // window

function myFunction() {
    return this;
}
console.log(myFunction()); // window
```

```mermaid
flowchart LR
    A["this used alone"] --> B["global object"] --> C["window in a browser"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### `this` in strict mode

In strict mode, `this` inside a normal function is `undefined`.

```js
function show() {
    "use strict";
    return this;
}
console.log(show());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
undefined
```

</details>

```mermaid
flowchart LR
    A["use strict"] --> B["normal function"] --> C["this is undefined"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Practice: function and method

A **function** stands on its own and is called by its name. A **method** belongs to an object and is called through it.

```js
//for loop - basic
//for of - String, Arrays - Iterable
//for in - mostly with objects
let emp=
{
        "empname":"Rohit",
        "salary":20000,
        "company":"ibm",
        "isAllocated":false,
        "greet": function()
        {
                console.log("Hello JS");
                
        }

}

function display()
{
        console.log("Hello Playwright");        
}

display() // function

emp.greet() // method
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Hello Playwright
Hello JS
```

</details>

```mermaid
flowchart LR
    F["function display()"] -->|"display()"| A["Hello Playwright"]
    M["emp.greet"] -->|"emp.greet()"| B["Hello JS"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class F c0
    class A c1
    class M c2
    class B c3
```

---

## 6. Display an object

You can show the contents by property name, with a loop, with `Object.values()` or with `JSON.stringify()`.

```js
let user = { name: "hitesh", number: 456 };

console.log(user.name);

for (let key in user) {
    console.log(key + ": " + user[key]);
}

console.log(Object.values(user));
console.log(JSON.stringify(user));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
hitesh
name: hitesh
number: 456
[ 'hitesh', 456 ]
{"name":"hitesh","number":456}
```

</details>

### Object display: text and entries

Turning an object straight into text gives `[object Object]`. `Object.entries()` gives keys and values together.

```js
const fruits = { Bananas: 300, Apples: 500 };
console.log("" + fruits);
for (const [name, qty] of Object.entries(fruits)) {
    console.log(name + ": " + qty);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
[object Object]
Bananas: 300
Apples: 500
```

</details>

```mermaid
flowchart LR
    F(("fruits")) --> T["'' + fruits<br/>[object Object]"]
    F --> E["Object.entries()<br/>Bananas: 300, Apples: 500"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class F c0
    class T c3
    class E c2
```

### Join properties and values

Join the properties by name, or turn all values into one string.

```js
const person = { name: "John", age: 30, city: "Berlin" };

console.log(person.name + ", " + person.age + ", " + person.city);

let text = "";
for (let x in person) {
    text += person[x] + " ";
}
console.log(text);

console.log(Object.values(person).toString());
console.log(JSON.stringify(person));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
John, 30, Berlin
John 30 Berlin 
John,30,Berlin
{"name":"John","age":30,"city":"Berlin"}
```

</details>

```mermaid
flowchart LR
    R(("person")) --> A["by property name"]
    R(("person")) --> B["for...in loop"]
    R(("person")) --> C["Object.values()"]
    R(("person")) --> D["JSON.stringify()"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
    class D c4
```

> 💡 In a `for...in` loop write `person[x]`. `person.x` looks for a property called `x`.

### The for...in loop

`for...in` goes through the property names (keys) of an object, one at a time. Use `emp[key]` to read each value.

```js
let emp=
{
        "empname":"Rohit",
        "salary":20000,
        "company":"ibm",
        "isAllocated":false
}

//for loop - basic
//for of - String, Arrays - Iterable
//for in - mostly with objects

for(let key in emp)
{
        console.log("Key: " + key + " Value: " + emp[key]);
           
}
console.log("**********");
for(let k in emp){
        console.log("Key: " +k+ " "+emp[k]);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Key: empname Value: Rohit
Key: salary Value: 20000
Key: company Value: ibm
Key: isAllocated Value: false
**********
Key: empname Rohit
Key: salary 20000
Key: company ibm
Key: isAllocated false
```

</details>

```mermaid
flowchart TD
    S(["emp"]) --> N{{"another key?"}}
    N -->|yes| R["read key and emp[key]"] --> P["print"] --> N
    N -->|no| E(["loop ends"])
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class S c0
    class N c1
    class R,P c2
    class E c3
```

### Join all values

The loop can collect every value into one string.

```js
const person = { fname: "Mitesh", lname: "Shah", age: 30 };
let text = "";

for (let x in person) {
    text += person[x] + " ";
}
console.log(text);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Mitesh Shah 30 
```

</details>

```mermaid
flowchart LR
    A["fname"] --> B["lname"] --> C["age"] --> D["Mitesh Shah 30"]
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

### break and continue

`continue` skips to the next key. `break` ends the loop.

```js
const emp = { empname: "Rohit", salary: 20000, company: "ibm", isAllocated: false };

for (let key in emp) {
    if (key === "salary") continue;
    if (key === "isAllocated") break;
    console.log(key + ": " + emp[key]);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
empname: Rohit
company: ibm
```

</details>

```mermaid
flowchart LR
    K{{"key?"}} -->|salary| C["continue: skip"]
    K -->|isAllocated| B["break: stop"]
    K -->|other| P["print"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class K c0
    class C c3
    class B c4
    class P c2
```

### Inherited and hidden properties

`for...in` also visits enumerable properties inherited from the prototype. Use `hasOwnProperty()` to keep only the object's own ones. Non-enumerable properties are skipped.

```js
const parent = { company: "ibm" };
const emp = Object.create(parent);
emp.empname = "Rohit";
Object.defineProperty(emp, "secret", { value: 1, enumerable: false });

for (let key in emp) {
    console.log("all: " + key);
}
for (let key in emp) {
    if (emp.hasOwnProperty(key)) {
        console.log("own: " + key);
    }
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
all: empname
all: company
own: empname
```

</details>

```mermaid
flowchart LR
    P["parent: company"] -->|inherited| E["emp: empname"]
    E --> H["secret: hidden, skipped"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class P c0
    class E c1
    class H c3
```

### for...in on arrays

It works on arrays, but the keys are index **strings** and the order should not be relied on. Use a `for` or `for...of` loop when order matters.

```js
const numbers = [45, 4, 9];

for (let i in numbers) {
    console.log(i, typeof i, numbers[i]);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
0 string 45
1 string 4
2 string 9
```

</details>

---

## 7. Constructors

A **constructor function** creates many objects of the same type.

```js
function Friend(name, number) {
    this.name = name;
    this.number = number;
}

let a = new Friend("hitesh", 456);
let b = new Friend("Nitesh", 123);

console.log(a.name, a.number);
console.log(b.name, b.number);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
hitesh 456
Nitesh 123
```

</details>

```mermaid
flowchart LR
    K["Friend()"] -->|new| A["hitesh, 456"]
    K -->|new| B["Nitesh, 123"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class K c0
    class A c1
    class B c2
```

### Object constructors: prototype

To give every object a new property or method, add it to the `prototype`, not to the constructor itself.

```js
function Friend(name) { this.name = name; }
const f = new Friend("Nitesh");

Friend.course = "JS";
console.log(f.course);
Friend.prototype.course = "JS";
console.log(f.course);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
undefined
JS
```

</details>

```mermaid
flowchart LR
    K["Friend.course"] -->|"not shared"| X["f.course is undefined"]
    P["Friend.prototype.course"] -->|shared| Y["f.course is 'JS'"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class K,X c3
    class P,Y c2
```

### Many objects from one constructor

Start a constructor name with a capital letter. `new` creates an object and `this` refers to it.

```js
function Person(first, last, age, eye) {
    this.firstName = first;
    this.lastName = last;
    this.age = age;
    this.eyeColor = eye;
}
const father = new Person("Ravi", "Shah", 50, "blue");
const mother = new Person("Sita", "Shah", 48, "green");
const sister = new Person("Anu", "Shah", 18, "green");
const me = new Person("Mitesh", "Shah", 22, "brown");

for (const p of [father, mother, sister, me]) {
    console.log(p.firstName, p.age, p.eyeColor);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Ravi 50 blue
Sita 48 green
Anu 18 green
Mitesh 22 brown
```

</details>

```mermaid
flowchart LR
    R(("Person()")) --> A["father"]
    R(("Person()")) --> B["mother"]
    R(("Person()")) --> C["sister"]
    R(("Person()")) --> D["me"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
    class C c3
    class D c4
```

### Default and single-object properties

A value set in the constructor is given to every object. A property added to one object belongs only to that object.

```js
function Person(first, last, age, eye) {
    this.firstName = first;
    this.lastName = last;
    this.age = age;
    this.eyeColor = eye;
    this.nationality = "Indian";
}
const father = new Person("Ravi", "Shah", 50, "blue");
const mother = new Person("Sita", "Shah", 48, "green");
father.job = "Tester";

console.log(father.nationality, mother.nationality);
console.log(father.job, mother.job);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Indian Indian
Tester undefined
```

</details>

```mermaid
flowchart LR
    R(("Person()")) --> A["nationality for all"]
    R(("Person()")) --> B["job only for father"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class R c0
    class A c1
    class B c2
```

### Methods in a constructor

A constructor can define a method. A method added to one object works only on that object.

```js
function Person(first, last, age, eye) {
    this.firstName = first;
    this.lastName = last;
    this.age = age;
    this.eyeColor = eye;
    this.fullName = function () {
        return this.firstName + " " + this.lastName;
    };
}
const mother = new Person("Sita", "Shah", 48, "green");
mother.changeName = function (name) { this.lastName = name; };
mother.changeName("Patel");
console.log(mother.fullName());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Sita Patel
```

</details>

```mermaid
flowchart LR
    A["new Person"] --> B["add changeName to mother"] --> C["Sita Patel"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Wrong way and right way to share a method

Adding a method to the constructor itself does not give it to its objects. Add it to the `prototype`.

```js
function Person(first, last, age, eye) {
    this.firstName = first;
    this.lastName = last;
    this.age = age;
    this.eyeColor = eye;
}
const mother = new Person("Sita", "Shah", 48, "green");

Person.changeName = function (name) { this.lastName = name; };
try {
    mother.changeName("Patel");
} catch (error) {
    console.log(error.name);
}

Person.prototype.changeName = function (name) { this.lastName = name; };
mother.changeName("Patel");
console.log(mother.lastName);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
TypeError
Patel
```

</details>

```mermaid
flowchart LR
    W["Person.changeName"] --> E["TypeError"]
    O["Person.prototype.changeName"] --> K["works: Patel"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class W,E c3
    class O,K c2
```

### Built-in constructors and literals

JavaScript has built-in constructors. For simple values and containers, literals are preferred. `Math` is not a constructor.

```js
console.log(new Object());
console.log(new Array());
console.log(new Map());
console.log(new Set());
console.log(typeof new Date());
console.log(new RegExp("ab"));
console.log(typeof new Function());

console.log(["", 0, false, {}, [], /()/, function () {}].length);

try {
    new Math();
} catch (error) {
    console.log(error.name);
}
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{}
[]
Map(0) {}
Set(0) {}
object
/ab/
function
7
TypeError
```

</details>

```mermaid
flowchart LR
    A["new Object()"] --> a["{ }"]
    B["new Array()"] --> b["[ ]"]
    C["new RegExp()"] --> c["/ /"]
    D["new Function()"] --> d["function () {}"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A,a c0
    class B,b c1
    class C,c c2
    class D,d c3
```

---

## 8. Advanced topics

```mermaid
flowchart LR
    O(("Objects")) --> D["Create"]
    O --> I["Iterate"]
    O --> G["Get and set"]
    O --> P["Protect"]
    O --> T["Prototype"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class O,D c0
    class I c1
    class G c2
    class P c3
    class T c4
```

### Other ways to create objects

```js
let a = new Object();
a.name = "hitesh";

let b = Object.assign({}, a, { age: 35 });
let c = Object.create(a);
let d = Object.fromEntries([["city", "BLR"]]);

console.log(a);
console.log(b);
console.log(c.name);
console.log(d);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{ name: 'hitesh' }
{ name: 'hitesh', age: 35 }
hitesh
{ city: 'BLR' }
```

</details>

### Iteration

`Object.keys()`, `Object.values()` and `Object.entries()` turn an object into arrays. `Object.groupBy()` groups array items, and needs a recent browser or Node.js 21 or later.

```js
let user = { name: "hitesh", number: 456 };

console.log(Object.keys(user));
console.log(Object.values(user));
console.log(Object.entries(user));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
[ 'name', 'number' ]
[ 'hitesh', 456 ]
[ [ 'name', 'hitesh' ], [ 'number', 456 ] ]
```

</details>

### Getters and setters

A getter computes a value when you read it. A setter runs when you assign a value.

```js
let user = {
    first: "Mukesh",
    last: "Otwani",
    get fullName() {
        return this.first + " " + this.last;
    },
    set firstName(value) {
        this.first = value;
    }
};

console.log(user.fullName);
user.firstName = "Mitesh";
console.log(user.fullName);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Mukesh Otwani
Mitesh Otwani
```

</details>

### Property descriptors and protection

A descriptor shows the settings of a property. `Object.freeze()` stops changes, `Object.seal()` stops adding or deleting, and `Object.preventExtensions()` stops adding.

```js
let user = { name: "hitesh" };

console.log(Object.getOwnPropertyDescriptor(user, "name"));

Object.freeze(user);
user.name = "Mitesh";
console.log(user.name);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
{
  value: 'hitesh',
  writable: true,
  enumerable: true,
  configurable: true
}
hitesh
```

</details>

### Prototypes

Objects can inherit properties and methods from a **prototype**.

```js
function Friend(name) {
    this.name = name;
}
Friend.prototype.hello = function () {
    return "Hi " + this.name;
};

console.log(new Friend("Nitesh").hello());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Hi Nitesh
```

</details>
