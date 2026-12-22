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
