---
hero:
  title: "Coworker"
  eyebrow: "Meet Coworker"
  label: "likely next step:"
  finding: "set up Coworker"
  href: "/Data-insights/Features/OpsPilot/Coworker/getting-started/"
---

Coworker is the connective layer that binds your observability data, alerting, service knowledge, and incident response into one place. Rather than switching between dashboards, alert feeds, and runbooks, you get a single AI SRE that watches your systems, investigates what it finds, and hands you a clear, prioritized picture of what needs attention - so your team spends less time fighting tools and more time fixing problems.

Each user gets their own personalized Coworker that learns what's relevant to them. It talks to you in the first person, remembers context, and keeps working between your visits.

<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1215757524?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="OpsPilot Coworker"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>

## OpsPilot and Coworker

The two names describe different halves of the same product:

- **OpsPilot** is the platform - where your metrics, logs, traces, alerts, dashboards, and service catalog live.
- **Coworker** is the AI working on top of it - the part that watches that data, investigates what it finds, and tells you about it.

The split is a useful one when you are deciding where to look. Storing, querying, and visualizing your data is OpsPilot. Reasoning about it is Coworker.

What Coworker can reason about depends on what is connected. Installing an [integration](../../integrations.md) widens its view - adding Windows, database, or cloud metrics gives it more to correlate the next time it investigates.

## How to think about it

Think of Coworker as a single teammate rather than a monitoring tool. Behind that one voice it is doing several jobs at once: watching for signals, investigating them, writing down what it finds, and deciding what to tell you. You don't need to think about those internal jobs. You just get one Coworker who keeps you informed.

Coworker also shows you what it cannot see. Coverage gaps in your telemetry, unconnected alert rules, uncataloged services - these surface in your feed so you know exactly what to fix to make Coworker more effective. The onboarding experience is not just setup; it is a diagnostic that tells you where your observability has blind spots.

## The dashboard

Coworker opens on its dashboard, which is also where you land when you log in. The left side is what Coworker has been doing; the right is the [chat](chat.md).

