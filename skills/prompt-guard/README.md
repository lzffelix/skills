# prompt-guard

Usage-guide skill for the standalone [`prompt-guard`](https://github.com/lizhuofei-felix/prompt-guard) scanner and tool-call hook (`v0.4.0`). See [SKILL.md](SKILL.md) for agent instructions, flags, and severity handling.

- **Source & docs:** [lizhuofei-felix/prompt-guard](https://github.com/lizhuofei-felix/prompt-guard) ([install](https://github.com/lizhuofei-felix/prompt-guard#install), [tool-call hook](https://github.com/lizhuofei-felix/prompt-guard#the-hook))
- **License:** MIT, see [LICENSE](LICENSE).
- **Network:** `prompt-guard scan` makes no network calls; `uvx` contacts GitHub and PyPI to fetch the pinned release into uv's cache. Optional `snyk-agent-scan` calls Snyk's hosted service.
- **Files:** `prompt-guard scan` reads only the specified paths and writes no repository files.

## Install

Add this skill via `npx skills add lizhuofei-felix/skills --skill prompt-guard` (or from the standalone repo with `npx skills add lizhuofei-felix/prompt-guard --skill prompt-guard`). To install the CLI and configure hooks, follow the [project README](https://github.com/lizhuofei-felix/prompt-guard#install).

## Upgrading from the vendored skill

Earlier versions of this skill shipped the scanner itself (`scripts/scan.py` and `scripts/hook_pre_tool_use.py`). Those files now live in the standalone project as the `prompt-guard` command. If you installed the old skill and wired hooks to the old script paths, install the `prompt-guard` command (see the [project README](https://github.com/lizhuofei-felix/prompt-guard#install)) and change each hook command to `prompt-guard hook --client <claude|codex|cursor|antigravity>`. Hook entries that still point at `scripts/hook_pre_tool_use.py` stop working once the old skill folder is replaced.
