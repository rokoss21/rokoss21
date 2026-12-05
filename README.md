<img src="./assets/profile/hero-rokoss.webp" alt="Emil Rokossovskiy, AI Systems Architect. Agent Runtimes and Execution Control." width="1320">

I build compilers and runtimes that make the rules for AI agents explicit: what inputs they accept, what policies govern their work, and how engineers verify the result.

**[Try FACET](#try-facet)** · **[Explore IOSM CLI](https://github.com/rokoss21/iosm-cli)** · [Writing](https://rokoss21.com/) · [LinkedIn](https://www.linkedin.com/in/rokoss/)

## Selected work

<a href="https://github.com/rokoss21/facet-standard"><img src="./assets/profile/facet.png" alt="FACET: a contract language and Rust compiler for AI execution." width="1120"></a>

**FACET** defines typed inputs, context budgets, and execution policies. Its Rust compiler emits canonical JSON that downstream tools can compare and consume.

[Read the standard](https://github.com/rokoss21/facet-standard) · [Open the compiler](https://github.com/rokoss21/facet-compiler)

<a href="https://github.com/rokoss21/iosm-cli"><img src="./assets/profile/iosm.png" alt="IOSM CLI: scoped changes, quality gates, and checkpoints in your terminal." width="1120"></a>

**IOSM CLI** brings the IOSM method into the terminal: start from a baseline, scope the change, and verify it against quality gates. It includes checkpoints, MCP tools, and agent orchestration.

[Try the CLI](https://github.com/rokoss21/iosm-cli) · [Read the methodology](https://github.com/rokoss21/IOSM)

## Try FACET

Take a small contract with a typed runtime input. Build it to check the contract, then run it with a string value for `query`:

```bash
facet-fct build --input hello.facet
facet-fct run --input hello.facet --runtime-input hello.input.json --exec --format pretty
```

Now try `{"query":42}`. The input declares a string. Compare the result with the valid input to see how runtime input checking behaves. The build checks the contract; the run checks whether the supplied input fits it. The goal is predictable behavior at that boundary, not identical prose from every model.

[Quick start: copy both example files](https://github.com/rokoss21/facet-compiler#quick-start-2-minutes) · [Execution model](https://github.com/rokoss21/facet-compiler/blob/master/docs/15-execution-model.md)

## Behind the stack

<p>
<a href="https://github.com/rokoss21/facet-standard"><img src="./assets/profile/facet-standard.png" alt="FACET Standard: Typed execution contracts" width="48%"></a>
<a href="https://github.com/rokoss21/IOSM"><img src="./assets/profile/iosm-method.png" alt="IOSM: Reproducible system improvement" width="48%"></a><br>
<a href="https://github.com/rokoss21/swarm-iosm"><img src="./assets/profile/swarm-iosm.png" alt="Swarm-IOSM: Parallel agents for Claude Code" width="48%"></a>
<a href="https://github.com/rokoss21/astrovisor-mcp"><img src="./assets/profile/astrovisor-mcp.png" alt="AstroVisor MCP: Astrology API for AI clients" width="48%"></a>
</p>

<details>
<summary><strong>More integrations</strong></summary>

- [FACET MCP](https://github.com/rokoss21/FACET_mcp): the MCP integration layer for contract-based execution.
- [RMCP](https://github.com/rokoss21/rmcp-protocol): distributed coordination.
- [FACET FSSG](https://github.com/rokoss21/FACET-FSSG): a static-site generator built on canonical JSON.

</details>

## Get in touch

If you're building agents that change real systems, I'd like to compare notes on how you set boundaries, reproduce failures, and decide when a change is ready to ship. [Message me on LinkedIn](https://www.linkedin.com/in/rokoss/).
