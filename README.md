# ci-doctor-db

What [ci-doctor](https://github.com/ref-0/ci-doctor) learns from measuring real repos' CI: how the score is calibrated, what the measurements show, and the loop that keeps measuring, comparing and feeding what it learns back into ci-doctor's scorer, guide and skills.

Every repo here is public, and every number comes from GitHub's public API: each repo's PR runs, jobs and a few job logs over its last 7 days.

## What's here

| Path                                                                                                 | What it holds                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`FINDINGS.md`](FINDINGS.md)                                                                         | What scoring 219 repos showed, dated                                                                                                                                                                             |
| [`calibration.md`](calibration.md), [`calibrate.py`](calibrate.py), [`calibration/`](calibration/)   | How the score's settings were chosen against labelled fast and slow repos, and how to reproduce it                                                                                                               |
| [`inbox/`](inbox/), [`research/`](research/)                                                         | The repo lists and their labels                                                                                                                                                                                  |
| [`loop/`](loop/)                                                                                     | The learning loop: the database schema, the import, the weekly comparison and digest, the push to the score site's store (`loop/site.ts`), and the [proposals](loop/proposals.md) it feeds                       |
| [`LEARNING-LOOP.md`](LEARNING-LOOP.md)                                                               | The loop's plan, including field reports from people's agents                                                                                                                                                    |
| [`SITE.md`](SITE.md), [`card/`](card/), [`colour.ts`](colour.ts)                                     | The score site's design and its social cards                                                                                                                                                                     |
| [`NOTES.md`](NOTES.md), [`LAUNCH.md`](LAUNCH.md)                                                     | The first notes, and the launch plan                                                                                                                                                                             |
| [`reports/`](reports/)                                                                               | Every measured or submitted report, one JSON file per repo and date, with the score and its parts, PR wait percentiles, jobs, tests, practices and stack. A `_rescored` file re-scores the report it sits beside |
| [`digest/`](digest/)                                                                                 | The loop's weekly comparison: the numbers as JSON, and a readable digest                                                                                                                                         |
| [`submission/`](submission/), [`.github/workflows/submission.yml`](.github/workflows/submission.yml) | The check on a submitted report                                                                                                                                                                                  |

`loop.db` and the raw API cache are not in git. Build `loop.db` from `reports/` with `node loop/import.ts --reports reports --db loop.db`.

## Submit your repo

Score a public repo on your machine and send its report here as a pull request, with your own `gh` sign-in:

```sh
npx @ref0/ci-doctor --repo pip/garden --submit
```

It adds one new file, `reports/pip__garden/<date>.json`, under the repo's name as GitHub spells it: the report `--json` prints, with `submitted: { by, at }`, your login and the time. An unscored report isn't sent: there's nothing in it to compare.

A submission only adds a file. It never replaces a report here, measured or submitted, and the weekly measure skips a repo whose report for today is already here, so neither replaces the other. To send the same day's report again, use the pull request that's open.

Nothing here scores your repo again. The [submission check](.github/workflows/submission.yml) runs [`submission/check.ts`](submission/check.ts) from this repo's default branch. It reads the pull request as data and runs nothing from it. The check verifies these points:

- The pull request adds one new report file and changes nothing else. Any other pull request is left for a person.
- The file passes the scorer's `smokeCheck`:
  - It is under 1 MB, has valid fields and types, contains only safe strings and has a score.
  - Its path matches its repo and date, today or yesterday in UTC.
  - The report comes from the current scorer release.
  - Its numbers are in range and in order, and its links point only to ci-doctor's guide.
  - Its score, parts, detail and size agree with the report's own measures, with enough measures to score.
- The `submitted.by` login matches the pull request author.
- One GitHub API call confirms that the repo exists, is public, matches GitHub's exact spelling and has its main language listed in the report.

The check posts a comment with its findings. The comment also tells the person merging whether the repo already has reports here and whether the author owns it. For a submission, it sets the `submission` status on the head commit to `success` or `failure`. If GitHub refuses a call, it sets the `submission` status to `error`. If the pull request is not a submission, it posts a comment and sets no status. If the head commit moves while the check runs, it posts neither a comment nor a status because the newer push's run decides.

