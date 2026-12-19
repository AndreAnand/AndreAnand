## Hi, I'm Anand 👋

**AI Engineering Manager.** I take AI from a promising demo to a system a business can trust: it is connected safely to real data, it makes decisions you can explain, its outputs are measured, and it can be run by the team that inherits it.

My background is hands-on software engineering, test automation and CI/CD. Today I design and deliver LLM and agent systems, and the full-stack platforms around them. I care about the parts that decide whether AI works in production: guardrails, evaluation, observability, safe integration with existing tools, and clear ownership.

### 🚀 Featured projects

Two projects, two sides of the same discipline: **ClaimPilot** puts an LLM at the centre and proves it is safe; **enAbler** builds a full platform where the intelligence is decided in code and opened to AI assistants through MCP.

#### ClaimPilot: an LLM copilot, delivered like a customer engagement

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

#### enAbler: a concept-to-delivery platform, open to assistants through MCP

**[enAbler](https://github.com/AndreAnand/enabler-ai-platform)** follows an idea from capture to delivery and back to strategy, in one cycle that people and AI agents share: **Spark** evaluates ideas, **Forge** delivers them under policies, **Reflector** watches delivery health, **Enabler** closes the loop on OKRs and coaching. It is a full-stack product (React 19, Express 5, PostgreSQL), built with AI-assisted development and started with one command on synthetic data.

| What it shows | How |
|---|---|
| 🧠 Intelligence without an LLM at the core | Rule engine, linear-regression forecasts and DORA metrics, all tested; a model may only reword, with a fallback |
| 🔌 MCP as the integration layer | A read-only **MCP server** (9 tools, 1 prompt) gives Claude, Copilot or agents the same facts the UI shows; next, connectors that read GitHub, Jira and CI through their own MCP servers |
| 🛡️ Governed change for people and agents | Every change is a command checked by a policy engine (allow, deny, approve, escalate) and recorded in a provenance graph |
| 🧱 Production habits | Reproducible database (verified dumps, migrations, seed), 90 tests and 33 smoke checks in CI, design system, 7 ADRs, a roadmap of epics and stories |

**What hardening it found:** plain-text passwords written to the logs at login, the most at-risk teams hidden by a `|| 100` default, a forecast page that silently showed generated numbers because of a wrong API path, and a "refine" feature that never worked but displayed a fake success. Each fix is locked in by a test that failed first.

Read the **[product vision](https://github.com/AndreAnand/enabler-ai-platform/blob/main/docs/product-vision.md)** and the **[engineering manager's view](https://github.com/AndreAnand/enabler-ai-platform/blob/main/docs/engineering-manager-view.md)**.

| | ClaimPilot | enAbler |
|---|---|---|
| AI's role | LLM writes the note; code decides and guards | Code decides everything; an LLM is optional |
| MCP | Builds MCP servers over a legacy system, for its own agent | Serves an MCP server so any assistant can query the platform |
| Proof | Evals, red team, traces | Unit, API and protocol tests; smoke checks on the real schema |
| Shape | Six repositories, one engagement | One product: four modules, 55 screens |

### 🔬 Case study: running a full SDLC with Claude as the developer

**Earmark** (working name *PDF Listen*) is an Android app that reads PDF, EPUB and TXT books aloud, offline. The app is the vehicle; **the subject is the process**. I acted as **product owner and solution architect**, Claude (Anthropic) acted as the **expert developer**, and the question was: can one person run the whole lifecycle with an AI developer, from requirements to a Google Play release, and keep quality under control with evidence?

| | Me: product owner and solution architect | Claude: expert developer |
|---|---|---|
| Decide | Vision, requirements document, MoSCoW priorities, what is descoped (cloud sync, AI assistant) | Design options and trade-offs for each request |
| Shape | Architecture constraints: offline, Capacitor with native Android plugins, a **zero performance budget** for extras | Implementation: web reader, 4 native components, CI pipelines |
| Validate | Acceptance on a real phone after every release; go/no-go at each gate | Automated tests in CI: browser, Android emulators, simulations |
| Record | Backlog and milestones as GitHub issues | Release plan, test report, changelog, project journey |

**Lifecycle**

| Stage | What happened | Status |
|---|---|---|
| 1 · Requirements | Requirements document, priorities, explicit non-goals | ✅ |
| 2 · Build | 10 releases in short sprints, each ending with an installable APK and a test on the phone (about 36 hours of work to a feature-complete app) | ✅ |
| 3 · Release plan | Name and trademark check, Google Play compliance review, test strategy in 6 levels, 24 simulations, backlog as issues | ✅ |
| 4 · Test and simulation campaign | 55 browser tests; the real APK on Android 11, 12, 14 and 16 emulators with 7 user journeys and 12 simulated situations (app killed, phone call, deep sleep, no speech engine, rotation, huge fonts, airplane mode, 3,000 random taps) | 🔄 |
| 5 · Fix, beta, Google Play | Defect fixes, closed beta with 12+ testers for 14 days, staged rollout | ⏳ Gated on stage 4 sign-off |

**What the validation found.** Each layer caught what the others missed:
- **On the phone (me):** a silent Play button in 1.0 (a runtime missing from the build), buttons hidden by the landscape navigation bar, footnotes and running footers read aloud. Each was fixed before new features continued.
- **In CI and in the build (automated):** duplicate global names that stopped a script, a reading position saved at the wrong moment, and, by inspecting the packaged APK, an asset name that Android would have broken.
- **On emulators (automated):** PDFs **did not open at all** on stock Android 11 and 12, because the bundled PDF engine needed a newer WebView. The bug was invisible on my phone; it was fixed and is now guarded by a smoke test. The emulators also confirmed that the daily reminder is lost in deep sleep, and that there is no message when no speech engine is installed. Both are in the backlog for the fix sprint.

**What I take from it**
- **Specify outcomes and constraints, not code.** The performance budget and the explicit non-goals did more for scope control than any review.
- **The developer's own tests are not enough.** The serious defects came from independent checks: a real device, a device matrix, and inspecting the packaged APK.
- **Field feedback before features.** Every defect reported from the phone was fixed before the next feature.
- **Gate on evidence.** No Google Play work starts until the test report is signed off.

Repository: [pdf-listen-reader](https://github.com/AndreAnand/pdf-listen-reader) (private for now, walkthrough on request).

### 📘 Also: AI Engineering Playbook

**[ai-engineering-playbook](https://github.com/AndreAnand/ai-engineering-playbook)**: how I run AI engineering work, as reusable templates. Engagement brief, eval policy, model rollout checklist, connector security review, blameless postmortems, team operating model, hiring rubric and interview loop. Every template has a filled example from ClaimPilot, including the incidents.

For the delivery side of ClaimPilot (plan, team, cost per note, risks, decisions for leadership), read the **[engineering manager's view](https://github.com/AndreAnand/claimpilot-platform/blob/main/docs/engineering-manager-view.md)**.

### 🧰 Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6f42c1)
![LiteLLM](https://img.shields.io/badge/LiteLLM-222)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)

**AI systems:** agent design, MCP servers and integration, LLM gateways, guardrails, evaluation (DeepEval, Promptfoo), red-teaming, LLM observability<br/>
**Platforms:** full-stack product delivery (React, Node.js, PostgreSQL), rule engines and explainable analytics, DORA and delivery metrics<br/>
**Engineering:** test automation (Selenium, Playwright, Appium, Android emulators), CI/CD, legacy modernisation, product requirements and architecture reviews, AI-assisted delivery (product owner with an AI developer)

### 🧭 How I lead AI engineering

- **Risky decisions stay in code.** The model explains, but it doesn't decide anything that has to be right every time.
- **If it isn't measured, it isn't done.** Evals and safety metrics are written before the demo.
- **Least privilege by default.** Read-only access, curated tools, and nothing sensitive leaves the boundary.
- **Connect, don't replace.** Teams keep their tools; MCP and APIs bring AI to the data, under the same governance as people.
- **AI writes the code; people own the gates.** An AI developer moves fast, so requirements, acceptance and release decisions stay with a human, backed by evidence.
- **Build to hand over.** Decision records, runbooks and traces, so the customer's team can run it without me.

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/anandharaman/) · Based in France · Open to AI engineering leadership conversations
