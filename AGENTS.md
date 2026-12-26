# MCP Tool Safety Audit Skill for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

An MCP tool safety audit skill for ChatGPT/Codex that reviews MCP servers for permissions and data risks.

Use it when: You are connecting MCP tools to an agent and do not know what they can read, write, or leak.

It produces: An audit: tool inventory, permission map, data-flow notes, approval gates, and keep/remove verdicts.

## Agent instructions

When a request matches this skill, follow the MCP Tool Safety Audit Skill for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- MCP servers and tools list
- Data the agent can access
- Actions that change state

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Inventory every tool

Name, inputs, outputs, side effects; unknown tools stay disabled.

### 2. Map permissions

Read vs write vs delete vs send, per tool, in one table.

### 3. Trace data flow

Where inputs come from and where outputs go; flag exfiltration paths.

### 4. Gate the dangerous ones

Payments, sends, deletes, and account changes need human approval.

### 5. Verdict per server

Keep, restrict, or remove, with the reason recorded.

## Output format

An audit: tool inventory, permission map, data-flow notes, approval gates, and keep/remove verdicts.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: An audit: tool inventory, permission map, data-flow notes, approval gates, and keep/remove verdicts.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Treat third-party MCP servers as untrusted code until reviewed.
- Least privilege: enable only tools the task needs.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
