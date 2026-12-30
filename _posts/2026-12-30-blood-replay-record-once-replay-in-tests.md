---
layout: post
title: "blood-replay: record a Blood service once, replay it in every test"
description: "blood-replay is a small, experimental testing library for Blood, Anomaly's new programming language. Add @derive(replay.Replay) to a service, record the real calls once to a JSON file, and your tests replay them offline, with secrets kept out of the file."
tags: [blood, testing, open-source, agents]
---

Every codebase I have worked on has the same awkward corner in its test suite: the code that talks to something you don't control. A payment provider, GitHub's API, an LLM. You either mock it by hand and slowly drift away from what the real thing answers, or you call it for real and accept tests that are slow, flaky and need a key in CI.

Record and replay is the boring, proven way out. Call the real service once, save what it answered, and answer from that file from then on. VCR did it for Ruby years ago. Over the last weekend I built the same idea for [Blood](https://github.com/anomalyco/blood), Anomaly's new programming language: [blood-replay](https://github.com/riccardomerolla/blood-replay).

To be clear up front: this is my own project, not an official Blood or Anomaly one. It is early and experimental, Blood itself is pre-alpha (the library is tested against Blood 0.0.25), and the recording format can still change before 1.0.

## One line on the service

Blood has services and layers built in: a `service` declares operations, a `layer` provides an implementation, and code asks for what it needs. That makes record and replay unusually clean, because the seam already exists. You don't monkey-patch an HTTP client. You put a different layer in front of the service.

So the whole API starts with one derive:

```blood
@derive(Eq, Show, std.Json)
pub struct Release { pub tag_name: str }

@derive(Copy, Eq, Show, std.Json)
pub struct NoAnswer {}

@derive(replay.Replay)
pub service GitHub {
    fn latest(repo: str) -> Release fails { NoAnswer }
}

// Yours: the layer that makes the real request.
pub layer GitHub.Live: GitHub needs { http.Client } { .. }
```

The derive generates a `GitHub.Taped` layer. In a test you put the tape and `Taped` beside the real layer:

```blood
test "reads the latest release" {
    provide { std.sys.Host } {
        let mode = replay.mode()
        provide { http.Client.Host, GitHub.Live, replay.Tape.File("recordings/latest.json", mode), GitHub.Taped } {
            assert GitHub.latest("anomalyco/blood")?.tag_name == "v0.0.25"
        }
    }
}
```

Then you record once and commit the file:

```sh
REPLAY=record blood test -k "latest release"   # calls the real service, writes recordings/latest.json
blood test                                     # from now on: answers from the file
```

The test is the same in both runs. The part I care most about: without `REPLAY=record` the real service is never called. Unset means replay, `record` means record, anything else ends the test. CI can't re-record by accident, and nobody's Friday afternoon typo quietly rewrites a fixture.

Install it with:

```sh
blood pkg add github:riccardomerolla/blood-replay@v0.5.1 --name replay --caps=Fs --caps=Env
```

Those two grants are Blood's capability system doing its job. The library reads and writes recordings (`Fs`) and reads `REPLAY` (`Env`). Leave them out and Blood refuses the tests with `service_wiring`. I like that a testing library has to ask for exactly that much and nothing more.

## Recordings are for humans

The recording is plain JSON, and it is meant to be read in a code review:

```json
{
  "format": 4,
  "calls": [
    {
      "service": "demo.GitHub",
      "op": "latest",
      "args": { "repo": "anomalyco/blood" },
      "value": { "tag_name": "v0.0.25" }
    }
  ]
}
```

A call that failed also gets an `"error"` field with the full name of the error type. That's a deliberate choice. A fixture nobody can read is a fixture nobody reviews, and a fixture nobody reviews is where bugs and leaked tokens hide.

Two smaller things that come from running this for real:

- A recording run writes each finished call to `latest.json.partial`, and only replaces `latest.json` when the test passes. A failed run keeps the old recording, and you can open the `.partial` file to see what the real service actually said.
- If the real layer can't even be built without a key or network, use `GitHub.Replay` instead of `Taped`. It needs only the tape, so the test physically can't reach the real service.

## Mismatches fail loudly, without leaking

Calls must come in the recorded order, to the same service and operation, with the same arguments. If not, the test ends right there, even if your code would have handled the service's error:

```text
replay: call 3 to agent.Model.complete does not match the recording: argument "history" differs at [2].text
```

It tells you which call and which argument, down to the path inside it, but not the values, because test logs are often public. When you are debugging, `replay.Tape.show_values()` adds them. An extra call fails the test, and so does a recorded call that never happens. A missing or outdated recording fails with the command to run.

This is the opinion baked into the library: a replay test that silently tolerates drift is worse than no test, because it gives you confidence you haven't earned.

## Secrets stay out of the file

The thing that makes me nervous about every record/replay tool is the cassette full of bearer tokens sitting in git. So secrets are a first-class mark:

```blood
@derive(Eq, Show, std.Json)
pub struct Session { pub user: str, @replay.Replay(secret: true) pub token: str }

@derive(replay.Replay)
pub service Store {
    fn sign_in(user: str, @replay.Replay(secret: true) password: str) -> Session fails { Denied }
    fn orders(auth: str) -> Vec<str>
}
```

The real service still gets the real values. The file stores `"<secret>"`:

```json
{ "service": "demo.Store", "op": "sign_in", "args": { "user": "ana", "password": "<secret>" },
  "value": { "user": "ana", "token": "<secret>" } },
{ "service": "demo.Store", "op": "orders", "args": { "auth": "Bearer <secret>" }, "value": ["pen", "pad"] }
```

Note the second call. `orders` has no mark, but once the tape has seen the token it hides it wherever it shows up again, here inside the `auth` header. A secret that was already recorded unmarked in an earlier call ends the recording run and names that call. And a mark that would do nothing, say on a field that isn't a `str`, is a compile error rather than a false sense of safety.

It is not magic, and the README says so: anything you haven't marked is stored in plain text, short secrets are only hidden as whole values, and map keys are never hidden. Read a recording before you commit it.

## Agents and concurrency

The example I enjoyed writing most is a tiny agent loop: a `Model` service and a `Tools` service sharing one tape. One run records five calls in order, model, tool, model, tool, model, and the replay run answers all of them from the file. That is exactly the test I want around agent code. The model call is the slowest, most expensive and least deterministic thing in the system, and the interesting logic is in what your code does with its answers.

Real services also get called from forked tasks, and those finish in a different order on every run. Since 0.5.0, calls from forked tasks are matched by service, operation and arguments instead of by position, while the test's own task keeps strict ordering. If two forked calls have the same arguments but different answers, the recording run stops, because replay couldn't tell which answer belongs to which task. `race`, timeouts, cancellation and `par_map` are not tested yet.

## Where it is

blood-replay went from a spike to v0.5.1 over December 27 and 28. CI runs it on Linux and macOS against Blood 0.0.25, and a weekly job runs the same checks on the newest Blood release as an early warning, because a pre-alpha language will move under you.

The known limits are listed in the [README](https://github.com/riccardomerolla/blood-replay#limits): you can't derive on a service you don't own (wrap `http.Client` in a small service of your own, which is better design anyway), streaming and generic services aren't tested, and when one recorded service calls another only the outer call is recorded.

If you are playing with Blood, try it on the one service in your tests that you dread running for real, and open an issue when it breaks. That feedback is worth more to me right now than stars.

- Repo: [github.com/riccardomerolla/blood-replay](https://github.com/riccardomerolla/blood-replay)
- Changelog: [CHANGELOG.md](https://github.com/riccardomerolla/blood-replay/blob/main/CHANGELOG.md)
