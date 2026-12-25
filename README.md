<p align="center">
  <img src="assets/header.svg" alt="Esan Mohammad — Lead Software Engineer at Brevo. AI agents, code intelligence, developer platforms and frontend architecture." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/esanmohammad/"><img src="https://img.shields.io/badge/LinkedIn-esanmohammad-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:esankhan3@gmail.com"><img src="https://img.shields.io/badge/Email-esankhan3%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.npmjs.com/~esankhan3"><img src="https://img.shields.io/badge/npm-esankhan3-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm"></a>
</p>

I'm a Lead Software Engineer at **Brevo**, the CRM and marketing platform, based in Noida, India.
At work I build the visual, low-code editors marketers use to design their campaigns, the
micro-frontend architecture of a large web app, and AI tooling and code intelligence for our
engineering teams.

Outside the product, I build the tools that make engineers — and the AI agents working next to
them — faster: code search for agents, and pipelines that take a feature from a sentence to a
reviewed pull request.

## What I work on

- **Code intelligence for AI agents.** Hybrid semantic and exact search, call graphs, impact
  analysis and cross-repo links, served over MCP so coding agents can answer *where is this* and
  *what breaks if I change it* across every repository, not just the one that's open.
- **AI agent pipelines.** Multi-stage flows — clarify, plan, build, review, open the PR — that
  coordinate coding agents across repos and work with whichever model provider you bring.
- **Agent infrastructure.** Caching, sandboxes and cost controls for agent workloads, so they're
  cheaper, faster and safer to run.
- **Frontend architecture.** Micro-frontend platforms, shared data layers across independently
  deployed apps, low-code editors and large React upgrades.
- **Developer platforms.** Search and indexing infrastructure, observability, CI and release
  automation.

## Selected open source

<table>
<tr>
<td width="50%" valign="top">

### [code-search-mcp](https://github.com/esanmohammad/code-search-mcp)
MCP server for code search across all your repositories: semantic and exact search, call graphs,
impact analysis and cross-repo links for Claude Code, Cursor and other coding agents. Runs locally
or self-hosted for a team.

<sub>TypeScript · Zoekt · LanceDB · tree-sitter · MCP</sub><br>
<a href="https://www.npmjs.com/package/@esankhan3/code-search-mcp"><img src="https://img.shields.io/npm/v/@esankhan3/code-search-mcp?style=flat-square&label=npm&color=cb3837" alt="npm"></a>

</td>
<td width="50%" valign="top">

### [Anvil](https://github.com/esanmohammad/Anvil)
Provider-agnostic AI dev pipeline: clarify → plan → build → review → PR across your repos,
mixing LLM providers per stage with your own keys. No vendor lock-in.

<sub>TypeScript · multi-agent pipelines · Claude, OpenAI, Gemini</sub><br>
<a href="https://github.com/esanmohammad/Anvil/stargazers"><img src="https://img.shields.io/github/stars/esanmohammad/Anvil?style=flat-square&color=7aa2ff" alt="Stars"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [AgentCache](https://github.com/esanmohammad/AgentCache)
The cache built for agent workloads: one Go binary in front of OpenAI, Anthropic, Gemini and
Google ADK that cuts tokens, latency and spend on repetitive agent traffic — with a bounded
false-positive rate and no client changes.

<sub>Go · semantic + exact caching · streaming</sub>

</td>
<td width="50%" valign="top">

### [Hivemind](https://github.com/esanmohammad/swarm)
Describe a feature, get working, tested code. A CLI and live dashboard that orchestrate Claude
Code sub-agents through a staged pipeline, from requirements to passing tests.

<sub>TypeScript · React · WebSockets · Claude Code</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Nexus](https://github.com/esanmohammad/Nexus)
ZIP to live sandbox in seconds: isolated, shareable sandboxes with versioning, rollback and an MCP
tool, so an agent can deploy what it just built.

<sub>TypeScript · Docker · MCP</sub>

</td>
<td width="50%" valign="top">

### [federated-query](https://github.com/esanmohammad/Micro-Frontend-API-caching)
One cache for every micro-frontend: a drop-in RTK Query replacement that shares data, coalesces
requests and keeps invalidation consistent across independently deployed apps.

<sub>TypeScript · Redux Toolkit · Module Federation</sub>

</td>
</tr>
</table>

## Toolbox

**Languages** &nbsp; TypeScript · JavaScript · Go · C#<br>
**AI & agents** &nbsp; Claude Code · MCP servers · agent orchestration · Google ADK · embeddings & retrieval<br>
**Frontend** &nbsp; React · Next.js · micro-frontends · Redux Toolkit · Module Federation<br>
**Backend & infra** &nbsp; Node.js · GraphQL · WebSockets · Docker · GitHub Actions<br>
**Search & data** &nbsp; Zoekt · LanceDB · SQLite · tree-sitter<br>
**Observability** &nbsp; Grafana · Datadog · Sentry

## Right now

Growing **code-search-mcp** into the code-context layer for coding agents, and exploring how
agents can plan and ship changes that span many repositories safely.

<p align="center"><sub>Open to conversations about developer tooling, AI agents and code intelligence.</sub></p>
