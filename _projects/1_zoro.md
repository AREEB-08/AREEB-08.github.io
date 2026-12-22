---
layout: page
title: Zoro
description: Runtime integrity gateway for AI-agent (MCP) tools · ETHGlobal Mumbai
importance: 1
category: ai-systems
github: https://github.com/Nouman-wp/Zoro-MCPGuard
---

**Team project, ETHGlobal Mumbai (Nov 2026)** · TypeScript, Node.js, MCP SDK, Groq LLMs · [Live demo](https://zoro-mcp-guard.vercel.app/) · [GitHub](https://github.com/Nouman-wp/Zoro-MCPGuard)

**My role:** I owned the AI-agent and Model Context Protocol (MCP) side; my teammates built the blockchain and web parts.

AI agents trust the tool descriptions they read, and those can change silently. Zoro fingerprints every tool, holds back new or changed versions, and lets the agent use only audited ones.

- Each version is checked by **12 rules**, a **diff** against the last version and a **two-model LLM review**.
- The review also decodes hidden instructions (invisible Unicode, base64, Morse) to stop tool poisoning and data theft.
