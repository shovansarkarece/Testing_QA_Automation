# 🚀 Getting Started With JavaScript

> Study notes built from the *Getting Started With JS* slides and practice files.
> 💡 marks an extra tip that was not in the original material.

## 📚 Contents

1. [Introduction](#1-introduction)
2. [Synchronous and Asynchronous](#2-synchronous-and-asynchronous)
3. [JS Engine](#3-js-engine)
4. [JavaScript and TypeScript](#4-javascript-and-typescript)
5. [Node.js](#5-nodejs)
6. [Data Types](#6-data-types)
7. [Variables](#7-variables-var-let-const)
8. [Hoisting](#8-hoisting)
9. [Operators](#9-operators)
10. [Conditional Statements](#10-conditional-statements)
11. [Quick Revision](#11-quick-revision)

---

## 1. Introduction

JavaScript is a **versatile, dynamically typed** programming language used for **interactive web applications**. It supports both **client-side** and **server-side** development, and integrates with **HTML, CSS** and a rich **standard library**.

It is called **dynamically typed** because the data type of a variable is decided at **run time**.

```mermaid
mindmap
  root((JavaScript))
    Dynamically typed
      Type decided at run time
    Interactive web apps
    Client side
      Browser
    Server side
      Node.js
    Works with
      HTML
      CSS
      Standard library
```

**Example**

```js
let value = 10;            // number
console.log(typeof value); // number

value = "JS";              // now a string
console.log(typeof value); // string
```

---

## 2. Synchronous and Asynchronous

JavaScript is fundamentally **synchronous**: it executes code **one line at a time**, in order. The program waits for each operation to complete before moving to the next.

To handle tasks that might take a while (fetching data from a server, waiting for a timer or any other operation), JavaScript uses **asynchronous** mechanisms.

**Synchronous:** each task starts after the previous one ends (45 seconds in total).

```mermaid
gantt
    title Synchronous
    dateFormat X
    axisFormat %s s
    section Tasks
    Task 1 (20 s) :a, 0, 20s
    Task 2 (7 s)  :b, after a, 7s
    Task 3 (10 s) :c, after b, 10s
    Task 4 (8 s)  :d, after c, 8s
```

**Asynchronous:** the tasks wait at the same time (20 seconds in total).

```mermaid
gantt
    title Asynchronous
    dateFormat X
    axisFormat %s s
    section Tasks
    Task 1 (20 s) :0, 20
    Task 2 (7 s)  :0, 7
    Task 3 (10 s) :0, 10
    Task 4 (8 s)  :0, 8
```

**Example**

```js
console.log("1. Start");

setTimeout(() => {
    console.log("3. Timer finished");
}, 1000);

console.log("2. End");
```

Output:

```text
1. Start
2. End
3. Timer finished
```

---

## 3. JS Engine

A **JavaScript engine** is the program inside the browser that **reads, interprets and executes** JavaScript code.

```mermaid
flowchart LR
    A["📄 JavaScript code"] --> B["📖 Read"] --> C["🔍 Interpret"] --> D["⚙️ Execute"]
```

| Browser | JavaScript engine | Developed by |
|---|---|---|
| Google Chrome | V8 | Google |
| Microsoft Edge | V8 (via Chromium) | Google / Microsoft |
| Brave | V8 (via Chromium) | Brave (based on Chromium) |
| Opera | V8 (via Chromium) | Opera Software |
| Mozilla Firefox | SpiderMonkey | Mozilla |
| Apple Safari | JavaScriptCore (aka Nitro) | Apple |
| Samsung | V8 | Samsung (Chromium-based) |
| IE (old) | Chakra (retired) | Microsoft |

---

## 4. JavaScript and TypeScript

**TypeScript (TS)** contains all of **JavaScript (JS)** and adds **types**.

```mermaid
flowchart TB
    subgraph TS["TypeScript = JavaScript + Types"]
        JS["JavaScript"]
        T["Types"]
    end
```

**JavaScript** lets you change the type:

```js
let x = 5;
x = "hello";     // allowed
console.log(x);  // hello
```

**TypeScript** reports an error:

```ts
let x: number = 5;
x = "hello";     // ❌ Type error
```

---

## 5. Node.js

**Node.js** is a **free, open source** tool that lets you run JavaScript **outside the web browser**.

```mermaid
flowchart LR
    Code["app.js"] --> Browser["🌐 Browser"]
    Code --> Node["🟢 Node.js"]
    Browser --> P["Runs inside a web page"]
    Node --> Q["Runs on your computer or a server"]
```

**Example:** save this as `app.js`

```js
console.log("Hello from Node.js");
```

Run it in a terminal:

```bash
node app.js
```

---

## 6. Data Types

```mermaid
flowchart TD
    D["Data Types"] --> N["Number"]
    D --> S["String"]
    D --> B["Boolean"]
    D --> U["Undefined"]
    D --> Nu["Null"]
    D --> O["Object"]
    D --> A["Array"]
    D --> F["Function"]
```

| Type | Example | `typeof` result |
|---|---|---|
| Number | `78` | `"number"` |
| String | `"JS"` | `"string"` |
| Boolean | `false` | `"boolean"` |
| Undefined | `undefined` | `"undefined"` |
| Null | `null` | `"object"` |
| Object | `{ role: "QA" }` | `"object"` |
| Array | `[1, 2, 3]` | `"object"` |
| Function | `function () {}` | `"function"` |

> 💡 `typeof null` gives `"object"`. This is a well-known old quirk. Arrays and functions are special kinds of objects. Use `Array.isArray()` to check for an array.

---

## 7. Variables: var, let, const

```mermaid
flowchart TD
    Q{"Will the value change?"}
    Q -->|No| C["const"]
    Q -->|Yes| L["let"]
```

### var: the old way (before 2015)

`var` was the only way to declare variables before **ES6 (2015)**. You can **redeclare** and **update** it.

```js
var name = "Mukesh";
var name = "Otwani";
console.log(name); // Otwani
```

### let

`let` was introduced in **ES6 (2015)** and is preferred over `var` in most cases. You can **update** it, but you **can't redeclare** it in the same block.

```js
let age = 30;
age = 31;      // Allowed
let age = 32;  // Not allowed (SyntaxError)
```

**Practice: reassigning `let`**

```js
let num1=10
console.log(num1);   // 10

num1="JS"
console.log(num1);   // JS

num1=false
console.log(num1);   // false

// You can reassign the value but you cant redeclare
```

**Practice: declare first, assign later**

```js
let num1
let num2
num1=78
num2=89
console.log(num1);   // 78
console.log(num2);   // 89
```

### const

`const` was also introduced in **ES6**. Use it when the variable should not change once assigned. You **can't reassign** it.

```js
const role = "QA";
role = "Dev"; // not allowed (TypeError)
```

**Practice**

```js
const num1=10
num1=20 // TypeError if you try to change
console.log(num1);   // never runs, the line above stops the program
```

### Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Redeclare | ✅ | ❌ | ❌ |
| Reassign | ✅ | ✅ | ❌ |
| Value needed at declaration | No | No | **Yes** |
| Scope 💡 | Function | Block | Block |

---

## 8. Hoisting

**Hoisting** is JavaScript's default behavior of moving **declarations** (not initializations) to the **top of their scope** before execution.

| Declared with | Hoisted? | Access before declaration |
|---|---|---|
| `var` | Yes, set to `undefined` | `undefined` |
| `function` declaration | Yes, fully | You can call it |
| `let` / `const` | Yes, but not initialized | `ReferenceError` |

```mermaid
flowchart TD
    A["Before execution: declarations are registered"] --> B{"Which keyword?"}
    B -->|var| C["Set to undefined"]
    B -->|function| D["Whole function ready"]
    B -->|let or const| E["Not initialized"]
    C --> F["Early access gives undefined"]
    D --> G["Early call works"]
    E --> H["Early access gives ReferenceError"]
```

### var is hoisted

What you write:

```js
console.log(name); // undefined
var name = "Mukesh";
```

How JavaScript treats it:

```js
var name;          // hoisted
console.log(name); // undefined
name = "Mukesh";
```

### Functions are fully hoisted

```js
greet(); // Hello

function greet() {
    console.log("Hello");
}
```

### The let and const keywords

Variables defined with `let` and `const` are **hoisted to the top of the block**, but **not initialized**.

**Meaning:** the block of code is aware of the variable, but it cannot be used until it has been declared.

Using a `let` variable before it is declared results in a **`ReferenceError`**.

The variable is in a **temporal dead zone (TDZ)** from the start of the block until it is declared:

```js
{
    // TDZ for carName starts here
    // console.log(carName); // ReferenceError
    let carName = "Volvo";   // TDZ ends here
    console.log(carName);    // Volvo
}
```

```mermaid
flowchart TD
    A["Block starts: carName is hoisted"] --> B["⛔ Temporal dead zone: access gives ReferenceError"]
    B --> C["let carName = 'Volvo'"]
    C --> D["✅ carName can be used"]
```

### let before declaration

```js
console.log(fname);

let fname="JS" // reference error for let and const
```

### Practice: declared without a value

```js
let cost

console.log(cost);   // undefined

//var undefined
// let undefined
// const it is mandatory to provide value
// cost=200 // this is called scoped variable
```

> 💡 A `let` variable is **block scoped**: it exists only inside the `{ }` where it is declared. Assigning `cost=200` is a normal reassignment; "scoped" refers to where the variable can be seen.

### Practice: var before and after assignment

```js
var fname
console.log(fname);   // undefined
fname="JS"
console.log(fname);   // JS
```

---

## 9. Operators

```js
console.log(10+10);      // 20
console.log(10-10);      // 0
console.log(10*10);      // 100
console.log(10/10);      // 1
console.log(10/0);       // Infinity
console.log(0/10);       // 0
console.log(12%3);       // 0
console.log(10==10);     // true
console.log(10=="10");   // true = when u use == it focus on value not on data type
console.log(10==="10");  // false when u use === it focus on value and data type as well
console.log("===========");
console.log(10>11);      // false
console.log(10<11);      // true
console.log(10>=11);     // false
console.log(11<=11);     // true
// BODMAS - Bracket Order Of Division Multiplication Addition Substraction
```

```mermaid
flowchart LR
    A["10 compared with '10'"] --> B["== converts the type"] --> C["true"]
    A --> D["=== checks type and value"] --> E["false"]
```

**BODMAS:** Brackets, Orders, Division, Multiplication, Addition, Subtraction.

> 💡 In JavaScript, `*`, `/` and `%` have the same priority and run left to right. So do `+` and `-`.

```js
console.log(2 + 3 * 4);   // 14
console.log((2 + 3) * 4); // 20
console.log(12 / 3 * 2);  // 8
```

---

## 10. Conditional Statements

### if else

```js
let age=17
let current_status=false

if(age>18)
{
    console.log("Eligible")
}
else
{
    console.log("Not Eligible");
}
```

Output: `Not Eligible`

```mermaid
flowchart TD
    S(["age = 17"]) --> C{"age > 18 ?"}
    C -->|Yes| Y["Eligible"]
    C -->|No| N["Not Eligible"]
```

> 💡 With `age>18`, an 18 year old is **not** eligible. Use `age>=18` to include 18. `current_status` is declared but not used.

### if, else if, else (ladder)

Use this when you need to check **multiple conditions**.

```js
// if else if or if else ladder or when you need to write multiple conditions we can go with if else if
let marks=78

if(marks>90)
{
    console.log("Grade A++");
}
else if(marks>80)
{
    console.log("Grade A");
}
else
{
    console.log("Failed");
}
```

Output: `Failed`

```mermaid
flowchart TD
    S(["marks = 78"]) --> A{"marks > 90 ?"}
    A -->|Yes| G1["Grade A++"]
    A -->|No| B{"marks > 80 ?"}
    B -->|Yes| G2["Grade A"]
    B -->|No| F["Failed"]
```

> 💡 Exactly 90 prints `Grade A`, and exactly 80 prints `Failed`.

### Nested if else

An `if` inside another `if`.

```js
let mark_grad=74
let mark_10=78
let marks_12=78

if(mark_10>=75)
{
    if(marks_12>=75)
    {
        if(mark_grad>=75)
        {
            console.log("Eligible for campus");
        }
        else
        {
            console.log("Not eligible because of less grades in grad");
        }
    }
    else
    {
        console.log("Not eligible because of less grades in 12th");
    }
}
else
{
    console.log("Not eligible because of less grades in 10th");
}
```

Output: `Not eligible because of less grades in grad`

```mermaid
flowchart TD
    S(["10th = 78, 12th = 78, grad = 74"]) --> A{"10th >= 75 ?"}
    A -->|No| X["Less grades in 10th"]
    A -->|Yes| B{"12th >= 75 ?"}
    B -->|No| Y["Less grades in 12th"]
    B -->|Yes| C{"grad >= 75 ?"}
    C -->|No| Z["Less grades in grad"]
    C -->|Yes| E["✅ Eligible for campus"]
```

---

## 11. Quick Revision

- JavaScript is **dynamically typed** and fundamentally **synchronous**.
- The **engine** runs the code: V8, SpiderMonkey, JavaScriptCore.
- **Node.js** runs JavaScript outside the browser.
- Prefer `const`, use `let` when the value changes, avoid `var`.
- `var` hoists as `undefined`; `let` and `const` give a `ReferenceError` if used early.
- Prefer `===` over `==`.