A person merges every submission. During the weekly run, a merged submission for a repo measured here can clash with a report written for the same day. That file stays in the checkout and blocks a fast-forward merge until someone removes it. Merge submissions for repos measured here outside the weekly run's hours, Sunday 02:00 to 13:00.

Once merged, the import keeps who submitted it (`reports.submitted_by`). A submitted report counts in its cohort and findings like a measured one. A repo with only submitted reports is never measured here because the weekly queue and practice rereads leave it out.

## Run it

Scoring a single repo uses the published scorer, `npx @ref0/ci-doctor`. Node 24 runs this repo's TypeScript scripts directly:

```sh
node loop/import.ts --reports reports --db loop.db   # import reports/ into loop.db
node loop/compare.ts --db loop.db                    # write the week's comparison to digest/, or print "no digest:" when nothing is newer
node loop/digest.ts --db loop.db                     # write the readable digest, or print the same "no digest:" line
node --test loop/test/                               # run the loop's tests
CI_DOCTOR_SCORER=<ci-doctor checkout>/scorer/src node --test submission/test/   # run the submission check's tests
node loop/measure.ts --dry-run --max 10              # print this week's queue with each repo's reason and the reread count
node loop/measure.ts                                 # run the weekly measure (--push pushes to main, --prune deletes old cache)
node loop/reread.ts --dry-run                        # list the latest reports whose practices the current detection has not read
node loop/reread.ts                                  # reread due practices in place (--all for every tracked repo, --push pushes to main)
node loop/prune.ts --dry-run                         # list what 14-day cache retention would delete
```

### The weekly run

The weekly run scores with ci-doctor's `main` branch from its own checkout and uses the `ref0-ci-doctor` GitHub App token. It starts on Sunday at 02:00 and runs for 11 hours by default, controlled by `--hours`. The scheduled job runs `node loop/measure.ts --push --prune`. A lock file at `logs/measure.lock` allows one run at a time and prevents overlap with `loop/reread.ts`.

Each run works through these steps:

- Every tracked repo is due once its last report or failed check is at least 6 days old. Adopters are due every run.
- If a repo has no pull-request run since its last measured report, the run skips it. The repo keeps its latest report, and the run records the skip in `loop.db`'s `skips` table.
- After the checks, the run uses remaining hours and quota to reread practices on tracked repos. It rereads each latest report that has no row for the current detection in `loop.db`'s `readings` table. It writes each updated report back in place and logs each changed verdict.
- With `--push`, the run commits pending reports in a detached worktree on `origin/main` and pushes one data commit to `main` from any branch. Pending reports are files `origin/main` lacks and files changed locally whose `origin/main` copy still matches `HEAD`. Without `--push`, reports stay local.
- With `--prune`, the run deletes cache files older than 14 days. Without `--prune`, it only logs what it would delete.

The measure run writes its log to `logs/measure-<date>.log`. A standalone `loop/reread.ts` run writes to `logs/reread-<date>.log`.

### The learn job

The learn job runs on Sunday at 14:00:

- It runs `loop/import.ts`, `loop/compare.ts` and `loop/digest.ts`.
- If no report is newer than the previous digest, `loop/compare.ts` and `loop/digest.ts` print `no digest:` and write nothing.
- A model writes the narrative only when `digest/<date>.md` was written.

### Rebuild `loop.db`

A new table or view in `loop/schema.sql` needs no rebuild because `loop.db` gains it when next opened. When `loop/schema.sql` adds a column to an existing table, rebuild `loop.db`.

A rebuilt `loop.db` has no `skips` or `readings` rows because `loop/import.ts` cannot rebuild them. Without `readings`, the next run rereads practices on every tracked repo's latest report.

```sh
rm loop.db && node loop/import.ts --reports reports --db loop.db
```

## License

[MIT](LICENSE).
