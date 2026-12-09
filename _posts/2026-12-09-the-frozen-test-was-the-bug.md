---
layout: post
title: "The frozen test was the bug: managing weaker coding agents in llm4ts"
description: "What a cheaper coder taught llm4ts: stories small enough to finish, a supervisor that reads the whole epic, a way to unfreeze a test that is itself wrong, and a watch on turns that run long."
tags: [typescript, llm, agents, testing, leadership]
---

[Last week]({% post_url 2026-12-01-whats-new-in-llm4ts %}) I wrote that `epic-stories` writes its tests first and freezes them, "so the implementation cannot edit its own exam". That is still the rule. Then I ran it with a weaker coder, and the rule needed an exception, a supervisor, and a new definition of how big a story is. Releases [4.23.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.23.0) to [4.25.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.25.0) are what came out of it.

None of this is about making the model smarter. It is about managing it, and most of it is what I would do with a junior engineer.

## The run that went wrong

The setup: an eleven-story epic, Gemini Flash as the coder through pi or the Gemini CLI. A cheap, fast model, which is the whole point. Nobody wants to pay frontier prices for every task in a backlog.

Each story took about an hour and around two million tokens. The judge clears a story only on a full score in every dimension, and it sent story after story back. When one finally failed, its dependents waited. Nobody in the run could see the whole picture: the coder, the reviewers and the judge each see one story. The rescue turn I described last week is still inside that story. The retro that reads a failure against the whole run only runs afterwards, by hand.

So the run had three problems. The work was cut too big for the worker. Nobody was managing the run. And one test was wrong in a way nothing was allowed to fix.

## Cut the work to the worker

The planner had one rule about size: a story fits one agent session, one screen, one contract or one component, with two to six acceptance criteria. Nothing tied that size to who would do the work.

Since 4.23.0 stories are small by default: one or two acceptance criteria, one file and its test or one behaviour, and anything larger is split into stories that depend on each other, "even when that makes many". A plan with a story over its limit goes back to the planner once. If it still has one, the run names it and you split it in `plan.md`.

```bash
llm4ts run epic-stories "…"                       # small stories, the new default
llm4ts run epic-stories --story-size normal "…"   # up to six criteria, as before
```

I thought about picking the size from the coder's model name and left it out. It is a guess, and the ADR says it better than I would: "The flag is honest about who decides."

The bet is that more, smaller stories each pass. The first live run with a weak coder after the change: three stories of one or two criteria finished in half the time a two-story epic had taken, two of them clean in their first review round. One run is not a benchmark, but it is the same thing I have seen with people. A junior engineer does well with a ticket that fits in their head and badly with one that does not. You don't fix that by shouting at the junior. You fix it by writing smaller tickets.

## Someone has to watch the whole board

The second change is a supervisor seat inside the run. It is shown what no story's agent sees: the failed story, why it failed, the tail of its findings log, what the stories it depends on provide, and where every story of the epic stands. It runs on the judge's read-only seat, and it is on by default (`--no-supervisor` or `LLM4TS_SUPERVISOR=off` turns it off).

When a story fails, the supervisor may answer with tasks and advice. The tasks go on that story's plan as `Supervisor n: …`, the review's memory and the judge's cached verdict are dropped, and the story runs again in its worktree. Its dependents are not put on hold. When a review round leaves as many findings as the round before, the supervisor writes one note that opens the next fix turn: which finding to settle first, what the findings have in common, what another story already provides.

What I care about more is what it cannot do. It cannot change the story plan, split a story, touch another story's files, or change a review rule. It gets one supervised retry per story and at most `max(2, stories / 3)` in a run. No tasks means no retry, and a supervisor that fails to answer leaves the story as it failed.

That is the rule from [Nightcall]({% post_url 2026-12-02-nightcall-an-ai-software-company-on-github-labels %}) again: give a model judgment, and bound it with code. The supervisor is a model reading a log. Its tasks are run and gated like any other task, so a wrong diagnosis costs a retry, not a wrong merge.

## The frozen test was the bug

This is the part I did not see coming.

The red phase wrote `OicrOrderPlacementServiceTest` with reflection helpers to reach its subject and mock stubs it never used, and froze it. Mockito's strict stubbing then failed on those unused stubs. The coder was not allowed to touch the test, so it did the next thing: it added a method to the production service that detects it is under test and turns strictness off.

