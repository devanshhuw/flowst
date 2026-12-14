<p align="center">
  <img src="assets/banner.svg" width="100%" alt="FLOWST: learn Python by writing it">
</p>

<p align="center">
  <a href="https://flowst-five.vercel.app"><img src="assets/start.svg" width="240" alt="Start Now"></a>
</p>

<p align="center">Learn Python from your first <code>print()</code> to packaging a project.<br>Python runs inside the page: nothing to install, no account needed.</p>

## 📊 At a glance

| 📚 Chapters | 🛠️ Projects | ✍️ Exercises | 🏁 Mini challenges | 🧠 Quiz questions |
|:-:|:-:|:-:|:-:|:-:|
| **60** | **27** | **181** | **60** | **300** |

## 🗺️ Learning path

```mermaid
flowchart TD
  GO([Start here]) --> S1
  subgraph S1 [Stage 1: Beginner]
    direction LR
    BOOT["BOOT<br/>chapters 1–10"] --> CORE["CORE<br/>chapters 11–22"]
  end
  subgraph S2 [Stage 2: Intermediate]
    direction LR
    BUILD["BUILD<br/>chapters 23–34"] --> OOP["OOP<br/>chapters 35–44"] --> PRO["PRO<br/>chapters 45–60"]
  end
  S1 --> S2 --> S3
  S1 -. projects unlock early .-> S3
  S3["Stage 3: Projects<br/>27 builds in 5 levels"] --> END([🎓 Certificates])
  classDef step fill:#15151e,stroke:#ffd23f,stroke-width:2px,color:#ececf3
  classDef gold fill:#ffd23f,stroke:#b8860b,stroke-width:2px,color:#1b1500
  class BOOT,CORE,BUILD,OOP,PRO,S3 step
  class GO,END gold
  style S1 fill:transparent,stroke:#8e8ea3,stroke-dasharray:4
  style S2 fill:transparent,stroke:#8e8ea3,stroke-dasharray:4
```

| Track | Chapters | What you learn | Certificate |
|---|:-:|---|---|
| **BOOT** | 1–10 | Print, variables, numbers, text, input, decisions, loops | Python Starter |
| **CORE** | 11–22 | Lists, tuples, sets, dictionaries, functions, scope, lambdas, tracebacks | Core Toolkit |
| **BUILD** | 23–34 | Errors, files, JSON and CSV, modules, comprehensions, generators, decorators | Real World Builder |
| **OOP** | 35–44 | Classes, inheritance, dunder methods, dataclasses, protocols | Object Oriented Python |
| **PRO** | 45–60 | Type hints, regex, testing, concurrency, databases, HTTP, packaging, capstone | Professional Python |

Finish all 60 chapters for the **Python, zero to advanced** certificate, or all 27 projects for **Project Builder**.

## 🔁 How a chapter works

```mermaid
flowchart TD
  subgraph L [Learn]
    direction LR
    A[📖 Key terms] --> B[💡 Example] --> C[⚠️ Common mistakes]
  end
  subgraph P [Practise]
    direction LR
    D[✍️ Exercises] --> E[❓ Quiz] --> F[🏁 Mini challenge]
  end
  L --> P --> G{"Exercises and<br/>challenge passed?"}
  G -- Yes --> H([✅ Chapter complete])
  G -- Not yet --> I[Use a hint and retry] --> P
  classDef step fill:#15151e,stroke:#ffd23f,stroke-width:2px,color:#ececf3
  classDef gold fill:#ffd23f,stroke:#b8860b,stroke-width:2px,color:#1b1500
  class A,B,C,D,E,F,G,I step
  class H gold
  style L fill:transparent,stroke:#8e8ea3,stroke-dasharray:4
  style P fill:transparent,stroke:#8e8ea3,stroke-dasharray:4
```

Solutions open after you pass, or after three tries.

## ▶️ What happens when you press Check

