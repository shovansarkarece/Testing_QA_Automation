# 📦 JavaScript Arrays

## 📚 Contents

1. [At a glance](#1-at-a-glance)
2. [What is an array](#2-what-is-an-array)
3. [Create, access, update](#3-create-access-update)
4. [length](#4-length)
5. [Methods](#5-methods)
6. [Loops](#6-loops)
7. [Nested arrays and objects](#7-nested-arrays-and-objects)
8. [Quick revision](#8-quick-revision)

---

## 1. At a glance

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    T["<b>Arrays in JavaScript</b><br/>many values in one variable, index starts at 0"]
    T --> A
    T --> M
    A ~~~ L
    M ~~~ N

    subgraph A["1. Create and access"]
        A1["let names = ['Adinath', 'Akansha', 'Aman']<br/>names[0] // 'Adinath'<br/>names[2] = 'Mukesh' // update<br/>names.length // 3"]
    end
    subgraph M["2. Methods"]
        M1["names.push('Archana') // add at end<br/>names.pop() // remove from end<br/>names.unshift('Chinmay') // add at start<br/>names.shift() // remove from start"]
    end
    subgraph L["3. Loops"]
        L1["for (let i = 0; i &lt; names.length; i++) {<br/>console.log(names[i])<br/>}"]
        L2["for (let cname of names) {<br/>console.log(cname)<br/>}"]
        L1 ~~~ L2
    end
    subgraph N["4. Nested arrays and objects"]
        N1["let arr = [12, 35, 89, [78, 88, 98]]<br/>arr[3][1] // 88"]
        N2["let list = [12, 23, { name: 'karthik' }]<br/>list[2].name // 'karthik'"]
        N1 ~~~ N2
    end

    classDef title fill:#1e3a8a,stroke:#1e3a8a,color:#ffffff,font-size:22px
    classDef code fill:#0f172a,stroke:#38bdf8,color:#e2e8f0,font-family:monospace
    class T title
    class A1,M1,L1,L2,N1,N2 code
    style A fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a
    style M fill:#ecfdf5,stroke:#10b981,color:#065f46
    style L fill:#fff7ed,stroke:#f97316,color:#9a3412
    style N fill:#faf5ff,stroke:#a855f7,color:#6b21a8
```

---

## 2. What is an array

An **array** is a collection of multiple values stored in a single variable.

- Each value has an **index**, starting from **0**
- In JavaScript, an array is an **object**
- Arrays are **mutable**, which means they can be changed
- Arrays can store any **data type**
- Arrays can contain other **arrays** or **objects**

---

## 3. Create, access, update

```js
// array is object in JS
let names=["Adinath","Akansha","Aman",12,13.25,false] 

console.log(names); // print all values

console.log(names[0]); // access using index

console.log(typeof(names)); // type of array

names[2]="Mukesh" //update the values

console.log(names);
```

```mermaid
flowchart LR
    I0["index 0<br/>'Adinath'"] --- I1["index 1<br/>'Akansha'"] --- I2["index 2<br/>'Aman' → 'Mukesh'"] --- I3["index 3<br/>12"] --- I4["index 4<br/>13.25"] --- I5["index 5<br/>false"]
```

Output:

```text
[ 'Adinath', 'Akansha', 'Aman', 12, 13.25, false ]
Adinath
object
[ 'Adinath', 'Akansha', 'Mukesh', 12, 13.25, false ]
```

> 💡 `typeof` returns `"object"` for an array. Use `Array.isArray(names)` to check that it is an array.

---

## 4. length

`length` tells you how many elements the array has.

```js
//let names=["Adinath","Akansha","Aman","Chinmay","Navneet","Neha","Karthik","Ramesh","Mukesh"]

let names=["Sanmith","Umesh"]

console.log(names.length);
```

Output: `2`

> 💡 To get the last element: `names[names.length - 1]`

---

## 5. Methods

| Method | Action | Where |
|---|---|---|
| `push()` | Adds an element | At the end |
| `pop()` | Removes an element | From the end |
| `unshift()` | Adds an element | At the start |
| `shift()` | Removes an element | From the start |

```mermaid
flowchart LR
    U["unshift()<br/>Add at start"] --> S["Start of array"]
    S --> SH["shift()<br/>Remove from start"]
    P["push()<br/>Add at end"] --> E["End of array"]
    E --> PO["pop()<br/>Remove from end"]
```

```js
let names=["Adinath","Akansha","Aman"] 

console.log(names);

names.push("Archana"); // add at the end

names.push("Bhavya");

names.push("Bipassa");

console.log(names);

names.pop("Bipassa");   // remove at the end

console.log(names);

names.unshift("Chinmay") // add at the start of array

console.log(names);

names.shift()            // remove from the start

console.log(names);
```

> ⚠️ `pop()` takes no argument. Even if you write `names.pop("Bipassa")`, it always removes the **last** element.

### Example from the whiteboard drawing

```js
let queue = ["Neha", "Sneha"];

queue.push("Priya");     // Neha, Sneha, Priya
queue.push("Rani");      // Neha, Sneha, Priya, Rani
queue.unshift("Akarsh"); // Akarsh, Neha, Sneha, Priya, Rani
queue.pop();             // Rani removed
queue.shift();           // Akarsh removed

console.log(queue);        // [ 'Neha', 'Sneha', 'Priya' ]
console.log(queue.length); // 3
```

```mermaid
flowchart LR
    A["Neha, Sneha"] -->|"push Priya, Rani"| B["Neha, Sneha, Priya, Rani"]
    B -->|"unshift Akarsh"| C["Akarsh, Neha, Sneha, Priya, Rani"]
    C -->|"pop"| D["Akarsh, Neha, Sneha, Priya"]
    D -->|"shift"| E["✅ Neha, Sneha, Priya<br/>length = 3"]
```

---

## 6. Loops

### for loop

```js
let names=["Adinath","Akansha","Aman","Chinmay","Navneet","Neha","Karthik","Ramesh","Mukesh"]

console.log(names.length);

for(let i=0;i<names.length;i++)
{
    console.log(names[i]);
    
}
```

It prints `9` first, then the 9 names one by one.

```mermaid
flowchart TD
    A["i = 0"] --> B{"i < names.length ?"}
    B -->|Yes| C["print names[i]"] --> D["i++"] --> B
    B -->|No| E["Loop ends"]
```

### for...of loop

An array is an **iterable object**, so you don't need a length or a counter.

```js
for (let value of iterable) {
    console.log(value);
}
```

```js
let names=["Adinath","Akansha","Aman","Chinmay","Navneet","Neha","Karthik","Ramesh","Mukesh"]

//Array is iterable object 

// no need to define length and counter (increment or decrement)
for (let cname of names) 
{
   
        if(cname==="Chinmay")
        {
            console.log("User found");
            break
        }

}
```

Output: `User found`

```mermaid
flowchart TD
    A{"More names left?"} -->|Yes| B["cname = next name"]
    B --> C{"cname === 'Chinmay' ?"}
    C -->|No| A
    C -->|Yes| D["User found"] --> E["break"]
    A -->|No| F["Loop ends"]
    E --> F
```

---

## 7. Nested arrays and objects

### Array inside an array

```js
let arr=[12,35,89,[78,88,98]]


console.log(arr[3][1]);

//https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array
```

Output: `88`

```mermaid
flowchart TD
    R["arr"] --> a0["[0] 12"]
    R --> a1["[1] 35"]
    R --> a2["[2] 89"]
    R --> a3["[3] array"]
    a3 --> b0["[3][0] 78"]
    a3 --> b1["[3][1] 88 ✅"]
    a3 --> b2["[3][2] 98"]
```

### Object inside an array

```js
let user={
            "name":"karthik",
            "age":28,
            "marks":98
         }


let arr=[12,23,user] // array can have another objects

console.log(arr[2].name);
```

Output: `karthik`

```mermaid
flowchart TD
    R["arr"] --> a0["[0] 12"]
    R --> a1["[1] 23"]
    R --> a2["[2] user object"]
    a2 --> n["name: 'karthik' ✅"]
    a2 --> g["age: 28"]
    a2 --> m["marks: 98"]
```

📖 Read more: [MDN: Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array)

---

## 8. Quick revision

- Index starts at **0**
- `push` / `pop` work at the **end**, `unshift` / `shift` at the **start**
- Use `for...of` when you need each value, `for` when you need the index
- `arr[3][1]` reads a nested array, `arr[2].name` reads an object inside an array
