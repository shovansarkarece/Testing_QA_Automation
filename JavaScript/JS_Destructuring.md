<div align="center">

# 🧩 JavaScript Destructuring ✨

### `[ array ]` &nbsp;•&nbsp; `{ object }` &nbsp;•&nbsp; `( { parameter } )`

*Simple notes with pictures, runnable examples and a quick recap*

</div>

---

## 📚 Contents

| # | Topic | In short |
|:-:|---|---|
| 1 | 💡 [What is destructuring](#-1-what-is-destructuring) | Unpack values |
| 2 | 🔢 [Array destructuring](#-2-array-destructuring) | By position |
| 3 | 🔄 [Swap two variables](#-3-swap-two-variables) | No third variable |
| 4 | 🧱 [Object destructuring](#-4-object-destructuring) | By property name |
| 5 | 🏷️ [Rename a variable](#-5-rename-a-variable) | property : newName |
| 6 | 🛟 [Default values](#-6-default-values) | If it is missing |
| 7 | 🪆 [Nested objects](#-7-nested-objects) | Object inside object |
| 8 | ⚙️ [Function parameter destructuring](#-8-function-parameter-destructuring) | Unpack the argument |
| 9 | 📄 [The full code](#-9-the-full-code) | Destructuring.js |
| 10 | 🎭 [Destructuring in Playwright](#-10-destructuring-in-playwright) | The test structure |
| 11 | 📝 [Quick recap](#-11-quick-recap) | Interview revision |

### 🗺️ The big picture

```mermaid
flowchart TD
    A["Destructuring"] --> B["Array<br/>by position"]
    A --> C["Object<br/>by property name"]
    A --> D["Function parameter<br/>unpack the argument"]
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

## 💡 1. What is destructuring

**Destructuring** means: take values out of an array or an object and put them into variables, in **one line**.

```mermaid
flowchart LR
    A["one box<br/>name, age, location"] -->|"destructuring"| B["name"]
    A --> C["age"]
    A --> D["location"]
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

| Old way | Destructuring |
|---|---|
| `const name = User.name;`<br/>`const age = User.age;` | `const { name, age } = User;` |

---

## 🔢 2. Array destructuring

Use **square brackets** `[ ]`. The **position** decides which value goes where. You can choose any variable name.

```mermaid
flowchart LR
    A["index 0: Red"] --> D["first"]
    B["index 1: Pink"] --> E["second"]
    C["index 2: Green"] -.->|"not taken"| F["ignored"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class D c1
    class B c2
    class E c3
    class C c4
    class F c0
```

```javascript
const colors = ['Red','Pink','Green'];

const [ first, second ] = colors;
console.log(first, second)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Red Pink
```

</details>

### ⏭️ Skip values with commas

```javascript
const colors = ['Red','Pink','Green'];

const [ , , third ] = colors;
console.log(third)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Green
```

</details>

> [!TIP]
> Each comma skips one position.

### 📦 Collect the rest with `...`

```mermaid
flowchart LR
    A["10, 20, 30, 40, 50"] --> B["x = 10"]
    A --> C["y = 20"]
    A --> D["...z = 30, 40, 50"]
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
let numbers = [10,20,30,40,50]
let [x, y, ...z] = numbers;
console.log(x, y)
console.log(z)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
10 20
[ 30, 40, 50 ]
```

</details>

> [!IMPORTANT]
> `...z` must be the **last** one.

---

## 🔄 3. Swap two variables

```mermaid
flowchart LR
    A["m = 10, n = 5"] -->|"swap"| B["m = 5, n = 10"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

```javascript
let m=10, n=5;
[m,n] = [n,m];
console.log(m);
console.log(n);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
5
10
```

</details>

> [!WARNING]
> Put a `;` on the line **before** a line that starts with `[`. Without it, JavaScript joins the two lines.

---

## 🧱 4. Object destructuring

Use **curly brackets** `{ }`. The variable name must be the **same as the property name**. The order does not matter.

```mermaid
flowchart LR
    A["User.name = Ajay"] --> B["name"]
    C["User.age = 30"] --> D["age"]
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
const User = {
    name: "Ajay",
    age: 30,
    location: "Delhi"
};

const { name, age } = User;
console.log(name, age)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Ajay 30
```

</details>

### ❓ A name that does not exist gives `undefined`

```javascript
const User = { name: "Ajay" };

const { email } = User;
console.log(email)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
undefined
```

</details>

---

## 🏷️ 5. Rename a variable

`location: city` means: take `location`, and call the variable `city`.

```mermaid
flowchart LR
    A["property<br/>location"] -->|"location: city"| B["variable<br/>city"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
```

```javascript
const User = { name: "Ajay", age: 30, location: "Delhi" };

const { name, age, location: city } = User;
console.log(name, age, city)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Ajay 30 Delhi
```

</details>

> [!IMPORTANT]
> After renaming, only `city` exists. There is no variable called `location`.

---

## 🛟 6. Default values

```mermaid
flowchart TD
    A{"does User have email?"}
    A -->|"yes"| B["use the real value"]
    A -->|"no"| C["use: Not Provided"]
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
const User = { name: "Ajay", age: 30, location: "Delhi" };

const { email = 'Not Provided' } = User;
console.log(email)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Not Provided
```

</details>

> [!NOTE]
> The default is used only when the value is `undefined`. If the value is `null`, you get `null`.

---

## 🪆 7. Nested objects

```mermaid
flowchart TD
    A["student2"] --> B["fullName"]
    A --> C["gpa"]
    A --> D["languages"]
    D --> E["native: Bangla"]
    D --> F["beginner: Finnish"]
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

```javascript
const student2 = {
    id : 101,
    fullName : 'Anisul Islam',
    gpa : 3.92,
    languages : {
        native : 'Bangla',
        beginner : 'Finnish'
    }
}

let {fullName, languages} = student2
console.log(fullName)
console.log(languages.native)

// go one level deeper in the same line
const { languages: { beginner } } = student2
console.log(beginner)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Anisul Islam
Bangla
Finnish
```

</details>

---

## ⚙️ 8. Function parameter destructuring

The function receives **one object** and unpacks it inside the `( )`.

```mermaid
flowchart LR
    A["studentInfo<br/>dob, roll, firstName"] -->|"passed to"| B["studentDetails"] --> C["firstName, roll, dob<br/>ready to use"]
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
const studentDetails = ({firstName, roll, dob}) => {
    console.log(`${firstName} ${roll} ${dob}`)
}

const studentInfo = {
    dob : '12/03/90',
    roll : 101,
    firstName : 'Anisul'
}

studentDetails(studentInfo)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Anisul 101 12/03/90
```

</details>

| Without destructuring | With destructuring |
|---|---|
| `(info) => info.firstName` | `({ firstName }) => firstName` |

---

## 📄 9. The full code

**`Destructuring.js`**

```javascript
// destructuing assignment

//array destructuring
let numbers = [10,20,30,40,50]
let [num1, num2, num3, num4, num5] = numbers;
console.log(numbers[0])
console.log(num1)
console.log(num2)

let [x, y, ...z] = numbers;
console.log(z)

//swapping variables
let m=10, n=5;
[m,n] = [n,m];
console.log(m);
console.log(n);

//object destructuring
// const student1 = {
//     id : 101,
//     fullName : 'Anisul Islam',
//     gpa : 3.92
// }

// //we can also set default values of an object that does not exist
// let {id, fullName, gpa, country = 'Bangladesh'} = student1

// console.log(fullName)
// console.log(country)


//nested object destructuring
const student2 = {
    id : 101,
    fullName : 'Anisul Islam',
    gpa : 3.92,
    languages : {
        native : 'Bangla',
        beginner : 'Finnish'
    }
}
let {fullName, gpa, languages} = student2
console.log(fullName)
console.log(languages.native)


// destructuring function arguments
// const studentDetails = (studentInfo) => {
//     console.log(`${studentInfo.firstName} ${studentInfo.roll} ${studentInfo.dob}`)
// }

const studentDetails = ({firstName, roll, dob}) => {
    console.log(`${firstName} ${roll} ${dob}`)
}

const studentInfo = {
    dob : '12/03/90',
    roll : 101,
    firstName : 'Anisul'
}

studentDetails(studentInfo)
```

<details>
<summary><b>▶ Show output</b></summary>

```text
10
10
20
[ 30, 40, 50 ]
5
10
Anisul Islam
Bangla
Anisul 101 12/03/90
```

</details>

---

## 🎭 10. Destructuring in Playwright

```javascript
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle(/Playwright/);
});

test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Click the get started link.
  await page.getByRole('link', { name: 'Get started' }).click();

  // Expects page to have a heading with the name of Installation.
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

Run it in a Playwright project with `npx playwright test`.

### 🏗️ How the file is built

```mermaid
flowchart TD
    A["test file"] --> B["import test, expect"]
    A --> C["test: has title"]
    A --> D["test: get started link"]
    C --> E["go to page"] --> F["check the title"]
    D --> G["go to page"] --> H["click Get started"] --> I["check Installation heading"]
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
    class I c3
```

### 🔬 One test, part by part

```mermaid
flowchart LR
    A["test"] --> B["'has title'<br/>test name"]
    A --> C["async function<br/>what to do"]
    C --> D["( { page } )<br/>parameter destructuring"]
    C --> E["await steps"]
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

### 🎁 Where does `page` come from?

```mermaid
flowchart LR
    A["Playwright prepares an object<br/>page, context, browser, request"] -->|"gives it to your function"| B["( { page } )"] --> C["you take only page"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

`async ({ page })` is the same idea as `({firstName, roll, dob})`. The longer form would be:

```javascript
test('has title', async (fixtures) => {
  const page = fixtures.page;
});
```

> [!WARNING]
> Keep the `{ }` in `({ page })`. Playwright needs this form to know which objects to prepare.

| Code | What it is |
|---|---|
| `({ page })` | ✅ object destructuring |
| `import { test, expect }` | ❌ not destructuring, it is a **named import** (same look) |
| `{ name: 'Get started' }` | ❌ a normal object that you **pass in** |

---

## 📝 11. Quick recap

| Topic | Key point | ⚠️ Remember |
|---|---|---|
| 1️⃣ **Destructuring** | Unpacks values into variables in one line. | It does not change the original array or object. |
| 2️⃣ **Array** | Uses `[ ]`, works by position. Commas skip, `...` collects the rest. | The rest item must be last. |
| 3️⃣ **Swap** | `[m, n] = [n, m]` | Add `;` before a line that starts with `[`. |
| 4️⃣ **Object** | Uses `{ }`, works by property name. | A missing property gives `undefined`. |
| 5️⃣ **Rename** | `{ location: city }` | The new name is on the right. |
| 6️⃣ **Default** | `{ email = 'Not Provided' }` | Used for `undefined`, not for `null`. |
| 7️⃣ **Nested** | `{ languages: { beginner } }` | `languages` itself is not created by this line. |
| 8️⃣ **Parameter** | `({ page }) => { }` | Very common in Playwright tests. |
