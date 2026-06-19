# /todo — List all outstanding TODOs in the codebase

Scan every tracked file in the repository for outstanding inline annotations
(`TODO`, `FIXME`, `HACK`, `XXX`) and present them as a clean, grouped report
directly in the terminal — no browser, no external tool required.

## Steps

1. **Collect matches** — Search all files (excluding `.git/`, `node_modules/`,
   `dist/`, `build/`, and binary files) for the following tags
   (case-insensitive):
   - `TODO`  — work that is planned but not yet started
   - `FIXME` — known bugs or broken behaviour that needs a fix
   - `HACK`  — temporary / non-ideal workarounds
   - `XXX`   — danger: something that needs immediate attention

2. **Parse each match** into structured fields:
   | Field    | Description |
   |----------|-------------|
   | Tag      | `TODO` / `FIXME` / `HACK` / `XXX` |
   | File     | Repo-relative path |
   | Line     | Line number |
   | Author   | From `git blame` if available, otherwise `—` |
   | Message  | The text that follows the tag on the same line |

3. **Group and display** results in this order:
   1. `XXX`   (most urgent)
   2. `FIXME`
   3. `HACK`
   4. `TODO`

   Within each group, sort by file path then line number.

4. **Format the output** like this:

```
╔══════════════════════════════════════════════════════════════╗
║                  📋  CODEBASE TODO REPORT                   ║
╚══════════════════════════════════════════════════════════════╝

── XXX (1) ────────────────────────────────────────────────────
  src/auth/session.ts:42  [alice]  Remove hard-coded secret before deploy

── FIXME (2) ──────────────────────────────────────────────────
  src/api/users.ts:17     [bob]    Pagination breaks on empty result set
  src/api/users.ts:88     [—]      Race condition on concurrent writes

── HACK (1) ───────────────────────────────────────────────────
  src/utils/date.ts:5     [alice]  Timezone offset hard-coded to UTC+0

── TODO (3) ───────────────────────────────────────────────────
  docs/dev-setup.md:10    [—]      Add Windows setup instructions
  src/components/Nav.tsx:33 [carol] Extract into its own component
  src/components/Nav.tsx:61 [carol] Add keyboard-navigation support

──────────────────────────────────────────────────────────────
  7 items  ·  1 XXX  ·  2 FIXME  ·  1 HACK  ·  3 TODO
──────────────────────────────────────────────────────────────
```

5. **Edge cases**:
   - If **no matches** are found, print:
     ```
     ✅  No TODO / FIXME / HACK / XXX annotations found. Clean codebase!
     ```
   - If `git blame` is unavailable (e.g. file is untracked), show `—` for
     the author column.
   - Truncate any message longer than **72 characters** with `…`.
   - Respect `.gitignore` — do not report items in ignored paths.

## Scope flags (optional arguments)

The user may pass an optional argument to narrow the search:

| Argument | Behaviour |
|----------|-----------|
| `--tag <TAG>` | Show only the specified tag, e.g. `/todo --tag FIXME` |
| `--file <glob>` | Limit search to files matching the glob, e.g. `/todo --file "src/**"` |
| `--author <name>` | Show only items attributed to the given author |
| `--no-author` | Skip the `git blame` lookup (faster on large repos) |

## Notes

- Run the search from the **repository root** so all paths are consistent.
- Do **not** modify any files — this command is strictly read-only.
- After printing the report, do **not** ask follow-up questions unless the
  user explicitly requests more detail about a specific item.
