# Checkers: a ForgeCycle demo project

A small two-player checkers game for the browser, and a ready-made demo of
[ForgeCycle](https://github.com/forgecycle/forgecycle). The game is
deliberately incomplete: [`plans/full-rules.md`](plans/full-rules.md) and
[`plans/move-history.md`](plans/move-history.md) are the next features,
waiting to be built by ForgeCycle's Decomposer, Planner, Builder, and
Reviewer.

## Play it

Open `index.html` in a browser. There is nothing to install, build, or
serve.

## How to play

Two players share one screen. Dark moves first. Click one of your pieces to
select it, then click the square to move it to. A piece moves one square
diagonally forward, or jumps an opponent's piece diagonally forward onto the
empty square behind it, removing that piece.

What is missing on purpose: kings, multi-jump captures, a capture rule, and
an end of the game. A player left without a move is simply stuck. That is
the feature plan.

## Run the tests

```bash
node --test tests/
```

The rules live in `src/engine.js` and are tested with Node's built-in test
runner (Node 22 or later; no npm, no packages). The page in `src/ui.js` only
draws the board and calls the engine.

## The ForgeCycle demo

ForgeCycle runs real agent CLIs: here Codex or Claude Code. Every run below
calls paid models.

### Set up the project

Run the setup script from the repository root:

```bash
./initialize-project.sh
```

It does two things:

1. Asks whether to use Codex or Claude Code, and copies
   [`.forgecycle/config.codex.json`](.forgecycle/config.codex.json) or
   [`.forgecycle/config.claude.json`](.forgecycle/config.claude.json) to
   `.forgecycle/config.json`, the file ForgeCycle reads. `config.json` is
   Git-ignored, so each person picks their own agent. Edit the `config.codex.json`
   or `config.claude.json` file to change the shared settings, then run the
   script again to apply it; it asks before replacing a different
   `config.json`.
2. Downloads the right `forgecycle` binary for your machine (Linux or macOS,
   Intel or ARM) into the repository root, checked against the release's
   checksums.

You can skip the questions: `./initialize-project.sh claude`, or
`./initialize-project.sh codex v0.4.4` to also pick a release. To switch
agents later, run the script again. Make sure the CLI you chose (`codex` or
`claude`) is installed and signed in.

### Try a ForgeCycle build that is not released yet

Demos 3 and 4, the task workflow, and the rules review step need a
ForgeCycle build with custom workflows, which is not in a release yet.
Build it from a ForgeCycle checkout, then install that binary instead of a
download:

```bash
(cd ../forgecycle && make build-go)
FORGECYCLE_BINARY=../forgecycle/.build/forgecycle ./initialize-project.sh codex
./forgecycle init skill --force
```

`init skill --force` installs the agent skill that matches that build.

### Install and update ForgeCycle

The `forgecycle` binary must sit in the root directory of this repository
(next to `README.md`), because every command in this section is run as
`./forgecycle` from there. `initialize-project.sh` puts it there. The agent
skill is installed at the repository root too.

To update the binary to the latest release:

```bash
./forgecycle update
```

`update --check` only prints the current and latest versions, and
`update vX.Y.Z` installs a specific release. Because the binary is
project-local, this updates the version pinned for this project. When the
binary sits at the repository root, `update` then runs `init skill`, but it
keeps a skill copy that differs from the new one and only warns about it.

To replace the agent skill in `.claude/skills/forgecycle` and
`.agents/skills/forgecycle` with the copy that matches the binary (local
edits to the skill are lost):

```bash
./forgecycle init skill --force
```

### Check the setup

```bash
./forgecycle doctor
```

It should end with `Preflight passed`, and name the task workflow:
`task runs follow the task workflow workflows/task/workflow.yaml`.

### How this project is configured

The shared settings live in `.forgecycle/config.codex.json` and
`.forgecycle/config.claude.json`, which differ only in their agents:

- **A task workflow.** `task.workflow` points every task run at
  [`workflows/task/workflow.yaml`](workflows/task/workflow.yaml): the usual
  plan, build, and review, then a **rules review** step whose instructions,
  in [`workflows/task/rules-review.md`](workflows/task/rules-review.md),
  check the change against the rules of checkers. `task status` and the
  dashboard name the step a run is at, such as `reviewing at step
  rules_review`. Remove `task` from the configuration to go back to
  ForgeCycle's built-in loop.
- **A gate.** `review.gates` names the engine tests, `node --test tests/`.
  When a plan requires that command, ForgeCycle runs it itself before each
  review, and the reviewer reports its result.
- **Roles for custom workflows.** Each policy's `roles` map gives the
  `writer` and `checker` roles of demo 4 their candidates: the policy's
  builders and reviewers.

### Demo 1: one task run

[`tasks/highlight-moves.md`](tasks/highlight-moves.md) is a small task that
fits one run: highlight where the selected piece can move. It pauses for your
approval after the plan and again before it finishes.

```bash
./forgecycle task run tasks/highlight-moves.md --auto-resume
```

Watch Planner plan it, approve the plan (`./forgecycle task approve
<task-run-id>`), then watch Builder implement it, Reviewer review it, and
the rules reviewer check it before the final approval. The work lands on a
`forgecycle/task/<task-run-id>` branch. Merging it is up to you.

### Demo 2: a roadmap from a feature plan

[`plans/full-rules.md`](plans/full-rules.md) and
[`plans/move-history.md`](plans/move-history.md) are each too large for one
run. Pick one. First let the Decomposer split it into ordered tasks and list
the decisions only a person can make:

```bash
./forgecycle roadmap decompose plans/full-rules.md
```

Both plans leave questions open on purpose, so `decisions.md` has real
questions to answer. The full rules plan leaves the rule variants open (is
capturing mandatory, how far kings move, whether games can be drawn,
whether a multi-jump can stop partway or ends when a piece is crowned, how
a multi-jump is played). The move history plan leaves the notation, how far
undo reaches, and what a move made while reviewing a past position does. Answer each one after its
`Answer:` line, then run the whole roadmap unattended:

```bash
./forgecycle roadmap run tasks/<generated-dir> --auto-resume
```

Each task runs as its own task run on a base that contains the earlier
tasks' work. When the last one is done, review and merge one branch:

```bash
git merge --ff-only forgecycle/roadmap/<roadmap-run-id>
```

Every task run in the roadmap follows the project's task workflow, rules
review included.

### Demo 3: the bundled software workflow

ForgeCycle ships a `software` workflow that plans, builds, and reviews a
task the way a task run does, and stops at the approval checkpoints you
ask for:

```bash
./forgecycle workflow run software --input task=tasks/highlight-moves.md --approval plan-and-final
```

It stops after the plan and before the end; record each decision with
`./forgecycle workflow decide <id> approve` (or `reject --note FILE`).
`./forgecycle workflow status <id>` shows where a run is. The work lands on
a `forgecycle/workflow/<id>` branch.

### Demo 4: a custom workflow that writes no code

[`workflows/rules-guide/workflow.yaml`](workflows/rules-guide/workflow.yaml)
has a writer draft a players' guide to the rules, a checker compare it with
the engine, and you approve it:

```bash
./forgecycle workflow run workflows/rules-guide/workflow.yaml --input brief=workflows/rules-guide/brief.md
```

The run stops at the `approve` step: read `decision.md` in the run
directory, then `./forgecycle workflow decide <id> publish`, or `revise
--note notes.md` to send it back. The finished guide is the run's
`result.md`.

### Watch it all

`./forgecycle serve --open --listen 0.0.0.0` shows every run as it happens:
task runs with each turn's step, roadmap runs, and workflow runs.
