# Tirion build prompts: Day 1 (Sat Dec 19)

Paste each prompt into **Tirion**, in order. Tirion writes the code, so the project stays "built with Tirion" (25 points). Use plan mode first, read the plan, then let it build.

**For every prompt:**
1. New branch from `main` (names below).
2. In Tirion: paste the prompt → read the plan → build → run `npm test`.
3. Save the session log in `docs/build-log.md` (date, prompt number, branch, what Tirion did, what you corrected).
4. PR → SonarQube green → Claude Code review → merge. Never commit `.env`.
5. Send the diff to Claude Code for review before merging (paste: "review PR for prompt N against docs/ARCHITECTURE.md").

**Stack decision:** keep what already works on `phase-1`: **plain JavaScript (ESM) with JSDoc types and `// @ts-check`, Node's built-in test runner, npm, one package**. No pnpm monorepo and no TypeScript build this week. `docs/ARCHITECTURE.md` §15–16 are updated to match.

---

## Step 0 — New SHA-1 repo (you, not Tirion) · ~30 min

The current repo uses SHA-256 object format (confirmed: `extensions.objectformat = sha256`). GitHub's tooling, Actions checkout and the SonarQube scanner expect SHA-1. History can't be converted in place, so make a fresh repo and carry the files over.

```bash
# 1. On GitHub: create a NEW public repo, e.g. S-BIT06/sharik-layla (empty, no README).
# 2. Locally, in WSL:
git clone https://github.com/S-BIT06/SHARIK-LAYLA.git old-sharik
cd old-sharik && git checkout phase-1 && cd ..
mkdir sharik-layla && cd sharik-layla
git init --object-format=sha1 -b main
# copy files from old main + phase-1 (no .git, no node_modules, no .env, no .omega)
# phase-1 code (src/, test/, package.json, package-lock.json, runs/, sonar config)
rsync -a --exclude .git --exclude node_modules --exclude .env --exclude .omega ../old-sharik/ ./
# from main: README, LICENSE, compose file, npmrc
for f in README.md LICENSE docker-compose.yml .npmrc; do git -C ../old-sharik show main:$f > $f; done
# the two new docs (they live untracked in D:\Project\SHARIK-LAYLA\docs)
mkdir -p docs && cp /mnt/d/Project/SHARIK-LAYLA/docs/*.md docs/
git add -A && git commit -m "Move to SHA-1 repo; carry over phase-1 scaffold and docs"
git remote add origin https://github.com/S-BIT06/sharik-layla.git && git push -u origin main
```

Then on GitHub (Settings):
- [ ] Branch protection on `main`: PR required, 0 approvals (solo), SonarQube check required (after the first analysis exists)
- [ ] Auto-delete head branches; secret scanning + push protection on
- [ ] Add secret `SONAR_TOKEN` (Actions secrets). **Use a new token**: revoke the token that was pasted into the old `.env.example` (in SonarQube Cloud: My Account → Security). It was never committed, but treat it as exposed.
- [ ] Re-import the new repo in SonarQube Cloud; keep the **event's quality gate** assigned, unchanged
- [ ] Put a note in the old repo's README pointing to the new one, then archive it

---

## Prompt 1 — Foundation · branch `feat/foundation` · Karthik

