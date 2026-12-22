# ⚙️ JavaScript Operators and Conditions

> Reference: [W3Schools: JavaScript Operators](https://www.w3schools.com/js/js_operators.asp)

## 📚 Contents

1. [Types of operators](#1-types-of-operators)
2. [Practice: operators](#2-practice-operators)
3. [Conditional statements](#3-conditional-statements)

---

## 1. Types of operators

```mermaid
flowchart TD
    O["Operators"] --> A["Arithmetic"]
    O --> S["Assignment"]
    O --> C["Comparison"]
    O --> L["Logical"]
```

### Arithmetic

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Add | `10 + 10` | `20` |
| `-` | Subtract | `10 - 10` | `0` |
| `*` | Multiply | `10 * 10` | `100` |
| `/` | Divide | `10 / 10` | `1` |
| `%` | Remainder | `12 % 3` | `0` |
| `**` | Power | `10 ** 2` | `100` |
| `++` | Add 1 | `let a = 10; a++` | `a` is `11` |
| `--` | Subtract 1 | `let a = 10; a--` | `a` is `9` |

### Assignment

Starting with `let x = 10` each time:

| Operator | Same as | `x` becomes |
|---|---|---|
| `x = 5` | `x = 5` | `5` |
| `x += 5` | `x = x + 5` | `15` |
| `x -= 5` | `x = x - 5` | `5` |
| `x *= 5` | `x = x * 5` | `50` |
| `x /= 5` | `x = x / 5` | `2` |
| `x %= 3` | `x = x % 3` | `1` |
| `x **= 2` | `x = x ** 2` | `100` |

### Comparison

The result is always `true` or `false`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal value | `10 == "10"` | `true` |
| `===` | Equal value and type | `10 === "10"` | `false` |
| `!=` | Not equal value | `10 != "10"` | `false` |
| `!==` | Not equal value or type | `10 !== "10"` | `true` |
| `>` | Greater than | `10 > 11` | `false` |
| `<` | Less than | `10 < 11` | `true` |
| `>=` | Greater than or equal | `10 >= 11` | `false` |
| `<=` | Less than or equal | `11 <= 11` | `true` |

### Logical

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `&&` | Both must be true | `78 >= 75 && 74 >= 75` | `false` |
| `\|\|` | At least one is true | `78 >= 75 \|\| 74 >= 75` | `true` |
| `!` | Reverses the value | `!false` | `true` |

---

## 2. Practice: operators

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

### More examples

**Store a result in a variable**

```js
let price = 40;
let tax = 8;
let total = price + tax;
console.log(total);             // 48
console.log(price * tax);       // 320
```

**Brackets change the order**

```js
let qty = 3;
console.log(20 + 10 * qty);     // 50
console.log((20 + 10) * qty);   // 90
```

**Joining strings with `+`**

```js
let first = "Mukesh";
let last = "Otwani";
console.log(first + " " + last); // Mukesh Otwani

let text = "Learning ";
text += "JavaScript";
console.log(text);               // Learning JavaScript
```

**Strings and numbers together**

```js
console.log(10 + 10);        // 20
console.log("10" + 10);      // 1010
console.log("JS" + 10);      // JS10
console.log(10 + 10 + "JS"); // 20JS
console.log("JS" + 10 + 10); // JS1010
```

> 💡 `+` works left to right. Once a string is involved, the next values are joined as text.

**Comparing strings**

```js
console.log("apple" < "banana"); // true  (alphabetical order)
console.log("2" > "12");         // true  (compared as text, not as numbers)
```

---

## 3. Conditional Statements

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

### Short form: ternary operator

```js
let age=17
console.log(age>18 ? "Eligible" : "Not Eligible"); // Not Eligible
```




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


