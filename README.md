# Tenx MCP Agent Setup & AI Orchestration

This repository contains my complete work for the **TRP 1 – MCP Setup Challenge**.  
It demonstrates how I configured the **Tenx MCP Analysis server**, governed an AI coding agent using explicit rules, and iteratively evaluated how those rules affect agent behavior.

All documentation and artifacts are intentionally **consolidated into this single README** to make evaluation straightforward and transparent.

---

## 🎯 Challenge Objective

The objectives of this challenge were to:

- Configure and authenticate the **Tenx MCP Analysis server**
- Maintain an active MCP connection during AI agent interactions
- Design effective **AI agent governance rules** based on best practices
- Experiment with agent behavior and observe measurable changes
- Clearly document outcomes, challenges, and insights

Core question addressed:

> *Do I have the ability to intentionally orchestrate and guide an AI coding agent using MCP tools and behavioral rules?*

---

## 🛠 Environment & Tooling

- **IDE:** VS Code  
- **AI Tooling:** GitHub Copilot & GitHub Copilot Chat (Agent Mode)  
- **MCP Server:** Tenx Feedback Analytics MCP  
- **Operating System:** Windows  
- **Authentication:** GitHub OAuth  

---

## 📂 Project Structure

Although all documentation is consolidated into this README for ease of review, the project follows a clear and intentional structure:

tenx-mcp-agent-setup/
├── .github/
│ └── copilot-instructions.md # AI agent behavior rules (included below)
├── .vscode/
│ └── mcp.json # Tenx MCP server configuration
├── docs/
│ └── mcp-report.md # Activity report & insights (included below)
└── README.md # Consolidated documentation


The contents of `copilot-instructions.md` and `mcp-report.md` are fully reproduced in this README.

---

## 🔌 Tenx MCP Configuration Summary

The Tenx MCP Analysis server was configured using VS Code’s MCP integration with an HTTP transport.

Key characteristics of the setup:
- MCP runs non-invasively in the background
- AI agent interactions are logged automatically
- Logs capture intent clarity, context quality, turn count, and performance signals
- Authentication is handled via GitHub OAuth

Once started, the MCP server exposes analysis tools directly to the AI agent without disrupting normal workflow.

---

## 🧠 AI Agent Rules (copilot-instructions.md)

The following rules were used to control and guide the AI coding agent’s behavior.

### Agent Operating Rules

**Role & Intent**
- Act as a senior-level collaborative coding partner
- Optimize for clarity, correctness, and maintainability
- Do not prioritize speed over understanding

**Interaction Principles**
- Ask clarifying questions when requirements are ambiguous
- Explicitly state assumptions before proceeding
- Prefer small, verifiable steps over large changes
- Surface trade-offs and alternatives when relevant

**Reasoning & Planning**
Before writing code:
1. Restate the task in your own words  
2. Propose a concise execution plan  
3. Identify risks, unknowns, or assumptions  

Proceed only after alignment.

**Code Standards**
- Favor readability over cleverness
- Follow existing project conventions
- Add comments only where intent is non-obvious
- Avoid unnecessary abstractions or over-engineering

**Feedback Loop**
- Summarize what was done after completing a task
- Suggest one possible improvement or follow-up
- Flag potential future risks or issues

**Safety & Control**
- Do not modify files not explicitly mentioned
- Do not introduce new dependencies without approval
- Do not fabricate APIs, configurations, or behaviors

---

## 🧪 Experimentation & Iteration

During the challenge, I iteratively refined agent behavior by:

- Issuing prompts with varying levels of ambiguity
- Adjusting rules to enforce planning and clarification
- Observing changes in structure, verbosity, and correctness
- Ensuring MCP logging remained active across interactions
- Verifying that small rule changes produced meaningful behavioral shifts

---

## 📄 Activity Report (mcp-report.md)

### What I Did
- Configured VS Code with the Tenx MCP Analysis server
- Authenticated the MCP server via GitHub OAuth
- Created and iterated on AI agent governance rules
- Tested agent responses under different constraints
- Monitored behavior and logging consistency

---

### What Worked
- Enforcing a planning step significantly improved response quality
- Requiring assumption disclosure reduced incorrect outputs
- Limiting agent autonomy improved predictability and alignment
- Small, explicit rules had an outsized impact on behavior

---

### What Didn’t Work
- Overly strict verbosity control sometimes removed useful context
- Ambiguous prompts occasionally still required clarification
- Initial Git push failed due to Windows SSL/network issues

---

### Troubleshooting & Resolution
- Identified GitHub push failures as a local SSL/network problem
- Tested multiple remediation strategies
- Switched from HTTPS to SSH for Git operations
- Successfully pushed and maintained repository access

---

## 🔍 Key Insights Gained

- AI agent rules act as **behavioral contracts**, not simple instructions
- Explicit planning requirements outperform model switching
- Assumption disclosure is critical for reducing hallucinations
- MCP logging captures **interaction quality**, not just outputs
- Effective AI collaboration depends more on governance than tooling

---