```
Plan first, then build.

Context: this repo is SHARIK-LAYLA, an overnight agent system for the Night Shift
hackathon. Read docs/ARCHITECTURE.md fully before planning (especially §5, §12-16).
The repo currently holds a working Omega scaffold: src/index.js,
src/agents/nightShiftAgent.js, src/sandbox/workspaceOnlyProvider.js and
test/nightShiftAgent.test.js, using @future-agi/omega-sdk 1.4.2 and node --test.
Keep that working. Never install anything from the @omega npm scope.

Task: turn this into the project foundation.

1. package.json: set "license": "MIT" (matches LICENSE). Keep "type": "module",
   engines node >=22.18.0, the existing test and coverage scripts. Add scripts:
   "lint" (eslint), "db:migrate" (node src/shared/db/migrate.js),
   "control" (node --env-file-if-exists=.env src/control/index.js),
   "worker" (node --env-file-if-exists=.env src/worker/index.js).
   Add dependency "pg" (exact version) and dev dependency eslint with a flat config.
2. Folders (empty modules with JSDoc headers are fine where noted):
   src/control/   (index.js stub)
   src/worker/    (index.js stub)
   src/client/    (cli.js stub)
   src/shared/    config.js, logger.js, db/ (migrate.js), sonar/, github/
   db/migrations/ (001_init.sql from docs/ARCHITECTURE.md §5, exactly as written there)
   config/rules.json  (allowlist and denylist from §3, with a "language": "js-ts" field)
   prompts/fix-issue.txt (template from §7)
   runs/.gitkeep, deploy/systemd/ (empty for now)
   Move the existing greeter under src/agents/ unchanged.
3. src/shared/config.js: read and validate env vars (fail fast with a clear message
   listing every missing variable). Variables: DATABASE_URL, WORKER_ID, TZ,
   HEARTBEAT_INTERVAL_MS=10000, LEASE_SECONDS=45, MAX_ATTEMPTS=2,
   TIRION_BIN=tirion, TIRION_TIMEOUT_MS=600000, SONAR_HOST_URL, SONAR_ORGANIZATION,
   SONAR_TARGET_PROJECT_KEY, SONAR_TOKEN, GITHUB_TOKEN, TARGET_REPO,
   DISCORD_WEBHOOK_URL (optional), JOB_BUDGET_USD.
4. src/shared/logger.js: JSON lines to stdout with ts (ISO), level, msg, and any
   fields. Before writing, REDACT: values of keys matching /token|key|secret|password|
   webhook/i, strings matching ghp_/github_pat_/sqp_/squ_/AIza patterns, any
   "user:pass@" inside URLs, and Discord webhook URLs. Export redact() for tests.
5. src/shared/db/migrate.js: applies db/migrations/*.sql in order inside a
   transaction, records them in a schema_migrations table, is safe to run twice.
6. Rewrite .env.example to exactly the variables in step 3, with placeholder values
   only (no real tokens), and comments. Remove the old COORDINATOR_* and
   LLM_PROVIDER=scripted entries: there is no coordinator API in the architecture.
7. docker-compose.yml: keep the postgres service (bind to 127.0.0.1). Add
   services "control", "worker-a", "worker-b" built from a Dockerfile (node:22-slim,
   git installed), env_file .env, WORKER_ID set per service, depends_on postgres
   healthy, restart unless-stopped.
8. .github/workflows/ci.yml: on push and pull_request: checkout (fetch-depth 0),
   setup-node 22, npm ci, start postgres as a service container, npm run db:migrate,
   npm run lint, npm run coverage, then SonarQube Cloud scan using the official
   SonarSource scan action with SONAR_TOKEN from secrets.
9. sonar-project.properties: sources=src, tests=test, test.inclusions=test/**/*.test.js,
   lcov path coverage/lcov.info, exclusions for docs, runs, deploy, scripts. Update
   organization/projectKey placeholders with a comment saying to set the real values.
10. .gitignore: keep current entries; make sure runs/ is NOT ignored; add .worktrees/.

Tests (node:test, in test/):
- config: missing vars produce one error naming all of them; defaults apply.
- logger: redact() masks each pattern above; a log line never contains a fake
  token passed in a nested object.
- migrate: against DATABASE_URL (skip with a clear message if unset), runs twice
  without error and creates tables jobs, tasks, task_issues, workers, events.
- existing greeter tests still pass.

Rules: smallest working version, no extra frameworks, no TypeScript build, JSDoc
types with // @ts-check at the top of each file. Do not commit .env.
```

**Done when:** `npm test` passes, `docker compose up postgres -d && npm run db:migrate` works twice, CI is green, SonarQube shows the first analysis.

---

## Prompt 2 — Task list: claim, heartbeat, fencing · branch `feat/task-store` · Karthik

