<div align="center">

# ⚠️ JavaScript Error Handling 🛡️

### `try` &nbsp;•&nbsp; `catch` &nbsp;•&nbsp; `finally` &nbsp;•&nbsp; `throw`

*Simple notes with pictures, runnable examples and a quick recap*

</div>

---

## 📚 Contents

| # | Topic | In short |
|:-:|---|---|
| 1 | 🐞 [What is an error](#-1-what-is-an-error) | Why programs stop |
| 2 | 🛡️ [try and catch](#-2-try-and-catch) | Handle the problem |
| 3 | 🏁 [finally](#-3-finally) | Always runs |
| 4 | 📦 [The Error object and error types](#-4-the-error-object-and-error-types) | name, message, stack |
| 5 | 🔍 [Check the type with instanceof](#-5-check-the-type-with-instanceof) | Which error is it? |
| 6 | 🚀 [throw](#-6-throw) | Raise your own error |
| 7 | 🎨 [Custom error](#-7-custom-error) | Your own error type |
| 8 | 🌐 [Browser examples](#-8-browser-examples) | alert and text box |
| 9 | 📝 [Quick recap](#-9-quick-recap) | Interview revision |

### 🗺️ The big picture

```mermaid
flowchart TD
    A["Error handling"] --> B["try<br/>risky code"]
    A --> C["catch<br/>handle the error"]
    A --> D["finally<br/>always runs"]
    A --> E["throw<br/>create your own error"]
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

## 🐞 1. What is an error

An **error** is a problem that stops the normal flow of a program. There are two main kinds:

```mermaid
flowchart TD
    A["Error"] --> B["Syntax error<br/>code is written wrong"]
    A --> C["Runtime error<br/>code runs, then fails"]
    B --> D["program does not start<br/>try catch cannot help"]
    C --> E["try catch can handle it"]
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

Without handling, the program **stops** at the error:

```javascript
console.log("Start");
console.log(a);          // a is not defined
console.log("End");      // never runs
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Start
ReferenceError: a is not defined
```

</details>

### 🔎 How to read an error message

```text
ReferenceError: a is not defined
    at file:///Users/.../day14/Exception.js:2:13
    at ModuleJob.run (node:internal/modules/esm/module_job:370:25)
```

```mermaid
flowchart LR
    A["ReferenceError<br/>name"] --> B["a is not defined<br/>message"] --> C["Exception.js:2:13<br/>file, line 2, column 13"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

The list of `at ...` lines is called the **stack trace**. Look first for **your own file name** in it.

> [!IMPORTANT]
> A `SyntaxError` in your file cannot be caught, because the file never starts running. A `SyntaxError` that happens **while running** (for example in `JSON.parse`) can be caught.

---

## 🛡️ 2. try and catch

| Block | Job |
|---|---|
| 🧪 `try` | put the risky code here |
| 🧯 `catch` | runs **only if** an error happens in `try` |

```mermaid
flowchart TD
    A["try block"] --> B{"error?"}
    B -->|"no"| C["finish try<br/>skip catch"]
    B -->|"yes"| D["skip the rest of try<br/>run catch"]
    C --> E["program continues"]
    D --> E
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
console.log("Start");
try {
    console.log(a);
    console.log("This line is skipped");
} catch (error) {
    console.log("Caught: " + error.message);
}
console.log("End");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Start
Caught: a is not defined
End
```

</details>

---

## 🏁 3. finally

`finally` runs **always**: with an error or without one. It is used for clean up, like closing a connection, a file or a browser.

```mermaid
flowchart LR
    A["try"] -->|"error"| B["catch"] --> C["finally"]
    A -->|"no error"| C
    C --> D["next code"]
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

**`Exception.js`**

```javascript
// Error is the parent class for all built-in JavaScript error types

console.log("Start");  // execution begins

try
{
   // Creating an array with negative length will throw a RangeError
   let array = new Array(-1);

   // This line will not execute because error occurs above
   console.log(array);
}
catch (error) // 'error' is the object created from Error class
{
    console.log("Something went wrong please try later");

    // Type of error (RangeError, TypeError, ReferenceError etc.)
    console.log(error.name);

    // Actual description of the problem
    console.log(error.message);

    // Full stack trace (generally used for debugging)
    // console.log(error.stack);
}
finally
{
    // This block ALWAYS runs whether error happens or not
    console.log("Closing the connection");
}

console.log("End");  // program continues after try-catch-finally
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Start
Something went wrong please try later
RangeError
Invalid array length
Closing the connection
End
```

</details>

`new Array(-1)` is not allowed, so JavaScript throws a `RangeError`. `console.log(array)` is skipped.

> [!TIP]
> `console.log(error.stack)` shows the full stack trace. It is useful for debugging.

---

## 📦 4. The Error object and error types

The `error` in `catch (error)` is an **object**. `Error` is the **parent class** of all built-in errors.

| Property | Meaning |
|---|---|
| `error.name` | type of the error |
| `error.message` | what went wrong |
| `error.stack` | where it happened |

```mermaid
flowchart TD
    A["Error<br/>parent"] --> B["ReferenceError"]
    A --> C["TypeError"]
    A --> D["RangeError"]
    A --> E["SyntaxError"]
    A --> F["URIError"]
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

| Error | When it happens | Example |
|---|---|---|
| `ReferenceError` | name does not exist | `console.log(a)` |
| `TypeError` | wrong kind of value | `null.name` |
| `RangeError` | number is out of range | `new Array(-1)` |
| `SyntaxError` | text or code is written wrong | `JSON.parse("{bad")` |
| `URIError` | wrong URI text | `decodeURIComponent("%")` |

```javascript
const tests = [
    () => a,
    () => null.name,
    () => new Array(-1),
    () => JSON.parse("{bad"),
    () => decodeURIComponent("%")
];

for (const test of tests) {
    try {
        test();
    } catch (error) {
        console.log(error.name + " -> " + error.message);
    }
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
ReferenceError -> a is not defined
TypeError -> Cannot read properties of null (reading 'name')
RangeError -> Invalid array length
SyntaxError -> Expected property name or '}' in JSON at position 1 (line 1 column 2)
URIError -> URI malformed
```

</details>

---

## 🔍 5. Check the type with instanceof

`instanceof` asks: **is this error of this type?** Then each type can get its own message.

```mermaid
flowchart TD
    A["catch error"] --> B{"ReferenceError?"}
    B -->|"yes"| B1["Reference message"]
    B -->|"no"| C{"TypeError?"}
    C -->|"yes"| C1["Type message"]
    C -->|"no"| D{"RangeError?"}
    D -->|"yes"| D1["Range message"]
    D -->|"no"| E["URIError check,<br/>then Unknown Error"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class B1 c2
    class C c3
    class C1 c4
    class D c0
    class D1 c1
    class E c2
```

**`Exception1.js`**

```javascript
// Error is the parent class for all built-in JavaScript error types

console.log("Start");  // execution starts

try
{
   // Creating array with negative size -> will throw RangeError
   let array = new Array(-1);

   // This will not run because error occurs above
   console.log(array);
}
catch(error) // 'error' is an object derived from Error class
{
    // Checking error type using instanceof

    if(error instanceof ReferenceError)
    {
        console.log("Reference Error " + error.name + " " + error.message);
    }
    else if(error instanceof TypeError)
    {
        console.log("Type Error " + error.name + " " + error.message);
    }
    else if(error instanceof RangeError)
    {
        console.log("Range Error " + error.name + " " + error.message);
    }
    else if(error instanceof URIError)
    {
        console.log("URI Error " + error.name + " " + error.message);
    }
    else
    {
        // fallback if some unknown error occurs
        console.log("Unknown Error " + error.name + " " + error.message);
    }
}
finally
{
    // always executed
    console.log("Closing the connection");
}

console.log("End");  // rest of program continues
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Start
Range Error RangeError Invalid array length
Closing the connection
End
```

</details>

---

## 🚀 6. throw

`throw` lets **you** create an error, for example when a business rule is broken.

```mermaid
flowchart LR
    A["checkAge 17"] --> B{"age below 18?"}
    B -->|"yes"| C["throw error"] --> D["catch"]
    B -->|"no"| E["return Allowed"]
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
function checkAge(age) {
    if (age < 18) {
        throw new Error("Apply after 18");
    }
    return "Allowed";
}

for (const age of [21, 17]) {
    try {
        console.log(checkAge(age));
    } catch (error) {
        console.log(error.name + ": " + error.message);
    }
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Allowed
Error: Apply after 18
```

</details>

| You write | `error.message` | `error.name` |
|---|---|---|
| `throw "input is too low"` | `undefined` | `undefined` |
| `throw new Error("input is too low")` | `input is too low` | `Error` |

> [!TIP]
> ✅ Better: throw an **Error object**, because it has a name, a message and a stack trace.

---

## 🎨 7. Custom error

You can make your own error type. Three rules:

1. `extends Error`
2. call `super(message)`
3. set `this.name`

```mermaid
flowchart TD
    A["Error<br/>built in"] -->|"extends"| B["NotEligibleError<br/>our own"]
    B --> C["throw it in Exception2.js"]
    C --> D["catch reads name and message"]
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

**`LoginError.js`**

```javascript
// Custom Error Class
// NotEligibleError will behave like built-in errors but with custom meaning

export class NotEligibleError extends Error
{
    // Rule 1 → To create your own error, you must inherit the Error class
    // Rule 2 → Pass the message to the parent constructor using super()
    // Rule 3 → Set custom name so logs & reports show meaningful info

    constructor(message)
    {
        // calling parent (Error) constructor
        super(message);

        // storing message (optional because super already does this)
        this.message = message;

        // changing error type from "Error" to "NotEligibleError"
        this.name = "NotEligibleError";
    }
}

// NotEligibleError → custom error type
// message → provided at the time of throwing the error
```

**`Exception2.js`**

```javascript
// Importing custom error class
import { NotEligibleError } from "./LoginError.js";

function checkAge(age)
{
    // Business rule: minimum age must be 18
    if(age < 18)
    {
        // Creating object of custom error
        let ref = new NotEligibleError(
            "Please wait you can apply after 18 - Focus on study"
        );

        // Creating object of default JS Error class
        let ref1 = new Error(
            "Please wait you can apply after 18 - Focus on study"
        );

        // Throwing error object
        // Rule: you should throw object/reference of an Error class
        throw ref1;   // you can replace with ref to use custom error
    }

    // If validation passes
    return "Allowed - Please fill this form";
}

try
{
    // Calling function
    let response = checkAge(17);

    // This will run only if no error
    console.log(response);
}
catch(error)
{
    // Catch receives the same object that was thrown
    console.log("Details " + error.message + " " + error.name);
}
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Details Please wait you can apply after 18 - Focus on study Error
```

</details>

> [!NOTE]
> The line `this.message = message` is optional, because `super(message)` already saves the message.

> [!IMPORTANT]
> `Exception2.js` throws `ref1` (the normal `Error`), so the name is `Error`. If you change it to `throw ref;`, the output is:

```text
Details Please wait you can apply after 18 - Focus on study NotEligibleError
```

```mermaid
flowchart LR
    A["throw ref1"] --> B["name: Error"]
    C["throw ref"] --> D["name: NotEligibleError"]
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

### ✏️ Picture: how the two files connect

Follow the numbers **1 to 8** in the picture.

![How LoginError.js and Exception2.js work together](login_error_flow.png)

---

## 🌐 8. Browser examples

> [!NOTE]
> These use `alert` and `document`, so run them **in a browser**, not in Node.

### 💬 Example 1: try, catch, finally with alert

```javascript
try{
    // code test
    alert("Hi Everyone");
    alert(x);
    alert("Not gonna work");

}catch(err){
    console.log(err);
}finally{
    alert("Bye Everyone");
}
```

```mermaid
flowchart LR
    A["popup: Hi Everyone"] --> B["alert x fails"] --> C["console: ReferenceError"] --> D["popup: Bye Everyone"]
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

<details>
<summary><b>▶ Show output</b></summary>

```text
Popup:   Hi Everyone
Console: ReferenceError: x is not defined
Popup:   Bye Everyone
```

</details>

`x` was never created. So `"Not gonna work"` never appears.

### ⌨️ Example 2: throw with a text box

Save this as `check.html` and open it in the browser. Press `F12` to see the console.

```html
<input id="numTextfield" placeholder="Number from 5 to 10">
<button id="checkButton">Check</button>

<script>
document.querySelector("#checkButton").addEventListener("click",function(){

    var num = document.querySelector("#numTextfield").value;

    try{
        if(num < 5)
        {
            throw "input is too low"
        } else if(num > 10)
        {
            throw "input is too high"
        }

    }catch(err){
        console.log(err);
    }

})
</script>
```

```mermaid
flowchart TD
    A["click Check"] --> B["read the text box"] --> C{"number?"}
    C -->|"below 5"| D["throw: too low"]
    C -->|"above 10"| E["throw: too high"]
    C -->|"5 to 10"| F["nothing is printed"]
    D --> G["catch prints it"]
    E --> G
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
```

| You type | Console shows |
|---|---|
| `3` | `input is too low` |
| `12` | `input is too high` |
| `7` | nothing |
| empty box | `input is too low` |
| `abc` | nothing |

> [!WARNING]
> The text box gives a **string**. An empty string counts as `0`, and `abc` passes both checks. To stop this, add: `if (num === "" || isNaN(num)) throw "not a number";`

---

## 📝 9. Quick recap

| Topic | Key point | ⚠️ Remember |
|---|---|---|
| 1️⃣ **Error** | A problem that stops the program. Syntax errors stop it before it starts; runtime errors happen while it runs. | `try...catch` cannot fix a syntax error in your own file. |
| 2️⃣ **try and catch** | Risky code goes in `try`. `catch` runs only when an error happens. | The lines after the error inside `try` are skipped. |
| 3️⃣ **finally** | Runs with or without an error. Good for closing connections, files or browsers. | `finally` runs even if `try` has a `return`. |
| 4️⃣ **Error object** | It has `name`, `message` and `stack`. `Error` is the parent of the built-in error types. | Use `stack` for debugging, `message` for people. |
| 5️⃣ **instanceof** | Checks the type of an error, so each type can be handled differently. | Check child types before `Error`, because every error is also an `Error`. |
| 6️⃣ **throw** | Creates your own error when a rule is broken. | Throw `new Error("...")`, not a plain string. |
| 7️⃣ **Custom error** | A class that `extends Error`, calls `super(message)` and sets `this.name`. | Without `this.name`, the name stays `Error`. |

<div align="center">

**🎯 Happy testing! Catch every error. 🐞**

</div>
