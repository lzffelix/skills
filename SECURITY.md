# Security policy

## Supported versions

Only the latest commit on `main` is supported. Fixes land there; there are no maintained older releases.

## Reporting a vulnerability

This repository holds agent skills and helper scripts (including `secret-scan` wrappers). Interesting reports for this repository include:

- a bug or bypass in `secret-scan` or another skill wrapper shipped here,
- a script that does more than its `SKILL.md` says (unexpected network access, files written outside what is documented).

The `prompt-guard` scanner and hook moved to [lizhuofei-felix/prompt-guard](https://github.com/lizhuofei-felix/prompt-guard); report scanner bypasses, parser crashes, or hook issues there.

Please report vulnerabilities in this repository **privately** with GitHub's "Report a vulnerability" button on the repository's Security tab (private vulnerability reporting). Do not open a public issue or pull request that contains a working bypass or exploit file.

Include the skill and commit, the command you ran, and a minimal example that shows the problem. You can expect a reply on a best-effort basis; this is a personal open-source project.

There is no bug bounty.

## Scope

Scanner limitations documented in [lizhuofei-felix/prompt-guard](https://github.com/lizhuofei-felix/prompt-guard) (for example text drawn inside image pixels) are known and are not vulnerabilities.