```
Plan first, then build.

Read docs/ARCHITECTURE.md §5 and §6. Implement src/shared/db/taskStore.js using
the "pg" package. All times come from PostgreSQL now(), never the Node clock.

Functions (each takes a pg Pool or client as first argument):
- claimTask(db, { jobId, workerId, leaseSeconds }) -> task row or null.
  Use EXACTLY the single UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED
  LIMIT 1) RETURNING * statement from §5. A task is claimable if status='queued',
  or status='running' and alive_until < now(). Ticket = nextval('ticket_seq').
  If the claimed task was previously owned by another worker, also insert an
  events row kind='takeover' with previous owner and ticket.
- heartbeat(db, { taskId, ticket, leaseSeconds }) -> boolean (false = fenced).
  Also upserts workers.last_seen for the worker.
- fencedUpdate(db, { taskId, ticket, fields }) -> boolean. One UPDATE with
  "AND ticket = $n"; only whitelisted columns (status, step, branch, commit,
  pr_url, attempts, tokens, cost_usd, reason, error); always sets updated_at=now().
  Returns false when 0 rows were updated. Never builds SQL from field values.
- recordEvent(db, { jobId, taskId, worker, ticket, kind, detail }).
- upsertTasksFromIssues(db, { jobId, groups }) where groups = [{ file, issues: [...] }]:
  inserts tasks (ON CONFLICT (job_id, file) DO NOTHING) and task_issues
  (ON CONFLICT (job_id, issue_key) DO NOTHING) in one transaction. Returns counts
  of new tasks and new issues.

Also src/worker/heartbeatLoop.js: starts a setInterval at HEARTBEAT_INTERVAL_MS
calling heartbeat(); if it returns false, calls an onFenced callback once and
stops. Interval is cleared on stop(). Unref the timer.

Tests (real PostgreSQL from DATABASE_URL; skip with a message if unset; each test
creates its own job):
1. Two workers calling claimTask concurrently (Promise.all, 20 tasks, 2 pools)
   never claim the same task; every task claimed exactly once.
2. Tickets strictly increase across claims.
3. Expired lease: set alive_until in the past with SQL; another worker claims it
   with a higher ticket; a 'takeover' event is recorded.
4. After takeover, the old worker's heartbeat() and fencedUpdate() return false
   and change nothing.
5. upsertTasksFromIssues twice with the same input creates no duplicates.
6. fencedUpdate rejects a non-whitelisted column name with an error.
7. heartbeatLoop calls onFenced exactly once when fenced (use a short interval).

Rules: // @ts-check and JSDoc types; parameterized queries only; no ORM.
```

**Done when:** all 7 tests pass locally and in CI.

---

## Prompt 3 — SonarQube client and Planner · branch `feat/planner` · Karthik

```
Plan first, then build.

Read docs/ARCHITECTURE.md §3 (Safe issues), §4 steps 4 and 10, §8, §11.

1. src/shared/sonar/client.js: small SonarQube Cloud Web API client using global
   fetch, base SONAR_HOST_URL, bearer SONAR_TOKEN. Methods:
   - searchIssues({ projectKey, branch?, rules?, files?, page }) -> issues, handles
     paging (p, ps=500) until all are fetched, max 20 pages. Requests unresolved
     issues only. Ask for impact fields: impactSoftwareQualities, impactSeverities.
   - getRuleName(ruleKey) -> rule name (cached in memory).
   - findAnalysisForRevision({ projectKey, branch, sha }) -> analysis or null.
   - getQualityGate({ projectKey, branch }) -> 'OK' | 'ERROR' | 'NONE'.
   - Retries on 429 and 5xx with backoff (1s, 2s, 4s, max 3); throws a typed
     SonarApiError with status and a short message otherwise. Token never logged.
2. src/control/safeIssues.js: pure function filterSafe(issues, rules, options)
   using config/rules.json. Keep an issue only if: rule key is in the allowlist and
   not in the denylist; every impact is MAINTAINABILITY with severity LOW or
   MEDIUM; the file is not in options.excludedFiles; options.hasTests(file) is true. config/rules.json allowlist for the Moment target:
   javascript:S3504, javascript:S7773, javascript:S7781.
   Returns { safe, rejected: [{ issue, reason }] } so the report can count reasons.
3. src/control/testMap.js: per-target test mapping read from config/targets.json.
   For the target "moment": src/locale/<x>.js has tests if src/test/locale/<x>.js
   exists, and its test command is "node scripts/test.js --only=locale/<x>";
   any src/lib/** file has tests and uses the full "node scripts/test.js".
   Export hasTests(repoPath, file) and testCommandFor(file).
   Also in filterSafe: S7773 issues whose message mentions isNaN or isFinite are
   rejected with reason "behaviour_change_risk" (Number.isNaN does not coerce).
4. src/control/planner.js: planNight({ db, sonar, jobId, projectKey, repoPath })
   fetches issues on main, filters, groups by file (max 5 issues per task, extra
   issues become a second group for the same file only after the first task is
   done, so for now just keep the first 5 by line), ranks files by issue count
   descending then path, fills rule names, calls upsertTasksFromIssues, records an
   events row kind='plan' with counts (found, safe, rejected by reason, new tasks).

Tests (node:test, no network: inject a fake fetch / fake sonar object):
- paging stops at the last page; 429 then 200 succeeds; 401 throws SonarApiError.
- filterSafe: allowlisted LOW passes; S3776 rejected (denylist); SECURITY impact
  rejected; HIGH severity rejected; excluded file rejected; file without tests rejected.
- planner: groups by file, caps at 5, second run creates no duplicates (real DB if
  DATABASE_URL set, otherwise skip that test).
```

