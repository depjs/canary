# canary

Continuously verifies that [dep](https://github.com/depjs/dep) installs
representative real-world packages — react, next, express, vite, jest — and
compares it side by side with npm, pnpm, and yarn.

## Latest results

<!-- results:start -->

Install time per scenario — {cold, warm} cache × {without, with} lockfile (median of 5 runs each, fastest per row in ${\color{green}\textsf{green}}$). dep keeps no cache by design, so its warm and cold times measure the same work.

| fixture | cache | lockfile | npm 12.2.3 | pnpm 12.30.1 | yarn 4.19.0 | dep 1.5.8 |
| --- | --- | --- | --- | --- | --- | --- |
| express | cold | no | 1.4s | ${\color{green}\textsf{0.3s}}$ | 0.9s | 0.4s |
|  | cold | yes | 0.7s | ${\color{green}\textsf{0.2s}}$ | 0.7s | 0.3s |
|  | warm | no | 0.6s | ${\color{green}\textsf{0.1s}}$ | 0.5s | 0.4s |
|  | warm | yes | 0.4s | ${\color{green}\textsf{0.1s}}$ | 0.3s | 0.3s |
| jest | cold | no | 5.2s | ${\color{green}\textsf{0.5s}}$ | 3.8s | 18.1s |
|  | cold | yes | 1.7s | ${\color{green}\textsf{0.6s}}$ | 2.3s | 17.6s |
|  | warm | no | 2.0s | ${\color{green}\textsf{0.2s}}$ | 1.8s | 16.9s |
|  | warm | yes | 1.1s | ${\color{green}\textsf{0.2s}}$ | 1.2s | 16.7s |
| next | cold | no | 7.2s | ${\color{green}\textsf{1.9s}}$ | 8.1s | 3.0s |
|  | cold | yes | 4.9s | ${\color{green}\textsf{1.9s}}$ | 6.5s | ${\color{green}\textsf{1.9s}}$ |
|  | warm | no | 5.4s | ${\color{green}\textsf{0.2s}}$ | 2.7s | 2.8s |
|  | warm | yes | 4.4s | ${\color{green}\textsf{0.2s}}$ | 2.3s | 1.9s |
| react | cold | no | 0.8s | ${\color{green}\textsf{0.2s}}$ | 1.0s | 0.5s |
|  | cold | yes | 0.4s | ${\color{green}\textsf{0.2s}}$ | 0.6s | ${\color{green}\textsf{0.2s}}$ |
|  | warm | no | 0.5s | ${\color{green}\textsf{0.1s}}$ | 0.4s | 0.4s |
|  | warm | yes | 0.3s | ${\color{green}\textsf{0.0s}}$ | 0.3s | 0.2s |
| vite | cold | no | 2.6s | ${\color{green}\textsf{0.4s}}$ | 2.3s | 0.9s |
|  | cold | yes | 0.8s | ${\color{green}\textsf{0.4s}}$ | 1.1s | 0.5s |
|  | warm | no | 1.1s | ${\color{green}\textsf{0.1s}}$ | 0.6s | 0.9s |
|  | warm | yes | 0.6s | ${\color{green}\textsf{0.0s}}$ | 0.3s | 0.5s |

Last run: [2026-12-18 16:29:30 UTC](https://github.com/depjs/canary/actions/runs/50337268394)

<!-- results:end -->

## How it works

Every 2 hours, the `check` job polls the npm registry for the latest versions
of `npm`, `pnpm`, `@yarnpkg/cli-dist` (yarn berry), and `dep`, and compares
them with the committed [`versions.json`](versions.json). When any of the four
has a new release, the full matrix runs: {npm, pnpm, yarn, dep} × {react,
next, express, vite, jest}.

Each cell measures four scenarios of the same fixture — every combination of
{cold, warm} cache × {without, with} lockfile. Each scenario is installed 5
times (override with `REPS`) and the median is reported, so one slow network
round-trip or a noisy runner neighbour cannot skew a published number:

1. **cold cache, no lockfile** — a from-scratch install that also generates
   the lockfile and warms the cache for the following scenarios (fixtures pin
   nothing: all dependencies are `"*"`, so the newest publish of each library
   is exercised too)
2. **warm cache, lockfile** — the CI-like fast path
3. **cold cache, lockfile** — resolution skipped, downloads still needed
4. **warm cache, no lockfile** — resolution needed, downloads cached

followed by a smoke test that actually loads the installed package and, where
it has one, runs its bin.

After every matrix run, the `publish` job rewrites the
[Latest results](#latest-results) table above with a bot commit — the front
page always shows the most recent run, including failures. When the run was
fully green, the same commit advances `versions.json` so the next poll is
quiet; a failing release is retried (and keeps failing loudly) on every poll
until it is fixed.

dep itself is installed with [`depjs/setup-depjs`](https://github.com/depjs/setup-depjs).

## Triggers

- **`schedule`** — polls every 2 hours; the matrix only runs when one of the
  four package managers released.
- **`repository_dispatch` (`package-release`)** — for instant runs. dep's own
  release workflow can ping this repo right after `npm publish`:

  ```yaml
  - name: Trigger canary
    env:
      GH_TOKEN: ${{ secrets.CANARY_DISPATCH_TOKEN }} # PAT with repo scope on depjs/canary
    run: gh api repos/depjs/canary/dispatches -f event_type=package-release
  ```

- **`workflow_dispatch`** — manual run of the full matrix from the Actions tab.
- **`push` to `main`** — validates changes to the canary itself.

## Running a cell locally

```console
$ RESULT_FILE=/tmp/result.json bash scripts/canary.sh dep react
$ node scripts/report.mjs /tmp
```

Add `--readme` to also rewrite the [Latest results](#latest-results) section,
as CI does.

## Notes

- Yarn runs with `nodeLinker: node-modules` so all four produce the same
  layout and the same smoke test applies.
- Timings are the median of 5 runs per scenario on shared CI runners —
  stable against outliers, but absolute numbers still vary with the runner
  and the network. Compare the tools within a row rather than numbers across
  runs.
- dep keeps no cache by design, so its warm and cold numbers measure the same
  work. Its lockfile runs use the npm-compatible `package-lock.json` written
  by `dep lock` (install alone never writes one).

## License

[MIT](LICENSE)
