# Limits and errors

This chapter gathers every run limit, default, failure kind, and error code in one place, and shows how to read an error to find what went wrong and where. It covers what each limit allows and who can change it, the kinds a failure has in the parser and in Lua, the code a failed run reports, and how a cancel or a stop ends a run. With this vocabulary you can keep a prompt inside its budgets, catch the failures it can recover from, and go straight to the line that broke.

## Limits and failures at a glance

After this section you can name the run limits and the failure families, and you know which part of a failure to branch on.

````markdown
---
name: steady
description: Finishes well inside every run limit.
runvil: 0
---

## Finish

```lua
return 'finished'
```
````

The run result is:

````text
finished
````

Even this small run observes a full set of run limits. The run limits are the bounds every run works within: how many model rounds one loop call may take, how many tasks run at once, how many tasks wait idle after a reply, and how much memory and logging each section's Lua may use. A model round is one request to a model and its reply. One set of run limits holds across the whole run, and those limits are the built-in defaults unless the [Harness](01-what-a-prompt-is.md#the-engine-the-harness-and-the-host) that runs the prompt sets its own values for that run. The inference client limits the size of each reply in bytes and how long to wait for more data.

### The run limits in brief

Each run limit has its own default and its own owner, and [Run limits and their defaults](#run-limits-and-their-defaults) gives the numbers:

- The [round cap](11-conversations.md#tool-rounds-and-the-round-cap), the most model rounds one `models.loop` call takes.
- The [concurrency limit](14-fanout.md#concurrency-and-the-admission-window), the most tasks that run at once.
- The [idle cap](15-tasks.md#the-idle-cap), the most tasks the run holds idle after a `tasks.reply`.
- The memory ceiling, the most Lua heap each [section VM](05-lua-environment.md#lua-blocks-section-vms-and-engine-globals) may use.
- The log event quota, the most `log` calls each section VM records, together with the log byte quota that follows from it.

The same section gives the defaults of the two request limits the direct and Gateway clients apply to each request:

- The response cap, the largest model reply the client accepts.
- The receive timeout, the longest wait for the next part of a model reply.

### The failure families

A failure belongs to one of four failure families, and each family has its own vocabulary:

- A parse failure is found before anything runs, and it has a parse error kind: `Frontmatter`, `Structure`, `Fence`, or `Lua`, plus `Internal` for a fault in the parser itself. See [Parse errors and their kinds](#parse-errors-and-their-kinds).
- A failure inside Lua is an [error value](05-lua-environment.md#error-values), the table an Engine failure raises in Lua, whose `kind` is one of sixteen lowercase error kinds, such as `lua`, `tool_loop_exhausted`, or `model_failure`, and whose `code` names the exact failure. See [Error kinds in Lua and the run error they become](#error-kinds-in-lua-and-the-run-error-they-become).
- A failed run ends with an error whose [error code](04-how-a-prompt-runs.md#the-run-result) is the stable name of what failed, such as `lua_runtime` or `not_found`. See [Run error codes](#run-error-codes).
- A Host cancel ends the run with the canceled error, whose code is `canceled`, and Workshop's run log records it as `canceled`, not `failed`. See [Cancellation and stops](#cancellation-and-stops).

A run ends with its result: the final text when it completes, as `steady` does, or the error that ended it. A cancel is the error whose code is `canceled`, and a run that ends with any other error has failed.

### What a run error holds

A run that fails ends with a run error, the error that ended it. A run error is the same universal error that a caught error value stands for in Lua, and it has five parts: a code, a message, prose, an optional location, and facts. The code names what failed, and every Engine failure has exactly one code, such as `lua_runtime` or `not_found`. The message is the human-readable account of what went wrong, the failing error's own text with the text of its causes. The prose is the text a model reads for the failure, the location is where the failure happened when that is known, and the facts are the values the failure names, such as a path or a task id. Together the code and the message form the typed contract of a failed run: the code is exact, and each message always contains a fixed fragment that names the failure.

Those five parts are the whole of a run error. Whether a failure is retryable, meaning it may be transient so that running the prompt again could succeed, follows from its code: only the model codes for transient transport or backend problems, such as `overloaded` and `timeout`, are retryable. [Retryable failures](#retryable-failures) lists which failures count.

A failed run's message is its error's located message, so where a failure points at a place, its message says so. A `structure_invalid` or `fence_invalid` failure ends its message with ` (prompt {name}, line {line}, column {column})`, a `frontmatter_invalid` failure ends it with ` (line {line}, column {column})`, and every other located failure ends it with ` (at {file}:{line})`, the prompt file and line, or for an `internal` fault the Engine source file and line. [Where an error points](#where-an-error-points) covers each form, the location a caught error value's message starts with, and the location fields a parse error itself reports.

### Branching on a failure

Each part of a run error has its own job. Use the code to branch on what failed, and the message to show a reader what happened and where. A block that catches the failure sees the same code as `err.code`.

The [Host](01-what-a-prompt-is.md#the-engine-the-harness-and-the-host) decides how it shows the code and the message to the person running the prompt, and how it shows a parse error's location fields. Workshop's own prompt check, which parses a prompt outside any run, reports a parse failure under a code named by its parse error kind, one of `parse_frontmatter`, `parse_structure`, `parse_fence`, `parse_lua`, or `parse_internal`, and it prefixes `line {line}: ` to the message of every located parse failure except an `Internal` one. The Harness hands the Host each run's result, and Workshop's run log stores each run's status, `completed`, `failed`, or `canceled`, with the code tag and the located message of the error that ended it.

## Run limits and their defaults

After this section you can give each run limit its default, set the one limit a prompt controls, and tell which limits only the Harness changes.

````markdown
---
name: capped
description: Searches with a tight round cap.
runvil: 0
max_tool_iterations: 3
uses:
  - web
---

## Ask

```lua
tools.offer('web/search')
messages:user('Find the tallest building in Paris, then answer in one sentence.')
local ok, err = pcall(models.loop)
if not ok then
  return err.kind .. ': ' .. err.message
end
return messages[#messages].content
```
````

When the model keeps calling the search tool through all three rounds, the run result is:

````text
tool_loop_exhausted: capped.md:15: The tool-call limit was reached before a final reply. Stop calling tools and reply with what you have.
````

When the model answers with text within its three rounds, the run result is that reply.

The `max_tool_iterations: 3` line sets this prompt's round cap to 3, so the [`models.loop`](11-conversations.md#starting-a-conversation) call in `Ask` takes at most three model rounds. Reaching the round cap fails the loop call with an error value whose `kind` is `tool_loop_exhausted`, and the block catches it with [`pcall`](05-lua-environment.md#raising-and-catching-errors) and returns its kind and its message. The message starts with `capped.md:15: `, the line of the loop call, followed by the failure's prose (see [Where an error points](#where-an-error-points)).

### The five run limits

A run observes five limits, each with a default:

| Limit | Default | Applies to | Who changes it |
|---|---|---|---|
| Round cap | 24 model rounds | each `models.loop` call | the `max_tool_iterations` of the prompt the call is in, or the Harness |
| Concurrency limit | 8 tasks at once | every task the run admits, fanout arms included | the Harness, and `tasks.concurrency` lowers it for a chain's own spawns |
| Idle cap | 8 idle tasks | every task idle after a `tasks.reply`, across the whole run | the Harness, as `max_idle_tasks` |
| Memory ceiling | 64 MiB | the Lua heap of each section VM | the Harness |
| Log event quota | 1024 `log` events | each section VM | the Harness |

These built-in values are the default limits, the set every run starts from. The Engine accepts other limits from the code that starts a run, and the Harness passes it the limits set for the run, which are these defaults unless the Host sets others. Workshop keeps the defaults, so every Workshop run observes them. One set of limits applies to the whole run, every section included. The Harness also runs at most 10 tool calls at once across a run unless the Host sets another number, which Workshop leaves as it is, and the calls past that wait and start oldest first.

One prompt can run another with [`execute`](08-jump-and-call.md#executing-another-prompt), and the executed prompt is part of the same run, so this one set of limits covers its sections too (see [One run, shared limits](08-jump-and-call.md#one-run-shared-limits)). A task that an executed prompt spawns counts toward the same concurrency limit and the same idle cap as every other task of the run, and a tool call made in an executed prompt counts toward the same number of tool calls at once. The round cap is the one limit that can differ between the prompts of a run, because each prompt's `max_tool_iterations` applies to its own sections (see [The one limit a prompt sets](#the-one-limit-a-prompt-sets)).

Every count and size limit of a run is at least 1, so the round cap, the concurrency limit, the idle cap, the memory ceiling, and the log event quota can never be zero.

The direct and Gateway clients also apply two request limits to each model request:

| Limit | Default | Applies to | Who changes it |
|---|---|---|---|
| Response cap | 16 MiB | each model reply | the Harness |
| Receive timeout | 120 seconds | each wait for the next part of a model reply | the Harness |

The response cap is at least 1 byte, so it can never be zero.

### The one limit a prompt sets

`max_tool_iterations` is the only run limit a prompt's frontmatter can change (see [Optional keys and unknown keys](02-file-structure.md#optional-keys-and-unknown-keys)), and the other four run limits come from the Harness that runs the prompt. A prompt's own `max_tool_iterations` value replaces the run's round cap in that prompt's own sections, up to a ceiling the Host can set, which is 1000 by default. Without the key, the run's cap applies, which is 24 unless the Harness sets another.

The round cap allows 24 model rounds by default in each `models.loop` call. Each call starts its own count at zero, so two loop calls in one section can each use up to the full cap.

Reaching the round cap fails the loop call with an error value whose `kind` is `tool_loop_exhausted`, as `capped` shows. Without a `max_tool_iterations` key, this happens after exactly the run's default number of model rounds. Left uncaught, that error ends the run with code `tool_loop_exhausted` and the message `tool-call loop did not converge (at {file}:{line})`, which names the line of the loop call.

Each prompt's `max_tool_iterations` caps the tool loops of its own sections alone. When one prompt [executes](08-jump-and-call.md#what-crosses-an-execute) another, the value of the prompt that runs the `execute` does not apply inside the executed prompt, and the executed prompt's value does not apply outside it. Take a model that answers the first round of every loop with a tool call. When a prompt that declares `max_tool_iterations: 5` executes one that declares `max_tool_iterations: 1`, the executed prompt's loop fails with `tool_loop_exhausted` after that one round, while the loops of the prompt that executes it go on to a final reply, before the `execute` and after it. The other way round, when a prompt that declares `max_tool_iterations: 1` executes one that declares `max_tool_iterations: 3`, each loop of the executing prompt fails after its one round, and the executed prompt's loop gets its three rounds, enough for two tool calls and a final reply. A prompt without the key gets the run's cap in its own sections, so its loop has 24 rounds by default even when a prompt that declares `max_tool_iterations: 1` executes it.

### Limits the Harness sets

The concurrency limit caps how many tasks run at once across the whole run, 8 by default. The Harness sets it, and a prompt's frontmatter cannot change it. By default a run admits at most 8 tasks at once, fanout arms included; the Harness can set a different limit, and `tasks.concurrency` lowers it for a chain's own spawns.

The idle cap bounds how many tasks the whole run holds idle after a `tasks.reply`, 8 by default. Each idle task keeps its Lua VM, so the cap bounds the memory idle tasks hold. The Harness sets it as `max_idle_tasks`, and a prompt's frontmatter cannot change it. One more reply past the cap closes another idle task, the one idle longest that owns no live task, or the one idle longest when each owns one. The closed task ends as if it had returned its latest reply, and its own live tasks are abandoned with reason `owner_returned` (see [The idle cap](15-tasks.md#the-idle-cap)).

The client accepts at most 16 MiB per reply by default and waits up to 120 seconds for the next piece. Those [request limits](#model-request-limits-and-failures) are separate from `max_tokens`, which caps generation per call, and `thinking_budget`, which requests a native reasoning allowance. A loop can make several calls, each with the same settings. `max_tool_iterations` counts rounds.

The memory ceiling and the log event quota bound each section entry's Lua, and [Lua memory and log quotas](#lua-memory-and-log-quotas) covers them.

### The call depth cap is an Engine constant

The call depth cap of 8 is a fixed Engine constant, not one of the five run limits, so it is the same in every run, whatever the Harness and the prompt's frontmatter set. [The recursion depth cap](08-jump-and-call.md#the-recursion-depth-cap) covers how that cap works. An [`execute`](08-jump-and-call.md#prompts-that-execute-each-other) adds one level to the same count as a `call`, a spawned task, or a fanout arm, so the one cap holds across every prompt of a run: when a prompt nests a `call` and an `execute` in turn, the cap refuses the next one after four of each.

### The invalid-argument retry cap

Each `models.loop` call also enforces a per-tool consecutive invalid-argument retry cap of 3 retries by default (see [Invalid-argument retries and the retry cap](11-conversations.md#invalid-argument-retries-and-the-retry-cap)). Up to 3 consecutive rounds in which a tool fails argument validation - an adhoc tool failing pre-call JSON Schema validation, a Pack tool returning `tool_invalid_arguments`, or a `stop = true` tool violating batch exclusivity or ordering - return the error to the model for recovery. Multiple invalid calls to the same tool in a single parallel round count once, a valid-only round for that tool resets its counter to zero, and a fourth consecutive invalid-argument round aborts `models.loop` with `kind = "tool"` and `code = "tool_invalid_arguments"`, leaving the aborted round uncommitted in `messages`. Each `models.loop` call starts with fresh counters.

## Lua memory and log quotas

After this section you can predict when a block runs out of memory or log quota, read the error it raises, and rely on long loops running to the end.

````markdown
---
name: chatty
description: Logs more checkpoints than the quota allows.
runvil: 0
---

## Talk

```lua
local ok, err = pcall(function()
  for i = 1, 2000 do log('step ' .. i) end
end)
if not ok then
  return err.kind .. ': ' .. err.message
end
return 'every step logged'
```
````

The run result is:

````text
lua: chatty.md:11: lua log event quota exceeded. The section logged more than its budget allows. Log less.
````

Each [`log`](05-lua-environment.md#logging-and-lifecycle-reports) call records one checkpoint, and each section VM records up to 1024 of them by default. The loop asks for 2000, so the 1025th call is refused. The refusal raises an error value of kind `lua`, `pcall` catches it, and the block returns `err.kind .. ': ' .. err.message`. The message names the line of the refused `log` call, `chatty.md:11`, then what failed, `lua log event quota exceeded`, then the default text for an exhausted quota. A section VM is the fresh Lua state that one section entry's blocks run in, and every limit in this section is counted per section VM.

### The memory ceiling

The memory ceiling is the most Lua heap a section VM may use. A block that allocates past it fails, so with a Harness ceiling of 4 MiB, a block that keeps allocating hits the ceiling and fails. A section VM runs its Lua under a default memory limit of 64 MiB, applied when the VM is built.

Each section VM may use at most 64 MiB (67,108,864 bytes) of Lua heap by default, and only the Harness sets this ceiling. Running out of it is an ordinary Lua error, not a quota error, because only the two log quotas raise quota errors. The ceiling also sets the size budget that `json.encode`, `json.encode_lines`, and a `var` write spend, as [Size and nesting limits](05-lua-environment.md#size-and-nesting-limits) describes, and the one that a [table that becomes data](05-lua-environment.md#tables-that-become-data) spends.

### The log event quota and the log byte quota

The log event quota is the most `log` events a section VM's Lua can emit, 1024 by default. Each section VM records up to 1024 `log` checkpoints by default, every one-argument `log` call spends one, and only the Harness can change the count.

The log byte quota bounds the total size of those messages. Each section VM has 256 bytes of log byte quota for each `log` call the log event quota allows, so 262,144 bytes by default, counted in UTF-8 bytes across all of that VM's `log` calls. The Harness changes the log byte quota only by changing the log event quota, the one setting behind both.

### Each section VM gets its own limits

The memory ceiling and the log quotas apply to each section VM, not to the whole run, because every section entry builds a fresh VM and applies the limits to it. A section entry that spends most of its log events leaves the next entry's allowance untouched.

### Any number of instructions

````markdown
---
name: counter
description: Counts to eight million.
runvil: 0
---

## Count

```lua
local n = 0
for i = 1, 8000000 do n = n + 1 end
return n
```
````

The run result is:

````text
8000000
````

A block can run any number of Lua instructions, so it runs until it finishes, runs past the memory ceiling, runs out a log quota, or the run is canceled. The eight-million-iteration loop in `counter` runs to the end and returns its count, and a long-running block like it completes instead of failing with a quota error.

A block can run any number of Lua instructions, and that is fixed rather than set by the Harness. Only the cancel check counts instructions, and it runs every 10,000 of them.

A runaway loop such as `while true do end` is legal too. It keeps running until a Host cancel stops it, within about 10,000 instructions, and in a run that is already canceled the same loop stops at the first check. A Host cancel reaches every Lua block, a busy loop included, because each block gets its own cancel check, which fires every 10,000 instructions. So a block can run a long or infinite loop without hitting any instruction limit, and the run's cancel is the kill switch for a runaway loop (see [Cancellation and stops](#cancellation-and-stops)).

### Which budgets raise quota errors

Only the two log quotas raise quota errors. Running past the memory ceiling raises an ordinary Lua error, the same as any other failure, and a block can run any number of Lua instructions.

Caught as an error value, an exhausted Engine quota on Lua has kind `lua` and code `lua_quota`. Left uncaught, running out of the log event quota or the log byte quota ends the run with code `lua_quota`, with the message `lua log event quota exceeded` or `lua log byte quota exceeded`, followed by ` (at {file}:{line})`. Among the Lua budgets, only the two log quotas lead to `lua_quota`: running past the memory ceiling leads to `lua_runtime`, and a block can run any number of Lua instructions.

### Setting the memory ceiling and the log event quota

The memory ceiling and the log event quota are separate Harness settings, each with its own default, so setting one leaves the other at its default. A Harness can set a log event quota of 1 and keep 64 MiB of memory, or set a 4 MiB ceiling and keep 1024 log events.

The memory ceiling is set in bytes, and it applies to each Lua VM separately rather than as one pool shared across the run. Each section VM starts with its own full allowance of memory, log events, and log bytes.

The memory ceiling and both log quotas apply right after each section VM is built, before any setup step, so they cover every block from its first instruction, [library](03-blocks-and-prose.md#sharing-code-with-require) code included.

The Harness sets the log event quota alongside the Lua memory ceiling, for example a 4-event quota with the default memory. The configured log event quota governs each section VM from its first block, so `log` calls in the first block already count against the configured limit rather than the defaults.

### Running past the memory ceiling

````markdown
---
name: hoarder
description: Allocates until the memory ceiling stops it.
runvil: 0
---

## Grow

```lua
local t, i = {}, 1
while true do t[i] = string.rep('x', 16384) i = i + 1 end
```
````

The loop never ends on its own, yet the run still ends, because the memory ceiling stops it with an error. The run fails with code `lua_runtime`, and its message contains the word `memory`.

An allocation past the memory ceiling is refused as an ordinary Lua error whose message mentions memory; it is not a quota error. The section VM is still torn down normally after a memory-ceiling error.

A memory-ceiling refusal raised inside an Engine function reaches `pcall` as an error value of kind `lua`, so `pcall` returns `false` and that error value. A refusal raised by Lua's own code, such as the `string.rep` calls in `hoarder`, is not turned into an error value, so a block that catches it should not count on reading `err.kind`. Left uncaught, a memory-ceiling error ends the run with code `lua_runtime`, in whichever section it happens.

### Running out a log quota

Each `log` call that passes the argument-count check spends one log event before any other check, so a call later rejected for its type, length, or characters still uses up an event. Once the log event quota is spent, every further one-argument `log` call raises a log event quota error instead of recording a checkpoint.

A `log` message whose UTF-8 byte length exceeds what remains of the log byte quota raises a log byte quota error and is not recorded. Such a message is refused whole, while the messages logged before it stay recorded. With a log event quota of 4, and so a log byte quota of 1024 bytes, these three calls of 400 bytes each fail on the third and leave exactly two checkpoints:

````lua
log(string.rep('é', 200))
log(string.rep('é', 200))
log(string.rep('é', 200))
````

A `log` call past either quota raises an error instead of recording a checkpoint. The error names what failed in one of two texts:

| Quota | What failed |
|---|---|
| Log event quota | `lua log event quota exceeded` |
| Log byte quota | `lua log byte quota exceeded` |

Caught with `pcall`, the error value has kind `lua` and the message `{file}:{line}: {text}. The section logged more than its budget allows. Log less.`, where `{text}` is one of the two and the line is that of the refused `log` call. Left uncaught, the run ends with code `lua_quota` and the message `{text} (at {file}:{line})`, which names the same line.

With a Harness log event quota of 1, a library that calls `log('one')` and then `log('two')` fails on the second call, because the quota applies before the library code runs, and left uncaught the run ends with `lua log event quota exceeded (at {file}:{line})`, at the library's `log('two')` line. The `chatty` prompt at the start of this section shows the caught form: under the default quota of 1024, its 1025th call is refused, and returning `err.kind .. ': ' .. err.message` makes the run result `lua: chatty.md:11: lua log event quota exceeded. The section logged more than its budget allows. Log less.`

### Reading a quota error

Left uncaught, an exhausted log event quota ends the run with code `lua_quota`, and the remedy is to raise the matching ceiling or change the prompt so it needs less. The uncaught message ends with ` (at {file}:{line})`, the line of the refused `log` call.

Left uncaught, every Lua quota error ends the run with code `lua_quota`, and the only quotas a block can run out are the log event quota and the log byte quota. Caught as an error value, a Lua quota error has kind `lua`, the same kind as an ordinary Lua runtime error, rather than a kind of its own, and its `code` is `lua_quota` rather than `lua_runtime` (see [Error values](05-lua-environment.md#error-values)). In the error value, only the message tells which quota ran out, by `lua log event quota exceeded` or `lua log byte quota exceeded`.

A Lua quota failure does record which quota ran out, and its message names it as `log event` or `log byte` in the form `lua {resource} quota exceeded`, caught or not. A quota refusal that ends a block always surfaces as the quota error itself, ahead of any error value the block kept or raised.

A `log` call that exceeds the log event quota fails the block with a log event quota error, and the Engine's refusal reads `lua log event quota exceeded`. Exceeding the log byte quota fails the block with a log byte quota error, a stable quota failure rather than a plain Lua error string. Raising the exact text of a refusal yourself, as in `error('lua log event quota exceeded')`, still produces an ordinary runtime error, because only the Engine's own refusal counts as a quota error.

## Parse errors and their kinds

After this section you can tell the parse error kinds apart, cause each one with a small file, and read the message it gives.

````markdown
---
name: transform
description: Loads text, then rewrites it.
runvil: 0
---

## Load

```lua
var.text = 'hello'
```

## Transform

Rewrite the text in capitals.

```lua
return string.upper(var.text
```
````

This prompt stops at the parse, before any section runs. Its parse fails with parse error kind `Lua` and this message:

````text
lua compilation error at section `Transform` epilog (line 18): {message}
````

Here line 18 is the file line where the block's Lua starts, and `{message}` is `syntax error: ` followed by the Lua compiler's own text. The parse error also points at line 18, the line the compiler's diagnostic names, and names the prompt `transform` (see [Lua compile failure positions](#lua-compile-failure-positions)).

The whole prompt file is checked before anything runs. The parser validates the frontmatter, the headings, the fences, and the sections, and it compiles every Lua block in every section, so a structural error or a Lua syntax error anywhere in the file, even in the last section, stops the prompt before any section runs. A parse error rejects the whole prompt file, even when every other section in it is valid, as `Load` is here.

A prompt file that fails to parse is rejected with a parse error, and that parse error has a parse error kind, the stable name of the class of rule the file broke. A parse failure shows up when the prompt file is parsed, before any part of it runs, as one error with a stable kind and optional location fields, such as the line and column of the problem.

### The five parse error kinds

Every parse failure has exactly one of five parse error kinds:

| Parse error kind | What it means |
|---|---|
| `Frontmatter` | the frontmatter block is missing, unclosed, or not valid YAML, or the prompt contract rejects a key or value in it |
| `Structure` | the heading tree is invalid |
| `Fence` | a `lua` fence is left open, or a fence or line breaks the strict Lua fence rule |
| `Lua` | a Lua block does not compile |
| `Internal` | the parser fails through no fault of the prompt |

Common mistakes land in predictable parse error kinds. Malformed YAML and a `max_tool_iterations` value outside 1 to 1000 give `Frontmatter`, two sibling headings with the same name give `Structure`, and a Lua syntax error gives `Lua`. Every parse error has a kind, and the kinds you run into while writing include `Structure`, `Fence`, and `Lua`.

The set of parse error kinds is open, so a Host program that branches on a parse error's kind needs a catch-all case for kinds it does not know.

A parse error's message names the specific rule the file broke, so you see which rule failed. Each kind of mistake keeps a stable key phrase in its message, such as `duplicate sibling section name`, `unrecognized fence label`, or ``section `Transform` epilog``.

### What each kind covers

Every frontmatter failure has parse error kind `Frontmatter`. The block is missing, left unclosed, or not valid YAML, or the prompt contract rejects a key or value in it, such as an unknown or misspelled key, an out-of-range `max_tool_iterations`, a `uses:` entry that is neither a Pack id nor a `vendor/name`, a Pack id declared twice, or a `prompts:` entry that is empty or listed twice. [Optional keys and unknown keys](02-file-structure.md#optional-keys-and-unknown-keys) lists the keys the contract accepts.

Parse error kind `Structure` means the [heading tree](02-file-structure.md#section-headings-and-nesting) is invalid: a section heading skips a level (such as an H4 directly under an H2, or a first heading that is deeper than a later one), a second H1 heading follows a leading H1 document title, a heading is empty, or two sibling sections share a name.

Parse error kind `Fence` means a `lua` fence is left open, or a fence or line anywhere in the body breaks the strict Lua fence rule (see [Exact fence rules and fence errors](03-blocks-and-prose.md#exact-fence-rules-and-fence-errors)) through a bad label, a bad opening line, a bad closing line, or a lookalike line, and every such break reports `Fence`. A `lua` fence that never gets a closing line, or whose closing line is not exactly three backticks, fails the parse with `Fence`.


Parse error kind `Lua` means a Lua block does not compile because of a syntax error, whether in the [preamble](02-file-structure.md#the-preamble), the text between the frontmatter and the first heading, in a section block such as an epilog, or in a `lua` fence between prose passages. It fails the whole parse before the prompt runs, with this message:

````text
lua compilation error at {location} (line {source_line}): {message}
````

`{location}` names the block, `{source_line}` is the file line where the block's Lua starts, and `{message}` is `syntax error: ` followed by the Lua compiler's own text. A block in a heading's section takes one of the first six forms below, and a block in the preamble takes one of the last three. The `lua {ordinal}` forms name a numbered block between the prologue and the epilog, and the three forms with `(line {heading_abs_line})` name a block of a section whose section name another section heading also has, by the file line of the section's own heading (see [Sections that share a section name](05-lua-environment.md#sections-that-share-a-section-name)):

````text
section `{name}` prologue
section `{name}` epilog
section `{name}` lua {ordinal}
section `{name}` (line {heading_abs_line}) prologue
section `{name}` (line {heading_abs_line}) epilog
section `{name}` (line {heading_abs_line}) lua {ordinal}
preamble prologue
preamble epilog
preamble lua {ordinal}
````

### Which problem the parser reports

The frontmatter is decoded before the body is checked, so a frontmatter failure is reported ahead of any body failure. When a prompt has several problems, the parse reports only the first one it meets, in this order:

1. The frontmatter delimiters.
2. YAML decoding and the contract checks inside it.
3. Duplicate Pack ids.
4. Reserved Pack ids.
5. Empty and repeated `prompts:` entries.
6. The fence rule, over the whole body.
7. The preamble's blocks: a `lua` fence left open, then each block's Lua.
8. Each section, in document order: its heading's level, an empty heading, a `lua` fence left open, each block's Lua, its child sections, and last its name against its earlier siblings.
9. The prompts that the `prompts:` list names, in list order, and then the prompts that those list.

The last step reaches past the prompt's own file. Parsing a prompt also finds and parses every prompt it lists under [`prompts:`](08-jump-and-call.md#listing-prompts-under-prompts), then every prompt those list, each prompt once and each by these same steps. A listed prompt that does not parse fails the parse with its own parse error, placed in its own file. A listed prompt that the Host does not have fails the parse with the Host's not-found failure, such as `no prompt named farewell.md`, placed on the `prompts:` line of the prompt that lists it. That failure is the Host's and not the parser's, so it keeps the code the Host gave it in place of a parse error kind.

The fence rule is checked over the whole body before any heading or block, so a break of the fence rule in the last section is reported ahead of an orphan heading or a Lua syntax error above it. Only the first fence error in a file is reported, so a later offending fence is not reported.

A parse error's message already contains the underlying cause, such as the YAML or Lua error text, and each part appears only once, so the cause text shows once, even when a printer walks the error's chain of causes.

### Frontmatter messages

A file whose first line is not `---` fails with `Frontmatter` and the first message below, and a frontmatter block with no closing `---` line fails with `Frontmatter` and the second:

````text
file must begin with a --- frontmatter delimiter
frontmatter was not closed with ---
````

This file never closes its frontmatter, so it gives the second message:

````markdown
---
name: unclosed
description: Never closes its frontmatter.
runvil: 0

## Step
````

Frontmatter that is not valid YAML fails with `Frontmatter` and the message `invalid frontmatter: {message}`. Here `{message}` is the YAML decoder's own readable diagnostic, never a dump of the raw source, given with its line and column when the decoder reports them.

Once the frontmatter block is present and closed, every frontmatter failure, whether the YAML decoder, a contract check, the duplicate Pack id check, or the check of the `prompts:` list rejects it, has a message that starts with `invalid frontmatter:` followed by the specific problem. Declaring the same Pack id twice under `uses:` shows the pattern:

````markdown
---
name: twice
description: Declares one Pack two times.
runvil: 0
uses:
  - web
  - web
---
````

````text
invalid frontmatter: Pack id web is declared more than once under uses
````

The [`prompts:` list](02-file-structure.md#the-prompts-key), which names the prompts that this prompt's Lua may execute, is checked in the same way after the YAML decodes. A name that is listed twice fails with `Frontmatter` and the first message below, where `greet.md` is the repeated name, and an empty entry, as in `prompts: [greet.md, ""]`, fails with `Frontmatter` and the second:

````text
invalid frontmatter: prompt greet.md is listed more than once under prompts
invalid frontmatter: a prompts entry must not be empty
````

A frontmatter key or value the prompt contract rejects fails with `Frontmatter` and that key's own message, with the line and column. That covers an unknown keyword in the `args:` declaration, a bad argument name, type, or default (see [Declaration errors](06-arguments.md#declaration-errors)), a malformed `uses:` entry, a `models:` key that is not one of the five [model roles](10-models.md#declaring-roles-under-models), an unknown field in a role declaration, a non-boolean `thinking`, a zero `min_context`, and an out-of-range `max_tool_iterations`. A role name outside the five gives a message that contains ``expected one of `default`, `strong`, `small`, `fast`, `creative` ``, and an unknown field in a role declaration, such as `tier`, gives one that contains ``unknown field `tier`, expected `min_context` or `thinking` ``.

A file whose frontmatter has no `runvil:` key still parses, but running it fails before any section runs, with code `structure_invalid` and a message that ends with the prompt's name:

````text
not a runvil prompt: no runvil version (prompt {name})
````

### Heading messages

Each `Structure` failure has its own message:

````text
section `{name}` is an orphan H{level} heading with no parent H{n}
an H{level} section heading must not be empty
unexpected H1 heading `{name}`: only a single leading H1 title is allowed
duplicate sibling section name `{name}`: first declared at line {first_line}, again at line {heading_abs_line}; sibling section names must be unique
````

A file whose first heading is deeper than a later heading gives the orphan message for that first heading:

````markdown
---
name: late
description: Opens with an H2 heading and has an H1 heading after it.
runvil: 0
---

## Run

Do the work.

# Late

Wrap up.
````

````text
section `Run` is an orphan H2 heading with no parent H1
````

The [top level](02-file-structure.md#section-headings-and-nesting) of a file is its shallowest heading level, which the `# Late` heading makes H1 here, so the H2 heading `Run` on line 7 lacks an H1 section above it to be its parent. A run of this file fails with code `structure_invalid` and that message followed by ` (prompt late, line 7, column 1)`, the line of the `## Run` heading.

A heading with no parent one level up gives the orphan message, which names the section and the heading level, so an H4 named `Detail` directly under an H2 gives ``section `Detail` is an orphan H4 heading with no parent H3``. In the message, `{n}` is the first level missing above the heading: one level deeper than the section the heading sits in, or the top level when it sits outside every section. An empty section heading gives the empty-heading message with its level, whatever the level, so a `#` line with no text gives `an H1 section heading must not be empty` and a `##` line with no text gives `an H2 section heading must not be empty`. Two sibling sections with the same name give the duplicate message, which names both lines, and [Where an error points](#where-an-error-points) walks through one.

A parse failure's kind is stored with the error, never worked out from its message text, so the kind stays stable even when the message wording changes.

### Fence messages

An unclosed `lua` fence fails with `Fence` and the message `{label} fence is not closed`:

````markdown
---
name: open
description: Leaves a fence open.
runvil: 0
---

## S

```lua
return 1
````

````text
section `S` prologue `lua` fence is not closed
````

The `{label}` depends on where the fence sits. In a heading's section it is the first form below for a fence that opens its section and the second for any other, and in the preamble it is the third and the fourth by the same rule:

````text
section `{section}` prologue `lua`
section `{section}` epilog `lua`
preamble prologue `lua`
preamble epilog `lua`
````

A line of four spaces followed by three backticks, or three backticks followed by ` x`, does not close the fence. It leaves the fence open, so it also gives ``section `S` prologue `lua` fence is not closed``.

Each break of the strict Lua fence rule has its own message, reported at the offending line:

````text
unrecognized fence label `{label}`; the only Lua fence label is `lua`
`lua` fence opening line must be exactly ```lua
`lua` fence closing line must be exactly ```
````

A bad label gives the first message, a bad opening line or a lookalike line gives the second, and a bad closing line gives the third. When a file has several breaks, the earliest one wins.

The Lua fence rule skips every line inside the body of another fenced code block. A longer fence, such as one opened with four backticks, can therefore show a `lua` fence as an example without a `Fence` error, and the inner fence stays prose.

### Internal parser faults

Parse error kind `Internal` means the parser fails through no fault of the prompt: one of its own internal checks breaks, or the Lua compiler cannot start. When the compiler cannot start, compiling a block fails with `Internal` instead of `Lua`.

## Where an error points

After this section you can find the prompt line an error points at, whether a block caught it, it ended the run, or the parser found it, and read the form each location takes.

````markdown
---
name: pointer
description: Reads a sys field that does not exist.
runvil: 0
---

## Read

```lua
local ok, err = pcall(function()
  return sys.nothing
end)
return tostring(err)
```
````

The run result is:

````text
pointer.md:11: unknown sys field 'nothing'. The Lua code failed at runtime. Fix the code at this location.
````

The read of `sys.nothing` on line 11 fails, and `pcall` hands back an error value whose message starts with the file and line of that read, `pointer.md:11`. After the location comes the error's prose: what failed, `unknown sys field 'nothing'`, then the default text for a failed Lua block. Replace the block with one whose only statement is `return sys.nothing`, on line 10, and the run fails with code `lua_runtime` and a message that ends with ` (at pointer.md:10)`.

An error points at a place in one of three forms:

- A caught error value's message starts with `{file}:{line}: `, as `pointer` shows. [Where a caught error's message points](#where-a-caught-errors-message-points) gives the rules.
- A failed run's message ends with the location in parentheses, such as ` (at {file}:{line})`. [Where a run error's message points](#where-a-run-errors-message-points) gives each form.
- A parse error has location fields beside its message. [Location fields](#location-fields) lists them.

`{file}` is the prompt's file as the Host names it when it parses the prompt, and every run of the prompt has that name. In this guide's examples, a prompt's file is named after its frontmatter `name`, so the `pointer` prompt is `pointer.md`. `{line}` counts from the top of that file, the frontmatter included, so the opening `---` is line 1 (see [Counting lines from the top of the file](#counting-lines-from-the-top-of-the-file)). An example that shows a whole prompt gives the real line, and one that shows only part of a prompt writes `{file}:{line}`.

When one prompt [executes](08-jump-and-call.md#executing-another-prompt) another, a run holds several prompts, and `{file}` is the file of the prompt whose line failed, the prompt that the failing section belongs to. A failure inside an executed prompt therefore names that prompt's file and its line there, in a caught error value's message and in the failed run's message alike.

### Where a caught error's message points

An error value built from an Engine failure has a `message`, and `tostring` returns that message. The message is `{file}:{line}: {prose}` when the failure is located, and the prose alone otherwise. The line is the author's line that made the failing call:

- For a call that waits on the Harness, such as `models.infer`, `store.read`, `call`, `execute`, `tasks.spawn`, or `tasks.fanout`, it is the line that made the call.
- For an Engine function that fails without waiting, such as `jump`, it is the line running when it failed.
- When `pcall` or `xpcall` catches the failure, it is the line of the failing call inside the protected function, not the line of the `pcall`, so `pointer` reports line 11 rather than line 10.
- A main chunk's `return f()` keeps its own line, while a tail call inside a function you defined reports the line that called that function.

A failure handed back from a chain that `call`, `execute`, or a spawned task ran keeps the line where it happened in that chain. For an executed prompt that is a line of the executed prompt's own file: when `reach.md` fails on its line 10, the error value that `pcall(execute, 'reach.md')` returns in the prompt that executes it has a message that starts with `reach.md:10: `. A refusal raised at the `execute` itself, for a name the prompt does not list, for arguments that the executed prompt's declaration refuses, or for the call depth cap, points at the line of that `execute`, in the file of the prompt that runs it (see [Catching a failed execute](08-jump-and-call.md#catching-a-failed-execute)).

After the location comes the prose, the text a model reads when the failure reaches one. A failure that the prompt's own Lua caused has author prose, `{what}. {default prose}`: what failed, then the fixed text for that kind of failure. That covers Lua errors, an exhausted log quota, the call depth cap, arguments of an `execute` that the executed prompt's declaration refuses, a failed `{{ }}` substitution, a task used by a chain that does not own it or waited on twice, and a chain that ends with tasks still running and not idle. The prose itself never holds the file or the line.

Every other failure, such as a tool, store, model, or context failure, keeps its own prose, and it gains the `{file}:{line}: ` prefix in Lua when it is located. A model never sees that prefix: when a tool fails during `models.loop`, the failure reaches the model as its prose alone.

Some error values leave the location out of their message. An Engine fault, which reaches Lua as kind `internal`, never shows a location in Lua, because its location is a line of Engine source. An argument error that a Lua shim raises itself, such as `models.infer takes (prompt) or (model, prompt)` for a call with a third argument, comes back as written, and that text is its whole message. A string you raise with `error` is not an error value at all and keeps Lua's own form (see [Where a library error points](03-blocks-and-prose.md#where-a-library-error-points)).

### Location fields

When the parser can point at the problem, a parse error has location fields, and a Host can report them beside the message. This prompt repeats a section name:

````markdown
---
name: dup
description: Repeats a section name.
runvil: 0
---

## S

First.

## S

Second.
````

The first `S` is on line 7 and the second is on line 11, so the parse fails with parse error kind `Structure` and this message:

````text
duplicate sibling section name `S`: first declared at line 7, again at line 11; sibling section names must be unique
````

The parse error has these location fields:

| Field | Value |
|---|---|
| Name | `dup`, the prompt's frontmatter `name` |
| File | `dup.md`, the prompt's file |
| Line | 11 |
| Column | 1 |
| End line | 12 |
| End column | 1 |

The run fails with code `structure_invalid` before it starts, because the Harness parses the prompt first, and its message is the parse error's own text followed by its location form, ` (prompt dup, line 11, column 1)`. The location fields belong to the parse error itself, which a Host that parses the prompt, as Workshop does, can read beside the message. Workshop's own prompt check reports this failure as `line 11: duplicate sibling section name ...` under the code `parse_structure`.

A parse error's location fields are the prompt's name, the file, the line and column where the offending region starts, and the line and column just past where it ends, each when known. A failure that covers a whole line, such as the second `## S` heading, ends at column 1 of the next line, and a failure that the YAML decoder places at one spot starts and ends at that spot.

A parse error, whether it comes from the frontmatter or from the body, points into the prompt source, except for an `Internal` fault, whose location, when it has one, is the Engine source line of the fault. A parse error's line is the line in the prompt file as written, and you use it together with the column to point at the mistake.

Error locations report 1-based line numbers and 1-based column numbers. A failure's line and column are 1-based when known, and an internal fault's message names a line but never a column.

### Counting lines from the top of the file

Every location counts 1-based lines from the top of the prompt file, the frontmatter included, so the opening `---` frontmatter delimiter is line 1. That holds for a caught error value's message, a failed run's message, and a parse error's fields alike. A bad `uses:` entry on the fifth line of the file is reported at line 5, and with frontmatter on lines 1 to 4 a `## S` heading on file line 8 is reported at line 8. Line numbers in body parse errors count from the top of the file, with the frontmatter lines included, not from the start of the body.

### The prompt name

A parse error names the prompt by its frontmatter `name` when parsing gets that far, so you can tell which prompt failed. When the name is not known, the parse error leaves the name out, and the Host can use its own label for the file.

Every failure found after the frontmatter, other than an internal fault, reports the prompt's frontmatter `name`, a `Lua` compile failure included, so a prompt with `name: dup` reports `dup`. A frontmatter failure and an internal fault leave that name out.

When the failure is in a prompt that another prompt lists under `prompts:`, the name and the file are the listed prompt's own, not those of the prompt that lists it (see [Which problem the parser reports](#which-problem-the-parser-reports)). So a prompt that lists `dup.md` fails to parse with the parse error that `dup` itself gives, and a run of it fails with the same message, which ends with ` (prompt dup, line 11, column 1)`. A frontmatter failure in a listed prompt leaves the prompt's name out, as in any prompt, and the failed run's message ends with the line and the column alone, so the file field is what tells you whose frontmatter failed.

The `dup` prompt shows the whole case: parse error kind `Structure`, name `dup`, line 11, column 1, an end at line 12, column 1, and a failed run with code `structure_invalid` whose message ends with ` (prompt dup, line 11, column 1)`.

### Where a run error's message points

A run error has an optional location of its own, and a failed run's message is the error's located message: the failure's own text with the text of its causes, then where the failure happened:

- A `structure_invalid` or `fence_invalid` failure, the code of a `Structure` or `Fence` parse failure, ends with ` (prompt {name}, line {line}, column {column})`, each part only when it is known.
- A `frontmatter_invalid` failure, the code of a `Frontmatter` parse failure, ends with ` (line {line}, column {column})`, with no prompt name.
- Every other located failure ends with ` (at {file}:{line})`: the prompt file and line, or for an `internal` fault the Engine source file and line of the broken invariant.

A failure with no location ends with its own text. A Lua runtime failure's text already names its place: it starts with a `{block}:{line}:` tag, where `{block}` is the block's location label, such as ``section `S` prologue`` (see [How errors name each block](03-blocks-and-prose.md#how-errors-name-each-block)), and a stack traceback follows it. The ` (at {file}:{line})` suffix comes after the traceback.

These forms hold for every failed run, a parse failure that the Harness finds before the run starts included, so that failure ends with its location form just like a parse failure that the run's first step finds. A Lua compile failure, code `lua_compile`, ends with ` (at {file}:{line})` on the line its diagnostic names, and the `dup` prompt's repeated heading ends with ` (prompt dup, line 11, column 1)`. The parse error's own location fields stay beside the message as well, for a Host such as Workshop to read (see [Location fields](#location-fields)). A model lookup failure, an `args_invalid` failure of the run's own arguments, or a `stalled` run lacks a location, so its message is its own text.

The run's own first step finds a few failures of its own. A missing `runvil:` key fails with `structure_invalid`, with the prompt's name but no line, so the `version-zero` prompt without its `runvil:` line fails with `not a runvil prompt: no runvil version (prompt version-zero)` (see [A missing version](02-file-structure.md#a-missing-version)). An unsupported `runvil:` version fails with `unsupported_version` and ends with ` (at {file}:{line})` on the `runvil:` line, as `future` shows in [Run error codes](#run-error-codes), and a requirements refusal ends the same way when it is located (see [The requirements notice](04-how-a-prompt-runs.md#the-requirements-notice)). A run whose arguments are not a JSON object, or do not match the prompt's `args:` declaration, fails with `args_invalid` and lacks a location, because the arguments come from the caller, whoever starts the run, so the fault lies outside the prompt's lines (see [Run codes](#run-codes)).

The version check and the requirements check cover every prompt the parse read, not only the run's own prompt, the one the run starts in. When the prompt at fault is one that the run's own prompt lists, the name, the file, and the line are the listed prompt's, as in `unsupported runvil version: 2 (this build supports major 0) (at other.md:4)`. The arguments that an [`execute`](08-jump-and-call.md#arguments-for-an-executed-prompt) passes are checked at the `execute`, not at the first step, and that `args_invalid` failure does have a location, the line of the `execute`, because the prompt that runs the `execute` built the arguments.

Each located failure points at one line:

- A failure that reaches Lua, caught or not: the line that [Where a caught error's message points](#where-a-caught-errors-message-points) describes.
- A chain that ends with tasks still running and not idle: the spawn line of the first task left running.
- A `jump` to a missing heading: the line of the `jump`.
- A claims conflict and a malformed request that a block yields to the Engine: the line of the call.
- A failed `var` read-back: the first Lua line of the last Lua block at or before the one running.
- A failed `{{ }}` substitution: its placeholder's line, in a section's prose or a library's.
- The call depth cap: the line of the `call`, `execute`, `tasks.spawn`, or `tasks.fanout` that went too deep.
- An `execute` of a name its prompt does not list, or with arguments that the executed prompt's declaration refuses: the line of the `execute`.
- An unsupported `runvil:` version: the `runvil:` line of the prompt that declares it.
- A requirements refusal: a line of the first prompt that caused a gap, the run's own before the prompts it lists, and there the `uses:` or `models:` line of that prompt's first gap. A refusal whose every gap is the caller's has no location.
- An `internal` fault: the Engine source line of the fault.

A `stalled` run's message names the tasks that wait on their inboxes in place of a line, because no one line caused the stall (see [Run codes](#run-codes)).

A parse failure that happens before the prompt's `name` is known leaves the name out.

### Frontmatter failure locations

A frontmatter failure leaves the prompt's name out, because it happens before the prompt's `name` is read from the frontmatter itself. A missing delimiter, a YAML decode failure, and an error in the `uses:` list or the `prompts:` list all leave it out, even one found after the YAML decodes, and the Host can use its own label for the prompt instead. A frontmatter syntax error leaves it out for the same reason. A refused `uses:` list holds the refused Pack id in its name field, and a `prompts:` list refused for a repeated name holds that name there, never the prompt's name.

````markdown
---
name: broken
description: Has a YAML slip on line 4.
: : :
runvil: 0
---
````

This file fails with parse error kind `Frontmatter` and `invalid frontmatter: {message}`, at line 4 with a column and no name.

A frontmatter YAML failure points at one spot rather than a region: its location starts and ends at the line and column the YAML error gives. A frontmatter failure's line and column come from the YAML error. An invalid-YAML failure reports the 1-based file line that the YAML parser gave, when the parser gave one.

The YAML decoder counts lines from the start of the frontmatter, so the reported line is the decoder's line plus one, to account for the opening `---`. The column passes through unchanged, and the failure lacks a location when the decoder gives no position. The column counts characters, as the YAML parser does, unlike a body failure's byte column. That is why a YAML slip such as `: : :` on the fourth line of the file is reported at line 4, which is 1-based and counts the opening `---` as line 1. The 1-based file column of the YAML error comes alongside the line, since the YAML decoder gives the two together.

A frontmatter decode failure, whether invalid YAML or a value the contract rejects, gives a 1-based line and a 1-based column when the YAML decoder reports a position. For a rejected value, that position is where the value starts, so a rejection inside a contract key points at the line and column of the offending value instead of giving a bare message:

````markdown
---
name: helper
description: Declares an entry that is not a valid uses entry.
uses:
  - not a Pack id
runvil: 0
---
````

The `uses:` entry fails on its own value, so the parse error's line points at that entry's own line in the prompt file, line 5, and its column is 5, where the value starts after the list marker. A rejected frontmatter value's column is 1-based and points at the value's first character, the `n` of `not`, not at the `-` marker and the spaces before it.

A Pack id declared twice under `uses:`, as in `twice`, or a Pack id the Engine reserves, points at the `uses:` line itself, at column 1, because that check compares the entries after the YAML decodes, when the only position left is the line that declares `uses:`. So `twice` reports line 5, and Workshop shows it as `line 5: invalid frontmatter: Pack id web is declared more than once under uses`. A name listed twice under `prompts:`, or an empty entry there, points at the `prompts:` line in the same way, at column 1, and the Host's not-found failure for a listed prompt points at that line too, as ` (at {file}:{line})`. A missing opening `---` or an unclosed frontmatter block points at line 1, where the frontmatter opens or should open, at column 1, and it leaves the prompt's name out; the messages read `file must begin with a --- frontmatter delimiter` and `frontmatter was not closed with ---`.

### Body failure locations

Any other parse failure's location comes from the offending region in the body: its line and column are where the region starts, and its end line and end column are just past where the region ends. A structural failure's line is the 1-based line in the whole file where the region starts, counting the frontmatter lines above the body.

A duplicate sibling heading error reports the 1-based line of the offending heading, counted from the top of the file including the frontmatter, so with frontmatter on lines 1 to 4 and the second `S` on line 12, the error is at line 12. Its column is the 1-based column of the offending heading, which is column 1. Its location covers that whole heading line and ends at column 1 of the next line, as `dup` shows.

Line numbers inside heading error messages also count from the first line of the file, frontmatter included. With frontmatter on lines 1 to 4, a repeated `S` whose first copy is on line 8 and whose second is on line 12 gives a message containing `first declared at line 8` and `again at line 12`.

Orphan and empty heading errors report the heading's file-absolute line, column 1, and cover the heading line, the same as a duplicate sibling heading. Every heading `Structure` error, for an orphan, empty, or duplicate sibling heading, points at the heading itself. A first heading that is deeper than a later one is itself the orphan, so the `late` prompt reports line 7, the line of its `## Run` heading, not the line of the `# Late` heading below it.

A `Fence` error for a bad fence label reports the line where the offending fence opens, at column 1, so a fence whose opening line has extra text after `lua` on line 12 is reported at line 12, column 1. A `Fence` error for a broken fence rule covers the text of the offending line, from column 1. A `lua` fence left open, which fails with the not-closed message, points at the line where the fence opens, at column 1, so the `open` prompt reports line 9.

A bad closing line error reports the line of the offending closing line, at column 1. In this file the `lua` fence opens on line 8 and a fence line indented two spaces closes it on line 11:

````markdown
---
name: closer
description: Closes a fence with an indented line.
runvil: 0
---

## S
```lua
var.a = 1
var.b = 2
  ```
````

The error is at line 11, column 1, with the closing-line message:

````text
`lua` fence closing line must be exactly ```
````

A lookalike error reports the line of the lookalike line, at column 1. In this file the section body starts on line 8 with `Prose.` and a blank line, and a `lua` opener indented four spaces sits on line 10:

````markdown
---
name: lookalike
description: Indents a fence opener.
runvil: 0
---

## S
Prose.

    ```lua
    return 1
    ```
````

The error is at line 10, column 1, with the opening-line message:

````text
`lua` fence opening line must be exactly ```lua
````


A Lua compile failure points at the line its compiler diagnostic names, as [Lua compile failure positions](#lua-compile-failure-positions) shows.

### Byte columns

A structural failure's column is a 1-based byte column, so each multibyte UTF-8 character before the error on that line counts as more than one column. A body failure's column counts bytes, so a multibyte UTF-8 character earlier on the line pushes it past the character count.

### Failures that lack a line or column

Nearly every parse failure has a line and a column. A YAML error that the decoder gives no position for is an exception, and so is a `uses:` refusal in frontmatter that declares `uses:` away from the start of a line, such as one flow mapping that holds the whole frontmatter. A `prompts:` refusal is one too in such frontmatter, and so is the Host's not-found failure for a prompt listed there. A missing `runvil:` key, which the run's first step finds rather than the parser, is another, because the key is not in the file. A Host therefore shows the line and column when present, and otherwise the message.

An `Internal` parse failure, a fault in the parser itself, leaves the prompt's name out, and its location, when it has one, is the Engine source file and line of the fault, never a prompt line or column. Workshop shows its message without a `line {line}: ` prefix.

### Lua compile failure positions

A Lua compile failure gives its position both in its message and in its location fields. The message has the form `lua compilation error at {location} (line {source_line}): {message}`, where `{source_line}` is the file line where the block's Lua starts and `{message}` is `syntax error: ` followed by the compiler's diagnostic word for word, which names the line within the block. The location fields name the prompt and point at the file line that the diagnostic names, at column 1, so `transform` reports line 18, and a syntax error on the third line of a block whose Lua starts on line 30 reports line 32. A body failure's message, by contrast, is the plain diagnostic with no added prefix, and the name, line, and column are separate details beside it.

### Where body positions are measured

The parser measures a body failure's region within the body after the frontmatter and any leading [byte-order mark](02-file-structure.md#frontmatter-delimiters-byte-order-mark-and-line-endings), with CRLF read as LF, and reports it as the file lines and byte columns where the region starts and ends. Use the line and column to find the failure in the original file.

Body line numbers continue past the frontmatter: the first line after the closing `---` is numbered one more than the frontmatter block's line count, both `---` delimiters included. With a frontmatter block on lines 1 to 4, the body's first line is line 5.

## Run error codes

After this section you can name the error code a failed run reports and the cause behind each one.

````markdown
---
name: future
description: Greets on a supported major version.
runvil: 0
---

## Greet

```lua
return 'hello'
```
````

The run result is:

````text
hello
````

Change the version line to `runvil: 1` and run the prompt again. The run fails with code `unsupported_version` and this message, which ends with the file and line of the `runvil:` key:

````text
unsupported runvil version: 1 (this build supports major 0) (at future.md:4)
````

An error code, as [The run result](04-how-a-prompt-runs.md#the-run-result) introduces it, is the stable name of what failed. The error that ends a failed run has exactly one, which classifies the failure by what failed, and a code goes by its tag, its name in snake_case, such as `unsupported_version` or `lua_runtime`. A block that catches the same failure reads that tag as `err.code`.

### The eight code families

Every code also has a number, and the number's hundreds place the code in one of eight code families:

| Code family | Codes | What causes them |
|---|---|---|
| Parse codes (1xx) | `frontmatter_invalid`, `structure_invalid`, `fence_invalid`, `unsupported_version`, `invalid_value` | the prompt fails to parse, the `runvil:` key is missing or declares a major version other than `0`, or a value is missing or not valid |
| Lua codes (2xx) | `lua_runtime`, `lua_compile`, `lua_quota`, `call_depth_exceeded`, `substitution` | a section's Lua fails at run time or returns an unusable value, a Pack prelude cannot install, a Lua block does not compile, a log quota runs out, a call nests past the call depth cap, or a `{{ }}` substitution fails |
| Task codes (3xx) | `tasks_live`, `task_not_owned`, `task_consumed`, `task_canceled` | a chain ends with tasks still running and not idle, reaches for a task it does not own, or waits on a result twice, or a canceled task's error value is raised again |
| Model codes (4xx) | `context_overflow`, `rate_limited`, `quota_exhausted`, `overloaded`, `refused`, `timeout`, `transport`, `server_error`, `rejected`, `malformed_response`, `empty_reply`, `unavailable`, `invalid_parts`, `context_exhausted`, `model_required` | a model call fails or gets an empty reply, the Harness cannot fetch the Host's list of models, a request overflows the model's context window and compaction does not make it fit, or a model round runs when the Host gave no model |
| Tool codes (5xx) | `tool_invalid_arguments`, `tool_backend`, `tool_transport`, `tool_other`, `out_of_scope_tool`, `unbound_tool`, `model_only_tool`, `tool_loop_exhausted`, `tool_schema_invalid`, `tool_sets_invalid` | a tool fails, is out of scope or unknown, a script calls a model-only tool, the tool-call loop reaches its round cap, or a section entry's first loop round cannot freeze its tool sets |
| Store codes (6xx) | `not_found`, `already_exists`, `not_a_directory`, `is_a_directory`, `directory_not_empty`, `not_utf8`, `invalid_path`, `invalid_range`, `anchor`, `permission_denied`, `approval_required`, `scope_ended`, `read_only`, `outside_root`, `root_protected`, `cross_mount`, `io`, `unsupported`, `conflict`, `backend`, `determinism` | a `store` operation fails uncaught, a store call meets a claims conflict, or the run's files refuse the run, a task, or a tool call |
| Run codes (7xx) | `requirements_unmet`, `canceled`, `internal`, `stalled`, `args_invalid` | the environment falls short of what the prompt needs, the run is canceled, an Engine invariant breaks, no chain can move, the run's arguments are not a JSON object or do not match the prompt's `args:` declaration, or an `execute` passes arguments that the executed prompt's declaration refuses |
| Caller codes (8xx) | `recorder_failed`, `plugin_load_failed` | the code around a run fails, such as a recorder that refuses a write; a caller code never ends a run |

A failed `{{ }}` substitution is an ordinary Lua error that `pcall` can catch, and it ends the run with `substitution` when uncaught. A cancel ends the run with `canceled`, a run code, yet a canceled run is not a failed run, and Workshop's run log records it as `canceled`, not `failed`.

### The failed run's message

A failed run's message is its error's located message: the underlying error's own text followed by the text of each cause in its chain, joined by `: `, and any cause whose text already appears in the message is left out, so each text appears once. Then comes where the failure happened, when it is located, as [Where a run error's message points](#where-a-run-errors-message-points) describes. The code never replaces the message, and the message stands on its own.

### Parse codes

A prompt that fails to parse fails before any run starts, so before any section or code runs and before the wait for Packs, and its parse error kind decides the code. `Frontmatter` is `frontmatter_invalid`, `Structure` is `structure_invalid`, and `Fence` is `fence_invalid`. A `Lua` parse failure, a block that does not compile, is `lua_compile`, a Lua code (see [Lua codes](#lua-codes)), and an `Internal` parser fault is `internal`, a run code. The failure message is the parse error followed by its chain of causes, then its location form, as [Where a run error's message points](#where-a-run-errors-message-points) describes.

A prompt [listed under `prompts:`](08-jump-and-call.md#listing-prompts-under-prompts) that does not parse fails the parse of the prompt that lists it, with the code of its own parse failure. A listed prompt that the Host does not have fails it with the Host's not-found failure, which keeps the code the Host gave it, such as `not_found`, one of the [store codes](#store-codes).

A file with no `runvil:` key also fails with `structure_invalid`, but its prompt parses: the version check is the first start check on the run's first step, after the wait for Packs and before the argument and requirements checks. The run's record holds only the run's own values, the error that ended it, and an `inbox_message` event for each message the Host sent before the run's first step. The message is `not a runvil prompt: no runvil version (prompt {name})`, which ends with the prompt's frontmatter `name`.

A run fails with `unsupported_version` when the prompt's [`runvil:` key](02-file-structure.md#the-runvil-version-key) declares a major version other than `0`, and the message is `unsupported runvil version: {n} (this build supports major 0)` followed by ` (at {file}:{line})`, the line of the `runvil:` key, as `future` shows.

The version check reads every prompt the parse read: the run's own prompt first, then the prompts it lists and the prompts those list, in the order of their names. A listed prompt with no `runvil:` key or with an unsupported version refuses the run in the same two ways, even when no run would reach its `execute`, and the failure names the listed prompt: by its frontmatter `name` in `not a runvil prompt: no runvil version (prompt unversioned)`, and by its file in `unsupported runvil version: 2 (this build supports major 0) (at other.md:4)`.

The family's last code, `invalid_value`, marks a value that is missing or fails to parse or validate, such as an id, a tag, or a setting.

### Lua codes

A run fails with `lua_runtime` when a section's Lua fails at run time or returns an unusable value, and the message is the Lua error's own text, followed by ` (at {file}:{line})` when the failure is located (see [Where a run error's message points](#where-a-run-errors-message-points)). It covers an uncaught Lua failure in a walked section, a `call` chain, an executed prompt, a task, a `tasks.fanout` arm, or a library loaded with `require`, from any of these causes:

- an uncaught runtime error
- running past the memory ceiling
- a block that returns a table, whose message includes `cannot return a table as a result`

A [Pack prelude](12-tools.md#pack-preludes) that cannot install also fails the run with `lua_runtime`, before any section code runs. A prelude installs in the sections of the prompts that declare its Pack, so one that cannot install in an executed prompt fails at the `execute` instead, which raises it as an error value of kind `lua` and code `lua_runtime` (see [Packs and preludes in an executed prompt](12-tools.md#packs-and-preludes-in-an-executed-prompt)).

An [`execute`](08-jump-and-call.md#listing-prompts-under-prompts) of a name that its prompt does not list under `prompts:` fails with `lua_runtime` too, and the run's message ends with ` (at {file}:{line})`, the line of the `execute`.

A run fails with `lua_compile` when a Lua block does not compile, a parse failure that ends the run before any section or code runs (see [Parse codes](#parse-codes)), and with `substitution` when a failed `{{ }}` substitution goes uncaught (see [Placeholders in prose](07-substitution.md#placeholders-in-prose)).

A run fails with `lua_quota` when a section entry's Lua runs out its `log` event quota or its `log` byte quota, and with `call_depth_exceeded` when a `call`, `execute`, `tasks.spawn`, or `tasks.fanout` arm would nest past the call depth cap. A block can run any number of Lua instructions. The message is one of these, followed by ` (at {file}:{line})`, the line of the refused `log` call or of the `call`, `execute`, `tasks.spawn`, or `tasks.fanout` that went too deep:

````text
lua log event quota exceeded
lua log byte quota exceeded
recursion exceeded cap of {cap}
````

The call depth message reads the same whichever of `call`, `execute`, `tasks.spawn`, or `tasks.fanout` went too deep, so with a cap of 8 it reads `recursion exceeded cap of 8`. Caught with `pcall`, the same failure is an error value of kind `lua` and code `call_depth_exceeded` whose message reads like this:

````text
{file}:{line}: recursion exceeded cap of 8. Calls nest deeper than the cap allows. Nest `call`, `execute`, `tasks.spawn`, and `tasks.fanout` less deeply.
````

### Task codes

A run fails with a task code when a task error goes uncaught in a walked section, a `call` chain, an executed prompt, a task, or a `tasks.fanout` arm:

- `tasks_live`, a chain that ends with tasks still running and not idle, a leaked task
- `task_not_owned`, a task reached by a chain that does not own it
- `task_consumed`, a result waited on twice
- `task_canceled`, a canceled task's error value raised again after a wait delivers it

The message is the task error's own text, followed by ` (at {file}:{line})`, so an uncaught `task_canceled` reads `` task `{task}` was canceled (at {file}:{line}) `` (see [What a wait gives back for a canceled task](15-tasks.md#what-a-wait-gives-back-for-a-canceled-task)).

### Model codes

A run fails with a model code when a model call fails at the transport, backend, or decode layer and the failure goes uncaught, and the message is the model call's own error text. Each completion error kind has the model code of the same name in snake_case, such as `overloaded` for an overloaded backend or `timeout` for a receive timeout, and an uncaught `empty_model_reply` error ends the run with `empty_reply`. [Model request limits and failures](#model-request-limits-and-failures) lists those messages. The Harness also ends a run with a model code before it prepares the run when it cannot fetch the Host's list of models, such as `transport` when the connection to the model backend fails, and the message then starts with `the model catalog could not be fetched`.

A run fails with `context_exhausted` when a request overflows the model's context window, either on the check before sending or at the provider, and [compaction](11-conversations.md#compaction-and-context-exhaustion) does not make it fit. The message is `context exhausted: {detail}`, followed by ` (at {file}:{line})` when the failure is located, where the detail is the overflow reason in words for `precheck` and `provider`.

A run fails with `model_required` when a model round finds that the Host gave no model: an uncaught [missing-model error](10-models.md#infer-errors-and-the-missing-model-error) from [`models.infer`](10-models.md#running-a-round-with-modelsinfer) or [`models.loop`](11-conversations.md#how-the-loop-runs) fails the run with the message `model binding required for section {section}`, followed by ` (at {file}:{line})`, the line of the call. Prose by itself never requires a model; only an explicit `models.infer` of it does.

### Tool codes

A run fails with one of two tool codes when a section entry's first loop round cannot freeze its tool sets (see [When an offer takes effect](12-tools.md#when-an-offer-takes-effect) and [What a Pack's render can change](12-tools.md#what-a-packs-render-can-change)): `tool_schema_invalid` when a tool's model-facing schema does not build, and `tool_sets_invalid` when the sets, or the render answer they are merged from, break a rule of the merge that builds them. The run reports `tool_scope_validation_failed`, the round ends before its request is sent and leaves the freeze to the entry's next round, so offers still work after it, and the `models.loop` call raises an error value of kind `internal` that `pcall` catches. Left uncaught, it ends the run with its code, and the run's message begins with the error's own message (see [The failed run's message](#the-failed-runs-message)).

A schema that does not build gives one of two `tool_schema_invalid` messages, with the tool's wire name as `{name}`: a tool whose wire name breaks the wire-name rule gives `model-facing schema build failure for tool alias "{name}": invalid tool wire name "{name}": expected [A-Za-z][A-Za-z0-9_-]{0,63}`, and a tool whose parameter schema is not a JSON object gives `model-facing schema build failure for tool alias "{name}": tool "{name}" parameters schema must be a JSON object`.

Each broken merge rule has its own `tool_sets_invalid` message, where `{tool}` reads `{id} of the {pack} Pack in the {set}` and `{set}` is `Static Set` or `Dynamic Set`:

- Two tools that share a wire name give `the tools {tool} and {tool} share the wire name "{name}", and a wire name names one tool across a section's Static Set and Dynamic Set; offer only one of them`.
- A Pack's render that returns a tool under another Pack's id gives `the {pack} Pack's render returned {tool}; a Pack renders only tools whose id starts with its own Pack id`.
- A Pack's render that returns a run catalog tool the section did not offer in that set gives `the render returned {tool}, a run catalog tool the section did not offer in that set; a render returns a catalog tool only into a set the section offered it in`.
- A Pack's render that returns a catalog tool with other parameters than the section offered it with gives `the {pack} Pack's render returned {tool} with other parameters than the section offered it with; a render keeps a catalog tool's parameters, so it returns other parameters as a tool under a name of its own`.
- A render answer with tools for a set the section did not offer the Pack into gives `the {pack} Pack's render returned {tool}, a set the section did not offer the {pack} Pack into; a render returns tools only for the sets the section offered its Pack into`.
- A render answer that names other Packs, or the offered Packs in another order, gives `the render answered the Packs {answered} where the section offered the Packs {asked}; a render answers each offered Pack once, in offer order`, with each list of Pack ids in brackets, such as `[web, gh]`.

A run fails with one of the other tool codes when a tool call goes wrong and the failure goes uncaught (see [Tool errors](12-tools.md#tool-errors)):

- `tool_invalid_arguments`, `tool_backend`, `tool_transport`, or `tool_other`: a dispatched tool fails, because it rejects its arguments, its backend fails or refuses the request, the call fails at the transport layer, or for any other reason. `tool_invalid_arguments` also fires when a script `tools.call` passes invalid arguments to an adhoc tool (failing pre-call JSON Schema validation before the handler runs) and when `models.loop` aborts on a tool's fourth consecutive invalid-argument round past the 3-retry cap (across adhoc schema validation, `stop = true` batch exclusivity or ordering violations, and Pack `tool_invalid_arguments` failures), with message `tool "{alias}" failed argument validation past the retry limit of 3 consecutive retries; latest error: {latest} (at {file}:{line})`
- `out_of_scope_tool`: the model calls a tool outside the section entry's [tool scope](12-tools.md#tool-scope)
- `unbound_tool`: a `tools.call` names an id that is missing from both the defined adhoc tools and the run's catalog
- `model_only_tool`: a `tools.call` names a catalog tool marked `model_only_call`
- `tool_loop_exhausted`: the tool-call loop reaches its round cap before the model gives a final reply or, when `stop = true` tools are offered in the Static Set, before an accepted call to a `stop = true` tool completes

A tool marked `model_only_call` is one only a model may call (see [Model-only tools](12-tools.md#model-only-tools)), so a script's `tools.call` of it is refused, whether the script names it by id or passes its Tool object. The tool stays in the catalog, a section can still offer it with `tools.offer`, and the model's own call of it goes through. The refusal raises an error value of kind `model_only_tool` whose `name` field holds the name the script passed, and `pcall` catches it like any other error value. Left uncaught, it ends the run with code `model_only_tool` and this message, where `{name}` is the id the script passed, `{id}` is the catalog tool's own id, and the location is the line of the `tools.call`:

````text
tool "{name}" ({id}) is model-only: only a model may call it, so a script cannot; offer it with tools.offer and let the model call it (at {file}:{line})
````

### Store codes

A run fails with a store code when a `store` operation fails and goes uncaught, and the code names how it failed, such as `not_found` or `invalid_path` (see [When a store call fails](09-the-store.md#when-a-store-call-fails)). An uncaught `store.read('missing.txt')` fails the run with `not_found` and a message that includes `file not found in store: missing.txt`.

A store call that meets a claims conflict fails the run with `determinism` (see [Races, claims, and determinism](09-the-store.md#races-claims-and-determinism)), and its message starts with `store determinism violation: `. Unlike other store failures, any claims conflict ends the run on the spot even when a `pcall` surrounds the call, including a `pcall` a library runs while it loads, and the run alone counts as failed, whichever task or arm made the call.

A store call gives eight of the store codes: `not_found`, `not_a_directory`, `is_a_directory`, `directory_not_empty`, `invalid_path`, `invalid_range`, and `anchor` for a failure that `pcall` can catch, and `determinism` for a claims conflict. The other thirteen name failures of real files, mounts, and policies, and a store call never gives one, because the store is in memory and under no policy. One of them reaches a run only when the run's files, the filesystem the Host gives a run for its tool calls, refuse the run its access, or refuse a task or a tool call its own. Left uncaught, that failure ends the run with the code of the files' failure, such as `backend`, and a message that starts `file access failed: `.

### Run codes

A run fails with `requirements_unmet` when the environment falls short of what the prompt needs: a required Pack is missing or unavailable, the model that fills a role fails a [requirement the prompt declared](10-models.md#what-the-run-checks) for it, a `min_context` or a `thinking` setting, the Host gave a role map that holds models but has no `default` entry, or a tool in the run's catalog or a Pack in its roster has a Pack id the Engine reserves, `adhoc` or `dynamic`. Before the run starts, the Harness also ends a run with `requirements_unmet` when the Host's selected model is missing from its list of models. These start checks are the whole of `requirements_unmet`: a check that a section's own Lua makes, and fails with `error` or `assert`, ends the run with `lua_runtime`, as any uncaught Lua error does (see [Lua codes](#lua-codes)).

The message of a refused run starts with `the environment cannot satisfy this prompt:` and adds one line for each gap. Pack lines come first, then the model lines in role order (`default`, `strong`, `small`, `fast`, `creative`), and for one role the context line comes before the thinking line. When a gap is one the prompt caused, the message ends with ` (at {file}:{line})` after its last line, naming the `uses:` line when a declared Pack is missing or unavailable, and otherwise the `models:` line of a declared role requirement that falls short. An unknown window or thinking capability reads `none`. If enabling thinking needs a setting the deployment cannot supply, the notice gives the reason. Here are examples for known limits and modes:

````text
- role 'strong': requires a context of at least 200000 tokens; the model filling it provides 32000
- role 'strong': requires 'thinking: true'; the thinking capability of the model filling it is Never
- role 'small': requires 'thinking: false'; the thinking capability of the model filling it is Always
````

A role map that holds models but has no `default` entry gives a single model line, because the checks of the declared requirements are skipped in that case:

````text
- role 'default': requires a model; the caller's role map has no 'default' entry
````

That gap is the caller's, as a reserved Pack id is, so the message of a refusal made only of the caller's gaps holds the opening line and one line for each gap, and leaves the location out.

These checks cover every prompt the parse read: the run's own prompt and each prompt that the `prompts:` lists reach from it (see [Listing prompts under `prompts:`](08-jump-and-call.md#listing-prompts-under-prompts)). A listed prompt's gap refuses the run even when no run would reach the `execute`, and its line starts with that prompt's name, as in `- review.md: kit is unavailable: the kit server is down`. Within each kind of line, the lines of the run's own prompt come first and those of the listed prompts follow in the order of their names, so the model lines are in role order for each prompt in turn. The location at the end of the message is in the first prompt that caused a gap, the run's own before the listed ones: that prompt's `uses:` line when a Pack it declares is missing or unavailable, and otherwise its `models:` line, as ` (at review.md:5)` is for the `uses:` line of `review.md`.

[How the Host fills and checks roles](10-models.md#how-the-host-fills-and-checks-roles) covers each check. The run is refused at its first step, before any section runs.

A run fails with `args_invalid` when its arguments are not a JSON object, or do not match the prompt's `args:` declaration. The arguments of a run are one JSON object, which the caller passes as text when it starts the run, and the frontmatter key `args:` declares the shape of that object (see [Declaring arguments in frontmatter](06-arguments.md#declaring-arguments-in-frontmatter)). This prompt declares two arguments and requires `query`:

````markdown
---
name: lookup
description: Looks up papers that match a query.
runvil: 0
args:
  type: object
  properties:
    query: { type: string }
    limit: { type: integer, default: 10 }
  required: [query]
---

## Search

```lua
return 'looking up ' .. args.query .. ', at most ' .. args.limit
```
````

Run it with the arguments `{"limit":5}`, which leave out `query`. The run fails with code `args_invalid` and this message:

````text
argument `query` is required
````

The message names the argument at fault and what the declaration requires of it, and it ends there. An `args_invalid` failure of the run's own arguments leaves out the file and the line, because the arguments come from the caller and the fault lies outside the prompt's lines. The argument check is the second start check on the run's first step, after the version check and before the requirements check. So the run is refused before any section runs: the refusal comes before any of the prompt's Lua runs, so the failure is out of the prompt's reach, and the run's record holds only the run's own values, the error that ended it, and an `inbox_message` event for each message the Host sent before the run's first step.

The check reports the first mismatch only, and it looks in a fixed order: text that fails to parse as JSON, then JSON other than an object, then each object's declared fields in name order, then its undeclared fields in name order. Each of these runs of `lookup` fails with one message:

- The argument text `papers` is not JSON, and the message is `the arguments are not valid JSON: expected value at line 1 column 1`, where the text after the colon is the JSON parser's own reason.
- The argument text `["papers"]` is JSON but not an object, and the message is `the arguments must be a JSON object, got array`.
- The arguments `{"limit":"five"}` have two mismatches, a `limit` that is not an integer and a missing `query`, and the message is only ``argument `limit` must be an integer, got string``, because `limit` comes before `query` in name order.

A prompt that leaves the `args:` key out takes one optional string named `text` (see [The default `args:` declaration](06-arguments.md#the-default-args-declaration)), so the check holds for it too. The `steady` prompt at the start of this chapter, run with the arguments `{"query":"papers"}`, fails with ``argument `query` is not declared; the declared arguments are `text` ``.

An [`execute`](08-jump-and-call.md#arguments-for-an-executed-prompt) checks the arguments it passes in the same way, against the `args:` declaration of the prompt it executes, and a mismatch gives the same message and the same code. That failure comes after the start checks, though. It is raised in Lua at the `execute`, before the executed prompt starts, as an error value of kind `lua` whose `code` is `args_invalid`, so a `pcall` around the `execute` catches it. Left uncaught, it ends the run with code `args_invalid`, and its message ends with ` (at {file}:{line})`, the line of the `execute`, because the prompt that runs the `execute` built those arguments.

[Argument errors](06-arguments.md#argument-errors) lists every message an argument failure gives.

A run ends with `canceled` when the Host cancels it, or when the canceled error from a stop goes uncaught. A canceled run is not a failed run, and Workshop reports it as `the agent run was canceled` (see [Canceled runs and runs that end before they start](#canceled-runs-and-runs-that-end-before-they-start) and [Cancellation and stops](#cancellation-and-stops)).

A run fails with `internal` when an Engine invariant breaks, a fault in the Engine rather than in the prompt. That includes Harness mistakes such as an answer of the wrong kind, an answer for an id never issued, or a second answer to one effect. The message starts with `internal invariant violated: {message}` and ends with ` (at {file}:{line})`, which names an Engine source file and line rather than a place in the prompt. The Harness also ends a run with `internal` when the run is still pending, its main chain does not wait for input, and the Harness has nothing to wait for, which means it lost track of an effect, and the message is then `the effect loop has nothing to await for a pending run`.

A run fails with `stalled` when no chain can move and the main chain does not wait on its own inbox, the one inbox the Host can fill. Every chain left waits on something only another waiting chain could end, such as an owner waiting on a task that waits for a message only that owner could send (see [When a run stalls](15-tasks.md#when-a-run-stalls)). The message names, in id order, the tasks that wait on their inboxes, and the error's facts hold their ids. A stall lacks a location, so the message is its own text:

````text
the run stalled: no chain can move, and these tasks wait on their inboxes: {ids}
````

A stall with no task waiting on its inbox ends the run with `internal` instead, because only an Engine fault can leave every chain stuck that way, and its message starts `internal invariant violated: the scheduler stalled with no ready chain, no in-flight request, and no queued chain that can be admitted`. A main chain that waits in `tasks.receive()` with nothing else to run never stalls: the run waits for the Host's next message or a cancel (see [While the section waits](05-lua-environment.md#while-the-section-waits)).

### Caller codes

The caller codes name failures in the code around a run rather than in the run itself: `recorder_failed` when the Host's recorder refuses a write, and `plugin_load_failed` when a Plugin's entry point does not open or load.

A caller code never ends a run. `Harness::run` hands the Host the run's result, and it fails only when the Host's recorder refuses a write, with `recorder_failed`. A prompt that raises an error value whose `code` names a caller code ends the run with `internal`, keeping the message.

### Canceled runs and runs that end before they start

A run the Host cancels ends with the canceled error, whose code is `canceled`, rather than as a failed run, and Workshop's run log records its status as `canceled`, not `failed`. That holds even for a cancel that comes before the run starts or while the Harness looks up the model.

A frontmatter parse failure ends the run with `frontmatter_invalid`, and a parse failure in the prompt body ends it with its own code, such as `structure_invalid` or `fence_invalid`. A run that ends before it starts (see [Preparing the run](04-how-a-prompt-runs.md#preparing-the-run)) ends with a model code when the Harness cannot fetch the Host's list of models, `requirements_unmet` when that list does not hold the selected model, or the code of its parse failure, such as `structure_invalid` or `lua_compile`, when the prompt does not parse. Its message is the full chain of causes, followed by its location form when it has one: a parse failure ends with its location form, while a model lookup failure ends with its own text.

Each of these codes belongs to one of the eight code families, as every code the Harness reports does.

### Codes through calls

The Lua codes hold alike in a walked section, a `call` chain, an executed prompt, a task, and a `tasks.fanout` arm. A failure in a chain that `call` ran reaches the calling block as an error value that `pcall` catches, and its `code` is the code the same failure ends the run with when it goes uncaught, such as `not_found` for a `store.read` of a missing file. A failure inside an executed prompt keeps its code through the [`execute`](08-jump-and-call.md#catching-a-failed-execute) in the same way, along with its kind, its message, and the file and line of the executed prompt where it happened.

Passing the call depth cap through `call`, `execute`, `tasks.spawn`, or `tasks.fanout` ends the run with `call_depth_exceeded`, not `lua_runtime`, even though a `pcall` that catches the same error reads its kind as `lua`. When a `call`, an `execute`, or a task wait fails and the prompt does not catch it, the run ends with that failure's own code rather than as a generic `lua_runtime` failure, such as `call_depth_exceeded` for the call depth cap, because the error passes up through every parent intact.

## Error kinds in Lua and the run error they become

After this section you can read the error kind and code of a caught failure and predict the code the same failure ends the run with when no `pcall` catches it.

````markdown
---
name: summary
description: Turns a failed model call into the section's result.
runvil: 0
---

## Draft

Draft the summary.

```lua
local ok, reply = pcall(models.infer, prose)
if ok then
  return reply
end
if reply.kind == 'model_failure' then
  return 'skipped: ' .. reply.message
end
error(reply)
```
````

When the model call succeeds, the run result is the model's reply. When it fails outside the prompt, for example because the backend cannot answer, the run result is `skipped: ` followed by the failure's message. Any other failure is raised again unchanged, so the run ends exactly as it would have without the `pcall`.

### Sixteen error kinds

Every Engine failure that reaches Lua has exactly one of sixteen error kinds in its error value's `kind` field: `lua`, `context_exhausted`, `empty_model_reply`, `model_failure`, `model_required`, `canceled`, `tool_loop_exhausted`, `tasks_live`, `task_not_owned`, `task_consumed`, `out_of_scope_tool`, `unbound_tool`, `model_only_tool`, `tool`, `store`, and `internal`.

Error kinds and codes are separate vocabularies. An error kind is the broad class Lua sees in an error value's `kind`, and a code is the exact failure, which Lua sees in its `code` and which the run's error has when the failure ends the run. One error kind covers several codes, as `internal` does for a failed tool freeze, `tool_schema_invalid` or `tool_sets_invalid`, and for an Engine fault, `internal`, and as `lua` does for the refusals of an `execute` (see [Task and section path errors](#task-and-section-path-errors)).

### Model setting errors

Frontmatter sets requirements before Lua runs. A malformed role declaration fails the parse. A bound model that fails `min_context` or `thinking` gives `requirements_unmet` at startup. Lua can handle a preference that depends on the available model by passing options to [`models.get` or `models.use`](10-models.md#deriving-a-handle).

Both functions validate the selection before making a model request or changing the chain. For a rejected setting, `pcall` returns `false` and an error table with `kind = "lua"`, `code = "invalid_value"` and a `reason`:

| `reason` | What happened | What can change |
| --- | --- | --- |
| `unsupported_setting` | The deployment lacks the requested control or exact level | Choose an acceptable advertised alternative |
| `unknown_capability` | Runvil cannot verify thinking support or a required default | Use ordinary defaults if acceptable, or supply verified deployment information |
| `conflicting_settings` | The combination fails, for example a budget with thinking off | Change the combination, including inherited temperature or output cap if necessary |
| `requirement_conflict` | A choice contradicts the role or a frozen deployment changed | Honor the role, or start a fresh selection on a compatible deployment |
| `invalid_value` | An option name, type, value or limit is invalid | Correct it, checking `max_output`, the shared window and `budget_range` |

`unsupported_setting` alone can mean the deployment cannot think, offers an empty list of levels or rejects another control such as temperature or tools. Only `unsupported_setting` with `name = "effort"` means the deployment offers active levels but lacks the literal level you requested. Here the only preference inside `pcall` is `xhigh`. This review accepts `high` instead, but propagates every other failure:

````lua
local base = models.get('strong', { max_tokens = 4096 })
local ok, review = pcall(models.get, base, { effort = 'xhigh' })
if not ok then
  local err = review
  if type(err) == 'table' and err.reason == 'unsupported_setting' and err.name == 'effort' then
    review = models.get(base, { effort = 'high' })
  else
    error(err)
  end
end
return models.infer(review, prose)
````

Only the final line asks a model. Catching the preference separately keeps a transport failure or an oversized prompt out of the fallback. See [Moving a review to another deployment](10-models.md#moving-a-review-to-another-deployment) for the complete prompt. A loop also checks tool support when it knows which tools the request will offer.

### The `model_failure` and `model_required` error kinds

The `model_failure` error kind marks a transport, backend or decode failure. An empty reply has its own kind, `empty_model_reply`. The `model_required` error kind marks the [missing-model error](10-models.md#infer-errors-and-the-missing-model-error), a `models.infer` or `models.loop` round that finds the Host gave no model. [`models.use`, `models.get`, and `models.current`](10-models.md#when-the-role-map-is-empty) raise an ordinary error of kind `lua` instead when the Host gave no model for the role.

Both values hold only the fields every error value has. Left uncaught, a `model_failure` value ends the run with its own model code, such as `overloaded` or `timeout`, and a `model_required` value ends it with `model_required`.

### The `internal` error kind

The `internal` error kind marks a failure that falls outside the other kinds. A violated internal invariant and a section entry's failed tool freeze reach Lua as kind `internal`, while a store failure has its own kind `store` and a failed model call its own kind `model_failure`.

An `internal` error value holds only the fields every error value has. Left uncaught, it ends the run with `tool_schema_invalid` or `tool_sets_invalid` for a failed tool freeze (see [Tool codes](#tool-codes)), or `internal` for an Engine fault.

Many authoring and argument errors give `kind = "lua"` and `code = "lua_runtime"`. A rejected model setting gives `invalid_value` and arguments refused by an executed prompt give `args_invalid`. The kind and the code are both `internal` when the Lua runtime's own machinery fails.

### Uncaught failures keep their code

An uncaught failure ends the run with its own error, its code, message, and facts intact, never flattened to a message string, so the run ends with the same code the error value's `code` field shows.

### Raising a caught error value again

A caught error value raised again with `error(err)` before the block makes another [suspending call](05-lua-environment.md#lua-blocks-section-vms-and-engine-globals), a call that waits on the Harness, ends the run exactly as if it had never been caught, with the same code (see [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors)). Raised again after another suspending call, a caught error value of any kind but `lua` still ends the run with its original error, while a `lua` value ends it as an ordinary Lua runtime error, `lua_runtime`.

That is what `summary` relies on. A section can turn a caught `model_failure`, a model call the Harness cannot complete, into its result, and raise every other kind again with `error(reply)` before any other suspending call, so the run ends exactly as it would have without the `pcall`.

A transport, backend or decode failure raises `model_failure`, and an empty model reply raises `empty_model_reply`. The missing-model error raises `model_required`, a script's `tools.call` of a model-only tool raises `model_only_tool`, and a failure that falls outside the other kinds, such as a failed tool freeze or an Engine fault, raises `internal`. The same rules apply inside a `tasks.fanout` arm.

Left uncaught, a [`models.loop`](11-conversations.md#loop-arguments-and-errors) failure ends the run like this:

| Error kind from `models.loop` | Code when uncaught |
|---|---|
| `lua` | `lua_runtime` for a bad loop call, `invalid_value` for incompatible model settings |
| `empty_model_reply` | `empty_reply` |
| `context_exhausted` | `context_exhausted` |
| `tool_loop_exhausted`, `out_of_scope_tool` | the code with the same tag as the kind |
| `tool` | `tool_invalid_arguments`, when a tool exceeds the 3-retry consecutive invalid-argument cap |
| `model_failure` | its own model code, such as `overloaded` or `timeout` |
| `model_required` | `model_required` |
| `internal` | `tool_schema_invalid` or `tool_sets_invalid` for a failed tool freeze |

Raised again later, after another suspending call, each error kind ends the run like this:

| Error kind raised again later | Code that ends the run |
|---|---|
| `lua` | `lua_runtime` |
| `empty_model_reply` | `empty_reply` |
| `model_failure` | its own model code, such as `overloaded` or `timeout` |
| `context_exhausted` | `context_exhausted` |
| `tool_loop_exhausted`, `out_of_scope_tool`, `unbound_tool`, `model_only_tool` | the code with the same tag as the kind |
| `tool` | its own tool code: `tool_invalid_arguments`, `tool_backend`, `tool_transport`, or `tool_other` |
| `store` | its own store code, such as `not_found` |
| `model_required` | `model_required` |
| `tasks_live`, `task_not_owned`, `task_consumed` | the code with the same tag as the kind |
| a canceled task's `canceled` value | `task_canceled` |
| `internal` | `tool_schema_invalid` or `tool_sets_invalid` for a failed tool freeze, or `internal` for an Engine fault |

Every kind but `lua` raised again later keeps its whole original error, its code, message, fields, and line included, so it ends the run as it would have uncaught. A `lua` value raised again later is rebuilt as a plain Lua runtime error, code `lua_runtime`, that keeps its message and points at the `error` line. A `canceled` value from a canceled run or a stopped call, raised again later, ends the run with the canceled error, as [Cancellation and stops](#cancellation-and-stops) explains.

### Task and section path errors

When a task error ends the run uncaught, in any chain, the run ends with its task code: `tasks_live` for a leaked task, `task_not_owned` for a task reached for by a chain that does not own it, `task_consumed` for a result waited on twice, and `task_canceled` for a canceled task's `canceled` value re-raised right after the wait (see [Ownership, leaked tasks, and abandonment](15-tasks.md#ownership-leaked-tasks-and-abandonment)).

Left uncaught, a not-found error or a malformed section path error ends the run with `lua_runtime` (see [Resolving section paths](08-jump-and-call.md#resolving-section-paths)). The not-found error names the path in this text, and the run's message ends with ` (at {file}:{line})`, the line of the `jump`, `call`, `require`, or other call that named the path:

````text
section `{path}` not found: {where}
````

A refused [`execute`](08-jump-and-call.md#catching-a-failed-execute) is an error value of kind `lua` whatever the refusal, and its `code` tells the refusals apart: `lua_runtime` for a name that the prompt does not list under `prompts:` or an argument of the wrong form, `args_invalid` for arguments that the executed prompt's `args:` declaration refuses, and `call_depth_exceeded` for the call depth cap. Left uncaught, it ends the run with that code, and the run's message ends with ` (at {file}:{line})`, the line of the `execute`.

## Model request limits and failures

After this section you can catch a failed model call, read its completion error kind and message, and know how the response cap and the receive timeout bound each round.

````markdown
---
name: summary
description: Turns a failed model call into the section's result.
runvil: 0
---

## Draft

Draft the summary.

```lua
local ok, reply = pcall(models.infer, prose)
if ok then
  return reply
end
if reply.kind == 'model_failure' then
  log('model call failed')
  return 'skipped: ' .. reply.message
end
error(reply)
```
````

This is `summary` from the previous section with one `log` line added. When the backend answers with status 503, the run result is:

````text
skipped: summary.md:12: the model backend is overloaded (status 503)
````

The block catches the model call failure, checks for kind `model_failure`, logs a checkpoint, and returns `skipped: ` plus the error's message, which starts with the file and line of the `models.infer` call.

### Completion errors and how Lua sees them

A model call that fails surfaces as a completion error, and every completion error has a completion error kind that names what went wrong, such as `Overloaded` or `Timeout`. When the model request for a `models.infer` round fails, the `models.infer` call raises that failure as its error.

When the prompt catches a model call failure, the error value has kind `model_failure`, whether the cause is a connection failure, a receive timeout, a backend error status, a malformed or oversized reply, or a disabled gateway. An empty reply is the one case that differs, with kind `empty_model_reply` instead. A model call failure that the prompt does not catch ends the run with its model code, such as `overloaded`, and the run's message starts with the failure's own text, such as `the model backend is overloaded (status 503)`, and ends with ` (at {file}:{line})`, the line of the call.

A model failure caused by a backend HTTP status puts ` (status {status})` after the kind's fixed phrase, where `{status}` is the status code. That is how `summary` returns `skipped: summary.md:12: the model backend is overloaded (status 503)` when the backend answers with status 503.

Each completion error kind has one cause and a fixed answer to whether it is retryable:

| Completion error kind | What causes it | Retryable |
|---|---|---|
| `Transport` | a failed connection, a broken stream, or an error reply whose body cannot be read | yes |
| `Timeout` | the headers or the next chunk miss the receive timeout | yes |
| `MalformedResponse` | a reply that cannot be understood, an oversized one included | yes |
| `RateLimited` | status 429 for a transient rate limit (including `"quota"` messages with a short retry hint or a per-minute or per-second bucket unless a hard quota marker is present) | yes |
| `QuotaExhausted` | status 429 for a spent or hard-zero quota, daily or monthly cap, or billing or credit limit | no |
| `Overloaded` | status 503 or 529, or a 5xx whose body names `overloaded` | yes |
| `ServerError` | any other 5xx status | yes |
| `Refused` | status 400 whose body names a content policy term and no context limit | no |
| `ContextOverflow` | status 400 or 413 whose body names a context limit | no |
| `Unavailable` | model access turned off or not configured, or status 401 or 403 | no |
| `Rejected` | any other non-success status | no |
| `EmptyReply` | a reply with no tool calls and no text other than whitespace | no |
| `InvalidParts` | a caller built a tool call or completion from parts the validating constructors refuse | no |

### The response cap and the receive timeout

The response cap is the largest model reply a run accepts, 16 MiB by default, and the receive timeout is the longest wait for the next part of a model reply, 120 seconds by default. Both apply to every model round in the run, both `models.infer` rounds, nested ones included, and `models.loop` rounds, so an oversized or stalled reply ends that round with an error instead of hanging the run.

The receive timeout bounds each wait for the next part of a model reply, first the headers and then each body chunk. Every chunk that arrives restarts the wait, and no limit covers the whole request, so a reply that keeps streaming is never cut off.

### What a model failure message holds

A caught model call failure other than an empty reply holds only the fields `kind`, `code`, and `message`, and its `code` is the completion error kind in snake_case, such as `overloaded` or `rate_limited`. Its message is the line of the call followed by the failure's prose, which never includes the backend's reply body, so a hostile or private payload cannot leak into Lua or forge a log line there. When the failure goes uncaught, the failed run's message can hold the body after the prose.

### Connection, timeout, and malformed-reply failures

A failed connection, a broken stream, or an error reply whose body cannot be read fails the round with completion error kind `Transport`, and the failure is retryable. A model reply whose headers or next chunk do not arrive within the receive timeout fails the round with completion error kind `Timeout`, and the failure is retryable. Their messages are:

````text
the connection to the model backend failed
the model backend did not answer in time
````

A reply that cannot be understood fails the round with completion error kind `MalformedResponse`, and the failure is retryable. The message is a fixed phrase followed by what is wrong, as in the second line here:

````text
the model backend sent a reply that could not be understood: {specific}
the model backend sent a reply that could not be understood: completion stream ended without the [DONE] sentinel
````

When a `length` or `content_filter` [finish reason](11-conversations.md#empty-replies-and-finish-reasons) cuts off a batch of tool calls, the round fails as `MalformedResponse` with the fixed phrase followed by `: tool-call batch truncated by finish_reason "length": partial arguments must not execute`, or `"content_filter"` in place of `"length"`, so partial tool arguments never run.

A model reply that would pass the response cap is refused as its bytes arrive, before any of it is decoded, as `MalformedResponse`, and the cap covers error replies as well as successful ones. The fixed phrase ends one of three ways:

````text
the model backend sent a reply that could not be understood: response stream exceeds the {max_bytes}-byte limit
the model backend sent a reply that could not be understood: response body exceeds the {cap}-byte limit
the model backend sent a reply that could not be understood: response body of {len} bytes exceeds the {cap}-byte limit
````

The first is a successful reply over the cap, the second an error reply over the cap, and the third an error reply whose advertised length is already over the cap. A response-cap or receive-timeout failure is kind `model_failure` when caught, with code `malformed_response` or `timeout`, and ends the run with that code when uncaught, and it counts as transient, so running the prompt again may succeed.

### Failures from a backend status

A backend status 429 is classified across three ordered tiers into `RateLimited` (retryable) or `QuotaExhausted` (not retryable). First, hard or long-horizon quota markers always classify as `QuotaExhausted`, even alongside a retry hint or `Retry-After` header: `insufficient_quota`, a hard-zero limit (`limit: 0` or `"quotaValue": "0"`), daily or monthly caps (`perday`, `per_day`, `per day`, `daily quota`, `permonth`, `per_month`, or `monthly quota`), and exhausted credit or billing limits (`credit balance`, `out of credit`, or `billing hard limit`). Second, transient rate-limit signals classify as `RateLimited` even when the provider calls the bucket a `quota` or mentions `billing`, as long as any body retry hint (`retryDelay`, `retry in ...`, or `try again in ...`) stays within 300 seconds: a `Retry-After` or `retry-after-ms` header of at most 300 seconds, or a body marker for a retry wait or short-window rate bucket (`retrydelay`, `please retry in `, `try again in `, `perminute`, `per_minute`, `per minute`, `tokens per min`, `requests per min`, `persecond`, `per_second`, `per second`, `per100seconds`, `rate_limit_exceeded`, or `rate_limit_error`). Third, any remaining 429 whose body mentions `quota`, `billing`, or `credit` (including one whose retry hint exceeds 300 seconds) fails as `QuotaExhausted`, and every other 429 fails as `RateLimited`. Their messages are:

````text
the model backend is limiting the request rate (status 429)
the model backend says the usage quota is spent (status 429)
````

A backend status 503 or 529, or any 5xx status whose body names `overloaded`, fails the round as `Overloaded`, and any other 5xx status fails as `ServerError`. Both are retryable, and their messages are:

````text
the model backend is overloaded (status {status})
the model backend reported a fault of its own (status {status})
````

A `models.loop` round answered with status 500 raises `the model backend reported a fault of its own (status 500)` out of the call, so the code after the call does not run. A 502 whose body holds forged log text still shows only `the model backend reported a fault of its own (status 502)`.

A backend status 400 whose body names a content policy term and no context limit fails the round as `Refused`, and a status 400 or 413 whose body names a context limit fails as `ContextOverflow`. Neither is retryable, and their messages are:

````text
the model backend refused the request on content policy grounds (status 400)
the request is larger than the model's context window (status {status})
````

A provider overflow in `models.infer` gives `kind = "model_failure"` and `code = "context_overflow"`. A `models.loop` round tries [compaction](11-conversations.md#compaction-and-context-exhaustion) and raises `context_exhausted` when the conversation still cannot fit. Its `reason` is `precheck` or `provider`, depending on where the overflow was detected.

When model access is turned off or not configured, every model round fails as `Unavailable` before any request goes to the network, and the failure is not retryable. A backend status 401 or 403 also fails the round as `Unavailable`, and it is not retryable. Their messages are:

````text
model access is turned off or not configured
the model backend did not accept the credentials (status {status})
````

Any other non-success backend status fails the round as `Rejected`, and it is not retryable:

````text
the model backend rejected the request (status {status})
````

A backend status 400 whose body names no context limit, such as one that reports an unknown field, propagates out of `models.loop` as a rejection with the message `the model backend rejected the request (status 400)`, and no compaction runs.

### Errors inside a reply stream

When the backend reports an error inside a reply stream that has already begun, the round fails by the error's text alone, with the kind's fixed phrase and no status. Text naming a context limit is `ContextOverflow`, a quota or billing word is `QuotaExhausted`, `overloaded` is `Overloaded`, a content policy term is `Refused`, and anything else is `Transport`.

### Empty replies and unexpected tool calls

A reply with no tool calls and no text other than whitespace fails as `EmptyReply`, and it is not retryable:

````text
the model replied with no text and no tool calls
````

An uncaught `empty_model_reply`, including one the prompt caught and raised again, ends the run with code `empty_reply` and keeps its message.

When the model answers a `models.infer` round with tool calls, the call fails as `MalformedResponse`, and it is retryable:

````text
the model backend sent a reply that could not be understood: the round sent tool calls, but no tools were advertised
````

### Seeing raw model traffic in debug mode

In Host debug mode, the run adds `Request` and `Response` events that hold the raw model request and response bodies.

## Retryable failures

After this section you can tell from a failed run whether running it again may help.

````markdown
---
name: brief
description: Sends one model round and returns the reply.
runvil: 0
---

## Write

Write a one-line brief.

```lua
return models.infer(prose)
```
````

When the backend answers with status 503, the run fails with code `overloaded` and a message that starts with this text and ends with ` (at brief.md:12)`, the line of the `models.infer` call, and the failure is retryable:

````text
the model backend is overloaded (status 503)
````

When the backend answers with status 429 and a body that names a spent quota, such as `insufficient_quota`, the run fails with code `quota_exhausted` and a message that starts with this text and ends the same way, and the failure is not retryable:

````text
the model backend says the usage quota is spent (status 429)
````

Both runs fail with a model code, but only the first, `overloaded`, may succeed when you run the prompt again.

### What makes a failure retryable

A failed run is retryable only when a model call fails with a transient transport or backend problem, and that is what a retryable failure means: running the prompt again may succeed. A model call failure is retryable when it comes from a transport failure (a receive timeout included), a malformed or oversized reply, a rate limit (backend status 429), an overloaded backend (status 503 or 529), or any backend status from 500 through 599, so the retryable codes are `transport`, `timeout`, `malformed_response`, `rate_limited`, `overloaded`, and `server_error`. The failure reports the backend status when there is one, and running the prompt again is up to the Host.

### Failures outside the retryable codes

Every failure other than a transient model call failure is never retryable, and neither is a canceled run, which is not a failure:

- frontmatter and body parse failures
- Lua errors, runtime and compile errors included
- schema binding failures
- substitution failures
- an exhausted tool loop
- task failures: tasks still running and not idle when their owner ends, a task the prompt does not own, a task already consumed, or a canceled task
- a tool call outside the prompt's scope, to an unbound tool, or from a script to a model-only tool
- a required model that is missing
- an unsupported version
- unmet requirements
- arguments that do not match what the prompt declares
- tool failures
- internal failures
- a spent Lua quota
- an exceeded call depth
- an exhausted context
- store failures, claims conflicts included
- a stalled run, where no chain can move

### The completion error kind decides

Only model failures of completion error kind `RateLimited`, `Overloaded`, `Timeout`, `Transport`, `ServerError`, and `MalformedResponse` are retryable, every other kind is not, and the kind alone fixes the answer.

### Running again is up to the Host

A failed run stays as it ended, and the Engine sends a failed model round again in one case alone, inside `models.loop`. Although the model HTTP client retries eligible pre-stream rate-limit, overload, `502`, and `504` statuses up to 3 times (when any server-hinted wait is at most 65 seconds) before reporting a failed round, the Engine itself issues each model round once, and a round that still fails is reported as failed and ends the call with that failure, apart from two kinds of `models.loop` round (see [Errors while a round runs](11-conversations.md#errors-while-a-round-runs)). A round that fails as `ContextOverflow` triggers compaction, and after a compaction that passes the loop sends the round again once. A round that comes back as an empty reply is reported as completed, and the loop then takes the clean exit or raises `empty_model_reply`. The run hands its failure back as a result value instead of crashing, so running again after a retryable failure is up to the Host, and a run that fails on a transient model call problem may succeed when run again.

### Transient model failures in detail

Connection failures and receive timeouts, an error reply whose body cannot be read included, count as transient. A receive timeout fails as kind `Timeout`, the others fail as kind `Transport`, and both are retryable.

A malformed or oversized model reply counts as transient: it fails as kind `MalformedResponse` and is retryable, and an oversized body fails with the detail `response body of {len} bytes exceeds the {cap}-byte limit`. A reply stream that ends before its `[DONE]` sentinel is cut off, so it fails as a malformed reply (kind `MalformedResponse`) with the detail `completion stream ended without the [DONE] sentinel`, and it counts as transient.

A rate limit, meaning a backend status 429 that classifies as `RateLimited` rather than `QuotaExhausted` (see [Failures from a backend status](#failures-from-a-backend-status)), and an overloaded backend, status 503 or 529, count as transient. So a 429 with the body `slow down`, or a per-minute or short-retry 429 that calls its rate bucket a `quota` unless a hard quota marker is present, is retryable as `RateLimited`, while a 429 for a spent or hard-zero quota, such as `insufficient_quota`, `limit: 0`, or a daily or monthly cap, fails as `QuotaExhausted` and is not retryable.

Model backend statuses from 500 through 599 count as transient: 503, 529, and any 5xx whose body contains `overloaded` fail as `Overloaded`, and every other 5xx fails as `ServerError`.

A context overflow, a spent quota (`QuotaExhausted`), a request refused on content policy grounds (`Refused`) or otherwise rejected (`Rejected`), bad credentials (status 401 or 403, kind `Unavailable`), an empty reply, or a disabled model gateway (kind `Unavailable`) is not transient, so none of them is retryable.

When the backend reports an error partway through a streamed reply, the Harness bounds the error text, with a bound of 2000, and escapes its control characters, then classifies the failure by that text alone. Text naming an overload, such as `overloaded_error: try again`, fails as `Overloaded`, and text naming no known cause fails as `Transport`, both retryable. Text naming a context limit, a spent quota, or a content policy fails as a context overflow, `QuotaExhausted`, or `Refused`, and is not transient.

When the model answers a `models.infer` round with tool calls, although the round leaves the tool list out of its request, the call fails as a malformed reply (kind `MalformedResponse`) with the detail `the round sent tool calls, but no tools were advertised`. The failure is retryable, because a reply that breaks protocol may come back well formed on another try. When that failure ends the run, the run fails with code `malformed_response`, and it still counts as a retryable failure.

## Cancellation and stops

After this section you can predict how a run ends when the Host cancels it or stops the round in flight, and write a block that goes on after a stop.

````markdown
---
name: spinner
description: Spins until the Host cancels the run.
runvil: 0
---

## Spin

```lua
local n = 0
while true do n = n + 1 end
```
````

The loop in `spinner` is endless: the prompt lets it run on, and so does every limit. When the Host cancels the run, the section entry's Lua instruction hook sees the cancel as the code runs, the loop is aborted, and the run ends with the canceled error.

### Canceling a run

The Host can cancel a run from any thread by setting the cancel flag it gave the run when it built the run. It can cancel at any time, even while Lua is busy in a loop or waiting on a model reply, and the run's next step tears it down wherever it is.

A run the Host cancels, before it starts or while it runs, ends with the canceled error, the error whose code is `canceled`, and its message is `canceled: the run was canceled or this call was stopped`. A canceled run is not a failed run: Workshop records its status as `canceled` and reports it as `the agent run was canceled` rather than with a failure message. Inside the run, a cancel surfaces as the canceled error, whose kind and code in Lua are both `canceled`, and that error ends the run.

Once a run is canceled, it stops issuing model rounds and tool calls. Its result is decided at the next step and reported once the Host answers every request still out, whether a model reply, a [render](01-what-a-prompt-is.md#the-five-kinds-of-harness-work), a tool call, a file operation that a tool asked for, or a timer, as dropped.

### The cancel flag

The cancel flag is the one signal a cancel sets. One cancel flag is shared by the Lua instruction hook in every section VM, by every activated [Pack](12-tools.md#tools-packs-and-the-uses-key), and by the run itself, so one cancel reaches them all, and an [executed prompt](08-jump-and-call.md#one-run-shared-limits) ends with the run. A cancel stops a run even in the middle of a running Lua block, because the Engine checks the cancel flag between chain steps and from the Lua instruction hook.

A Host cancel stops a running Lua block promptly, even a tight endless loop such as `while true do n = n + 1 end` that the prompt and every limit would let run on, because the section entry's Lua instruction hook checks for cancellation as the code runs, and the run ends with the canceled error, as `spinner` shows. Canceling a run aborts a Lua block that is still running, even a tight `while true do end` loop, and even when the run is canceled before the block starts; the block ends with the canceled error.

### What a cancel does to waiting calls

A cancel never resumes a call that is waiting on the Harness, such as `models.infer`, a `models.loop` round, `tools.call`, or a timed wait. The next step tears the waiting block down, the Harness answers each call still out as dropped, and the run ends with the canceled error, so a `pcall` around the call never returns.

### The canceled error

The canceled error is the error value a cancel or a stop raises in Lua. It has kind `canceled`, the `code` `canceled`, the same message whether a cancel or a stop causes it, and no fields beyond `kind`, `code`, and `message`. The message names the line of the call that was waiting, then the canceled error's prose:

````text
{file}:{line}: The operation was canceled.
````

Your code cannot swallow a cancel. Every protected call raises the instruction hook's abort again, so a `pcall` or `xpcall` loop still unwinds to the block's guard, and an `xpcall` message handler does not run.

### Stopping the round in flight

The Host can [stop the round](01-what-a-prompt-is.md#effects-and-harness-work) in flight without canceling the run. Each `models.infer`, `models.loop` round, `tools.call`, tool call the model makes, and timed `tasks.join` or `tasks.join_any` that is waiting when the stop lands resumes with the canceled error. A wait on an inbox is outside that list, so a stop leaves it waiting (see [What a stop leaves running](#what-a-stop-leaves-running)).

````markdown
---
name: patient
description: Returns a marker when the Host stops its model round.
runvil: 0
---

## Draft

```lua
local ok, out = pcall(models.infer, 'Draft the summary.')
if not ok and out.kind == 'canceled' then
  return 'stopped'
end
if not ok then
  error(out)
end
return out
```
````

When the Host stops the round while `models.infer` waits, the run completes with this result:

````text
stopped
````

Left uncaught, the canceled error from a stop ends the run with code `canceled`, the same as a cancel, even though nothing canceled the run. A stop leaves the run's cancel flag clear, so running Lua goes on, and a block that catches the stopped call can return a result while the run completes, as `patient` does. A stop drops every tool call in flight except calls to tools that survive a stop, and the run goes on after the stop.

### The cancel check inside Lua

Running Lua checks the run's cancel flag every 10,000 instructions, a fixed interval, in each section VM's main code and in every block coroutine, so the check reaches every block of every section. The Engine also checks the flag between steps. An Engine function that reads many of your tables in one call, such as `json.encode`, `tools.offer`, or `pairs`, checks the flag at each table that has a metatable, because the instruction check runs between two Lua instructions and such a call is one instruction. `tostring`, `string.format`, `table.concat`, and `table.sort` are Lua code of the Engine's, where the instruction check runs, so they make no check of their own. A cancel takes effect at the next instruction check inside a running block, not only between blocks.

Cancellation reaches every block in a run, not only the first, because every block coroutine gets the same cancellation hook. Even pure Lua computation that stays inside Lua is aborted and never returns, such as this block after a cancel:

````lua
for i = 1, 100000 do end
return "done"
````

A block aborted by a cancel ends with the canceled error, never an ordinary Lua runtime error, and the canceled error wins over any error value the block raises.

### Telling cancellations apart

The canceled error's `canceled` value has no `task` field, so the presence of `task` tells a [task cancellation](15-tasks.md#canceling-and-listing-tasks) apart from a stop or a run cancel, and so does `code`, which is `task_canceled` for a task cancellation and `canceled` otherwise.

A cancel has a code of its own, `canceled`: a run the Host cancels ends with the canceled error rather than as a failed run.

Whatever ends a run first is the result it reports, so a run that finishes or fails before a cancel lands keeps that result.

A `canceled` error value with no `task` field that escapes a block, including a caught one raised again later after another suspending call, maps back to the canceled error and ends the run with code `canceled` rather than as a failed run.

### Catching a stopped call

`pcall` catches the canceled error from a stopped call like any other error value. A stopped `models.infer` or `tools.call` gives `ok == false` and `err.kind == 'canceled'`, and `tostring(err)` gives the error's message. That is how `patient` returns `stopped` under a stop.

Under a cancel, the `pcall` around a waiting call never returns, so a block written to catch a stop and `return 'stopped'` still ends the run with the canceled error. A prompt therefore need not tell a stop from a cancel.

### Canceling model calls, loops, tools, and fanout

On cancellation, the model reply in flight is dropped and never returns to Lua, and a canceled `models.infer` does not report a model-round failure among the run's events. Canceling a run while a `models.infer` waits on a model reply ends the run with the canceled error, in whichever section the call is.

A running `models.loop` stays cancellable, because the loop runs as Lua inside the block and the instruction check keeps running while it does. A `models.loop` round cut short by a stop raises an error value of kind `canceled` and leaves the message list as it was, and a later `models.loop` call runs as usual.

A tool call in flight during a cancel is not waited out: its answer is dropped and the run ends promptly with the canceled error, even when the tool itself would never finish, both for a `tools.call` from Lua and for a call the model makes in a loop. Canceling a run aborts an [adhoc tool](12-tools.md#adhoc-tools-with-toolsadhoc) handler even when it is stuck in an endless Lua loop such as `while true do end`, and the run ends promptly with the canceled error.

A run canceled before a fanout (`tasks.fanout`) begins ends with the canceled error before any arm runs. Canceling a run while [fanout arms](14-fanout.md#what-an-arm-sees) are suspended on model calls ends the run with the canceled error.

### What a stop leaves running

A stop reaches only the calls waiting when it lands. A stop that lands while no call is waiting leaves the run as it is, so the next call runs as usual.

A stop drops a tool's calls unless the tool's Pack marks it as surviving a stop; by default a tool does not survive a stop. A tool call that survives a stop still ends when the run ends.

A stop leaves every inbox alone, the main chain's and each task's. A [`tasks.receive()`](05-lua-environment.md#asking-the-operator) keeps waiting through the stop, and so does a task idle after [`tasks.reply`](15-tasks.md#answering-with-tasksreply), so the operator's next message, or the owner's, still reaches the prompt, and a message queued in any inbox stays queued through a stop. A message is not a stop either: it never raises `canceled`, and a message that arrives while a `models.loop` round waits steers the loop instead (see [Messages that arrive while the loop runs](11-conversations.md#messages-that-arrive-while-the-loop-runs)). When the Host stops the round and then sends a message, the stop comes first: the stopped round raises `canceled`, and the message stays queued for the chain's next read. A stop that cuts short a timed `tasks.join` or `tasks.join_any` does not cancel the tasks it waits on, so a later wait still joins them (see [Time limits on waits](15-tasks.md#time-limits-on-waits)).

## Gateway environment variables

These variables apply when the Host chooses the Gateway environment lookup. For a direct provider or a local server the Host can configure its own endpoint and model instead. See [Rust Inference](../reference/inference.md).

````text
RUNVIL_GATEWAY_URL=http://127.0.0.1:8081/v1
````

With only this variable set, the Host can connect to a keyless Gateway because `127.0.0.1` is a loopback host.

The gateway environment variables are the two settings the Host can build the Harness's model connection from. A prompt never reads them, and a missing or invalid value is a setup error the Host sees before any run starts, out of reach of every prompt.

### The gateway URL

The Gateway environment lookup requires `RUNVIL_GATEWAY_URL`. It holds the Gateway API root, such as `http://127.0.0.1:8081/v1`. The value must be an absolute `http` or `https` URL with a host and no embedded credentials, query, or fragment. A trailing slash is dropped, so `http://host:8080/v1/` becomes `http://host:8080/v1`.

### The gateway API key

`RUNVIL_GATEWAY_API_KEY` is required unless the host in `RUNVIL_GATEWAY_URL` is a loopback host. A loopback host is exactly `localhost` in any letter case, any address in `127.0.0.0/8` such as `127.0.0.1`, or `::1`. So the key is optional for `http://127.0.0.2:8081/v1`, `http://[::1]:8081/v1`, and `http://LOCALHOST:8081/v1`, while `http://localhost.evil.com:8081/v1` requires one. An empty key counts as unset, and a key that is set is still sent to a loopback URL.

### Setup errors

When a required gateway environment variable is unset, or a required key is empty, the setup fails with `missing environment variable: {name}`, such as `missing environment variable: RUNVIL_GATEWAY_URL`. When a gateway environment variable is set to a value that is not valid Unicode, the setup fails with `environment variable is set but not valid Unicode: {name}`.

When the `RUNVIL_GATEWAY_URL` value breaks the URL rule, the setup fails with a message that starts `gateway URL` and names the broken rule, such as `gateway URL must use the http or https scheme`. The message never repeats the URL.
