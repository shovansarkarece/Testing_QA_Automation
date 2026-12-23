# 🔤 Strings in JavaScript

> 💡 marks an extra tip that was not in the original material.

## 📚 Contents

1. [Introduction](#1-introduction)
2. [Index and characters](#2-index-and-characters)
3. [Joining strings and template literals](#3-joining-strings-and-template-literals)
4. [Methods](#4-methods)
5. [Changing case and immutability](#5-changing-case-and-immutability)
6. [Searching](#6-searching)
7. [split()](#7-split)
8. [slice() and substring()](#8-slice-and-substring)
9. [replace() and trim()](#9-replace-and-trim)
10. [More string methods (W3Schools)](#10-more-string-methods-w3schools)
11. [Quick revision](#11-quick-revision)

---

## 1. Introduction

- Strings are **immutable**
  - You cannot change a character in a string directly
  - Any modification creates a **new string**
- Indexing starts from **0**
  - A string works like an **array of characters**

```js
let word = "JAVA";
word[0] = "L";      // no effect (TypeError in strict mode)
console.log(word);  // JAVA
```

> 💡 A string looks like an array of characters, but it is not a real array. `push()` does not work on it.

---

## 2. Index and characters

A string has **positive** indexes from the start and **negative** positions from the end.

```mermaid
flowchart LR
    J["<b>J</b><br/>0 | -4"] --- A1["<b>A</b><br/>1 | -3"] --- V["<b>V</b><br/>2 | -2"] --- A2["<b>A</b><br/>3 | -1"]
```

> 💡 Negative positions work in methods such as `slice()` and `at()`. `word[-1]` gives `undefined`.

```js
let fname="JavaScript"

console.log(fname);

console.log(fname[10]); // index gives char

let num1=10+2+(56+12)+"JS"

console.log(num1);
```

Output:

```text
JavaScript
undefined
80JS
```

- `"JavaScript"` has indexes **0 to 9**, so `fname[10]` is `undefined`.
- `+` runs left to right: numbers are added first, then joined with `"JS"`.

```mermaid
flowchart LR
    A["10 + 2"] -->|12| B["12 + (56 + 12)"] -->|80| C["80 + 'JS'"] --> D["'80JS'"]
```

---

## 3. Joining strings and template literals

A **template literal** is a modern way to create strings using **backticks** instead of quotes. Use `${ }` to insert a value.

```js
let fname="JS"
console.log(`My name is ${fname}`);  // My name is JS
```

### `+` compared with a template literal

```js
let fname="JavaScript"

let lname="Playwright"

let price=250

console.log("Please find the course details "+fname+" "+lname+" is "+price +" USD");

console.log(`Please find the course details ${fname} ${lname} is ${price} USD`);
```

Both lines print the same text:

```text
Please find the course details JavaScript Playwright is 250 USD
```

```mermaid
flowchart LR
    V["fname, lname, price"] --> P["+ joining<br/>many quotes and spaces"]
    V --> T["Template literal<br/>easier to read"]
    P --> R["Same result"]
    T --> R
```

---

## 4. Methods

| Method | What it does | Example with `"JavaScript"` | Result |
|---|---|---|---|
| `toLowerCase()` | All lower case | `s.toLowerCase()` | `"javascript"` |
| `toUpperCase()` | All upper case | `s.toUpperCase()` | `"JAVASCRIPT"` |
| `startsWith()` | Checks the start | `s.startsWith("Java")` | `true` |
| `endsWith()` | Checks the end | `s.endsWith("Script")` | `true` |
| `includes()` | Checks if text is inside | `s.includes("va")` | `true` |
| `slice()` | Takes a part | `s.slice(0, 4)` | `"Java"` |
| `substring()` | Takes a part | `s.substring(4)` | `"Script"` |
| `split()` | Cuts into an array | `s.split("a")` | `["J", "v", "Script"]` |
| `replace()` | Replaces the first match | `s.replace("Java", "Type")` | `"TypeScript"` |
| `trim()` | Removes outer spaces | `"  JS  ".trim()` | `"JS"` |

```mermaid
mindmap
  root((String methods))
    Case
      toLowerCase
      toUpperCase
    Search
      startsWith
      endsWith
      includes
    Cut
      slice
      substring
      split
    Change
      replace
      trim
```

---

## 5. Changing case and immutability

### The original stays the same

```js
let fname="JavaScript"

let newfname=fname.toLowerCase()

let newfname1=fname.toUpperCase()

console.log(fname);
```

Output:

```text
JavaScript
```

`newfname` and `newfname1` hold new strings. `fname` is not changed.

### Reassigning is not mutation

```js
let fname="JavaScript"

fname=fname.toUpperCase()

console.log(fname);

/*

    This is looking like mutation but actually it is not

    What JavaScript remains unchanged after method you got new String and 

    You have reassigned to existing variable


*/
```

Output:

```text
JAVASCRIPT
```

```mermaid
flowchart LR
    F(["fname"]) -. before .-> O["'JavaScript'<br/>never changes"]
    O -->|"toUpperCase()"| N["'JAVASCRIPT'<br/>new string"]
    F == after reassigning ==> N
```

---

## 6. Searching

These methods return `true` or `false`, and they are **case sensitive**.

```js
let fname="JavaScript"

console.log(fname.startsWith("Java")); // true
console.log(fname.startsWith("java")); // false
console.log(fname.endsWith("Script")); // true
console.log(fname.endsWith("script")); // false
console.log(fname.toLowerCase().endsWith("script"));
console.log(fname.includes("Va")); // contains
```

Output:

```text
true
false
true
false
true
false
```

- `includes("Va")` is `false`, because the string has a small `v`. `includes("va")` is `true`.
- To ignore case, convert first: `fname.toLowerCase().includes("va")`.

---

## 7. split()

`split()` cuts a string at a **separator** and returns an **array**.

```js
let msg="Order Number Is 2568"

let msg1="Your order id is order-bcsi4"

let arr=msg.split(" ")

console.log(arr[2]);

let arr1=msg1.split("-")

console.log(arr1[1]);
```

Output:

```text
Is
bcsi4
```

```mermaid
flowchart TD
    M["'Order Number Is 2568'"] -->|"split(' ')"| W0["[0] Order"]
    M --> W1["[1] Number"]
    M --> W2["[2] Is"]
    M --> W3["[3] 2568"]
```

> 💡 To get the order number `2568`, use `arr[3]`. `arr[2]` is `"Is"`.

---

## 8. slice() and substring()

- `slice()` allows **negative indexes**
- `substring()` does not: it treats a negative number as **0**
- `slice(start, end)` includes `start` and **excludes** `end`

### slice() with positive indexes

```js
// slicing allow negative Indexing too
// substring does not allow negative indexing it will treat as zero

let fname="JavaScript"

let str=fname.slice(2)

console.log(str);

let str1=fname.slice(2,15) // 2,3,4,5,6 (?)

console.log(str1);
```

Output:

```text
vaScript
vaScript
```

The end `15` is past the length, so `slice(2,15)` takes indexes **2 to 9**.

### slice() with negative indexes

```js
let fname="JAVA"

console.log(fname.slice(-4));

let msg1="Your order id is order-bcis4"

console.log(msg1.slice(-5,-2)); //-5 -4 -3

console.log(msg1.slice(-5)); //-5 -4 -3 -2 -1

//console.log(fname.substring(-2));
```

Output:

```text
JAVA
bci
bcis4
```

```mermaid
flowchart LR
    b["<b>b</b><br/>-5"] --- c["<b>c</b><br/>-4"] --- i["<b>i</b><br/>-3"] --- s["<b>s</b><br/>-2"] --- f["<b>4</b><br/>-1"]
    classDef take fill:#dcfce7,stroke:#16a34a,color:#14532d
    class b,c,i take
```

Green boxes are the result of `slice(-5,-2)`.

### substring() compared with slice()

```js
let lang = "JAVA";
console.log(lang.slice(-2));       // VA
console.log(lang.substring(-2));   // JAVA  (-2 becomes 0)
console.log(lang.substring(3, 1)); // AV    (swaps to 1, 3)
console.log(lang.slice(3, 1));     // ""    (empty)
```

---

## 9. replace() and trim()

```js
let course = "Java and Java";
console.log(course.replace("Java", "JS"));    // JS and Java
console.log(course.replaceAll("Java", "JS")); // JS and JS

let input = "   Playwright   ";
console.log(input.trim());          // Playwright
console.log(input.length);          // 16
console.log(input.trim().length);   // 10
```

---

## 10. More string methods (W3Schools)

> Reference: [W3Schools: JavaScript String Methods](https://www.w3schools.com/js/js_string_methods.asp). All string methods return a new value; the original string does not change.

```mermaid
flowchart LR
    S(("String<br/>methods")) --> A["<b>Read</b><br/>length, charAt, charCodeAt<br/>codePointAt, at, [ ]"]
    S --> B["<b>Join and cut</b><br/>concat, slice<br/>substring, substr, split"]
    S --> C["<b>Case and check</b><br/>toUpperCase, toLowerCase<br/>isWellFormed, toWellFormed"]
    S --> D["<b>Spaces and padding</b><br/>trim, trimStart, trimEnd<br/>padStart, padEnd"]
    S --> E["<b>Repeat and replace</b><br/>repeat, replace, replaceAll"]
    classDef c0 fill:#7c3aed,stroke:#5b21b6,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1d4ed8,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#c2410c,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#be185d,color:#ffffff,stroke-width:2px
    class S,A c0
    class B c1
    class C c2
    class D c3
    class E c4
```

### Read characters

`length` counts the characters (it is a property, so no brackets). `charAt()`, `at()` and `[ ]` read one character. `charCodeAt()` and `codePointAt()` give its number code. `at()` also accepts negative positions. When nothing is at the position, `charAt()` gives an empty string and `[ ]` gives `undefined`.

```js
let text = "HELLO WORLD";
console.log(text.length);
console.log(text.charAt(0));
console.log(text.charCodeAt(0));
console.log(text.codePointAt(0));
console.log(text.at(-1));
console.log(text[0]);
console.log(text.charAt(50));
console.log(text[50]);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
11
H
72
72
D
H

undefined
```

</details>

### concat()

`concat()` joins two or more strings. It does the same job as `+`.

```js
let a = "Hello";
let b = "World";
console.log(a.concat(" ", b));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Hello World
```

</details>

### slice(), substring() and substr()

All three take out part of a string. `slice()` and `substring()` stop just before the end position, while the second value of `substr()` is a length. If you leave it out, you get the rest of the string.

```js
let fruits = "Apple, Banana, Kiwi";
console.log(fruits.slice(7, 13));
console.log(fruits.slice(7));
console.log(fruits.slice(-12, -6));
console.log(fruits.substring(7, 13));
console.log(fruits.substr(7, 6));
console.log(fruits.substr(-4));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Banana
Banana, Kiwi
Banana
Banana
Banana
Kiwi
```

</details>

> ⚠️ `substr()` is deprecated. Use `slice()` or `substring()`.

```mermaid
flowchart TD
    T["'Apple, Banana, Kiwi'"] --> A["slice(start, end)<br/>negative values count from the end"]
    T --> B["substring(start, end)<br/>negative values become 0"]
    T --> C["substr(start, length)<br/>deprecated"]
    classDef c0 fill:#7c3aed,stroke:#5b21b6,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1d4ed8,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#c2410c,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#be185d,color:#ffffff,stroke-width:2px
    class T c0
    class A c2
    class B c1
    class C c3
```

### isWellFormed() and toWellFormed()

A "lone surrogate" is half of a two-part Unicode character. `isWellFormed()` checks for one, and `toWellFormed()` replaces it with `�`.

```js
let broken = "Hello \uD800";
console.log("Hello".isWellFormed());
console.log(broken.isWellFormed());
console.log(broken.toWellFormed());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
true
false
Hello �
```

</details>

### trim(), trimStart() and trimEnd()

These remove spaces: from both ends, only the start, or only the end. The brackets in the output make the spaces visible.

```js
let spaced = "  Hello  ";
console.log("[" + spaced.trim() + "]");
console.log("[" + spaced.trimStart() + "]");
console.log("[" + spaced.trimEnd() + "]");
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
[Hello]
[Hello  ]
[  Hello]
```

</details>

### padStart() and padEnd()

These add characters to the start or end until the string reaches the length you give. A number must be turned into a string first.

```js
let num = 5;
let t = num.toString();
console.log(t.padStart(4, "0"));
console.log(t.padStart(4, "x"));
console.log(t.padEnd(4, "0"));
console.log(t.padEnd(4, "x"));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
0005
xxx5
5000
5xxx
```

</details>

```mermaid
flowchart LR
    B(("'5'")) -->|"padStart(4, '0')"| A["'0005'"]
    B -->|"padEnd(4, '0')"| C["'5000'"]
    classDef c0 fill:#7c3aed,stroke:#5b21b6,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1d4ed8,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#c2410c,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#be185d,color:#ffffff,stroke-width:2px
    class B c0
    class A c1
    class C c3
```

### repeat()

`repeat()` returns the string copied as many times as you ask.

```js
console.log("JS ".repeat(3));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
JS JS JS 
```

</details>

### replace() and replaceAll()

`replace()` changes only the first match and is case sensitive. In a regular expression, `i` ignores case and `g` replaces every match. `replaceAll()` changes every match.

```js
let msg = "Cats love cats";
console.log(msg.replace("cats", "dogs"));
console.log(msg.replace(/cats/i, "Dogs"));
console.log(msg.replace(/cats/gi, "dogs"));
console.log(msg.replaceAll("Cats", "Dogs"));
console.log(msg.replaceAll(/cats/g, "dogs"));
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
Cats love dogs
Dogs love cats
dogs love dogs
Dogs love cats
Cats love dogs
```

</details>

> ⚠️ `replaceAll()` with a regular expression needs the `g` flag, or it throws a `TypeError`.

### split()

`split()` turns a string into an array. The separator decides where to cut: a space, a comma, or `""` for single characters. With no separator, the whole string is one element.

```js
let line = "The quick brown fox";
console.log(line.split(" "));
console.log("a,b,c".split(","));
console.log("Hi fox!".split(""));
console.log(line.split());
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
[ 'The', 'quick', 'brown', 'fox' ]
[ 'a', 'b', 'c' ]
[
  'H', 'i', ' ',
  'f', 'o', 'x',
  '!'
]
[ 'The quick brown fox' ]
```

</details>

```mermaid
flowchart TD
    S["'The quick brown fox'"] -->|"split(' ')"| A["The"]
    S --> B["quick"]
    S --> C["brown"]
    S --> D["fox"]
    classDef c0 fill:#7c3aed,stroke:#5b21b6,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1d4ed8,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#c2410c,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#be185d,color:#ffffff,stroke-width:2px
    class S c0
    class A c1
    class B c2
    class C c3
    class D c4
```

#### split() and emojis

`split("")` breaks emojis into pieces. The spread operator keeps a simple emoji whole, and `Intl.Segmenter` also keeps complex ones (such as a family emoji) whole.

```js
let smile = "😀";
console.log(smile.split("").length);
console.log([...smile].length);

let family = "👨‍👩‍👧";
console.log([...family].length);
let seg = new Intl.Segmenter();
console.log([...seg.segment(family)].length);
```

<details>
<summary>▶ <b>Show output</b></summary>

```text
2
1
5
1
```

</details>

---

## 11. Quick revision

- Strings are **immutable**; methods return a **new** value
- Index starts at **0**, the last index is `length - 1`
- Template literals use **backticks** and `${ }`
- Searching is **case sensitive**
- `split()` gives an **array**
- `slice()` accepts negative indexes, `substring()` does not
