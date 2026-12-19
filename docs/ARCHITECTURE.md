# SHARIK-LAYLA: Project Architecture (v2)

**Night Shift Hackathon (WeMakeDevs × Sonar × Future AGI), Dec 17–23, 2026**
Team codeforge (registered: Aadi UR, Parthivsurya K B, Karthik M, Sobhith Sankar). **Built solo by Karthik M** (see §18)
Last updated: Dec 19, 2026 · Replaces `SHARIK-LAYLA-ARCHITECTURE.md` (v1)

Event pages: https://www.wemakedevs.org/hackathons/nightshift and `/rules`

---

## 0. What changed from v1

| # | Change | Why |
|---|---|---|
| 1 | Control server and Worker B share VPS 1; Worker A is alone on VPS 2. **The demo switches off VPS 2.** | In v1, switching off "Worker A's VPS" also killed the control server, so Worker B would have stopped |
| 2 | Verifier checks that **the targeted issue is gone**, not only that the gate is green | The gate only judges new code; an empty or cosmetic change passes it |
| 3 | Verifier waits for the analysis of **the exact pushed commit** before reading the gate | Otherwise it can read the previous analysis |
| 4 | Heartbeat every **10 s**, lease **45 s**, measured with the database clock | v1 had both at ~30 s: one slow heartbeat caused a false takeover |
| 5 | Claims and fenced writes are **single atomic SQL statements** | "Check ticket, then write" leaves a race |
| 6 | **Decided: PostgreSQL** task list, reached over the Azure virtual network's private IPs | Unblocks Day 1; Omega's own state is only for same-machine resume |
| 7 | **One task per file** (up to 5 issues), one branch and one PR per task | Resolves the conflict between "one task per issue" and "group by file"; avoids PRs that conflict with each other |
| 8 | **2 attempts per task**, everywhere | v1 said "one retry" in one place and "3 failures" in another |
| 9 | New `step` column and `skipped` status; `failed` folded into `needs_human` with a reason | Crash recovery needs to know the step; Tirion's `SKIP:` answer needed a status |
| 10 | Safe issues come from an **allowlist of rule keys**; filter uses SonarQube's current impact model | Severity alone lets in refactor-sized smells such as cognitive complexity |
| 11 | Diff guard before commit: only the task's file, size cap | "Change only this file" was only a request in the prompt |
| 12 | PRs found by **label**, not branch name | After a takeover the branch name changes |
| 13 | Planner deduplicates with unique keys; hourly re-plan explained honestly | `main` doesn't change overnight, so re-plans return the same issues |
| 14 | Before/after numbers come from **verified fixes**, not the count on `main` | Fixes sit on unmerged branches until morning |
| 15 | Log redaction, secret-free test runs, worktree per task, process-group kill, fixed time zone | Logs in `runs/` are public; crashes leave dirty checkouts; Tirion spawns children |
| 16 | Hackathon rules added: open-source license, event gate unchanged, 6 hours **in a row** with no human input, other AI tools listed in README, all members registered, no staged demos | From the event's rules page |
| 17 | Branch protection with a required SonarQube check on the **target fork** too | The "Best" level means nothing is merged until SonarQube passes it, where the agents actually work |
| 18 | Cookbook **recipe 52** (a coding agent as a worker) added to reading | The event page points to it for calling `tirion --prompt` from Omega |

---

## 1. What we are building

**Every night, SHARIK-LAYLA fixes safe SonarQube issues in a repo with Tirion and opens a pull request only when tests pass, the SonarQube quality gate passes, and SonarQube confirms the issue is gone. A human approves every merge in the morning.**

- **The chore:** tech debt (SonarQube code smells) that nobody wants to fix by hand. Idea #1 from the brief: "Tech debt night crew".
- **Our twist:** the developer hands off the job and closes the laptop. Two worker machines share the work. If one dies, the other takes over from the last pushed commit.
- **Integration level: "Best".** Omega agents hand every code change to Tirion. Nothing is merged until SonarQube passes it, enforced by branch protection on the target fork.

### Hackathon rules we must meet (qualifying)

From the event's main page and rules page:

- [ ] Every team member **registered on the WeMakeDevs site** (each person on one team only)
- [ ] **Public** GitHub repo, created during the hackathon, with an **open-source license**, a README and **no secrets committed**
- [ ] README explains what the agents do and how to run them, and **lists every other AI tool used** (Claude Code, Gemini). Tirion is the main tool
- [ ] Built with **Tirion**; repo connected to **SonarQube Cloud**; `main` passes **the event's quality gate, unchanged and not weakened**
- [ ] Agents run on **Omega**; agents and SonarQube project created during the hackathon
- [ ] Agents work unattended for **at least 6 hours in a row**, with a timestamped log in `runs/`. **Answering an agent's question counts as touching it**
- [ ] **Pull-the-plug test:** stop it mid-job (closing the terminal is enough), restart, and it resumes from the last saved step without redoing finished work. Judges run it themselves on finalists
- [ ] Demo video **3 minutes or less** showing Tirion building the project, the agents working, and the pull-the-plug test
- [ ] Feedback form on Tirion and Omega: what worked, what broke, what's missing
- [ ] No employer code, data or secrets
- [ ] Submit on the WeMakeDevs project page before **Wed Dec 23, 11:59 PM IST**: repo, SonarQube link, video, feedback form (and post links for the social prize)

> **Disqualification:** "Faked logs, staged demos or recycled projects." Everything on camera and in `runs/` must be a real, unedited run.

### How we are scored (finalists, out of 100)

| Points | Category | What full marks looks like for us |
|---|---|---|
| 25 | Tirion + SonarQube (Sonar) | Every commit built with Tirion; SonarQube issues visibly found and fixed in our own repo; event gate green on real code |
| 25 | Omega (Future AGI) | "Agents with clear roles that hand work to each other, progress saved properly with no finished work repeated after a restart, and a long unattended run with a readable log" |
| 20 | Tools working together | "Best" level, on screen: a real fix rejected by SonarQube, repaired by Tirion, then passed |
| 20 | Would a real team leave this running? (WeMakeDevs) | Real repo with real tests; allowlisted fixes only; draft PRs with explanations; honest report |
| 10 | Demo (WeMakeDevs) | Clear, under 3 minutes, both tools, a whole machine switched off on camera |

