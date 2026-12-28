<div align="center">

# ⏳ JavaScript Async Programming 🚀

### `callback` &nbsp;•&nbsp; `Promise` &nbsp;•&nbsp; `async` &nbsp;•&nbsp; `await`

*Simple notes with pictures, runnable examples and a quick recap*

</div>

---

## 📚 Contents

| # | Topic | In short |
|:-:|---|---|
| 1 | 🚦 [Synchronous and asynchronous](#-1-synchronous-and-asynchronous) | One by one, or wait in background |
| 2 | 🔁 [How JavaScript waits](#-2-how-javascript-waits) | Call stack, Web APIs, queue |
| 3 | ⏲️ [setTimeout and clearTimeout](#-3-settimeout-and-cleartimeout) | Run later, or cancel |
| 4 | 📞 [Callback and higher order function](#-4-callback-and-higher-order-function) | A function given to a function |
| 5 | 🤝 [What is a Promise](#-5-what-is-a-promise) | A value that comes later |
| 6 | 🧰 [Promise syntax](#-6-promise-syntax) | resolve, reject, then, catch, finally |
| 7 | 🍔 [Zomato food order](#-7-zomato-food-order) | then chain in real life |
| 8 | 🌐 [fetch](#-8-fetch) | Get data from a server |
| 9 | 🧺 [Promise.all](#-9-promiseall) | Wait for all of them |
| 10 | 🏁 [Promise.race](#-10-promiserace) | The first one wins |
| 11 | ✨ [async and await](#-11-async-and-await) | Cleaner than then |
| 12 | 👤 [fetchUserData](#-12-fetchuserdata) | try, catch, finally with await |
| 13 | 🪜 [Many tasks in order](#-13-many-tasks-in-order) | Chain and await side by side |
| 14 | 📝 [Quick recap](#-14-quick-recap) | Interview revision |

### 🗺️ The learning path

```mermaid
flowchart LR
    A["Sync and Async"] --> B["setTimeout"] --> C["Callback"] --> D["Promise"] --> E["async / await"]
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

## 🚦 1. Synchronous and asynchronous

JavaScript is **single threaded**: it does **one thing at a time**.

| 🐢 Synchronous | ⚡ Asynchronous |
|---|---|
| each line waits for the line before it | slow work waits in the background |
| Task 1, 2, 3, 4 | Task 1, 3, 4, then 2 |

```mermaid
flowchart TD
    A["Synchronous"] --> B["Task 1"] --> C["Task 2"] --> D["Task 3"] --> E["Task 4"]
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

**`Sync_vs_Async.js`**

```javascript
// sync vs async

// example of synchronous js
// js is single threaded, synchronous programming language.
// tasks will be added in call stack, when one task is done then it will moved to the next one (LIFO)
console.log("------------------------------------");
console.log("Example of Synchronous programming");
console.log(`Task 1`);
console.log(`Task 2`);
console.log(`Task 3`);
console.log(`Task 4`);
console.log("------------------------------------\n\n");
// setTimeout() is an asynchronous function
// tasks will be added in call stack, when one task is done then it will moved to the next one (LIFO)
// setTimeout() will move the task into web APIs where the task will be running in background
// other task will continue in call stack
// when the call stack is completely empty then task (callback functions) from web APIs will be moved to task queue (FIFO)
// when the entire call stack is empty then from task queue task will moved to call stack and the process is done

console.log("Example of Asynchronous programming");
// console.log(`Task 1`);
// setTimeout(() => {
//   console.log(`Task 2`);
// }, 2000);
// console.log(`Task 3`);
// console.log(`Task 4`);

const taskOne = () => {
  console.log(`Task 1`);
};

const taskTwo = () => {
  setTimeout(() => {
    console.log(`Task 2`);
    console.log("------------------------------------");
  }, 2000);
};

const taskThree = () => {
  console.log(`Task 3`);
};
const taskFour = () => {
  console.log(`Task 4`);
};

taskOne();
taskTwo();
taskThree();
taskFour();
```

<details>
<summary><b>▶ Show output</b></summary>

```text
------------------------------------
Example of Synchronous programming
Task 1
Task 2
Task 3
Task 4
------------------------------------


Example of Asynchronous programming
Task 1
Task 3
Task 4
Task 2
------------------------------------
```

</details>

`Task 2` comes **last** because `setTimeout` waits 2 seconds in the background.

---

## 🔁 2. How JavaScript waits

```mermaid
flowchart LR
    A["Call stack<br/>runs code now<br/>LIFO"] -->|"setTimeout"| B["Web APIs<br/>timer runs in background"]
    B -->|"time is over"| C["Task queue<br/>callbacks wait<br/>FIFO"]
    C -->|"only when the stack is empty"| A
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

The **event loop** is the helper that moves a waiting callback back to the call stack.

```mermaid
sequenceDiagram
    participant S as Call stack
    participant W as Web APIs
    participant Q as Task queue
    S->>S: Task 1
    S->>W: taskTwo starts a 2 second timer
    S->>S: Task 3
    S->>S: Task 4
    W->>Q: timer finished
    Q->>S: stack is empty, run Task 2
```

> [!NOTE]
> In Node there is no browser, but Node does the same job with its own timers.

> [!IMPORTANT]
> Promise results wait in a separate **microtask queue**. It is served **before** the task queue.

```javascript
console.log("1 start");
setTimeout(() => console.log("4 timeout"), 0);
Promise.resolve().then(() => console.log("3 promise"));
console.log("2 end");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
1 start
2 end
3 promise
4 timeout
```

</details>

---

## ⏲️ 3. setTimeout and clearTimeout

- `setTimeout(function, time)` runs the function **after** the time (1000 = 1 second).
- `clearTimeout(id)` **cancels** it before it runs.

```mermaid
flowchart TD
    A["setTimeout returns an id"] --> B{"clearTimeout id<br/>called in time?"}
    B -->|"yes"| C["function never runs"]
    B -->|"no"| D["function runs after the delay"]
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

**`settimeout.js`**

```javascript
//////Exmple-1
function delayedFunction() {
  console.log("This function was delayed by 2000 milliseconds (2 seconds).");
}
const myWork = setTimeout(delayedFunction, 2000);
clearTimeout(myWork);
//////Exmple-2
const timeoutId = setTimeout(() => {
    console.log("This will not run.");
}, 5000);
clearTimeout(timeoutId);
/////In this example, the clearTimeout(timeoutId) prevents the scheduled function from executing.
```

<details>
<summary><b>▶ Show output</b></summary>

Nothing is printed. Both timers are cancelled.

</details>

Without `clearTimeout`, the function runs:

```javascript
function delayedFunction() {
  console.log("This function was delayed by 2000 milliseconds (2 seconds).");
}
setTimeout(delayedFunction, 2000);
console.log("This line prints first");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
This line prints first
This function was delayed by 2000 milliseconds (2 seconds).
```

</details>

---

## 📞 4. Callback and higher order function

| Name | Meaning |
|---|---|
| **Callback** | a function that you pass to another function, to be called by it |
| **Higher order function** | a function that takes a function (or returns one) |

```mermaid
flowchart LR
    A["square<br/>callback"] -->|"passed into"| B["higherOrderFunction<br/>5, callback"] -->|"calls"| C["callback 5"] --> D["The square is 25"]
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
const printSquare = (x) => {
  console.log(`The square is ${x * x}`);
};

const square = printSquare;
square(10);

const higherOrderFunction = (y, callback) => {
  callback(y);
};

higherOrderFunction(5, square);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
The square is 100
The square is 25
```

</details>

### 🖱️ Callbacks you see every day

```javascript
// runs when the button is clicked
document.getElementById('button').addEventListener('click', () => { });

// runs when the window is loaded
window.addEventListener('load', () => { });

// runs after 2 seconds
setTimeout(() => { }, 2000);
```

These are for the browser (`document`, `window`), except `setTimeout`.

### ⛓️ Callbacks one after another

A callback can make the next task **wait** until the slow one is done.

```mermaid
flowchart LR
    A["Task 1"] --> B["Task 2<br/>waits 2 seconds"] --> C["Task 3"] --> D["Task 4"]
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

**`Callback_Higher_Order_Function.js`**

```javascript
// callback function and higher order function
// using callback we can make our code non blocking

/*
const printSquare = (x) => {
  console.log(`The square is ${x * x}`);
};

const square = printSquare;
square(10);

const higherOrderFunction = (y, callback) => {
  callback(y);
};

higherOrderFunction(5, square);
*/

// event handlers are good example of callback functions , they will allow delay
// document.getElementById('button').addEventListener('click', () => {
//     //item clicked
//   })

// window.addEventListener('load', () => {
//     //window loaded
//     //do what you want
//   })

// setTimeout(() => {
//     // runs after 2 seconds
//   }, 2000)

const taskOne = (callback) => {
  console.log(`Task 1`);
  callback();
};

const taskTwo = (callback) => {
  setTimeout(() => {
    console.log(`Task 2`);
    callback();
  }, 2000);
};

const taskThree = (callback) => {
  console.log(`Task 3`);
  callback();
};
const taskFour = () => {
  console.log(`Task 4`);
};

// taskOne(function t1() {
//   taskTwo(function t2() {
//     taskThree(function t3() {
//       taskFour();
//     });
//   });
// });
taskOne(() => {
  taskTwo(() => {
    taskThree(() => {
      taskFour();
    });
  });
});
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Task 1
Task 2
Task 3
Task 4
```

</details>

### 🌀 The problem: callback hell

```mermaid
flowchart TD
    A["taskOne"] --> B["inside it: taskTwo"] --> C["inside it: taskThree"] --> D["inside it: taskFour"]
    D --> E["code moves to the right<br/>hard to read and fix"]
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

**Promises** were made to solve this.

---

## 🤝 5. What is a Promise

- A **Promise** is an object for the **eventual completion or failure** of an asynchronous operation.
- Think of it as a **placeholder** for a value that is not available yet, but will be in the future.

### 🚥 The three states

```mermaid
flowchart LR
    A["⏳ Pending<br/>not finished yet"] -->|"resolve"| B["✅ Fulfilled<br/>success"]
    A -->|"reject"| C["❌ Rejected<br/>failed with an error"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

| State | Meaning | Runs |
|---|---|---|
| ⏳ **Pending** | initial state, not fulfilled and not rejected | nothing yet |
| ✅ **Fulfilled** | the operation completed successfully | `.then()` |
| ❌ **Rejected** | the operation failed with an error | `.catch()` |

> [!IMPORTANT]
> A promise changes state **only once**. A second `resolve` or `reject` is ignored.

---

## 🧰 6. Promise syntax

```mermaid
flowchart TD
    A["new Promise"] --> B{"success?"}
    B -->|"yes"| C["resolve value"] --> E["then gets the value"]
    B -->|"no"| D["reject reason"] --> F["catch gets the reason"]
    E --> G["finally"]
    F --> G
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
    class E c3
    class D c4
    class F c0
    class G c1
```

```javascript
const myPromise = new Promise((resolve, reject) => {
  if (true) {
    resolve('Success');
  } else {
    reject('Failed');
  }
});

myPromise.then((result) => {
  console.log(result);
}).catch((error) => {
  console.log(error);
}).finally(() => {
  console.log('Done');
});
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Success
Done
```

</details>

| Part | Job |
|---|---|
| `resolve(value)` | says: success |
| `reject(reason)` | says: failed |
| `.then()` | runs on success |
| `.catch()` | runs on failure |
| `.finally()` | runs **always** |

---

## 🍔 7. Zomato food order

```mermaid
flowchart TD
    A["orderFood"] --> B["Placing Order..."] --> C["wait 2 seconds"] --> D{"restaurant open?"}
    D -->|"yes"| E["Order Received"] --> F["Preparing Food"] --> G["Out of Delivery"] --> I["finally: Thank you"]
    D -->|"no"| H["catch: Restaurant is closed"] --> I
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
    class I c2
    class H c3
```

### ✅ Restaurant is open

```javascript
function orderFood(isRestaurantOpen){
    return new Promise((resolve,reject)=>{
     console.log("Placing Order...")
     setTimeout(()=>{
       if(isRestaurantOpen){
        resolve('Order Received')
       }else{
        reject('Restaurant is closed')
       }
     },2000)
    })
}

orderFood(true).then((res)=>{
  console.log(res)
  return 'Preparing Food.!!'
}).then((res)=>{
  console.log(res);
  return 'Out of Deleivery'
}).then((res)=>{
  console.log(res)
}).catch((error)=>{
  console.log('Error',error)
}).finally(()=>{
    console.log('Thank you for using Zomoto')
})
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Placing Order...
Order Received
Preparing Food.!!
Out of Deleivery
Thank you for using Zomoto
```

</details>

### ❌ Restaurant is closed

```javascript
function orderFood(isRestaurantOpen){
    return new Promise((resolve,reject)=>{
     console.log("Placing Order...")
     setTimeout(()=>{
       if(isRestaurantOpen){
        resolve('Order Received')
       }else{
        reject('Restaurant is closed')
       }
     },2000)
    })
}

orderFood(false).then((res)=>{
  console.log(res)
  return 'Preparing Food.!!'
}).then((res)=>{
  console.log(res);
  return 'Out of Deleivery'
}).then((res)=>{
  console.log(res)
}).catch((error)=>{
  console.log('Error',error)
}).finally(()=>{
    console.log('Thank you for using Zomoto')
})
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Placing Order...
Error Restaurant is closed
Thank you for using Zomoto
```

</details>

All the `.then()` steps are **skipped**, and it jumps to `.catch()`.

### 🔗 How the chain passes values

```mermaid
flowchart LR
    A["then 1<br/>returns Preparing Food"] -->|"becomes res"| B["then 2<br/>returns Out of Delivery"] -->|"becomes res"| C["then 3<br/>prints it"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class B c1
    class C c2
```

> [!TIP]
> Always `return` inside `.then()` if the next step needs the value.

---

## 🌐 8. fetch

`fetch(url)` returns a **Promise**. The first result is the **response**. `response.json()` reads the data, and it also returns a Promise.

```mermaid
flowchart LR
    A["fetch url"] -->|"Promise"| B["response<br/>status, headers"] -->|"response.json"| C["data<br/>JavaScript object"] --> D["use it"]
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
fetch('https://jsonplaceholder.typicode.com/todos/1').then((response)=>{
    return response.json();
}).then((data)=>{
  console.log(data)
}).catch((error)=>{
  console.log(error)
})
```

<details>
<summary><b>▶ Show output (from the lecture)</b></summary>

```text
{ userId: 1, id: 1, title: 'delectus aut autem', completed: false }
```

</details>

> [!WARNING]
> `fetch` does **not** go to `catch` for a `404` or `500` answer. Check `response.ok` yourself. This matters in testing.

```javascript
if (!response.ok) {
  throw new Error("Request failed: " + response.status);
}
```

### 🖥️ Show the data on a web page

```mermaid
flowchart LR
    A["loadData"] --> B["fetch posts"] --> C["response.json"] --> D["build li items"] --> E["put them inside .container ol"]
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

**`Promise2.js`**

```javascript
const loadData = () => {
  fetch("https://jsonplaceholder.typicode.com/posts")
    .then((response) => response.json())
    .then((data) => {
      let lists = "";
      data.map((data, index) => {
        lists += `<li>${data.title}</li>`;
      });
      document.querySelector(".container ol").innerHTML = lists;
    });
};

loadData();
```

This needs a **browser**, because it uses `document`. Put it in this page:

```html
<div class="container">
  <ol></ol>
</div>
<script src="Promise2.js"></script>
```

The page shows a numbered list of post titles.

> [!TIP]
> `map` is meant for making a new array. When you only loop, `forEach` is the clearer choice.

---

## 🧺 9. Promise.all

`Promise.all()` takes an **array of promises**. It resolves when **all** succeed, and rejects if **any one** fails.

```mermaid
flowchart TD
    A["fetchUser1"] --> D["Promise.all"]
    B["fetchUser2"] --> D
    C["fetchUser3"] --> D
    D --> E{"all successful?"}
    E -->|"yes"| F["then: array of 3 users"]
    E -->|"one fails"| G["catch: that error"]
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
    class F c0
    class G c1
```

```javascript
const fetchUser1 =  fetch('https://jsonplaceholder.typicode.com/users/1').then(res => res.json());
const fetchUser2 =  fetch('https://jsonplaceholder.typicode.com/users/2').then(res => res.json());
const fetchUser3 =  fetch('https://jsonplaceholder.typicode.com/users/3').then(res => res.json());

Promise.all([fetchUser1,fetchUser2,fetchUser3]).then((users)=>{
  console.log('All users Loaded.!!')
  users.forEach(user => console.log(user.name,user.email))
}).catch((err)=>{
  console.log('Eror Fetching User Info',err)
})
```

<details>
<summary><b>▶ Show output (from the lecture)</b></summary>

```text
All users Loaded.!!
Leanne Graham Sincere@april.biz
Ervin Howell Shanna@melissa.tv
Clementine Bauch Nathan@yesenia.net
```

</details>

### 🔍 Promise.js: look closely

**`Promise.js`**

```javascript
// Promise, Promise.all() , Promise.race()
console.log("starting the program");

// const taskOne = (personName) => {
//   return new Promise((resolve, reject) => {
//     setTimeout(() => {
//       resolve(
//         {
//           personName: personName,
//         },
//         1000
//       );
//     });
//   });
// };
const taskOne = (personName) => {
  return new Promise((resolve, reject) => {
    resolve(
      {
        personName: personName,
      },
      1000
    );
  });
};

const taskTwo = (person) => {
  return new Promise((resolve, reject) => {
    console.log(`details of ${person.personName}`);

    resolve(
      {
        age: 29,
        phone: 040675,
      },
      2000
    );
  });
};
// const taskTwo = (person) => {
//   return new Promise((resolve, reject) => {
//     console.log(`details of ${person.personName}`);
//     setTimeout(() => {
//       resolve(
//         {
//           age: 29,
//           phone: 040675,
//         },
//         2000
//       );
//     });
//   });
// };

// taskOne("Anisul Islam")
//   .then(taskTwo)
//   .then((response) => {
//     console.log(response);
//   });

// const taskThree = () => {
//   const task3Text = "completed task3";
//   return Promise.resolve(task3Text);
// };
// const taskFour = () => {
//   const task4Text = "completed task4";
//   return Promise.resolve(task4Text);
// };

Promise.all([taskOne, taskTwo]).then((res) => console.log(res));
Promise.all([taskOne, taskTwo]).then(([res1, res2]) =>
  console.log("Results : ", res1, res2)
);

// Promise.race([taskOne, taskTwo, taskThree]).then((result) =>
//   console.log(result)
// );
console.log("ending the program");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
starting the program
ending the program
[ [Function: taskOne], [Function: taskTwo] ]
Results :  [Function: taskOne] [Function: taskTwo]
```

</details>

It prints **functions**, not data. `taskOne` was passed without `( )`, so no promise was created.

```mermaid
flowchart TD
    A["Promise.all of taskOne, taskTwo"] --> B["these are functions"] --> C["prints Function"]
    D["Promise.all of taskOne call, taskTwo call"] --> E["these are promises"] --> F["prints the data"]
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

### ✅ Fixed version

```javascript
const taskOne = (personName) =>
  new Promise((resolve) => setTimeout(() => resolve({ personName }), 1000));

const taskTwo = () =>
  new Promise((resolve) => setTimeout(() => resolve({ age: 29, phone: "040675" }), 2000));

Promise.all([taskOne("Anisul Islam"), taskTwo()]).then(([res1, res2]) =>
  console.log("Results : ", res1, res2)
);
```

<details>
<summary><b>▶ Show output</b></summary>

```text
Results :  { personName: 'Anisul Islam' } { age: 29, phone: '040675' }
```

</details>

> [!CAUTION]
> Write a phone number as a **string**. A number that starts with `0`, like `040675`, is read as an **octal** number and becomes `16829`.

> [!NOTE]
> In `resolve(value, 1000)` the `1000` is **ignored**. A delay needs `setTimeout`.

---

## 🏁 10. Promise.race

`Promise.race()` finishes as soon as the **first** promise finishes, success **or** failure.

```mermaid
flowchart LR
    A["slow: 2000 ms"] --> C["Promise.race"]
    B["fast: 500 ms"] --> C
    C --> D["result of fast"]
    classDef c0 fill:#7c3aed,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c1 fill:#2563eb,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c2 fill:#059669,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c3 fill:#ea580c,stroke:#1e293b,color:#ffffff,stroke-width:2px
    classDef c4 fill:#db2777,stroke:#1e293b,color:#ffffff,stroke-width:2px
    class A c0
    class C c1
    class B c2
    class D c3
```

```javascript
const slow = new Promise((resolve) => setTimeout(() => resolve("slow"), 2000));
const fast = new Promise((resolve) => setTimeout(() => resolve("fast"), 500));

Promise.race([slow, fast]).then((result) => console.log(result));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
fast
```

</details>

`Promise.resolve(value)` makes an already fulfilled promise:

```javascript
const taskThree = () => Promise.resolve("completed task3");
const taskFour = () => Promise.resolve("completed task4");

Promise.all([taskThree(), taskFour()]).then((res) => console.log(res));
```

<details>
<summary><b>▶ Show output</b></summary>

```text
[ 'completed task3', 'completed task4' ]
```

</details>

| Method | Waits for | Fails when |
|---|---|---|
| `Promise.all` | all of them | any one fails |
| `Promise.race` | the first one | the first one fails |

---

## ✨ 11. async and await

`async` and `await` handle asynchronous work in a **cleaner and more readable** way.

- `async` makes a function **return a Promise**.
- `await` **pauses that function** until the Promise is resolved or rejected.

```mermaid
flowchart TD
    A["async function starts"] --> B["await task"] --> C["function pauses<br/>other code keeps running"] --> D{"result?"}
    D -->|"resolved"| E["next line gets the value"]
    D -->|"rejected"| F["jump to catch"]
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
const someAsyncTask = () => new Promise((resolve) => setTimeout(() => resolve("Task finished"), 1000));

async function myFunction(){
  try{
      const result = await someAsyncTask();
      console.log(result)
  }catch(error){
      console.log(error)
  }
}

myFunction();
console.log("I do not wait");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
I do not wait
Task finished
```

</details>

---

## 👤 12. fetchUserData

```mermaid
flowchart TD
    A["Fetching User Data"] --> B["await fetch"] --> C["await response.json"] --> D["User Loaded"]
    B -.->|"error"| E["catch: Failed to Fetch"]
    C -.->|"error"| E
    D --> F["finally: Request Completed"]
    E --> F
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
async function fetchUserData(){
    console.log("Fetching User Data!!")
    try{
        const response = await fetch('https://jsonplaceholder.typicode.com/users/1');
        const user = await response.json();
        console.log('User Loaded',user.name)
    }catch(error){
        console.log('Failed to Fetched',error)
    }finally{
        console.log('Request Completed')
    }
}
fetchUserData();
```

<details>
<summary><b>▶ Show output (from the lecture)</b></summary>

```text
Fetching User Data!!
User Loaded Leanne Graham
Request Completed
```

</details>

---

## 🪜 13. Many tasks in order

**`Promise1.js`**

```javascript
// promise, promise chaining, async await
console.log("welcome");
const taskOne = () => {
  return new Promise((resolve, reject) => {
    resolve("task 1 is completed");
  });
};
const taskTwo = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("task 2 is completed");
    }, 2000);
  });
};
const taskThree = () => {
  return new Promise((resolve, reject) => {
    reject("task 3 is not completed");
  });
};
const taskFour = () => {
  return new Promise((resolve, reject) => {
    resolve("task 4 is completed");
  });
};

// taskOne()
//   .then((res) => console.log(res))
//   .then(taskTwo)
//   .then((res) => console.log(res))
//   .then(taskThree)
//   .then((res) => console.log(res))
//   .then(taskFour)
//   .then((res) => console.log(res))
//   .catch((err) => console.log(err));

const callAllTasks = async () => {
  try {
    const t1 = await taskOne();
    console.log(t1);
    const t2 = await taskTwo();
    console.log(t2);
    const t3 = await taskThree();
    console.log(t3);
    const t4 = await taskFour();
    console.log(t4);
  } catch (e) {
    console.log(e);
  }
};

callAllTasks();

console.log("bye");
```

<details>
<summary><b>▶ Show output</b></summary>

```text
welcome
bye
task 1 is completed
task 2 is completed
task 3 is not completed
```

</details>

```mermaid
flowchart TD
    A["welcome"] --> B["callAllTasks starts"] --> C["bye<br/>printed early"]
    C --> D["task 1 completed"] --> E["task 2 completed<br/>after 2 seconds"] --> F["task 3 rejected<br/>jump to catch"] --> G["task 4 never runs"]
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

`bye` comes early, because `await` pauses **only the async function**, not the whole program.

### 🔗 The same tasks with then

```javascript
taskOne()
  .then((res) => console.log(res))
  .then(taskTwo)
  .then((res) => console.log(res))
  .then(taskThree)
  .then((res) => console.log(res))
  .then(taskFour)
  .then((res) => console.log(res))
  .catch((err) => console.log(err));
```

| | 📞 Callback | 🔗 then | ✨ async / await |
|---|---|---|---|
| Looks like | functions inside functions | a chain | normal lines |
| Errors | handle in each callback | `.catch()` | `try...catch` |
| Reading | hard when deep | good | easiest |

> [!TIP]
> In Playwright, write `await` before actions and checks such as `page.goto`, `click` and `expect(...).toHaveTitle`.

---

## 📝 14. Quick recap

| Topic | Key point | ⚠️ Remember |
|---|---|---|
| 1️⃣ **Sync / Async** | Sync runs line by line. Async lets slow work wait in the background. | JavaScript is single threaded. |
| 2️⃣ **Event loop** | Moves waiting callbacks to the empty call stack. | Promise callbacks run before timer callbacks. |
| 3️⃣ **setTimeout** | Runs a function after a delay. `clearTimeout` cancels it. | `0` ms still waits for the current code to finish. |
| 4️⃣ **Callback** | A function passed to another function. | Deep nesting is callback hell. |
| 5️⃣ **Promise** | A placeholder for a future value: pending, fulfilled, rejected. | It settles only once. |
| 6️⃣ **then / catch / finally** | Success, failure, always. | Return inside `then` to pass a value on. |
| 7️⃣ **fetch** | Returns a Promise of the response. | A 404 does not reject. Check `response.ok`. |
| 8️⃣ **Promise.all** | Waits for all. | One failure rejects it. Pass promises, not functions. |
| 9️⃣ **Promise.race** | Takes the first that finishes. | The first can also be a failure. |
| 🔟 **async / await** | `async` returns a Promise, `await` pauses the function. | Do not forget `await`. |