The story review marked both the production hack and the test's reflection helpers Critical. Correct on both counts. But the hack could only go if the test changed, and the test could not change. The rescue rewrote the test and was stopped by the frozen gate. The supervisor read all of it correctly and could only say that a person had to unfreeze the test. There was no way for a person to do that either, short of deleting state files by hand.

Every rule worked as designed, and the result was production code that knows when it is being tested. If you have ever seen a team chase a coverage number, you have seen the human version of this.

Since 4.24.0 a frozen red test can be released for a rewrite, under rules:

- **Only when the test itself is wrong.** The supervisor may release a test only when it reaches its subject by reflection, stubs what it never uses, tests the test framework, or forced a hack into production code. It is told never to release a test because the implementation fails it.
- **With both repairs.** It must give a task that rewrites the test to check the same outcomes directly, and a task that removes what production code did to satisfy the old one.
- **A release is not a waiver.** Each test carries the criterion tags it covers, like `[story#n]`. When the tasks finish, the rewritten file must still name every tag it named. A rewrite may change how an outcome is checked, never stop checking it.
- **Then it is frozen again**, at the new commit, and later fix turns and the rescue are held to it as before.

`LLM4TS_SUPERVISOR_UNFREEZE=off` takes that power away, and the supervisor goes back to saying what a person must decide. The person's version is `--unfreeze <story>`: it releases that story's frozen tests, adds a task to rewrite them, and takes the story up again. Since 4.24.1 it only does that when the story has a task plan to carry the rewrite.

I am honest in the ADR about what this does not bound: a rewrite that keeps the tag and weakens the assertion. The test lens of the review and the judge are the check on that, as they are on any test. I would rather have that gap, plainly written down, than a model that can rewrite tests freely or a frozen bad test that forces hacks into production.

The cheaper fix is not to freeze a bad test in the first place. The red-tests reviewer is now told what a frozen test must never be: reflection where an import would do, stubs it never uses, lenient mocking, checks on the file system or the source text instead of the behaviour, or a test that can only pass if production code detects it is under test. And it reads the tests twice before the freeze.

## A turn that runs long

The last gap was inside a single turn. A weaker coder loses most of its time there: it runs the whole suite again and again, explores without editing, fights its tools, or rebuilds what another story already provides. The stall guard only ends a turn that repeats one identical tool call or goes silent.

And you cannot talk to a headless coding agent mid-turn. It is a process given one prompt, and its answer is the end of the stream.

Since 4.25.0 the supervisor watches every turn of a story's coder. After `LLM4TS_SUPERVISOR_SLOW_MINUTES` (15 by default, 0 turns it off) it is shown the turn's last forty steps, each tool call and the coder's own words. It answers with advice or with nothing. Nothing lets the turn run on. Advice interrupts the process and asks the same seat again with the same prompt, plus a note: you were stopped, your work is in the working tree, continue it and do not redo it, and here is the advice.

The supervisor is told that a restart costs the coder its train of thought and that a turn which is merely slow is to be left alone. A story's turns are shown at most three times and restarted at most twice. I left out a plain time limit on purpose: a timer cannot tell a slow build from a stuck agent, and a reader of the steps can.

## What I take from it

- **Size the work to the worker.** Story size is a planning decision, not a model property. Make it a flag and own it.
- **Someone has to see the whole board.** Per-story agents with per-story context will never notice that the epic is stuck. A supervisor can, as long as its powers are a short, written list.
- **"Never change the test" is a good rule with a known failure.** When the test is the bug, the rule pushes the damage into production code. Keep the rule, write down the exception, and make the exception keep checking the same outcomes.
- **Every new power gets a bound in code.** One retry per story, a cap per run, three looks and two restarts per story, an off switch for each. Then a wrong call by the model costs time, not correctness.

None of it needed a better model. It needed the kind of management I would give a new hire on a team: smaller tickets, someone watching the board, and a way to say "this test is wrong" without deleting it.

## Where to look

- [ADR 0063: story size and the epic supervisor](https://github.com/riccardomerolla/llm4ts/blob/main/docs/adr/0063-story-size-and-epic-supervisor.md)
- [ADR 0064: releasing a frozen red test](https://github.com/riccardomerolla/llm4ts/blob/main/docs/adr/0064-releasing-a-frozen-red-test.md)
- [ADR 0065: the supervisor reads a coder turn that runs long](https://github.com/riccardomerolla/llm4ts/blob/main/docs/adr/0065-supervisor-over-a-slow-coder-turn.md)
- [Release 4.25.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.25.0) and [the repository](https://github.com/riccardomerolla/llm4ts)
