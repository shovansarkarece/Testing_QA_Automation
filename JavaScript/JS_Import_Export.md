<div align="center">

# 📦 JavaScript Import and Export 🔗

### `export` &nbsp;•&nbsp; `import` &nbsp;•&nbsp; `require`

*Share code between files, with pictures, examples and a quick recap*

</div>

---

## 📚 Contents

| # | Topic | In short |
|:-:|---|---|
| 1 | 💡 [What is a module](#-1-what-is-a-module) | One file, one job |
| 2 | 📤 [Export one function](#-2-export-one-function) | Only what you export is shared |
| 3 | 📤📤 [Export many functions](#-3-export-many-functions) | export in front |
| 4 | 🧾 [Export list at the end](#-4-export-list-at-the-end) | Same result, one line |
| 5 | 🗃️ [Export variables, object and array](#-5-export-variables-object-and-array) | Not only functions |
| 6 | 🕰️ [require and import](#-6-require-and-import) | Old way and new way |
| 7 | 📝 [Quick recap](#-7-quick-recap) | Interview revision |

### 🗺️ The big picture

```mermaid
flowchart LR
    A["math.js<br/>add, sub, mul, div"] --> B["user1.js"]
    A --> C["user2.js"]
    A --> D["user3.js"]
    A --> E["application.js"]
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

Write the code **once** in one file. Use it in **many** files.

---

## 💡 1. What is a module

A **module** is a JavaScript file that shares code. `export` gives code out. `import` takes code in.

```mermaid
flowchart LR
    A["math.js<br/>export"] -->|"add"| B["application.js<br/>import"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

> [!NOTE]
> In Node, `import` needs `"type": "module"` in `package.json` (or files ending in `.mjs`).

```json
{ "type": "module" }
```

---

## 📤 2. Export one function

Here only `add` has `export`. `sub` stays **private** to `math.js`.

```mermaid
flowchart TD
    A["math.js"] --> B["export add<br/>can be imported"]
    A --> C["sub without export<br/>cannot be imported"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**`math.js`**

```javascript
export function add(number1,number2)
{
    return number1+number2
}

function sub(number1,number2)
{
    return number1-number2
}
```

**`application.js`**

```javascript
import { add } from "./math.js";

let result=add(12,12)

console.log("Sum is "+result);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Sum is 24
```

</details>

### ❌ Importing something that is not exported

**`application.js`**

```javascript
import { sub } from "./math.js";

console.log(sub(12,2));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
SyntaxError: The requested module './math.js' does not provide an export named 'sub'
```

</details>

---

## 📤📤 3. Export many functions

```mermaid
flowchart LR
    A["math.js"] --> B["add"] --> E["application.js"]
    A --> C["sub"] --> E
    A --> D["mul, div"] --> E
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class E c2
    class C c3
    class D c4
```

**`math.js`**

```javascript
export function add(number1,number2)
{
    return number1+number2
}

export function sub(number1,number2)
{
    return number1-number2
}

export function div(number1,number2)
{
    return number1/number2
}

export function mul(number1,number2)
{
    return number1*number2
}
```

**`application.js`**

```javascript
import { add , sub , mul, div} from "./math.js";

let addResult=add(12,12)
console.log("Sum is "+addResult);

let subResult=sub(12,2)
console.log("Sub is "+subResult);

let mulResult=mul(12,2)
console.log("Mul is "+mulResult);

let divResult=div(12,2)
console.log("Div is "+divResult);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Sum is 24
Sub is 10
Mul is 24
Div is 6
```

</details>

---

## 🧾 4. Export list at the end

Write normal functions, then export them **together**.

```mermaid
flowchart LR
    A["write add, sub, div, mul"] --> B["export list<br/>at the bottom"] --> C["import in application.js"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

**`math.js`**

```javascript
function add(number1,number2)
{
    return number1+number2
}

function sub(number1,number2)
{
    return number1-number2
}

function div(number1,number2)
{
    return number1/number2
}

function mul(number1,number2)
{
    return number1*number2
}

export {add,sub,div,mul}
```

`application.js` does **not** change.

| Style | Looks like | Good when |
|---|---|---|
| In front | `export function add` | you decide while writing |
| At the end | `export {add,sub,div,mul}` | you want to see all exports in one place |

---

## 🗃️ 5. Export variables, object and array

```mermaid
flowchart TD
    A["variable-export.js"] --> B["toolName<br/>string"] --> E["application.js"]
    A --> C["user<br/>object"] --> E
    A --> D["course<br/>array"] --> E
    F["math.js<br/>functions"] --> E
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class E c2
    class C c3
    class D c4
    class F c0
```

**`variable-export.js`**

```javascript
export let toolName="Playwright"

export let user={
    "name":"Sakshi",
    "role":"QA Expert",
    "exp":10
}

export let course=["Selenium","Playwright","API"]
```

**`application.js`**

```javascript
import { add , sub , mul, div} from "./math.js";
import {toolName,user,course} from "./variable-export.js"

let addResult=add(12,12)
console.log("Sum is "+addResult);

let subResult=sub(12,2)
console.log("Sub is "+subResult);

let mulResult=mul(12,2)
console.log("Mul is "+mulResult);

let divResult=div(12,2)
console.log("Div is "+divResult);

console.log(toolName);
console.log(user);
console.log(course);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Sum is 24
Sub is 10
Mul is 24
Div is 6
Playwright
{ name: 'Sakshi', role: 'QA Expert', exp: 10 }
[ 'Selenium', 'Playwright', 'API' ]
```

</details>

---

## 🕰️ 6. require and import

Earlier, Node projects used **`require`** (called **CommonJS**). Now we use **`import`** (called **ES Modules**). You will still see `require` in older projects, and Node still runs it.

```mermaid
flowchart LR
    A["Old: CommonJS<br/>module.exports + require"] -->|"modern projects"| B["New: ES Modules<br/>export + import"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

### 🕰️ Old way

```javascript
// math.js
function add(a, b) { return a + b }
module.exports = { add }

// application.js
const { add } = require("./math.js")
console.log("Sum is " + add(12, 12))
```

### ✨ New way

```javascript
// math.js
export function add(a, b) { return a + b }

// application.js
import { add } from "./math.js"
console.log("Sum is " + add(12, 12))
```

<details>
<summary><b>▶ Show output (both ways)</b></summary>

```text
Sum is 24
```

</details>

| | 🕰️ require | ✨ import |
|---|---|---|
| Share with | `module.exports` | `export` |
| Take with | `require()` | `import ... from` |
| Where to write | anywhere in the code | at the top of the file |
| File type in Node | `.cjs`, or `"type": "commonjs"` | `.mjs`, or `"type": "module"` |
| Playwright examples here | | ✅ used in the examples |

> [!TIP]
> `const { add } = require(...)` uses **object destructuring**. `import { add }` looks the same, but it is a **named import**.

---

## 📝 7. Quick recap

| Topic | Key point | ⚠️ Remember |
|---|---|---|
| 1️⃣ **Module** | A file that shares code. | Node needs `"type": "module"` for `import`. |
| 2️⃣ **export** | Gives a function, variable, object or array to other files. | What is not exported cannot be imported. |
| 3️⃣ **export list** | `export {add,sub}` at the end. | Same result as writing `export` in front. |
| 4️⃣ **import** | `import { add } from "./math.js"` | Use the same name, `./` and `.js`. |
| 5️⃣ **require** | The older CommonJS way. | In an ES module file, `require` is not available by default. |
