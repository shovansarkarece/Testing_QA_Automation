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


