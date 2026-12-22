
## 1. Data Types

```mermaid
flowchart TD
    D["Data Types"] --> N["Number"]
    D --> S["String"]
    D --> B["Boolean"]
    D --> U["Undefined"]
    D --> Nu["Null"]
    D --> O["Object"]
    D --> A["Array"]
    D --> F["Function"]
```

| Type | Example | `typeof` result |
|---|---|---|
| Number | `78` | `"number"` |
| String | `"JS"` | `"string"` |
| Boolean | `false` | `"boolean"` |
| Undefined | `undefined` | `"undefined"` |
| Null | `null` | `"object"` |
| Object | `{ role: "QA" }` | `"object"` |
| Array | `[1, 2, 3]` | `"object"` |
| Function | `function () {}` | `"function"` |

> 💡 `typeof null` gives `"object"`. This is a well-known old quirk. Arrays and functions are special kinds of objects. Use `Array.isArray()` to check for an array.

---
