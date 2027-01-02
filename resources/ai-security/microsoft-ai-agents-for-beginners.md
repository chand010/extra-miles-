# Microsoft AI Agents for Beginners

- **Original repository:** https://github.com/microsoft/ai-agents-for-beginners
- **Study guide:** https://github.com/microsoft/ai-agents-for-beginners/blob/main/STUDY_GUIDE.md
- **Changelog:** https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md
- **Publisher:** Microsoft
- **Type:** Free, open-source course with lessons, notebooks, code samples and supplementary material.
- **Category:** AI engineering, agentic systems, software development and AI security.
- **Level:** Beginner entry point → intermediate/advanced implementation.
- **Languages:** Python and .NET examples; many community-maintained translations, including Swahili.

## Why this belongs in Extra Mile

This is a substantial, maintained curriculum for understanding and building AI agents. The current course covers 18 lessons (numbered 00–18), from agent fundamentals to production deployment, local agents and agent security. It is more than a prompt-engineering tutorial: it teaches orchestration, tools, retrieval, evaluation, protocols, memory, observability and operational controls.

## What you can learn

| Lessons | Topics |
|---|---|
| 01–03 | Agent fundamentals, frameworks and design patterns |
| 04–06 | Tool use, agentic RAG, trust and safety |
| 07–09 | Planning, multi-agent workflows and metacognition |
| 10 | Production considerations |
| 11 | MCP, A2A and NLWeb protocols |
| 12–13 | Context engineering and agent memory |
| 14 | Microsoft Agent Framework and framework integration |
| 15 | Computer-use agents |
| 16 | Scalable deployment, routing, caching, evaluation and telemetry |
| 17 | Local agents with Foundry Local and Qwen |
| 18 | Securing agents, auditability and tamper-evident actions |

See the official [Study Guide](https://github.com/microsoft/ai-agents-for-beginners/blob/main/STUDY_GUIDE.md) for lesson prerequisites and learning paths. Course implementation and dependencies change; consult the [Changelog](https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md) before following older tutorials.

## Prerequisites and cost

- **Recommended:** Python fundamentals, Git, command-line use, APIs/JSON and basic LLM concepts.
- **Python:** The course setup currently specifies Python 3.12+ and Jupyter for the notebook path.
- **Cloud path:** Most main Python notebooks use Microsoft Agent Framework with a Microsoft Foundry project. Azure subscription/project access and model usage may incur costs. Check current Azure pricing and configure budgets before running cloud examples.
- **Local path:** Lesson 17 uses Foundry Local and Qwen. This avoids a cloud model endpoint for that path, but local model size and memory requirements still matter. On an 8 GB RAM, CPU-only machine, begin with small quantized models and minimal services; do not assume every notebook will run comfortably.
- **Alternative providers:** Some samples support OpenAI-compatible providers; follow the individual lesson's current setup notes rather than assuming every provider works with every lesson.
- **Important distinction:** Running a notebook agent in your Jupyter kernel does not by itself deploy a hosted agent.

## Recommended learning sequence

1. Complete Lessons 01–06 to build the vocabulary: agents, patterns, tools, RAG and trustworthy behavior.
2. Study Lessons 07–09 for planning, orchestration and multi-agent coordination.
3. Study Lesson 11 for MCP and A2A integration. Build one small local MCP server and client.
4. Study Lessons 12–13 for context boundaries and memory. Include privacy, retention and data minimization in your design.
5. Study Lesson 16 for production architecture: hosting, model routing, caching, evaluation gates, smoke tests and OpenTelemetry.
6. Study Lesson 17 selectively for local-first/private agents, respecting workstation memory limits.
7. Finish with Lesson 18 and apply its security concepts to every agent you build.

## Practical portfolio project: Local Security Research Assistant

Build a local-first assistant that helps organize public security advisories and your own lab notes. Keep it read-only initially.

**Milestones**
1. **Basic agent:** Ask questions about a small folder of Markdown notes.
2. **Tool use:** Add a read-only tool to retrieve a selected local note or public advisory metadata.
3. **RAG:** Index a small, curated set of advisories and retrieve supporting passages with source links.
4. **MCP:** Expose a narrowly scoped read-only notes/search tool over MCP.
5. **Multi-agent workflow:** Separate retrieval, technical summarization and evidence-checking roles; compare the output against a single-agent baseline.
6. **Security controls:** Treat retrieved documents as untrusted input, defend against prompt injection, restrict tool permissions, prevent arbitrary shell execution and require approval for any future write/action tool.
7. **Evaluation:** Create a fixed question set and measure citation accuracy, retrieval quality, hallucinations, latency and token/cost use.
8. **Operations:** Add structured logs and OpenTelemetry traces while excluding secrets and sensitive document contents.

**Deliverables:** architecture diagram, threat model, source-linked technical report, code, tests, evaluation results and a short demonstration.

## Security and engineering lessons to emphasize

- Prompt injection and untrusted retrieved content.
- Least privilege for tools, identities and filesystem access.
- Human approval for sensitive or irreversible actions.
- Secret handling and separation of credentials from prompts.
- Data privacy, retention and access control for agent memory.
- MCP server authentication, authorization and input validation.
- Evaluation, observability, audit logs and incident response.
- Supply-chain hygiene: pin dependencies, inspect releases and scan project dependencies.

## Official supporting resources

- [Course README and lesson map](https://github.com/microsoft/ai-agents-for-beginners)
- [Study Guide and learning paths](https://github.com/microsoft/ai-agents-for-beginners/blob/main/STUDY_GUIDE.md)
- [Course setup](https://github.com/microsoft/ai-agents-for-beginners/blob/main/00-course-setup/README.md)
- [Changelog](https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [Model Context Protocol documentation](https://modelcontextprotocol.io/)
- [Microsoft Agent Framework documentation](https://learn.microsoft.com/en-us/agent-framework/)

## Tags

AI agents, agentic AI, Python, .NET, Microsoft Agent Framework, Foundry, LangGraph, MCP, A2A, RAG, tool calling, multi-agent systems, context engineering, agent memory, computer use, local AI, Qwen, OpenTelemetry, AI security, prompt injection, production engineering.

**Maintenance note:** Use the upstream Study Guide and Changelog as the source of truth for lesson order, SDK versions, model availability and setup. This entry is a learning guide, not a mirror of Microsoft's course.
