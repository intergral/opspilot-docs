# What is OpsPilot?

OpsPilot is an AI-powered observability and operations platform - the AI SRE for teams using OpenTelemetry, Prometheus, Grafana, and existing observability stacks. It continuously monitors your systems, investigates incidents, and helps prevent, detect, and resolve disruptions before they impact customers.

Where traditional monitoring tools surface data and wait for humans to act, OpsPilot adds an agentic AI intelligence layer on top of your existing stack - reasoning across your telemetry, running autonomous investigations, and delivering prioritized, actionable findings around the clock.

<div class="video-wrapper"><iframe src="https://www.youtube.com/embed/LMoPQX8fBp8" title="What is OpsPilot?" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

---

## The platform at a glance

| Capability | What it does |
|---|---|
| **Coworker** | Your AI SRE. Runs scheduled and event-driven investigations, surfaces insights, and flags reliability issues proactively. You can also chat with it in plain English to query your telemetry and investigate specific issues |
| **Observability** | Full-stack visibility across metrics, logs, traces, services, servers, and applications |
| **Alerting** | Granular alert rules with flexible routing and Coworker-powered automatic investigation |
| **Anomaly Detection** | ML-based detection of unusual behavior across your metrics without manual threshold tuning |
| **Incident Management** | Structured workspace for tracking and resolving incidents, with AI-assisted root cause analysis |

---

## How OpsPilot works

OpsPilot is built on OpenTelemetry and the FusionReactor agent, ingesting all four OpenTelemetry signal types - metrics, logs, traces, and profiles - from your entire environment. On top of that telemetry foundation, agentic AI runs continuously in the background.

**Coworker** - your AI SRE - runs scheduled tasks, monitors specific patterns, and reacts to incoming alerts. It builds memory over time, learning your environment and improving the relevance of its findings with every run.

When something needs human attention, Coworker surfaces a prioritized insight with supporting evidence and recommended actions - so your team knows exactly what to focus on, without having to dig through dashboards.

OpsPilot is designed to work with the tools your team already uses. It adds AI SRE and autonomous operations capabilities on top of OpenTelemetry, Prometheus, and Grafana - no migration, no rip-and-replace, no new agents required.

