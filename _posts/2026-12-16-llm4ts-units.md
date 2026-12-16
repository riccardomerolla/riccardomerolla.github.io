---
layout: post
title: "llm4ts units: one command, one verified change"
description: "A coding harness plans the work. llm4ts unit does one small change and returns a verdict: frozen tests, gates, review, a judge, and an exit code."
tags: [typescript, effect, llm, agents]
---

Claude Code, agy, and pi already plan the work and talk to you. A sub-agent hands back a transcript. Since [llm4ts 4.26.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.26.0) there is a smaller thing to call.

```bash
llm4ts unit --brief brief.json --json
```

One command. A `code` brief gets red tests frozen by hash, a coding pass, the gates, the review lenses, and a judge, then an exit code. `0` means accepted. `--json` prints the result, and the same JSON is written to `.llm4ts/units/<id>/result.json`. Over MCP the call is `start_unit`.

llm4ts is an MIT, Effect-native TypeScript toolkit. The [August post]({% post_url 2026-08-06-introducing-llm4ts %}) is the library, and the [shell post from 1 December]({% post_url 2026-12-01-whats-new-in-llm4ts %}) is `implement`, `epic-stories`, and `watch`. Those bring a plan of their own. [ADR 0066](https://github.com/riccardomerolla/llm4ts/blob/v4.26.0/docs/adr/0066-units-for-an-outer-harness.md) is the split when the harness already has one: it plans, it brings the checkout, and llm4ts keeps no queue.

The releases in between tightened the epic loop: smaller stories, a supervisor, releasing a frozen test that is wrong, and a watch on slow turns.

## A brief is the whole assignment

A `code` brief names a goal, acceptance criteria, and the paths it owns. The unit writes one tagged test per criterion (`[multiply#1]` for the first criterion of a unit called `multiply`). A reviewer reads those tests, then each file is frozen by a hash of its contents. A `fix` brief skips that red phase. It names findings, a failing command, or both, plus owned paths, and then it codes.

A `review` brief names one commit, or a `from..to` range. It reads commits only, so commit the work first. An `explore` brief asks a question and answers with files and lines that exist. Both write nothing, sit on read-only seats, take no writer lock, and run beside a writer. A harness that cannot enforce read-only is refused (`UnitSeatNotReadOnly`). Explore may read a tree that is changing.

```json
{
  "kind": "code",
  "id": "multiply",
  "goal": "Add a multiply function to calc.mjs",
  "acceptance": ["multiply(3, 4) returns 12"],
  "owned": ["calc.mjs", "calc.test.mjs"],
  "gates": [["node", "--test"]],
  "coder": "claude"
}
```

`gates` is a list of argv lists. With no gate command and no `pack`, a `code` or `fix` unit is refused before any agent starts (`UnitGatesMissing`); a `test` command counts as a gate. `coder`, when the brief sets it, is forwarded as `LLM4TS_CODER`.

```bash
llm4ts unit --brief brief.json --json --repo ../app-wt-multiply
```

The unit runs in that checkout. No worktree, no branch. One writing unit per checkout, so each writer in a wave gets its own git worktree. A new writing unit refuses a dirty tree (`UnitCheckoutDirty`): stray changes would land in its commit. `handBack` defaults to `commit`, one commit after the judge passes, on the branch the checkout already had. `"handBack": "dirty"` lists the files and leaves them uncommitted. Anything short of `accepted` commits nothing, and a resume finds that work still in the tree. The freeze is a hash in the unit's state, so a dirty hand-back still holds the tests.

## What the loop checks

State is saved after every phase at `.llm4ts/units/<id>/state.json`: red tests, then code, then the judge, then one commit. A `fix` brief starts at code. The coding pass is `implementPlanFlow` with its own commit turned off, so the unit commits once. After each round the change is held to four checks:

- The brief's gate commands, and its test command when it names one.
- A perimeter check: the diff may only touch the `owned` paths and the frozen test files.
- The frozen-test hashes.
- An oracle guard: no deleted test file, no new skip or focus marker, and no drop in the number of passing tests.

With no pack the lenses are adversarial, code-functionality, readability, and test. The judge scores `meets`, `scope`, and `quality`. `meets` blocks below its maximum; the other two block only at zero. A pack can replace the gates, the lenses, and the dimensions.

Still red after the fix rounds (three by default), the verdict is `question`. The result carries a `cause` (`gates`, `judge`, or `timeout`), the question, the options, and the evidence.

```bash
llm4ts unit --brief brief.json --answer answer.txt --repo ../app-wt-multiply
```

Each answer grants the rounds again. Three questions by default, then `failed`. `limits.minutes` is per process: hitting it asks whether to go on, counts as a question, and the clock restarts on resume. `review` and `explore` have no question verdict, so out of time they end `failed` and the same brief starts over.

The brief's hash is kind, goal or findings, acceptance, owned paths, gates, the test command, and the pack. The same id and hash resumes, or returns a finished result; a different brief is `UnitBriefChanged` until `--drop`. Coder, limits, `handBack`, and `swarm` sit outside the hash, so a resume can change executor or time. `--drop multiply` removes `.llm4ts/units/multiply/` only, and `base` is the commit to reset to. Every agent the unit starts carries `LLM4TS_UNIT`, and `llm4ts unit` refuses to run under it (`UnitNested`), as does `start_unit`.

## Exit codes are the API

| Exit | Verdict | What you do |
| --- | --- | --- |
| 0 | `accepted`, `pass`, `answered` | Take it. A writing unit names its commit, or lists the dirty files. |
| 1 | `fail` | A review found a Critical problem. Brief a `fix`. |
| 2 | `question` | Answer `question.asked` on the same brief. |
| 3 | `failed` | Read `reason`, then re-split or `--drop`. |
| 4 | none | No verdict and no `result.json`. The message says why. |

Exit 4 is deliberate. A usage error elsewhere in this CLI exits 2, and 2 already means the unit asked a question. `llm4ts unit` parses its own flags so a bad argument does not look like one.

`--json` prints the result; otherwise a few lines name the verdict, the rounds, the tokens, and the path. An explore answer's anchors are `path`, `line`, an optional `endLine`, and a note. A missing file, or a line past the end, sends the coder back within its rounds.

## One MCP call, then wait

`llm4ts mcp --allow-run` exposes the same unit.

- `start_unit` takes a brief, a repository id, and an optional `path`, accepted only when `git worktree list` names it. It returns a run id and the unit runs in the background. `answer` on the same brief resumes a question.
- `start_units` starts a list the same way, one by one, with no scheduling of its own. Each refusal is named.
- `units_wait` returns the first run to settle and the ids still pending. A run with no result settles too, stderr tail included, so a refusal does not hold the wait.
- `unit_result` reads one run. `list_runs` and `costs` filter on `swarm`.

The [swarming-with-llm4ts](https://github.com/riccardomerolla/llm4ts/blob/v4.26.0/skills/swarming-with-llm4ts/SKILL.md) skill is the loop: disjoint paths in a wave, one brief each, one worktree per writer, then start, wait, read, answer, next wave. `llm4ts setup <harness>` (`claude`, `codex`, `agy`, `pi`, `opencode`, `gemini`) writes the MCP entry and copies the skill. `--print` writes nothing. `--force` replaces an entry setup did not write. The same folder is a plugin: `swarming-with-llm4ts@llm4ts-skills` from the repository marketplace for Claude Code and Codex, the GitHub folder for agy and opencode, a checkout for Gemini CLI and pi. It reads `~/.config/llm4ts/mcp.json`, and setup writes nothing once the plugin is installed. The [install notes](https://github.com/riccardomerolla/llm4ts/blob/v4.26.0/skills/swarming-with-llm4ts/README.md) have the commands. `npm install -g @llm4ts/shell` puts `llm4ts` on `PATH`.

## Tests, one task at a time

[4.27.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.27.0), three days later, changes `epic-stories` ([ADR 0067](https://github.com/riccardomerolla/llm4ts/blob/v4.27.0/docs/adr/0067-tests-written-task-by-task.md)). The December version froze every test before the tasks existed, and each task ran the whole suite, so task 1 was gated on tests that still had to be red.

Tasks are planned first now. A task with tests gets two turns in one chat, tests then code. Between them the files are committed as `<story>: tests for "<task>"` and frozen. `Tests: none` skips the test turn and the test command; the other gates still run, and the story's gates still run the suite before review.

Nothing reviews a task's tests before its code. The story review is the first reading, and a finding in a frozen test releases that file for the fix turn, then freezes it again with every `[story#n]` tag. A failing gate does not release a test. A test that fails is not a test that is wrong. `LLM4TS_TEST_FIRST_PER` defaults to `task`; `story` is the December phase, and a story that already holds those red tests finishes that way. A unit is already one behaviour, so it still writes its tests, has them read, freezes them by hash, and then codes.

## Small pieces, with a status

I want agent tools to compose the way shell tools compose. A harness that talks to a person shares its own blind spots and ends on a paragraph. A unit does one change, holds the tests still, runs the gates, has the lenses read the diff, and exits with a number. It does not plan the epic, wait while you decide, or start another unit. The harness keeps the conversation. llm4ts keeps the verdict.