**Tie-break:** the "work together" score.

**Prizes:** best use of both tools ($1,500, highest total); best use of Tirion ($1,000); best use of Omega ($1,000). One cash prize per team.

**Bonuses (stack on top):**
- Best Morning Report (judged on "clear, useful, honest about what went wrong and fun to read")
- Best social media post (X **and** LinkedIn, tagging Sonar, Future AGI and WeMakeDevs in both, posted before the deadline)
- Omega-star draw (every registered teammate stars the Omega repo)

---

## 2. System overview

```
 ┌──────────────┐
 │ 1. CLIENT    │  Developer: submit job, see pre-scan, start, close laptop
 │   (CLI)      │  Morning: read the report
 └──────┬───────┘
        ▼
 ┌──────────────────────────────────────────┐          ┌──────────────────────┐
 │ VPS 1                                    │          │ VPS 2                │
 │ ┌──────────────────────────────────────┐ │          │ ┌──────────────────┐ │
 │ │ 2. CONTROL                           │ │          │ │ 3. WORKER A      │ │
 │ │  Omega: PRE-SCAN  (on submit)        │ │ private  │ │  Omega: EXECUTOR │ │
 │ │  Omega: PLANNER   (start + hourly)   │◄├──────────┤►│  Omega: VERIFIER │ │
 │ │  Omega: REPORTER  (end of night)     │ │ network  │ └──────────────────┘ │
 │ │  PostgreSQL task list                │ │ network  │  ◄── switched off in │
 │ └──────────────────────────────────────┘ │          │      the demo        │
 │ ┌──────────────────────────────────────┐ │          └──────────────────────┘
 │ │ 3. WORKER B  Omega: EXECUTOR+VERIFIER│ │
 │ └──────────────────────────────────────┘ │
 └──────────────┬───────────────────────────┘
                ▼
 ┌──────────────────────┐        ┌──────────────────────┐
 │ 4. GITHUB (target    │  CI ──►│ 5. SONARQUBE CLOUD   │
 │ fork): branch + draft│        │ issues · branch      │
 │ PR per task          │        │ analysis · gate      │
 └──────────────────────┘        └──────────────────────┘
```

| Part | Job | Rule |
|---|---|---|
| 1. Client | Submit the job, show the pre-scan, start the night, show the morning report | Does not need to stay online |
| 2. Control (VPS 1) | Pre-scan, Planner, Reporter; hosts PostgreSQL | The only place for shared state |
| 3. Workers A (VPS 2) and B (VPS 1) | Executor then Verifier on one task at a time | Linux only (Omega cannot run commands on plain Windows) |
| 4. GitHub (target fork) | One branch and one draft PR per task; CI runs SonarQube analysis | The branch is the shared workspace, never a worker's disk |
| 5. SonarQube Cloud | Lists issues; analyses each fix branch; runs the gate | Nothing is ready without a green gate **and** the issue gone |

---

## 3. The Omega crew

| Agent | Runs on | When | Job | Uses AI? |
|---|---|---|---|---|
| **Pre-scan** | Control | Once, right after submit | Checks GitHub access, SonarQube token, model key and quota, tests pass on the target `main`, Actions enabled on the fork, branch protection on the fork, Tirion and Vortex ready on each worker, workers online (from the `workers` table); counts safe issues; asks the developer questions **before** the night starts | No |
| **Planner** | Control | Start of night, then about every hour | Fetches open SonarQube issues, keeps allowlisted ones, groups them by file, ranks them, writes one task per file | No |
| **Executor** | Worker | Per task | Creates a fresh worktree and branch, writes the fix prompt to a file, runs `tirion --prompt`, runs the diff guard, commits, pushes | Yes, through Tirion |
| **Verifier** | Worker | Per task | Runs the tests, waits for the SonarQube analysis of the pushed commit, checks the gate and that the targeted issues are gone. Pass: draft PR, then marked ready. Fail on attempt 1: hands the short error back to the Executor. Fail on attempt 2: `needs_human` | No (Tirion does the repair) |
| **Reporter** | Control | End of night | Builds the morning report from the task list only; AI writes one summary line | One small call |

Omega moves each task between agents and saves progress after every step (cookbook 39: crash-safe workflow). The night runs on a schedule (cookbook 41: nightly scheduled agent). The Executor follows cookbook 52 (a coding agent as a worker).

**Source of truth:** the `tasks` row in PostgreSQL (`status`, `step`, `branch`, `commit`, `pr_url`). Omega's local saved state is used only to resume on the same machine. After a takeover, the new worker reads the row, never another worker's disk.

> **Important:** never trust Tirion's own "done" message. In testing, a cheap model invented a rule meaning and claimed success. The Verifier always checks independently, with tests and SonarQube.

### Safe issues

A SonarQube issue is safe only if **all** of these hold:

