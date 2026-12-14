# Contributing to leetcode-streak

Thanks for taking a look. This is a personal daily DSA and SQL practice archive organized by month and topic; contributions are welcome for bug fixes, clearer comments, or complexity notes on existing solutions.

## Before you start

1. Read [README.md](README.md) for the folder layout and file-naming conventions.
2. Check `.gitignore` so you do not stage `problem.txt` or compiled `*.exe` binaries.

## Scope boundaries

These are deliberate, not missing features. Do not add them without discussing first:

- Do not add a build system, package manager, or external framework dependencies for standalone problem files.
- Do not commit compiled binaries (`*.exe`, `*.out`) or platform-specific IDE folders.
- Do not replace existing working solutions with unrelated rewrites unless fixing a bug or adding an alternative approach alongside the existing one.

## Development workflow

```bash
# Compile a standalone file that includes main() (for example in "striver & gfg/")
g++ -std=c++17 "striver & gfg/aggressive_cows_detailed_solution.cpp" -o solution.exe
./solution.exe

# Syntax-check a LeetCode Solution-class file
g++ -std=c++17 -fsyntax-only December-2026/day-277-2088.cpp
```

Verify any `.cpp` edit compiles cleanly with `g++` before opening a pull request.

## Commit messages

Conventional Commits, one logical change per commit, each independently revertible.

```
feat(december): add day-278 solution for problem 1234
fix(striver): handle empty input in aggressive_cows_detailed_solution
docs: clarify time complexity comment in day-277-2088.cpp
```

## Pull requests

- Describe which problem file is changed and why (bug fix, edge case, or complexity note).
- State what you verified, with the compiler or platform check you ran.
- Keep unrelated files out of the diff.
- Match the existing naming convention: `<Month>-2026/day-<N>-<problem-id>.cpp` (or `.sql` / `.js`) for daily streak files, and snake_case `.cpp` in `striver & gfg/`.

## Code style

- Keep solutions self-contained in a single file.
- Comments explain why (approach, state transition, or edge case), not what. Keep existing comments unless the change makes them wrong.

## Reporting bugs and security issues

Open a GitHub issue for bugs in existing solutions. For security problems, follow [SECURITY.md](SECURITY.md) instead of filing a public issue.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
