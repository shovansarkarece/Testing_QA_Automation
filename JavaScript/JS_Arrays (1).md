# 📦 JavaScript Arrays

## 📚 সূচিপত্র

1. [এক নজরে](#1-এক-নজরে)
2. [Array কী](#2-array-কী)
3. [Create, access, update](#3-create-access-update)
4. [length](#4-length)
5. [Methods](#5-methods)
6. [Loops](#6-loops)
7. [Nested array ও object](#7-nested-array-ও-object)
8. [দ্রুত Revision](#8-দ্রুত-revision)

---

## 1. এক নজরে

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

## 2. Array কী

**Array** হলো একটি variable-এ রাখা অনেকগুলো value-এর collection।

- প্রতিটি value-এর একটি **index** থাকে, শুরু হয় **0** থেকে
- JavaScript-এ array আসলে একটি **object**
- Array **mutable**, অর্থাৎ পরিবর্তন করা যায়
- যেকোনো **data type** রাখা যায়
- Array-এর ভেতরে **array** বা **object** রাখা যায়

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

> 💡 `typeof` array-এর জন্য `"object"` দেয়। Array কিনা নিশ্চিত হতে `Array.isArray(names)` ব্যবহার করুন।

---

## 4. length

`length` array-তে কয়টি element আছে তা বলে।

```js
//let names=["Adinath","Akansha","Aman","Chinmay","Navneet","Neha","Karthik","Ramesh","Mukesh"]

let names=["Sanmith","Umesh"]

console.log(names.length);
```

Output: `2`

> 💡 শেষ element পেতে: `names[names.length - 1]`

---

## 5. Methods

| Method | কাজ | কোথায় |
|---|---|---|
| `push()` | element যোগ করে | শেষে |
| `pop()` | element সরায় | শেষ থেকে |
| `unshift()` | element যোগ করে | শুরুতে |
| `shift()` | element সরায় | শুরু থেকে |

```mermaid
flowchart LR
    U["unshift()<br/>শুরুতে যোগ"] --> S["Array-এর শুরু"]
    S --> SH["shift()<br/>শুরু থেকে সরানো"]
    P["push()<br/>শেষে যোগ"] --> E["Array-এর শেষ"]
    E --> PO["pop()<br/>শেষ থেকে সরানো"]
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

> ⚠️ `pop()` কোনো argument নেয় না। `names.pop("Bipassa")` লিখলেও সবসময় **শেষ** element-টাই সরে।

### আপনার আঁকা ছবির উদাহরণ

```js
let queue = ["Neha", "Sneha"];

queue.push("Priya");     // Neha, Sneha, Priya
queue.push("Rani");      // Neha, Sneha, Priya, Rani
queue.unshift("Akarsh"); // Akarsh, Neha, Sneha, Priya, Rani
queue.pop();             // Rani বাদ
queue.shift();           // Akarsh বাদ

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

প্রথমে `9` print হয়, তারপর ৯টি নাম একটি একটি করে।

```mermaid
flowchart TD
    A["i = 0"] --> B{"i < names.length ?"}
    B -->|Yes| C["print names[i]"] --> D["i++"] --> B
    B -->|No| E["Loop শেষ"]
```

### for...of loop

Array একটি **iterable object**, তাই length বা counter লাগে না।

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
    A{"আরও নাম আছে?"} -->|Yes| B["cname = পরের নাম"]
    B --> C{"cname === 'Chinmay' ?"}
    C -->|No| A
    C -->|Yes| D["User found"] --> E["break"]
    A -->|No| F["Loop শেষ"]
    E --> F
```

---

## 7. Nested array ও object

### Array-এর ভেতরে array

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

### Array-এর ভেতরে object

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

📖 আরও পড়ুন: [MDN: Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array)

---

## 8. দ্রুত Revision

- Index **0** থেকে শুরু
- `push` / `pop` = **শেষে**, `unshift` / `shift` = **শুরুতে**
- সব value দরকার হলে `for...of`, index দরকার হলে `for`
- `arr[3][1]` = nested array, `arr[2].name` = array-এর ভেতরের object
