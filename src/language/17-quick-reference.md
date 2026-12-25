# Quick reference

[Workspace walkthrough](18-workspaces.md) uses `runvil_open` with a directory, `runvil_get_workspace` with the returned ID, `runvil_check` and `runvil_run` with that ID and an indexed prompt, then `runvil_close`.

This page lists every name a prompt author can write, grouped by kind, with a link to the section that teaches each one. Rows are alphabetical, except the top-level frontmatter keys, which follow the order the file structure chapter teaches them, and the run error code families, which follow code order.

## Frontmatter keys

Frontmatter is YAML between two `---` delimiter lines at the very top of the file, a leading byte-order mark is dropped, and any key not listed here fails the parse with parse error kind `Frontmatter`.

| Key | Value | Required | Default | Taught in |
|---|---|---|---|---|
| `name` | string naming the prompt | yes | none | [The required `name` and `description` keys](02-file-structure.md#the-required-name-and-description-keys) |
| `description` | string summarizing what the prompt does | yes | none | [The required `name` and `description` keys](02-file-structure.md#the-required-name-and-description-keys) |
| `runvil` | Engine major, a whole number from 0 to 4294967295, and only `0` runs | no | none | [The `runvil` version key](02-file-structure.md#the-runvil-version-key) |
| `max_tool_iterations` | round cap, a whole number from 1 to 1000 | no | 24 unless the Host or Harness sets another | [Tool rounds and the round cap](11-conversations.md#tool-rounds-and-the-round-cap) |
| `uses` | list of Pack ids or `vendor/name` entries, such as `[web, acme/poop]`, each Pack id named once | no | none | [Tools, Packs, and the `uses:` key](12-tools.md#tools-packs-and-the-uses-key) |
| `args` | map that declares the shape of the prompt's arguments, one JSON object, as a subset of JSON Schema: the root node, which must say `type: object`; a node is a map of keywords, and the only keywords are `type`, `properties`, `required`, `additionalProperties`, `items`, `enum`, `description`, and `default` | no | one optional `string` argument named `text` | [Declaring arguments in frontmatter](06-arguments.md#declaring-arguments-in-frontmatter) |
| `args.additionalProperties` | boolean: `true` lets the caller send arguments that `properties` does not declare; a nested `object` node takes the keyword too, for its own fields | no | `false` | [Declaring arguments in frontmatter](06-arguments.md#declaring-arguments-in-frontmatter) |
| `args.properties` | map of argument name to that argument's node, each name once and matching `[A-Za-z][A-Za-z0-9_-]{0,63}`; a nested `object` node takes the keyword too, for its own fields | no | none | [The name grammar for arg names and adhoc tool names](02-file-structure.md#the-name-grammar-for-arg-names-and-adhoc-tool-names) |
| `args.properties.<name>.default` | value the argument gets when the caller leaves it out, which must match the argument's node, or `null` for none; a field's node at any depth can hold one, and the root and an `items` node cannot | no | none | [Required arguments, defaults, and descriptions](06-arguments.md#required-arguments-defaults-and-descriptions) |
| `args.properties.<name>.description` | string for whoever calls the prompt, kept as written; any node can hold one | no | none | [Required arguments, defaults, and descriptions](06-arguments.md#required-arguments-defaults-and-descriptions) |
| `args.properties.<name>.enum` | list of the values the argument allows, at least one and each once; only a `string` or an `integer` node can hold one | no | none | [Argument types](06-arguments.md#argument-types) |
| `args.properties.<name>.items` | node that every item of the list must match; only an `array` node can hold one | yes, on an `array` node | none | [Argument types](06-arguments.md#argument-types) |
| `args.properties.<name>.type` | `string`, `boolean`, `integer`, `number`, `array`, or `object`; every node needs one | yes | none | [Argument types](06-arguments.md#argument-types) |
| `args.required` | list of the names of the arguments the caller must send, each once and declared under `properties`; a nested `object` node takes the keyword too, for its own fields | no | none | [Required arguments, defaults, and descriptions](06-arguments.md#required-arguments-defaults-and-descriptions) |
| `models` | map of role name to role declaration, each name once and one of `default`, `strong`, `small`, `fast`, `creative` | no | none | [Declaring roles under `models:`](10-models.md#declaring-roles-under-models) |
| `models.<role>.min_context` | minimum reported deployment window, 1 to 4294967295 tokens; unknown fails | no | none | [Declaring roles under `models:`](10-models.md#declaring-roles-under-models) |
| `models.<role>.thinking` | boolean requirement for every call on this role: `true` for on, `false` for off; unknown fails | no | none | [Declaring roles under `models:`](10-models.md#declaring-roles-under-models) |
| `prompts` | list of the names of the prompts this prompt's Lua may run with `execute`, such as `[greet.md, review.md]`, each name once and none empty | no | none | [The `prompts` key](02-file-structure.md#the-prompts-key) |

## Lua globals and members

Every global, function, field, and error kind a Lua block can use, plus the standard names the sandbox removes or never loads.

| Name | Kind | Summary | Taught in |
| --- | --- | --- | --- |
| `_G` | global | The global table | [The sandbox](05-lua-environment.md#the-sandbox) |
| `_VERSION` | global | Holds the Lua version string | [The sandbox](05-lua-environment.md#the-sandbox) |
| `args` | global | Read-only table of the chain's arguments: the run's arguments, checked against the `args:` declaration at the run's first step, unless a `call` or a spawn passed its own; in an executed prompt, the arguments of the `execute`, checked against that prompt's declaration | [Reading arguments from `args`](06-arguments.md#reading-arguments-from-args) and [`args` is read-only](06-arguments.md#args-is-read-only) |
| `assert` | function | Checks a condition, raising its message when false | [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors) |
| `call` | function | Runs a contained chain at `target`; optional `args`, a table of named fields or a string, becomes the chain's `args`, a string as `args.text`; returns the chain's final text, or `nil` when the chain ends with no text | [Jump and call at a glance](08-jump-and-call.md#jump-and-call-at-a-glance) and [Call args and `var`](08-jump-and-call.md#call-args-and-var) |
| `collectgarbage` | removed | Reads nil; no garbage collector control | [The sandbox](05-lua-environment.md#the-sandbox) |
| `coroutine` | removed | Reads nil; no creating coroutines or yielding on your own | [The sandbox](05-lua-environment.md#the-sandbox) |
| `debug` | not loaded | Never loaded; no stack frame, local, or hook inspection | [The sandbox](05-lua-environment.md#the-sandbox) |
| `dofile` | removed | Reads nil; no running a Lua file from disk | [The sandbox](05-lua-environment.md#the-sandbox) |
| `err.anchor` | field | Anchor text passed to a failed `store.str_replace` | [Editing, deleting, and checking files](09-the-store.md#editing-deleting-and-checking-files) |
| `err.code` | field | Stable snake_case tag of the exact failure, such as `lua_quota`, `not_found`, or `overloaded`; on every error value | [Error values](05-lua-environment.md#error-values) |
| `err.count` | field | Times the anchor matched: `0` absent, `2` or more ambiguous | [Editing, deleting, and checking files](09-the-store.md#editing-deleting-and-checking-files) |
| `err.finish_reason` | field | Empty round's finish reason, such as `stop` or `length`; `nil` if unreported | [Empty replies and finish reasons](11-conversations.md#empty-replies-and-finish-reasons) |
| `err.kind` | field | Lowercase error kind string, one of sixteen, to branch on | [Error values](05-lua-environment.md#error-values) |
| `err.message` | field | `{file}:{line}: {prose}` when the failure is located, else the prose alone; `tostring(err)` and `..` give the same text | [Error values](05-lua-environment.md#error-values) |
| `err.name` | field | `"effort"` with `reason = "unsupported_setting"` when other active levels exist but the requested literal is unavailable; tool name on `unbound_tool`, `model_only_tool` and `out_of_scope_tool` | [Model setting errors](16-limits-and-errors.md#model-setting-errors), [Tool errors](12-tools.md#tool-errors) |
| `err.path` | field | Path or pattern as passed; `not_a_directory` may name the blocking file | [When a store call fails](09-the-store.md#when-a-store-call-fails) |
| `err.reason` | field | Model setting reason such as `unsupported_setting` for `kind = "lua"`, `code = "invalid_value"`; `precheck` or `provider` for context exhaustion; [store tag](09-the-store.md#when-a-store-call-fails) for store errors | [Model setting errors](16-limits-and-errors.md#model-setting-errors) |
| `err.rule` | field | Broken rule's snake_case tag, such as `traversal` or `wildcard` | [Store paths](09-the-store.md#store-paths) |
| `err.task` | field | Task id on `task_not_owned`, `task_consumed`, and `task_canceled` | [Canceling and listing tasks](15-tasks.md#canceling-and-listing-tasks) |
| `err.tasks` | field | On `tasks_live`, leaked task ids in spawn order joined by `, ` | [Ownership, leaked tasks, and abandonment](15-tasks.md#ownership-leaked-tasks-and-abandonment) |
| `error` | function | Raises a string or table and stops the current block | [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors) |
| `execute` | function | Runs another prompt, one that the calling prompt lists under `prompts:`, from its first section and waits for it; optional `args`, a table of named fields or a string, is checked against that prompt's `args:` declaration, a string as `args.text` and, when left out, as the empty object; returns that prompt's final text, or `nil` when it ends with no text | [Executing another prompt](08-jump-and-call.md#executing-another-prompt) and [Arguments for an executed prompt](08-jump-and-call.md#arguments-for-an-executed-prompt) |
| `getfenv` | removed | Reads nil; no function environments | [The sandbox](05-lua-environment.md#the-sandbox) |
| `getmetatable` | function | Reads a metatable, as in stock Lua on values other than `_G` | [The sandbox](05-lua-environment.md#the-sandbox) |
| `handle.budget_range` | field | Read-only inclusive native token bounds `.min` and `.max`, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.context` | field | Reported deployment window in tokens, or `nil` | [The output reserve](11-conversations.md#the-output-reserve) |
| `handle.context_kind` | field | `shared` for input and generation, `independent` for input alone, or `nil` when the window is unknown | [The output reserve](11-conversations.md#the-output-reserve) |
| `handle.default_effort` | field | Known default active level when thinking is enabled, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.description` | field | Bound model's catalog description, which can be empty | [Model handles](10-models.md#model-handles) |
| `handle.effort` | field | Resolved literal effort level, or `nil` when left to the provider | [Handle fields](10-models.md#handle-fields) |
| `handle.effort_levels` | field | Read-only active levels in ascending order, possibly empty, or `nil` when unknown | [Handle fields](10-models.md#handle-fields) |
| `handle.images` | field | Image input support, a boolean | [Handle fields](10-models.md#handle-fields) |
| `handle.kind` | field | Workload kind, or `nil` | [The model catalog](10-models.md#the-model-catalog) |
| `handle.label` | field | The same string as `handle.name` | [Model handles](10-models.md#model-handles) |
| `handle.max_output` | field | Reported generation ceiling in tokens, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.max_tokens` | field | Requested or inherited generation cap, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.model_id` | field | Name part of `server/name`, including any further slashes; two endpoints can serve the same name | [Model ids](10-models.md#model-ids) |
| `handle.name` | field | Role name or `server/name` for a catalog handle | [Model handles](10-models.md#model-handles) |
| `handle.provider` | field | Provider id the model catalog records, or `nil` | [Model handles](10-models.md#model-handles) |
| `handle.temperature` | field | Requested or inherited temperature, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.thinking` | field | Resolved switch: `true`, `false` or `nil` for provider choice | [Handle fields](10-models.md#handle-fields) |
| `handle.thinking_budget` | field | Selected native reasoning allowance in tokens, or `nil` | [Handle fields](10-models.md#handle-fields) |
| `handle.thinking_mode` | field | Deployment capability: `always`, `never`, `switchable` or `nil` | [Thinking modes](10-models.md#thinking-modes) |
| `handle.voices` | field | Array of voice names | [Handle fields](10-models.md#handle-fields) |
| `io` | not loaded | Never loaded; no file or stream I/O | [The sandbox](05-lua-environment.md#the-sandbox) |
| `ipairs` | function | Walks an array table in order | [The sandbox](05-lua-environment.md#the-sandbox) |
| `item` | global | Read-only member a fanout arm runs for, or a task's `item` seed, across every section of the task chain | [What an arm sees](14-fanout.md#what-an-arm-sees) |
| `json` | global | Table of JSON helpers: `encode`, `encode_lines`, `decode`, `decode_lines`, `null`, `array` | [Encoding and decoding JSON with `json`](05-lua-environment.md#encoding-and-decoding-json-with-json) |
| `json.array` | function | Marks a table as a list, or returns a new empty one, so an empty list encodes as `[]` | [Keeping empty lists with `json.array`](05-lua-environment.md#keeping-empty-lists-with-jsonarray) |
| `json.decode` | function | Returns the Lua value of one JSON document; lists come back marked, nulls as `json.null` | [Decoding JSON text with `json.decode`](05-lua-environment.md#decoding-json-text-with-jsondecode) |
| `json.decode_lines` | function | Returns a marked list of every JSON value in a text, such as a JSON Lines file | [JSON Lines with `json.encode_lines` and `json.decode_lines`](05-lua-environment.md#json-lines-with-jsonencode_lines-and-jsondecode_lines) |
| `json.encode` | function | Returns compact one-line JSON with sorted keys; `{ debug = true }` writes a placeholder in place of each value that is not JSON data | [Encoding values with `json.encode`](05-lua-environment.md#encoding-values-with-jsonencode) |
| `json.encode_lines` | function | Encodes each list item as one line, each followed by a newline | [JSON Lines with `json.encode_lines` and `json.decode_lines`](05-lua-environment.md#json-lines-with-jsonencode_lines-and-jsondecode_lines) |
| `json.null` | field | Truthy userdata standing for JSON null; test with `v == json.null` | [Null values and `json.null`](05-lua-environment.md#null-values-and-jsonnull) |
| `jump` | function | Ends the block and moves the walk to another section | [Jumping to a section](08-jump-and-call.md#jumping-to-a-section) |
| `kind = "canceled"` | error kind | Canceled task delivered by a wait, or a canceled run or stopped call | [Canceling and listing tasks](15-tasks.md#canceling-and-listing-tasks) |
| `kind = "context_exhausted"` | error kind | Conversation overflows the context window and compaction does not make it fit | [Compaction and context exhaustion](11-conversations.md#compaction-and-context-exhaustion) |
| `kind = "empty_model_reply"` | error kind | No text or tool calls, except an empty `stop` after tool calls | [Empty replies and finish reasons](11-conversations.md#empty-replies-and-finish-reasons) |
| `kind = "internal"` | error kind | A failure that falls outside the other kinds, such as a failed tool freeze or an Engine fault | [Error kinds in Lua and the run error they become](16-limits-and-errors.md#error-kinds-in-lua-and-the-run-error-they-become) |
| `kind = "lua"` | error kind | An authoring or runtime failure, such as a compile or argument error | [Error values](05-lua-environment.md#error-values) |
| `kind = "model_failure"` | error kind | A model call's transport, backend or decode failure, including rejected credentials | [Error kinds in Lua and the run error they become](16-limits-and-errors.md#error-kinds-in-lua-and-the-run-error-they-become) |
| `kind = "model_only_tool"` | error kind | A script `tools.call` names a catalog tool marked `model_only_call`; has `name` | [Model-only tools](12-tools.md#model-only-tools) |
| `kind = "model_required"` | error kind | A `models.infer` or `models.loop` round when the Host gave no model, the missing-model error | [Error kinds in Lua and the run error they become](16-limits-and-errors.md#error-kinds-in-lua-and-the-run-error-they-become) |
| `kind = "out_of_scope_tool"` | error kind | Model calls a tool outside the scope, raised at `models.loop` | [Tool errors](12-tools.md#tool-errors) |
| `kind = "store"` | error kind | Any failure the store itself reports for an operation, or a `tasks.spawn` or a tool call that the run's files refuse | [When a store call fails](09-the-store.md#when-a-store-call-fails) |
| `kind = "task_consumed"` | error kind | A wait names a task whose result is already delivered | [Waiting with `tasks.join_any` and `tasks.join`](15-tasks.md#waiting-with-tasksjoin_any-and-tasksjoin) |
| `kind = "task_not_owned"` | error kind | A task operation names an unowned task or an unknown id | [Ownership, leaked tasks, and abandonment](15-tasks.md#ownership-leaked-tasks-and-abandonment) |
| `kind = "tasks_live"` | error kind | A chain ends normally while a task it spawned is still running; an idle task is no leak | [Ownership, leaked tasks, and abandonment](15-tasks.md#ownership-leaked-tasks-and-abandonment) |
| `kind = "tool"` | error kind | A bound tool fails on a script `tools.call` (invalid structured JSON included), an adhoc tool fails pre-call JSON Schema validation on a script `tools.call`, or `models.loop` aborts on a tool's fourth consecutive invalid-argument round (`tool_invalid_arguments`) | [Tool errors](12-tools.md#tool-errors) |
| `kind = "tool_loop_exhausted"` | error kind | Loop reaches the round cap without a final reply | [Tool rounds and the round cap](11-conversations.md#tool-rounds-and-the-round-cap) |
| `kind = "unbound_tool"` | error kind | A script `tools.call` names an id that is neither a defined adhoc tool nor a catalog tool | [Tool errors](12-tools.md#tool-errors) |
| `lexical` | global | Sealed read-only table of deterministic text, fuzzy-matching, chunking, BM25, and TF-IDF functions installed in prompts that declare `uses: [lexical]` | [The `lexical` Pack prelude](12-tools.md#the-lexical-pack-prelude) |
| `lexical.bm25` | function | Ranks a `string[]` corpus against `query` with non-negative Lucene-IDF Okapi BM25; returns `{ { index, score }, ... }` | [Chunking, BM25 ranking, and excerpts](12-tools.md#chunking-bm25-ranking-and-excerpts) |
| `lexical.chunk` | function | Splits text along paragraph, sentence, and word boundaries (`max_chars` or `max_words`, `overlap`); returns `string[]` | [Chunking, BM25 ranking, and excerpts](12-tools.md#chunking-bm25-ranking-and-excerpts) |
| `lexical.cluster` | function | Agglomerative near-duplicate clustering over TF-IDF cosine (`threshold`, `linkage`, `include_singletons`); returns `integer[][]` | [TF-IDF deduplication, clustering, and keywords](12-tools.md#tf-idf-deduplication-clustering-and-keywords) |
| `lexical.dedup` | function | First-seen greedy near-duplicate filter over TF-IDF cosine (`threshold`, `return_indices`); returns `string[]` or `integer[]` | [TF-IDF deduplication, clustering, and keywords](12-tools.md#tf-idf-deduplication-clustering-and-keywords) |
| `lexical.excerpt` | function | Chunks a string (or accepts `string[]`), ranks with BM25, and joins top passages in original order up to `max_chars`; returns `string` | [Chunking, BM25 ranking, and excerpts](12-tools.md#chunking-bm25-ranking-and-excerpts) |
| `lexical.fuzzy_match` | function | Ranks candidate strings against `query` (`method` default `'hybrid'`, `threshold`, `top_k`); returns `{ { index, score }, ... }` | [Measuring similarity and fuzzy matching](12-tools.md#measuring-similarity-and-fuzzy-matching) |
| `lexical.keywords` | function | Extracts top distinctive terms (and optional `bigrams`) from a string or `string[]` corpus; returns `{ { term, score }, ... }` | [TF-IDF deduplication, clustering, and keywords](12-tools.md#tf-idf-deduplication-clustering-and-keywords) |
| `lexical.normalize` | function | Cleans Unicode dashes, quotes, ellipsis, whitespace, case, and optional Latin diacritics; returns `string` | [Normalizing and tokenizing text](12-tools.md#normalizing-and-tokenizing-text) |
| `lexical.similar_pairs` | function | All-pairs symmetric `[0.0, 1.0]` TF-IDF cosine pairs `>= threshold`; returns `{ { i, j, score }, ... }` | [TF-IDF deduplication, clustering, and keywords](12-tools.md#tf-idf-deduplication-clustering-and-keywords) |
| `lexical.similarity` | function | Symmetric `[0.0, 1.0]` similarity between two strings (`token_dice`, `jaccard`, `jaro_winkler`, `levenshtein`, `char_dice`); returns `number` | [Measuring similarity and fuzzy matching](12-tools.md#measuring-similarity-and-fuzzy-matching) |
| `lexical.tokenize` | function | Splits UTF-8 text into Unicode alphanumeric tokens (`lowercase`, `ascii_fold`, `stopwords`, `min_len`, `stem`); returns `string[]` | [Normalizing and tokenizing text](12-tools.md#normalizing-and-tokenizing-text) |
| `load` | removed | Reads nil; no compiling a string into a function | [The sandbox](05-lua-environment.md#the-sandbox) |
| `loadfile` | removed | Reads nil; no loading a Lua file from disk | [The sandbox](05-lua-environment.md#the-sandbox) |
| `loadstring` | removed | Reads nil; no loading code from a string | [The sandbox](05-lua-environment.md#the-sandbox) |
| `log` | function | Records one single-line checkpoint of at most 256 characters | [Logging and lifecycle reports](05-lua-environment.md#logging-and-lifecycle-reports) |
| `markdown` | global | Table of Markdown functions: `parse`, `section`, `section_or`, `select`, `render` | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.parse` | function | Parses Markdown text into a list of blocks, plain tables with a `kind`, a `line`, the `source` text of the block, and the fields of the kind | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.render` | function | Writes the `source` of each block of a list back as one text; a parsed document comes back as the text it was parsed from | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.section` | function | Returns the one section that a path such as `/Guide/Setup` names in a list of blocks; raises when the path misses | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.section (blocks, path, selector, n)` | form | Returns one block of that section, picked by a selector such as `fence json` and an optional index; raises on a miss | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.section_or` | function | The same lookup as `markdown.section`, in both forms; returns `nil` when the section or the block is not there | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `markdown.select` | function | Returns a new list of every block that matches a selector, at any depth; the selector `*` matches every block | [Parsing Markdown with `markdown`](05-lua-environment.md#parsing-markdown-with-markdown) |
| `math` | global | Standard `math` library, as in Lua 5.5, with a generator of random numbers seeded from the run | [The sandbox](05-lua-environment.md#the-sandbox) |
| `math.random` | function | Draws a random number; a run repeated with the same seed draws the same numbers | [The `math` library](05-lua-environment.md#the-math-library) |
| `math.randomseed` | function | Seeds the generator with a number; with no argument, seeds it from its own next draws | [The `math` library](05-lua-environment.md#the-math-library) |
| `messages` | global | The section entry's conversation, a message list created empty at each entry; cannot be reassigned | [`messages` is the section entry's conversation](11-conversations.md#messages-is-the-section-entrys-conversation) |
| `#messages` | method | Number of records in the message list | [Reading records](11-conversations.md#reading-records) |
| `messages:append` | method | Appends a record table that names its own `role`, with optional `meta`; returns the list | [Building a message list](11-conversations.md#building-a-message-list) |
| `messages:assistant` | method | Appends an `assistant` record, optional `tool_calls` then `meta`; returns the list | [Building a message list](11-conversations.md#building-a-message-list) |
| `messages:clear` | method | Outside a running loop or compaction, removes every record from `messages`, keeping the Static Set; returns the list | [Editing a list with `replace`, `prune`, and `clear`](11-conversations.md#editing-a-list-with-replace-prune-and-clear) |
| `messages:prune` | method | Outside a running loop or compaction, removes every record and tool-call batch marked `meta.compact = "discard"`; returns the list | [Editing a list with `replace`, `prune`, and `clear`](11-conversations.md#editing-a-list-with-replace-prune-and-clear) |
| `messages:replace` | method | Outside a running loop or compaction, replaces records `first` through `last` with new records; returns the list | [Editing a list with `replace`, `prune`, and `clear`](11-conversations.md#editing-a-list-with-replace-prune-and-clear) |
| `messages:system` | method | Appends a `system` record, optional `meta`; returns the list | [Building a message list](11-conversations.md#building-a-message-list) |
| `messages:tool` | method | Appends a `tool` record answering a `tool_call_id`, optional `meta`; returns the list | [Building a message list](11-conversations.md#building-a-message-list) |
| `messages:user` | method | Appends a `user` record, optional `meta`; returns the list | [Building a message list](11-conversations.md#building-a-message-list) |
| `messages[i]` | field | Read-only view of record `i`, or `nil` past the end | [Reading records](11-conversations.md#reading-records) |
| `models` | global | Choose a role or handle and run rounds | [Model roles instead of models](10-models.md#model-roles-instead-of-models) |
| `models.available([kind])` | function | Catalog handles in Host order, optionally filtered by workload kind such as `chat` | [The model catalog](10-models.md#the-model-catalog) |
| `models.compact` | function | Runs the built-in compactor once over `messages` outside any loop, optional leading model handle; returns `nil` | [Compacting on demand with `models.compact`](11-conversations.md#compacting-on-demand-with-modelscompact) |
| `models.current` | function | Returns a handle for the chain's current model; called with empty parentheses | [Reading the current model with `models.current`](10-models.md#reading-the-current-model-with-modelscurrent) |
| `models.get(target, options?)` | function | Derive an immutable handle from a role name or handle without changing the chain | [Getting handles with `models.get`](10-models.md#getting-handles-with-modelsget) |
| `models.infer` | function | Runs one round on the chain's current model and returns the reply | [Running a round with `models.infer`](10-models.md#running-a-round-with-modelsinfer) |
| `models.infer (model, prompt)` | form | Runs one round on the given model handle, leaving the chain's current model as it is, and returns the reply | [Running a round with `models.infer`](10-models.md#running-a-round-with-modelsinfer) |
| `models.loop` | function | Freezes the current model and settings for this call, runs `messages` and appends records. The first round fixes the entry's tool list. Returns `nil` or a stop tool's accepted scalar | [Starting a conversation](11-conversations.md#starting-a-conversation) |
| `models.loop (model)` | form | Runs every round of the loop on the given model handle; returns `nil`, or the accepted scalar value of a `stop = true` adhoc tool | [Starting a conversation](11-conversations.md#starting-a-conversation) |
| `models.use(target, options?)` | function | Same as `models.get`, also selects the result for this chain after validation | [Selecting a role with `models.use`](10-models.md#selecting-a-role-with-modelsuse) |
| `models.get`, `models.use` | options | A role starts fresh. A handle inherits omitted settings. Any reasoning choice replaces the inherited switch, level and budget together. `nil` means omitted | [Deriving a handle](10-models.md#deriving-a-handle) |
| `effort` | model option | Exact active level, `lowest` or `highest`. `max` is literal. Normally requests thinking on | [Choosing effort for one review](10-models.md#choosing-effort-for-one-review) |
| `max_tokens` | model option | Per-call generation cap, 1 to 4294967295 tokens within deployment limits, including reasoning where counted | [Sampling options on `models.use`](10-models.md#sampling-options-on-modelsuse) |
| `temperature` | model option | Finite number from 0.0 to 2.0 within deployment limits | [Sampling options on `models.use`](10-models.md#sampling-options-on-modelsuse) |
| `thinking` | model option | `true` for on, `false` for off, or `"default"` alone among reasoning choices to restore the role requirement or provider default | [Deriving a handle](10-models.md#deriving-a-handle) |
| `thinking_budget` | model option | Positive whole number of native reasoning tokens within `budget_range`. Combine with effort only where independently supported | [Choosing a thinking budget](10-models.md#choosing-a-thinking-budget) |
| `next` | function | Steps through keys in the same fixed order as `pairs`; refuses a table with a key of another type and a weak table, also one with a `__pairs` | [Deterministic table iteration](05-lua-environment.md#deterministic-table-iteration) |
| `os` | not loaded | Never loaded; no `os.time`, `os.clock`, `os.getenv`, or `os.execute` | [The sandbox](05-lua-environment.md#the-sandbox) |
| `package` | not loaded | Never loaded; no `package.path`, `package.loaded`, or search paths | [The sandbox](05-lua-environment.md#the-sandbox) |
| `pairs` | function | Visits boolean, number, and string keys in a fixed sorted order on every run; refuses a table with a key of another type and a weak table, unless a `__pairs` takes over | [Deterministic table iteration](05-lua-environment.md#deterministic-table-iteration) |
| `pairs(messages)` | method | Visits each record in order with its 1-based position | [Reading records](11-conversations.md#reading-records) |
| `pcall` | function | Catches errors, suspending calls included; Engine failures arrive as error values | [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors) |
| `pack.name` | field | The Pack's Pack id as a string | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `pack.required` | field | `true` when the Pack is declared under `uses:`; always `false` for the adhoc Pack | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `pack.tools` | field | Fresh array of the Pack's Tool objects in tool id order | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `print` | removed | Reads nil; `log` is the output path instead | [The sandbox](05-lua-environment.md#the-sandbox) |
| `prompt` | global | Table holding `prompt.section` and `prompt.section_or` | [Reading sections with `prompt.section` and `prompt.section_or`](03-blocks-and-prose.md#reading-sections-with-promptsection-and-promptsection_or) |
| `prompt.section` | function | Returns a section's own raw Markdown body; raises when the path misses | [Reading sections with `prompt.section` and `prompt.section_or`](03-blocks-and-prose.md#reading-sections-with-promptsection-and-promptsection_or) |
| `prompt.section (path, selector, n)` | form | Returns one block of the section, such as a list or a fenced template, picked by a selector and an optional index; raises on a miss | [Reading sections with `prompt.section` and `prompt.section_or`](03-blocks-and-prose.md#reading-sections-with-promptsection-and-promptsection_or) |
| `prompt.section_or` | function | The same read as `prompt.section`, in both forms; returns `nil` when the section or the block is not there | [Reading sections with `prompt.section` and `prompt.section_or`](03-blocks-and-prose.md#reading-sections-with-promptsection-and-promptsection_or) |
| `prose` | global | Read-only pending prose above the block, placeholders rendered | [Pending prose and the `prose` global](03-blocks-and-prose.md#pending-prose-and-the-prose-global) |
| `rag` | Pack prelude | Sealed table from `uses: [rag]`. Indexes are shared across the run | [Searching collected sources](12-tools.md#searching-collected-sources) |
| `rag.add(name, text [, meta])` | function | Optional `id`, `url`, `title`. Returns `{id, queued = true, seq}`. An explicit ID replaces that document | [Finding evidence](13-web-fetch-and-search.md#finding-evidence-in-a-fetched-page) |
| `rag.clear(name)` | function | Queue removal of all documents, retaining settings and counters. Returns `{queued = true, seq}` | [Rebuilding named indexes](04-how-a-prompt-runs.md#rebuilding-named-indexes) |
| `rag.context(name, question [, opts])` | function | Query options plus `max_chars` (4000). Returns merged text including separators within budget, or `""` for no hits | [Calling and offering search](12-tools.md#calling-and-offering-search) |
| `rag.create(name [, opts])` | function | `method` defaults to `"hybrid"`, `chunk_chars` to 900 and `overlap` to 150. Returns `{name}` | [Picking a search method](12-tools.md#picking-a-search-method) |
| `rag.query(name, question [, opts])` | function | `top_k` defaults to 5. Exact `id` and `url` filters intersect. Returns a ranked list of hits or an empty list | [Searching collected sources](12-tools.md#searching-collected-sources) |
| `rag.remove(name, id)` | function | Queue removal of one ID, even when absent. Returns `{queued = true, seq}` | [Rebuilding named indexes](04-how-a-prompt-runs.md#rebuilding-named-indexes) |
| `rawequal` | removed | Reads nil; no raw table access | [The sandbox](05-lua-environment.md#the-sandbox) |
| `rawget` | removed | Reads nil; no raw table access | [The sandbox](05-lua-environment.md#the-sandbox) |
| `rawlen` | removed | Reads nil; no raw table access | [The sandbox](05-lua-environment.md#the-sandbox) |
| `rawset` | removed | Reads nil; no raw table access | [The sandbox](05-lua-environment.md#the-sandbox) |
| `record.content` | field | Record's text, or a non-empty array of content parts | [Message records](11-conversations.md#message-records) |
| `record.meta` | field | Record's metadata, any JSON data up to 8192 bytes, never sent to the model; `nil` when absent | [Record metadata with `meta`](11-conversations.md#record-metadata-with-meta) |
| `record.role` | field | Message role: `system`, `user`, `assistant`, or `tool` | [Message records](11-conversations.md#message-records) |
| `record.tool_call_id` | field | On a `tool` record, the id of the call it answers | [Message records](11-conversations.md#message-records) |
| `record.tool_calls` | field | Assistant's tool calls, each with `id`, `name`, and `arguments` | [Message records](11-conversations.md#message-records) |
| `require` | function | Loads the Lua of the section a path from the top names, as a library; replaces stock Lua `require` | [Sharing code with `require`](03-blocks-and-prose.md#sharing-code-with-require) |
| `result.exhausted` | field | `true` only when the arm's `models.loop` hits the round cap | [Reading the results](14-fanout.md#reading-the-results) |
| `result.item` | field | The member the arm runs on, keeping its Lua type | [Reading the results](14-fanout.md#reading-the-results) |
| `result.ok` | field | `true` when the arm completes normally, `false` at the round cap | [Reading the results](14-fanout.md#reading-the-results) |
| `result.text` | field | Arm's text or `''`; a capped arm gets the `UNKNOWN` exhausted stub | [Reading the results](14-fanout.md#reading-the-results) |
| `select` | function | `select(n, ...)` as in standard Lua 5.5 | [The sandbox](05-lua-environment.md#the-sandbox) |
| `setfenv` | removed | Reads nil; no function environments | [The sandbox](05-lua-environment.md#the-sandbox) |
| `setmetatable` | function | Sets a metatable; refuses finalizers and weak globals | [The sandbox](05-lua-environment.md#the-sandbox) |
| `status.blocked` | field | What the task waits on: `chat`, `tool_call`, `store`, `tasks`, `inbox`, `call`, `queued`; `call` for a `call` or an `execute`; `inbox` also while the task is idle after `tasks.reply` | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.depth` | field | The task chain's `call` depth, `1` when spawned from the main walk | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.note` | field | The task's latest progress note from `tasks.note` | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.ok` | field | `true` or `false` once the task ends, `nil` while it runs | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.section` | field | The section the live task is in now | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.state` | field | Task state: `running`, `done`, `canceled`, or `abandoned` | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.target` | field | Section name the task's chain starts at, without `#` marks | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.tasks` | field | Id strings of its own live tasks, in spawn order | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `status.turns` | field | Count of finished model rounds | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `store` | global | Table of store operations, present in every Lua block | [What the store is](09-the-store.md#what-the-store-is) |
| `store.append` | function | Adds text to a file's end, creating it if absent; returns `nil` | [Writing and reading files](09-the-store.md#writing-and-reading-files) |
| `store.delete` | function | Removes a file or empty directory; returns `nil`, even when absent | [Editing, deleting, and checking files](09-the-store.md#editing-deleting-and-checking-files) |
| `store.exists` | function | Returns whether anything exists at a path | [Editing, deleting, and checking files](09-the-store.md#editing-deleting-and-checking-files) |
| `store.glob` | function | Returns a sorted array of store paths matching a wildcard pattern | [Finding files with `store.glob`](09-the-store.md#finding-files-with-storeglob) |
| `store.read` | function | Returns a file's text, or lines `start` through `end` | [Writing and reading files](09-the-store.md#writing-and-reading-files) |
| `store.read_numbered` | function | Returns a file's lines as `N\| text`, optionally a line range | [Reading line ranges and numbered lines](09-the-store.md#reading-line-ranges-and-numbered-lines) |
| `store.str_replace` | function | Replaces the single anchor `old` with `new` and returns `nil` | [Editing, deleting, and checking files](09-the-store.md#editing-deleting-and-checking-files) |
| `store.write` | function | Creates or replaces a file with a text string and returns `nil` | [Writing and reading files](09-the-store.md#writing-and-reading-files) |
| `string` | global | Standard `string` library, including method calls such as `s:match` | [The sandbox](05-lua-environment.md#the-sandbox) |
| `string.format` | function | Builds text from a format string; `%s` gives a table or a function as its name alone, and `%p` raises | [The `string` library](05-lua-environment.md#the-string-library) |
| `sys` | global | Read-only table of run facts | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `sys.id` | field | Current section entry id, such as `0.0` in the first section the run enters | [Section entry ids](05-lua-environment.md#section-entry-ids) |
| `sys.index` | field | An arm's 1-based position in collection order, or a task's `index` seed, across every section of the task chain | [What an arm sees](14-fanout.md#what-an-arm-sees) |
| `sys.model` | field | Name part of the current model's id after the entry's first tool call, updated by `models.use` | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `sys.section_count` | field | Number of top-level sections in the prompt the section belongs to, counting a preamble that holds a `lua` fence | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `sys.section_name` | field | Running section's name; the empty string in the preamble | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `sys.taskid` | field | Nearest enclosing task's id, `'0'` on the main walk | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `sys.when` | field | Run start instant as an RFC 3339 UTC string | [Run facts in `sys`](05-lua-environment.md#run-facts-in-sys) |
| `table` | global | Standard `table` library, as in Lua 5.5 | [The sandbox](05-lua-environment.md#the-sandbox) |
| `table.concat` | function | Joins strings, numbers, and `__tostring` values with a separator | [The sandbox](05-lua-environment.md#the-sandbox) |
| `table.sort` | function | Sorts a list in place with a stable sort; a failed sort leaves the list as it was | [Sorting with `table.sort`](05-lua-environment.md#sorting-with-tablesort) |
| `tasks` | global | Table holding every task function, `fanout` included | [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) |
| `tasks.cancel` | function | Ends a task the caller owns and returns nothing | [Canceling and listing tasks](15-tasks.md#canceling-and-listing-tasks) |
| `tasks.concurrency` | function | Sets or reads the chain's concurrency limit, returning the effective limit | [Concurrency and the admission window](14-fanout.md#concurrency-and-the-admission-window) |
| `tasks.fanout` | function | Runs a worker section once per member, results in collection order | [Fanout in one call](14-fanout.md#fanout-in-one-call) |
| `tasks.fanout (model, worker, collection)` | form | Runs every arm on the given model handle, results in collection order; the caller's own model is unchanged | [Running arms on a model](14-fanout.md#running-arms-on-a-model) |
| `tasks.join` | function | Waits for every task to end or reply; returns `{ task, ok, result }` entries, then `timed_out` | [Waiting with `tasks.join_any` and `tasks.join`](15-tasks.md#waiting-with-tasksjoin_any-and-tasksjoin) |
| `tasks.join_any` | function | Waits for the first task to end or reply; returns handle, `ok`, result | [Waiting with `tasks.join_any` and `tasks.join`](15-tasks.md#waiting-with-tasksjoin_any-and-tasksjoin) |
| `tasks.join_any (timeout)` | option | Wait limit in seconds, also on `tasks.join`; never cancels tasks | [Time limits on waits](15-tasks.md#time-limits-on-waits) |
| `tasks.note` | function | Publishes the caller's own task's latest progress note | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `tasks.pending` | function | Lists the caller's live task handles in spawn order; takes no arguments | [Canceling and listing tasks](15-tasks.md#canceling-and-listing-tasks) |
| `tasks.ready` | function | Checks without waiting whether a task has ended or holds a reply no wait has taken | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `tasks.receive` | function | Waits for the next message in the inbox of the main chain or, inside a task, of that task, and returns its text as sent, oldest first; on the main chain, the operator's next message, and in a task, its owner's; takes no arguments | [Asking the operator](05-lua-environment.md#asking-the-operator) |
| `tasks.reply` | function | Hands the task's owner a result and stays open, then returns the owner's next message; raises on the main chain | [Answering with `tasks.reply`](15-tasks.md#answering-with-tasksreply) |
| `tasks.send` | function | Queues text in the inbox of a task the caller owns and returns `true`, or `false` once the task has ended | [Sending with `tasks.send`](15-tasks.md#sending-with-taskssend) |
| `tasks.spawn` | function | Starts a section as a task, returns handle `{ task = id }` at once | [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) |
| `tasks.spawn (args)` | option | Table of named fields or a string that becomes the task's `args`, a string as `args.text` | [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) |
| `tasks.spawn (index)` | option | Integer of 0 or more that becomes the task's `sys.index` | [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) |
| `tasks.spawn (item)` | option | JSON data that becomes the task's read-only `item` and `{{ item }}` / `{{ item.key }}` seed | [Starting a task with `tasks.spawn`](15-tasks.md#starting-a-task-with-tasksspawn) |
| `tasks.status` | function | Returns a task's status as a plain table | [Checking on a task with `tasks.status`, `tasks.ready`, and `tasks.note`](15-tasks.md#checking-on-a-task-with-tasksstatus-tasksready-and-tasksnote) |
| `tonumber` | function | Turns a value such as a numeric string into a number | [The sandbox](05-lua-environment.md#the-sandbox) |
| `tool.description` | field | The tool's description: the catalog text, or an adhoc tool's `description` attr | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tool.id` | field | The tool's canonical tool id, such as `web/search` or `adhoc/grab` | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tool.model_only_call` | field | `true` when only a model may call the tool, so a script's `tools.call` refuses it; always `false` for an adhoc tool | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tool.pack` | field | Pack object of the Pack named by the tool id; the adhoc Pack for an adhoc tool | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tool.parameters` | field | Fresh table holding the tool's parameter schema, converted the way `json.decode` converts | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tool.stop` | field | `true` when `tools.adhoc` set `stop = true` on the tool; `false` on other adhoc tools and on every catalog tool | [Tool objects, Pack objects, and `tools.packs`](12-tools.md#tool-objects-pack-objects-and-toolspacks) |
| `tools` | global | Table holding every tool operation | [Tools, Packs, and the `uses:` key](12-tools.md#tools-packs-and-the-uses-key) |
| `tools.adhoc` | function | Defines an adhoc tool from `name`, `description`, and optional `parameters` and `stop` attrs and a function; validates arguments against `parameters` before invoking the handler; when `stop = true`, accepting a call in `models.loop` commits the batch and exits returning the handler's scalar value, while `(nil, reason)` or `(false, reason)` sends `reason` and keeps looping; returns its Tool object and does not offer it | [Adhoc tools with `tools.adhoc`](12-tools.md#adhoc-tools-with-toolsadhoc) |
| `tools.call` | function | Calls a tool from Lua by tool id or Tool object and returns its output | [Calling tools from Lua and counting calls](12-tools.md#calling-tools-from-lua-and-counting-calls) |
| `tools.get` | function | Reads one Tool object by tool id, a catalog tool's or `adhoc/<name>`, or `nil` | [Finding a tool with `tools.get`](12-tools.md#finding-a-tool-with-toolsget) |
| `tools.offer` | function | Offers a tool or Pack by id or object, or an array of them, to the section entry's model; raises after the first loop round freezes the tool list | [Offering tools and Packs with `tools.offer`](12-tools.md#offering-tools-and-packs-with-toolsoffer) |
| `tools.offer_dynamic` | function | Records tools and Packs, in the forms `tools.offer` takes, in the section entry's Dynamic Set, which the model searches with `GetDynamicTools` and calls through `CallDynamicTool`; raises after the first loop round freezes the tool list | [The Dynamic Set with `tools.offer_dynamic`](12-tools.md#the-dynamic-set-with-toolsoffer_dynamic) |
| `tools.packs` | field | Read-only list of the section entry's Pack objects in name order, the adhoc Pack included, with `get` and `extras` | [Walking Packs with `tools.packs`](12-tools.md#walking-packs-with-toolspacks) |
| `tools.packs.extras` | function | Returns a fresh array of the usable Pack objects not declared under `uses:`, in name order, leaving out the adhoc Pack | [Extra Packs with `tools.packs.extras`](12-tools.md#extra-packs-with-toolspacksextras) |
| `tools.packs.get` | function | Reads one Pack object by Pack id, or `nil` when the run has no such Pack | [Finding a Pack with `tools.packs.get`](12-tools.md#finding-a-pack-with-toolspacksget) |
| `tools.stats` | field | Read-only call counts of the section entry, holding exactly `total`, `packs`, and `tools`; present from the entry's first tool call | [Calling tools from Lua and counting calls](12-tools.md#calling-tools-from-lua-and-counting-calls) |
| `tools.stats.packs` | field | Read-only call counts keyed by Pack id; `GetDynamicTools` calls and discovery refusals count under `dynamic` | [Counting calls with `tools.stats`](12-tools.md#counting-calls-with-toolsstats) |
| `tools.stats.tools` | field | Read-only call counts keyed by catalog or adhoc tool id | [Counting calls with `tools.stats`](12-tools.md#counting-calls-with-toolsstats) |
| `tools.stats.total` | field | Every tool call the section entry has made, counted at dispatch | [Counting calls with `tools.stats`](12-tools.md#counting-calls-with-toolsstats) |
| `tostring` | function | Turns a value such as a number into text; a table, a function, or a userdata becomes what its `__tostring` returns, or else its name alone, without a memory address | [Turning values into text](05-lua-environment.md#turning-values-into-text) |
| `type` | function | Returns a value's Lua type name, such as `'table'` | [The sandbox](05-lua-environment.md#the-sandbox) |
| `untrusted` | function | Wraps a string in the run's untrusted envelope and returns it | [Handing store text to a model with `untrusted`](09-the-store.md#handing-store-text-to-a-model-with-untrusted) |
| `urls` | global | Sealed read-only table of RFC 3986 URL functions installed in prompts that declare `uses: [urls]` | [The `urls` Pack prelude](12-tools.md#the-urls-pack-prelude) |
| `urls.canonical` | function | Canonicalizes an RFC 3986 URI or relative reference (syntax normalization, strips `#fragment`, default `http:80` and `https:443` ports, and `utm_*` plus 17 tracking parameters, and normalizes an empty `http` or `https` authority path to `/`); returns `string` or `nil, err` | [Normalizing, canonicalizing, and deduplicating URLs](12-tools.md#normalizing-canonicalizing-and-deduplicating-urls) |
| `urls.dedup` | function | Deduplicates a contiguous list of URL strings in first-seen order (`opts` boolean `canonicalize`, or `{ canonicalize = true, drop_invalid = false, public_only = false }`); returns `string[]` or `nil, err` | [Normalizing, canonicalizing, and deduplicating URLs](12-tools.md#normalizing-canonicalizing-and-deduplicating-urls) |
| `urls.is_public_web` | function | Checks without network I/O that `input` is an absolute `http` or `https` URL of at most 2,048 characters on default or `80`/`443` port with a multi-label public DNS domain, rejecting userinfo, IP literals, and reserved or internal domains; returns `true` or `false, err` | [Validating URLs and checking public web URLs](12-tools.md#validating-urls-and-checking-public-web-urls) |
| `urls.normalize` | function | Applies lossless RFC 3986 section 6.2.2 syntax-based normalization while keeping explicit ports; returns `string` or `nil, err` | [Normalizing, canonicalizing, and deduplicating URLs](12-tools.md#normalizing-canonicalizing-and-deduplicating-urls) |
| `urls.parse` | function | Parses an RFC 3986 URI or relative reference into a plain table (`scheme`, `username`, `password`, `host`, `port`, `path_absolute`, `segments`, `params`, `fragment`); returns `table` or `nil, err` | [Parsing and serializing URLs](12-tools.md#parsing-and-serializing-urls) |
| `urls.resolve` | function | Resolves an RFC 3986 relative or absolute reference `ref` against an absolute hierarchical `base` URI; returns `string` or `nil, err` | [Resolving relative URLs](12-tools.md#resolving-relative-urls) |
| `urls.serialize` | function | Serializes a plain URL parts table back into an RFC 3986 URI or relative reference with uppercase percent-encoding and automatic path shielding; raises on invalid fields | [Parsing and serializing URLs](12-tools.md#parsing-and-serializing-urls) |
| `urls.validate` | function | Checks whether `input` is a valid RFC 3986 URI or relative reference; returns `true` or `false, err` | [Validating URLs and checking public web URLs](12-tools.md#validating-urls-and-checking-public-web-urls) |
| `utf8` | global | Standard `utf8` library, as in Lua 5.5 | [The sandbox](05-lua-environment.md#the-sandbox) |
| `var` | global | Guarded table of JSON data that passes between sections | [Keeping state in `var`](05-lua-environment.md#keeping-state-in-var) |
| `warn` | removed | Reads nil; no Lua warnings | [The sandbox](05-lua-environment.md#the-sandbox) |
| `xpcall` | function | Like `pcall`, with a message handler that sees the failure first | [Raising and catching errors](05-lua-environment.md#raising-and-catching-errors) |

## Substitution forms

Each form goes in a section's prose and takes effect when a Lua block reads `prose`.

| Form | Inserts | Taught in |
|---|---|---|
| `\\` | A single literal `\` | [Escapes and literal braces](07-substitution.md#escapes-and-literal-braces) |
| `\{{` | A literal `{{`, without starting a placeholder | [Escapes and literal braces](07-substitution.md#escapes-and-literal-braces) |
| `\}}` | A literal `}}` | [Escapes and literal braces](07-substitution.md#escapes-and-literal-braces) |
| `{{ args }}` | The whole arguments object as compact JSON with its keys sorted | [Inserting arguments with `args`](07-substitution.md#inserting-arguments-with-args) |
| `{{ args.key }}` | One field of the arguments, at any depth, with a list or an object as compact JSON | [Inserting arguments with `args`](07-substitution.md#inserting-arguments-with-args) |
| `{{ item }}` | The item seeded into a fanout arm or a task, rendered by its type | [Inserting the fanout or task `item`](07-substitution.md#inserting-the-fanout-or-task-item) |
| `{{ item.key }}` | One field of a table item, at any depth, with a list or an object as compact JSON | [Inserting the fanout or task `item`](07-substitution.md#inserting-the-fanout-or-task-item) |
| `{{ name }}` | The whole value of the Lua global by that name in the section entry | [Inserting Lua globals by bare name](07-substitution.md#inserting-lua-globals-by-bare-name) |
| `{{ path }}` | A live value from the run, named by the trimmed path | [Placeholders in prose](07-substitution.md#placeholders-in-prose) |
| `{{ prose }}` | Rejected as recursive, so the `prose` read fails with substitution kind `Serialize` | [Substitution error kinds](07-substitution.md#substitution-error-kinds) |
| `{{ sys.key }}` | A field of `sys`, such as `sys.id` or `sys.when` | [Inserting `var` and `sys` values](07-substitution.md#inserting-var-and-sys-values) |
| `{{ var.key }}` | The current value of that field of `var` | [Inserting `var` and `sys` values](07-substitution.md#inserting-var-and-sys-values) |

## Pack tools

Each Pack tool comes from a Pack that you can declare under `uses:` by its Pack id (`bash`, `rag`, `std`, or `web`). Provided by gives the fully qualified name of the Pack that a Host's Plugin adds. The table leaves out Packs with no tools. `runvil/urls` installs the [`urls` Lua prelude](12-tools.md#the-urls-pack-prelude), `runvil/lexical` installs the [`lexical` Lua prelude](12-tools.md#the-lexical-pack-prelude), and the built-in Packs `subagents` and `user` have no tools. The `user` Pack marks a prompt that needs an operator (see [Asking the operator](05-lua-environment.md#asking-the-operator)).

| Tool | Provided by | Arguments | Returns | Taught in |
|---|---|---|---|---|
| `bash/shell` | `runvil/bash` | `command` (required); `working_directory` (default `/`); `block_until_ms` (default 30,000; 1 to 30,000, clamped); `description` (optional) | Trusted text with `Exit code: <N>` and combined `stdout` and `stderr` in a fenced block (cut in the middle past 20,000 characters) | [Running commands with the `bash` Pack](12-tools.md#running-commands-with-the-bash-pack) |
| `rag/add` | `runvil/rag` | `index`, `text` (2 MiB), optional `id`, `url` and `title` | `{id, queued = true, seq}` | [Finding evidence](13-web-fetch-and-search.md#finding-evidence-in-a-fetched-page) |
| `rag/clear` | `runvil/rag` | `index` | `{queued = true, seq}` | [Rebuilding named indexes](04-how-a-prompt-runs.md#rebuilding-named-indexes) |
| `rag/create` | `runvil/rag` | `index`, optional `method`, `chunk_chars` (1 to 4096) and `overlap` (0 to one less than `chunk_chars`) | `{name}` | [Picking a search method](12-tools.md#picking-a-search-method) |
| `rag/query` | `runvil/rag` | `index`, `query`, optional `top_k` (1 to 32), `id` and `url` | Ranked hits with `id`, optional `url` and `title`, `chunk`, `start_char`, `end_char`, `text` and `score` | [Calling and offering search](12-tools.md#calling-and-offering-search) |
| `rag/remove` | `runvil/rag` | `index`, `id` | `{queued = true, seq}` | [Rebuilding named indexes](04-how-a-prompt-runs.md#rebuilding-named-indexes) |
| `std/dir` | `runvil/std` | `target_directory` (required); `ignore_globs` (optional `string[]`) | Trusted breadth-first indented bullet tree up to 15,000 bytes, skipping `.git` | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/glob` | `runvil/std` | `glob_pattern` (required; `*` and `**`); `target_directory` (default `/`) | Trusted newline-joined matching paths in path order up to 15,000 bytes, or `No files matched.` | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/grep` | `runvil/std` | `pattern` (required; Rust regex); `path` (default `/`); `glob`; `output_mode` (`content`, `files_with_matches`, or `count`, default `content`); `-B`; `-A`; `-C`; `-i`; `type`; `head_limit` (`>= 0`, `0` = all); `offset` (default `0`); `multiline` (default `false`); `literal` (default `false`) | Trusted search output up to 15,000 bytes across at most 100,000 files (`<= 16 MiB` each) | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/read` | `runvil/std` | `path` (required); `offset` (`1` is first line, `0` reads as `1`, negative from end); `limit` (`>= 1`) | Trusted file window (at most 100,000 raw characters, numbering every 10th line; `.pdf` converted to Markdown; `File is empty.` when empty) | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/replace` | `runvil/std` | `path` (required); `old_string` (required, non-empty); `new_string` (required, distinct from `old_string`); `replace_all` (default `false`) | Trusted replacement count (`Made N replacement(s).`) on UTF-8 files up to 16 MiB | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/rm` | `runvil/std` | `path` (required) | Trusted confirmation after deleting a file or link (refuses directories) | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `std/write` | `runvil/std` | `path` (required); `contents` (required, up to 16 MiB) | Trusted byte count (`Wrote N byte(s).`), creating parent directories | [File tools in the `std` Pack](12-tools.md#file-tools-in-the-std-pack) |
| `web/fetch` | `runvil/web` | `url` (required); `max_chars` (default 40,000; 1 to 40,000); `raw` (default `false`) | Untrusted text: a `url:`, `truncated:`, and `extraction:` header, a blank line, then the page | [Fetching a page](13-web-fetch-and-search.md#fetching-a-page) |
| `web/search` | `runvil/web` | `query` (required; 1 to 400 characters, not only whitespace); `count` (1 to 20, default 10); `freshness` (`pd`, `pw`, `pm`, or `py`); `country` (2 ASCII letters); `search_lang` (2 or 3 ASCII letters); `safesearch` (`off`, `moderate`, or `strict`); `include_domains` and `exclude_domains` (each defaults to empty, at most 20 multi-label ASCII hostnames) | Direct Brave Search returns untrusted compact JSON with `query` and `results`. Each hit includes `title`, `url`, `description` and `site_name`, with optional `age` and `extra_snippets` | [Searching the web](13-web-fetch-and-search.md#searching-the-web) |

## Limits and defaults

Each row gives a limit, its default, and who can change it, and the Pack tools table holds the Pack tool limits.

| Limit | Default | Set by | Taught in |
|---|---|---|---|
| invalid-argument retry cap | 3 consecutive invalid-argument rounds per tool per `models.loop` call; the 4th aborts with `tool_invalid_arguments` | fixed | [Invalid-argument retries and the retry cap](11-conversations.md#invalid-argument-retries-and-the-retry-cap) |
| `json` nesting limit | 127 levels of nested tables, arrays, and objects, on encode and decode | fixed | [Size and nesting limits](05-lua-environment.md#size-and-nesting-limits) |
| `var` nesting limit | 127 levels of nested tables, with `var` itself as the first, however the tables were written | fixed | [When `var` rejects a write](05-lua-environment.md#when-var-rejects-a-write) |
| `json.decode` input cap | 8,388,608 bytes per `json.decode` or `json.decode_lines` call | fixed | [Size and nesting limits](05-lua-environment.md#size-and-nesting-limits) |
| `json.encode` key limit | 100,000 keys that are not numbers or booleans on one path, per `json.encode` or `json.encode_lines` call | fixed | [Size and nesting limits](05-lua-environment.md#size-and-nesting-limits) |
| `json.encode` size budget | One eighth of `lua_memory_bytes` in values and `lua_memory_bytes` in bytes of text per `json.encode`, `json.encode_lines`, `var` write, or [table that becomes data](05-lua-environment.md#tables-that-become-data), so 8,388,608 values and 67,108,864 bytes by default | Harness, through `lua_memory_bytes` | [Size and nesting limits](05-lua-environment.md#size-and-nesting-limits) |
| log byte quota | 256 bytes per allowed `log` event, 262,144 bytes by default | Harness | [Logging and lifecycle reports](05-lua-environment.md#logging-and-lifecycle-reports) |
| log message limit | 256 Unicode characters | fixed | [Logging and lifecycle reports](05-lua-environment.md#logging-and-lifecycle-reports) |
| `lua_log_events` | 1024 `log` events per section VM | Harness | [Lua memory and log quotas](16-limits-and-errors.md#lua-memory-and-log-quotas) |
| `lua_memory_bytes` | 64 MiB per section VM | Harness | [Lua memory and log quotas](16-limits-and-errors.md#lua-memory-and-log-quotas) |
| `max_concurrency` | 8 tasks at once | Harness | [Run limits and their defaults](16-limits-and-errors.md#run-limits-and-their-defaults) |
| `max_idle_tasks` | 8 tasks idle after `tasks.reply` across the run; one more reply closes the task idle longest that owns no live task, or else the one idle longest | Harness | [Run limits and their defaults](16-limits-and-errors.md#run-limits-and-their-defaults) |
| `max_response_bytes` | 16 MiB per model reply | inference client | [Run limits and their defaults](16-limits-and-errors.md#run-limits-and-their-defaults) |
| `max_tool_iterations` | 24 model rounds per loop call unless the Harness sets another | frontmatter | [Run limits and their defaults](16-limits-and-errors.md#run-limits-and-their-defaults) |
| output reserve | Shared window: full explicit or required cap, otherwise an estimate. Independent window: zero. Apply any input cap afterward | deployment and handle | [The output reserve](11-conversations.md#the-output-reserve) |
| `receive_timeout` | 120 seconds per wait for the next part of a model reply; 300 seconds in Runvil Agent | inference client | [Run limits and their defaults](16-limits-and-errors.md#run-limits-and-their-defaults) |
| recursion depth cap | 8 nested levels, counting each `call`, `execute`, task, and fanout arm | fixed | [The recursion depth cap](08-jump-and-call.md#the-recursion-depth-cap) |
| `tools.offer` array length | 100,000 entries per `tools.offer` or `tools.offer_dynamic` call | fixed | [Errors from `tools.offer`](12-tools.md#errors-from-toolsoffer) |

## Parse error kinds

Each parse failure has one parse error kind, the four fence rules say what a `Fence` failure can break, and the location fields say which prompt failed and where.

| Name | Type | Meaning | Taught in |
| --- | --- | --- | --- |
| `Closer` | fence rule | a closing line after an exact `lua` opener that is not exactly three backticks | [Exact fence rules and fence errors](03-blocks-and-prose.md#exact-fence-rules-and-fence-errors) |
| `column` | location field | the 1-based column where the mistake starts, read with the line | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `end column` | location field | the 1-based column just past where the mistake ends, read with the end line | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `end line` | location field | the 1-based line where the mistake ends, the next line for a mistake that covers a whole line | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `Fence` | parse error kind | a `lua` fence left open, or a break of the Label, Opener, Closer, or Lookalike rule | [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds) |
| `file` | location field | the prompt's file, as the Host names it | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `Frontmatter` | parse error kind | frontmatter missing, unclosed, or not valid YAML, or a key or value the contract rejects | [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds) |
| `Internal` | parse error kind | the parser fails through no fault of the prompt, such as a Lua compiler that cannot start | [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds) |
| `Label` | fence rule | a fence label that starts with `lua` in any letter case but is not exactly `lua` | [Exact fence rules and fence errors](03-blocks-and-prose.md#exact-fence-rules-and-fence-errors) |
| `line` | location field | the 1-based line in the prompt file as written, where the mistake starts | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `Lookalike` | fence rule | a line outside every fence that looks like a `lua` opening line | [Exact fence rules and fence errors](03-blocks-and-prose.md#exact-fence-rules-and-fence-errors) |
| `Lua` | parse error kind | a Lua block that does not compile because of a syntax error | [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds) |
| `name` | location field | the prompt's frontmatter `name`, on a `Structure`, `Fence`, or `Lua` failure after the frontmatter | [Where an error points](16-limits-and-errors.md#where-an-error-points) |
| `Opener` | fence rule | a `lua` fence whose opening line is not exactly three backticks then `lua` | [Exact fence rules and fence errors](03-blocks-and-prose.md#exact-fence-rules-and-fence-errors) |
| `Structure` | parse error kind | an invalid heading tree: a heading that skips a level, an empty heading, or two sibling sections with one name | [Parse errors and their kinds](16-limits-and-errors.md#parse-errors-and-their-kinds) |

## Run error codes

A run that does not complete ends with exactly one error, named by its code: a snake_case tag such as `lua_runtime`, which a caught error value holds as `err.code`. The hundreds of each code's number give its family. A failed run's message is its error's located message, which ends with where the failure happened when it has a location, such as ` (at {file}:{line})` (see [Where an error points](16-limits-and-errors.md#where-an-error-points)).

| Family | Codes | Meaning | Taught in |
| --- | --- | --- | --- |
| Parse codes (1xx) | `frontmatter_invalid`, `structure_invalid`, `fence_invalid`, `unsupported_version`, `invalid_value` | the frontmatter, the body's structure, or a `lua` fence fails to parse; the `runvil:` key is missing, which is `structure_invalid`, or declares a major version other than `0`, which is `unsupported_version`; or a value such as an id, a tag, or a setting is missing or fails to validate, which is `invalid_value` | [Parse codes](16-limits-and-errors.md#parse-codes) |
| Lua codes (2xx) | `lua_runtime`, `lua_compile`, `lua_quota`, `call_depth_exceeded`, `substitution` | an uncaught runtime error, running past the memory ceiling, a block that returns a table, or a Pack prelude that cannot install, all `lua_runtime`; a Lua block that does not compile; a block that runs out its `log` event or byte quota; a `call`, `execute`, `tasks.spawn`, or `tasks.fanout` arm that nests past the call depth cap; or a failed `{{ }}` placeholder | [Lua codes](16-limits-and-errors.md#lua-codes) |
| Task codes (3xx) | `tasks_live`, `task_not_owned`, `task_consumed`, `task_canceled` | a chain ends while a task it spawned is still running and not idle, a task operation names a task its chain does not own, a wait names a result already delivered, or a canceled task's error value is raised again after a wait delivers it | [Task codes](16-limits-and-errors.md#task-codes) |
| Model codes (4xx) | `context_overflow`, `rate_limited`, `quota_exhausted`, `overloaded`, `refused`, `timeout`, `transport`, `server_error`, `rejected`, `malformed_response`, `empty_reply`, `unavailable`, `invalid_parts`, `context_exhausted`, `model_required` | a model call fails at the transport, backend, or decode layer, an empty reply goes uncaught, or the Harness cannot fetch the Host's list of models; a request overflows the model's context window and compaction leaves it over, which is `context_exhausted`; or a model round runs when the Host gave no model, which is `model_required` | [Model codes](16-limits-and-errors.md#model-codes) |
| Tool codes (5xx) | `tool_invalid_arguments`, `tool_backend`, `tool_transport`, `tool_other`, `out_of_scope_tool`, `unbound_tool`, `model_only_tool`, `tool_loop_exhausted`, `tool_schema_invalid`, `tool_sets_invalid` | a dispatched tool fails, an adhoc tool fails pre-call schema validation on a script `tools.call`, a tool exceeds the 3-retry consecutive invalid-argument cap in `models.loop` (`tool_invalid_arguments`), the model calls a tool outside its round's scope, a `tools.call` names an id that is neither a defined adhoc tool nor a catalog tool, a script's `tools.call` names a catalog tool marked `model_only_call`, or `models.loop` reaches its round cap; or a section entry's first loop round fails to freeze its tool sets because two tools share a wire name, a tool's wire name is invalid, or its parameter schema is not a JSON object, unless an adhoc tool in the same set shadows it, or because a render answer breaks the render rules, which is `tool_schema_invalid` for a bad wire name or parameter schema and `tool_sets_invalid` for a shared wire name or a broken render rule | [Tool codes](16-limits-and-errors.md#tool-codes) |
| Store codes (6xx) | `not_found`, `already_exists`, `not_a_directory`, `is_a_directory`, `directory_not_empty`, `not_utf8`, `invalid_path`, `invalid_range`, `anchor`, `permission_denied`, `approval_required`, `scope_ended`, `read_only`, `outside_root`, `root_protected`, `cross_mount`, `io`, `unsupported`, `conflict`, `backend`, `determinism` | an uncaught `store` failure, under the code of its failure; a claims conflict, which is `determinism` and ends the run even when a `pcall` surrounds the call; or the run's files refusing the run, a task, or a tool call, under the code of that failure | [Store codes](16-limits-and-errors.md#store-codes) |
| Run codes (7xx) | `requirements_unmet`, `canceled`, `internal`, `stalled`, `args_invalid` | the environment falls short of what the prompt needs or the Host's selected model is missing, both `requirements_unmet`; the Host cancels the run, which is `canceled`; an Engine invariant breaks, a fault in the Engine rather than the prompt, or the Harness has nothing to wait for while the run is still pending, which is `internal`; no chain can move while the main chain does not wait on its inbox and at least one task waits on its own inbox, which is `stalled`; or the run's arguments are not a JSON object, or do not match the prompt's `args:` declaration, or the arguments of an uncaught `execute` do not match the declaration of the prompt it names, which is `args_invalid` | [Run codes](16-limits-and-errors.md#run-codes) |
| Caller codes (8xx) | `recorder_failed`, `plugin_load_failed` | a recorder that refuses a write or a Plugin that does not load; a caller code never ends a run, so a prompt that raises an error value whose `code` names one ends the run with `internal`, keeping the message | [Caller codes](16-limits-and-errors.md#caller-codes) |

A `{{ }}` placeholder that fails names one of these substitution kinds in its message, and left uncaught it ends the run with `substitution`:

| Name | Type | Meaning | Taught in |
| --- | --- | --- | --- |
| `BadPath` | substitution kind | `{{ var }}` or `{{ sys }}` written with no key | [Substitution error kinds](07-substitution.md#substitution-error-kinds) |
| `EmptySegment` | substitution kind | an empty or space-padded path segment, as in `{{ var. }}` or `{{ }}` | [Substitution error kinds](07-substitution.md#substitution-error-kinds) |
| `MissingKey` | substitution kind | an absent key under `var`, `sys`, `args`, `item`, or a global, as in `{{ sys.bogus }}`, or a path that continues past a scalar or aims at an array element | [Inserting `var` and `sys` values](07-substitution.md#inserting-var-and-sys-values) |
| `NilItem` | substitution kind | `{{ item }}` or `{{ item.key }}` where no item is seeded, such as in a walked section or a called chain | [Inserting the fanout or task `item`](07-substitution.md#inserting-the-fanout-or-task-item) |
| `NullValue` | substitution kind | a path that lands on JSON null, under every root except a bare `{{ item }}` | [Substitution error kinds](07-substitution.md#substitution-error-kinds) |
| `Serialize` | substitution kind | a bare global that is not JSON data, and `{{ prose }}` | [Inserting Lua globals by bare name](07-substitution.md#inserting-lua-globals-by-bare-name) |
| `Unclosed` | substitution kind | a `{{` with no `}}` anywhere later in the prose | [Substitution error kinds](07-substitution.md#substitution-error-kinds) |
| `UnknownNamespace` | substitution kind | a first segment, other than a root, whose global reads as nil, as in `{{ ghost }}` | [Inserting Lua globals by bare name](07-substitution.md#inserting-lua-globals-by-bare-name) |
