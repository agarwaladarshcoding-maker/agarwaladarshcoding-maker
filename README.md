<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Adarsh Agarwala — backend and AI-agent infrastructure" src="./assets/header-dark.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/verified-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/verified-light.svg">
  <img alt="Self-verification status for this README" src="./assets/verified-dark.svg">
</picture>

[![verify README](https://github.com/agarwaladarshcoding-maker/agarwaladarshcoding-maker/actions/workflows/verify.yml/badge.svg)](https://github.com/agarwaladarshcoding-maker/agarwaladarshcoding-maker/actions/workflows/verify.yml)

I build **backend and AI-agent infrastructure**: gateways that decide which tool calls an agent may make,
model routing that survives a failing provider, and real-time servers. I like systems that check their own
output and publish the numbers, including the misses.

B.Tech CSDE at **IIIT Pune** (’29) · CGPA 9.38/10 · open to **backend and AI infrastructure internships**.

**Right now:** backend engineering and competitive programming, while learning machine learning.
On the ML side I have built retrieval with claim-level verification, a market-regime model for an execution
research paper, and [classical ML from scratch](https://github.com/agarwaladarshcoding-maker/ml-from-scratch) in NumPy.

🏅 3rd place, **Code Auditor** grand finale (Techfest, IIT Bombay × Kodin, 2026) · 1st place, first-year CP contest, IIIT Pune

---

### What I've built

| Project | What it does | Stack |
|---|---|---|
| [**ZeroScaler**](https://github.com/agarwaladarshcoding-maker/zeroscaler) (team of 4, top 8 at IIT Bombay × Zscaler) | Zero-trust security gateway for AI-agent tool calls over MCP. Live-model attack success went from 85/414 to 0/414, at 22–37 ms p50 per call. | `Python` `MCP` `Redis` `Docker` |
| **[Haqdaar](https://github.com/agarwaladarshcoding-maker/haqdaar-v3)** | Phone helpline for government schemes: talk in 5 Indian languages or press keys. Model routing with timeouts, failover and a spend cap. | `Python` `FastAPI` `Twilio` |
| **[Lockout](https://github.com/agarwaladarshcoding-maker/Lockout-website)** ([live](https://lockout-website-agarwaladarshcoding-8739s-projects.vercel.app)) | Real-time 1v1 Codeforces matches. One goroutine per match room, solves verified server-side, Kubernetes manifests. | `Go` `PostgreSQL` `Redis` `Kubernetes` |
| **[Lockout Bot](https://github.com/agarwaladarshcoding-maker/lockout-bot)** | The same game on Discord, with crash recovery and offline tests. | `Python` `asyncio` `SQLite` |
| **[Agent Pool](https://github.com/agarwaladarshcoding-maker/agent-pool)** | VS Code extension that runs coding-agent CLIs as a team, with provider health and quota checks. | `TypeScript` `React` |
| **[Verity](https://github.com/agarwaladarshcoding-maker/verity-embeddathon)** | Android app that checks forwarded scheme and scam messages in 23 languages (BharatGen Embeddathon). | `Flutter` `embeddings` |
| **[Evidence-Aware Medical RAG](https://github.com/agarwaladarshcoding-maker/Advanced-Medical-Based-RAG-System)** | Splits each answer into claims and checks every one against retrieved sources. | `Python` `BM25` `ChromaDB` |

Also: a [C++17 order matching engine](https://github.com/agarwaladarshcoding-maker/High-Frequency-Order-Book),
a [Monte Carlo barrier option pricer](https://github.com/agarwaladarshcoding-maker/Monte-Carlo-Project-Simulator)
and [classical ML from scratch](https://github.com/agarwaladarshcoding-maker/ml-from-scratch) in NumPy.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/stack-light.svg">
  <img alt="Stack and measured language distribution" src="./assets/stack-dark.svg">
</picture>

---

### About this README

It verifies itself. A [scheduled workflow](./.github/workflows/verify.yml) re-checks
every claim above on a daily cadence — each outbound link resolves, each live
deployment answers, each linked repo is still public — then regenerates the status
strip near the top from the real result and fails the build if anything rotted.
The badge is not a decoration someone drew once; it is the output of
[`scripts/verify.py`](./scripts/verify.py), and if it goes red, it is red.

Fitting, given what I work on. A profile that asserts things about the world
should be held to the standard I'd hold a retrieval system to.

---

### Elsewhere

[Portfolio](https://know-about-adarsh.vercel.app) · [LinkedIn](https://www.linkedin.com/in/adarsh-agarwala) · [Codeforces](https://codeforces.com/profile/AdarshAg) · <a href="mailto:agarwalaadarsh.work@gmail.com">agarwalaadarsh.work@gmail.com</a>

<sub>Smart India Hackathon · team lead, India Innovates Challenge · Coding &amp; Technical Club, IIIT Pune · competitive programming as AdarshAg.</sub>
