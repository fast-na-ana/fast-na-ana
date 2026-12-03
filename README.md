<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:2ea043&height=210&section=header&text=Abdullah%20Saeed&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=DevOps%20%C2%B7%20System%20Design%20%C2%B7%20CS%20%40%20FAST%20NUCES%20Lahore&descAlignY=58&descSize=18" width="100%" alt="Abdullah Saeed: DevOps and System Design"/>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1400&color=2EA043&center=true&vCenter=true&width=640&lines=Automating+the+path+from+code+to+production;Designing+systems+that+hold+up;CI%2FCD+%C2%B7+Linux+%C2%B7+architecture+%C2%B7+data+design" alt="Automating the path from code to production"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abd--saeed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abd-saeed/)
[![Email](https://img.shields.io/badge/Email-abdullahpak090%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullahpak090@gmail.com)

</div>

---

### 👋 About me

I'm a 5th-semester **Computer Science** student at **FAST NUCES, Lahore**, working on **DevOps** and **system design & architecture**: how software is structured, how its data stays consistent, and how it gets built, shipped and run reliably.

I've built desktop apps, web platforms and data pipelines end to end. The work I enjoy most is the design underneath them and the automation around them.

- 🎯 **Looking for:** DevOps, platform or backend/infrastructure internships
- 🏆 Competed in the **AIEF 4th International AI Championship** (AI in Fintech)
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/abd-saeed/) · [abdullahpak090@gmail.com](mailto:abdullahpak090@gmail.com)

---

### 🏗️ System design in my projects

| | Design decision | Where |
|:---:|---|---|
| 🌐 | **Serverless peer-to-peer architecture:** host-authoritative game state over WebRTC, with clock-independent host election, automatic host migration, redundant signalling networks and a relay fallback when direct links fail | [Hoptown](https://github.com/fast-na-ana/hoptown) |
| ⚙️ | **User-space process scheduler:** forks real Linux processes, pins them to a CPU and replays a simulated schedule with `SIGSTOP`/`SIGCONT`, then compares it against the kernel's own scheduling | [SchedLab](https://github.com/fast-na-ana/schedlab) |
| 🧱 | **Layered, defence-in-depth architecture:** designed four independent checks (camera, challenge-response, signal analysis, identity match) feeding one risk-decision layer, so no single check is a point of failure | [PulseGuard](https://github.com/fast-na-ana/PulseGuard) |
| 📚 | **Append-only ledger:** double-entry posting where posted lines are immutable and corrections are reversing entries, with balance enforced per transaction | [Bloc](https://github.com/fast-na-ana/bloc) |
| 🧩 | **Layered service architecture:** routes → controllers → services → data layer, with auth, optional-auth and admin middleware for role-based access, and the external movie API isolated behind a rate-limited, cached service | [CineSocial](https://github.com/ofar00q/Cinesocial-Webapp) |
| 🔌 | **Two-process desktop architecture:** a Rust core owns all business logic and the UI talks to it over 36 typed IPC commands, with no HTTP layer | [Bloc](https://github.com/fast-na-ana/bloc) |
| 🔒 | **Transactional consistency:** multi-table writes such as seat booking, invoice posting or premium upgrades commit atomically or roll back fully, so failures leave no orphan rows | [CampusRide](https://github.com/fast-na-ana/CampusRide) · [Bloc](https://github.com/fast-na-ana/bloc) · [CineSocial](https://github.com/ofar00q/Cinesocial-Webapp) |
| 🧭 | **Clear trust boundaries:** the LLM only parses and normalises text, and all medical range checks run in deterministic code against a curated, source-cited knowledge base | [Lab Report Analyzer](https://github.com/fast-na-ana/lab-report-analyzer) |
| 🗃️ | **Data modelling:** normalised relational schemas with views and stored procedures that keep query logic in the database, each with a REST API designed on top | [CampusRide](https://github.com/fast-na-ana/CampusRide) · [CineSocial](https://github.com/ofar00q/Cinesocial-Webapp) |

### ⚙️ DevOps & automation in my projects

| | What I did | Where |
|:---:|---|---|
| 🚀 | **CI/CD pipeline:** GitHub Actions builds the C++ server, runs the unit tests, cross-checks the JavaScript engine against the C++ engine on 600 random workloads, then deploys to GitHub Pages | [SchedLab](https://github.com/fast-na-ana/schedlab) |
| 🧪 | **Headless multi-client test suite:** 51 Puppeteer scripts spin up several game clients in one browser, kill the host mid-match and verify the session survives | [Hoptown](https://github.com/fast-na-ana/hoptown) |
| 🗄️ | **Schema as code:** 15 forward-only, versioned migrations applied on startup, guarded by a 24-test suite | [Bloc](https://github.com/fast-na-ana/bloc) |
| 🍴 | **Maintain a downstream fork** of a 3,900-commit open-source codebase: about 30 focused commits across 240+ files, with Mocha specs for the new business rules | [Bloc Books](https://github.com/fast-na-ana/bloc-books) |
| 🔁 | **Restartable, parallel batch pipeline:** 2,587 inputs processed on a worker pool with cached stages and per-item status logs, so a multi-hour job can stop and resume safely | [PulseGuard](https://github.com/fast-na-ana/PulseGuard) |
| 🛠️ | **Scripted environment provisioning:** one script creates the database, loads the schema and seed data, and another installs every dependency | [CampusRide](https://github.com/fast-na-ana/CampusRide) |

---

### ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">
<h4>🖥️ <a href="https://github.com/fast-na-ana/schedlab">SchedLab</a></h4>
<p>CPU scheduling simulator with a <b>C++17 core and no external libraries</b>: its own HTTP server, auth (PBKDF2, session cookies) and 7 algorithms up to MLFQ. Real-process mode drives Linux processes with <code>fork</code> and signals. A <b>CI/CD pipeline</b> tests it and deploys a <a href="https://fast-na-ana.github.io/schedlab/">live demo</a>.</p>
<p><code>C++17</code> <code>Linux</code> <code>GitHub Actions</code> <code>JavaScript</code></p>
</td>
<td width="50%" valign="top">
<h4>🎯 <a href="https://github.com/fast-na-ana/hoptown">Hoptown</a></h4>
<p>Multiplayer browser FPS with <b>no game server</b>: peer-to-peer WebRTC, host-authoritative state, host election and <b>automatic host migration</b>, plus a relay fallback. A* bots in 4 difficulty tiers, 4 modes, 4 maps and 51 headless multi-client tests. <a href="https://fast-na-ana.github.io/hoptown/">Play it</a>.</p>
<p><code>JavaScript</code> <code>Three.js</code> <code>WebRTC</code> <code>Puppeteer</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>📒 <a href="https://github.com/fast-na-ana/bloc">Bloc</a></h4>
<p>Offline desktop accounting system. A Rust core behind typed IPC, an append-only <b>double-entry ledger</b>, transactional posting, versioned migrations, money as integer paisa and a <b>24-test</b> accounting suite.</p>
<p><code>Rust</code> <code>Tauri</code> <code>React</code> <code>TypeScript</code> <code>SQLite</code></p>
</td>
<td width="50%" valign="top">
<h4>🎬 <a href="https://github.com/ofar00q/Cinesocial-Webapp">CineSocial</a> <sub>team project</sub></h4>
<p>A social platform for rating and discussing films. Built as a layered Express backend with <b>11 REST modules</b>, role-based auth middleware, a rate-limited and cached <b>TMDB</b> integration service, and a SQL Server data layer of views, stored procedures and transactional workflows. I wrote most of the application code, including the architecture refactor.</p>
<p><code>React</code> <code>Express</code> <code>SQL Server</code> <code>JWT</code> <code>REST</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>🫀 <a href="https://github.com/fast-na-ana/PulseGuard">PulseGuard</a></h4>
<p>A layered deepfake firewall for remote KYC, designed as four independent checks feeding one risk decision, and backed by a restartable data pipeline over <b>15k+ video windows</b> and a model packaged for <b>offline deployment</b>.</p>
<p><code>Python</code> <code>PyTorch</code> <code>OpenCV</code> <code>ONNX</code></p>
</td>
<td width="50%" valign="top">
<h4>🚗 <a href="https://github.com/fast-na-ana/CampusRide">CampusRide</a></h4>
<p>Three-tier carpooling platform: a 14-table SQL Server schema, an Express REST API with JWT auth and transactional seat booking, a React frontend, and scripted database provisioning.</p>
<p><code>Node.js</code> <code>Express</code> <code>SQL Server</code> <code>React</code> <code>PowerShell</code></p>
</td>
</tr>
</table>

**More:** [Bloc Books](https://github.com/fast-na-ana/bloc-books): a customised offline build of Frappe Books with credit control and payment verification (Vue 3, Electron) · [Lab Report Analyzer](https://github.com/fast-na-ana/lab-report-analyzer): LLM parsing plus deterministic checks of lab reports against Pakistani reference ranges (Python, Streamlit)

---

### 🛠️ Tech stack

**DevOps & tooling**
<br/>
<img src="https://skillicons.dev/icons?i=linux,bash,git,github,githubactions,vscode&perline=12" alt="Linux, Bash, Git, GitHub, GitHub Actions, VS Code"/>

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=cpp,py,ts,js,rust&perline=12" alt="C++, Python, TypeScript, JavaScript, Rust"/>

**Backend, apps & data**
<br/>
<img src="https://skillicons.dev/icons?i=nodejs,express,react,vue,threejs,tauri,electron,sqlite&perline=12" alt="Node.js, Express, React, Vue, Three.js, Tauri, Electron, SQLite"/>

**Also worked with**
<br/>
<img src="https://skillicons.dev/icons?i=pytorch,opencv&perline=12" alt="PyTorch, OpenCV"/>

---

### 🧭 What I'm working on

```mermaid
flowchart LR
    subgraph SD[System Design]
        direction LR
        G[Data modelling<br/>& migrations] --> H[Transactions<br/>& consistency] --> I[Caching<br/>& queues] --> J[Load balancing<br/>& scaling] --> K[Distributed<br/>systems]
    end
    subgraph DevOps
        direction LR
        A[Linux · Bash · Git] --> B[CI/CD<br/>GitHub Actions] --> C[Containers<br/>Docker · Compose] --> D[Orchestration<br/>Kubernetes] --> E[Cloud & IaC<br/>AWS · Terraform] --> F[Observability<br/>Prometheus · Grafana]
    end
    classDef done fill:#2ea043,stroke:#2ea043,color:#ffffff
    classDef next fill:#161b22,stroke:#30363d,color:#c9d1d9
    class A,B,G,H done
    class C,D,E,F,I,J,K next
```

<sub>🟩 using in my projects · ⬛ learning next</sub>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2ea043,50:1f6feb,100:0d1117&height=110&section=footer" width="100%" alt=""/>

</div>
