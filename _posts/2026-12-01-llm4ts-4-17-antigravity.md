---
layout: post
title: "llm4ts 4.17.0: the Antigravity seat, checked"
description: "llm4ts 4.17.0 checks the Antigravity CLI connector against agy 1.5.17: streamed replies keep their line breaks, token usage is reported, a read-only seat answers the question, and an exhausted quota is a typed error with a reset time."
tags: [typescript, effect, llm, agents]
---

[In August]({% post_url 2026-08-06-introducing-llm4ts %}) llm4ts was 0.10.0, and I said so. One of the things I said was that the `antigravity-cli` connector declared `usageReporting: false`, so a `CostBudget` over that seat accrued nothing. The honest state was "documented rather than fixed."

[4.17.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.17.0) is the fix, and it is a narrow one. I checked the Antigravity connector against agy 1.5.17 with real turns. [ADR 0005](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/adr/0005-cost-events-at-the-chat-seam.md) and [ADR 0010](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/adr/0010-read-only-is-an-allowlist.md) carry the evidence, and the [capability matrix](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/provider-capabilities.md) now marks Antigravity usage reporting as yes. The connector id is still `antigravity-cli`. The binary is `agy`.

## What was wrong with the seat

Every flow reads a seat as a stream. A streamed agy reply was coming back with its lines joined end to end, so a plan, a list, or a code block reached the flow as one line. 4.17.0 keeps the line breaks, because the connector now reads `agy --output-format stream-json` and takes text from `text_delta` events.

That same stream is where the tokens are. Usage arrives per model response and is summed for the turn, tool calls show up as they start and end, and the `init` event names the model that actually served the turn. `usageReporting` is `true`, so the seat is measured. A `CostBudget` over it sees the counts agy reported.

The prompt goes to agy on stdin. A long prompt meets no argument-size limit, and it does not show up in the process list. `buildAntigravityArgv` is still exported for a caller that has no stdin to give: it builds the one-shot command with `--print` and the prompt as an argument.

```ts
export const antigravityStreamArgv = (config: CliConnectorConfig): ReadonlyArray<string> => [
  executable,
  ...antigravityExtraArgs(config),
  "--output-format",
  "stream-json"
]
```

From the shell, the coder name is `agy`:

```bash
llm4ts run implement --coder agy "Add a multiply function next to add, with tests"
```

`agy`, `antigravity`, and `antigravity-cli` are the same row of the connector table. In a library program the seat is the same `CliConnectorConfig` as in the August post:

```ts
import { CliConnectorConfig } from "@llm4ts/core/ConnectorConfig"
import { ConnectorIds } from "@llm4ts/core/Models"

const judge = CliConnectorConfig.make({
  connectorId: ConnectorIds.AntigravityCli,
  readOnly: true
})
```

## A read-only seat has to answer

Read-only used to pass `--mode plan`. That flag removes no tool. It replaces the task with a planning workflow, so a judge asked for JSON wrote a plan and asked for approval.

It now passes session deny rules, and it drops a coder's `mode` and `dangerously-skip-permissions` flags. The rules are a session `--settings` value, never written to disk:

```ts
export const antigravityReadOnlySettings = JSON.stringify({
  permissions: { deny: ["command(*)", "write_file(*)"] }
})
```

On agy 1.5.17 a file write and a shell command were both refused with "Matches user-configured deny rule", and the model answered in its own voice. The browser, MCP, notebook, and subagent tools were not each tried under those rules, so the grade stays `advisory`. A `settings` flag you set yourself replaces the deny rules. Asking for read-only on a connector that is not `enforced` still publishes `CapabilityUnenforceable`.

The coder preset moved the other way. It no longer sets `mode: accept-edits`. Under that mode a headless agy denies every shell command, so a coder could not run a test, and the turn ended with an empty reply. A turn that comes back successful, with a denied tool and no reply, now fails typed and names what was denied. The preset is just the connector id:

```ts
export const antigravity = CliConnectorConfig.make({
  connectorId: ConnectorIds.AntigravityCli
})
```

## A quota is a time