---

## Prompt 4 — Executor · branch `feat/executor` · Karthik

```
Plan first, then build.

Read docs/ARCHITECTURE.md §6 and §7 fully.

1. src/worker/worktree.js: createWorktree({ repoPath, taskId, ticket, baseRef })
   runs `git fetch origin` then `git worktree add -B fix/task-<id>-t<ticket>
   <repoPath>/../.worktrees/task-<id>-t<ticket> <baseRef>`; removeWorktree(path)
   runs `git worktree remove --force` then `git worktree prune`. Use execFile with
   argument arrays, never a shell string.
2. src/worker/renderPrompt.js: fills prompts/fix-issue.txt for a task and its
   issues; adds the repair section when given an error (first 15 lines only).
   Writes it with fs.mkdtemp under os.tmpdir() and returns the path.
3. src/worker/runTirion.js: spawns TIRION_BIN with
   ["--prompt", "@" + promptPath, "--format", "jsonl",
    "--prompt-permission-mode", "fail-on-ask", "--access", <from config>]
   cwd = worktree, detached: true, env = process.env minus GITHUB_TOKEN and
   DATABASE_URL. Parses stdout line by line as JSON (ignore bad lines, keep count).
   Timeout TIRION_TIMEOUT_MS: send SIGTERM to the process group (process.kill(-pid)),
   then SIGKILL after 30 s. Returns { exitCode, timedOut, events, finalText,
   tokensIn, tokensOut, costUsd, stderrTail }.
   classifyResult(result) -> 'ok' | 'skip' | 'quota' | 'transient' | 'code_failure':
   'skip' if finalText starts with "SKIP:"; 'quota' if stderr or events contain
   RESOURCE_EXHAUSTED or HTTP 429; 'transient' for network errors (ECONNRESET,
   ETIMEDOUT, 5xx from the model API); 'code_failure' for other non-zero exits or
   timeouts.
   Note: the JSONL field names for tokens/cost/final text must be read from a real
   run. Add test/fixtures/tirion-sample.jsonl captured from one real `tirion
   --format jsonl` run and parse against it; keep field access in one function so
   it is easy to adjust.
4. src/worker/diffGuard.js: checkDiff({ worktree, allowedFile, maxLines=30 }) ->
   { ok, reason, changedFiles, changedLines } using `git diff --numstat`. Not ok if
   any other file changed, if more than maxLines changed, or if nothing changed
   (reason 'empty_diff').
5. src/worker/commitPush.js: commit as "night-shift-bot <bot email from config>"
   with message "fix(sonar): <rules> in <file> [task <id>, ticket <n>]", push the
   branch with GH_TOKEN via a git credential helper (`-c credential.helper=` with
   a helper that reads the token from env), never a token inside the URL.
   Returns the commit SHA.

Tests (node:test; use a temp git repo made in the test, a fake tirion script in
test/fixtures/fake-tirion.js that can sleep, print JSONL, print RESOURCE_EXHAUSTED
or SKIP depending on an env var):
- timeout kills the process and its child (fake tirion spawns a sleeping child).
- classifyResult on each fixture case.
- diffGuard: other file changed -> not ok; 31 lines -> not ok; no change ->
  empty_diff; one allowed file, 2 lines -> ok.
- renderPrompt includes real rule name and message; repair section has <= 15 lines.
- worktree create/remove leaves no stray worktrees (`git worktree list`).
```

---

## Prompt 5 — Verifier and PR · branch `feat/verifier` · Karthik

