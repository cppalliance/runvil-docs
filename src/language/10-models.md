# Models

The entry prompt and every child called with `execute` share the same role bindings. For each role, the largest `min_context` anywhere in the reachable prompt graph applies before the first section runs. A [workspace](18-workspaces.md) can set role defaults. An explicit role on the request takes priority.

A prompt asks for a role and the Host chooses the model that fills it. `models.infer(prose)` starts with the Host's `default` model. For a [one-off review](#choosing-effort-for-one-review), pass a handle from `models.get` to the call. To change the model for the rest of the chain, use `models.use`. Both accept the same options.

The Host's inference broker connects directly to Anthropic, Gemini, OpenAI Chat Completions or another compatible server, including a local one. A prompt can run on any deployment that meets its requirements. The Host's [catalog](#the-model-catalog) describes those capabilities. For the short reference, run `runvil doc engine/models`.

## Choosing effort for one review

Here is the bundled `review-effort.md`. It needs a `strong` model with named effort levels and room for a 32768-token reply and the input.

````markdown
---
name: review_effort
description: Ask for the highest supported review effort without switching the current model.
runvil: 0
---

## Review

Review the following draft for one important omission. Answer in one sentence.

```lua
local review = models.get("strong", { effort = "highest", max_tokens = 32768 })
messages:user(prose .. "\n" .. (args.text or "Release the build once testing finishes."))
models.loop(review)
return messages[#messages].content
```
````

`models.get` checks the request and returns an immutable handle. `models.loop(review)` uses it for the whole conversation, including any tool rounds. The last assistant record holds the answer. A following `models.infer(prose)` still uses the chain's original model.

`highest` means the last active level in this deployment's ordered list. On a route offering `low`, `medium`, `high`, `review.effort` reads `high`. On one that also offers `xhigh` last, the same prompt gets `xhigh`. `lowest` picks the first active level. Every other name is literal and case-sensitive: `max` must actually be offered, and `minimal` still permits thinking. Use `thinking = false` for off.

## Choosing a thinking budget

Some deployments accept a number of reasoning tokens. Here `fast` needs a native budget that includes 4096 and a generation limit that allows 12288. The bundled `budgeted-draft.md` makes two calls:

````markdown
---
name: budgeted_draft
description: Use a native reasoning budget for drafting and restore normal reasoning for editing.
runvil: 0
---

## Draft

Write a short announcement of a maintenance window. Include start time and duration.

```lua
local draft = models.get("fast", { thinking_budget = 4096, max_tokens = 12288 })
local text = models.infer(draft, prose .. "\n" .. (args.text or "Monday, 12:00 UTC, 20 minutes."))
local edit = models.get(draft, { thinking = "default" })
return models.infer(edit, "Shorten this to one sentence, keeping both times:\n" .. text)
```
````

The first call asks for a reasoning budget, not an exact count or a spending limit. `max_tokens` caps each generation, including reasoning where the provider counts it. On such a route the budget comes out of the cap. A budget of 4096 does not add 4096 tokens to a cap of 12288.

The second call keeps the same model and cap. `thinking = "default"` restores the role's requirement, or the deployment's default when the role leaves thinking open. `draft` keeps its budget. The [option rules](#deriving-a-handle) apply equally to `models.get` and `models.use`.

## Moving a review to another deployment

Suppose you prefer `xhigh` but would accept `high`. The bundled `review-portable.md` uses a smaller output cap and tests just that choice before sending anything:

````markdown
---
name: review_portable
description: Prefer xhigh for a review and accept high when the model lacks that level.
runvil: 0
models:
  strong:
    min_context: 16384
---

## Review

Give one practical way to verify the following claim. Answer in one sentence.

```lua
local base = models.get("strong", { max_tokens = 4096 })
local ok, review = pcall(models.get, base, { effort = "xhigh" })
if not ok then
    local err = review
    if type(err) == "table" and err.reason == "unsupported_setting" and err.name == "effort" then
        review = models.get(base, { effort = "high" })
    else
        error(err)
    end
end
return models.infer(review, prose .. "\n" .. (args.text or "The patch makes startup faster."))
```
````

The Host can bind `strong` to a smaller deployment on the next run. For example, a local server running a model at 32768 tokens must report that window even if the weights support more. With a shared window the 4096-token cap leaves at most 28672 tokens for input. An independent input window keeps its full size. The `models.infer` call above checks the settings but sends your input as written. Only `models.loop` runs [the context precheck](11-conversations.md#the-context-precheck) and automatically compacts the conversation.

The role check runs before Lua. The cap is checked outside `pcall`. That leaves only the exact effort choice inside it. A rejected selection makes no model request. Together, `reason = "unsupported_setting"` and `name = "effort"` mean the deployment offers active levels but lacks `xhigh`. The fallback tries `high` once, keeps the cap and lets a second failure surface. If only `xhigh` will do, ask for it directly. See [Model setting errors](16-limits-and-errors.md#model-setting-errors) for the other reasons.

## Model roles instead of models

After this section you can send prose to the Host's model, name the five model roles, and tell when a prompt needs to say anything about a role at all.

````markdown
---
name: hello
description: Says hello.
runvil: 0
---

## Greet

Say "Hello, world!"

```lua
return models.infer(prose)
```
````

The frontmatter leaves model roles out, and the `Greet` section sends its prose to the model with `return models.infer(prose)`, so the model's reply to `Say "Hello, world!"` becomes the run result. For a prompt that only wants the Host's model, one `models.infer(prose)` call in a section is enough, with the `models:` key and the selection left out. The bundled `hello.md` prompt is built this way, with no `models:` key in its frontmatter and `return models.infer(prose)` at the end of its `Greet` section.

### What a model role is

A model role is a name for a kind of model a prompt can ask for. There are exactly five, fixed by the Engine, and every prompt has all of them:

| Role | What the name suggests |
|---|---|
| `default` | the model every other role falls back to, and the model a run starts on |
| `strong` | the most capable model, for hard reasoning |
| `small` | a compact model for light work |
| `fast` | the lowest-latency model |
| `creative` | a model for open-ended writing |

The names are hints. The [Host](01-what-a-prompt-is.md#the-engine-the-harness-and-the-host) maps each role to a model. For example, `strong` alone tells you nothing about which effort levels the deployment accepts.

The Host passes one map from role to model. A role with no entry of its own uses the `default` entry, so a Host that gives one model fills all five roles with that model. [How the Host fills and checks roles](#how-the-host-fills-and-checks-roles) covers the map and the checks. Role names are lowercase and exact, so `Strong` is not a role.

You attach requirements to a role in the frontmatter, such as a context minimum, under `models:`. A role declares only two keys, `min_context` and `thinking`, and each is a requirement on whichever model fills the role. [Declaring roles under `models:`](#declaring-roles-under-models) covers both keys.

To inspect other models the Host makes available, use [`models.available()`](#the-model-catalog). A catalog handle describes a deployment directly. Use a role handle when you need that role's requirements.

### The `models` global

The `models` global is the table your Lua uses to choose and run models. Every section has it, and it is reserved as an [Engine global](05-lua-environment.md#lua-blocks-section-vms-and-engine-globals). You can reach it from the Lua of every section and from a [library](03-blocks-and-prose.md#sharing-code-with-require). That includes the [preamble](02-file-structure.md#the-preamble), the text between the frontmatter and the first heading, which is the first top-level section when it holds Lua.

`models.get` and `models.use` both take a role name or a handle followed by an optional table. Only `models.use` changes the chain's current model.

| Function | Where it is taught |
|---|---|
| `models.use` | [Selecting a role with `models.use`](#selecting-a-role-with-modelsuse) |
| `models.get` | [Getting handles with `models.get`](#getting-handles-with-modelsget) |
| `models.current` | [Reading the current model with `models.current`](#reading-the-current-model-with-modelscurrent) |
| `models.available` | [The model catalog](#the-model-catalog) |
| `models.infer` | [Running a round with `models.infer`](#running-a-round-with-modelsinfer) |
| `models.loop` | [Starting a conversation](11-conversations.md#starting-a-conversation) |
| `models.compact` | [Compacting on demand with `models.compact`](11-conversations.md#compacting-on-demand-with-modelscompact) |

The `models` table is in place with the other Engine globals before any block runs, so any block, its top-level statements included, calls it directly with no `require` and no setup line. The block in `hello` uses it that way.

When the target of `models.use` or `models.get` is a string, it must name a role. Any other name gives an error that lists the five roles (see [Rejected calls](#rejected-calls)). The run fills its roles before any Lua runs, and every section, the preamble included, reads that same set.

### When a prompt needs a role

A run starts on `default`, so `hello` can leave roles out. Name a role under `models:` to attach a requirement, in `models.get` to get a handle or in `models.use` to switch the chain.

A section has no model only when the Host gave the run none. This prompt leaves roles out, and on a Host that gave no model its round fails:

````markdown
---
name: unselected
description: Sends prose to a model.
runvil: 0
---

## Only

Say "Hello, world!"

```lua
return models.infer(prose)
```
````

On a Host that gave the run no model, the run fails with this message, which names the section that made the round and ends with the line of the `models.infer` call (see [Where an error points](16-limits-and-errors.md#where-an-error-points)):

````text
model binding required for section Only (at unselected.md:12)
````

This is the missing-model error, covered in [Infer errors and the missing-model error](#infer-errors-and-the-missing-model-error). On a Host that gives the run a model, the same prompt runs as `hello` does.

A prompt that runs no model round can leave the `models:` declaration out altogether. The bundled `echo.md` prompt leaves `models:` out of its frontmatter and `models` out of its body. Prose needs a model only when an explicit `models.infer` sends it to one. A prompt whose blocks run no model round runs to completion even when the Host provides no model at all:

````markdown
---
name: word
description: Returns its own prose without a model.
runvil: 0
---

## Main

The word is {{ var.word }}.

```lua
var.word = 'mutated'
return prose
```
````

````text
The word is mutated.
````

The block renders its prose and returns it, and it never asks a model, so this run gives the same result on a Host with no model.

## Declaring roles under `models:`

After this section you can attach a context minimum and a thinking requirement to any of the five roles.

````markdown
---
name: research
description: Attaches requirements to the strong and fast roles.
runvil: 0
models:
  strong:
    min_context: 200000
    thinking: true
  fast:
    thinking: false
---

## Main

```lua
return 'done'
```
````

On a Host whose model for `strong` can think and has a context window of at least 200000 tokens, and whose model for `fast` can run with thinking turned off, the run returns:

````text
done
````

The `models:` key is optional. When it is there, it holds a map from role name to that role's declaration, with one entry per role the prompt attaches requirements to. Here it declares two roles, `strong` and `fast`. A role accepts exactly two keys, `min_context` and `thinking`, and each one is optional. One role can use both, as `strong` does, and `fast` sits beside it with only `thinking`.

Declaring a role does not select it. The run still starts on `default`. Pass `models.get('strong')` to a call or select `strong` with `models.use('strong')`. The run checks the requirements at its first step whether or not the prompt ever selects the role.

| Key | What it takes | When you leave it out |
|---|---|---|
| `min_context` | a whole number of tokens from 1 to 4294967295 | a context window of any size passes |
| `thinking` | `true` or `false` | any thinking mode passes; Lua can choose a supported setting |

Each prompt's `models:` key applies to its own sections. That matters when a prompt runs another prompt with [`execute`](08-jump-and-call.md#executing-another-prompt), where the first is the caller and the second is the executed prompt: a role's thinking switch in a section is the one that the section's own prompt declares (see [The thinking switch](#the-thinking-switch)), and the requirements of both prompts are checked at the run's first step (see [What the run checks](#what-the-run-checks)).

### Roles that accept any model

A role written as an empty map, such as `strong: {}` or `fast: {}`, is valid. It leaves both keys out, so the role accepts any model that fills it, and the run is the same as if the entry were left out.

The `models` key itself is optional. With `models:` left out of the frontmatter, each role accepts whichever model fills it, and all five roles stay available: `hello` leaves the `models:` key out and can still pass any of the five names to `models.use`.

### The five roles

Each key under `models:` must be one of `default`, `strong`, `small`, `fast`, and `creative`, the five roles from [What a model role is](#what-a-model-role-is). Names are lowercase and compared exactly, so `Strong` and `strong ` are not roles. Lua code refers to a role by the same name, written as a string, as in `models.use('strong')`.

A role name means the same thing in every prompt, and the model that fills it is the Host's choice for each run. A requirement under `strong` is checked against whichever model fills `strong` on that run, and a requirement on a role the Host's map gives no entry of its own is checked against the `default` model (see [The role map](#the-role-map)). The set is closed: a prompt cannot add a sixth role.

### The `min_context` key

`min_context` sets the smallest context window, in tokens, that the model filling the role must provide, such as `min_context: 200000` or `min_context: 40000`. A model with a smaller window is refused, so a 32000-token model against `min_context: 200000` is refused with a line saying the role `requires a context of at least 200000 tokens`.

`min_context` takes a whole number of tokens from 1 to 4294967295, and any other value fails the parse with a `Frontmatter` error. The smallest minimum you can write is 1, so a role that takes any window leaves the key out. With `min_context` left out, or set to null, the role accepts a context window of any size.

Parsing a `models` declaration checks only its shape. At the run's first step, a bound model with a smaller or unknown window fails the [context check](#the-context-check). `min_context` compares the reported window before any space is set aside for a reply.

### The `thinking` key

`thinking: true` requires thinking on for the role's requests. `thinking: false` requires actual off. Leave the key out to accept the deployment's default or choose a supported setting in Lua. The string `"default"` belongs in Lua only. Putting it in frontmatter, or adding `effort` or `thinking_budget` to a role, fails the parse with a `Frontmatter` error.

### Flow style

A role declaration can use YAML flow style (see [Writing YAML in the frontmatter](02-file-structure.md#writing-yaml-in-the-frontmatter)) to fit on one line, and a whole `models:` map with several roles can be written the same way. This `models:` line, part of a prompt's frontmatter, declares a `strong` role with both keys, a `fast` role with a thinking requirement, and an empty `small` role:

````markdown
models: { strong: { min_context: 200000, thinking: true }, fast: { thinking: false }, small: {} }
````

### Mistakes inside `models:`

The blocks below show the part of each message that names the mistake. The full message starts with `invalid frontmatter: ` and contains that text, and the YAML reader can add a path before it and a line and column after it.

A role name outside the five fails the parse with a `Frontmatter` parse error, and the message lists the five names:

````text
expected one of `default`, `strong`, `small`, `fast`, `creative`
````

The message comes from the YAML reader and contains that list, so a line such as `models: { reviewer: {} }` is reported instead of being silently ignored.

A role accepts only the keys `min_context` and `thinking`. Any other key fails the parse with a `Frontmatter` error whose message names the key and the two that are accepted. A key named `tier` gives:

````text
unknown field `tier`, expected `min_context` or `thinking`
````

`description` and `keywords` are not role keys, so they fail the same way. A value of the wrong kind fails the parse with a `Frontmatter` error too, such as `min_context: 0`, a negative or fractional `min_context`, or a `thinking` that is not `true` or `false`.

A mistake inside `models:` fails the parse with a `Frontmatter` parse error that reports the line and column of the mistake in the whole file, counting the opening `---` line. So a rejection inside a contract key can report line 5, column 5, a position in the file you wrote rather than in the YAML alone. [Where an error points](16-limits-and-errors.md#where-an-error-points) covers error locations.

## The thinking requirement

After this section you can require thinking on or off for a role, tell which models meet the requirement, and predict whether the role's rounds ask the model to think.

````markdown
---
name: boiling-point
description: Answers one question with thinking turned off.
runvil: 0
models:
  fast:
    thinking: false
---

```lua
models.use('fast')
```

## Ask

At what temperature does water boil at sea level?

```lua
return models.infer(prose)
```
````

The `fast` role declares `thinking: false`, so the run checks that the model filling `fast` can run with thinking turned off, and every round on `fast` asks for thinking off, including the round in `Ask`. That round reaches `fast` through the `models.use('fast')` call in the preamble, because the choice lasts for the rest of the chain (see [The current model](#the-current-model)).

### Thinking modes

`thinking_mode` describes what the deployment supports. `thinking` describes the choice on a handle. These are the mode checks, before checking any level or budget required to turn thinking on:

| Thinking mode | What the model does | `thinking: true` | `thinking: false` |
|---|---|---|---|
| `never` | always runs with thinking off | refused | met |
| `always` | runs with thinking enabled | met | refused |
| `switchable` | lets each request turn thinking on or off | met, with thinking on | met, with thinking off |
| `nil` | support is unknown | refused | refused |

Enabling thinking asks the deployment to reason. The amount of work and whether any reasoning text comes back are separate questions. `models.infer` returns the visible reply.

### The thinking switch

A role's `thinking` requirement applies to every handle derived from it. With `thinking: true` you can choose an active level the deployment supports, but `thinking = false` conflicts with the role. Resetting the handle with `thinking = "default"` still leaves thinking on. When the role leaves the switch open, the deployment decides until Lua makes a choice.

The declaration that sets the switch is the one in the prompt whose section makes the round. In an executed prompt, a role has the switch that the prompt's own `models:` declares, whatever its caller declares for that role. When the caller declares `strong` with `thinking: false` and the executed prompt declares no `strong`, `models.get('strong').thinking` reads `false` in the caller's sections and `nil` in the executed prompt's, and the caller reads `false` again after the `execute` (see [What crosses an execute](08-jump-and-call.md#what-crosses-an-execute)).

The switch takes effect on a model that can switch thinking per request. A fixed-mode model only ever runs with a matching switch, because `thinking: true` on a `never` model and `thinking: false` on an `always` model refuse the run on its first step.

A role with `thinking: false` sends every request with thinking off, whether a section picks the role with `models.use` or the chain reaches it from an earlier section, and including when the model filling the role is `switchable`. In `boiling-point` above, the preamble's `models.use('fast')` puts the chain on `fast`, and the round in `Ask` runs there, yet it still asks for thinking off.

## How the Host fills and checks roles

After this section you can tell which model fills each role, read a model id, and predict which requirements the run reports as unmet.

````markdown
---
name: two-roles
description: Attaches requirements to two roles that one model fills.
runvil: 0
models:
  strong:
    min_context: 16000
  small:
    thinking: false
---

## Main

```lua
return 'done'
```
````

````text
done
````

On a Host whose map has only a `default` entry, for a model with a context window of at least 16000 tokens that can run with thinking turned off, `strong` and `small` both fall back to that entry. Both requirements are met against that one model, so this run returns `done`.

### The model catalog

The models that fill a prompt's roles come from the Host, not from the prompt file. The Host supplies a model catalog, its list of available models, in which each model is described by its model info and named by a model id, and it passes the run a role map that names a model for each role it fills (see [The role map](#the-role-map)).

`models.available()` returns an array of handles in catalog order. `models.available('chat')` includes only entries marked `chat`. The other filters are `embedding`, `classifier`, `speech`, `transcription`, `image`, and `video`. A catalog handle's `name` is `server/name`. Pass the handle itself to `models.get` or `models.use`; a string in that position names a role.

The [handle fields](#handle-fields) describe the deployment the Host made available for this run. A direct endpoint such as a local Unsloth server can have different limits from another endpoint serving the same model. Ordinary inference can use provider defaults even when the catalog leaves reasoning support unknown. Requesting a specific thinking mode on that deployment fails.

For a recorded prefix the Harness restores the saved catalog and roles. Replay uses recorded replies offline. A live continuation needs the recorded deployment when it reaches a new request. If that deployment is unavailable, the Host can select another one at record zero or start a fresh run. A launch label is for display. The broker or an explicit Host selection determines the binding, even on the first call.

When inspecting a journal, distinguish the requested setting, such as `highest`, from the effective level, such as `high`. Replay compares both, so replacing `highest` with `high` can change the recorded request even if the same level wins. See [Rust Inference](../reference/inference.md) for direct setup and the request API.

### Model ids

A model id pairs a server namespace with a model name, written `server/name`. In `anthropic/claude-sonnet-4-6`, `anthropic` selects the endpoint and `claude-sonnet-4-6` names the model there. The Host [configures the endpoint](16-limits-and-errors.md#direct-endpoint-configuration), including its API root and credentials.

Each part of a model id can be any non-empty text without control characters, so a model name may contain `/`, `.`, `:`, and non-ASCII letters, as in `qwen/qwen3-8b`. Names that mix non-ASCII letters, hyphens, and digits, such as `café-模型`, `valid-alias`, and `claude-sonnet-4-6`, are all valid.

Two rules apply to each part, and a part that breaks one is refused with a reason:

- Each part holds at least one character, and an empty part gives the reason `must not be empty`.
- Each part is free of control characters, judged per Unicode character rather than per byte. Newline, NUL, U+001E, U+007F, and U+0085 are each refused with the reason `must not contain a control character`, while `café-模型` is accepted.

The direct broker splits a selector at its first `/`. For example, `local/qwen/qwen3-8b` and `remote/qwen/qwen3-8b` select different endpoints even though both handles read `qwen/qwen3-8b` for `model_id`. The catalog handle's `name` distinguishes them. Pass that handle to `models.use` to select the exact deployment.

### The role map

The Harness builds the Engine's role map from the Host's selections. An explicit `default` wins, followed by the selected model, then the first catalog entry. That last choice lets a Host configure just a role such as `strong` when its broker lists that model. Three rules govern the completed map the Engine receives:

- A role with no entry of its own uses the `default` entry. A map with only a `default` entry fills all five roles with that model, and a map that also has a `strong` entry gives only `strong` its own model.
- An empty map means the Host has no model. Every role stays empty and the run skips the requirement checks (see [When the role map is empty](#when-the-role-map-is-empty)).
- A non-empty map with no `default` entry is refused, because that entry is what the roles without one fall back to.

The refusal ends the run on its first step with error code `requirements_unmet`. The run skips the declared requirements in that case, so the notice has exactly one model line, in which the caller is the Host:

````text
the environment cannot satisfy this prompt:
- role 'default': requires a model; the caller's role map has no 'default' entry
````

The gap is the caller's, not the prompt's, so the message ends without a location.

Every role gets a binding of its own, named for the role, even when the `default` entry fills it. A handle from `models.get('strong')` reads `strong` for `name` whether `strong` has an entry of its own or falls back to `default`, and its `model_id` is the name part of whichever model fills it.

The broker routes each request by the full model id. For example, if `strong` selects `local/qwen/qwen3-8b`, the OpenAI-compatible client sends `"model": "qwen/qwen3-8b"` to the `local` endpoint. The role handle reads `strong` for `name` and `qwen/qwen3-8b` for `model_id`.

The run fills its roles once, when it is built, and keeps that fill for its whole life. The requirements are checked against that fill later, at the run's first step, after the version check and the argument check. To serve a role with another model, or to clear a shortfall such as a window that is too small, the Host passes a different map when it starts the next run.

### What the run checks

A role's `min_context` and `thinking` are requirements, and at the run's first step, before any section runs, the run checks every declared requirement against the model that fills the role. A role's own entry in the map fills it, and the `default` entry fills every other role, so a requirement on a role with no entry of its own is checked against the `default` model. These two checks are the only role requirements that can refuse the run, and the run makes them only when the Host's map has a `default` entry. A role the prompt does not declare, or declares as `{}`, accepts any model, so it always passes and the notice leaves it out.

An unmet requirement ends the run on its first step with error code `requirements_unmet`, before it reports `run_started` (see [The requirements notice](04-how-a-prompt-runs.md#the-requirements-notice)). The run checks `min_context` and `thinking` separately. A role that fails both gets one notice line for its context and another for its thinking:

````markdown
---
name: analysis
description: Needs a large context window and a thinking model.
runvil: 0
models:
  strong:
    min_context: 200000
    thinking: true
---

## Main

```lua
return 'done'
```
````

On a Host whose model for `strong` has a 32000-token context window and never thinks, the run fails with error code `requirements_unmet` at its first step, before any of the prompt's blocks run, and its message is the requirements notice, followed by the location of the prompt's `models:` line:

````text
the environment cannot satisfy this prompt:
- role 'strong': requires a context of at least 200000 tokens; the model filling it provides 32000
- role 'strong': requires 'thinking: true'; the thinking capability of the model filling it is Never (at analysis.md:5)
````

The notice opens with the line `the environment cannot satisfy this prompt:`, followed by one `- ` line per unmet check (see [The requirements notice](04-how-a-prompt-runs.md#the-requirements-notice)). Each unmet line names the role by its role name, shown as `role '{role}'` in every line form. The model lines come after any lines about Packs, in role order, `default`, `strong`, `small`, `fast`, `creative`, and for one role the context line comes before the thinking line.

The check covers every prompt the parse read: the run's own prompt, and each prompt that it lists under `prompts:` or that one of those lists (see [Listing prompts under `prompts:`](08-jump-and-call.md#listing-prompts-under-prompts)). A listed prompt's `models:` requirements are checked against the same models, whether or not the run ever executes that prompt, and a line about a listed prompt's role starts with that prompt's name. When `plan.md` lists a prompt `review.md` that declares `strong` with `min_context: 200000`, a run of `plan.md` on a Host whose model has an 8192-token context window is refused with the line `- review.md: role 'strong': requires a context of at least 200000 tokens; the model filling it provides 8192`, and the message ends with the location of the `models:` line of `review.md`. The role lines of the run's own prompt come first, then those of each listed prompt, in the order of the prompts' names (see [How the gaps are gathered](04-how-a-prompt-runs.md#how-the-gaps-are-gathered)).

### The context check

The minimum is inclusive: `min_context: 200000` passes on a deployment with a reported window of exactly 200000 tokens. An unknown window fails the check with `none` for the actual size. A fallback estimate used to plan a request cannot satisfy this requirement.

When a role's `min_context` is above the filling model's context window, the run records an unmet context-minimum requirement that names the role and gives the required and actual sizes, and the run is refused on its first step. The line takes this form:

````text
- role '{role}': requires a context of at least {required} tokens; the model filling it provides {actual}
````

So `strong` with `min_context: 200000` on a 32000-token model is refused with required 200000 and actual 32000. A role `fast` that needs 200000 tokens on that model makes the whole message read `the environment cannot satisfy this prompt:` followed by `- role 'fast': requires a context of at least 200000 tokens; the model filling it provides 32000` and the location of the prompt's `models:` line, ` (at {file}:{line})`.

### The thinking check

When the deployment cannot honor the switch, `{required}` is `thinking: true` or `thinking: false` and `{actual}` is `Never`, `Always` or `none` for unknown support:

````text
- role '{role}': requires '{required}'; the thinking capability of the model filling it is {actual}
````

The Engine also checks what the deployment needs to honor the switch. For example, if turning thinking on requires a default effort, that default must be known and active. A missing default or an invalid required budget gives a notice with the setting error after the requirement. A section's `pcall` can catch a rejected Lua option, but this check runs before the section starts.

### When the role map is empty

````markdown
---
name: unread
description: Declares a requirement but never asks a model for a reply.
runvil: 0
models:
  strong:
    min_context: 200000
---

This prose is never sent to a model.

## Main

```lua
return 'ok'
```
````

On a Host that starts a run without a model, the run returns:

````text
ok
````

When the Host starts a run without a model, the role map is empty, so the run leaves every role empty and skips the requirement checks, and the run starts even when a role has a `min_context`. This prompt declares a requirement on `strong`, but its one section never asks a model for a reply, and the line above `Main` sits in a [preamble](02-file-structure.md#the-preamble) with no Lua, so it is commentary that the run skips. The run therefore still succeeds.

The run starts in this case with every role empty. Selecting a role with `models.use` or `models.get` then raises an error that names the role, and `models.current()` raises its own, where the caller in both is the Host:

````text
the caller supplied no model for the strong role
the caller supplied no model
````

`models.use('strong')` and `models.get('strong')` give the first message, and `models.current()` gives the second. `models.infer` and `models.loop` with no model handle raise the missing-model error instead (see [The missing-model error](#the-missing-model-error)). So the requirements check passes for a prompt on a Host with no model, and the run fails later, when a section asks for one.

## The current model

After this section you can say which model a round runs on, read it back, and tell which model a section started by `call`, a spawned task, a fanout arm, or a prompt run with `execute` starts on.

````markdown
---
name: current
description: Switches model in the preamble and reads it in a section.
runvil: 0
---

```lua
models.use('strong')
```

## Check

```lua
return models.current().name
```
````

````text
strong
````

The current model is the model a round runs on when the call leaves the model out, such as `models.infer(prose)`. `models.use` sets it and `models.current()` reads it. It belongs to a chain, not to a section: the preamble's `models.use('strong')` set it, and `Check`, a different section, still sees it.

A chain is a walk with its own entries (see [The main walk as a chain](04-how-a-prompt-runs.md#the-main-walk-as-a-chain)). The main walk is one chain, a section run through `call` begins another, a prompt run with `execute` begins another, and each spawned task is a chain of its own.

### Where a chain starts

Each chain starts on a model the run decides when it begins:

- The main walk, which is the root chain, starts on the `default` role's model, or with that role empty when the Host gave none. A `models.use` lasts for the rest of its chain, so one in the preamble chooses the model for every section the walk enters after it, as `current` shows, because the preamble and those sections are entries of the same chain. A `jump` between sections stays in one chain too, so it keeps the current model.
- A section run through `call` starts on a copy of its caller's current model, taken when the `call` is dispatched.
- A spawned task starts on a copy of its spawner's current model, taken when the spawn is dispatched. Every fanout arm is a spawned task, so arms start the same way.
- A prompt run with `execute` starts on the `default` role's model, whatever model its caller is on (see [Children and fanout arms](#children-and-fanout-arms)).

Every section a chain enters runs on whatever model the chain is on, so the first section of a prompt that never calls `models.use` runs on `default`. Because the selection lasts across sections, a `models.use('strong')` in one section leaves every later section of the chain on `strong`. To limit a switch to one section, switch back at the end of the section with a handle you saved from `models.current()`.

### Reading the current model with `models.current`

`models.current()` returns a model handle for the chain's current model: the model the last `models.use` in the chain chose, with the options that call set, or the model the chain started on. It is called with empty parentheses, and each call builds a fresh handle that freezes the model at that moment (see [A handle's frozen binding](#a-handles-frozen-binding)). Saving the handle and passing it to `models.use` later puts the chain back on it, options included:

````markdown
---
name: restore
description: Switches to the creative role and back.
runvil: 0
---

## Main

```lua
local previous = models.current()
models.use('creative')
local inside = models.current().name
models.use(previous)
return previous.name .. '|' .. inside .. '|' .. models.current().name
```
````

````text
default|creative|default
````

The chain starts on `default`, so `previous` reads `default`. After `models.use('creative')` the current model reads `creative`, and `models.use(previous)` puts the chain back on `default`. When the Host gave no model, `models.current()` raises an error (see [When the role map is empty](#when-the-role-map-is-empty)).

### Children and fanout arms

A section run through `call`, a spawned task, and every fanout arm start on a copy of their parent's current model, taken when the call or the spawn is dispatched. After the copy the two chains are independent: a `models.use` in the child changes only the child and the chains it starts, and the parent and every sibling keep their own current model.

````markdown
---
name: children
description: Shows that a child's switch never reaches its parent.
runvil: 0
---

## Main

```lua
models.use('strong')
local report = call('Child')
return models.current().name .. '|' .. report
```

### Child

```lua
local start = models.current().name
models.use('fast')
return start .. '>' .. models.current().name
```
````

````text
strong|strong>fast
````

`Child` starts on `strong`, the model its caller was on, switches to `fast`, and returns. The caller is still on `strong` afterwards.

A task that waits in the queue under a concurrency limit (see [Concurrency slots](15-tasks.md#concurrency-slots)) starts on the model its parent had when the task was spawned, not on the model the parent has when the scheduler admits it. If a parent spawns two tasks on `strong` and then switches to `fast`, the task still queued runs on `strong`. All the arms of one fanout start on the same model as one another.

To run every arm of a fanout on a model you choose while the parent keeps its current model, give `tasks.fanout` the model first. The form is covered with fanout in [the model-first form of `tasks.fanout`](14-fanout.md#running-arms-on-a-model).

A prompt run with `execute` starts differently. Its caller's current model stays with the caller: the executed prompt starts on the `default` role, whatever model the caller is on, and a `models.use` inside it never reaches the caller (see [What crosses an execute](08-jump-and-call.md#what-crosses-an-execute)):

````markdown
---
name: helper
description: Reports the model it starts on and then switches.
runvil: 0
---

## Only

```lua
local start = models.current().name
models.use('fast')
return start .. '>' .. models.current().name
```
````

````markdown
---
name: delegate
description: Shows that an executed prompt starts on the default role.
runvil: 0
prompts:
  - helper.md
---

## Main

```lua
models.use('strong')
local report = execute('helper.md')
return models.current().name .. '|' .. report
```
````

````text
strong|default>fast
````

`helper.md` starts on `default` although `Main` executes it from `strong`, and its switch to `fast` ends with it. The caller's current model is the same after the `execute` as before, so `Main` still reads `strong`.

## Selecting a role with `models.use`

After this section you can run one part of a prompt on a different role from the rest, switch to a saved handle, and read the error a rejected call raises.

````markdown
---
name: tagline
description: Drafts a tagline on the creative role and critiques it on the strong role.
runvil: 0
---

## Draft

```lua
models.use('creative')
```

Write a tagline for a bicycle shop.

```lua
var.tagline = models.infer(prose)
```

## Critique

```lua
models.use('strong')
```

Critique this tagline in one sentence: {{ var.tagline }}

```lua
return models.infer(prose)
```
````

`Draft` calls `models.use('creative')` in its first block, so the round in its last block runs on `creative`. `Critique` calls `models.use('strong')`, so its round runs on `strong`, and the critique becomes the run result. A section that makes no `models.use` call of its own runs on whatever model its chain is on (see [The current model](#the-current-model)).

`models.use(target, options?)` selects a model for the rest of the chain and returns a model handle for it. The `target` is one of the five role names, written as a string, or a model handle. The selection becomes the chain's current model, together with any options passed with it. After `models.use`, the rounds that follow in the chain that name no model, such as `models.infer(prose)`, run on the selected model, in the same section and in every later section of the chain until the next `models.use`. So after `models.use('strong')`, the next `models.infer('ping')` goes to the model that fills `strong`.

`models.use` takes effect as a plain statement, so you can write it alone in its own `lua` block before the prose and the round it governs, without keeping its return value, as `Draft` and `Critique` do. When you keep the handle, its `label` and `name` fields describe the role:

````markdown
---
name: label-check
description: Reads a selected role's label and name.
runvil: 0
---

## Main

```lua
local h = models.use('strong')
return h.label .. '|' .. h.name
```
````

````text
strong|strong
````

Roles are filled before a section's Lua runs, and `models.use` chooses among those already-filled roles by name.

### Changing the selection within a section

Calling `models.use` again partway through a section replaces the selection for subsequent calls. A running `models.loop` keeps the model and settings it started with. In `tagline`, this one section could replace `Draft` and `Critique`:

````markdown
## Review

```lua
models.use('creative')
var.tagline = models.infer('Write a tagline for a bicycle shop.')
models.use('strong')
return models.infer('Critique this tagline in one sentence: ' .. var.tagline)
```
````

The first round runs on `creative` and the second on `strong`. `models.use` switches the model that later [`models.loop`](11-conversations.md#starting-a-conversation) calls send to in the same way, so a `models.loop` that follows `models.use('fast')` sends its requests to the model that fills `fast`.

Selecting the same role again is allowed, and a plain re-selection clears the earlier options. So `models.use('strong', { temperature = 0.5, max_tokens = 64 })` followed by `models.use('strong')` leaves the chain on `strong` with `temperature` and `max_tokens` both unset.

### Selecting a handle

`models.use(handle)` selects the model a handle was made for, which is how you return to a model you saved. The handle's own frozen binding is used as it is, so `models.use(previous)` puts the chain back on the model and the options `previous` was made with (see [Reading the current model with `models.current`](#reading-the-current-model-with-modelscurrent)).

The output cap and temperature inherit separately. On a deployment that accepts this temperature and cap:

````markdown
## Main

```lua
local base = models.use('strong', { max_tokens = 128 })
local h = models.use(base, { temperature = 0.2 })
return tostring(h.temperature) .. '|' .. tostring(h.max_tokens)
```
````

````text
0.2|128
````

A role name starts from the role's own binding, where both sampling options are unset, so `models.use('strong')` clears the options an earlier call set. [How long sampling options last](#how-long-sampling-options-last) covers that rule.

### Deriving a handle

`models.get(target, options)` and `models.use(target, options)` start from the same place: the original binding for a role name, or the settings already on a handle. Each returns a new handle. An omitted option or a `nil` value leaves the choice to inheritance.

````lua
local base = models.get('strong', { max_tokens = 4096 })
local deep = models.get(base, { effort = 'highest' })
local shorter = models.get(deep, { max_tokens = 2048 })
local light = models.get(shorter, { effort = 'lowest' })
local usual = models.get(light, { thinking = 'default' })
````

Here `shorter` keeps `deep`'s effort. `light` keeps the 2048-token cap but asks for the lowest active effort. `usual` keeps that cap and returns to the role's normal reasoning settings. Passing `usual` to `models.use` selects it. All the earlier handles still work as before.

`thinking`, `effort` and `thinking_budget` form one group. Supplying any of them replaces the entire inherited group. For example, setting an effort on a budgeted handle drops the earlier budget. Setting `effort = nil` alone leaves the budget in place.

- `thinking = true` requests the deployment's supported on mode. It can select a required active level or native budget. `thinking = false` requires actual off.
- `effort` or `thinking_budget` normally requests thinking on. A deployment that controls response effort independently can honor effort with thinking off. A budget always needs thinking on.
- `thinking_budget` takes a whole number from 1 to 4294967295 within the advertised bounds. Some deployments require a generation cap strictly greater than the budget. Supply both effort and budget in the same table only when the deployment honors both independently. Runvil never converts levels to token counts.
- `thinking = "default"` must be the only reasoning choice in the table. You can still set `temperature` or `max_tokens` alongside it. The role's [thinking requirement](#the-thinking-requirement) remains binding.

### Which model a round uses

A round that names no model runs on the chain's current model, which is picked in a fixed order:

1. The chain's latest `models.use`.
2. Otherwise, the model the chain started on (see [Where a chain starts](#where-a-chain-starts)): the `default` role's model for the main walk and for a prompt run with `execute`, and a copy of the parent's current model for a `call` child, a spawned task, or a fanout arm.
3. Otherwise, the missing-model error, which the round raises only when the Host gave the run none.

A round that names a model with a handle, as in `models.infer(handle, prompt)`, runs on that handle and leaves the current model alone.

A `models.use` selection lasts until the next `models.use` in its chain. It reaches the sections that follow, including the options it set, so a later section's rounds send the same `temperature` and `max_tokens` until a plain `models.use(role)` replaces the selection. A `models.use` call in the preamble selects for the rest of the preamble and for every section the walk enters afterward, because the preamble and those sections are entries of the same chain. [When a prompt needs a role](#when-a-prompt-needs-a-role) covers the one case where a round has no model.

### The effective model

The chain's effective model is the selected role's or handle's binding with the `models.use` options applied on top. The options shape the chain's rounds alone, and the role itself stays unchanged, so after `models.use('strong', { temperature = 0.5, max_tokens = 64 })`, `models.get('strong')` still reads `temperature` and `max_tokens` as `nil`.

`models.use` takes at most two arguments: a target and an optional options table such as `{ temperature = 0, max_tokens = 256 }`. With the table left out, or `nil` passed, a role name starts with both sampling options unset and a handle keeps its own settings. See [Deriving a handle](#deriving-a-handle) for reasoning choices and [Sampling options on `models.use`](#sampling-options-on-modelsuse) for temperature and output limits.

### Rejected calls

[`pcall`](05-lua-environment.md#raising-and-catching-errors) catches a rejected selection at the call site. An unknown role is an ordinary Lua runtime error:

````markdown
---
name: ghost
description: Catches the selection of a name that is not a role.
runvil: 0
---

## Main

```lua
local ok, err = pcall(function() return models.use('reviewer') end)
return err.kind .. '|' .. tostring(err)
```
````

````text
lua|ghost.md:10: models.use label "reviewer" is not a model role: expected default, strong, small, fast or creative. The Lua code failed at runtime. Fix the code at this location.
````

`models.use` rejects a call in these ways, each with an error value of kind `lua`:

| Mistake | Message | What the message names |
|---|---|---|
| a first argument that is neither a string nor a model handle | `models.use takes a model role name or a model handle, got {type}` | the Lua type of the value |
| a string that is not one of the five role names | `models.use label "{label}" is not a model role: expected default, strong, small, fast or creative` | the label and the five roles |
| a role the Host gave no model | `the caller supplied no model for the {role} role` | the role |
| more than two arguments | `models.use takes at most 2 arguments, got {n}` | the argument count |

In the first row, `{type}` is the Lua type name of the value given, where integers and floats both read `number`, so `models.use(5)` gives `models.use takes a model role name or a model handle, got number`, a userdata that is not a model handle reads `userdata`, and `json.null` reads `lightuserdata`. A call with a third argument after the options table gives `models.use takes at most 2 arguments, got 3`.

`models.use` checks its target first and its options second, and it records the selection only after every check passes. So an unknown role name is reported even when the options are also bad, and a rejected call leaves the chain's current model unchanged. [Sampling option errors](#sampling-option-errors) lists the option messages.

An unknown role gives `lua_runtime`. An invalid setting gives `kind = "lua"` and `code = "invalid_value"`. For an effort fallback, check both [`reason` and `name`](16-limits-and-errors.md#model-setting-errors), as in [Moving a review to another deployment](#moving-a-review-to-another-deployment).

## Sampling options on `models.use`

Use `models.use` to set the sampling temperature and reply cap for subsequent calls, or `models.get` to set them on a handle. The examples here assume a deployment that accepts these settings.

````markdown
---
name: slogan
description: Writes a bakery slogan at a low temperature
runvil: 0
---

## Write

```lua
models.use('default', { temperature = 0.3, max_tokens = 256 })
```

Write a slogan for a bakery.

```lua
return models.infer(prose)
```
````

The prologue selects the `default` role and passes `models.use` a second argument, an options table. The epilog's model round then asks the model for a temperature of 0.3 and caps its reply at 256 generated tokens, and the reply becomes the run result.

With these settings omitted, the provider chooses its defaults, except when the transport requires an explicit output cap. In that case Runvil supplies the required cap. The handle shows your requested `max_tokens` and `temperature`, so an omitted cap can read `nil` even when the transport sends one.

### Reading sampling options back

Replace the `Write` section of `slogan` with this one:

````markdown
## Write

```lua
local h = models.use('default', { temperature = 0.3, max_tokens = 256 })
return tostring(h.temperature) .. '|' .. tostring(h.max_tokens)
```
````

````text
0.3|256
````

`models.use` still selects `default`, and the model handle it returns reads the options back as `h.temperature` and `h.max_tokens` (see [Model handles](#model-handles)). The options apply both to model rounds on the selection and to rounds on that handle.

Starting from a role, an omitted sampling option reads as `nil`:

````markdown
## Write

```lua
local h = models.use('default', { temperature = 0 })
return tostring(h.temperature == 0) .. '|' .. tostring(h.max_tokens)
```
````

````text
true|nil
````

Rounds on this selection ask for a temperature of 0 and use the normal output limit. Lua accepts an integer or a float. A deployment can set a lower temperature ceiling, refuse the control or require thinking off.

### How long sampling options last

````markdown
## Write

```lua
local careful = models.use('default', { temperature = 0 })
models.use('default')
return models.infer(careful, 'Write a slogan for a bakery.')
```
````

The second `models.use` call selects `default` again and passes the role alone, so the chain's selection now has both options unset. The round on `careful` still asks for a temperature of 0, because a handle keeps the options it was made with.

Sampling options follow these rules:

- The options stay on the chain's selection. They apply to every following model round in the chain that names no model, in this section and in the sections after it, such as `models.infer(prose)` and each round of a `models.loop` conversation (see [Starting a conversation](11-conversations.md#starting-a-conversation)), until the next `models.use` call replaces the selection. A `call` child, a spawned task, and a fanout arm start on a copy of the parent's selection with its options, and their own `models.use` calls never reach the parent (see [Children and fanout arms](#children-and-fanout-arms)). A prompt run with `execute` starts on the `default` role with both options unset.
- A later plain `models.use(role)` starts from the role again. The handle from `models.use('default')` reads `nil` for both `temperature` and `max_tokens`.
- The handle a `models.use` call returns keeps that call's options for every round on it, `models.infer(h, prompt)` and each round of `models.loop(h)`, even after a later `models.use` changes the chain's selection.
- `models.get('strong')` starts fresh from the role. `models.get(models.current(), { max_tokens = 2048 })` instead keeps the current temperature and reasoning choices on a new handle.

### Sampling option values

The same options table accepts [reasoning settings](#deriving-a-handle) and these sampling settings. Keys are strings.

| Option | Accepted values | Sent as | Read back as |
| --- | --- | --- | --- |
| `temperature` | A finite number from 0.0 to 2.0 inclusive, such as `0`, `0.7`, or `2.0` | The sampling temperature | `h.temperature`, a number |
| `max_tokens` | A whole number from 1 to 4294967295, written as a Lua integer or an integral float such as `1024.0` | The response token limit | `h.max_tokens`, a positive integer |

The cap applies per model request, including each round of a loop. It must fit `max_output` when known and leave room for input in a shared window. See [The output reserve](11-conversations.md#the-output-reserve).

### Sampling option errors

````markdown
## Write

```lua
local ok, err = pcall(models.use, 'default', var.options)
if not ok then
  return err.kind .. ': ' .. tostring(err)
end
return models.infer('Write a slogan for a bakery.')
```
````

With a valid table or `nil` in `var.options`, the block makes its round. A string instead of a table fails at selection. `models.get` checks the same options and names itself in the message. These are examples of the details reported:

| Problem | Message |
| --- | --- |
| The second argument is neither a table nor `nil` | `models.use options must be a table, got {type}` |
| The options table is an unreadable [weak table](05-lua-environment.md#weak-tables) | `models.use options cannot be read ({detail})` |
| A key is not a string, including a positional entry | `models.use option names must be strings, got {type}` |
| An unknown option | `models.use option "{other}" is unknown: expected temperature, max_tokens, thinking, effort or thinking_budget` |
| `temperature` is not a number | `models.use option temperature must be a number, got {actual}` |
| `temperature` is NaN or infinite | `models.use option temperature must be finite, got {actual}` |
| `temperature` is below 0.0 or above 2.0 | `models.use option temperature {value} is outside the supported range [0.0, 2.0]` |
| `max_tokens` is not a whole number from 1 to 4294967295 | `models.use option max_tokens must be an integer in [1, 4294967295], got {actual}` |

In these messages, `{type}` is the Lua type name of the value given, such as `string` or `integer`, and `{other}` is the unknown option name. When `temperature` is not a number, `{actual}` is the Lua type name of the value given, and in the finite message, `{actual}` is the value given, such as `NaN`. Finiteness is checked before the range, so an infinite temperature gets the finite message rather than the range message. In the range message, `{value}` prints the way a float prints, so a trailing `.0` is dropped: `temperature = 3` and `temperature = 3.0` both give `3`, and `temperature = 2.5` gives `2.5`. In the `max_tokens` message, `{actual}` is the number given, such as `0`, `-1`, or `1.5`, or the type name of a value that is not a number, such as `string`.

When an options table holds more than one bad entry, `models.use` reports the same one on every run: the one whose key comes first. Boolean keys come first, then number keys by value, then string names in bytewise order, and then every other key by its type name. So a `boolean` key is reported before an `integer` key, the key `1.5` before the key `2`, a number key before a bad `temperature`, a bad `max_tokens` before a bad `temperature`, and a table key last of all.

## Model handles

You can inspect the model a handle stands for and run model rounds on it.

````markdown
---
name: inspect
description: Reads a model handle's fields
runvil: 0
models:
  strong:
    thinking: true
---

## Look

```lua
local h = models.get('strong')
return h.name .. '|' .. h.model_id .. '|' .. tostring(h.thinking)
```
````

On a Host whose map gives `strong` the model `anthropic/claude-sonnet-4-6`, and that model can think, the run result is:

````text
strong|claude-sonnet-4-6|true
````

`models.get('strong')` returns the `strong` role's handle (see [Getting handles with `models.get`](#getting-handles-with-modelsget)), and the block reads three of its fields to inspect the role without running a model round.

A model handle is frozen Lua userdata. `models.use`, `models.get` and `models.current` each return a handle, and `models.available` returns an array of them. Pass a handle first to `models.infer(model, prompt)`, `models.loop(model)`, `models.compact(model)` or [`tasks.fanout(model, worker, collection)`](14-fanout.md#running-arms-on-a-model).

### Handle fields

Read the selection to find out what a call will ask for. `nil` for a reasoning choice leaves that choice to the deployment.

| Field | What it reads |
| --- | --- |
| `thinking` | Resolved on (`true`), off (`false`) or `nil` |
| `effort` | Resolved literal level, such as `high`, or `nil` |
| `thinking_budget` | Selected native reasoning budget in tokens, or `nil` |
| `temperature` | Requested or inherited temperature, or `nil` |
| `max_tokens` | Requested or inherited generation cap, or `nil` |

These fields describe the model and its capabilities. They stay the same when you derive a handle:

| Field | What it reads |
| --- | --- |
| `name`, `label` | The same string: the role name even on fallback, or `server/name` on a catalog handle |
| `model_id` | The name part of the [model id](#model-ids) |
| `description` | The catalog description, possibly empty |
| `provider`, `kind` | Provider id and workload kind, each `nil` when unknown |
| `images`, `voices` | A boolean for image input and an array of voice names |
| `thinking_mode` | `always`, `never`, `switchable` or `nil` when unknown |
| `effort_levels` | Read-only array of active levels from least to most effort. It can be empty, or `nil` when thinking support and levels are unknown |
| `default_effort` | Known default active level when thinking is enabled, or `nil` |
| `budget_range` | Read-only inclusive bounds `budget_range.min` and `budget_range.max`, or `nil` when a native range is unavailable |
| `context` | Reported deployment window in tokens, or `nil` |
| `context_kind` | `shared` for input and generation together, `independent` for input alone, or `nil` when the window is unknown |
| `max_output` | Deployment ceiling for one generation, or `nil` |

For example, `h.default_effort` can read `medium` while `h.effort` reads `nil`. Only a choice or a required on setting selects a level. You can inspect these fields before offering a choice to a user. For an ordinary model call, `models.get` checks the combination for you.

### A handle's frozen binding

````markdown
---
name: second-opinion
description: Asks the strong role while the chain stays on the default role
runvil: 0
---

## Check

```lua
return models.infer(models.get('strong'), 'ping')
```
````

The chain starts on `default`, so a round in `Check` that names no model would run on `default`. The round on the `strong` handle still sends its request to the model that fills `strong`.

A model handle holds a frozen binding: the endpoint, model and settings fixed when the handle was made. A handle for `strong` bound to `anthropic/claude-sonnet-4-6` keeps that deployment through every later change to the chain's current model. Two `models.loop(other)` calls both use the deployment and settings bound to `other`.

### Read-only handle fields

Reading an unknown field or assigning to a handle field raises a Lua error. A handle has fields rather than methods: write `models.infer(h, prose)`. Copying the fields to a Lua table gives you data, not a handle. To change settings, [derive a handle](#deriving-a-handle).

## Getting handles with `models.get`

You can get the model handle for any of the five roles and leave the chain's current model as it is.

````markdown
---
name: review
description: Asks the strong role without switching to it
runvil: 0
---

## Ask

```lua
return models.infer(models.get('strong'), 'ping')
```
````

`models.get(target, options?)` takes a role name or a handle. Here the call passes just a role name and uses the returned handle for one round. See [Deriving a handle](#deriving-a-handle) for the options.

`Ask` never calls `models.use`, so the chain stays on `default`. The round still runs on `strong`, because a round given a handle runs on that handle's frozen binding rather than on the chain's current model.

### `models.get` keeps the selection

````markdown
---
name: bread-review
description: Drafts on the default role and checks on the strong role
runvil: 0
---

## Draft

Summarize why bread rises.

```lua
local strong = models.get('strong')
local summary = models.infer(prose)
return models.infer(strong, 'Name the weakest claim in this summary: ' .. summary)
```
````

`models.get` returns a role's handle without selecting it. The chain's current model stays as it was, so `models.infer(prose)` after it still goes to the current model, here `default`, and only the round given the `strong` handle uses the `strong` role.

`models.get('strong')` starts with the role's own settings, whatever the chain has selected. To keep the chain's settings and adjust one, pass `models.current()` as the target instead.

`models.get` returns the same kind of model handle as `models.use` and `models.current`, a Lua userdata, so `type(models.get('fast'))` is `'userdata'`. You can store it and run several rounds on it, as in `local other = models.get('fast')` followed by `models.loop(other)`. Model roles are reachable through `models.get` from a walked section, from a section run through `call` (see [Calling a section](08-jump-and-call.md#calling-a-section)), and from fanout arms (see [What an arm sees](14-fanout.md#what-an-arm-sees)) alike.

### Catching an unknown role label

````markdown
---
name: ask-role
description: Asks whichever role the text argument names
runvil: 0
---

## Ask

Say hello.

```lua
local ok, h = pcall(models.get, args.text)
if not ok then
  return 'unknown role: ' .. tostring(h)
end
return models.infer(h, prose)
```
````

The role name arrives as the run's `text` argument, which the block reads as `args.text` (see [Reading arguments from `args`](06-arguments.md#reading-arguments-from-args)). The arguments `{"text":"reviewer"}` give a name outside the five roles, `pcall` catches the failure, and the block falls back instead of failing:

````text
unknown role: ask-role.md:12: models.get label "reviewer" is not a model role: expected default, strong, small, fast or creative. The Lua code failed at runtime. Fix the code at this location.
````

With the arguments `{"text":"strong"}`, the block runs one round on the `strong` role.

A failing `models.get` call caught by `pcall` or `xpcall` yields an error value whose `kind` is `lua`, whose `message` is the file and line of the call, then the rejection text, then the fixed prose for a Lua runtime failure, and whose `tostring` is that message. An `xpcall` handler sees the same error value.

### `models.get` errors and check order

A name outside the five roles fails `models.get` with an error value of kind `lua` whose message holds the rejection `models.get label "{label}" is not a model role: expected default, strong, small, fast or creative`, where `{label}` is the name passed. A name whose bytes are not valid UTF-8 fails with the rejection `models.get label must be a valid UTF-8 string`. The rejection reads the same wherever the call runs: on the main walk, inside a fanout arm, or in a run with no model. A role the Host gave no model fails with `the caller supplied no model for the {role} role`.

Both functions check the target first. For a string they check the role name and its binding. For a handle they use its frozen binding. Then they check the argument count, read the options and validate the resulting selection.

## Running a round with `models.infer`

You can send one prompt to a model in a single round and use the reply as a Lua string.

````markdown
---
name: bakery
description: Asks the model for a bakery slogan
runvil: 0
---

## Write

Write a slogan for a bakery.

```lua
return models.infer(prose)
```
````

`return models.infer(prose)` sends the section's prose, the rendered Markdown above the block (see [Pending prose and the `prose` global](03-blocks-and-prose.md#pending-prose-and-the-prose-global)), to the model in one round and makes the reply the section's result. In this one-section prompt, the run result is whatever the model replies. The call leaves the model out, so it runs on the chain's current model, which here is the `default` role's.

Each `models.infer` call is one infer round: a model round on a fresh conversation whose only message is the prompt, sent as a single message with the `user` message role. The model receives that one message alone, with earlier rounds and the rest of the section left out. An infer round never reads or changes the section entry's `messages` list (see [Starting a conversation](11-conversations.md#starting-a-conversation)), leaves the tool list out of its request, and works inside a loop's tool handlers, where a loop cannot start.

### Which model an infer round uses

`models.infer(prompt)` runs on the chain's current model, which it looks up when the call runs, in the order [Which model a round uses](#which-model-a-round-uses) gives. In `bakery`, that is `default`, the model the chain starts on.

`models.infer(model, prompt)` sends the prompt using that handle's frozen model and settings. The chain's current model stays as it was:

````markdown
## Write

```lua
return models.infer(models.get('fast'), 'say hello')
```
````

The handle form returns the reply as a plain Lua string, just as the one-argument form does. It runs on the handle's frozen binding even when the chain has switched to another role. A handle needs the Host to have given its role a model in the first place (see [When the role map is empty](#when-the-role-map-is-empty)).

### Infer prompts and replies

`models.infer` has two forms. `models.infer(prompt)` takes the prompt string and runs on the chain's current model, and `models.infer(model, prompt)` takes a model handle first and runs on that handle. Any other number of arguments is refused with `models.infer takes (prompt) or (model, prompt)` (see [Infer call-shape errors](#infer-call-shape-errors)). The prompt can be any Lua string: a literal such as `models.infer('hi')`, text read from the store such as `models.infer(store.read('note.md'))` (see [Writing and reading files](09-the-store.md#writing-and-reading-files)), or a string built from earlier results:

````lua
local inner = call('../Inner')
return models.infer('outer saw: ' .. inner)
````

Here `inner` holds the text that `call('../Inner')` returned, and the model receives `outer saw: ` followed by it.

The reply comes back as a plain Lua string, which the block can concatenate with `..`, compare, store in `var`, pass to `tostring`, or `return` as the section's or the run's result. Replace the `Write` section of `bakery` with this one:

````markdown
## Write

Write a slogan for a bakery.

```lua
var.draft = models.infer(prose)
return models.infer('Shorten this slogan: ' .. var.draft)
```
````

You can call `models.infer` more than once in a section. Each call is its own model round, issued only after the previous one is answered, and each `models.infer` call makes exactly one completion request to the model, so two calls make two requests, whether they sit in one section or in two.

`models.infer` is a suspending call, a Lua function on the `models` table. The block pauses while the round runs and resumes at its next statement once the reply arrives, so the section goes on only after the round is answered.

`models.infer` works inside `pcall`. The block still pauses for the round, and when the round succeeds, `pcall` returns `true` and the reply text:

````lua
local ok, text = pcall(function() return models.infer('hi') end)
````

### What an infer round leaves out

An infer round only sends the prompt and returns the reply:

- `models.infer` sends one round without local tools. A reply asking for a local tool fails (see [Errors from the model backend](#errors-from-the-model-backend)). To let the model use tools, offer them before the first [conversation loop](11-conversations.md#starting-a-conversation), append the request to `messages` and run `models.loop(h)` with your chosen handle. Use [a separate section](08-jump-and-call.md#calling-a-section) only when you need a separate conversation or tool set.
- The reply comes back whole as the call's return value, and the run's live output leaves it out while the model is still writing.
- The returned value holds only the reply text, and any reasoning text the model backend supplies stays out of it.
- A round cut off at the generation cap, such as one limited by a `max_tokens` option, still returns the text the model produced up to that point.
- The round leaves every global as it was, `sys` included, so `sys` reads the same before and after it (see [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys)).

### Infer rounds in tasks and arms

A section running as a spawned task (see [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn)) can call `models.infer` to make its own model request, such as `models.infer('child work')` in a `Child` section, and return the reply as the task's result. A fanout arm (see [What an arm sees](14-fanout.md#what-an-arm-sees)) can call `models.infer` too, such as `models.infer(prose)`, and each call makes exactly one model round whose reply the arm can return. A task or an arm starts on a copy of its parent's current model, so a `models.infer(prompt)` call there runs on that model until the task or arm calls `models.use` itself (see [Children and fanout arms](#children-and-fanout-arms)).

## Infer errors and the missing-model error

You can catch a failed infer call, branch on its error kind, and recognize the missing-model error.

````markdown
---
name: careful
description: Falls back when a model round fails
runvil: 0
---

## Write

Write a slogan for a bakery.

```lua
local ok, result = pcall(models.infer, prose)
if not ok then
  return 'skipped (' .. result.kind .. ')'
end
return result
```
````

When the round succeeds, `pcall` returns `true` and the reply, and the reply is the run result. When the round fails, `pcall` returns `false` and an error value, and the block returns `skipped (` followed by the error's kind and `)`.

A failed `models.infer` call raises an error value that you catch with `pcall` and branch on by its `kind` (see [Error values](05-lua-environment.md#error-values)). The errors fall into three groups: call-shape errors, errors from the model backend, and the missing-model error.

### Infer call-shape errors

Each infer form checks its arguments before any model request is made, and a bad argument raises an error value of kind `lua` at the call site, where `pcall` catches it. The checks run in this order: whether the first argument is a model handle, then the argument count for that shape, where a trailing `nil` counts as an argument, then the prompt.

| Condition | Message |
| --- | --- |
| A model handle first and more than two arguments, or anything else first and more than one argument, a trailing `nil` included | `models.infer takes (prompt) or (model, prompt)` |
| The prompt is missing or is not a string | `prompt must be a string, got {type}` |
| The prompt is not valid UTF-8 | `prompt must be a valid UTF-8 string` |

So an extra argument after the prompt, such as an options table, gets the first message, and so does a table that copies a handle's fields standing where the handle goes, because a table is not a model handle. In the prompt message, `{type}` is the Lua type name of the value given, so a missing prompt gives `prompt must be a string, got nil`, an integer gives `got integer`, and a float gives `got number`.

Set options on `models.get` or `models.use` before calling `models.infer`. An extra argument raises `models.infer takes (prompt) or (model, prompt)` at the call site.

`models.loop` and `models.compact` take `()` or `(model)` and check their arguments the same way, counting a trailing `nil` (see [Starting a conversation](11-conversations.md#starting-a-conversation)).

### Errors from the model backend

An infer call leaves the tool list out of its request, so it never dispatches tools. A model that replies to an infer round with tool calls fails the call with an error value of kind `model_failure` whose message is the file and line of the `models.infer` call, then this text:

````text
the model backend sent a reply that could not be understood: the round sent tool calls, but no tools were advertised
````

The text is the same with or without a model handle, and it never names `models.infer`. Left uncaught, the refusal fails the run with error code `malformed_response` (see [The run result](04-how-a-prompt-runs.md#the-run-result)), and the failure counts as retryable, since a reply that broke protocol may come back well formed (see [Retryable failures](16-limits-and-errors.md#retryable-failures)).

An infer round that fails at the model, such as a transport or backend failure, raises the round's own error at the call site. `pcall` sees it with kind `model_failure`, or with kind `empty_model_reply` for an empty reply. Left uncaught, it fails the run with that error's own code, one of the model codes, such as `transport` for a transport failure or `empty_reply` for an empty reply.

### The missing-model error

The missing-model error is the error a model round raises when the chain it runs in has no model. A chain starts on the `default` role's model, so this happens only when the Host gave the run no model (see [When the role map is empty](#when-the-role-map-is-empty)), which is why the `unselected` prompt in [When a prompt needs a role](#when-a-prompt-needs-a-role) fails with `model binding required for section Only` on such a Host. Only `models.infer` and `models.loop` raise it, and only when they name no model handle. Its own text is `model binding required for section {section}`, where `{section}` is the section name, such as `Only` or `Worker`. The preamble's name is the empty string, so a round there leaves `{section}` empty. Left uncaught, it fails the run with error code `model_required` and that text as the message, ending with the line of the `models.infer` or `models.loop` call. Raised in a fanout arm, it fails both the fanout and the run.

The missing-model error reaches the call as its answer, so `pcall` catches it as an error value of kind `model_required` and a block can fall back instead of failing. The caught value's message is the call's file and line, then the fixed prose ``The round has no model. Select a model before `models.infer` or `models.loop`, or bind a default model.``, so it does not name the section. On a Host that gave the run no model, `careful` returns:

````text
skipped (model_required)
````

`models.loop` with no model handle on such a Host fails with the same missing-model error naming the section, which `pcall` also catches as kind `model_required`.

Only an explicit model call such as `models.infer(prose)` can raise the missing-model error, so prose needs a model only when a block sends it to one (see [When a prompt needs a role](#when-a-prompt-needs-a-role)). `models.use`, `models.get`, and `models.current` do not raise it. On a Host with no model they fail with ordinary Lua errors of kind `lua`, as [When the role map is empty](#when-the-role-map-is-empty) shows.

## What an infer round reports

You can follow the events a run reports for each infer round, in order, and know what each one holds.

````markdown
---
name: greet-events
description: Makes one infer round on the default role
runvil: 0
---

## Greet

```lua
return models.infer('say hello')
```
````

The block in `Greet` reports these events, in this order:

1. `lua_chunk_started` for the block.
2. `model_turn_completed` when the round's model call finishes.
3. `assistant_reply` with the reply text, `origin` set to `infer`, and `turn` set to `1`, since this is the run's only model round.
4. `lua_chunk_succeeded` for the block.

Each infer call reports a `model_turn_completed` event inside the Lua block that made the call, between that block's `lua_chunk_started` and `lua_chunk_succeeded` events (see [Run events and records](04-how-a-prompt-runs.md#run-events-and-records)). Each `models.infer` call shows up in the run's events as exactly one completed model round, because an infer call drives exactly one model round trip.

### Infer event order

A successful infer round reports the same round events, in the same order, as any other model round in the calling section, except that its reply is tagged as an infer reply instead of a chat reply. When the caller turns debug capture on, a `request` event and a `response` event come first, before `model_turn_completed`, and they appear only then. Apart from those two, one infer round reports:

1. `model_turn_completed`.
2. One `model_metadata_degraded` event per problem the Harness finds, only when the backend's response has a malformed `usage`, `timings`, or `metrics` section, or names no model. Each event holds the round's `turn` and the Harness's message naming the problem, and the round itself still succeeds.
3. `thinking`, only when the backend supplies reasoning.
4. `model_turn_truncated`, only when the reply stops at the length limit with finish reason `length`. The reply text still comes back to Lua.
5. `assistant_reply`, the last event of the round.

When the backend's response names no model, the Harness's `model_metadata_degraded` message reads ``completion response named no string `model`; labeled with the requested model``, and the Harness labels the round with the requested model.

An infer round reports a `thinking` event only when the backend supplies non-empty reasoning. When it supplies reasoning, the round reports it as one `thinking` event after `model_turn_completed` and before the infer `assistant_reply`, the same way other model rounds report reasoning. The `thinking` event holds the reasoning text in `text`, the round number in `turn`, the round id in `round`, and the model name in `model`.

### The infer `assistant_reply` event

An infer round that returns text reports exactly one `assistant_reply` event, stamped with the round's id, and it never reports a chat-origin `assistant_reply`, whether or not the backend supplied reasoning.

| Field | What it holds |
| --- | --- |
| `text` | The reply text |
| `turn` | The round's number on the run's round counter |
| `round` | The round's id |
| `origin` | `infer` |
| `model` | The name of the model the round was sent to |
| `finish_reason` | The provider's finish reason, or `null` when the provider sent none |
| `metrics` | The call's metrics, or `null` when none were reported |

Every figure comes from one of four sources outside the Engine: the backend's `usage`, llama.cpp's `timings`, vLLM's `metrics`, and the client's own `client` timing.

Each infer round counts as one model round on the run's round counter, the number its events report in `turn`. Inside a spawned task (see [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn)), it counts on the task's own counter instead, so a task's `turn` numbers, and its `tasks.status` `turns`, count only its own rounds. The count of infer rounds is uncapped.

An infer round's `thinking` event, `assistant_reply` event and answer record identify the model for that round. To see the selected effort or reasoning budget in Lua, read the [handle fields](#handle-fields). A `thinking` event reports returned reasoning, not the requested setting.

### Infer failures and cancellation

When the model request for an infer round fails, the run reports a `model_turn_failed` event for the calling section, and the infer call fails with that error (see [Errors from the model backend](#errors-from-the-model-backend)).

When the run is canceled while an infer round is still waiting for its answer, the run ends with code `canceled` and the round's answer is dropped. The run leaves the `model_turn_failed` event out here, because cancellation never reports a model failure.
