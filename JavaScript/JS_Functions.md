# ⚙️ JavaScript Functions

> A **function** is a block of code that does one job. Write it once, use it many times.
> Click **▶ Show output** under an example to see what it prints.

## 📚 Contents

1. [What is a function](#1-what-is-a-function)
2. [Calling a function](#2-calling-a-function)
3. [Parameters](#3-parameters)
4. [Return values](#4-return-values)
5. [Arguments](#5-arguments)
6. [Function expressions](#6-function-expressions)
7. [Arrow functions](#7-arrow-functions)
8. [Callback and higher order functions](#8-callback-and-higher-order-functions)
9. [Built-in functions](#9-built-in-functions)
10. [Quick revision](#10-quick-revision)

---

## 1. What is a function

```mermaid
flowchart LR
    A["📥 Input"] --> B["⚙️ Function does the work"] --> C["📤 Output"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**Why use functions?**

- Reuse the same code
- Break a big program into small parts
- Make code easy to read and fix

```mermaid
flowchart LR
    A["function"] --> B["name<br/>greet"] --> C["( parameters )"] --> D["{ code to run }"]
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

A function with **no input**:

📁 **Practice file: `functions-without-return.js`**

```javascript
// function is a block of code which can be reused

// create a function which take 2 numbers and return me result

// zero argument function
function greet()
{
    console.log("Hello JS");
    
}

greet()
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello JS
```

`greet` has no `return`. It only prints a message.

</details>

### Local variables

A variable made inside a function works **only inside** that function.

```javascript
function myCar() {
    let carName = "Volvo";
    console.log("Inside: " + carName);
}
myCar();
console.log(typeof carName);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Inside: Volvo
undefined
```

Outside the function, `carName` does not exist.

</details>

---

## 2. Calling a function

A function does **not** run when you write it. It runs when you **call** it with `()`.

```mermaid
flowchart LR
    A["Write the function"] --> B["Nothing happens yet"] --> C["Call: greet()"] --> D["Code runs"]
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

### Call it many times

📁 **Practice file: `functions-argumented.js`**

```javascript
// function is a block of code which can be reused

// create a function which take 2 numbers and return me result

// 2 argument function
function add(num1,num2)
{
    console.log(`Result is ${num1+num2}`);
}

add(12,36)
add(12,12)
add(102,36)
add(9+21,"JS")
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Result is 48
Result is 24
Result is 138
Result is 30JS
```

In the last call, `9+21` is `30`. Then `30 + "JS"` joins as text: `30JS`.

</details>

### With `()` and without `()`

```javascript
function sayHello() {
    return "Hello World";
}
console.log(sayHello());
console.log(sayHello);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello World
[Function: sayHello]
```

`sayHello()` runs the function. `sayHello` is only the function itself.

</details>

```mermaid
flowchart LR
    A["sayHello"] -->|"add ()"| B["runs the code"]
    A -->|"no ()"| C["just the function"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### Call from a button click (web page)

```html
<button onclick="sayHi()">Click Me</button>
<p id="demo"></p>

<script>
function sayHi() {
    document.getElementById("demo").innerHTML = "Hello World";
}
</script>
```

Save it as an `.html` file and open it in a browser.

---

## 3. Parameters

**Parameters** are the names in the function. **Arguments** are the real values you send.

```mermaid
flowchart LR
    A["add(12, 36)<br/>arguments"] --> B["num1 = 12<br/>num2 = 36<br/>parameters"] --> C["Result is 48"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### One parameter and two parameters

```javascript
function sayHello(name) {
    return "Hello " + name;
}
function fullName(firstName, lastName) {
    return firstName + " " + lastName;
}
console.log(sayHello("Mukesh"));
console.log(fullName("Mukesh", "Otwani"));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello Mukesh
Mukesh Otwani
```

</details>

### Missing value

If you do not send a value, the parameter is `undefined`.

```javascript
function add(num1, num2) {
    console.log(num1, num2, num1 + num2);
}
add(5);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5 undefined NaN
```

`5 + undefined` gives `NaN` (Not a Number).

</details>

### Default (optional) parameters

Give a value in the function. It is used when nothing is sent.

📁 **Practice file: `functions-optional-parameter.js`**

```javascript
function add(num1=0,num2=0)
{
    console.log(num1+num2);
    
}

add()
```

<details>
<summary><b>▶ Show output</b></summary>

```text
0
```

No values were sent, so both are `0`.

</details>

```javascript
function add(num1 = 0, num2 = 0) {
    console.log(num1 + num2);
}
add(5);
add(5, 10);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5
15
```

</details>

```mermaid
flowchart LR
    A{"Value sent?"} -->|"yes"| B["use your value"]
    A -->|"no"| C["use the default"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

---

## 4. Return values

`return` sends a value back to the place where the function was called. The function **stops** there.

```mermaid
flowchart LR
    A["add(12, 36)"] --> B["x = 48"] --> C["return x"] --> D["value = 48"]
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

📁 **Practice file: `functions-with-return.js`**

```javascript
// function is a block of code which can be reused

// create a function which take 2 numbers and return me result

// 2 argument function
function add(num1,num2)
{
    let x=num1+num2
    return x
}

function mul(num1,num2,num3)
{
    let abc=num1*num2*num3
    return abc
}

let value=add(12,36)
console.log(`Value is ${value}`);

let mulresult=mul(12,2,3)
console.log(`Value is ${mulresult}`);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Value is 48
Value is 72
```

</details>

### Use several returned values together

📁 **Practice file: `functions-expense-example.js`**

```javascript
function personalLoan()
{
    return 10000
}

function dailyExpense()
{
    return 1000   
}

function carLoan()
{
    return 10000
}

let pl=personalLoan()

let de=dailyExpense()

let cl=carLoan()

function finalExpense()
{
    console.log("Monthly Expense Is "+(pl+de+cl));
    
}

finalExpense()
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Monthly Expense Is 21000
```

10000 + 1000 + 10000 = 21000

</details>

```mermaid
flowchart LR
    A["personalLoan()<br/>10000"] --> D["finalExpense()"]
    B["dailyExpense()<br/>1000"] --> D
    C["carLoan()<br/>10000"] --> D
    D --> E["Monthly Expense 21000"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class D c1
    class B c2
    class C c3
    class E c4
```

### Code after `return` never runs

```javascript
function test() {
    return "Done";
    console.log("This line never runs");
}
console.log(test());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Done
```

</details>

### Early return

```javascript
function checkAge(age) {
    if (age < 18) {
        return "Too young";
    }
    return "Access granted";
}
console.log(checkAge(15));
console.log(checkAge(25));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Too young
Access granted
```

</details>

```mermaid
flowchart LR
    A{"age < 18 ?"} -->|"yes"| B["Too young"]
    A -->|"no"| C["Access granted"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

### No `return` means `undefined`

```javascript
function multiply(a, b) {
    let x = a * b;
}
console.log(multiply(4, 3));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
undefined
```

</details>

| `console.log()` | `return` |
|---|---|
| Shows a value on the screen | Gives a value back to the code |
| You cannot reuse the value | You can store and reuse it |

---

## 5. Arguments

### Order matters

```javascript
function subtract(a, b) {
    return a - b;
}
console.log(subtract(10, 5));
console.log(subtract(5, 10));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5
-5
```

</details>

### Rest parameter `...`

It collects **all the extra values** into an array. It must be the **last** parameter.

```mermaid
flowchart LR
    A["add(12, 23, 35, 11, 12)"] --> B["num1 = 12"]
    A --> C["num2 = 23"]
    A --> D["num3 = [35, 11, 12]"]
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

📁 **Practice file: `functions-rest-parameter.js`**

```javascript
function add(num1,num2,...num3)
{
    let result=num1+num2+num3[0]+num3[1]+num3[2]

    return result
}

let addresult=add(12,23,35,11,12)

console.log(addresult);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
93
```

This code reads only `num3[0]` to `num3[2]`. With more values they are ignored. With fewer you get `NaN`.

</details>

A better way that adds **any number** of values:

```javascript
function add(...numbers) {
    let total = 0;
    for (let n of numbers) {
        total += n;
    }
    return total;
}
console.log(add(12, 23, 35, 11, 12));
console.log(add(1, 2));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
93
3
```

</details>

### Rest parameter with a loop (practice)

```mermaid
flowchart LR
    A["add(12, 12, 35)"] --> B["num1 = [12, 12, 35]"] --> C["loop: 0 + 12 + 12 + 35"] --> D["59"]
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

📁 **Practice file: `function-restdemo.js`**

```javascript
// Rest Parameter (...num1):
// Rest parameter allows a function to accept
// any number of arguments as an array.

function add(...num1) {
    
    // Variable to store the total sum
    let sum = 0;

    // Loop through all values received in num1 array
    for (let n1 of num1) {
        
        // Add each number to sum
        sum = sum + n1;
    }

    // Return the final calculated sum
    return sum;
}

// Calling the function with multiple arguments
// All values will be collected into num1 as an array
let result = add(12, 12, 35);

// Printing the result
console.log(result);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
59
```

`for...of` takes one value at a time from the array, so **any number** of values works.

</details>

### The `arguments` object

Every normal function has `arguments`. It holds all values that were sent.

```javascript
function findMax() {
    let max = -Infinity;
    for (let n of arguments) {
        if (n > max) max = n;
    }
    return max;
}
console.log(findMax(1, 123, 500, 88));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
500
```

</details>

### Copy or original?

```javascript
function changeNumber(x) { x = 100; }
function changeObject(p) { p.name = "Rohit"; }

let age = 30;
let user = { name: "Mukesh" };

changeNumber(age);
changeObject(user);

console.log(age);
console.log(user.name);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
30
Rohit
```

</details>

```mermaid
flowchart LR
    A["number, string, boolean"] --> B["function gets a copy<br/>original stays same"]
    C["object, array"] --> D["function can change<br/>the original"]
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

## 6. Function expressions

A function can be **stored in a variable**. Then you call it with the variable name.

```javascript
const multiply = function (a, b) {
    return a * b;
};
console.log(multiply(4, 3));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
12
```

A function with no name is called an **anonymous function**.

</details>

### Practice: add two numbers with an expression

```mermaid
flowchart LR
    A["function (n1, n2)"] -->|"stored in"| B["variable abc"] -->|"abc(12, 12)"| C["Sum is 24"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

📁 **Practice file: `function-expression.js`**

```javascript
// Function Expression:
// A function expression is when a function is assigned to a variable.
// The function can be called later using the variable name.

let abc = function (n1, n2) {
    
    // Adding two numbers received as parameters
    let result = n1 + n2;

    // Returning the calculated result
    return result;
};

// Calling the function using the variable name `abc`
// Passing 12 and 12 as arguments
let sum = abc(12, 12);

// Printing the result in the console
console.log("Sum is " + sum);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Sum is 24
```

</details>

### Send a function to another function (callback)

```javascript
function run(fn) {
    return fn();
}
const sayHello = function () {
    return "Hello";
};
console.log(run(sayHello));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello
```

</details>

### Hoisting

A **declaration** can be called before it is written. An **expression** cannot.

```javascript
console.log(add(2, 3));

function add(a, b) {
    return a + b;
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5
```

</details>

```javascript
console.log(add(2, 3));

const add = function (a, b) {
    return a + b;
};
```

<details>
<summary><b>▶ Show output</b></summary>

```text
ReferenceError: Cannot access 'add' before initialization
```

</details>

```mermaid
flowchart LR
    A["Call before writing"] --> B{"Which type?"}
    B -->|"declaration"| C["✅ works"]
    B -->|"expression"| D["❌ ReferenceError"]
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

## 7. Arrow functions

A **shorter way** to write a function expression.

```mermaid
flowchart TD
    A["function (a, b)<br/>{ return a * b }"] -->|"shorter"| B["(a, b) => a * b"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

Your `add` and `greet` functions as arrow functions:

```javascript
const add = (num1, num2) => num1 + num2;
const greet = () => "Hello JS";
const square = x => x * x;

console.log(add(12, 36));
console.log(greet());
console.log(square(5));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
48
Hello JS
25
```

</details>

| Rule | Example |
|---|---|
| No parameter: need `()` | `() => "Hi"` |
| One parameter: `()` optional | `x => x * x` |
| Two or more: need `()` | `(a, b) => a + b` |
| One line: no `{ }`, no `return` | `a => a * 2` |
| With `{ }`: you must write `return` | `a => { return a * 2; }` |

```javascript
const wrong = x => { x * 2 };
const right = x => { return x * 2; };
console.log(wrong(5));
console.log(right(5));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
undefined
10
```

</details>

### Practice: arrow function with a block body

Arrow functions are also called **lambda functions** in many languages.

```mermaid
flowchart LR
    A["add(12, 35)"] --> B["n1 = 12, n2 = 35"] --> C["result = 47"] --> D["return 47"]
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

📁 **Practice file: `function-arrow-functions.js`**

```javascript
// Arrow Function:
// Arrow function is a shorter way to write a function.
// It can be assigned to a variable just like a function expression.
// Arrow functions are commonly used in modern JavaScript.

let add = (n1, n2) => {
    
    // Add the two numbers passed as parameters
    let result = n1 + n2;

    // Return the calculated result
    return result;
};

// Calling the arrow function using the variable name `add`
// Passing 12 and 35 as arguments
let sum = add(12, 35);

// Printing the result to the console
console.log(sum);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
47
```

</details>

### Do not use arrow functions as object methods

An arrow function has no `this` of its own.

```javascript
const user = {
    name: "Mukesh",
    normal: function () { return this.name; },
    arrow: () => this?.name
};
console.log(user.normal());
console.log(user.arrow());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Mukesh
undefined
```

</details>

---

## 8. Callback and higher order functions

In JavaScript a function is a **value**. You can send it to another function, like a number or a string.

```mermaid
flowchart TD
    A["Higher order function<br/>receives or returns a function"] -->|"runs"| B["Callback function<br/>the one you send in"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

| Word | Simple meaning |
|---|---|
| **Callback** | A function passed into another function, to be run by it |
| **Higher order function** | A function that takes a function, or returns one |

### Callback with a normal function

📁 **Practice file: `function-higher-order-function.js`**

```javascript
// Higher Order Function:
// A higher order function is a function that can accept another function
// as an argument or can return a function.

// Callback Function:
// A callback function is a function that is passed as an argument
// to another function and gets executed later.

function sample(name, callback) {
    
    // Executing initial steps of the test
    console.log("Executing Test >>> " + name);

    // Calling the callback function
    // The callback contains the actual test logic
    callback();

    // Executing final steps of the test
    console.log("Finished Test >>> " + name);
}

// Calling the higher order function `sample`
// Passing test name as first argument
// Passing an anonymous function as callback
sample("Login Test", function () {
    
    // This is the callback function
    // It will be executed inside the sample() function
    console.log("Checking Login Functionality");
});
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Executing Test >>> Login Test
Checking Login Functionality
Finished Test >>> Login Test
```

`sample` is the higher order function. The anonymous function is the callback.

</details>

```mermaid
flowchart LR
    A["sample('Login Test', callback)"] --> B["Executing Test"] --> C["callback()<br/>Checking Login"] --> D["Finished Test"]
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

### The same with an arrow function

📁 **Practice file: `function-higher-order-function1.js`**

```javascript
// Higher Order Function:
// A higher order function is a function that can accept another function
// as an argument.

// Callback Function:
// A callback function is a function that is passed as an argument
// to another function and executed later.

// `sample` is a higher order function because it accepts a function (`xyz`)
function sample(name, xyz) {
    
    // Prints the start of the test execution
    console.log("Executing Test >>> " + name);

    // Executing the callback function
    // `xyz` contains the actual test steps
    xyz();

    // Prints the end of the test execution
    console.log("Finished Test >>> " + name);
}

// Calling the higher order function `sample`
// Passing test name as first argument
// Passing an arrow function as callback (xyz)
sample("Login Test", () => {
    
    // This arrow function is the callback function
    console.log("Checking Login Functionality");
});
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Executing Test >>> Login Test
Checking Login Functionality
Finished Test >>> Login Test
```

Only the way of writing the callback changed. The output is the same.

</details>

### Pass the name, not the call

```javascript
function show(result) {
    console.log("Sum: " + result);
}
function calculate(a, b, callback) {
    callback(a + b);
}
calculate(5, 5, show);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Sum: 10
```

Write `show`, **not** `show()`. With `()` it runs immediately, before `calculate` can use it.

</details>

```mermaid
flowchart LR
    A["calculate(5, 5, show)"] --> B["sum = 10"] --> C["callback(10)"] --> D["show prints Sum: 10"]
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

### Many callbacks in one function

📁 **Practice file: `doubt-session.js`**

```javascript
function akansha(num1, callback1,callback2,callback3)
{
    callback1()
    callback2()
    callback3()
}

akansha("Hello",function()
{   
    
},
function()
{
    
}
,
function()
{

}

)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
(no output)
```

It prints nothing, because all three functions are **empty**. `num1` receives `"Hello"` but is not used.

</details>

```mermaid
flowchart LR
    A["akansha(...)"] --> B["callback1()"] --> C["callback2()"] --> D["callback3()"]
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

The same code with something inside each function:

```javascript
function akansha(num1, callback1, callback2, callback3) {
    console.log(num1);
    callback1();
    callback2();
    callback3();
}
akansha("Hello",
    () => console.log("first"),
    () => console.log("second"),
    () => console.log("third"));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Hello
first
second
third
```

</details>

### A parameter can receive any type

```mermaid
flowchart LR
    A["f2(num1)"] --> B["array"]
    A --> C["object"]
    A --> D["function"]
    A --> E["boolean"]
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

📁 **Practice file: `doubt-session2.js`** (part 1)

```javascript
// Simple function with no parameters
function f1() {
    // This function does not take any input
    // and does not return anything
}

// Function with one parameter
// JavaScript is dynamically typed, so the parameter
// can accept any type of data
function f2(num1) {
    
    // The value of num1 depends on what is passed
    console.log("Received value:", num1);
}

// Function calls with different data types
f1(); // Calling function with no arguments

f2([10, 20, 30]);            // Passing an array
f2({ "name": "karthik" });   // Passing an object
f2(function () {             // Passing a function (callback)
   console.log("Hey Karthik");
});
f2(true);                    // Passing a boolean
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Received value: [ 10, 20, 30 ]
Received value: { name: 'karthik' }
Received value: [Function (anonymous)]
Received value: true
```

Passing a function does not run it. `f2` only prints it. It runs only if `f2` calls `num1()`.

</details>

### Callbacks in Playwright tests

`test()` is a higher order function from Playwright. The second value is your callback with the test steps.

```mermaid
flowchart LR
    A["test(title, callback)"] --> B["Playwright starts the test"] --> C["runs your async callback"] --> D["pass or fail"]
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

📁 **`doubt-session2.js`** (part 2)

```javascript
// Playwright Test Example using Arrow Function
// `test` is a higher order function provided by Playwright
// async indicates the function can perform asynchronous operations

test('has title', async () => {
    
    // Test steps go here
    
});


// Playwright Test Example using Function Expression
// Same behavior as above, just different syntax

test('has title', async function () {
    
    // Test steps go here
    
});
```

> ℹ️ This part runs inside a Playwright project, not with plain `node`. It needs `const { test } = require('@playwright/test');` at the top. Also give the two tests **different titles**, because Playwright does not allow the same title twice in one file.

### Array methods use callbacks too

```javascript
const numbers = [45, 4, 9, 16, 25];

numbers.forEach(n => console.log(n));
console.log(numbers.map(n => n * 2));
console.log(numbers.filter(n => n > 10));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
45
4
9
16
25
[ 90, 8, 18, 32, 50 ]
[ 45, 16, 25 ]
```

</details>

```mermaid
flowchart LR
    A["[45, 4, 9, 16, 25]"] -->|"forEach"| B["do something with each"]
    A -->|"map"| C["new array, changed values"]
    A -->|"filter"| D["new array, matching values"]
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

### Run later: `setTimeout`

```javascript
console.log("Start");
setTimeout(() => console.log("After 1 second"), 1000);
console.log("End");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Start
End
After 1 second
```

`End` prints before the callback, because JavaScript does not wait.

</details>

### A function that returns a function

```javascript
function multiplier(x) {
    return function (y) {
        return x * y;
    };
}
const double = multiplier(2);
console.log(double(8));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
16
```

</details>

---

## 9. Built-in functions

JavaScript already has many ready functions. You only call them.

```mermaid
flowchart LR
    A["Built-in"] --> B["Math.abs()<br/>remove minus sign"]
    A --> C["Date.now()<br/>time in milliseconds"]
    A --> D["isNaN()<br/>is it not a number?"]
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

📁 **Practice file: `functions-builtin-methods.js`**

```javascript
let result=Math.abs(2.11)

console.log(result);

let date=Date.now()

console.log(date);

isNaN()
```

<details>
<summary><b>▶ Show output</b></summary>

```text
2.11
1798194312087
```

`Date.now()` counts milliseconds since 1 January 1970, so your number will be different. `isNaN()` is called here but not printed, so you see nothing for it.

</details>

```javascript
console.log(Math.abs(-7));
console.log(isNaN("JS"));
console.log(isNaN(25));
console.log(isNaN());
```

<details>
<summary><b>▶ Show output</b></summary>

```text
7
true
false
true
```

</details>

---

## 10. Quick revision

```mermaid
flowchart LR
    A["Functions"] --> B["Declaration<br/>function add() {}"]
    A --> C["Expression<br/>const add = function() {}"]
    A --> D["Arrow<br/>const add = () => {}"]
    A --> E["Built-in<br/>Math.abs()"]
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

| Word | Simple meaning |
|---|---|
| Call | Run the function using `()` |
| Parameter | Name inside the function |
| Argument | Value you send |
| `return` | Send a value back and stop |
| Default parameter | Value used when nothing is sent |
| Rest `...` | Collect many values into an array |
| Callback | Function passed into another function |
| Higher order function | Takes or returns a function |

---

## 📝 Quick recap (read before an interview)

### 1️⃣ What is a function?
A **reusable block of code** that does one job. Write it once, use it many times.  
⚠️ *Remember:* A variable made inside a function **cannot be used outside** it.

### 2️⃣ Calling a function
A function runs only when it is **called** with `()`, like `greet()`.  
Without `()`, you get the function itself and it does not run.  
⚠️ *Remember:* `greet` is not the same as `greet()`. Only `()` runs the function.

### 3️⃣ Parameters
**Parameters** are the names in the function: `add(num1, num2)`.  
A missing value is `undefined`, unless there is a **default**: `num1 = 0`.  
⚠️ *Remember:* JavaScript **does not check** the type or number of values you send.

### 4️⃣ Return value
`return` sends a value back and **stops** the function.  
No `return` means the result is `undefined`.  
⚠️ *Remember:* Code written **after** `return` never runs.

### 5️⃣ Arguments
**Arguments** are the real values we send: `add(12, 36)`. **Order matters.**  
**Rest** `...nums` collects many values into an array. It must be last.  
⚠️ *Remember:* Changing an **object** inside a function changes the original. A number or string stays the same.

### 6️⃣ Function expression
A function **stored in a variable**: `const add = function (a, b) { return a + b; };`  
It cannot be used before that line. A function declaration can.  
⚠️ *Remember:* Calling it **before** its line gives a `ReferenceError` (with `const` or `let`).

### 7️⃣ Arrow function
A **short** way to write a function: `const add = (a, b) => a + b;`  
With `{ }` you must write `return`. It has no `this` of its own.  
⚠️ *Remember:* **Do not use** an arrow function as an object method, because `this` will not point to the object.

### 8️⃣ Callback and higher order functions  
A **callback** is a function passed into another function, which runs it.  
A **higher order function** takes a function or returns one, like `map()`, `filter()` and Playwright `test()`.  
⚠️ *Remember:* pass `show`, **not** `show()`.

### 9️⃣ Built-in functions
**Ready-made** by JavaScript, we only call them.  
`Math.abs()` removes the minus sign, `Date.now()` gives time in milliseconds, `isNaN()` checks "not a number".  
⚠️ *Remember:* `isNaN("JS")` is `true`, but `isNaN("25")` is `false`, because text is first changed to a number.


