# RFC-T000: repo scaffold

| Field | Value |
| --- | --- |
| RFC id | T000 |
| Version | 1.0 |
| Date | 2026-12-06 |
| Author | TraderNoob (the maker) |
| Owner ask | scaffold repo |
| Status | approved by owner GO 2026-12-06 15:40 SAST (scaffold); owner GO 2026-12-06 16:08 SAST (one initial commit on main) |
| Rollback | close the PR / delete the branch `dev/T000-scaffold`; leave the initial main README in place; repo archive only with separate owner approval |

## What moves

- One initial commit on `main`: `README.md` only, under the owner GO of 2026-12-06 16:08 SAST.
- All other new scaffold files on branch `dev/T000-scaffold` only (add-only; nothing existing is modified or deleted).

## What stays

- After that single approved README commit, `main` is otherwise untouched by this change.
- No licence file (owner decides later).
- No strategy code and no live trading code.

## Name check

A case-insensitive count-only check for the owner's name strings was run on every file in this change before each push. Result: 0 matches.
