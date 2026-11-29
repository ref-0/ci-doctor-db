# ref-0/ci-doctor-db's commit messages

Every commit, and every pull request's title, starts `type(scope): subject`, or `type: subject` for a change across the repo. The types are every ref-0 repo's, as `@ref0/workspace`'s README lists them: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `build`, `ci`, `chore` and `revert`. The weekly run's publish commits `chore(reports): <n> checks, published <date>` to main itself.

| Scope      | Names                                                                     |
| ---------- | ------------------------------------------------------------------------- |
| `reports`  | `reports/`, the stored reports, and `submission/`, which checks one sent in |
| `loop`     | `loop/`, the weekly run                                                   |
| `cards`    | `card/`, the report cards                                                 |
| `research` | `research/`, `calibration/` and the research scripts at the root          |
| `ci`       | `.github/`                                                                |
| `docs`     | the root's Markdown and `.agents/`                                        |

The root `package.json` names the scopes, as `"ref0-workspace"."commitScopes"`.

## Where it's checked

| When              | What checks it                                                                                                                                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Each commit       | `.vite-hooks/commit-msg` runs `ref0-workspace commit-message` on the message. The root `prepare` script installs it, as `pnpm install` runs it. A commit may also carry git's own merge, autosquash and revert subjects. |
| Each pull request | [`title.yml`](../../.github/workflows/title.yml) runs `ref0-workspace commit-message --title` on the title, on `opened`, `edited`, `synchronize` and `reopened`. A title takes none of git's own subjects, since it becomes main's. |
| Each publish      | `loop/publish.ts` writes its own subject, in a worktree with no hooks installed; `loop/test/publish.test.ts` holds it.                                                                                            |
