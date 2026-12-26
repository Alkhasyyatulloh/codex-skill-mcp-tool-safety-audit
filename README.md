# MCP Tool Safety Audit Skill for ChatGPT/Codex

An MCP tool safety audit skill for ChatGPT/Codex that reviews MCP servers for permissions and data risks.

This MCP tool safety audit is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You are connecting MCP tools to an agent and do not know what they can read, write, or leak.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

An audit: tool inventory, permission map, data-flow notes, approval gates, and keep/remove verdicts.

## Install

To install this MCP tool safety audit: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (mcp servers and tools list; data the agent can access; actions that change state), then ask it to run the MCP tool safety audit workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Filesystem + browser MCP setup.

Output (shortened):

> Permission map, gated actions.

See `examples.md` for three worked examples.

## Guardrails

- Treat third-party MCP servers as untrusted code until reviewed.
- Least privilege: enable only tools the task needs.

## FAQ

**Is this MCP tool safety audit official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Remote Coding Agent Workflow Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-remote-coding-agent-workflow)
- [Daily Briefing Aggregator AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-daily-briefing-aggregator)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
