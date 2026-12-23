---
layout: post
title: "RapiTapir 3.0: one surface for type-safe Ruby APIs"
description: "RapiTapir 3.0.0 is out: one Endpoint, one RackAdapter, one fluent DSL, honest dependency loading, and a deeper CLI. What RapiTapir gives you in Ruby, and why a major version is often about removing parallel abstractions."
tags: [ruby, api, tapir, openapi]
---

[Last August]({% post_url 2025-08-11-introducing-rapitapir-type-safe-http-apis-for-ruby %}) I introduced [RapiTapir](https://github.com/riccardomerolla/rapitapir), a Ruby library inspired by Scala's Tapir. The idea is simple: describe an HTTP endpoint once — verb, path, typed inputs, typed outputs, and error responses — and derive runtime validation, OpenAPI 3.0 documentation, client generation, and framework wiring from that single definition instead of keeping four files in sync by hand.

[RapiTapir 3.0.0](https://github.com/riccardomerolla/rapitapir/releases/tag/v3.0.0) shipped on December 20. If you are looking for a headline feature, it is not a new macro or another adapter. It is what got deleted.

## What RapiTapir looks like today

If you have never used RapiTapir, the shortest way to see the point is a Sinatra app that inherits from `SinatraRapiTapir`:

```ruby
require 'rapitapir'

class HelloAPI < SinatraRapiTapir
  endpoint(
    GET('/hello')
      .query(:name, T.string, description: 'Your name')
      .ok(T.hash({ 'message' => T.string }))
      .build
  ) { |inputs| { message: "Hello, #{inputs[:name]}!" } }

  run! if __FILE__ == $0
end
```

Run it, hit `/hello?name=World`, and you get validated inputs, a typed JSON response, and OpenAPI docs at `/docs` without writing a separate schema file. The `T` shortcut (`T.string`, `T.integer`, `T.hash`, `T.optional`) is available everywhere, and the same endpoint definitions work across Sinatra, Rails, and plain Rack.

If you prefer plain Rack without Sinatra, you build the endpoint with the fluent builder and mount it on `RackAdapter`:

```ruby
require 'rapitapir'

get_user = RapiTapir.get('/users/{id}')
  .path_param(:id, T.integer)
  .ok(T.hash({ 'id' => T.integer, 'name' => T.string }))
  .build

adapter = RapiTapir::Server::RackAdapter.new
adapter.mount(get_user) do |inputs|
  { id: inputs[:id], name: 'Ada' }
end
```

`RackAdapter` keeps both `mount(endpoint, &block)` and `register_endpoint(endpoint, handler)`, so you can pass a block or any callable object. On top of the server adapters, the CLI handles OpenAPI generation, validation, and AI/MCP export from the same endpoint files.

## Why 3.0 had to delete the second way

Like most libraries that grow quickly through v1 and v2, RapiTapir had accumulated parallel abstractions. Whenever a better design arrived, the old one stayed behind for compatibility, and a new `Enhanced*` class appeared next to it:

- `Core::Endpoint` alongside `Core::EnhancedEndpoint`
- `Server::RackAdapter` alongside `Server::EnhancedRackAdapter`
- `RapiTapir.endpoint`, standalone `DSL` helper methods (`query`, `json_body`, ...), and `EnhancedEndpointDSL` alongside the fluent builder (`RapiTapir.get` / `GET`)
- An orphaned `Server::SinatraIntegration` module alongside `Sinatra::Extension`

Having two ways to do the same thing is rarely harmless. It does not just confuse newcomers reading the repo; it breeds real bugs in the seams between the two paths.

Three concrete examples that showed up as soon as I started collapsing them:

1. **Silently dropped endpoint state.** `Core::EnhancedEndpoint` was a subclass carrying `security_schemes` and `custom_validators`, and its `copy_with` path dropped them on every chaining step because it was fighting an `instance_variable_set` hack. Merging `EnhancedEndpoint` into `Core::Endpoint` removed the subclass and made `copy_with` preserve all endpoint state.
2. **Shadowed classes at load time.** Eight DSL files were dead or shadowed. Two separate `EnhancedInput` / `EnhancedOutput` class definitions were silently overwriting each other when the gem loaded. Only `enhanced_structures.rb` — the builder's actual vocabulary — survives.
3. **Ignored status codes.** Adapters were falling back to method defaults instead of honouring declared response status codes, so a `POST` endpoint declared with `.ok(...)` came back as `201` instead of `200`. Unifying `EnhancedRackAdapter` into `RackAdapter` put input coercion, validation, content-type handling, and declared status codes through one pipeline.

To keep the two fluent entry points (`RapiTapir.get` and the `GET` mixin) from drifting apart again, verb methods in both `fluent_dsl` and `HTTPVerbs` are now generated from a single `Core::Endpoint::HTTP_METHODS` list. And `Core::Input` and `Core::Output` now share the same `validate(value) -> { valid:, errors: }` contract (with `description` on `Core::Input`), so the runtime pipeline and the docs generators read one interface across input kinds.

## Honest loading and a quieter, deeper CLI

Two smaller cleanups in 3.0 say a lot about what makes a Ruby gem pleasant to live with:

**Stop swallowing `LoadError`.** Several files wrapped `require` calls for `rack`, `webrick`, `sinatra`, and `jwt` in `begin / rescue LoadError`. All four are hard gemspec dependencies, so those rescues never enabled an optional feature — they only hid real load failures. Worse, a `defined?(Sinatra)` gate meant `require 'rapitapir'` did not load `SinatraRapiTapir` unless you had already required Sinatra yourself, which broke the README quick start. Removing the gate and the rescues fixed both. I also removed the three-line banner `SinatraRapiTapir` used to print to stdout whenever you required the gem in development mode. Requiring a library should be silent.

**Deepen the CLI instead of growing a god class.** `CLI::Command` had grown to 921 lines of argument parsing, eval-based endpoint discovery, and AI subcommands. In 3.0 it is back down to ~470 lines of parsing and dispatch, with two focused collaborators:

- `CLI::EndpointLoader`, which exposes one method (`#load(path) -> endpoints`) hiding the eval discovery, registry isolation, and load-path juggling — and now has its own direct spec instead of being tested only through `Command#run`. Extracting it also caught a subtle bug where `EndpointLoader#load` shadowed `Kernel#load` and triggered infinite recursion in the fallback path.
- `CLI::AICoordinator`, which owns the `ai` subcommand tree (`rag`, `query`, `llm`).

Finally, if you are jumping straight from 2.0, note that minimum Ruby is **3.3+** (raised in 2.1.0 to stay on the current OpenTelemetry stack alongside Sinatra 4.2, Rack 3.2, and JWT 3.3).

## Upgrading from 2.x

The breaking changes are mechanical:

- Replace `Core::EnhancedEndpoint` with `Core::Endpoint`.
- Replace `Server::EnhancedRackAdapter` with `Server::RackAdapter` (both `register_endpoint(endpoint, handler)` and `mount(endpoint, &block)` work).
- Move any `RapiTapir.endpoint`, standalone `RapiTapir::DSL::EndpointDSL` helpers, or `EnhancedEndpointDSL` usage onto the fluent builder (`RapiTapir.get('/x')` or `GET('/x')`).
- Drop any reference to `Server::SinatraIntegration` — use `Sinatra::Extension` or `SinatraRapiTapir`.
- Make sure you are running Ruby 3.3 or newer.

A major version is the one moment users expect you to clean house. Better to spend it deleting the second way than bolting on a third.

```bash
gem install rapitapir
```

Full details are in the [3.0.0 changelog](https://github.com/riccardomerolla/rapitapir/blob/main/CHANGELOG.md).
