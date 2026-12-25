# Introduction

To run a collection of Markdown prompts in Agent, follow [Workspaces](language/18-workspaces.md). The example works with the CLI and shows how an MCP client can discover prompt names and run a prompt in the right collection.

Runvil starts from one premise: human intent is the source code, and everything downstream of it - plans, prompts, reports - is a build artifact. Source is versioned; artifacts are regenerated. Regeneration costs a run, not a reconstruction.

This ordering follows from scarcity. Human judgment is the scarce resource; model output is abundant. So models advise and compare, and humans decide. Every design decision in the product traces back to that ordering.

The runtime enforces the structural rules of your methodology even when a model runs short of context. A Host can also record a run in a journal and replay it from the recorded inputs and results.

## The moving parts

The Host is the application that runs your prompt. Runvil Agent is one Host. Embedding the Engine and Harness libraries in your own program makes it a Host too.

The Engine is a Rust library. It parses a Markdown prompt file and executes it as a program, and it emits an effect whenever the program needs a model reply, a Pack's render of the tools a section offers, a tool result, a timer, or a file. It gives you deterministic control flow, isolated sections, and Engine-controlled fan-out.

The Harness is the Rust library that runs the Engine. It performs the effects the Engine emits, sends model requests through the Host's inference broker and records the run through the recorder the Host supplies.

The Host selects a model for each role by endpoint and model name, such as `anthropic/claude-sonnet-4-6`. The broker connects directly to Anthropic, Gemini, OpenAI Chat Completions or another compatible server, including a local one. A prompt can ask for more reasoning on a single review, and the Engine checks that choice against the selected deployment.

The Host configures web access separately. The Web Plugin fetches pages directly and uses a Brave Search key supplied by the Host for searches.

## Which set is yours

If you write prompts, read [the Prompt Language set](language/index.md). It teaches the .md prompt language in full: what a prompt is, file structure, blocks and prose, how a prompt runs, the Lua environment, arguments, substitution, jump and call, the store, models, conversations, tools, web fetch and search, fanout, tasks, and limits and errors, with a quick reference at the end.

If you call a model from Rust, see [Rust Inference](reference/inference.md) for direct setup, request settings and tool follow-ups.

The standalone products have their own manuals: [Gateway](gateway/index.md) and [Workshop](workshop/index.md).

