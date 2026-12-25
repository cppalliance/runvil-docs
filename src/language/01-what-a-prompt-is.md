# What a prompt is

A Runvil prompt is one Markdown file whose prose is meant for a model and whose Lua decides what happens to that prose. The Harness runs the file for a Host, the application that starts each run. This chapter names every part of a prompt file, shows the smallest prompts that run, and explains who does what during a run, so you know where each line you write belongs and what it can reach.

## A Markdown file that is a program

After this section you can name every part of a prompt file and say what Runvil does with each one.

````markdown
---
name: greeter
description: says hi
runvil: 0
---

## Say hi

Say hello.

```lua
return prose
```
````

Running this prompt ends with this run result (see [The run result](04-how-a-prompt-runs.md#the-run-result)):

````text
Say hello.
````

This file is a prompt file, which is a Markdown file with the `.md` extension. You write a Runvil prompt as that single Markdown file, and the file is also a program: the prose meant for a model sits right next to the Lua that decides what happens to it. Prose is the Markdown text you write for a model to read, such as `Say hello.` above. A Lua block is the code inside a fence that opens with a `lua` label, and it runs as one unit, such as `return prose` above.

### The parts of a complete prompt

A complete prompt is one `.md` file that parses and runs. The prompt above is complete and is built from YAML frontmatter, a `##` section heading, a Lua block, and prose. In it:

- The frontmatter is the YAML between the two `---` lines.
- `## Say hi` is the heading of a section, which is a heading plus everything under it up to the next heading at the same or a higher level.
- `Say hello.` is prose.
- `return prose` is a Lua block.

A prompt can have one more part, a preamble, which is the text between the frontmatter and the first heading (see [The preamble](02-file-structure.md#the-preamble)). The prompt above has none, because its first heading follows the frontmatter directly. The shipped `analyst-example.md` prompt has every part: frontmatter, a preamble of one paragraph of prose, an `## Analyze` section, and in that section prose between two Lua blocks.

### Three parts in a fixed order

A prompt file has three parts, always in this order, which is also the order Runvil reads them:

1. Frontmatter, the YAML block at the top of the file.
2. An optional preamble of prose and Lua blocks, which ends at the first heading (see [The preamble](02-file-structure.md#the-preamble)).
3. Any number of sections, including none. Each heading starts a section, and the top-level sections, the ones a run goes through in file order, are `##` headings in this guide's examples (see [Section headings and nesting](02-file-structure.md#section-headings-and-nesting)).

A preamble that holds a Lua block is a section itself, the first one the run enters. A preamble that holds only prose is commentary, which nothing reads and which has no effect on the run.

Because the preamble and the sections are both optional, a prompt of frontmatter alone is complete and runs, and so is a prompt whose preamble does all the work. [The smallest complete prompt](#the-smallest-complete-prompt) shows both.

### Frontmatter comes first

A prompt file opens with its frontmatter. The very first line of the file is `---`, YAML follows, and the frontmatter ends at the next `---` line. This is the frontmatter of the prompt above on its own:

````markdown
---
name: greeter
description: says hi
runvil: 0
---
````

The Host can read all of the frontmatter, such as `name` and `description`, as soon as the file is parsed and before any run starts.

Two mistakes stop parsing at this point. A file whose first line is something other than `---` fails with `file must begin with a --- frontmatter delimiter`, and frontmatter with no closing `---` line fails with `frontmatter was not closed with ---`.

### Lua decides what happens to prose

You put logic in Lua blocks and text meant for a model in prose. A Lua block below the prose reads that text as `prose` (see [Pending prose and the `prose` global](03-blocks-and-prose.md#pending-prose-and-the-prose-global)). The block can hand the text back as the run result with `return prose`, as the first example does, or send it to a model with `models.infer(prose)` (see [Running a round with `models.infer`](10-models.md#running-a-round-with-modelsinfer)).

Prose alone never reaches a model, and nothing reaches a model until Lua sends it with `models.infer`. Prose that no Lua reads, whether in a preamble that holds no Lua block or in a section that holds only prose, is discarded unread without needing a model, and the run continues:

````markdown
---
name: greeter
description: says hi
runvil: 0
---

This line sits in the preamble, and no Lua reads it.

## Notes

This section holds only prose.

## Say hi

```lua
return 'ok'
```
````

````text
ok
````

This preamble holds no Lua block, so it is commentary. Its line and the whole `## Notes` section are discarded unread, no model is needed, and the run goes on to `## Say hi`, whose block returns `ok` as the run result.

### Runs and run events

A run is one execution of one prompt, from its start to its run result. When the prompt's Lua runs another prompt with `execute`, that prompt is part of the same run, not a run of its own (see [Executing another prompt](08-jump-and-call.md#executing-another-prompt)). A run reports a run event for each thing that happens during it, so the Host can log them.

Runvil parses a prompt file into a parsed prompt before anything runs. A parsed prompt is the prompt file read into its frontmatter and its sections, together with every prompt that its frontmatter lists under `prompts:` for `execute` to run, each parsed the same way (see [The `prompts` key](02-file-structure.md#the-prompts-key)), and each run executes exactly one parsed prompt.

### The runvil version

Every prompt that runs declares `runvil: 0` in its frontmatter. This line is the runvil version, and it marks the file as a Runvil prompt. `0` is the only version Runvil runs.

A file that leaves the key out still parses, but its run stops before any section runs. The error has the parse error kind `Structure` (see [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds)), names the prompt's `name`, and carries the message `not a runvil prompt: no runvil version`. [Leaving out the runvil version](#leaving-out-the-runvil-version) shows this case.

## The smallest complete prompt

Here you build the smallest prompt that runs, then grow it one part at a time.

````markdown
---
name: greeter
description: says hi
runvil: 0
---
````

````text
done
````

This is the smallest prompt that runs: frontmatter with `name`, `description`, and `runvil: 0`, and nothing after it. It parses with no sections, and the run ends with `done`, the default run result when nothing returns a value. A line of prose after the frontmatter gives the same result, because that prose is a preamble with no Lua block, and nothing reads it.

### A prompt of one Lua block

Add a Lua block after the frontmatter:

````markdown
---
name: greeter
description: says hi
runvil: 0
---

```lua
return "hello"
```
````

````text
hello
````

A complete prompt needs no heading. The Lua block is this prompt's [preamble](02-file-structure.md#the-preamble), and a preamble that holds a Lua block is a section, the first one the run enters. Frontmatter and that one block run on their own, and the block's return value is the run result. With no return, the run ends with `done`. Replace the block's code with a line that has no `return`:

````lua
local x = 1
````

````text
done
````

### A section holding prose

Now move the work into a section. This prompt has one `##` section holding only a line of prose:

````markdown
---
name: greeter
description: says hi
runvil: 0
---

## Say hi

Say hello.
````

````text
done
````

Running it makes no model round, which is one request to a model and its reply. The unread prose `Say hello.` is dropped without error, and the run ends with the default run result `done`.

### A section holding Lua

Replace the prose with a Lua block:

````markdown
---
name: greeter
description: says hi
runvil: 0
---

## Say hi

```lua
return 'hello'
```
````

````text
hello
````

The block's return value is the run result. This prompt has no `models:` key (see [Model roles instead of models](10-models.md#model-roles-instead-of-models)), no tools, and no Packs, so it runs on Lua alone: the block's `return` is the whole result, and no model round happens.

### Leaving out the runvil version

Frontmatter with only `name` and `description` still parses, but the run refuses the prompt:

````markdown
---
name: greeter
description: says hi
---

## Say hi

```lua
return 'hello'
```
````

````text
not a runvil prompt: no runvil version (prompt greeter)
````

The run stops before `## Say hi` or any other section runs, so every prompt that runs declares `runvil: 0`. The error has the parse error kind `Structure`, names the prompt `greeter`, and carries the message `not a runvil prompt: no runvil version`, which the run's message follows with ` (prompt greeter)` (see [Where a run error's message points](16-limits-and-errors.md#where-a-run-errors-message-points)).

## Putting the parts together

Here you walk one complete prompt from its frontmatter to its run result and see how prose and Lua in one section work together.

````markdown
---
name: greet
description: Has the model repeat a greeting.
runvil: 0
args:
  type: object
  properties:
    name: { type: string, description: The name to greet }
  required: [name]
---

## Main

```lua
var.greeting = "Hello, " .. args.name .. "!"
```

Repeat exactly, with no extra words: {{ var.greeting }}

```lua
return models.infer(prose)
```
````

Run with the arguments `{"name":"Ada"}`, the model receives this text, and its reply is the run result:

````text
Repeat exactly, with no extra words: Hello, Ada!
````

### The frontmatter and the contract keys

The frontmatter holds `name`, `description`, `runvil: 0`, and `args:`. `uses:`, `models:`, and `args:` are the contract keys, three optional keys that state what the prompt needs from its run, and this prompt uses one of them, `args:`:

- `uses:` names the Packs the run requires (see [Tools, Packs, and the `uses:` key](12-tools.md#tools-packs-and-the-uses-key)).
- `models:` attaches requirements to the five built-in model roles, `default`, `strong`, `small`, `fast`, and `creative` (see [Declaring roles under `models:`](10-models.md#declaring-roles-under-models)).
- `args:` declares the prompt's arguments, the one JSON object a run starts with (see [Declaring arguments in frontmatter](06-arguments.md#declaring-arguments-in-frontmatter)). This prompt declares one required string argument, `name`.

The parser checks only the shape of these keys. On its first step, the run checks its arguments against `args:` and its environment against `uses:` and `models:` (see [Preparing the run](04-how-a-prompt-runs.md#preparing-the-run)).

A prompt without a `models:` key declares no model requirements. Its `models.infer(prose)` round runs on the Host's model, the model of the `default` role.

### Prose and Lua in one section

`## Main` holds a Lua block, a line of prose, and a second Lua block. The first block computes a value and stores it in `var` (see [Keeping state in `var`](05-lua-environment.md#keeping-state-in-var)) with `var.greeting = "Hello, " .. args.name .. "!"`, where the global `args` holds the run's arguments and `args.name` reads the argument `name` (see [Reading arguments from `args`](06-arguments.md#reading-arguments-from-args)).

The prose then uses the placeholder `{{ var.greeting }}` (see [Placeholders in prose](07-substitution.md#placeholders-in-prose)), which renders the stored value into the text. The last block passes that prose to `models.infer(prose)`, and `return` makes the model's reply the run result. Data moves from Lua, through prose, to the model.

The shipped `greet.md` prompt has this shape, with a `## Main` section that ends in `return models.infer(prose)`.

### Calling a tool from a section

A prompt with frontmatter and one `##` section holding a Lua block is complete, and that block can call a tool with `tools.call` (see [Calling tools from Lua and counting calls](12-tools.md#calling-tools-from-lua-and-counting-calls)). The tool can be an adhoc tool, one the section defines itself with `tools.adhoc` (see [Adhoc tools with `tools.adhoc`](12-tools.md#adhoc-tools-with-toolsadhoc)). A greeter prompt with one `## Greet` section ends its block with these lines, where `reply` holds a model's reply:

````lua
local shout = tools.adhoc({ name = 'shout', description = 'Returns the text in capital letters.', parameters = { text = 'string' } }, function(args)
  return string.upper(args.text)
end)
return tools.call(shout, { text = reply })
````

The `tools.adhoc` call defines a tool named `shout` that answers with its `text` argument in capital letters, and it returns the tool's object, which the block keeps in `shout`. The last line passes that object and the model's reply to `tools.call`. The block never offers `shout` to a model, because only its own Lua calls the tool. When the model replies `hi there`, the run ends with:

````text
HI THERE
````

The tool's answer is the block's return value, so it becomes the run result.

### Declaring a Pack

A prompt that needs a Pack lists it under `uses:`. This frontmatter declares the `web` Pack:

````markdown
---
name: researcher
description: Researches a topic on the web.
runvil: 0
uses:
  - web
---
````

The rest of a complete Pack-using prompt is the same shape as before: one `##` section holding a Lua block.

### A prompt that sends prose to a model

A prompt that sends prose to a model needs only a section that infers from its prose. It declares no model requirements, so it runs on the Host's model:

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

The frontmatter has no `models:` key. The `## Greet` block sends the section's prose to the model with `return models.infer(prose)`, and the model's reply to `Say "Hello, world!"` is the run result. The Host's model, the model of the `default` role, answers the round. A prompt can attach requirements to the five built-in roles, `default`, `strong`, `small`, `fast`, and `creative`, with the `models:` key (see [Declaring roles under `models:`](10-models.md#declaring-roles-under-models)), and it can switch to another role with `models.use` (see [Selecting a role with `models.use`](10-models.md#selecting-a-role-with-modelsuse)). The shipped `hello.md` prompt, whose preamble is the one line of commentary `A minimal test prompt.`, has this shape.

### A prompt with no contract keys

A prompt that declares none of the contract keys passes the requirements check, unless a prompt it lists under `prompts:` fails it (see [Listing prompts under `prompts:`](08-jump-and-call.md#listing-prompts-under-prompts)). When its Lua also calls no model and no tool, it runs on that Lua alone:

````markdown
---
name: greeter
description: Writes a note to the store and reads it back.
runvil: 0
---

## Greet

```lua
store.write('note.md', 'hello')
return store.read('note.md')
```
````

````text
hello
````

Its frontmatter holds only `name`, `description`, and `runvil: 0`. The one `## Greet` block writes a note to the store (see [What the store is](09-the-store.md#what-the-store-is)) and reads it back, and the run result is `hello`.

### Store, model, and tool in one block

One block can combine store calls, a model round, and a tool call to produce its result. This is the whole `## Greet` block of the greeter prompt from [Calling a tool from a section](#calling-a-tool-from-a-section):

````lua
store.write('note.md', 'hello')
models.use('fast')
local reply = models.infer(store.read('note.md'))
local shout = tools.adhoc({ name = 'shout', description = 'Returns the text in capital letters.', parameters = { text = 'string' } }, function(args)
  return string.upper(args.text)
end)
return tools.call(shout, { text = reply })
````

When the model replies `hi there`, the run ends with:

````text
HI THERE
````

The block writes `hello` to `note.md` in the store, selects the `fast` role with `models.use` (see [Selecting a role with `models.use`](10-models.md#selecting-a-role-with-modelsuse)), sends the note's text to the model with `models.infer`, defines the adhoc tool `shout` with `tools.adhoc`, and passes the reply to it with `tools.call`. No model sees `shout`, since the block calls it from Lua and never offers it. The tool's answer, the model's reply in capital letters, is the run result.

### A helper section and a nested section

One prompt can combine a section that other sections load, commentary in the preamble, several `##` sections, and a nested section. In a prompt named `require_library`, the preamble holds one line of commentary and a `## helpers` section defines a function named `normalize`. The `## Prepare` and `## Finish` sections each load it with `require '/helpers'` (see [Sharing code with `require`](03-blocks-and-prose.md#sharing-code-with-require)) and call `normalize`. A `### Author note` section of prose nests under `## Prepare`, so the prompt has three `##` sections and `## Prepare` holds one nested section.

### Sections that run in sequence

A prompt can run a fixed sequence of sections, each one handing its result to the next until the run ends. A drafting prompt can write a draft with prose and `models.infer` in `## Draft` and keep it in `var.draft`, refine it in `## Refine` with a `models.loop` that uses tools (see [Starting a conversation](11-conversations.md#starting-a-conversation)), and hand the refined reply to `## Deliver` with `call` (see [Calling a section](08-jump-and-call.md#calling-a-section)). `var` and the value `call` passes carry results from one section to the next, and the run ends with `delivered: refined text`.

## The Engine, the Harness, and the Host

Here you learn which of three pieces does each job in a run, and which run inputs a prompt can read.

````markdown
---
name: greeter
description: says hi
runvil: 0
---

## Say hi

```lua
return 'hello'
```
````

````text
hello
````

When a Host starts a run of this prompt, the Harness hands the file's text to the Engine, the Engine parses it, and the Harness runs it. Every prompt follows that path: it is one Markdown (`.md`) file that you write, the Engine parses, and the Harness runs.

### What each piece does

- The Engine parses the prompt and carries out its run.
- The Harness runs the prompt and does the run's outside work. It prepares each run and then drives it: it steps the Engine's run, does each piece of outside work the run asks for, and resumes the run with the answer.
- The Host is the application that starts each run. It supplies the model bindings and the Packs the prompt can use.

### Run policy and canceling

The Host launches runs and sets run policy, the settings that govern a run, such as which models the run uses and whether the run has a user, a person who answers its main chain (see [Asking the operator](05-lua-environment.md#asking-the-operator)). The Host can also cancel a run.

### Packs and the tool catalog

A Pack is a bundle of tools, such as the web tools, that can also bring a Lua prelude. A Plugin is an entry point that adds zero or more Packs. The Host calls its Plugins once, when it sets up, and they add each Pack with its factory, the code that makes an instance of the Pack. Each run makes its own instance of each of its Packs through that Pack's factory. The Harness takes each run's tool catalog, the set of tools that run can use, from a snapshot of the run's Packs: every Pack the Host has, whether or not the prompt declares it. The prompt itself installs no Packs, and it names the ones it needs under `uses:`.

### Seed, start time, and repeatable runs

The Host's record of runs gives each run an id of its own. The Harness draws the run's seed, a random value, from a secure random source, and takes the run's start time from the clock. A run given the same seed, the same start time, the same outside answers, the same messages, and the same file operations asked for by its tools, each reaching the run at the same point, repeats exactly.

### Run inputs a prompt can read

A prompt can observe three run inputs, the values from outside that shape a run. This prompt reads two of them:

````markdown
---
name: run-inputs
description: Reads the start time and an untrusted envelope.
runvil: 0
---

## Only

```lua
return sys.when .. '|' .. untrusted('data')
```
````

The run result is the run's start time in RFC 3339 form, a `|`, and the envelope that `untrusted('data')` returns, which carries a nonce of 32 hex digits drawn from the seed. The three run inputs are:

- The arguments, one JSON object that Lua reads from the global `args` (see [Reading arguments from `args`](06-arguments.md#reading-arguments-from-args)).
- The seed, which a prompt sees through the nonce in each `untrusted()` envelope (see [Handing store text to a model with `untrusted`](09-the-store.md#handing-store-text-to-a-model-with-untrusted)).
- The start time, read as `sys.when` (see [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys)).

### Stopping a model round

Besides canceling a run, the Host can stop the model round in flight, which is called stopping a round. The dropped round raises an error value whose error kind is `canceled` (see [Error values](05-lua-environment.md#error-values)), and `pcall` can catch it so the run goes on (see [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors)):

````lua
local ok, err = pcall(models.infer, 'Take your time.')
if not ok then
  return err.kind
end
````

Here `models.infer` runs the round on the run's current model (see [The current model](10-models.md#the-current-model)). When the Host stops the round while it is in flight, the block catches the error and the run completes with:

````text
canceled
````

An uncaught `canceled` error ends the run with that error, whose code is `canceled`.

## Effects and Harness work

Here you learn which lines of a prompt wait on the outside world and which run as plain Lua.

````markdown
---
name: greeter
description: Writes a note to the store and reads it back.
runvil: 0
---

## Greet

```lua
store.write('note.md', 'hello')
return store.read('note.md')
```
````

````text
hello
````

Each store call in this block is an effect. Every model round, every call to a Pack's tool, and every store read or write that a prompt makes is an effect, and the Harness performs every effect outside the run.

### How an effect is answered

A prompt never does its own outside work. The block that asks for an effect waits while the Harness performs it, then resumes with the Harness's answer. In the prompt above, the block waits on `store.write`, resumes, waits again on `store.read`, and resumes with `hello`, which it returns.

The Engine parses the prompt, steps the run, and emits an effect whenever the run needs something from outside, such as a model reply or a tool result. The Harness performs each effect, hands the answer back to the Engine, and records the run through the Host's recorder, which keeps the Host's record of each run.

### Harness work is the only way out

A prompt reaches the outside world only through Harness work, meaning requests that the Harness performs for the run and answers. The set of effect kinds is closed, so a prompt has no other path outside.

The language itself performs no I/O and reads no clock. Inside a block, `io` and `os` are `nil`:

````markdown
---
name: no-io
description: Shows that io and os are absent.
runvil: 0
---

## Only

```lua
return tostring(io) .. ',' .. tostring(os)
```
````

````text
nil,nil
````

A block's Lua has no `io` or `os` library, so it reaches the outside world only through Harness work, and it reads the time only as the start time in `sys.when`.

### The five kinds of Harness work

There are exactly five kinds of Harness work:

- A model round.
- A render of the tools a section entry offers, which comes before the entry's first loop round when its offers name a catalog tool.
- A call to a Pack's tool.
- A file operation, which a `store` call or a Pack's tool asks for.
- The timer behind a timed wait on tasks (see [Time limits on waits](15-tasks.md#time-limits-on-waits)).

A model round is one request to a model and its reply. The Harness answers it with the model's reply or with the reason the round failed.

A call to a Pack's tool asks the Harness to run one tool of a Pack with the call's JSON arguments, its origin, which names the section, its entry `sys.id`, and whether the section's script or a model round asked for the call, and, when a model round asked for the call, that round's model description (see [Script calls and model tool calls](12-tools.md#script-calls-and-model-tool-calls)). The Harness answers it with the tool's output or with the reason the call failed.

A render asks the Harness how each Pack the entry offered tools from shows those tools to the model, for that entry and the model of its first loop round, the first round a `models.loop` sends (see [Starting a conversation](11-conversations.md#starting-a-conversation)). It happens before that round's request goes out, once per freeze attempt, and the round then freezes the entry's Static Set and Dynamic Set from its answer (see [Tool scope](12-tools.md#tool-scope)); a freeze that fails attaches nothing, so the entry's next round freezes again, rendering first only when its offers name a catalog tool. The Harness asks each of those Packs, and a Pack's render may rename its tools, rewrite their descriptions, drop some, or add tools only the model sees, and it keeps the parameter schema of each catalog tool it returns, while a Pack that does not render passes its tools through as offered (see [What a Pack's render can change](12-tools.md#what-a-packs-render-can-change)). The run's record shows each render ahead of the round that asked for it: the request names the entry's `sys.id`, the role the round runs under, and the ids of the tools offered from each Pack, and the answer holds the tools each Pack shows the model. An entry that offers only adhoc tools, or that runs no loop round, has no render.

Waiting for the operator is not Harness work. The operator is the person who answers a run while it runs, and the run's main chain reads the operator's messages with `tasks.receive()` (see [Asking the operator](05-lua-environment.md#asking-the-operator)). The Host hands the run each message the operator sends, a message that arrives first waits in the main chain's inbox, and the wait issues no effect.

Every store call a block makes, even a read, is a file operation that the Harness performs. That covers all eight `store.*` calls a prompt can make (see [Writing and reading files](09-the-store.md#writing-and-reading-files)), and the block that made the call waits for its answer. A file operation that a Pack's tool asks for while its call runs is the other case. The Harness performs it in the run's files, the filesystem the Host gives a run for its tool calls, which is separate from the store (see [Tools and the store](09-the-store.md#tools-and-the-store)). You find it in the run's record, which holds the operation and its answer, and those two are its whole report.

### Every effect gets one answer

The Harness answers every effect exactly once: with its result, with its failure, such as the reason a model round, a tool call, or a store operation failed, or as dropped when it gives the work up. A round the Host stops is answered as dropped, which the waiting call raises as the `canceled` error, as [Stopping a model round](#stopping-a-model-round) shows.

### Work that needs no Harness

Everything else a block does, such as computing and returning a value, is plain Lua that needs no Harness work. The greeter prompt from [A section holding Lua](#a-section-holding-lua), whose `## Say hi` block is `return 'hello'`, ends with `hello` without issuing any effect.

A call to an adhoc tool needs no Harness work either. An adhoc tool is a Lua function that a section defines with `tools.adhoc` (see [Adhoc tools with `tools.adhoc`](12-tools.md#adhoc-tools-with-toolsadhoc)). The Engine runs its handler inside the calling block, so in a prompt whose adhoc tool `grab` answers `got ` followed by its `value` argument, the call `tools.call('adhoc/grab', { value = 'hi' })` returns `got hi` and the run issues zero effects.

## Shipped example prompts

Here you find the example prompts that ship with Runvil, so you can open a working file for each idea this chapter introduces.

The smallest of them, `echo.md`, does all its work in one Lua block under `## Main`:

````lua
return args.text
````

Run with the arguments `{"text":"hello"}`, it ends with:

````text
hello
````

Every prompt shipped in the repository's `prompts` directory, including the prompts in its subdirectories, parses as written, so you can open any of them as a working example. The directory ships these small examples:

- `echo.md` has no `args:` key, so it takes one optional string argument named `text` (see [The default `args:` declaration](06-arguments.md#the-default-args-declaration)). It returns that argument unchanged with `return args.text` and makes no model round; [Reading arguments from `args`](06-arguments.md#reading-arguments-from-args) teaches `args`.
- `hello.md` has the model say hello through the prose `Say "Hello, world!"` and `return models.infer(prose)`; [Running a round with `models.infer`](10-models.md#running-a-round-with-modelsinfer) teaches `models.infer`.
- `greet.md` builds a greeting from its `name` argument with `var.greeting = "Hello, " .. args.name .. "!"` and has the model repeat it through `{{ var.greeting }}` in its prose; [Placeholders in prose](07-substitution.md#placeholders-in-prose) teaches placeholders.
- `analyst-example.md` sets `min_context: 40000` for the `strong` role under `models:` and calls `models.use("strong")` before `return models.infer(prose)`; [Model roles instead of models](10-models.md#model-roles-instead-of-models) teaches model roles.

Each of these four opens with a preamble of commentary, a paragraph before its first heading that describes the prompt.

For a prompt that chooses how much reasoning to ask for, start with one of these examples:

- `review-effort.md` asks for the [highest active effort](10-models.md#choosing-effort-for-one-review) on one review and keeps the chain's model unchanged.
- `budgeted-draft.md` requests a [native thinking budget](10-models.md#choosing-a-thinking-budget) for a draft, then resets reasoning for the edit.
- `review-portable.md` [moves a review to another deployment](10-models.md#moving-a-review-to-another-deployment), accepting `high` if `xhigh` is unavailable.

Runvil also ships `research-person.md`, which researches a person. Its `## Research` section calls `tools.offer({"web/search", "web/fetch"})` (see [Offering tools and Packs with `tools.offer`](12-tools.md#offering-tools-and-packs-with-toolsoffer)), and the prompt runs end to end to a factual summary. [What the web Pack gives a prompt](13-web-fetch-and-search.md#what-the-web-pack-gives-a-prompt) teaches `web/search` and `web/fetch`.

The research prompt takes the person to research as its one argument, a required string named `text`. Its prose puts `{{ args.text }}` after the line `Your input is a request about a person:`, so a run given the arguments `{"text":"Ada Lovelace"}` places that name into the prose right after that line.