```
Plan first, then build.

Read docs/ARCHITECTURE.md §8 and §10.

1. src/worker/runTests.js: runs the target repo's test command (from job answers,
   default "npm test") in the worktree with an environment containing only PATH,
   HOME, NODE_ENV=test, CI=true (no tokens at all). Timeout 10 min. Returns
   { passed, outputTail (last 40 lines) }.
2. src/worker/verify.js: verifyTask({ sonar, task, issues, sha, branch }):
   a. poll sonar.findAnalysisForRevision every 20 s until found, max 15 min
      (timeout -> { result: 'retryable', reason: 'analysis_timeout' }, which does
      NOT use an attempt);
   b. gate must be 'OK' else { result: 'fail', reason: 'gate_failed' };
   c. for each issue: searchIssues on the branch for the same file and rule; any
      open issue within 3 lines of the original -> { result: 'fail',
      reason: 'issue_still_present', issueKey };
   d. else { result: 'pass', verifiedIssueKeys }.
3. src/shared/github/client.js (fetch, GITHUB_TOKEN, X-GitHub-Api-Version header):
   findPrByLabel({ repo, label }), createDraftPr({ repo, head, base, title, body }),
   addLabels, markReadyForReview (GraphQL markPullRequestReadyForReview),
   closePr({ repo, number, comment }). `repo` must always equal TARGET_REPO; throw
   if a call is made for any other repo (protects the upstream project).
4. src/worker/openPr.js: if findPrByLabel(`sharik-task-<id>`) finds an open PR,
   return it (no duplicate). Otherwise create a draft PR from the template in §10,
   add the label, mark ready. If two open PRs carry the label, keep the one whose
   branch has the higher ticket and close the other with a comment.

Tests (node:test, fake sonar and fake fetch):
- analysis for an older SHA is ignored until the right SHA appears.
- gate ERROR -> gate_failed; issue still within 3 lines -> issue_still_present;
  issue moved 10 lines away (a different issue) -> pass.
- analysis timeout -> retryable.
- runTests env contains no variable with TOKEN/KEY/SECRET in its name.
- openPr: existing labelled PR -> no create call; two labelled PRs -> lower ticket
  closed; client throws for a repo other than TARGET_REPO.
```

---

## Prompt 6 — Worker loop on Omega + same-machine pull-the-plug · branch `feat/worker-loop` · Karthik

```
Plan first, then build.

Read docs/ARCHITECTURE.md §3, §4, §6, and the Omega cookbook recipes 39
(crash-safe workflow) and 52 (coding agent as a worker) from
https://github.com/future-agi/omega/blob/main/examples/cookbook/README.md.
Follow how src/index.js starts a harness (defineHarness ... start(), sandboxFor).

Build src/worker/index.js as an Omega agent process "worker-<WORKER_ID>" with two
named roles in the log: executor and verifier. Loop until the job is stopped,
finished, or the window ends:
1. claimTask. None -> sleep 15 s (log a heartbeat line every 5 min).
2. Start heartbeatLoop; onFenced -> abort current step, log 'fenced', go to 1.
3. Resume from task.step (the task row is the source of truth):
   - null or 'fixing': worktree from task.commit if set, else origin/main;
     executor: renderPrompt -> runTirion -> classify:
       skip / empty_diff -> status skipped;
       quota / transient -> backoff (30 s doubling, max 15 min), attempts unchanged;
       code_failure or diffGuard fail -> attempts+1, retry once with the error,
       then needs_human with reason;
       ok -> commit+push -> fencedUpdate step='pushed', commit, branch.
   - 'pushed' / 'verifying' after a takeover: push task.commit to this worker's new
     branch name, then verifier.
   - verifier: fencedUpdate step='verifying'; runTests; verifyTask;
     pass -> openPr -> fencedUpdate step='pr_open', pr_url -> status done;
     fail -> attempts+1 and back to executor with the reason (if attempts < 2),
     else needs_human.
   - 'pr_open': openPr (finds the existing PR) -> done.
4. Every transition: recordEvent with kind, worker, ticket, and the agent role.
5. Stop if the job's spent cost >= budget (status stopped, reason budget).
6. removeWorktree in finally.

On SIGTERM: stop claiming, finish nothing new, let the lease expire naturally.

Tests:
- End-to-end with fakes (fake tirion, fake sonar, fake github, real DB): one task
  goes queued -> done with events in order.
- Pull-the-plug, same machine: run the worker as a child process, kill it with
  SIGKILL right after step='pushed' is written (watch the DB), wait for lease
  expiry (set LEASE_SECONDS=3 in the test), start a second worker: it continues
  from 'pushed', calls tirion ZERO more times for that task, and opens exactly one PR.
- Killed after pr_open: restart marks done without creating a second PR.
- Quota result 3 times then ok: attempts stays 0.
```

**Done when:** the pull-the-plug test passes; this is the Day 1 finish line from §19.

---

## Review checklist (Claude Code uses this on each PR)

- [ ] Matches `docs/ARCHITECTURE.md`; deviations written in the PR
- [ ] Parameterized SQL only; every task write fenced by ticket
- [ ] No secrets in code, logs, test fixtures or `runs/`
- [ ] `execFile`/`spawn` with argument arrays, no shell strings built from data
- [ ] GitHub calls only to `TARGET_REPO`
- [ ] Tests fail when the feature is broken (not only on the happy path)
- [ ] No `NOSONAR` or suppressed issues; SonarQube gate green
- [ ] Session logged in `docs/build-log.md`
