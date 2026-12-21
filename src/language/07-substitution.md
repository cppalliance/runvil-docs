# Substitution

A `{{ }}` placeholder in prose inserts a run value into the text that a Lua block reads through [`prose`](03-blocks-and-prose.md#pending-prose-and-the-prose-global), so the words you write for a model can hold the run's arguments, values your Lua computed, and facts about the run. This chapter covers every placeholder form, how each kind of value renders, the moment substitution happens, how to write literal braces, and the errors a placeholder can raise. With these rules you can write prose that renders the same way every time and fails loudly when a value is missing.

## Placeholders in prose

After this section you can put a run value into a section's prose with a placeholder and read the rendered text from Lua.

````markdown
---
name: greet
description: Greets the text argument
runvil: 0
---

## Main

hi {{ args.text }}!

```lua
return prose
```
````

Run with the arguments `{"text":"Acme Corp"}`, the run result is:

````text
hi Acme Corp!
````

A placeholder is `{{ path }}` written inside a section's prose. It runs from `{{` to the next `}}`, and the path between them is trimmed of surrounding spaces. When a Lua block reads `prose`, the Engine replaces each placeholder with a live value from the run, so the text the block gets already holds those values. A placeholder sits inline and is replaced in place, so the words around it, here `hi ` and `!`, stay exactly as written.

`{{ args.text }}` inserts the field `text` of the arguments the run was given. The arguments of a run are one JSON object, and a prompt whose frontmatter leaves the `args:` key out, like this one, takes one optional string named `text` (see [The default `args:` declaration](06-arguments.md#the-default-args-declaration)). Besides inline use like the one above, a prompt can put `{{ args.text }}` on its own line after an instruction that asks the model to analyze the following text:

````markdown
Analyze the following input:

{{ args.text }}
````

### The substitution sources

The first segment of a path names where the value comes from. That segment is the substitution source, and there are four built-in sources plus Lua globals:

| Placeholder | Inserts |
|---|---|
| `{{ args }}`, `{{ args.field }}` | The arguments, whole or one field |
| `{{ item }}`, `{{ item.field }}` | The item seeded into a fanout arm or a task, whole or one field |
| `{{ var.key }}` | A value in `var` |
| `{{ sys.key }}` | A field of `sys` |
| `{{ name }}`, `{{ name.field }}` | A section-local Lua global, whole or one field |

Any first segment other than `args`, `item`, `var`, or `sys` is read as the name of a Lua global. Each source has its own H2 later in this chapter: [Inserting `var` and `sys` values](#inserting-var-and-sys-values), [Inserting arguments with `args`](#inserting-arguments-with-args), [Inserting the fanout or task `item`](#inserting-the-fanout-or-task-item), and [Inserting Lua globals by bare name](#inserting-lua-globals-by-bare-name).

### Only prose is substituted

````markdown
---
name: literal
description: Shows that Lua source keeps its braces
runvil: 0
---

## Main

```lua
return '{{ args.text }} stays literal; the text is ' .. args.text
```
````

Run with the arguments `{"text":"docs"}`, the run result is:

````text
{{ args.text }} stays literal; the text is docs
````

Only a section's prose is substituted. Lua source never is, so `{{ }}` written inside Lua code, such as in a string literal, stays exactly as written. The block reads the arguments through the [`args` global](06-arguments.md#reading-arguments-from-args) instead.

### Setting a value, then reading the rendered prose

````markdown
---
name: subject
description: Writes about the text argument
runvil: 0
---

## Main

```lua
var.subject = args.text
```

Write about {{ var.subject }}.

```lua
return prose
```
````

Run with the arguments `{"text":"rivers"}`, the run result is:

````text
Write about rivers.
````

This is the usual shape. A [prologue](03-blocks-and-prose.md#prologue-prose-and-epilog) sets a value in [`var`](05-lua-environment.md#keeping-state-in-var), the prose names it with a placeholder, and the epilog reads `prose`, which already holds the rendered text. The values are the ones in effect at the read, so a block that sets `var.word = 'mutated'` and then reads the prose `The word is {{ var.word }}.` gets `The word is mutated.`

The rendered text can go straight to a model. This section, which needs a model as [Running a round with `models.infer`](10-models.md#running-a-round-with-modelsinfer) explains, sends the prose with the greeting already in it:

````markdown
## Main

```lua
var.greeting = "Hello, " .. args.text .. "!"
```

Repeat exactly, with no extra words: {{ var.greeting }}

```lua
return models.infer(prose)
```
````

The lead-in words `Repeat exactly, with no extra words:` stay in place, and the placeholder after them is replaced.

### Every substitution failure is a hard error

````markdown
---
name: ghost
description: Reads prose that names an unset global
runvil: 0
---

## Main

{{ ghost }} here.

```lua
return prose
```
````

The run fails, and its error message contains `unknown namespace or global 'ghost'`. A placeholder never silently renders blank. Every substitution failure is a hard error, raised as an ordinary Lua error at the moment a block reads `prose`. The prose `Missing: {{ var.missing }}.` read the same way fails the run with an error containing `missing {{ var.missing }}`. Each failure has a substitution kind, listed in [Substitution error kinds](#substitution-error-kinds), and you can catch one as [Catching and reading substitution errors](#catching-and-reading-substitution-errors) shows.

## Writing a path

After this section you can write paths that reach nested values and know exactly which text is read as the path.

````markdown
---
name: cell
description: Reads a nested value with a dotted path
runvil: 0
---

## Main

```lua
var.row = { a = 1 }
```

cell {{ var.row.a }}, again {{var.row.a}}

```lua
return prose
```
````

The run result is:

````text
cell 1, again 1
````

A path is one or more segments joined by dots, as in `var.row.a`. A dotted path walks into nested tables one key per segment: `var` names the source, `row` the table stored there, and `a` the field inside it. The text between `{{` and `}}` is trimmed before it is used as a path, so the spaces just inside the braces are optional, and `{{args}}`, `{{ args }}`, and `{{   args   }}` all mean the same thing.

### Where a placeholder ends

A placeholder ends at the first `}}` after its opening `{{`, so a path never contains `}}`, and the prose picks up again right after that `}}`. A backslash inside a placeholder is plain path text, not an escape, so the placeholder still closes at the first `}}`, even one written right after a backslash. Escapes work only in prose outside placeholders, as [Escapes and literal braces](#escapes-and-literal-braces) shows. Because the closing `}}` can sit anywhere later in the prose, and the trim also removes newlines just inside the braces, a placeholder can span lines:

````markdown
Input: {{
args
}}
````

This means the same as `Input: {{ args }}`.

### The segment rules

Every segment must be nonempty, and whitespace at the start or end of a segment is an error. Spaces between other characters are fine, and the segment text is used as the key unchanged, so a key that contains a space is reached by writing it as is:

````markdown
---
name: spaced
description: Reads a key that contains a space
runvil: 0
---

## Main

```lua
var['first name'] = 'Ada'
```

Hello {{ var.first name }}.

```lua
return prose
```
````

The run result is:

````text
Hello Ada.
````

This works the same under `var`, `sys`, `args`, and `item`. A path with an empty or space-padded segment fails with substitution kind `EmptySegment`, which covers a trailing dot, two dots in a row, and a space next to a dot, as in `{{ var. }}`, `{{ var..x }}`, `{{ var. .x }}`, `{{ var.x. }}`, and `{{ var. .x .y }}`.

Every segment matches exactly, case included. Only the lowercase roots `args`, `item`, `var`, and `sys` are built in, so any other spelling of the first segment is read as a global name, and each key after it must match the table's spelling exactly. A key that itself contains a dot cannot be reached by a path, because every dot starts a new segment before any lookup, so copy such a value to a plain key in Lua first and reference that key.

### Whole values and keys

`{{ args }}`, `{{ item }}`, and a bare global name can each render a whole value or take a key path, and a bare global with no key renders its whole value as JSON. `var` and `sys` always need a key, so `{{ var }}` and `{{ sys }}` each fail with substitution kind `BadPath`.

### Computing values in Lua

A placeholder is a plain lookup with no arithmetic or expressions, so compute a derived value in Lua, keep it in `var` or a global, and reference the result:

````markdown
---
name: full_name
description: Joins two names in Lua before the prose reads them
runvil: 0
---

## Main

```lua
var.first = 'Ada'
var.last = 'Lovelace'
var.full = var.first .. ' ' .. var.last
```

Name: {{ var.full }}

```lua
return prose
```
````

The run result is:

````text
Name: Ada Lovelace
````

Operator text inside the braces is read as part of the path, so `{{ var.n + 1 }}` looks up a key named `n + 1` and fails with substitution kind `MissingKey` instead of computing.

Dotted segments match table keys only and never index into an array, so pick the element in Lua first. With this section in place of the `Main` section of the `full_name` prompt, the run result is `First tag: red`:

````markdown
## Main

```lua
var.tags = { 'red', 'green' }
var.first_tag = var.tags[1]
```

First tag: {{ var.first_tag }}

```lua
return prose
```
````

A path that aims a segment at an array element fails with substitution kind `MissingKey`.

## Inserting `var` and `sys` values

After this section you can insert values your Lua stored in `var` and facts the run keeps in `sys`.

````markdown
---
name: paper
description: Renders values the prologue stored in var
runvil: 0
---

## Main

```lua
var.kind = 'library'
var.count = 3
```

a {{ var.kind }} paper, {{ var.count }} copies

```lua
return prose
```
````

The run result is:

````text
a library paper, 3 copies
````

A `var` placeholder, `{{ var.key }}`, inserts the current value the section's Lua wrote to that field of `var`. A string field renders as its raw text with no quotes around it, and a number field in its plain form, so `var.kind = 'library'` renders as `library` and `var.count = 3` renders as `3`.

The placeholder resolves against values set by Lua blocks that already ran. A value the prologue stores, such as `var.question`, is read in the same section's prose with `{{ var.question }}`, because the prose renders after the prologue runs. Prose between two Lua fences renders after the earlier fence runs, so when the first fence runs `var.n = 2`, the prose `Second fence {{ var.n }}.` before the next fence renders `Second fence 2.` The placeholder sees the current contents of `var`, nested tables included, as plain JSON, so the prologue or any earlier block can set the value the prose uses.

### Values from earlier on the walk

A `var` placeholder can insert a value that an earlier section on the [walk](04-how-a-prompt-runs.md#the-section-walk) wrote, because each section entry starts with the walk's current `var` and the render reads that table. Here the earlier section is the [preamble](02-file-structure.md#the-preamble), the text between the frontmatter and the first heading, which runs as the first top-level section when it holds Lua:

````markdown
---
name: plan
description: Renders a value the preamble stored
runvil: 0
---

```lua
var.topic = args.text
```

## Draft

Plan for {{ var.topic }}.

```lua
return prose
```
````

Run with the arguments `{"text":"rivers"}`, the run result is:

````text
Plan for rivers.
````

### Nested tables in `var`

A dotted path inside a `var` placeholder reaches a nested field of a table stored in `var`, and a placeholder that names a whole table or array renders it as compact JSON, the JSON text with no spaces. With this section in place of the `Main` section of the `paper` prompt, the run result is `cell 1, row {"a":1}, arr [1,2,3]`:

````markdown
## Main

```lua
var.row = { a = 1 }
var.arr = { 1, 2, 3 }
```

cell {{ var.row.a }}, row {{ var.row }}, arr {{ var.arr }}

```lua
return prose
```
````

[How values render](#how-values-render) gives the full rules for compact JSON.

### Missing keys

A placeholder that names a `var` key that does not exist, such as `{{ var.nope }}`, fails instead of rendering empty text, with substitution kind `MissingKey`.

### Fields of `sys`

A `sys` placeholder, `{{ sys.key }}`, inserts a field of [`sys`](05-lua-environment.md#run-facts-in-sys), the facts the run provides, such as `{{ sys.id }}` or `{{ sys.when }}`:

````markdown
id {{ sys.id }} at {{ sys.when }}
````

The run decides which `sys` fields exist. A placeholder that names a field that does not exist, such as `{{ sys.bogus }}`, fails like any missing key, with substitution kind `MissingKey` and a message that repeats the placeholder after `missing`, here `missing {{ sys.bogus }}`.

Once the section entry has made its first tool call (see [Calling tools from Lua and counting calls](12-tools.md#calling-tools-from-lua-and-counting-calls)), `{{ sys.model }}` inserts the name part of the model id of the entry's model, without the server namespace, such as `fast` for a model whose id is `gateway/fast` (see [The bound model in `sys.model`](05-lua-environment.md#the-bound-model-in-sysmodel)). The run adds the `model` field to `sys` at that call, when the entry has a model, so before the call a Lua block that reads `sys.model` fails with `unknown sys field 'model'`, and the placeholder fails like any missing `sys` field.

### The moment `var` and `sys` are read

When a block reads `prose`, each `var` placeholder renders from the section entry's own `var` table as it stands at the first read that succeeds, so later reads return the same text even after a change such as `var.word = 'changed'`. `sys` is read as it stands at that same moment, and the read sees the live `sys`, so a `sys` field the run adds after the Lua block starts but before that first read, such as `sys.model` after a tool call, is visible in the rendered text. [When substitution happens](#when-substitution-happens) covers this timing in full.

### `var` in preamble prose

Prose in the [preamble](02-file-structure.md#the-preamble) can use `{{ var.key }}` too. When a Lua block of the preamble reads `prose`, the placeholder renders from the `var` values the preamble's blocks have written so far.

## Inserting arguments with `args`

After this section you can insert the whole arguments or one field of them, at any depth.

````markdown
---
name: raw
description: Inserts a string argument exactly as written
runvil: 0
args:
  type: object
  properties:
    query: { type: string }
  required: [query]
---

## Main

Query: {{ args.query }}

```lua
return prose
```
````

Run with the arguments `{"query":" spaced { brace "}`, whose string has one leading space and one trailing space, the run result keeps both of them:

````text
Query:  spaced { brace 
````

An `args` placeholder reads the arguments by a key path, the dotted keys that follow the root, so `{{ args.query }}` inserts the field `query` of the object that the [`args` global](06-arguments.md#reading-arguments-from-args) holds. A string renders as written: unquoted, and with every character kept, leading spaces and stray braces included. The Engine checks the run's arguments against the prompt's [`args:` declaration](06-arguments.md#declaring-arguments-in-frontmatter) at the run's first step, and arguments that do not match end the run there, before any prose renders (see [Argument errors](06-arguments.md#argument-errors)). A placeholder reads the arguments the same way under any declaration, as here, or in a prompt that leaves the `args:` key out, and `return prose` gives back the rendered text, as `hi {{ args.text }}!` showed at the start of this chapter.

A common pattern puts `{{ args.text }}` on its own line after an instruction such as `Your input is a request about a person:`, and because `prose` already has the placeholder replaced, `models.infer(prose)` over the prose `Summarize in one word: {{ args.text }}` in a run with the arguments `{"text":"quantum"}` sends `Summarize in one word: quantum` to the model.

### The whole arguments

````markdown
---
name: query
description: Inserts the arguments whole and by field
runvil: 0
args:
  type: object
  properties:
    query: { type: string }
    n: { type: integer }
  required: [query]
---

## Main

Whole: {{ args }}; Field: {{ args.query }}

```lua
return prose
```
````

Run with the arguments `{"query":"papers","n":2}`, the run result is:

````text
Whole: {"n":2,"query":"papers"}; Field: papers
````

`args` is the root a placeholder reads arguments from, and one line of prose can use both of its forms, as this one does. `{{ args }}` with no key path inserts the whole arguments, the object held in [`args`](06-arguments.md#reading-arguments-from-args). It renders as compact JSON with object keys in sorted order, not the order the arguments list them, so the rendered value has no spaces, `n` comes before `query`, and the integer `2` renders as plain digits. `got {{ args }}` with the same arguments renders `got {"n":2,"query":"papers"}`. A field the arguments leave out is not in the object, so with the arguments `{"query":"papers"}` the same prose renders `got {"query":"papers"}`.

### Fields at any depth

`{{ args.key }}` reads one field of the arguments, and a longer dotted path walks nested objects one key at a time, at any depth:

````markdown
---
name: nested
description: Reads a field inside a nested object
runvil: 0
args:
  type: object
  properties:
    query: { type: string }
    row:
      type: object
      properties:
        a: { type: integer }
      required: [a]
  required: [query, row]
---

## Main

q={{ args.query }} cell={{ args.row.a }}

```lua
return prose
```
````

Run with the arguments `{"query":"papers","row":{"a":1}}`, the run result is:

````text
q=papers cell=1
````

A field renders by its type: a string as written, a number as text, and a list or an object as compact JSON. So `{{ args.row.a }}` renders the integer as `1`, `{{ args.row }}` with the same arguments renders `{"a":1}`, and `got {{ args }}` renders `got {"query":"papers","row":{"a":1}}`.

### Under the default `args:` declaration

When a prompt leaves the `args:` key out, it takes one optional string named `text` (see [The default `args:` declaration](06-arguments.md#the-default-args-declaration)), so `{{ args.text }}` renders that string and `{{ args }}` renders the whole object:

````markdown
---
name: freeform
description: Shows args in a prompt with no args key
runvil: 0
---

## Main

{{ args.text }} / {{ args }}

```lua
return prose
```
````

Run with the arguments `{"text":"hello there"}`, the run result is:

````text
hello there / {"text":"hello there"}
````

Here `args.text` equals `'hello there'` in Lua too. With the arguments `{}`, `args.text` is nil, so `{{ args }}` renders `{}` and `{{ args.text }}` fails as [Dotted paths that fail](#dotted-paths-that-fail) describes.

### Dotted paths that fail

A dotted `args` path that names a field the arguments do not hold, or that continues past a string, a number, or a boolean, fails with substitution kind `MissingKey` and a message of the form `missing {{ {path} }}`, and it never renders an empty string. So `{{ args.note }}` fails with `missing {{ args.note }}` when the arguments leave the optional field `note` out, and `{{ args.query.x }}` with a string `query` fails with `missing {{ args.query.x }}`. A path that aims a segment at a list element fails the same way: with the list `["a.md","b.md"]` in `files`, `{{ args.files }}` renders the whole list as `["a.md","b.md"]`, and `{{ args.files.1 }}` fails with `missing {{ args.files.1 }}`.

A path that lands on a null fails with substitution kind `NullValue` and a message of the same form. Only an object that says `additionalProperties: true`, which lets it take fields it does not declare, can hold a null, and only in such a field. In a declared field a null counts as the field left out, or ends the run when the field is required (see [Missing fields and null values](06-arguments.md#missing-fields-and-null-values)). So with `extra` declared as such an object, the arguments `{"extra":{"k":null}}` make `{{ args.extra.k }}` fail with `missing {{ args.extra.k }}` and substitution kind `NullValue`, while the arguments `{"note":null}` make `{{ args.note }}` fail with substitution kind `MissingKey`, the same as arguments with no `note` at all.

A field that has a `default` is always present, because it gets the default when the arguments leave it out (see [Required arguments, defaults, and descriptions](06-arguments.md#required-arguments-defaults-and-descriptions)), so with `default: quick` on a string field `depth`, `{{ args.depth }}` renders `quick` under the arguments `{}`.

### Keeping a value of your own in `var`

````markdown
---
name: fallback
description: Keeps its own query in var when the arguments hold none
runvil: 0
args:
  type: object
  properties:
    query: { type: string }
---

```lua
if args.query then var.query = args.query else var.query = 'everything' end
```

## First

Query: {{ var.query }}

```lua
return prose
```
````

Run with the arguments `{}`, the run result is:

````text
Query: everything
````

Run with the arguments `{"query":"papers"}`, the run result is `Query: papers`.

An `args` placeholder reads the same value the section's Lua reads from `args`. That value stays fixed, because `args` is read-only in every section (see [`args` is read-only](06-arguments.md#args-is-read-only)), so `{{ args.query }}` renders the `query` the arguments hold, and fails when they leave it out. A prompt that builds its own value keeps it in `var` and writes `{{ var.query }}`, as this one does: its preamble copies `args.query` into `var.query` when the arguments hold a query and otherwise stores a query of its own, and the prose of `First` renders whichever value `var` holds.

### Arguments in called chains and tasks

`{{ args }}` and every key path under it read the arguments of the chain the section runs in. On the main walk those are the run's own arguments. A chain started by `call(target, args)` (see [Calling a section](08-jump-and-call.md#calling-a-section)) reads the second argument of that call as its arguments in every section of the chain (see [Call args and `var`](08-jump-and-call.md#call-args-and-var)). A table of named fields becomes the chain's arguments, so `call('../Sub', { topic = 'rivers' })` makes `{{ args.topic }}` render `rivers` in `Sub`, and a string arrives as the field `text` (see [`args` in a called chain](08-jump-and-call.md#args-in-a-called-chain)):

````markdown
---
name: chains
description: Shows the arguments a called chain reads
runvil: 0
---

## Main

```lua
return call('../Sub', 'chain-args')
```

## Sub

Args: {{ args.text }}

```lua
return prose
```
````

Run with the arguments `{"text":"run-args"}`, the run result is:

````text
Args: chain-args
````

A chain started by `call` with no second argument, such as `call('../Inner')`, reads the arguments of the chain that started it, and so does a fanout arm. With these two sections in place of `Sub` in the `chains` prompt, `Inner` still renders `Args: chain-args`, not the run's `run-args`:

````markdown
## Sub

```lua
return call('../Inner')
```

## Inner

Args: {{ args.text }}

```lua
return prose
```
````

Every section of a task started by [`tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) with an `args` option reads that value through `{{ args }}` and its key paths, as a chain that `call` gave a second argument does, so `tasks.spawn('../Child', ...)` with `args = 'child args'` among its options makes `{{ args.text }}` render `child args` in `Child`.

A prompt that another prompt runs with `execute` reads its own arguments through `{{ args }}` and its key paths: the arguments that the `execute` passes, checked against that prompt's own `args:` declaration and with its declared defaults filled in, and never the arguments of the prompt that executes it (see [Arguments for an executed prompt](08-jump-and-call.md#arguments-for-an-executed-prompt)). So when `brief.md` declares a `limit` that defaults to `3`, `execute('brief.md', { query = 'rust' })` makes `{{ args.query }}` render `rust` and `{{ args.limit }}` render `3` in its prose.

### Placeholders ignore a local named `args`

`{{ args }}` and every key path under it read the chain's arguments, never a Lua variable, so a `local` named `args` leaves the placeholder unchanged:

````markdown
---
name: original
description: Shows that a local named args leaves the placeholder alone
runvil: 0
---

## Main

Input: {{ args.text }}

```lua
local args = { text = 'changed' }
return prose
```
````

Run with the arguments `{"text":"original"}`, the run result is:

````text
Input: original
````

The local hides the `args` global from the Lua after it, and the placeholder still reads the chain's arguments. The global itself keeps its value in every block, because an assignment such as `args = { text = 'changed' }` raises ``args is read-only: assign to `var` or a section global instead`` (see [`args` is read-only](06-arguments.md#args-is-read-only)). Only placeholder names other than the built-in sources fall through to Lua globals, as [Inserting Lua globals by bare name](#inserting-lua-globals-by-bare-name) describes.

## Inserting the fanout or task `item`

After this section you can insert the member that a fanout arm or a task was started with.

````markdown
---
name: topics
description: Renders each member into the worker section's prose
runvil: 0
---

## Parent

```lua
tasks.fanout('Worker', {'alpha', 'beta'})
return 'done'
```

### Worker

Plain words for {{ item }}.

```lua
return prose
```
````

The arm for `alpha` reads `Plain words for alpha.` from `prose`, the arm for `beta` reads `Plain words for beta.`, and the run result is:

````text
done
````

In a [fanout arm](14-fanout.md#what-an-arm-sees), an `item` placeholder, `{{ item }}`, inserts the arm's current item into the prose, and a string item appears as plain text, so with the item `the angle`, the prose `topic: {{ item }}` renders `topic: the angle`. A [worker section](14-fanout.md#choosing-the-worker-section) can place the arm's member into the text its `lua` fence reads as `prose` and send it to the model with `return models.infer(prose)`, so arms over `alpha` and `beta` with the prose `Reply about {{ item }}.` send `Reply about alpha.` and `Reply about beta.`, and another worker section can write `Ask the model about {{ item }}.` above its Lua block.

### How an item renders

`{{ item }}` renders the seeded item of a fanout arm or of a task by its type. Every type has a rendering, so a non-string item renders instead of failing:

| Item | Renders as |
|---|---|
| String `plain` | `plain` |
| Number `7` or `2.5` | `7` or `2.5` |
| Boolean | `true` or `false` |
| Array `[7, "x"]` | `[7,"x"]` |
| Keyed table `{ "k": 1 }` | `{"k":1}` |
| JSON null | `null` |

Strings appear verbatim without quotes, so `abc` renders as `abc`. Numbers render in their natural form, integers and decimals alike, so `3` renders as `3` and `1.5` as `1.5`, and `true` renders as `true`. Arrays and keyed tables render whole as compact JSON with no spaces, so `["a", 1]` renders as `["a",1]`. A table member renders the same way:

````markdown
---
name: pairs
description: Renders a table member as compact JSON
runvil: 0
---

## Parent

```lua
tasks.fanout('Worker', {{7, 'x'}})
return 'done'
```

### Worker

Item: {{ item }}.

```lua
return prose
```
````

The collection holds one member, the table `{7, 'x'}`, so the run's single arm reads `Item: [7,"x"].` from `prose`, and the run result is `done`. The `{{` in the Lua block is Lua source, so it is a table constructor and never a placeholder.

In a keyed collection (see [Collections and member order](14-fanout.md#collections-and-member-order)), each member reaches its arm as a table with `key` and `value` fields, and `{{ item }}` renders the whole pair, so the member `{key='alpha', value=1}` renders as `{"key":"alpha","value":1}`. An item holding JSON null renders as the text `null`, while every other root fails on a null value with a message of the form `missing {{ {path} }}`. An `item` that is nil in an unseeded section still fails, as [Reading an item outside an arm or task](#reading-an-item-outside-an-arm-or-task) shows.

### Where an item is seeded

`{{ item }}` and `{{ item.key }}` work wherever an item is seeded: every section that a fanout arm or a task started with an `item` option enters on its own task chain, across initial entry, fall-through, and `jump` alike. A chain started with `call` or `execute` has no item (`item` is nil), even when started from inside an arm or a task, and when that call returns, the task chain still keeps its own `item`. Each fanout arm is spawned the same way as a task, with the arm's member as its `item`. To seed a task, pass `item` in the options of [`tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn):

````lua
tasks.spawn('../Child', { item = 'alpha' })
````

In every section of that task chain, `{{ item }}` renders `alpha`. The `item` option is converted to JSON and seeded onto the task chain, where it also becomes the chain's read-only `item` global, and it renders by the same rule as in a fanout arm, because every seeded item uses one rendering rule.

Prose in a library that an arm loads with [`require`](03-blocks-and-prose.md#sharing-code-with-require) can use `{{ item }}` and `{{ item.key }}` too, and it renders that arm's item, because a section's own prose and the prose of the libraries it loads share one `item`. So when the arm for `'alpha'` runs `require '/house_style'`, whose prose reads `Plain words for {{ item }}.`, the library yields `Plain words for alpha.` A `{{ item }}` placeholder in a subsection's prose, such as `Do work on {{ item }}.` in a `Worker` body, loads without any parse error.

### Fields of a table item

When `item` is a table of named fields, `{{ item.key }}` inserts one field, and a longer dotted path walks into nested objects one key per segment, by the same rules [`{{ args.key }}`](#fields-at-any-depth) follows:

````markdown
---
name: item_fields
description: Reads fields of a table member at any depth
runvil: 0
---

## Parent

```lua
local r = tasks.fanout('Worker', { { title = 'First', meta = { tag = 'v1' } } })
return r[1].text
```

### Worker

Title: {{ item.title }} ({{ item.meta.tag }}) from {{ item }}.

```lua
return prose
```
````

The run result is:

````text
Title: First (v1) from {"meta":{"tag":"v1"},"title":"First"}.
````

In a keyed collection (see [Collections and member order](14-fanout.md#collections-and-member-order)), where each member arrives as a pair table `{ key, value }`, `{{ item.key }}` and `{{ item.value }}` insert the pair's key and value directly. A dotted `item` path whose key is absent, that continues past a string, number, or boolean (including when `item` itself is a string, number, boolean, or list), or that aims at a list element fails with substitution kind `MissingKey` and `missing {{ {path} }}`. A dotted path under `item` that lands on JSON null fails with substitution kind `NullValue` and `missing {{ {path} }}`, while bare `{{ item }}` over a JSON null item renders `null`. Like `args`, `{{ item }}` and `{{ item.key }}` read the chain's seeded item rather than a Lua local, and the `item` global itself is read-only.

### Reading an item outside an arm or task

````markdown
---
name: no_item
description: Reads an item where none is seeded
runvil: 0
---

## Main

Ask about {{ item }}.

```lua
return prose
```
````

The run fails with an error containing `{{ item }} is nil`. Reading `{{ item }}` or `{{ item.key }}` where no item is seeded, such as in a walked section like this one or in a chain started with `call` or `execute`, fails with substitution kind `NilItem` and the message `{{ {path} }} is nil (no item is seeded into this section)`. The read of `prose` raises it as an ordinary Lua error, so left uncaught in a walked section it ends the run with [error code](16-limits-and-errors.md#run-error-codes) `substitution`.

## Inserting Lua globals by bare name

After this section you can insert a Lua global by writing its name in a placeholder.

````markdown
---
name: globals
description: Renders Lua globals set in an earlier block
runvil: 0
---

## Main

```lua
answer = 42
data = { score = 9 }
```

The answer is {{ answer }}; score {{ data.score }}; raw {{ data }}.

```lua
return prose
```
````

The run result is:

````text
The answer is 42; score 9; raw {"score":9}.
````

Any placeholder whose first segment is not one of the built-in sources `args`, `item`, `var`, or `sys` reads the section-local Lua global of that name. That is a bare global, a global set without `local`, such as `answer = 42`. `{{ name }}` with no further segments renders the global's whole value, with a table rendered as compact JSON with no spaces, so `{{ data }}` renders `{"score":9}` and the global `row = { a = 1 }` makes `{{ row }}` render `{"a":1}`. This is where bare globals differ from `var` and `sys`, where `{{ var }}` or `{{ sys }}` with no key stays an error.

`{{ name.key }}` indexes into a bare global with the same dotted-path rules `var` and `sys` use, one key per segment, so `{{ data.score }}` inserts one field of the table held in `data`. A longer dotted path walks into nested tables held in the global, so with `row = { a = { b = 2 } }` the prose `cell {{ row.a.b }}` renders `cell 2`. A path whose key is absent fails with substitution kind `MissingKey`.

### Which values a bare global can hold

A bare global that holds data, meaning a string, number, boolean, or table, is converted to its JSON form when a placeholder names it, and a global holding a function, userdata, or coroutine thread is refused. The one userdata that converts is [`json.null`](05-lua-environment.md#encoding-and-decoding-json-with-json), which becomes JSON null, so after `nothing = json.null` the placeholder `{{ nothing }}` fails with substitution kind `NullValue` and the message `missing {{ nothing }}`, the same failure as a `var` path that lands on JSON null. A `local` variable is not a global, so it stays out of every placeholder's reach, and a name held only in a `local` reads as unset. A global that holds nil counts as unset rather than as a value. The four built-in roots `args`, `item`, `var`, and `sys` are matched before any global lookup and always win over a Lua global of the same name, so a global with one of those names is never reached by bare name.

### When the global is set

The global a bare name reads can be set in an earlier Lua block of the same section entry, as in the `globals` prompt, earlier in the block that reads `prose`, or by a library that block loads with `require` before the read. A bare name reads the section entry's global of that name as it stands at the moment of the `prose` read. The first read of `prose` that succeeds renders the text, and later reads reuse that rendering.

### Bare names in library prose

A library section that a Lua block loads with `require` renders the bare names in its own prose from the calling section entry's globals:

````markdown
---
name: style
description: Renders a library's prose with the calling section entry's globals
runvil: 0
---

## Main

```lua
style = 'terse'
return require '/house_style'
```

## house_style

Write in a {{ style }} voice for {{ args.text }}.

```lua
return prose
```
````

Run with the arguments `{"text":"readers"}`, the run result is:

````text
Write in a terse voice for readers.
````

`require` hands back the value the library returns, here its rendered prose. A library whose prose reads `Broken {{ style }}.` renders `Broken terse.` for the same calling section.

### Defaults through a `_G` metatable

A bare name with no global of its own resolves through your `_G` metatable (see [Giving `_G` a metatable](05-lua-environment.md#giving-_g-a-metatable)), so an `__index` default renders in prose. When `tone` exists only in the `__index` defaults table, `Tone: {{ tone }}.` renders `Tone: friendly.` The metatable can come from a library: a Lua block that runs `require '/defaults'`, which sets `defaults` and an `__index` metatable on `_G`, and then reads `prose` renders `Tone: {{ tone }}.` as `Tone: friendly.`

### When a bare name fails

A bare name whose global reads as nil at the `prose` read, whether it was never assigned or was assigned nil, fails with substitution kind `UnknownNamespace`, and the message names the global, so the prose `{{ ghost }} here.` read by `return prose` fails with a message containing `unknown namespace or global 'ghost'`.

A bare name whose global cannot become JSON data fails with substitution kind `Serialize` and the message `global '{name}' in {{ {path} }} is not JSON data`. That covers a global holding a function, userdata other than `json.null`, or coroutine thread, and a table that refers to itself or holds a function, a thread, or a userdata other than `json.null` and a record view where the conversion reads it, which leaves out what a list holds under keys other than its items. It also covers a list with a gap, a weak table, and a table nested more than 127 deep (see [Tables that become data](05-lua-environment.md#tables-that-become-data)). A bare name with no global of its own fails this way too when its read through your `_G` metatable would look into a [weak table](05-lua-environment.md#weak-tables), and the reason the lookup gives is then ``prose reads the unset global `{name}` through _G, which must not be a table whose __index leads to a weak table, one whose metatable sets __mode: the entries the collector leaves in it are not the same in two runs``. One read of a block's prose follows a limited count of tables for all such names, and past it the reason ends `a table whose __index chain is followed through more than {limit} tables: one call follows at most {limit}`. A global that holds a function fails this way:

````markdown
---
name: not_data
description: Names a global that holds a function
runvil: 0
---

## Main

```lua
function f() return 1 end
```

Call {{ f }}.

```lua
return prose
```
````

The run fails with this message, which gives the substitution's own text in the form `{message} [Serialize at byte {offset}]`, then the reason the lookup gave, then the placeholder's line:

````text
global 'f' in {{ f }} is not JSON data [Serialize at byte 5]: global `f` is a function; bare globals in prose must be JSON data (at not_data.md:13)
````

A caught error value leaves out the Lua type and the lookup's reason, so when `tostring(err)` says `is not JSON data`, check what the global holds.

The section entry's `messages` list, and each [message record](11-conversations.md#message-records) read from it, are userdata, so a bare name whose global holds one fails under the same rule. After `messages:user('u')`, with `list = messages` and `record = messages[1]`, both `{{ list }}` and `{{ record }}` fail with substitution kind `Serialize`. A global holding `json.null` fails with substitution kind `NullValue` instead, as [Which values a bare global can hold](#which-values-a-bare-global-can-hold) describes. Under a strict `_G` metatable whose `__index` raises an error for unknown names, a bare name with no global fails at the `prose` read with substitution kind `Serialize` and the `is not JSON data` message, not `UnknownNamespace`, because the raised error comes back as a failed lookup.

Both bare-global failures, substitution kinds `UnknownNamespace` and `Serialize`, are raised at the `prose` read inside the section's Lua as ordinary Lua errors that [`pcall`](05-lua-environment.md#raising-and-catching-errors) can catch. Uncaught, they fail the run with error code `substitution`, as the prose `{{ ghost }} here.` does.

## How values render

After this section you can predict the exact text any resolved value renders as.

````markdown
---
name: render
description: Renders one value of each type
runvil: 0
---

## Main

```lua
var.kind = 'library'
var.count = 3
var.ratio = 1.5
var.ready = true
var.row = { a = 1 }
var.arr = { 1, 2, 3 }
```

a {{ var.kind }} paper; {{ var.count }}; {{ var.ratio }}; {{ var.ready }}; {{ var.row }}; {{ var.arr }}

```lua
return prose
```
````

The run result is:

````text
a library paper; 3; 1.5; true; {"a":1}; [1,2,3]
````

A placeholder that resolves renders its value by type:

| Value | Renders as | Example |
|---|---|---|
| String | Its text as is, with no quotes | `library` renders `library` |
| Integer | Plain digits | `3` renders `3` |
| Number with a fractional part | Decimal form | `1.5` renders `1.5` |
| Boolean | `true` or `false` | `true` renders `true` |
| Table with keys | Compact JSON, keys sorted | `{ a = 1 }` renders `{"a":1}` |
| Array | Compact JSON | `{ 1, 2, 3 }` renders `[1,2,3]` |
| Empty list | `[]` | `json.array()` renders `[]` |
| Empty table | `{}` | `{}` renders `{}` |

Scalars render as strings, and tables and arrays render as compact JSON: JSON text with no spaces and no pretty printing, with keys in sorted order whatever order the author wrote them in or the arguments list them in. So the arguments `{"query":"papers","n":2}` render through `{{ args }}` as `{"n":2,"query":"papers"}`. A placeholder that names a table, an array, or a table-valued global without indexing any further renders the whole value this way, so `{{ var.row }}` renders `{"a":1}` when `var.row = { a = 1 }`, `{{ var.arr }}` renders `[1,2,3]` when `var.arr = { 1, 2, 3 }`, `{{ row }}` renders `{"a":1}` for the global `row = { a = 1 }`, and `raw {{ data }}` renders `raw {"score":9}` for the global `data = { score = 9 }`.

An empty list and an empty table look the same in Lua, so the list marker that [`json.array`](05-lua-environment.md#encoding-and-decoding-json-with-json) adds tells them apart. After `var.items = json.array()`, `{{ var.items }}` renders `[]`, and after `var.items = {}` it renders `{}`. An empty list decoded with `json.decode` has the same marker, so it renders `[]` too.

An integer renders as its plain digits wherever it comes from, so after `var.n = 2` the rendered prose reads `Second fence 2.`, and the globals `answer = 42` and `score = 9` render `42` and `9`. A number with a fractional part renders in decimal form, and `{{ item }}` uses the same rendering, so an item `1.5` renders `1.5`.

A string renders bare when it is the whole value, but inside a rendered table or array it appears in double quotes as a JSON string. So `var.kind = "library"` makes `a {{ var.kind }} paper` render `a library paper`, while `papers` appears as `"papers"` inside the rendered `{{ args }}` value `{"n":2,"query":"papers"}`.

Nil never renders as empty text. A missing `var`, `sys`, `args`, or `item` key fails with substitution kind `MissingKey`, a bare global that holds nil fails with substitution kind `UnknownNamespace`, and a path that lands on JSON null fails with substitution kind `NullValue`. Only a bare `{{ item }}` over an `item` holding JSON null renders, as the text `null`.

## When substitution happens

After this section you can control when prose renders and which values it captures.

````markdown
---
name: lazy
description: Sets a value after the prose but before the read
runvil: 0
---

## Main

The word is {{ var.word }}.

```lua
var.word = 'mutated'
return prose
```
````

The run result is:

````text
The word is mutated.
````

Placeholders in the [pending prose](03-blocks-and-prose.md#pending-prose-and-the-prose-global) above a Lua block render lazily, at the first read of `prose`: when the section's Lua first reads the `prose` global, not when the file is loaded and not when the block starts. Here the block sets `var.word` before it reads `prose`, so the placeholder renders `mutated`. At that first read, every placeholder in the prose renders together, in one left-to-right pass, and the block gets the finished string. The render uses the section state as it stands at that moment, so `var` and global assignments made earlier in the same Lua block show up in the rendered text, and `sys` is read as it stands then. A bare global that an earlier Lua block in the same section assigned shows up too: a first block sets `answer = 42`, the prose says `The answer is {{ answer }}`, and a later block's `return prose` yields `The answer is 42`.

### Render once

Every placeholder in a block's `prose` renders on the first read of `prose` during the run, and once a render succeeds, its result is kept for every later read in that block. This is called render once. With this section in place of `Main` in the `lazy` prompt, the assertion passes and the run result is `The word is one.`:

````markdown
## Main

The word is {{ var.word }}.

```lua
var.word = 'one'
local first = prose
var.word = 'two'
assert(prose == first, 'a later read returns the same string')
return prose
```
````

A block can read `prose` any number of times, and from the first read that succeeds it always gets the same string, rendered against the section entry's `var`, `sys`, and globals as they stood at that read. A value assigned only after that read, like `var.word = 'two'` here, never appears in the rendered text. The Engine keeps the text only after a render succeeds, so when a `pcall` catches a failed read, the next read of `prose` renders again, against the values as they stand then.

### Each prose and Lua pair renders on its own

Each prose-and-Lua pair in a section renders once, against its own first read that succeeds, so a later Lua block's `prose` renders fresh from the prose above that block:

````markdown
---
name: pairs_of_fences
description: Renders two prose blocks against different values
runvil: 0
---

## Main

```lua
var.word = 'one'
```

First: {{ var.word }}.

```lua
var.first = prose
var.word = 'two'
```

Second: {{ var.word }}.

```lua
return var.first .. ' ' .. prose
```
````

The run result is:

````text
First: one. Second: two.
````

The second fence's `prose` is `First: one.`, which `var.first` keeps, and the third fence's `prose` is `Second: two.`

### Errors appear at the read

Because rendering happens at the read, a bad placeholder stays harmless until the `prose` read that renders it. A substitution error is raised where your code touches `prose`, such as at `return prose`, not when the file is parsed and not when the section starts, and its location still names the placeholder's own line (see [What the error value holds](#what-the-error-value-holds)). When `return prose` is a block's only Lua, a placeholder such as `{{ reply }}` with no `reply` global fails right at that read. The prose `Missing: {{ var.missing }}.` with `return prose` fails the run with `missing {{ var.missing }}`, while the same kind of bad placeholder above a block that only does `return 'ok'` yields `ok`. Since the block starts normally, it can also catch the failure: `pcall(function() return prose end)` catches the `{{ var.missing }}` error, and the block can go on to return `caught`.

### Prose renders only when read

````markdown
---
name: unread
description: Leaves broken placeholders unread
runvil: 0
---

## Main

An unclosed {{ placeholder and a {{ var.missing }} key.

```lua
return 'ok'
```

Trailing {{ var.missing }} commentary.
````

The run result is:

````text
ok
````

Markdown renders only when a Lua block reads it through `prose`, so a malformed or unresolvable placeholder in unread Markdown stays harmless, and the prompt still loads and runs. The two placeholders above the block are never evaluated, because the block never reads `prose`. The same holds for prose after a section's last Lua fence, like the trailing line here, and for prose in a section with no Lua fence after it, such as a section `First` that holds only `{{ var.missing }} is never read here.` The preamble follows the same rule: unread prose there never renders, even when a placeholder in it would fail or render empty, such as `{{ var.omit }}` after `var.omit = ''`.

### Parsing keeps placeholders

Parsing keeps every placeholder exactly as written, and rendering waits until the run reads `prose`. A section whose own text ends with `{{ x }}` still parses, even though `x` is unknown. Even when a Lua block before the prose sets `var.before`, the parsed prose is still literally `Ask about {{ var.before }}.`, and during the run a placeholder resolves against the values as set just before the block's read. A placeholder in preamble prose stays verbatim in the parsed prompt too, as in `Plan {{ args.text }}.`, and so does `Write about {{ var.subject }}.` in a section.

### Prose in the preamble

````markdown
---
name: outline
description: Renders preamble prose from values the preamble set
runvil: 0
---

```lua
var.topic = args.text
```

Outline {{ var.topic }}.

```lua
var.outline = prose
```

## Main

```lua
return var.outline
```
````

Run with the arguments `{"text":"rivers"}`, the run result is:

````text
Outline rivers.
````

Prose in the preamble is the pending prose of the preamble's next Lua block, so it is substituted the same way as any section's prose when that block reads `prose`, and its placeholders render from the `var` values the preamble's blocks have written so far. A preamble block can also send its own pending prose to a model, as `var.intro = models.infer(prose)` does.

### Library prose under `require`

A library's prose renders when the library's Lua block reads `prose` while `require` loads it, using the `var` values and globals the calling section set before the `require` call. A Lua block that runs `var.x = 'seven'` and then `local seen = require '/lib'` sees `seven` in the library's rendered prose, and the `style` prompt in [Inserting Lua globals by bare name](#inserting-lua-globals-by-bare-name) works the same way with a global.

A `require` leaves the calling section's `prose` alone. Text the calling block already read stays the same, and prose it has not read yet still renders from its own placeholders at its first read, even after a library that raised an error. A block that reads `prose` as `caller saw one`, requires a library whose prose renders `lib text`, and reads `prose` again joins the three as `caller saw one|lib text|caller saw one`, and after `pcall(require, '/bad')` fails, the block's `prose` still reads `caller text`.

## Escapes and literal braces

After this section you can write literal `{{`, `}}`, and backslashes in prose.

````markdown
---
name: escapes
description: Writes literal braces and a backslash
runvil: 0
---

## Main

literal \{{ args }} here, close \}} brace, back \\ slash

```lua
return prose
```
````

Run with the arguments `{"text":"docs"}`, the run result is:

````text
literal {{ args }} here, close }} brace, back \ slash
````

An escape is a backslash that makes the character after it literal, and three escapes cover what prose needs:

| Write | Renders |
|---|---|
| `\{{` | `{{` |
| `\}}` | `}}` |
| `\\` | `\` |

`\{{` emits a literal `{{` without starting a placeholder, `\}}` emits a literal `}}`, and `\\` emits a single backslash. Only the two characters `{{` open a placeholder, so a single `{` passes through as literal text, and so does a `}}` that stands outside a placeholder: the prose `Set {x} and close }} here.` comes back exactly as written. That is why the `}}` after `\{{ args` above can stay as written.

A backslash before a single `{` or `}` is consumed too, so `\{` emits `{` and `\}` emits `}`, and the backslash drops out of the rendered text. A backslash before any other character, or a backslash at the very end of the prose, stays as an ordinary backslash, so Windows paths such as `C:\temp\new`, text such as `\n`, and regex text such as `\d+` render as written, and `a\b` renders `a\b`. Where the rendered text needs two backslashes in a row, write `\\\\`, because each `\\` pair becomes one backslash.

### Placeholders inside code samples and comments

Substitution works on the raw Markdown text and reads Markdown syntax as plain text, so placeholders render anywhere in the pending prose, including inline code, code blocks other than `lua` fences, and HTML comments. An unescaped `{{` in a code sample is a live placeholder. Fences such as a `json` fence, or a fence whose info string is `text lua`, stay in the section prose exactly as written, and the comment `<!-- written for {{ args.text }} -->` run with the arguments `{"text":"docs"}` renders `<!-- written for docs -->`.

To show a placeholder literally, even inside inline code, escape the opening as `\{{`. The `}}` after it then stands outside any placeholder and passes through unescaped:

````markdown
Insert a value with `\{{ var.name }}`.
````

This prose renders as:

````text
Insert a value with `{{ var.name }}`.
````

### Escapes next to live placeholders

Escapes compose, and each one resolves on its own, so an escaped `\{{` can sit directly before a live placeholder that still resolves. With the arguments `{"text":"Acme Corp"}`, `\{{x}}{{ args.text }}` renders `{{x}}Acme Corp`: the first delimiter is escaped, and the second is live and resolved. To put a literal backslash directly before a live placeholder, write `\\` there, as in `C:\\{{ var.dir }}`, which renders `C:\` followed by the value of `var.dir`. A single backslash before `{{` escapes it instead, so that placeholder renders as literal text.

### Single pass

Substitution is a single pass: text that a placeholder inserts appears verbatim and is never scanned for placeholders again, even when it looks like `{{ ... }}`, which makes such a value safe to insert:

````markdown
---
name: payload
description: Inserts a value that looks like a placeholder
runvil: 0
---

## Main

```lua
var.payload = '{{ args.text }}'
```

value: {{ var.payload }}

```lua
return prose
```
````

Run with the arguments `{"text":"SECRET"}`, the run result is:

````text
value: {{ args.text }}
````

The inserted text is verbatim and never scanned again, so the result never becomes `value: SECRET`. Prose outside placeholders and escapes is copied unchanged, multibyte UTF-8 characters included, so prose with no placeholders and no escapes, such as `plain text`, comes back from the `prose` read exactly as written.

## Substitution error kinds

After this section you can tell each substitution kind by the placeholder that raises it and the message it gives.

````markdown
---
name: unclosed
description: Leaves a placeholder open
runvil: 0
---

## Main

open {{ args

```lua
return prose
```
````

The read of `prose` fails with substitution kind `Unclosed`, and the run's error message contains `unclosed '{{' in prose`.

A substitution kind classifies a substitution failure, and every failure has exactly one of eight. The eight form a stable classification:

| Substitution kind | Raised by | Message |
|---|---|---|
| `Unclosed` | A `{{` with no `}}` anywhere later in the prose, as in `open {{ args` | `unclosed '{{' in prose` |
| `EmptySegment` | An empty or space-padded segment, as in `{{ var. }}` or `{{ }}` | `empty or padded path segment in {{ {path} }}` |
| `BadPath` | `{{ var }}` or `{{ sys }}` with no key | `bad path: {{ var }}` or `bad path: {{ sys }}` |
| `UnknownNamespace` | A first segment, other than a root, whose global reads as nil, as in `{{ ghost }}` | `unknown namespace or global '{name}' in {{ {path} }}` |
| `MissingKey` | An absent key under `var`, `sys`, `args`, `item`, or a global, as in `{{ sys.bogus }}` | `missing {{ {path} }}` |
| `NullValue` | A path that lands on JSON null, under every root except a bare `{{ item }}` | `missing {{ {path} }}` |
| `NilItem` | `{{ item }}` or `{{ item.key }}` where no item is seeded | `{{ {path} }} is nil (no item is seeded into this section)` |
| `Serialize` | A global that is not JSON data, and `{{ prose }}` | `global '{name}' in {{ {path} }} is not JSON data` |

In the messages, `{path}` stands for the placeholder's path and `{name}` for the global's name.

### Unclosed and EmptySegment

Substitution kind `Unclosed` comes from a `{{` with no `}}` anywhere later in the prose, and the error points at that opening `{{`. Substitution kind `EmptySegment` comes from an empty path, or from a path with a leading or trailing dot, two dots in a row, or a space next to a dot, as in `{{ var. }}`, `{{ var..x }}`, `{{ var. .x }}`, `{{ var.x. }}`, and `{{ var. .x .y }}`. Its check runs before any lookup, so a space-padded path such as `{{ var. x }}` fails even when a key with that exact name exists. An empty placeholder, `{{ }}`, fails with the message `empty or padded path segment in {{  }}`, with two spaces between the braces.

### BadPath and UnknownNamespace

Substitution kind `BadPath` comes from `{{ var }}` or `{{ sys }}` with no key, because these two roots always need a key, while `{{ args }}`, `{{ item }}`, and a bare global name can each render a whole value. Its message names the root you wrote, either `bad path: {{ var }}` or `bad path: {{ sys }}`.

Substitution kind `UnknownNamespace` comes from a path, bare or dotted, whose first segment is other than a built-in root and names a Lua global that reads as nil, and it fails the read of `prose` as a hard error. The message names the missing segment and the path, so the prose `{{ ghost }} here.` fails with `unknown namespace or global 'ghost' in {{ ghost }}`, a placeholder naming an unset global `x` fails with `unknown namespace or global 'x' in {{ x }}`, and the prose `prefix {{ ghost.x }}` fails with a message that names the path `ghost.x`. `{{ reply }}` with no `reply` global fails the read the same way. A misspelled root, a `local` variable, and a nil global all produce it, because any first segment other than `var`, `sys`, `args`, or `item` is looked up only among Lua globals, which never include a `local`, and a nil global counts as absent.

### MissingKey and NullValue

Substitution kind `MissingKey` comes from a dotted path whose key is absent under `var`, `sys`, `args`, `item`, or a global, such as `{{ sys.bogus }}` with the message `missing {{ sys.bogus }}`. It also comes from a path that continues past a string, number, boolean, or array, so `{{ var.name.first }}` when `name` is a string and `{{ item.x }}` when `item` is a string both fail with `MissingKey`.

Substitution kind `NullValue` comes from a path under `var`, `sys`, `args`, `item`, or a global that lands on JSON null, such as `{{ var.n }}` when `var` holds `{ "n": null }`, `{{ item.none }}` when `item` holds `{ "none": null }`, or `{{ args.extra.k }}` with the arguments `{"extra":{"k":null}}`, where `extra` is an object that says `additionalProperties: true`. Its message reads the same as a missing key, `missing {{ {path} }}`, so only the substitution kind tells the two apart.

### NilItem and Serialize

Substitution kind `NilItem` comes from its root, as [Inserting the fanout or task `item`](#inserting-the-fanout-or-task-item) shows. Substitution kind `Serialize` comes from a bare global that cannot become JSON data, and also from a `{{ prose }}` placeholder inside prose, which is rejected as recursive:

````markdown
---
name: recursion
description: Names prose inside its own prose
runvil: 0
---

## Main

Recursion: {{ prose }}.

```lua
local ok = pcall(function() return prose end)
return tostring(ok)
```
````

The run result is:

````text
false
````

The read of `prose` fails at the point where Lua reads it, with substitution kind `Serialize` and the message `global 'prose' in {{ prose }} is not JSON data`, because `prose` is not a substitution source. The caught error's message names `prose`, so `tostring(err):match('prose')` succeeds, and it leaves out the underlying recursion refusal, which only the run's failure message shows when the read goes uncaught.

## Catching and reading substitution errors

After this section you can catch a substitution failure, read what it says, and know how an uncaught one ends the run.

````markdown
---
name: caught
description: Catches a failed prose read
runvil: 0
---

## Main

Missing: {{ var.missing }}.

```lua
local ok, err = pcall(function() return prose end)
if not ok then return 'caught' end
return prose
```
````

The run succeeds, and the run result is:

````text
caught
````

A placeholder that cannot render raises an ordinary Lua error at the moment the section's Lua reads `prose`, and the error's message says what went wrong, most often by quoting the placeholder. Because it is an ordinary Lua error raised at the read, whose code `substitution` is one of the Lua codes, you can catch it with [`pcall`](05-lua-environment.md#raising-and-catching-errors). Wrap the read itself: `local ok, err = pcall(function() return prose end)` leaves `ok` false and the [error value](05-lua-environment.md#error-values) in `err`, and the Lua block goes on.

### What the error value holds

With this Lua block in place of the one in the `caught` prompt, the block returns the error value's fields:

````lua
local ok, err = pcall(function() return prose end)
return err.kind .. ' | ' .. err.message
````

The run result is:

````text
lua | caught.md:9: missing {{ var.missing }}. A placeholder in the section's prose could not be filled. Fix the placeholder, or set the value it reads before the prose is read.
````

A caught substitution failure gives an error value whose error kind, its `kind` field, is always `lua`, whatever its substitution kind. Its `message` field, which `tostring(err)` also returns, starts with the file and line of the failing placeholder, here `caught.md:9`, the line of `Missing: {{ var.missing }}.` rather than the line of the `prose` read (see [Where an error points](16-limits-and-errors.md#where-an-error-points)). It goes on to name what failed and ends with the fixed prose for a failed substitution. It leaves out the substitution kind, here `MissingKey`, and the byte offset, which only the run's failure message shows (see [The error text](#the-error-text)), and the error value's fields leave out the substitution kind, the path, and the offset. Its `code` is `substitution` whatever the substitution kind.

### The error text

Every substitution failure's own text has the form `{message} [{Kind} at byte {offset}]`, such as `missing {{ var.x }} [MissingKey at byte 42]`. When the failure goes uncaught, the run's failure message is that text followed by the location of the failing placeholder, as in `missing {{ var.x }} [MissingKey at byte 42] (at {file}:{line})`, and a `Serialize` failure puts the reason its lookup gave, after a colon, ahead of the location. Under `pcall`, `tostring(err)` gives `{file}:{line}: {message}.` followed by the fixed prose for a failed substitution instead, as [What the error value holds](#what-the-error-value-holds) shows, so the caught text leaves out the kind and the offset.

### The byte offset

The byte offset is the position of the failing placeholder's opening `{{`, counted in bytes from the start of the prose being substituted. In `Missing: {{ var.missing }}.` nine bytes come before the `{{`, so the offset is 9. That prose is the pending prose the Lua block read, trimmed of surrounding blank lines and starting after the nearest preceding heading, `lua` fence, or [thematic break](03-blocks-and-prose.md#thematic-breaks-and-setext-headings), so the offset is not a position in the file. The run's failure message shows the offset, with the file line after it:

````markdown
---
name: offset
description: Shows where a byte offset counts from
runvil: 0
---

## Main

Draft notes.

---

prefix {{ ghost.x }}

```lua
return prose
```
````

The run fails with this message:

````text
unknown namespace or global 'ghost' in {{ ghost.x }} [UnknownNamespace at byte 7] (at offset.md:13)
````

The thematic break starts fresh pending prose, so `Draft notes.` is not counted, and the offset is 7, just past `prefix `, while the line, 13, counts from the top of the file. A body of `Draft notes.`, a `---` break, and `Ask the question.` before a fence leaves pending prose of exactly `Ask the question.` in the same way.

### How messages quote a path

When a substitution error message quotes the placeholder, it prints the path trimmed and with one space inside each brace pair, whatever spacing you used, so `{{var.x}}` reports as `missing {{ var.x }}`. The message escapes a newline, carriage return, or tab in the path as `\n`, `\r`, and `\t`, and shows any other control character as `\u{xxxx}` in lowercase hex, such as `\u{001b}`. A message shows at most the first 80 characters of the path, followed by `...` when the path is longer. The 80-character cut is taken before escaping, so an escaped preview can run a little longer than 80 characters.

### When a failure goes uncaught

An uncaught substitution failure raised by reading `prose` fails the run with error code `substitution`. The run's error message is the substitution's own text, which names the failing placeholder, followed by the placeholder's location, so with `return prose` in place of the block in the `caught` prompt, the run fails with `missing {{ var.missing }} [MissingKey at byte 9] (at caught.md:9)`. A read in the preamble fails the same way:

````markdown
---
name: early
description: Fails a prose read in the preamble
runvil: 0
---

Missing: {{ var.missing }}.

```lua
var.text = prose
```

## Main

```lua
return var.text
```
````

The run fails with error code `substitution` and this message, which points at the placeholder's line in the preamble:

````text
missing {{ var.missing }} [MissingKey at byte 9] (at early.md:7)
````

An uncaught substitution failure ends the run with `substitution` wherever the `prose` read happens.
