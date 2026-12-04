---
hero:
  title: "Getting started with OpsPilot"
  eyebrow: "Get started"
  label: "likely next step:"
  finding: "tell us your stack"
  href: "#step-1-tell-us-your-stack"
---

OpsPilot is an AI-powered observability and SRE platform. Sign up and it asks a short set of questions about what you run, sets up the matching integrations for you, then walks you through connecting them - so you're reading live telemetry in minutes instead of wiring up collectors by hand. The questions take about a minute, and you can change your answers any time.

!!! info "Already have an account?"
    [Sign in](https://app.opspilot.com/auth/login) and head to your dashboard to start exploring your data. If you have an invitation, follow the link in your invitation email to access your organization.

<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://www.youtube.com/embed/6UHWM2NgZ7w" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="OpsPilot onboarding walkthrough" allowfullscreen></iframe></div>

---

## Step 1 - Tell us your stack

On the welcome screen (**Let's set up OpsPilot for your organization**), choose **Get started**. OpsPilot asks one short question for each kind of tool you might run - your chat tools, cloud providers, databases, languages and runtimes, and more. It's about a dozen questions, roughly a minute in total, and a progress bar tracks where you are.

On each screen, tick everything you use, or **skip any question that doesn't apply**. For example, *Which languages and runtimes do you use?* offers .NET, Go, Java, Node.js, Python, and more:

![The languages and runtimes onboarding question](images/onboarding-languages.png){ width="460" }

Choose **Finish** on the last question. If you're not ready, choose **Skip setup** - you can change your answers any time.

---

## Step 2 - Finish setup in your Overview

After the questions, OpsPilot opens your **Overview** and walks you through the rest of setup in four stages, shown as **Setting up · Stage _n_ of 4** with a progress bar. If you leave it, a banner reminds you that *Your organization's setup isn't finished* with a link to carry on.

It opens on **Stage 1 - You've added the tools you already use**, then **Stage 2 - Is my data arriving, and what can OpsPilot see?**, continuing until setup is complete. You can **Skip setup** at any point and pick it up later.

![The four-stage setup flow in the Overview](images/onboarding-stages.png){ width="720" }

### Check what's arriving

The **Integrations** panel on your Overview lists each integration with its status. The header shows how many **need attention**, with a line such as *6 not sending data · 7 from onboarding not installed*:

| Status | Meaning | What to do |
|---|---|---|
| **Healthy** | Connected and sending data | Nothing - you're done |
| **Not sending data** | Installed, but OpsPilot isn't receiving data from it yet | Choose **Check the install notes** |
| **Not installed** | Picked during onboarding but not installed yet | Install it from the catalog |

Use **Show more** and **Show less** to expand or collapse the full list.

![The Integrations panel on the Overview, showing healthy and not-sending integrations](images/onboarding-integrations.png){ width="360" }

---

## Step 3 - Connect your integrations

Choose **Check the install notes** next to an integration. Its page opens on the **Installation guide** tab - *Setting up Go*, for example. Follow the steps for your service, then deploy or restart it. Once data arrives, the integration turns green and shows **Healthy**.

Repeat this for each integration that needs attention.

![An integration's Installation guide tab](images/onboarding-install-guide.png){ width="680" }

---

## Step 4 - See what happens next

Once you're set up, OpsPilot shows **You're set up. Here's what'll happen next** - a checklist it ticks off as each milestone lands:

- **Watch service health** - catalog your services
- **Turn on an alert** - browse and enable alerts
- **Schedule a task** - create your first task
- **Run your first task**
- **First insight**
- **First situation**

These milestones are [Coworker](/Data-insights/Features/OpsPilot/Coworker/getting-started/), the AI SRE built into OpsPilot, at work - cataloguing your services, raising alerts, running tasks, and surfacing insights and situations. Start from the **Coworker** card on your Overview.

![The "what happens next" checklist shown after setup](images/onboarding-whats-next.png){ width="420" }

---

!!! question "Need help?"
    [Book a demo](https://opspilot.com/book-a-demo/) and we'll walk you through it, or contact support in the chat bubble.
