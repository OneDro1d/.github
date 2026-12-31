# OneDroid

**AI agents you can check and hold to account.**

The agents are free. The test is what we sell.

Take our agents as open-source kits, install them yourself, and do what you want with them. Every OneDroid agent is built
to keep three promises: your data stays yours, its work is checked before it is called done, and it answers to a named
person. You can install OneDroid Indie and the Dark Factory kits today. [OneDroid Exec](https://onedroid.ai/exec), an AI
chief of staff, comes next and is not out yet.

When somebody else has to trust your agent, [we test it](https://onedroid.ai/#agent-test) as a third party, whoever made
it: what was tested, what came out, and the evidence for each result. We never call an agent safe. We don't build or run
agents for customers.

The parts inside the agents are products of their own: [what's under the hood](https://onedroid.ai/#under-the-hood).

*OneDroid is unrelated to Android or to Android app projects that share the name.*

## OneDroid Indie, for developers

Your coding agent says it's done.

OneDroid Indie checks the claims it hands over against what the session recorded, and sends back the ones it can't back.

It is open source under the Apache-2.0 licence and installs without an account.

```sh
brew install --cask OneDro1d/tap/onedroid
# or, with Go 1.24 or newer:
go install github.com/OneDro1d/onedroid-indie/cmd/onedroid@latest
# then add its recording hooks to Claude Code:
onedroid init --claude
```

On Windows, run it in WSL. Code: [onedroid-indie](https://github.com/OneDro1d/onedroid-indie) · walkthrough: [docs.onedroid.ai/indie-walkthrough](https://docs.onedroid.ai/indie-walkthrough)

## OneDroid Evidence, for builders

OneDroid Evidence checks a claim against its evidence and answers in a signed record anyone can verify.

Send a claim and its evidence to the claim witness over MCP or REST: the answer is supported, not supported, or cannot witness, with a finding and a reason.

Anyone can verify a record offline. Public records: [onedroid.ai/evidence](https://onedroid.ai/evidence) · agent guide: [claim-witness.md](https://onedroid.ai/evidence/docs/claim-witness.md) · MCP: `https://evidence.onedroid.ai/mcp`

## Open source here

| Repository | What it is |
|---|---|
| [onedroid-indie](https://github.com/OneDro1d/onedroid-indie) | OneDroid Indie: a local recorder and claims checker for AI coding sessions |
| [onedroid-claims](https://github.com/OneDro1d/onedroid-claims) | The OneDroid verifiable claims standard: spec, checker, converters, synthetic examples |
| [onedroid-witness](https://github.com/OneDro1d/onedroid-witness) | The OneDroid witness service |
| [onedroid-evidence](https://github.com/OneDro1d/onedroid-evidence) | Published claims registers: run records and the site compiled from them |
| [argus-runner](https://github.com/OneDro1d/argus-runner) | OneDroid Argus open runner and tester CLI (MIT) |
| [dark-factory](https://github.com/OneDro1d/dark-factory) | The Dark Factory method: autonomous, governed, evidence-gated delivery |
| [onedroid-docs](https://github.com/OneDro1d/onedroid-docs) · [onedroid-blog](https://github.com/OneDro1d/onedroid-blog) | Source of docs.onedroid.ai and onedroid.ai/blog |

Also from OneDroid: [Synapse](https://synapse.onedroid.ai), a governed MCP gateway, and [Engram](https://onedroid.ai/engram), versioned memory for AI agents.

## Links

[Website](https://onedroid.ai) · [Docs](https://docs.onedroid.ai) · [Evidence](https://onedroid.ai/evidence) · [Blog](https://onedroid.ai/blog) · [Pricing](https://onedroid.ai/pricing) · [Privacy](https://onedroid.ai/privacy) · [Terms](https://onedroid.ai/terms) · [llms.txt](https://onedroid.ai/llms.txt) · michal@onedroid.ai
