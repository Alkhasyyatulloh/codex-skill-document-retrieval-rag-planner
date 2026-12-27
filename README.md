# Document Retrieval RAG Planner Skill for ChatGPT/Codex

A document retrieval RAG planner skill for ChatGPT/Codex that designs chunking, indexing, and cited answers over your documents.

This document retrieval RAG planner is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: Your documents hold the answers but keyword search and long prompts keep failing.

**Platform:** for ChatGPT/Codex  
**Tier:** Overpower (Overpower)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A RAG plan: ingestion rules, chunking strategy, retrieval settings, citation format, and eval set.

## Install

To install this document retrieval RAG planner: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (document types and volume; question types users ask; privacy constraints; latency and cost budget), then ask it to run the document retrieval RAG planner workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Thesis PDFs question assistant.

Output (shortened):

> Chunking, citations, eval set.

See `examples.md` for three worked examples.

## Guardrails

- Respect document licenses and access controls; retrieval must not leak restricted files.
- Never present retrieved text as verified fact without its source.

## FAQ

**Is this document retrieval RAG planner official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Browser MCP Automation Checklist Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-browser-mcp-automation-checklist)
- [Image Post Remix Brief Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-image-post-remix-brief)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