1. Its rule key is on the **allowlist** below, and not on the denylist.
2. Its impacts are maintainability only (`impactSoftwareQualities=MAINTAINABILITY`), severity `LOW` or `MEDIUM`. No `SECURITY` or `RELIABILITY` impact. (Security hotspots never appear in the issues API, so they need no filter.)
3. The file has tests (by the target repo's naming convention, e.g. `foo.ts` ↔ `foo.test.ts`).
4. The file is not excluded by the developer at pre-scan.

The SonarQube Cloud issues API now uses software qualities and impact severities; the old `types` and `severities` parameters are deprecated. Check what the org's API returns during setup.

**Target repo (decided Dec 19): Moment.js** (`moment/moment`, MIT, pure JavaScript, maintained). Fork it, import it into SonarQube Cloud, and set the project's JavaScript quality profile to the built-in **"Sonar way extended"**. The organization's default "Sonar way core" profile has almost none of the safe rules switched on. (This is the target project's rule profile, not the event's quality gate on our own repo, which stays unchanged.)

Why Moment: 139 locale files, each with a matching test in `src/test/locale/<name>.js`; `var` in 162 source files (1,395 lines); 101 global `parseInt`/`isNaN`-style calls in 24 files; tests run in Node with no browser; one file's tests run alone with `node scripts/test.js --only=locale/<name>`. Backup target: `caolan/async` (`var` in 51 files). Juice Shop was dropped: only ~21 safe issues, and it is insecure on purpose.

**Test mapping for Moment:** `src/locale/<x>.js` → `node scripts/test.js --only=locale/<x>`; any `src/lib/**` file → full `node scripts/test.js`.

**Allowlist (rules active in "Sonar way extended", checked Dec 19):**

| Rule | What it is |
|---|---|
| `S3504` | `var` instead of `let`/`const` (the bulk of the night's work) |
| `S7773` | Global `parseInt`/`parseFloat` → `Number.parseInt`/`Number.parseFloat`. **Not** `isNaN`/`isFinite`: `Number.isNaN` doesn't convert its argument, so it can change behaviour. The Planner sends those to `needs_human` |
| `S7781` | `replace()` with a global regex → `replaceAll()` |

Later, if the profile is switched to "Sonar way comprehensive": `S1128` unused import, `S1481` unused variable, `S1854` dead store, `S1125` redundant boolean, `S3863` duplicate imports, `S7772` `node:` protocol.

**Denylist (never automatic, even if MINOR/MAJOR):** `S3776` cognitive complexity, `S107` too many parameters, `S138` function too long, `S1192` duplicated string literals, `S1172` unused function parameter (can change a public signature), any rule that renames public API.

---

## 4. A night, step by step

All times in IST. Servers set `TZ=Asia/Kolkata`; the database stores UTC.

1. Developer runs `sharik submit <repo>`.
2. **Pre-scan** (about 1 minute) shows a checklist. Red items must be fixed. Questions are answered now and saved with the job. No question is asked after the night starts.
3. Developer runs `sharik start <job>` and closes the laptop. **From here, nobody touches anything until the window ends.**
4. **Planner** fetches issues and writes allowlisted ones as `queued` tasks, one per file.
5. A worker **claims** a task with one atomic statement and gets a **ticket**, e.g. `#101`.
6. **Executor** creates a fresh worktree on branch `fix/task-<id>-t101` from the target `main` (or from the task's last pushed commit after a takeover), runs Tirion, runs the diff guard, commits and pushes.
7. CI on the fork runs tests and the SonarQube analysis for that branch.
8. **Verifier** runs the tests locally, waits for the analysis of the pushed commit, then checks:
   - quality gate on the branch is green;
   - each targeted issue (rule + file + line ±3) is no longer reported on the branch.
   - **Pass:** opens a **draft PR** with label `sharik-task-<id>` and an explanation, then marks it ready for review.
   - **Fail, attempt 1:** Tirion gets one repair try with the first 15 lines of the error (back to step 6, same branch).
   - **Fail, attempt 2:** task marked `needs_human` with a reason (`tests_failed`, `gate_failed`, `issue_still_present`, `diff_guard`).
9. Task marked `done`; the worker claims the next one.
10. About every hour the Planner re-checks SonarQube. `main` doesn't change overnight, so this normally finds nothing new; unique keys stop duplicates. It matters only if a second target repo is added to the job.
11. At the end of the window (11 PM to 7 AM) the **Reporter** writes the morning report to Discord and `runs/`.
12. Morning: a human reviews and merges the good PRs. Branch protection on the fork requires the SonarQube check.

---

## 5. Shared task list and tickets

**Decided:** PostgreSQL 16 on VPS 1. Workers connect directly over the Azure virtual network's private IPs (no public port 5432, no separate API). TLS on, one role per worker, strong passwords in `.env`.

```sql
CREATE SEQUENCE ticket_seq;

CREATE TABLE jobs (
  id            bigserial PRIMARY KEY,
  repo          text        NOT NULL,          -- owner/name of the target fork
  window_start  timestamptz NOT NULL,
  window_end    timestamptz NOT NULL,
  budget_usd    numeric(8,2) NOT NULL,
  answers       jsonb       NOT NULL DEFAULT '{}',  -- pre-scan answers, exclusions
  status        text        NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending','running','stopped','finished')),
  stop_reason   text,                          -- 'window_end','budget','manual'
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE tasks (
  id           bigserial PRIMARY KEY,
  job_id       bigint      NOT NULL REFERENCES jobs(id),
  type         text        NOT NULL DEFAULT 'sonar_issue'
               CHECK (type IN ('sonar_issue')),    -- later: 'dependency_update'
  file         text        NOT NULL,
  status       text        NOT NULL DEFAULT 'queued'
               CHECK (status IN ('queued','running','done','skipped','needs_human')),
  step         text
               CHECK (step IN ('fixing','pushed','verifying','pr_open')),
  owner        text,                                -- worker id
  ticket       bigint,                              -- from ticket_seq; newest wins
  alive_until  timestamptz,                         -- lease end, database clock
  branch       text,
  commit       text,
  pr_url       text,
  attempts     int         NOT NULL DEFAULT 0 CHECK (attempts BETWEEN 0 AND 2),
  tokens       int         NOT NULL DEFAULT 0,
  cost_usd     numeric(8,4) NOT NULL DEFAULT 0,
  reason       text,      -- for skipped / needs_human
  error        text,      -- short last error, redacted
  updated_at   timestamptz NOT NULL DEFAULT now(),
  UNIQUE (job_id, file)
);
CREATE INDEX tasks_claimable ON tasks (job_id, status, alive_until);

CREATE TABLE task_issues (
  task_id    bigint NOT NULL REFERENCES tasks(id),
  job_id     bigint NOT NULL REFERENCES jobs(id),
  issue_key  text   NOT NULL,
  rule       text   NOT NULL,
  rule_name  text   NOT NULL,
  message    text   NOT NULL,
  line       int    NOT NULL,
  verified_fixed boolean NOT NULL DEFAULT false,
  UNIQUE (job_id, issue_key)
);

CREATE TABLE workers (
  id         text PRIMARY KEY,         -- 'worker-a', 'worker-b'
  host       text NOT NULL,
  last_seen  timestamptz NOT NULL,
  tirion_ok  boolean NOT NULL DEFAULT false,
  vortex_ok  boolean NOT NULL DEFAULT false
);

CREATE TABLE events (                  -- the night timeline; source for runs/ logs
  id       bigserial PRIMARY KEY,
  job_id   bigint NOT NULL REFERENCES jobs(id),
  task_id  bigint REFERENCES tasks(id),
  worker   text,
  ticket   bigint,
  kind     text NOT NULL,              -- 'claim','takeover','push','gate_pass','fenced',...
  detail   jsonb NOT NULL DEFAULT '{}',
  at       timestamptz NOT NULL DEFAULT now()
);
```

### Task states

```
queued ──claim──► running ──► done
                    │  step: fixing → pushed → verifying → pr_open
                    ├──► skipped       (Tirion replied "SKIP:", or empty diff)
                    ├──► needs_human   (2 attempts used; reason recorded)
                    └──lease expired──► claimable again (status stays running,
                                         next claim gets a higher ticket)
```

### Claim (one atomic statement)

```sql
UPDATE tasks t
SET    owner = $worker, ticket = nextval('ticket_seq'),
       alive_until = now() + interval '45 seconds',
       status = 'running', updated_at = now()
WHERE  t.id = (
  SELECT id FROM tasks
  WHERE  job_id = $job
    AND (status = 'queued' OR (status = 'running' AND alive_until < now()))
  ORDER BY id
  FOR UPDATE SKIP LOCKED
  LIMIT 1)
RETURNING *;
```

### Heartbeat and fenced writes

- Heartbeat every **10 s**: `UPDATE tasks SET alive_until = now() + interval '45 seconds' WHERE id = $id AND ticket = $mine`. It also updates `workers.last_seen`.
- **Every** task write includes `AND ticket = $mine`. **0 rows updated means "fenced"**: the worker logs a `fenced` event, abandons the task and claims a new one.
- Times always come from the database's `now()`, never the worker's clock.
- Before a push or PR, the worker renews the lease (a fenced write). Branch names contain the ticket, so a stale worker can only push to its own old branch, which is harmless. The PR step deduplicates by label (§6).

---

## 6. Failure handling

The most a crash can lose is the one fix Tirion was making at that moment.

| Problem | What happens |
|---|---|
| Worker program crashes | `systemd` restarts it (`Restart=always`); it resumes from the task row's `step` |
| Worker machine dies | Heartbeat stops; after 45 s the lease expires. The other worker claims it with a higher ticket, starts from the last pushed `commit`, and works on a new branch `fix/task-<id>-t<new>` |
| Died at `fixing`, nothing pushed | Redo the task from the last pushed commit (or `main`) |
| Died at `pushed` / `verifying` | Push the same commit to the new branch; go straight to the Verifier |
| Died at `pr_open` | Search PRs by label `sharik-task-<id>`; if one exists, mark done (no duplicate PR) |
| Two PRs for one task (rare race) | Keep the newest ticket's PR; close the other with a comment. The Reporter lists it |
| Old worker wakes up | Its writes update 0 rows; it logs `fenced` and drops the task |
| Tirion stuck | 10-minute limit per run; kill the **whole process group**, then retry |
| Dirty checkout after a crash | Every task uses a fresh `git worktree`, removed after the task |
| Task fails twice | `needs_human` with a reason; listed in the report |
| Model quota / rate limit / network error | Back off (30 s → 60 s → … max 15 min); does **not** use an attempt. Distinguished from code failures by parsing Tirion's JSONL/stderr (quota shows `RESOURCE_EXHAUSTED`), not the exit code alone |
| Quota exhausted for hours | Workers pause; the report says "paused for quota from 3:10 AM to …" |
| Nightly budget reached | Job set to `stopped`, reason `budget`; workers finish the current step and stop; report says when |
| All workers down | Nothing lost; resumes when any worker returns |
| Control server / database down | Workers finish the current step, then retry the connection; data stays on disk. Known limit, stated in the README |

**No human action during the run.** `needs_human` only writes to the report; agents never wait for an answer. Restarts come from `systemd` only. Nobody SSHes in during the 6-hour run.

---

## 7. Tirion: how the Executor calls it (tested Dec 18)

**Test results on Linux (WSL), Tirion v0.5.0:** fixed an unused-variable issue by itself, no permission prompt, **47 s**, **exit code 0**, changed only the target line, **$0.005** (21,586 input / 332 output tokens).

**Headless options** (from `tirion help headless`):

| Option | Use |
|---|---|
| `--prompt @path` | Read the prompt from a file (avoids quoting bugs) |
| `--format jsonl` | Machine-readable event stream on stdout; diagnostics on stderr |
| `--access` / `--access-profile` | What Tirion may do (Allow / Ask / Deny) |
| `--prompt-permission-mode fail-on-ask` | Fail the run instead of hanging if something needs approval |

**Executor call:**

```bash
PROMPT=$(mktemp /tmp/sharik-fix-XXXXXX.txt)
# ... render prompts/fix-issue.txt into "$PROMPT" ...
setsid timeout --kill-after=30s 600 \
  tirion --prompt @"$PROMPT" \
         --format jsonl \
         --prompt-permission-mode fail-on-ask \
         --access <level from tirion help permissions>
```

In Node, spawn with `detached: true` and kill the process group with `process.kill(-pid)` on timeout. Read the exit code **and** the JSONL result.

**After Tirion, before commit (diff guard):**
- `git diff --name-only` must list exactly the task's file. Anything else: reject, `reason = diff_guard`.
- Diff no larger than 30 changed lines.
- Empty diff, or a reply starting with `SKIP:`: task `skipped`, with the reason.

**Permissions file (commit it):** `tirion-settings.toml` in the target workspace: `allow` editing files and running tests; `deny` git push, deleting files, web access. Judges can see exactly what agents may do. The Executor, not Tirion, commits and pushes. See `tirion help permissions` and `tirion help permission-rules`.

**Vortex (SonarQube inside Tirion):** headless runs **silently skip Vortex** unless it was set up. Run `tirion vortex setup` once on every worker; the Pre-scan runs `tirion vortex status`.

**Linux sandbox:** Tirion sandboxes its own shell commands on Linux (namespaces, Landlock, seccomp). Use `mode = "required"` on the VPS. Inside Docker it usually can't work, so use `best_effort` there. Check with `tirion doctor --linux-sandbox`.

**PR watching:** `tirion pr watch --once --json` checks a PR's CI; `--max-retries` lets Tirion fix and retry failing checks. A possible alternative to our own polling loop; it would still not check that the targeted issue is gone, so our check stays.

**Model routing:** Tirion has Main and Cheap model routing (`tirion help decision-model`): cheap model on attempt 1, main model on attempt 2.

### Fix prompt template (`prompts/fix-issue.txt`)

```
Fix SonarQube issues in one file.

File: {file_path}
Issues:
{for each issue}
- Rule {rule_key} - {rule_name}, line {line}: {sonar_message}
{end}

Rules:
- Change only {file_path}. Do not edit other files.
- Make the smallest change that fixes these issues.
- Do not refactor, rename or reformat anything else.
- Do not explore the rest of the repository.
- Run only the tests related to this file: {test_command}
- If a fix is unsafe or unclear, or a line does not have this issue,
  leave that issue alone. If you change nothing at all, reply exactly:
  SKIP: <reason>
```

Repair addition (attempt 2):

```
Your previous fix failed:
{first 15 lines of the error}
Fix it with the smallest change.
```

Always pass the **real rule name and message from SonarQube**, never only a rule key.

---

## 8. Verifier: how it decides

1. **Tests:** run the target repo's test command in the worktree, **with an environment stripped of our secrets** (no GitHub, SonarQube, model or Discord keys).
2. **Wait for the right analysis:** poll `api/project_analyses/search?project=<key>&branch=<branch>` until an analysis with `revision = <pushed SHA>` exists (check `api/ce/activity` for failed tasks). Timeout 15 minutes, then a retryable error that does not use an attempt.
3. **Gate:** `api/qualitygates/project_status?projectKey=<key>&branch=<branch>` must be `OK`.
4. **Issue gone:** `api/issues/search` on that branch, filtered by component and rule, unresolved. For each `task_issues` row, there must be no open issue with the same rule within ±3 lines. Set `verified_fixed = true`.
5. **No new issues** in the file compared with `main`.
6. Pass: create the draft PR (§10), label `sharik-task-<id>`, then mark it ready.

The new-code definition for fix branches must compare against `main` (reference branch). Check this in the 3-branch timing test (§11).

**Optional, only if the 1-hour test shows CI is the bottleneck:** a separate `verifying` queue, so a worker starts its next fix while CI runs. Not in the first build.

---

## 9. Models and cost

| Use | Model | Why |
|---|---|---|
| Building the project | Tirion (main tool); Claude Code and Gemini as helpers, **listed in the README** | The rules require Tirion as the main tool and other AI tools listed |
| Agents on the servers | Gemini via API key, through Tirion | Works headless |
| Free alternative | Ollama / LM Studio (allowed by the rules) | Too slow on 4 GB VPSs; fallback only |

**Free tier lesson (Dec 18):** `gemini-4-neon` has a free-tier limit of **0**. Use a model with free quota (we used **Gemini 3.1 Flash Lite**). Check limits at aistudio.google.com/rate-limit. Before the 6-hour run, turn on billing with a **spending cap**, because free daily limits will likely run out.

**Token savings:**

1. AI only in the Executor (Tirion); everything else is plain code.
2. Small fix prompts: rule, file, lines; no repo exploration.
3. Fresh Tirion session per task.
4. Group allowlisted issues in the same file into one task (max 5).
5. Cheap model on attempt 1; main model on attempt 2.
6. At most 2 attempts, with only 15 lines of error.
7. A rule that ends in `needs_human` 3 times in a night is paused for the rest of the night.
8. Track tokens and cost per task; nightly budget cap on the job.

Every fix still goes through Tirion, even ones a linter could fix.

---

## 10. GitHub setup

**Our repo (SHARIK-LAYLA):**
- [ ] **Move to a standard SHA-1 repo.** The current one is SHA-256, which caused errors and may break SonarQube's scanner or Actions checkout. Carry over the `LICENSE`.
- [ ] Public, open-source license (`LICENSE` present), README, no secrets.
- [ ] Branch protection on `main`: PR required, SonarQube check required, 0 approvals (solo: you cannot approve your own PR).
- [ ] Auto-delete branches after merge; push protection and secret scanning on.

**Target fork (the code the agents fix):**
- [ ] **Enable Actions on the fork** (GitHub disables them on forks by default); CI runs tests + SonarQube analysis on `fix/**` pushes and PRs.
- [ ] **Branch protection on the fork's `main`: PR required, SonarQube check required.** This makes the "Best" level real.
- [ ] **PR base set explicitly to our fork** (`gh pr create --repo <our-fork> --base main`). GitHub defaults to the upstream project, which would spam real maintainers.
- [ ] Label `sharik-task-<id>` on every PR, created by the Verifier.

**Agent identity and tokens:**
- [ ] Fine-grained token: only the target fork, Contents write + Pull requests write.
- [ ] Push through `GH_TOKEN` / a credential helper, **never** `https://<token>@github.com/...` (it leaks into logs).
- [ ] Commits by a clear identity, e.g. `night-shift-bot`.
- [ ] Pace PR creation (at most 1 per worker per minute).

### PR explanation template

```
## Fixes SonarQube issues in `<file>`
- <rule> <rule_name> (line <n>) — <link to the issue in SonarQube>

**What changed:** <diff summary>
**Why it's safe:** allowlisted rule; one file; <n> lines changed; no public API change
**Checks:** tests ✅ · quality gate ✅ · issue gone on branch ✅
**Risk:** low · Attempts: <1|2> · Worker: <id> · Ticket: #<n>
Built by Tirion, run by Omega. Needs a human review before merge.
```

---

## 11. SonarQube setup

One SonarQube Cloud organization, **two kinds of project**:

| Project | Purpose |
|---|---|
| `SHARIK-LAYLA` (our code) | Qualifying: **the event's gate**, unchanged, green on `main` |
| Target repo(s) (code the agents fix) | Issues list; branch analysis + gate on every fix branch |

- [ ] You are an admin of the organization.
- [ ] Our project uses the event's quality gate. **Never change or weaken it.** Read its conditions (often 80% coverage on new code) and meet them.
- [ ] Test coverage (`npm run coverage`, lcov) connected to the scanner (`sonar.javascript.lcov.reportPaths=coverage/lcov.info`) from Day 1.
- [ ] Note whether the gate ignores coverage and duplication on small changes (under 20 new lines). Only check; don't change it.
- [ ] Target project: fix branches use `main` as the reference branch for new code.
- [ ] One read-only agent token (Browse permission) in `.env` on each worker.
- [ ] Time a branch analysis end to end with 3 test branches.

---

## 12. Infrastructure

| Machine | Runs | From |
|---|---|---|
| VPS 1 | Control (Pre-scan, Planner, Reporter) + PostgreSQL + **Worker B** | Azure for Students (no card, $100 credit) |
| VPS 2 | **Worker A** only (switched off in the demo) | The same Azure for Students account (two small VMs fit in the $100 credit for a week) |

Ubuntu, about 2 CPUs / 4 GB RAM each, Central India. Both VMs sit in **one Azure virtual network**; PostgreSQL listens only on VM 1's private IP, and the network security group allows port 5432 only from VM 2. (Tailscale is needed only if the machines end up on different accounts.) Set a billing alert. Stop the VMs after the hackathon. Azure auto-shutdown off.

**Docker:**
- Local development: `docker compose up` runs PostgreSQL + control + Worker A + Worker B on one laptop; `docker stop worker-a` tests takeover.
- Judges' quickstart: the same Compose file.
- On the VPS, workers run **directly on the host** under `systemd` so Tirion's sandbox can be `required`.

Each worker needs: Node 22.18+, Omega, Tirion (with `~/.local/bin` on PATH), Vortex set up, Git, `TZ=Asia/Kolkata`, and a `.env` (mode 600) with the model key, GitHub token, SonarQube token and database URL. Keys are never baked into images or committed.

---

## 13. Logging and the 6-hour proof

- Every step writes an `events` row and a JSON log line with a timestamp, worker, ticket and task.
- Heartbeat line in the log every 5 minutes; start and end lines; a summary.
- The Reporter exports the night to `runs/<date>/` (`timeline.md`, `events.jsonl`, `report.md`) and commits it.
- **Redaction:** the logger masks anything that looks like a token, key, webhook URL or `user:pass@` URL before writing. The Discord webhook URL is a secret.
- PR timestamps on GitHub back up the log.

---

## 14. Running 6+ hours

- **6 hours in a row, untouched.** No answering questions, no SSH, no manual restarts. The 11 PM–7 AM window (8 hours) leaves margin.
- **Enough work:** ~8–12 min per task; two workers do ~10–15 per hour, so the night needs **60–90+ safe issues** (fewer tasks, since issues are grouped by file). Use a large target repo, or 2–3 repos in one job.
- **Pacing:** maximum tasks per hour per worker.
- **Machines that stay up:** VPS, not laptops, started by `systemd`, never in an open SSH session.
- **Chaos mode:** `scripts/kill-worker.sh` (run by a `systemd` timer, not a person) kills a random worker process about once an hour; the log shows real takeovers. Test once that it isn't counted as human touching, and describe it in the README.
- **1-hour test run first** to measure tasks per hour, CI time, requests and cost.

---

## 15. Tech stack

| Layer | Choice |
|---|---|
| Language | JavaScript (ESM) with JSDoc types and `// @ts-check`, Node.js 22.18+ (kept from the working `phase-1` Omega scaffold; no TypeScript build this week) |
| Agents | Omega: `@future-agi/omega-core`, `@future-agi/omega-sdk`, `@future-agi/omega-memory` (**never** the `@omega` scope) |
| Code fixes | Tirion CLI (`tirion --prompt`) |
| Quality gate | SonarQube Cloud (+ Vortex in Tirion) |
| Task list | PostgreSQL 16 on a private network |
| Code hosting | GitHub, branch + draft PR per task |
| Tests | Node's built-in test runner (`node --test`, lcov coverage), as on `phase-1` |
| Report | Discord webhook + Markdown in `runs/` |
| Packaging | Docker Compose (local + judges); `systemd` on VPS |
| Package manager | npm, one package (no monorepo) |

Not this week: dashboard UI, laptop worker, capability tags, hash-chained logs, dependency updates (the `type` column leaves room for them), separate verify queue (unless the test run demands it).

---

## 16. Repository layout

```
SHARIK-LAYLA/
├── src/
│   ├── agents/         # existing greeter from phase-1
│   ├── control/        # Pre-scan, Planner, Reporter
│   ├── worker/         # Executor + Verifier, heartbeat, claim loop, diff guard
│   ├── client/         # CLI: submit, start, status, report
│   ├── sandbox/        # Omega sandbox provider (Windows dev only)
│   └── shared/         # config, logger with redaction, db (claim/fenced
│                       # writes), SonarQube client, GitHub client
├── test/               # node:test suites + fixtures (fake tirion, sample JSONL)
├── db/
│   └── migrations/     # SQL from §5
├── prompts/
│   └── fix-issue.txt   # Tirion fix prompt template
├── config/
│   └── rules.json      # safe-rule allowlist / denylist
├── scripts/
│   ├── kill-worker.sh  # pull-the-plug / chaos mode
│   └── soak-run.sh     # 6-hour run launcher
├── deploy/
│   └── systemd/        # sharik-control.service, sharik-worker.service, chaos timer
├── runs/               # night logs, timelines, morning reports (committed)
├── docs/
│   └── ARCHITECTURE.md # this file
├── tirion-settings.toml
├── docker-compose.yml
├── sonar-project.properties
├── .github/workflows/  # tests + coverage + SonarQube analysis
├── .env.example
├── .gitignore          # node_modules, .env, .omega, coverage (NOT runs/)
├── LICENSE
└── README.md           # what agents do, how to run, "Try it in 5 minutes",
                        # other AI tools used, known limits
```

---

## 17. Winning extras

| Extra | Why |
|---|---|
| **Judge quickstart:** one command to start, one to kill a worker (or just close its terminal), a ready messy repo | Judges run the pull-the-plug test themselves on finalists |
| **PR explanations** (§10 template) | Trust (20 points) |
| **Before/after numbers:** "63 safe issues found · 49 verified fixed on branches · 14 PRs ready" | Tirion + SonarQube (25), working together (20) |
| **A real rejection on screen:** SonarQube fails a fix, Tirion repairs it, then it passes. Use a real case from the run, e.g. a rule type the 1-hour test showed Tirion often gets wrong the first time. Never plant one | "Best" loop; staged demos are disqualified |
| **Chaos mode during the real run** | Omega (25) |
| **Readable night timeline** | Omega (25), report bonus |
| **Honest, fun morning report** with failures and takeovers up front | Best Morning Report bonus |

**Free:** registered team members star the Omega repo (ask them; it costs them one click); posts on X **and** LinkedIn saying it's for the Night Shift hackathon, tagging @SonarSource, @FutureAGI_, @WeMakeDevs (LinkedIn: Sonar, Future AGI, WeMakeDevs pages) before the deadline; record Tirion sessions while building; detailed feedback form (include the Omega Windows limitation and the Vortex headless behaviour).

**Optional:** after the morning merges, re-analyse the fork's `main` and add "SonarQube issues on main: 63 → 49" to the README.

### Morning report example

```
☀️ Good morning! While you slept (11:00 PM – 7:00 AM IST):
✅ 14 files fixed — 14 draft PRs ready for review (22 issues verified gone)
🙋 2 need you — tests broke after 2 tries (details below)
⏭️ 3 skipped — Tirion said the fix wasn't safe
💥 3:12 AM Worker A went offline — Worker B took over task #42 at 3:13 AM
⏸️ 4:05–4:20 AM paused: model quota
📉 Safe issues: 63 found · 49 verified fixed on branches · quality gate: passed
💰 280 requests (~$2.40), budget $5.00
```

---

## 18. Team

**Karthik is building this alone.** Teammates listed on the team are credited only if they're registered on the WeMakeDevs site; the README says who built what.

| Who | Does |
|---|---|
| Karthik | Everything: runs every Tirion prompt, sets up GitHub, SonarQube and Azure, records the demo, submits |
| Claude Code | Planning, Tirion prompts, PR review against this doc, debugging logs, final rules audit. Writes no app code; listed in the README as a helper tool |

**Workflow for every piece:** branch from `main` → Tirion (plan first, then build) → `npm test` → PR → SonarQube green → Claude Code review → merge. Never commit `.env`. Never force-push.

**Solo branch protection:** GitHub doesn't let you approve your own PR, so required approvals = **0**. Keep "PR required" and "SonarQube check required"; that's what the "Best" level needs.

### Cut for solo (not this week)

Discord (report goes to `runs/` and the README only) · Oracle backup worker · separate verify queue · Docker images for workers (Compose runs only PostgreSQL; judges' quickstart uses `npm` scripts) · fancy client CLI (npm scripts: `submit`, `start`, `status`, `report`) · Tailscale (both VMs on one Azure account and one virtual network, so they talk over private IPs).

Kept, because they carry the points: two workers with takeover, atomic claims and fencing, issue-gone check, diff guard, chaos timer, the 6-hour log, honest morning report.

---

## 19. Build plan (solo)

Each block is one Tirion prompt from `docs/tirion-build-prompts.md`. If a block runs over by more than 2 hours, ask Claude Code what to cut, rather than skipping sleep.

### Day 1 — Sat Dec 19 (today)
- [ ] **Revoke the SonarQube token** that was in `.env.example`; make a new one
- [ ] Registered on WeMakeDevs; star the Omega repo
- [ ] Step 0: new SHA-1 repo, settings, SonarQube import
- [ ] Fork `moment/moment`, import to SonarQube Cloud, set JS profile to "Sonar way extended", re-analyse; branch protection on; check the PR base is your fork, never `moment/moment`
- [ ] `tirion vortex setup`, `tirion doctor --linux-sandbox` in WSL; capture one real `tirion --format jsonl` run to `test/fixtures/tirion-sample.jsonl`
- [ ] Prompt 1 (foundation)
- [ ] Prompt 2 (task list) if time allows; otherwise first thing Sunday

### Day 2 — Sun Dec 20
- [ ] Prompt 2 (if not done), Prompt 3 (Planner), Prompt 4 (Executor)
- [ ] Azure: 2 small Ubuntu VMs (B2s-class) in one virtual network, Central India; auto-shutdown off; billing alert. VM 1 = control + PostgreSQL + Worker B, VM 2 = Worker A

### Day 3 — Mon Dec 21
- [ ] Prompt 5 (Verifier), Prompt 6 (worker loop + pull-the-plug test)
- [ ] Reporter + chaos timer + systemd units (Prompt 7, written on Monday from what Prompts 1–6 produced)
- [ ] Deploy to both VMs; **1-hour test run**; measure rate, CI time, cost
- [ ] Gemini billing on, with a spending cap
- [ ] **11 PM: first real 6-hour run (attempt 1).** Don't touch it

### Day 4 — Tue Dec 22
- [ ] Read the log with Claude Code; fix what broke
- [ ] Afternoon: record the demo segments during a **separate, real, short run**: pull-the-plug (close the terminal, restart) and switching off VM 2. Never do this during the 6-hour run: switching a machine off by hand counts as touching it
- [ ] README (what agents do, how to run, AI tools used, known limits, how resume works)
- [ ] **11 PM: final 6-hour run (attempt 2), only if attempt 1 failed or was weak.** Ends Wed 7 AM

### Day 5 — Wed Dec 23
- [ ] Morning report from the best run into `runs/`; before/after numbers in the README
- [ ] Edit the video (cut for time only; no staging), 2:50 max
- [ ] X + LinkedIn posts, feedback form
- [ ] **Freeze `main` at noon**; final rules audit with Claude Code
- [ ] Submit by 6 PM IST (hard deadline 11:59 PM)

### Demo script (3:00)

| Time | Show |
|---|---|
| 0:00–0:30 | The problem; Tirion building the project with SonarQube checks |
| 0:30–0:45 | Pre-scan checklist |
| 0:45–1:15 | Agents fixing issues; draft PRs appearing; a real SonarQube rejection repaired by Tirion |
| 1:15–2:00 | **Switch off VPS 2 (Worker A)**; Worker B on VPS 1 takes over the task with a new ticket (recorded in a separate real run, not the 6-hour run) |
| 2:00–2:40 | Morning report and the 6-hour log |
| 2:40–3:00 | Green event gate on our `main`; a PR on the fork waiting for human approval behind the required SonarQube check |

---

## 20. Open decisions

- [x] Target repo: Moment.js with "Sonar way extended" (confirm the real issue count after import)
- [ ] VPS provider and sizes; second VPS or the Oracle backup?
- [ ] Gemini model for the overnight run, and the spending cap
- [ ] Verifier: own polling loop (default) or `tirion pr watch` plus our issue-gone check?
- [ ] Exact `--access` level and `tirion-settings.toml` rules
- [ ] Does the event gate ignore coverage on small changes? (check only)
- [ ] Is a `systemd` chaos timer clearly "unattended" to judges? (ask on the WeMakeDevs Discord if unsure)

Decided since v1: PostgreSQL on a private network; solo build; one task per file; 2 attempts; progress lives in the task row.

---

## 21. Known limits (state honestly in the README)

- Control server and database are a single point of failure; workers pause, nothing is lost.
- At-least-once execution: a step in flight during a crash may run again; fenced writes and PR lookup by label prevent duplicate outcomes. A rare race can open two PRs for one task; the older one is closed automatically.
- AI output varies: a repaired fix may differ from the first attempt; the Verifier judges whatever comes out.
- "Verified fixed" means SonarQube no longer reports the issue on the fix branch; the count on `main` drops only after humans merge.
- Omega cannot run commands on plain Windows; workers run on Linux.

---

## 22. Path to 100: every point mapped to proof

Judges score what they can **see**. For each line below, the proof must exist and be easy to find (README section, link, or video timestamp). Every item is checked off in the final audit (Wed morning).

### Tirion + SonarQube — 25 (Sonar)

| Judge's question | Our proof | Where they see it | Owner |
|---|---|---|---|
| Was the project really built with Tirion? | Every feature built in Tirion sessions (plan, then build); sessions recorded; each PR in our repo notes the Tirion session | `docs/build-log.md`, PR descriptions, video 0:00–0:30 | Karthik |
| Did SonarQube find and fix real issues in **our own** code? | Issues raised during the week and fixed by Tirion, visible in SonarQube's history; **zero `NOSONAR` / suppressed issues** | SonarQube project activity, linked from README | Karthik |
| Is the event gate green on real code? | Gate unchanged, green on `main`, real coverage from `node --test` | SonarQube badge in README | Karthik |
| Is Tirion's SonarQube side used? | Vortex set up on every worker; Pre-scan checks it | Pre-scan output, video 0:30–0:45 | Karthik |

### Omega — 25 (Future AGI)

| Judge's question | Our proof | Where they see it | Owner |
|---|---|---|---|
| Clear roles handing work to each other? | 5 named agents; every handoff is an event (`planner → executor → verifier → reporter`) | `runs/<date>/timeline.md`, README diagram | Karthik |
| Progress saved properly? | Omega crash-safe workflow (recipe 39) + `step` in the task row | Code + README "How resume works" | Karthik |
| No finished work repeated after restart? | Report line **"Duplicate work after restarts: 0"**, computed from events (no task fixed twice, no duplicate PRs) | Morning report, video 1:15–2:00 | Karthik |
| Long unattended run, readable log? | 8-hour window, ≥6 h in a row, chaos takeovers, heartbeat lines, plain-English timeline | `runs/` | Karthik |

### Tools working together — 20 (Sonar + Future AGI), also the tie-break

| Judge's question | Our proof | Where they see it | Owner |
|---|---|---|---|
| Does every change go through Tirion? | The Executor is the only code path that edits code; `tirion-settings.toml` denies Tirion pushing, so the Verifier gates every push into a PR | Code, permissions file | Karthik |
| Is nothing merged until SonarQube passes it? | Required SonarQube check on the fork's `main`; screenshot of a blocked merge | README, video 2:40–3:00 | Karthik |
| Does SonarQube feedback flow back into Tirion? | A **real** rejection → repair → pass, with the gate result passed into the repair prompt | Timeline + PR history, video 0:45–1:15 | Karthik |

### Would a real team leave this running? — 20 (WeMakeDevs)

| Judge's question | Our proof | Where they see it | Owner |
|---|---|---|---|
| Is it safe? | Rule allowlist, one file per task, diff guard, permissions file, draft PRs, human merge | README "Safety", `config/rules.json` | Karthik |
| Can I trust a PR? | PR template: issue link, why safe, tests + gate + issue-gone ✅ | Any PR on the fork | Karthik |
| Does it control cost? | Budget cap, cost per task, stops cleanly | Morning report | Karthik |
| Can I run it myself? | Quickstart works **first try on a brand-new machine** | README "Try it in 5 minutes" | Karthik |
| Is it honest? | Failures, skips, pauses and takeovers listed first; known limits in README | Morning report, README | Karthik |

### Demo — 10 (WeMakeDevs)

- [ ] 2:50 or less (never over 3:00), captions, readable font size
- [ ] Shows Tirion building, both tools, agents working, pull-the-plug, a machine switched off
- [ ] Real, unedited segments with timestamps visible; nothing staged

### What usually costs points (and our guard)

| Risk | Guard |
|---|---|
| Quickstart fails on a judge's machine | Day 4: run it on a brand-new VM following only the README, copying commands exactly |
| The 6-hour run dies at hour 5 | 1-hour test on Day 2; spare Day 4 night for a rerun |
| Gate turns red on `main` on submission day | **Freeze `main` on Wed noon**; only README changes after that, through PRs |
| Video over 3:00 or unclear | Script timed; one friend who has never seen the project watches it cold |
| A secret lands in the public repo or `runs/` | Push protection, redaction, a `gitleaks` scan before submit |
| PRs sent to the upstream project | Explicit `--repo` and `--base`; Pre-scan checks the fork |
| A rule item missed (license, AI tools list, registrations, posts) | §1 checklist, ticked by you and again in the Claude Code audit |
| Code written by other AI tools counts against "built with Tirion" | Tirion writes the code; other tools (Claude Code) only for planning and review, listed in README |

### Final audit (Wed morning)
You and Claude Code score the project against the five tables above **as a judge would**, using only what is in the repo, README and video. Any line scored below full is fixed before the noon freeze.