<div class="op-diagram" markdown="0">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 1000" role="img" aria-labelledby="t d" id="opdiag-platform" style="width:100%;height:auto;display:block;margin:1.5rem auto;max-width:960px"><title id="t">How OpsPilot fits together</title><desc id="d">Your telemetry (OpenTelemetry, Prometheus, the FusionReactor agent and integrations) ships to OpsPilot, the platform that stores, queries and shows your data. Coworker, the AI SRE built into OpsPilot, reads what OpsPilot holds, investigates and tells you about it in the OpsPilot app and Slack. The OpsPilot MCP lets your own AI assistant read your OpsPilot data.</desc><style>#opdiag-platform .ey{font:500 14px 'JetBrains Mono',monospace;letter-spacing:.12em;fill:#FF4F00}#opdiag-platform .lab{font:500 13px 'JetBrains Mono',monospace;letter-spacing:.1em;fill:#8E97A8}#opdiag-platform .h1{font:600 40px 'Lexend',sans-serif;letter-spacing:-.02em;fill:#EEF0F3}#opdiag-platform .h2{font:600 28px 'Lexend',sans-serif;letter-spacing:-.015em;fill:#EEF0F3}#opdiag-platform .h3{font:600 20px 'Lexend',sans-serif;letter-spacing:-.01em;fill:#EEF0F3}#opdiag-platform .t{font:500 16px 'Lexend',sans-serif;fill:#EEF0F3}#opdiag-platform .b{font:400 15px 'Lexend',sans-serif;fill:#8E97A8}#opdiag-platform .bl{font:400 17px 'Lexend',sans-serif;fill:#8E97A8}#opdiag-platform .num{font:500 13px 'JetBrains Mono',monospace;fill:#FF4F00}
</style><defs><marker id="aho" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#FF4F00"/></marker><marker id="ahn" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#8E97A8"/></marker></defs><rect width="1600" height="1000" fill="#0E1015"/><text x="80" y="92" class="ey" text-anchor="start">WHAT IS OPSPILOT?</text><text x="80" y="142" class="h1" text-anchor="start">Your telemetry in one platform, with an AI SRE working on top</text><rect x="80" y="200" width="1040" height="222" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="1.5"/><text x="112" y="244" class="ey" text-anchor="start">COWORKER</text><text x="112" y="282" class="h2" text-anchor="start">The AI SRE built into OpsPilot</text><text x="1088" y="244" class="lab" text-anchor="end">MEMORY GROWS WITH EVERY RUN</text><rect x="112" y="322" width="222" height="64" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="132" y="359" class="num" text-anchor="start">01</text><text x="164" y="360" class="t" text-anchor="start">Watches</text><polyline points="338,354 358,354" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="362" y="322" width="222" height="64" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="382" y="359" class="num" text-anchor="start">02</text><text x="414" y="360" class="t" text-anchor="start">Investigates</text><polyline points="588,354 608,354" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="612" y="322" width="222" height="64" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="632" y="359" class="num" text-anchor="start">03</text><text x="664" y="360" class="t" text-anchor="start">Records</text><polyline points="838,354 858,354" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="862" y="322" width="222" height="64" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="882" y="359" class="num" text-anchor="start">04</text><text x="914" y="360" class="t" text-anchor="start">Tells you</text><text x="112" y="408" class="b" text-anchor="start">Reasons over your data and keeps working between your visits</text><polyline points="330,466 330,428" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><polyline points="870,466 870,428" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><text x="600" y="452" class="lab" text-anchor="middle">READS WHAT OPSPILOT HOLDS</text><rect x="80" y="472" width="1040" height="226" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="112" y="516" class="ey" text-anchor="start">OPSPILOT</text><text x="112" y="554" class="h2" text-anchor="start">The platform</text><text x="1088" y="516" class="lab" text-anchor="end">STORES, QUERIES AND SHOWS YOUR DATA</text><rect x="112" y="590" width="180" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="130" y="624" class="t" text-anchor="start">Metrics, logs,</text><text x="130" y="648" class="t" text-anchor="start">traces, profiles</text><rect x="308" y="590" width="180" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="326" y="624" class="t" text-anchor="start">Dashboards</text><text x="326" y="648" class="t" text-anchor="start">and Explore</text><rect x="504" y="590" width="180" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="522" y="624" class="t" text-anchor="start">Alerting and</text><text x="522" y="648" class="t" text-anchor="start">anomaly detection</text><rect x="700" y="590" width="180" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="718" y="624" class="t" text-anchor="start">Service</text><text x="718" y="648" class="t" text-anchor="start">catalog</text><rect x="896" y="590" width="180" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="914" y="624" class="t" text-anchor="start">Incidents</text><text x="914" y="648" class="t" text-anchor="start">and runbooks</text><polyline points="330,762 330,704" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><polyline points="870,762 870,704" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><text x="600" y="737" class="lab" text-anchor="middle">SHIPS TO</text><rect x="80" y="768" width="1040" height="160" rx="12" fill="none" stroke="#2A2E38" stroke-width="1.5" stroke-dasharray="6 6"/><text x="112" y="810" class="ey" text-anchor="start">YOUR TELEMETRY</text><text x="1088" y="810" class="lab" text-anchor="end">KEEP THE STACK YOU HAVE</text><rect x="112" y="834" width="231" height="70" rx="8" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="130" y="864" class="t" text-anchor="start">OpenTelemetry</text><text x="130" y="888" class="b" text-anchor="start">Metrics, logs, traces</text><rect x="359" y="834" width="231" height="70" rx="8" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="377" y="864" class="t" text-anchor="start">Prometheus</text><text x="377" y="888" class="b" text-anchor="start">Your existing metrics</text><rect x="606" y="834" width="231" height="70" rx="8" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="624" y="864" class="t" text-anchor="start">FusionReactor agent</text><text x="624" y="888" class="b" text-anchor="start">ColdFusion, Lucee, Java</text><rect x="853" y="834" width="231" height="70" rx="8" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="871" y="864" class="t" text-anchor="start">Integrations</text><text x="871" y="888" class="b" text-anchor="start">Cloud, databases, Windows</text><text x="1180" y="190" class="ey" text-anchor="start">WHERE YOU SEE IT</text><rect x="1180" y="210" width="340" height="98" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="1.2"/><text x="1206" y="248" class="h3" text-anchor="start">The OpsPilot app</text><text x="1206" y="274" class="b" text-anchor="start">Coworker dashboard,</text><text x="1206" y="294" class="b" text-anchor="start">situations and chat</text><polyline points="1124,259 1174,259" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="1180" y="322" width="340" height="98" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="1.2"/><text x="1206" y="360" class="h3" text-anchor="start">Slack</text><text x="1206" y="386" class="b" text-anchor="start">Mention Coworker, or get</text><text x="1206" y="406" class="b" text-anchor="start">situations as they happen</text><polyline points="1124,371 1174,371" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="1180" y="505" width="340" height="164" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="1206" y="550" class="h3" text-anchor="start">OpsPilot MCP</text><text x="1206" y="578" class="b" text-anchor="start">Your own AI assistant reads</text><text x="1206" y="598" class="b" text-anchor="start">your dashboards, telemetry and</text><text x="1206" y="618" class="b" text-anchor="start">the situations Coworker tracks</text><text x="1206" y="648" class="lab" text-anchor="start">READS DATA · NOT COWORKER</text><polyline points="1124,585 1174,585" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><polyline points="56,194 56,176 74,176" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1144,194 1144,176 1126,176" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="56,934 56,952 74,952" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1144,934 1144,952 1126,952" fill="none" stroke="#FF4F00" stroke-width="2.5"/></svg>
</div>