**Just for me** at the top filters what you see to your own slice of the organization. Switch to the broader view when you are on call or covering someone else - see [Your view or the team's](situations.md#your-view-or-the-teams).

| Panel | What it holds |
|---|---|
| **Your standup** | A short summary of what matters right now, written by Coworker in its own words. It names the situation it is most concerned about and offers follow-ups you can click - jumping straight to that situation, or asking what to change and why earlier episodes closed. The panel says when it was last written, and you can rewrite it on demand with the refresh icon |
| **Situations** | The situations currently open, with their severity and the service they affect. See [Situations](situations.md) |
| **Help me see more** | Gaps in what Coworker can see - a service that has stopped shipping traces, telemetry it expected and is not getting. These are worth fixing first, because everything else Coworker does depends on what reaches it. **All** opens [Insights](insights.md) filtered to coverage gaps |
| **Recent activity** | What Coworker handled without involving you: checks it ran on its own, and findings it recorded without raising a situation. **Summarize** asks it to sum that up for you, and **All** opens the full [Activity](activity.md) record |
| **Tasks** | Your [Heartbeat](heartbeat.md), [event sources](event-sources.md) and [scheduled tasks](scheduled.md), each showing when it next runs or how long it has been quiet |

The standup is rewritten on a cadence you set in [Settings > Background activity](Settings/overview.md).

!!! tip "Findings are not situations"
    **Recent activity** often shows a large number of findings not tied to a situation - that is Coworker working as intended. It investigates far more than it reports, and records what turned out not to matter rather than interrupting you with it. See [Why does Coworker raise so few situations?](faq.md#why-does-coworker-raise-so-few-situations)

## How Coworker works

Coworker watches for signals, investigates them, writes down what it finds, and decides what to tell you. Most of what it investigates never reaches you - it records the findings that didn't matter and surfaces only the ones that do.

<div class="op-diagram" markdown="0">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 920" role="img" aria-labelledby="t d" id="opdiag-coworker" style="width:100%;height:auto;display:block;margin:1.5rem auto;max-width:960px"><title id="t">How Coworker works</title><desc id="d">Alerts, Heartbeat, tasks or your own question start an investigation. Coworker pulls the metrics, logs and traces around the signal, drawing on your telemetry, the service catalog and its memory, and writes insights. Related insights become one situation with severity, evidence and recommended actions; findings that don't matter go to Recent activity. You triage situations in the app or Slack. Coworker re-checks open situations until they are resolved, and your reason for closing one teaches it what not to raise next time.</desc><style>#opdiag-coworker .ey{font:500 14px 'JetBrains Mono',monospace;letter-spacing:.12em;fill:#FF4F00}#opdiag-coworker .lab{font:500 13px 'JetBrains Mono',monospace;letter-spacing:.1em;fill:#8E97A8}#opdiag-coworker .h1{font:600 40px 'Lexend',sans-serif;letter-spacing:-.02em;fill:#EEF0F3}#opdiag-coworker .h2{font:600 28px 'Lexend',sans-serif;letter-spacing:-.015em;fill:#EEF0F3}#opdiag-coworker .h3{font:600 20px 'Lexend',sans-serif;letter-spacing:-.01em;fill:#EEF0F3}#opdiag-coworker .t{font:500 16px 'Lexend',sans-serif;fill:#EEF0F3}#opdiag-coworker .b{font:400 15px 'Lexend',sans-serif;fill:#8E97A8}#opdiag-coworker .bl{font:400 17px 'Lexend',sans-serif;fill:#8E97A8}#opdiag-coworker .num{font:500 13px 'JetBrains Mono',monospace;fill:#FF4F00}
</style><defs><marker id="aho" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#FF4F00"/></marker><marker id="ahn" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#8E97A8"/></marker></defs><rect width="1600" height="920" fill="#0E1015"/><text x="80" y="92" class="ey" text-anchor="start">HOW COWORKER WORKS</text><text x="80" y="142" class="h1" text-anchor="start">It investigates far more than it reports</text><text x="80" y="206" class="lab" text-anchor="start">WHAT STARTS IT</text><text x="460" y="206" class="lab" text-anchor="start">WHAT IT DOES</text><text x="880" y="206" class="lab" text-anchor="start">WHAT IT WRITES</text><text x="1240" y="206" class="lab" text-anchor="start">WHAT YOU GET</text><rect x="80" y="230" width="300" height="118" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="106" y="272" class="h3" text-anchor="start">Alerts</text><text x="106" y="300" class="b" text-anchor="start">Alert rules and anomaly</text><text x="106" y="320" class="b" text-anchor="start">detectors fire</text><polyline points="384,289 454,289" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="80" y="364" width="300" height="118" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="106" y="406" class="h3" text-anchor="start">Heartbeat</text><text x="106" y="434" class="b" text-anchor="start">A service drifts from its</text><text x="106" y="454" class="b" text-anchor="start">learned baseline</text><polyline points="384,423 454,423" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="80" y="498" width="300" height="118" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="106" y="540" class="h3" text-anchor="start">Tasks</text><text x="106" y="568" class="b" text-anchor="start">Scheduled checks, webhooks</text><text x="106" y="588" class="b" text-anchor="start">and time-boxed watches</text><polyline points="384,557 454,557" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="80" y="632" width="300" height="118" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="106" y="674" class="h3" text-anchor="start">You ask</text><text x="106" y="702" class="b" text-anchor="start">In chat, in a situation</text><text x="106" y="722" class="b" text-anchor="start">or in Slack</text><polyline points="384,691 454,691" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="460" y="230" width="340" height="520" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="2"/><text x="492" y="274" class="ey" text-anchor="start">COWORKER</text><text x="492" y="314" class="h2" text-anchor="start">Investigates</text><text x="492" y="348" class="bl" text-anchor="start">Pulls the metrics, logs and</text><text x="492" y="372" class="bl" text-anchor="start">traces around the signal</text><text x="492" y="428" class="lab" text-anchor="start">DRAWS ON</text><rect x="492" y="446" width="276" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="512" y="480" class="t" text-anchor="start">Your telemetry</text><text x="512" y="504" class="b" text-anchor="start">Metrics, logs, traces, profiles</text><rect x="492" y="542" width="276" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="512" y="576" class="t" text-anchor="start">Service catalog</text><text x="512" y="600" class="b" text-anchor="start">Your services and their owners</text><rect x="492" y="638" width="276" height="80" rx="8" fill="#0E1015" stroke="#2A2E38" stroke-width="1.5"/><text x="512" y="672" class="t" text-anchor="start">Memory</text><text x="512" y="696" class="b" text-anchor="start">What it has learned so far</text><polyline points="804,385 874,385" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="880" y="300" width="280" height="170" rx="12" fill="#171920" stroke="#2A2E38" stroke-width="1.5"/><text x="906" y="342" class="h3" text-anchor="start">Insights</text><text x="906" y="372" class="b" text-anchor="start">One finding per observation,</text><text x="906" y="392" class="b" text-anchor="start">written every time it</text><text x="906" y="412" class="b" text-anchor="start">investigates</text><polyline points="1164,385 1234,385" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><text x="1199" y="364" class="lab" text-anchor="middle">GROUPED</text><rect x="880" y="540" width="280" height="140" rx="12" fill="none" stroke="#2A2E38" stroke-width="1.5" stroke-dasharray="6 6"/><text x="906" y="582" class="h3" text-anchor="start">Recent activity</text><text x="906" y="612" class="b" text-anchor="start">Findings that didn't matter,</text><text x="906" y="632" class="b" text-anchor="start">recorded without</text><text x="906" y="652" class="b" text-anchor="start">interrupting you</text><polyline points="1020,474 1020,534" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#ahn)"/><text x="1032" y="510" class="lab" text-anchor="start">NOT WORTH RAISING</text><rect x="1240" y="300" width="280" height="170" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="1.2"/><text x="1266" y="342" class="h3" text-anchor="start">Situations</text><text x="1266" y="372" class="b" text-anchor="start">Related insights told as one</text><text x="1266" y="392" class="b" text-anchor="start">story, with severity, evidence</text><text x="1266" y="412" class="b" text-anchor="start">and recommended actions</text><polyline points="1380,474 1380,534" fill="none" stroke="#FF4F00" stroke-width="2" stroke-linejoin="round" marker-end="url(#aho)"/><rect x="1240" y="540" width="280" height="140" rx="12" fill="#171920" stroke="#FF4F00" stroke-width="1.2"/><text x="1266" y="582" class="h3" text-anchor="start">You triage</text><text x="1266" y="612" class="b" text-anchor="start">In the app or Slack: ask,</text><text x="1266" y="632" class="b" text-anchor="start">assign, resolve or dismiss</text><polyline points="1228,304 1228,288 1244,288" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1532,304 1532,288 1516,288" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1228,676 1228,692 1244,692" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1532,676 1532,692 1516,692" fill="none" stroke="#FF4F00" stroke-width="2.5"/><polyline points="1380,296 1380,262 806,262" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="5 5" marker-end="url(#ahn)"/><text x="1093" y="252" class="lab" text-anchor="middle">RE-CHECKS OPEN SITUATIONS UNTIL RESOLVED</text><polyline points="1380,684 1380,810 630,810 630,756" fill="none" stroke="#8E97A8" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="5 5" marker-end="url(#ahn)"/><text x="1005" y="840" class="lab" text-anchor="middle">YOUR REASON FOR CLOSING TEACHES IT WHAT NOT TO RAISE</text></svg>
</div>

## What Coworker does

| Capability | Description |
|---|---|
| [**Insights**](insights.md) | The core of Coworker - atomic findings written every time Coworker investigates something, forming the foundation for everything it surfaces |
| **[Situations](situations.md)** | Insights grouped into coherent stories with severity, evidence, and recommended actions - the thing you triage |
| **Continuous monitoring** | Watches your systems around the clock and re-investigates open situations on a regular cadence |
| **[Heartbeat](heartbeat.md)** | An always-on health screen that watches each cataloged service against learned baselines and investigates sustained deviations on its own - no alert rules required |
| **Alert response** | Automatically investigates firing alerts and posts one clean situation instead of a stream of raw alert noise |
| **[Tasks](tasks.md)** | Scheduled, monitoring, and webhook-driven jobs that run recurring analysis and report back proactively |
| **[Memory](knowledge.md)** | Builds a growing understanding of your systems, your team, and your preferences over time |
| **[Cost management](usage.md)** | Allowance tracking and optimization suggestions to keep AI Token spend under control |

New here? [Getting started](getting-started.md) walks through onboarding. See [Situations](situations.md) for how findings surface in your feed and how to triage them.

## Where you can reach it

Coworker is not confined to the OpsPilot UI:

| Where | What you get |
|---|---|
| **The platform** | The Coworker dashboard, and the Coworker buttons throughout the UI |
| **[Slack](https://app.opspilot.com/integrations/slack)** | The same Coworker you use in the app. Mention it in a channel or message it directly, and the alerts, situations, and digests it surfaces land there as they happen |
| **[OpsPilot MCP](https://app.opspilot.com/integrations/opspilot-mcp)** | Your own AI assistant - in an editor or elsewhere - reading your dashboards, metrics, logs, traces, and the situations Coworker is tracking |

The third row is a different kind of thing from the first two. An assistant connected over MCP reads your OpsPilot data; it is not Coworker itself.

---

## Memory

Coworker gets smarter over time. Everything it does - investigating alerts, running tasks, talking to you - builds memory that carries forward into every future investigation.

Click the **Knowledge** button on the dashboard to explore what Coworker has learned. See [Knowledge](knowledge.md) for full details.

---

## Settings

Click the settings icon on the Coworker dashboard to open the Settings modal. See [Settings](Settings/overview.md) for full details on your preferences, check-in cadence, behavior, and budget controls.

---

!!! question "Need more help?"
    Contact support in the chat bubble and let us know how we can assist.
