## Hi, I'm Anand 👋

**AI Engineering Manager.** I take AI from a promising demo to a system a business can trust: it is connected safely to real data, it makes decisions you can explain, its outputs are measured, and it can be run by the team that inherits it.

My background is hands-on software engineering, test automation and CI/CD, and I now more into the design and delivery of LLM and agent systems. I care about the parts that decide whether AI works in production: guardrails, evaluation, observability and clear ownership.

### 🚀 Featured project: ClaimPilot

**[ClaimPilot](https://github.com/AndreAnand/claimpilot-platform)** is a claims-triage copilot for a fictional insurer, built end to end as a Forward Deployed Engineering engagement. It runs on synthetic data and needs no API key, so you can start it with one command.

| Stage | Repository | What it shows |
|---|---|---|
| 🧭 Discover | [claimpilot-discovery](https://github.com/AndreAnand/claimpilot-discovery) | Learning a legacy system from its documents and API, with evidence-backed findings |
| 🔌 Connect | [claimpilot-mcp](https://github.com/AndreAnand/claimpilot-mcp) | Read-only MCP servers, an anti-corruption layer, data minimisation, audit log |
| 🛠️ Build | [claimpilot-agent](https://github.com/AndreAnand/claimpilot-agent) | *Decide in code, write with the model, guard the output*: Claude via LiteLLM, prompt-injection defence |
| ✅ Prove | [claimpilot-evals](https://github.com/AndreAnand/claimpilot-evals) | Golden set from an independent oracle, safety metrics, red team with held-out attacks, CI gates |
| 📦 Run | [claimpilot-platform](https://github.com/AndreAnand/claimpilot-platform) | Docker Compose stack, architecture decision records, OpenTelemetry traces in Phoenix |
| 🏢 Customer | [claimpilot-legacy](https://github.com/AndreAnand/claimpilot-legacy) | The simulated legacy system, with planted security test cases |

**What the evals found:** the decision eval caught a rule-priority bug that sent only 73% of suspicious claims to the anti-fraud unit. The fix brought it to 100%. A prompt-injection detector scored 0% recall on attacks it had never seen, and was replaced with an allow-list design. Both findings are documented in the repos.

### 📘 Also: AI Engineering Playbook

**[ai-engineering-playbook](https://github.com/AndreAnand/ai-engineering-playbook)**: how I run AI engineering work, as reusable templates. Engagement brief, eval policy, model rollout checklist, connector security review, blameless postmortems, team operating model, hiring rubric and interview loop. Every template has a filled example from ClaimPilot, including the incidents.

For the delivery side of ClaimPilot (plan, team, cost per note, risks, decisions for leadership), read the **[engineering manager's view](https://github.com/AndreAnand/claimpilot-platform/blob/main/docs/engineering-manager-view.md)**.

### 🧰 Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6f42c1)
![LiteLLM](https://img.shields.io/badge/LiteLLM-222)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)

**AI systems:** agent design, MCP integration, LLM gateways, guardrails, evaluation (DeepEval, Promptfoo), red-teaming, LLM observability<br/>
**Engineering:** test automation (Selenium, Playwright, Appium), CI/CD, legacy modernisation, product requirements and architecture reviews

### 🧭 How I lead AI engineering

- **Risky decisions stay in code.** The model explains, but it doesn't decide anything that has to be right every time.
- **If it isn't measured, it isn't done.** Evals and safety metrics are written before the demo.
- **Least privilege by default.** Read-only access, curated tools, and nothing sensitive leaves the boundary.
- **Build to hand over.** Decision records, runbooks and traces, so the customer's team can run it without me.

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/anandharaman/) · Based in France · Open to AI engineering leadership conversations