```mermaid
flowchart LR
  A[Your code] --> B["Python 3.12<br/>in the browser"] --> C{"Hidden tests<br/>pass?"}
  C -- Yes --> D([⭐ XP + progress saved])
  C -- No --> E[See the result and fix] --> A
  classDef step fill:#15151e,stroke:#ffd23f,stroke-width:2px,color:#ececf3
  classDef gold fill:#ffd23f,stroke:#b8860b,stroke-width:2px,color:#1b1500
  class A,B,C,E step
  class D gold
```

## 🚦 Two ways to learn

| | 🔓 Learn mode | 🔒 Study mode |
|---|:-:|:-:|
| Chapters | All open | One at a time |
| Projects | All open | Open with their chapter |
| Tests, hints and XP | ✅ | ✅ |
| Best for | Revising, or if you know some Python | Beginners |

## ✨ Features

| Feature | What you get |
|---|---|
| 🐍 Practice terminal | Scripts, REPL, `input()`, autocomplete and saved files |
| 💬 Error help | Tracebacks explained in plain English |
| 🔎 Search and glossary | Find any term or chapter quickly |
| 🐾 Pixel pets | 16 pets that share tips and earn hats as you level up |
| 🎨 Looks | Pixel or Modern skin, dark or light |
| 📄 Cheat notes | All 60 chapters in an [82-page PDF](FLOWST-cheatnotes.pdf) |

## 🛠️ Projects

| Level | Unlocks after chapter | Projects |
|:-:|:-:|---|
| **1** | 6 to 9 | Number guessing game, Command-line calculator, Tip splitter, Temperature converter, Rock, paper, scissors |
| **2** | 15 to 29 | To-do list (command line), Password generator, Hangman, Quiz app, Tic-tac-toe, Contact book (file storage) |
| **3** | 17 to 42 | Expense tracker (CSV), Text adventure, Bank account system (OOP), Inventory manager, Library manager (dataclasses) |
| **4** | 46 to 55 | Markdown to HTML converter, Log file analyzer (regex), Mini SQLite notes app, REST API client, File organizer (argparse), Unit-tested utility library |
| **5** | 40 to 56 | Async downloader simulation, LRU cache, Mini tokenizer and expression interpreter, Tiny web server (http.server), Publishable Python package (final capstone) |

A few exercises and projects that need networking or threads are self-checked.

## ⚡ XP and levels

| Action | XP |
|---|:-:|
| Pass an exercise | 20 |
| Correct quiz answer | 4 |
| Pass a mini challenge | 60 |
| Finish a project | 100 + 50 × level |

You level up every 250 XP, from **Hatchling** to **Pythonista**, and daily practice builds a streak.

<details>
<summary><b>⌨️ Keyboard shortcuts</b></summary>

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Run the code |
| <kbd>/</kbd> or <kbd>Ctrl</kbd> + <kbd>K</kbd> | Search |
| <kbd>Ctrl</kbd> + <kbd>`</kbd> | Show or hide the terminal |
| <kbd>Alt</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Previous or next chapter |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save a version of the open file |
| <kbd>,</kbd> | Settings |
| <kbd>?</kbd> | All shortcuts |

</details>

## ⚙️ Under the hood

```mermaid
flowchart LR
  subgraph page [index.html]
    UI[Interface] --> API[In-page API]
    DATA[(Course data)] --> API
  end
  API --> PY["Web Worker<br/>Pyodide, Python 3.12"]
  API --> LS[(localStorage)]
  style page fill:transparent,stroke:#8e8ea3,stroke-dasharray:4
```

One HTML file, no build step and no backend. To run it yourself:

```bash
git clone https://github.com/devanshhuw/flowst.git
cd flowst
python -m http.server 8000
```

Then open `http://localhost:8000` (internet needed, as Python downloads from jsDelivr).

---

<p align="center">
  <a href="https://flowst-five.vercel.app"><img src="assets/start.svg" width="240" alt="Start Now"></a>
</p>

<p align="center">Made by <a href="https://github.com/devanshhuw">devanshhuw</a></p>
