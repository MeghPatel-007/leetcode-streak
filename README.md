# leetcode-streak

> **Daily LeetCode, Striver, and GeeksforGeeks solutions organized by month and topic.**  
> *A chronological archive for learners tracking daily problem-solving consistency across C++, PostgreSQL, and JavaScript.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![C++](https://img.shields.io/badge/C%2B%2B-393%20files-blue.svg)](December-2026)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-37%20files-336791.svg)](August-2026)
[![JavaScript](https://img.shields.io/badge/JavaScript-5%20files-F7DF1E.svg)](July-2026)

---

## 30-Second Elevator Pitch

Daily algorithm practice across platforms quickly turns into an unsearchable pile of scratch files without consistent naming or history. Relying only on online judge submissions hides local revision notes, makes offline review harder, and loses day-by-day streak context.

**leetcode-streak** is a chronological, file-per-problem archive of 435 solved problems spanning March 2026 through December 2026. Daily LeetCode solutions are grouped into monthly directories using `day-<N>-<problem-id>` filenames, while standalone Striver and GeeksforGeeks practice problems live in [`striver & gfg/`](striver%20&%20gfg) alongside personal pattern notes in [`learn.txt`](learn.txt).

---

## Key Features

1. **Chronological streak tracking** — 396 files across 10 monthly folders (`March-2026/` through `December-2026/`), numbered sequentially from `day-1` to `day-277`.
2. **Multi-language coverage** — 393 C++ solutions (`.cpp`), 37 PostgreSQL queries (`.sql`), and 5 JavaScript solutions (`.js`).
3. **Topic-focused Striver & GFG archive** — 39 standalone C++ files in `striver & gfg/` covering binary search, linked lists, bit manipulation, recursion, and greedy algorithms, complete with `main()` test drivers.
4. **Pattern cheat-sheet** — [`learn.txt`](learn.txt) captures recurring problem-solving mental models (state, choices, constraints, base cases, and core algorithms).
5. **Clean working tree rules** — [`.gitignore`](.gitignore) excludes local scratch notes (`problem.txt`) and compiled binaries (`*.exe`).

---

## System Architecture

```mermaid
flowchart TD
    subgraph Monthly["Monthly Streak Folders (March-2026 .. December-2026)"]
        CPP["day-N-id.cpp (LeetCode C++ Solution class)"]
        SQL["day-N-id.sql (PostgreSQL queries)"]
        JS["day-N-id.js (JavaScript functions)"]
    end

    subgraph Topic["Topic Practice"]
        Striver["striver & gfg/ (39 standalone C++ files with main)"]
        Notes["learn.txt (algorithm notes)"]
    end

    subgraph Local["Local Toolchain"]
        GPP["g++ (MSYS2 GCC 15.2.0)"]
    end

    Striver -->|"g++ compile and run"| GPP
    CPP -->|"g++ -fsyntax-only or LeetCode judge"| GPP
```

- **Monthly folders** — store `day-<N>-<problem-id>` solutions for LeetCode daily streak tracking from `March-2026` to `December-2026`.
- **`striver & gfg/`** — stores standalone `.cpp` solutions with `int main()` entrypoints for local compilation and execution.
- **No runtime server or database** — every file is self-contained source code evaluated either locally via `g++` or on the target judge (LeetCode / PostgreSQL / Node.js).

---

## User Journey

```
1. Pick a folder      ──▶  2. Open a solution     ──▶  3. Check or run locally
   (Month-2026/ or            (day-N-id.cpp or            (g++ -std=c++17 or
    striver & gfg/)            topic_name.cpp)             target judge)
```

1. **Locate a problem** — browse a monthly folder by streak day and LeetCode problem ID, or open `striver & gfg/` by topic name.
2. **Inspect the solution** — read the `Solution` class (for LeetCode `.cpp`/`.js`), SQL query (`.sql`), or standalone `main()` implementation (`striver & gfg/`).
3. **Compile or syntax-check** — run standalone `striver & gfg/` files with `g++`, or syntax-check `Solution`-class files before submitting.

---

## Quick Start (Local Setup)

### Prerequisites

- **C++ compiler:** `g++` (tested with MSYS2 GCC `15.2.0`, supporting `-std=c++17` and `<bits/stdc++.h>`)
- **Git:** to clone and track streak commits

### 1. Clone the repository

```bash
git clone https://github.com/MeghPatel-007/leetcode-streak.git
cd leetcode-streak
```

### 2. Run a standalone C++ solution

```bash
g++ -std=c++17 "striver & gfg/aggressive_cows_detailed_solution.cpp" -o solution.exe
./solution.exe
```

### 3. Syntax-check a LeetCode `Solution`-class file

```bash
g++ -std=c++17 -fsyntax-only December-2026/day-277-2088.cpp
```

---

## Verification & Testing

There is no automated test suite or CI workflow configured in this repository. Individual files are checked with `g++` locally or verified against the target online judge:

```bash
# Syntax-check a Solution-class C++ file
g++ -std=c++17 -fsyntax-only December-2026/day-277-2088.cpp

# Compile and run a standalone Striver/GFG C++ file
g++ -std=c++17 "striver & gfg/aggressive_cows_detailed_solution.cpp" -o solution.exe
./solution.exe
```

---

## Technology Stack

| Layer | Technologies |
| ----- | ------------ |
| **Primary Language** | C++ (393 `.cpp` files, using `<bits/stdc++.h>`) |
| **Database Queries** | PostgreSQL SQL (37 `.sql` files) |
| **Scripting** | JavaScript (5 `.js` files) |
| **Compiler** | GCC `g++` 15.2.0 (MSYS2) |
| **Version Control** | Git / GitHub |

---

## Repository Structure

```text
leetcode-streak/
├── March-2026/            # 28 files
├── April-2026/            # 33 files
├── May-2026/              # 34 files
├── June-2026/             # 33 files
├── July-2026/             # 65 files (.cpp and .js)
├── August-2026/           # 69 files (.cpp and .sql)
├── September-2026/        # 44 files
├── October-2026/          # 43 files
├── November-2026/         # 34 files
├── December-2026/         # 13 files (up to day-277)
├── striver & gfg/         # 39 standalone C++ topic solutions
├── learn.txt              # Personal algorithm and pattern notes
├── .gitignore             # Ignores problem.txt and *.exe
├── CODE_OF_CONDUCT.md     # Project behavior rules
├── CONTRIBUTING.md        # Contribution workflow and naming rules
├── LICENSE                # MIT License
├── README.md              # Project overview
└── SECURITY.md            # Vulnerability reporting and scope
```

---

## Documentation Index

- :wrench: [**Contributing**](CONTRIBUTING.md) — workflow, commits, scope.
- :lock: [**Security policy**](SECURITY.md) — reporting and limits.
- :handshake: [**Code of conduct**](CODE_OF_CONDUCT.md) — project behavior rules.
- :page_facing_up: [**License**](LICENSE) — MIT License terms.

---

## Security & Disclosure

- **Credential safety:** this repository stores no `.env` files, API keys, or external credentials. `.gitignore` excludes `problem.txt` and `*.exe`.
- **Vulnerability reporting:** see [SECURITY.md](SECURITY.md).
- **Accepted limits:** LeetCode `.cpp` files omit `main()`, solutions rely on GCC's `<bits/stdc++.h>`, and there is no automated test harness.

---

## Assumptions and Limits

- LeetCode `.cpp` files implement `class Solution` without a `main()` function and expect compilation inside the LeetCode judge (or `-fsyntax-only` locally).
- Solutions use `#include <bits/stdc++.h>`, which requires GCC/libstdc++ rather than MSVC or Clang without libstdc++.
- `.sql` files are written for PostgreSQL and require a PostgreSQL instance or LeetCode SQL runner to execute.
- There is no automated test suite, linter, or CI pipeline in the repository.

---

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening a pull request.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- **LeetCode**, **Striver's A2Z DSA Sheet**, and **GeeksforGeeks** for the problem sets practiced in this repository.
