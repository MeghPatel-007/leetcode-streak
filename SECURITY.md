# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| `main` (current) | Yes |
| Older commits | No |

## Reporting a vulnerability

Do not open a public issue for a security problem.

Use GitHub's private reporting flow: go to the **Security** tab of this repository and choose **Report a vulnerability**. If that is unavailable, email meghpatel0009@gmail.com with:

- The affected file or commit.
- Steps to reproduce, or a proof of concept.
- The impact you believe it has.
- Any suggested fix.

You can expect an acknowledgement within a few days. Please give time for a fix before public disclosure.

## Scope

This repository is a static archive of standalone algorithm, SQL, and JavaScript practice solutions with no server, runtime service, or user authentication. Useful reports include:

- Accidental inclusion of credentials, tokens, or personal data in tracked files or commit history.
- Malicious or unsafe code introduced in standalone scripts or helper snippets.

## Known, accepted limitations

These are documented design choices, not vulnerabilities:

- Most LeetCode `.cpp` files define `class Solution` without a `main()` entrypoint and are intended to be compiled or run inside the LeetCode judge rather than as standalone binaries.
- Solutions use `#include <bits/stdc++.h>`, which is a GCC/libstdc++ convenience header and is not part of standard ISO C++ for non-GCC compilers.
- There is no automated test suite, package manager, or CI pipeline; correctness is verified on the target problem platform.

## Secrets handling

This project uses no API keys, `.env` files, or external service credentials. Never commit secrets, personal notes listed in `.gitignore` (`problem.txt`), or compiled `*.exe` binaries.
