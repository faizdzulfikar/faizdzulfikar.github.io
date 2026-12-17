# Claude Code skills

Third-party design skills vendored into this repo so Claude Code sessions working on the site can use them. They live outside `src/` and `public/`, so Astro never builds or publishes them, and `tsconfig.json` excludes `.claude/` from type checks.

| Skill | Source | Commit | License |
|---|---|---|---|
| `unslop/` | https://github.com/heydamir/unslop (`skills/unslop/`) | 896748a3220f50b16070b065941d9abba9e9b4f3 | CC BY 4.0 (`unslop/LICENSE`) |
| `impeccable/` | https://github.com/pbakaus/impeccable (`.claude/skills/impeccable/`) | e3f7ad851177ad61d699dfcb036a9337c5ba16f6 | Apache-2.0 (`impeccable/LICENSE`, `impeccable/NOTICE.md`) |

Files are copied unchanged, plus each upstream LICENSE.

## Notes

- `impeccable/scripts/impeccable` is a launcher that, on first use, downloads a prebuilt engine binary from the project's GitHub releases (verified against `engine-checksums.txt`) and runs it. The skill asks Claude to run `scripts/impeccable context` each session. Upstream's optional auto-run hooks (`.claude/settings.json`) are **not** installed here.
- `unslop/scripts/*.mjs` drive a local headless Chrome to screenshot pages; they only fetch the page being captured.

To update, re-copy the folders from the upstream repos and bump the commit hashes above.
