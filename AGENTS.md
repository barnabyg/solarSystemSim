## Agent skills

### Issue tracker

Issues and specs for this repo live as GitHub issues, driven via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary, five canonical labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: one root `CONTEXT.md` plus `docs/adr/` for ADRs. See `docs/agents/domain.md`.

## Working preferences

The user starts the dev server themselves — never launch it on their behalf. In hand-offs, give the command to run and what to look for, but don't start the app.

Never open binary files with the text `read` tool — it rejects them (`cannot read "...": binary file`), and the image reader may not be available on the active model. The only binaries in the repo are the golden screenshots in `tests/e2e/visual-regression.spec.ts-snapshots/` (`*-win32.png`); treat them as opaque baselines and judge the visual-regression suite by its structural assertions in `visual-regression.spec.ts` (non-blank floors, pairwise pixel-diff ratios), not by eyeballing the PNG. If pixel-level facts are genuinely needed, compute them with a script (Playwright itself, or Node with pngjs/sharp) — never with a file-read tool. For any other path, confirm it is text (extension or `git ls-files`) before reading.
