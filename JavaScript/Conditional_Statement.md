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