agy says `Individual quota reached … Resets in 3h39m18s`. No rule matched that string, and the streaming path typed nothing. It is now a `UsageLimitError` with `resetAt`, and a roster parks the executor until then ([ADR 0019](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/adr/0019-executor-roster.md)). A reset inside two minutes is a `RateLimitError`.

`effort` on an agy seat is still ignored, on purpose. agy names the effort in the model id (`gemini-3.8-flash-high`) and fails a turn whose `--effort` disagrees with it. Choose the effort in the model id, or pass `effort` among the seat's flags yourself. The matrix records the capability as `ignored`, so a roster that sets one publishes `CapabilityUnenforceable` and sends nothing.

One change is wider than agy. A CLI whose version probe exits non-zero is `Unhealthy` for every connector on the `versionProbe` seam. Before, only a failure to start the binary counted. agy uses that seam. It has no login-status subcommand, so the auth probe stays unknown.

## If the August post is what you installed

The peer dependency is `effect` at `4.1.5`, exactly, not `4.0.0-beta.102`. Pin it. Node is `>=22.6.0`: flows run with `--experimental-strip-types`, which Node 22.0 through 22.5 reject. Windows is not supported. Run it on macOS or Linux, or under WSL. Nothing tests the Windows launch path, and a prompt that carries repository or issue text is not safe to hand to an agent's `.cmd` shim.

`copilot` is gone, as of 4.1.0. The subpath, `ConnectorIds.Copilot`, and the id are removed. The registry answers `Unknown connector: copilot`. There is no replacement.

Cursor still does not report usage. The matrix marks that family `no`. The runner meters every such seat with `EstimatedUsage`, from character counts, under the label `estimated:<model>`. A report does not mix that with a measured total. `estimateUsage: false`, or `LLM4TS_ESTIMATE_USAGE=0`, turns the meter off, and then a budget over that seat accrues nothing, which is what the August post described.

The imports from that post are still exported: `runNode` and `runFlowMain` from `@llm4ts/runner/FlowRunner`, `makeChat` from `@llm4ts/flow/Chat`, `CliConnectorConfig` from `@llm4ts/core/ConnectorConfig`. 4.0 removed a long list of other names. `coderFromEnv` is one of them; `coderFromEnvironment` returns an `Effect`, and an unknown `LLM4TS_CODER` fails with `ScriptUsage` instead of quietly running Claude. The [4.0.0 changelog](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/CHANGELOG.md#400) names each removal and what replaces it.

`@llm4ts/shell`, `@llm4ts/core`, `@llm4ts/flow`, `@llm4ts/runner`, and `@llm4ts/js` are on npm at 4.17.0. The shell is the command I said deserved its own post:

```bash
npx -y @llm4ts/shell run hello "What is llm4ts?"
```

That talks to the mock provider. No credentials, nothing else to install, Node 22.6 or newer.

## What is not done

`@llm4ts/temporal` shipped in the repo in 4.16.0 ([ADR 0060](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/adr/0060-temporal-package.md)) and is not on npm. The 4.9.0 notes for `llm4ts chat` still say it has not been checked against a real Google Chat space.

Two issues are open that are not dependency bumps. [Issue 85](https://github.com/riccardomerolla/llm4ts/issues/85) is a shared run-state fold, then a split of the largest modules. [Issue 81](https://github.com/riccardomerolla/llm4ts/issues/81) is a spike on a design-review pass in front of planning. Neither is scheduled.

## Where to look

- [Release 4.17.0](https://github.com/riccardomerolla/llm4ts/releases/tag/v4.17.0)
- [The repository](https://github.com/riccardomerolla/llm4ts)
- [Changelog](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/CHANGELOG.md)
- [Provider capability matrix](https://github.com/riccardomerolla/llm4ts/blob/v4.17.0/docs/provider-capabilities.md)
- npm: [`@llm4ts/shell`](https://www.npmjs.com/package/@llm4ts/shell), [`@llm4ts/core`](https://www.npmjs.com/package/@llm4ts/core), [`@llm4ts/flow`](https://www.npmjs.com/package/@llm4ts/flow), [`@llm4ts/runner`](https://www.npmjs.com/package/@llm4ts/runner), [`@llm4ts/js`](https://www.npmjs.com/package/@llm4ts/js)
