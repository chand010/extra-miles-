# OWASP AI Security Hands-on Playgrounds

- **Type:** Open-source intentionally vulnerable applications and progressive security labs
- **Topic:** LLM application security, agentic AI security, prompt injection, tool misuse, sensitive-data exposure, AI application threat modelling and defensive validation
- **Source:** OWASP Foundation
- **Difficulty:** Beginner-to-advanced depending on the lab
- **Cost:** Open-source projects; local setup requirements vary
- **Tags:** ai-security, llm-security, agentic-ai, prompt-injection, red-team, secure-ai, mcp-security, hands-on-labs

## Why this collection matters

These OWASP projects provide practical environments for learning how AI-enabled applications fail and how to defend them. They complement traditional web security labs by introducing model-specific and agent-specific trust boundaries, including retrieved content, tool calls, permissions, memory, and integrations.

## Recommended resources

### 1. OWASP AI Vulnerabilities Playground (AIVP)

- **URL:** https://owasp.org/projects/ai-vulnerabilities-playground
- **Type:** Progressive open-source hands-on lab platform
- **Focus:** Prompt injection, indirect injection, agentic exploitation, multi-turn manipulation, tool misuse and context-boundary attacks.
- **Why use it:** A broad challenge-based environment for testing AI/LLM weaknesses and observing defensive behavior. The OWASP project page describes approximately 55 labs.
- **Exercise:** Work through a prompt-injection or tool-misuse challenge. Record the attacker-controlled input, trust boundary crossed, observed impact, and the control that would prevent or constrain it.

### 2. OWASP Agentic AI GOAT

- **URL:** https://owasp.org/projects/agentic-ai-goat
- **Type:** Deliberately vulnerable agentic AI application and guided workshops
- **Focus:** Goal hijacking, identity and privilege abuse, prompt injection, excessive agency, MCP security, and web/database vulnerabilities reachable through agents.
- **Why use it:** Workshop mode offers guided exercises with objectives and hints; SecureShop provides a vulnerable multi-role agentic store for exploring realistic workflows. The project documentation says the default setup can run a local model through Ollama, avoiding a required paid AI API.
- **Exercise:** In a local lab, test how untrusted retrieved content attempts to redirect an agent. Observe which tools it can invoke, check whether authorization is enforced outside the model, and compare vulnerable and fixed behavior where supported.

### 3. OWASP DonkAI

- **URL:** https://owasp.org/projects/donkai
- **Type:** Local intentionally vulnerable AI-integrated web application
- **Focus:** OWASP LLM application risks, prompt injection, IDOR, SQL injection, hard-coded credentials and defensive controls.
- **Why use it:** It is designed as a deterministic playground and does not require a real LLM, making it useful for repeatable, budget-conscious practice.
- **Exercise:** Run it only in an isolated VM or container. Complete one challenge, trace the vulnerable application logic, then implement or document a corresponding server-side fix.

## Suggested learning sequence

1. Read the [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) to establish a current risk vocabulary.
2. Begin with DonkAI for deterministic application-level exercises.
3. Move to AIVP for a broader progression of AI and agent attack scenarios.
4. Use Agentic AI GOAT to investigate tool permissions, identity boundaries, indirect prompt injection and agent workflows.
5. Read the [OWASP GenAI Red Teaming Manual v1.0](https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/) and structure a controlled assessment with scope, test cases, evidence, impact, remediation and retesting.

## Prerequisites

- Basic HTTP, APIs, authentication and authorization concepts
- Familiarity with web application security and common vulnerabilities
- Basic Python or JavaScript is useful for inspecting application behavior
- For agent labs: basic understanding of LLMs, tools/function calling, retrieval-augmented generation (RAG), and model context protocols (MCP) is helpful

## Portfolio deliverable

Produce an **AI application security assessment** containing:

- System and trust-boundary diagram
- Assets, identities, tools and data flows
- Threat scenarios mapped to OWASP LLM or Agentic AI risks
- Reproducible lab evidence using synthetic data
- Impact and severity rationale
- Defensive changes such as least-privilege tool access, server-side authorization, input/output validation, isolation and logging
- Retest results and residual risks

Do not treat a model refusal as the only security control. Enforce authorization and sensitive operations in trusted application code.

## Safety and setup

- Use local, deliberately vulnerable instances and synthetic data.
- Keep labs isolated from personal accounts, production credentials and real customer information.
- Review container permissions, exposed ports, environment variables and tool credentials before starting.
- Never deploy intentionally vulnerable playgrounds to the public internet.
- Test only systems you own or have explicit permission to assess.

## Official references

- https://owasp.org/projects/ai-vulnerabilities-playground
- https://owasp.org/projects/agentic-ai-goat
- https://owasp.org/projects/donkai
- https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/

## Personal learning log

- **Status:** Not started
- **Started:** —
- **Completed:** —
- **Lab / challenge:** —
- **Findings and defensive lessons:** —
