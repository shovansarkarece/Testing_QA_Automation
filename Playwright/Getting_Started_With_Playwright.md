<div align="center">

# 🎭 Getting Started with Playwright

**Introduction → Install → Project files → Run → Report → Debug**

🌐 Chromium &nbsp;•&nbsp; 🦊 Firefox &nbsp;•&nbsp; 🧭 WebKit &nbsp;•&nbsp; 🟨 JavaScript

</div>

---

## 📚 Contents

| # | Topic |
|---|---|
| 1 | [🎭 What is Playwright?](#1--what-is-playwright) |
| 2 | [🔗 Official links](#2--official-links) |
| 3 | [⚙️ Install](#3-️-install) |
| 4 | [🗂️ Project structure](#4-️-project-structure) |
| 5 | [❤️ playwright.config.js](#5-️-playwrightconfigjs) |
| 6 | [📦 package.json and .gitignore](#6--packagejson-and-gitignore) |
| 7 | [🤖 GitHub Actions (CI/CD)](#7--github-actions-cicd) |
| 8 | [🧪 The first test file](#8--the-first-test-file) |
| 9 | [▶️ Run the tests](#9-️-run-the-tests) |
| 10 | [👀 Headed mode](#10--headed-mode) |
| 11 | [🖥️ UI mode](#11-️-ui-mode) |
| 12 | [📊 HTML report, Passed, Failed, Flaky](#12--html-report-passed-failed-flaky) |
| 13 | [⏳ Actionability and auto wait](#13--actionability-and-auto-wait) |
| 14 | [📝 Quick recap](#14--quick-recap) |

---

## 1. 🎭 What is Playwright?

> 📘 **Playwright** is an end-to-end test framework for modern web apps.

**End-to-end** means the test does what a real user does: open the browser, visit the page, click, type and check the result.

📸 **From the class slide**

<p align="center"><img src="images/s1-intro-slide.jpg" alt="Introduction slide" width="650"></p>

```mermaid
flowchart LR
    P["🎭 Playwright"] --> T["Testing types"]
    P --> B["Browsers"]
    P --> L["Languages"]
    P --> F["Built-in features"]
    T --> T1["Web automation"]
    T --> T2["API automation"]
    B --> B1["Chromium"]
    B --> B2["Firefox"]
    B --> B3["WebKit"]
    L --> L1["JavaScript / TypeScript"]
    L --> L2["Java, Python, C#35;"]
    F --> F1["Auto waits"]
    F --> F2["Tracing"]
    F --> F3["CodeGen"]
    F --> F4["Inspector"]
    F --> F5["AI Agents"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class P c0
    class T c1
    class B c2
    class L c3
    class F c4
    class T1 c5
    class T2 c0
    class B1 c1
    class B2 c2
    class B3 c3
    class L1 c4
    class L2 c5
    class F1 c0
    class F2 c1
    class F3 c2
    class F4 c3
    class F5 c4
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

| Feature | Simple meaning | Try it |
|---|---|---|
| ⏳ Auto waits | Waits for the element to be ready before acting | happens automatically |
| 🎞️ Tracing | Records every step, so you can replay it | `--trace on` |
| 🪄 CodeGen | You click in the browser, it writes the code | `npx playwright codegen https://playwright.dev/` |
| 🔍 Inspector | Run a test step by step | `npx playwright test --debug` |
| 🤖 AI Agents | **Planner** writes a test plan, **Generator** writes tests, **Healer** tries to repair failing tests | `npx playwright init-agents --loop=vscode` |

Playwright is backed by **Microsoft**.

---

## 2. 🔗 Official links

| What | Link |
|---|---|
| 📖 Documentation | <https://playwright.dev/> |
| 🐙 GitHub repository | <https://github.com/microsoft/playwright> |
| 🏷️ Releases (what is new in each version) | <https://github.com/microsoft/playwright/releases> |

<p align="center"><img src="images/s2-links-slide.jpg" alt="Links and init commands slide" width="650"></p>

---

## 3. ⚙️ Install

### 🧰 Before you start

- Install **Node.js** (the docs list the latest 22.x, 24.x or 26.x).
- Open your folder in VS Code, then **Terminal → New Terminal**.

![New Terminal menu](images/01-new-terminal.png)

### 🚀 Create a new project

```bash
npm init playwright@latest
```

To start with one exact version, write the version number:

```bash
npm init playwright@1.40.0
```

The installer asks four questions:

| Question | Answer used | Meaning |
|---|---|---|
| TypeScript or JavaScript? | **JavaScript** | Language of the test files |
| Where to put your end-to-end tests? | **tests** | Folder for test files |
| Add a GitHub Actions workflow? | **true** | Run tests automatically on GitHub |
| Install Playwright browsers? | **true** | Download Chromium, Firefox and WebKit |

```mermaid
flowchart TD
    A["npm init playwright@latest"] --> B["Answer 4 questions"]
    B --> C["Create package.json"]
    C --> D["Install @playwright/test and @types/node"]
    D --> E["Write config, workflow and example test"]
    E --> F["Download browsers"]
    F --> G["✅ Project is ready"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c5
    class G c0
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

<details>
<summary>▶ Show terminal output</summary>

```text
PS C:\Testing_QA_Automation\Playwright> npm init playwright@latest
Getting started with writing end-to-end tests with Playwright:
Initializing project in '.'
√ Do you want to use TypeScript or JavaScript? · JavaScript
√ Where to put your end-to-end tests? · tests
√ Add a GitHub Actions workflow? (Y/n) · true
√ Install Playwright browsers (can be done manually via 'npx playwright install')? (Y/n) · true
Initializing NPM project (npm init -y)…
Installing Playwright Test (npm install --save-dev @playwright/test)…
Installing Types (npm install --save-dev @types/node)…
Writing playwright.config.js.
Writing .github\workflows\playwright.yml.
Writing tests\example.spec.js.
Writing package.json.
Downloading browsers (npx playwright install)…
✔ Success! Created a Playwright Test project at C:\Testing_QA_Automation\Playwright

Visit https://playwright.dev/docs/intro for more information. ✨
```

</details>

📸 **What the terminal shows after the install**

<p align="center"><img src="images/c6-init-terminal.png" alt="Terminal after npm init playwright"></p>

### ⬆️ Update an existing project

```bash
npm install -D @playwright/test@latest
npx playwright install --with-deps
npx playwright --version
```

| Part | Meaning |
|---|---|
| `npm` | Node Package Manager |
| `install` | Add or update a package |
| `-D` | Same as `--save-dev`: saved under `devDependencies` |
| `@playwright/test` | The Playwright test runner (gives `test` and `expect`) |
| `@latest` | The newest version |

> [!IMPORTANT]
> `npm install` updates only the **package**. Browsers are downloaded with `npx playwright install`.

```mermaid
flowchart LR
    I["npm init playwright@latest"] --> I1["Sets up a project: config, example test, browsers"]
    U["npm install -D @playwright/test@latest"] --> U1["Adds or updates only the package"]
    U1 --> U2["npx playwright install"]
    U2 --> U3["Downloads matching browsers"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class I c0
    class I1 c1
    class U c2
    class U1 c3
    class U2 c4
    class U3 c5
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

---

## 4. 🗂️ Project structure

```text
Playwright/
├── .github/workflows/playwright.yml   ← CI/CD pipeline
├── node_modules/                      ← installed libraries
├── tests/
│   └── example.spec.js                ← sample test
├── .gitignore                         ← files Git must ignore
├── package-lock.json                  ← exact installed versions
├── package.json                       ← project info and dependencies
└── playwright.config.js               ← settings (the heart)
```

📸 **In VS Code**

<p align="center"><img src="images/c7-folder-tree.png" alt="Project folders in VS Code" width="300"></p>

After the first run, two more folders appear: `playwright-report/` and `test-results/`.

```mermaid
flowchart LR
    R["📁 Playwright project"] --> C["playwright.config.js"]
    R --> T["tests folder"]
    R --> P["package.json"]
    R --> N["node_modules"]
    R --> G[".github/workflows"]
    R --> I[".gitignore"]
    C --> C1["How tests run"]
    T --> T1["What gets tested"]
    P --> P1["What the project needs"]
    N --> N1["Where the commands come from"]
    G --> G1["Run tests on GitHub"]
    I --> I1["What not to upload"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class R c0
    class C c1
    class T c2
    class P c3
    class N c4
    class G c5
    class I c0
    class C1 c1
    class T1 c2
    class P1 c3
    class N1 c4
    class G1 c5
    class I1 c0
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

---

## 5. ❤️ playwright.config.js

> 📘 This file is the **heart of Playwright**. The settings for your whole test run are written here.

<p align="center"><img src="images/c5-config-heart.png" alt="The config file is the heart of Playwright" width="320"></p>

**① testDir, retries, reporter**

<p align="center"><img src="images/c1-config-testdir-retries-reporter.png" alt="testDir, retries and reporter"></p>

**② The three browsers**

<p align="center"><img src="images/c2-config-browsers.png" alt="chromium, firefox and webkit projects"></p>

**③ The full picture**

![Config file explained](images/03-config-explained.png)

| Setting | Value | Meaning |
|---|---|---|
| `testDir` | `'./tests'` | Look for tests in this folder |
| `fullyParallel` | `true` | Tests can run at the same time |
| `forbidOnly` | `!!process.env.CI` | On CI, fail the run if `test.only` was left in the code |
| `retries` | `process.env.CI ? 2 : 0` | Retry 2 times on CI, 0 times on your computer |
| `workers` | `process.env.CI ? 1 : undefined` | 1 worker on CI, automatic on your computer |
| `reporter` | `'html'` | Create an HTML report |
| `trace` | `'on-first-retry'` | Record a trace when a failed test is retried |
| `projects` | chromium, firefox, webkit | Run every test in these three browsers |

```mermaid
flowchart TD
    C["playwright.config.js"] --> D["testDir: ./tests"]
    C --> R["reporter: html"]
    C --> Y{"Running on CI?"}
    Y -->|Yes| Y1["retries 2, workers 1"]
    Y -->|No| Y2["retries 0, workers automatic"]
    C --> P["projects"]
    P --> P1["chromium"]
    P --> P2["firefox"]
    P --> P3["webkit"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class C c0
    class D c1
    class R c2
    class Y c3
    class Y1 c4
    class Y2 c5
    class P c0
    class P1 c1
    class P2 c2
    class P3 c3
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

> [!NOTE]
> **WebKit** is the engine behind Safari. It is very close to Safari, but it is not the Safari app itself.

---

## 6. 📦 package.json and .gitignore

### 📦 package.json

<p align="center"><img src="images/c3-package-json.png" alt="package.json explained" width="600"></p>

```json
{
  "name": "playwright",
  "version": "1.0.0",
  "type": "commonjs",
  "devDependencies": {
    "@playwright/test": "^1.66.1",
    "@types/node": "^26.6.12"
  }
}
```

- `devDependencies` are libraries needed for development and testing. More appear here when you add them.
- `^1.66.1` means version 1.66.1 **or a newer 1.x**. The number in this file changes when you update:

```bash
npm install -D @playwright/test@latest
```

- `node_modules/` holds the installed libraries. The `playwright` commands you type come from here.

### 🙈 .gitignore

<p align="center"><img src="images/c4-gitignore.png" alt=".gitignore explained" width="280"></p>

```text
node_modules/
/test-results/
/playwright-report/
/blob-report/
/playwright/.cache/
/playwright/.auth/
```

Git ignores these, because they are downloaded, generated or private (`.auth` can hold login data).

---

## 7. 🤖 GitHub Actions (CI/CD)

The file `.github/workflows/playwright.yml` is a ready CI/CD pipeline. `.github` is a hidden folder.

![Workflow file](images/02-github-workflow.png)

```mermaid
flowchart TD
    A["Push or pull request to main / master"] --> B["Start an Ubuntu machine"]
    B --> C["Checkout the code"]
    C --> D["Set up Node.js"]
    D --> E["npm ci: install dependencies"]
    E --> F["npx playwright install --with-deps"]
    F --> G["npx playwright test"]
    G --> H["Upload the HTML report, kept 30 days"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    class F c5
    class G c0
    class H c1
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

---

## 8. 🧪 The first test file

`tests/example.spec.js` is the sample test that Playwright gives by default.

```js
// @ts-check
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

![Two test cases](images/04-two-test-cases.png)

| Code | Meaning |
|---|---|
| `import { test, expect }` | Take `test` and `expect` from Playwright |
| `test('name', ...)` | One test case |
| `async` / `await` | Wait for each step to finish |
| `{ page }` | A fresh browser tab, given by Playwright (a *fixture*) |
| `page.goto()` | Open a web address |
| `getByRole()` | Find an element the way a user sees it (link, heading, button) |
| `expect()` | Check the result |

```mermaid
flowchart TD
    F["example.spec.js"] --> A["Test case 1: has title"]
    F --> B["Test case 2: get started link"]
    A --> A1["goto playwright.dev"]
    A1 --> A2["expect title contains Playwright"]
    B --> B1["goto playwright.dev"]
    B1 --> B2["click Get started"]
    B2 --> B3["expect heading Installation"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class F c0
    class A c1
    class B c2
    class A1 c3
    class A2 c4
    class B1 c5
    class B2 c0
    class B3 c1
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

---

## 9. ▶️ Run the tests

```bash
npx playwright test
```

<details>
<summary>▶ Show output</summary>

```text
Running 6 tests using 6 workers
  6 passed (8.7s)

To open last HTML report run:

  npx playwright show-report
```

</details>

### 🧮 Why 6 tests when we wrote 2?

**2 test cases × 3 browsers = 6 test runs.**

```mermaid
flowchart LR
    A["has title"] --> C["chromium ✅"]
    A --> F["firefox ✅"]
    A --> W["webkit ✅"]
    B["get started link"] --> C2["chromium ✅"]
    B --> F2["firefox ✅"]
    B --> W2["webkit ✅"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class A c0
    class C c1
    class F c2
    class W c3
    class B c4
    class C2 c5
    class F2 c0
    class W2 c1
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

A **worker** is a separate process that runs tests. Several workers run tests at the same time.

### 🧾 Command list

| Command | What it does |
|---|---|
| `npx playwright test` | Run all tests (headless: no window) |
| `npx playwright test --ui` | Interactive UI mode |
| `npx playwright test --headed` | Show the browser windows |
| `npx playwright test --project=chromium` | Only Chromium |
| `npx playwright test example` | Files whose name contains `example` |
| `npx playwright test example.spec.js:8` | The test at line 8 |
| `npx playwright test -g "has title"` | Tests with this title |
| `npx playwright test --last-failed` | Only the tests that failed last time |
| `npx playwright test --debug` | Step by step with the Inspector |
| `npx playwright codegen` | Generate test code by clicking |
| `npx playwright show-report` | Open the HTML report |

---

## 10. 👀 Headed mode

By default Playwright runs **headless**: the browser works but you do not see it.
Use **headed** mode while you are **developing a script**, so you can watch what it does.

```bash
npx playwright test --headed
npx playwright test --project=chromium --headed
npx playwright test --project=firefox --headed
npx playwright test --project=webkit --headed
```

| Command | Windows you see | Test runs |
|---|---|---|
| `--headed` | Chromium, Firefox and WebKit, several at once | 6 |
| `--project=chromium --headed` | Chromium only | 2 |
| `--project=firefox --headed` | Firefox only | 2 |
| `--project=webkit --headed` | WebKit only | 2 |

### 🪟 Too many windows popping up?

With 6 workers, up to 6 windows can open together and they close very fast. Run **one at a time**:

```bash
npx playwright test --headed --workers=1
```

All 6 tests still run, one after another.

```mermaid
flowchart TD
    H["--headed"] --> M["6 workers: many windows together"]
    H --> O["--workers=1: one window at a time"]
    H --> P["--project=chromium: one browser only"]
    O --> E["Easy to watch"]
    P --> E
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class H c0
    class M c1
    class O c2
    class P c3
    class E c4
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

🐢 Still too fast? Add `slowMo` in the config (milliseconds of delay per action):

```js
use: {
  launchOptions: { slowMo: 500 },
},
```

---

## 11. 🖥️ UI mode

```bash
npx playwright test --ui
```

UI mode shows your tests on the left, the steps in the middle and a picture of the page on the right.

**The whole window**

![UI mode with three browsers](images/07-ui-mode.png)

> [!TIP]
> Tick **chromium**, **firefox** and **webkit** under *Projects* to see all 6 runs.

**Zoom in**

| 🔎 Browser filters and tests | ⚡ Actions list |
|:---:|:---:|
| <img src="images/c8-ui-filters-tests.png" width="250"> | <img src="images/c9-ui-actions.png" width="300"> |

**🖱️ Page preview at the moment of the click**

<p align="center"><img src="images/c11-ui-click.png" alt="Click on Get started" width="600"></p>

```mermaid
flowchart LR
    U["UI mode"] --> S["Left: tests and browser filters"]
    U --> A["Actions: every step with its time"]
    U --> V["Preview: Before, Action, After"]
    U --> L["Bottom: Locator, Source, Log, Errors, Network"]
    U --> T["Top: timeline"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class U c0
    class S c1
    class A c2
    class V c3
    class L c4
    class T c5
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

The red dot shows **where Playwright clicked**:

![Click step with log](images/08-ui-click-chromium.png)

<details>
<summary>▶ More UI mode screenshots (Firefox and WebKit)</summary>

**has title, Firefox** (After Hooks opened: the context is closed)

![Firefox title](images/09-ui-title-firefox.png)

**get started link, Firefox**

![Firefox click](images/10-ui-click-firefox.png)

**has title, WebKit**

![WebKit title](images/11-ui-title-webkit.png)

**get started link, WebKit**

![WebKit click](images/12-ui-click-webkit.png)

</details>

---

## 12. 📊 HTML report, Passed, Failed, Flaky

```bash
npx playwright show-report
```

```text
Serving HTML report at http://localhost:9323. Press Ctrl+C to quit.
```

![HTML report](images/05-html-report.png)

Click one test to see its steps:

![Report steps](images/06-report-steps.png)

```mermaid
flowchart LR
    A["Before Hooks: prepare browser context and page"] --> B["Navigate"]
    B --> C["Click"]
    C --> D["Expect"]
    D --> E["After Hooks: close page and context"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class A c0
    class B c1
    class C c2
    class D c3
    class E c4
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

> In the screenshot these are labelled **Open the browser** and **Close the browser**, a simple way to remember them.

### 🚦 Passed, Failed and Flaky

Sometimes the same test passes and sometimes it fails. Such a test is called **not consistent**.
Playwright marks it **Flaky** when it **fails first and then passes on a retry in the same run**.

| Result in one run | Category |
|---|---|
| Passes the first time | ✅ Passed |
| Fails first, passes on retry | ⚠️ Flaky |
| Fails on every try | ❌ Failed |

```mermaid
flowchart TD
    S["Run the test"] --> Q{"Passed first time?"}
    Q -->|Yes| P["✅ Passed"]
    Q -->|No| R{"Passed on a retry?"}
    R -->|Yes| F["⚠️ Flaky"]
    R -->|No| X["❌ Failed"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class S c0
    class Q c1
    class P c2
    class R c3
    class F c4
    class X c5
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

> [!WARNING]
> On your computer `retries` is **0**, so a failing test is shown as **Failed**, never Flaky. To try it:
> ```bash
> npx playwright test --retries=2
> ```

---

## 13. ⏳ Actionability and auto wait

Before Playwright clicks, it checks that the element is **ready**. This is called **actionability**.

| Check (for `click`) | Simple meaning |
|---|---|
| 👁️ Visible | It has a size and is not hidden |
| 🧘 Stable | It is not moving |
| 🎯 Receives events | Nothing else is covering it |
| 🔓 Enabled | It is not disabled |
| 🧩 Not inert | It is not inside a blocked (`inert`) part of the page |

`fill` also needs **Editable** (not read-only).

```mermaid
sequenceDiagram
    autonumber
    participant T as 🧪 Test
    participant P as 🎭 Playwright
    participant W as 🌐 Web page
    T->>P: click "Get started"
    rect rgb(237, 233, 254)
    P->>W: find the link
    W-->>P: found
    end
    rect rgb(254, 243, 199)
    P->>W: visible, enabled, stable?
    W-->>P: yes
    end
    rect rgb(209, 250, 229)
    P->>W: scroll and click
    W-->>P: navigation finished
    P-->>T: next step
    end
```

### 📜 The log from UI mode, line by line

<p align="center"><img src="images/c10-ui-log.png" alt="Log tab in UI mode"></p>

| Log line | Meaning |
|---|---|
| `waiting for getByRole('link', { name: 'Get started' })` | Looking for the element |
| `locator resolved to <a href="/docs/intro" ...>Get started</a>` | Found it |
| `attempting click action` | Getting ready to click |
| `waiting for element to be visible, enabled and stable` | Running the checks |
| `element is visible, enabled and stable` | Checks passed |
| `scrolling into view if needed` → `done scrolling` | Bring it on screen |
| `performing click action` → `click action done` | Click |
| `waiting for scheduled navigations to finish` | A new page may be opening |
| `navigations have finished` | The page moved, next step can start |

```mermaid
flowchart TD
    A["Find the element"] --> B{"Ready?"}
    B -->|Not yet| W["Wait and check again"]
    W --> B
    B -->|Yes| C["Scroll into view"]
    C --> D["Click"]
    D --> E["Wait for navigation"]
    W -->|Time is over| X["❌ TimeoutError"]
    classDef c0 fill:#8b5cf6,color:#fff,stroke:#4c1d95,stroke-width:3px
    classDef c1 fill:#0ea5e9,color:#fff,stroke:#075985,stroke-width:3px
    classDef c2 fill:#10b981,color:#fff,stroke:#065f46,stroke-width:3px
    classDef c3 fill:#f97316,color:#fff,stroke:#9a3412,stroke-width:3px
    classDef c4 fill:#ec4899,color:#fff,stroke:#9d174d,stroke-width:3px
    classDef c5 fill:#eab308,color:#1f2937,stroke:#854d0e,stroke-width:3px
    class A c0
    class B c1
    class W c2
    class C c3
    class D c4
    class E c5
    class X c0
    linkStyle default stroke:#8b5cf6,stroke-width:2.5px
```

> [!NOTE]
> `expect(...)` also waits and retries. The log shows a **5000 ms** limit: `Expect "toHaveTitle" with timeout 5000ms`.

---

## 14. 📝 Quick recap

| Topic | Remember |
|---|---|
| 🎭 Playwright | End-to-end testing for web and API, by Microsoft |
| 🚀 New project | `npm init playwright@latest` |
| ⬆️ Update | `npm install -D @playwright/test@latest`, then `npx playwright install` |
| ❤️ Config | `playwright.config.js` holds the settings |
| 🧪 Test files | Inside `tests/`, named like `*.spec.js` |
| ▶️ Run | `npx playwright test` (headless) |
| 👀 Watch | `--headed`, add `--workers=1` for one window at a time |
| 🖥️ Explore | `--ui` |
| 📊 Report | `npx playwright show-report` |

- ⚠️ **Remember:** 2 tests × 3 browsers = 6 test runs.
- ⚠️ **Remember:** Flaky needs a retry. With 0 retries there is no Flaky.
- ⚠️ **Remember:** Use `await` before actions and `expect` checks.
- ⚠️ **Remember:** Do not upload `node_modules`, reports or `.auth` to Git.

<div align="center">

🎭 **Happy testing!**

</div>