---

## Who it's for

OpsPilot is built for engineering teams responsible for the reliability of production systems:

- **SREs and platform engineers** - autonomous monitoring, faster AI incident investigation, reduced alert fatigue
- **Developers** - understand service behavior, trace errors, and get AI-guided root cause analysis without leaving your workflow
- **Engineering managers** - visibility into reliability trends, observability coverage gaps, and operational health across the organization

---

## Frequently asked questions

### What is OpsPilot?
OpsPilot is an AI SRE that helps DevOps and SRE teams investigate incidents, correlate telemetry, identify root causes, and automate operational workflows using existing observability data.

### Is OpsPilot an AIOps platform?
Yes. OpsPilot provides AIOps and AI SRE capabilities for teams using OpenTelemetry, Prometheus, Grafana, and modern observability stacks.

### How is OpsPilot different from Datadog or Dynatrace?
OpsPilot is designed to add AI SRE capabilities on top of your existing telemetry stack rather than replacing your observability tooling. It works with OpenTelemetry, Prometheus, and Grafana - giving you autonomous operations and AI incident investigation without migration or vendor lock-in.

### What is an AI SRE?
An AI SRE is an autonomous agent that performs the investigative and analytical work of a site reliability engineer - monitoring systems continuously, investigating alerts, identifying root causes, and surfacing prioritized findings - so your human engineers can focus on resolution and improvement rather than triage.

### Does OpsPilot replace my existing observability stack?
No. OpsPilot adds an AI intelligence layer on top of your existing stack. It ingests data from OpenTelemetry, Prometheus, Grafana, and the FusionReactor agent, then applies agentic AI to deliver autonomous reliability capabilities your current tools do not provide.

---

## Getting started

[Get Started with OpsPilot](/) to connect your first data source and see your environment in OpsPilot within minutes.

---

!!! question "Need more help?"
    Contact support in the chat bubble and let us know how we can assist.
