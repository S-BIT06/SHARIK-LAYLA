# SHARIK - LAYLA
Distributed overnight coding agent system powered by Future AGI's Omega and Sonar's Tirion. 
• 
Hand off boring dev tasks before bed and wake up to clean, Sonar-verified code. A crash-resilient, multi-node AI agent cluster built with Omega & Tirion for the Night Shift Hackathon.

## The agent team

The team currently has one agent, built on [Omega](https://github.com/future-agi/omega):

- **night-shift-greeter** (`src/agents/nightShiftAgent.js`) runs as a governed Omega agent process
  (`harness.defineAgentProcess`) and writes a timestamped `hello night shift` log to `runs/`.

The Omega harness keeps its process table, memory log and promotion ledger in `.omega/night-shift`.

## Requirements

- Node.js 22.18.0 or later (the Omega packages require it)
- npm

Dependencies come only from the `@future-agi` scope on npm: `@future-agi/omega-core`,
`@future-agi/omega-sdk` and `@future-agi/omega-memory`. Do not install packages from the `@omega` scope.

## Setup

```sh
git clone <this repository>
cd SHARIK-LAYLA
npm install
cp .env.example .env   # PowerShell: Copy-Item .env.example .env
```

Edit `.env` if you want the logs or harness state somewhere else. `.env` is optional and is never committed.

## Run

```sh
npm start
```

Each run writes a new file such as `runs/night-shift-2026-12-17T23-45-06.789Z.log` containing:

```
[2026-12-17T23:45:06.789Z] hello night shift
```

## Test and coverage

```sh
npm test
npm run coverage   # writes coverage/lcov.info for SonarQube
```

## SonarQube

`sonar-project.properties` sets the sources (`src`), tests (`test`), exclusions and the LCOV report path.
Run `npm run coverage` before the scanner so the quality gate sees test coverage.

## Windows note

Omega 1.4.2's built-in local sandbox fsyncs a directory when it creates a workspace, and Windows
refuses that with `EPERM`. On Windows the harness therefore uses `WorkspaceOnlyProvider`
(`src/sandbox/workspaceOnlyProvider.js`), which creates workspace folders under `.omega/night-shift/workspaces`
but refuses governed commands (`ctx.exec`, `ctx.verify`, `ctx.artifacts.store`). Other platforms use Omega's
`local` sandbox. Agents that need governed commands on Windows should run under WSL.
