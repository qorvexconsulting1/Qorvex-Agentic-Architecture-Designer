<div align="center">

<img src="assets/banner.png" alt="Qorvex Agentic Architecture Designer: eight layers from Experience to Observability" width="100%">

<br><br>

**Turn plain-English requirements into a complete, governed architecture for AI agents.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Powered by Claude](https://img.shields.io/badge/Powered_by-Claude-D97757)
![Status](https://img.shields.io/badge/status-early_preview-f59e0b)
![License](https://img.shields.io/badge/license-proprietary-64748b)

[Why Qorvex](#why-qorvex) · [Features](#features) · [The 8 layers](#the-8-layers) · [How it works](#how-it-works) · [Run it](#run-it-from-source) · [Status](#project-status)

</div>

---

![Choosing Microsoft Azure or vendor-neutral as the target platform](assets/provider-selection.jpg)

## Why Qorvex

Most agent designs start with a model and a list of tools. The hard questions come later: who approves an action, what the agent may remember, and what you can show an auditor.

Qorvex puts those questions in the design from the start. Every architecture it generates follows one rule:

> **Agents propose. The tool layer executes.**

Reasoning and execution stay in separate layers, so approval gates, allowlists and audit records have a clear place to live.

## Features

| | |
|---|---|
| **Plain-English input** | Describe the system, or start from a template, and get all eight layers filled in |
| **Azure or vendor-neutral** | Named Azure services, or cloud-agnostic service categories |
| **Architecture diagrams** | Generates a Mermaid flowchart you can view, copy or download as `.mmd` |
| **Side-by-side comparison** | Put two saved designs next to each other, layer by layer |
| **Save and reload** | Keep named designs and come back to them |
| **JSON export** | Take the full architecture into your own docs and tools |

### Starter templates

Six templates, each in an Azure and a vendor-neutral version:

`Intelligent document processing` · `Customer service agent` · `DevOps automation` · `Data analytics copilot` · `Security and compliance` · `Supply chain optimizer`

![Quick start templates with the customer service agent selected](assets/templates.jpg)

## The 8 layers

| # | Layer | What it decides |
|:-:|---|---|
| 1 | **Experience** | How work enters the system: triggers, sessions, authentication |
| 2 | **Access & Policy Gateway** | Identity, authorization and data classification, before any reasoning |
| 3 | **Agentic Orchestration** | Workflow states, step limits, retries, loop detection, budgets |
| 4 | **Agents** | Planner, action-proposal and verifier roles, with no power to execute |
| 5 | **Model** | Model choice, routing by risk, output controls |
| 6 | **Tools & Actions** | Allowlists, risk levels, human approval, dry run, rollback |
| 7 | **Knowledge & Memory** | Retrieval sources, chunking, memory retention |
| 8 | **Observability & Audit** | Tracing, immutable logs, approval records, drift detection |

```mermaid
flowchart LR
    L1[1 Experience] --> L2[2 Access and Policy]
    L2 --> L3[3 Orchestration]
    L3 --> L4[4 Agents propose]
    L4 <--> L5[5 Model]
    L4 <--> L7[7 Knowledge and Memory]
    L4 -->|proposal| L3
    L3 -->|approved action| L6[6 Tools execute]
    L8[8 Observability and Audit] -.monitors.-> L3
    L8 -.monitors.-> L6
```

## How it works

1. **Pick a platform:** Microsoft Azure or vendor-neutral.
2. **Describe your system,** or choose a template and edit it.
3. **Generate.** Claude returns a structured JSON design, shown as eight layer cards.
4. **Refine and share.** Draw the diagram, save it, compare it with another design, or export it.

![Generated architecture showing the Experience layer](assets/generated-layers.jpg)

<sub>Screenshot uses sample data. Generated designs are a starting point, so have an architect review them before you build.</sub>

## Run it from source

You need Node.js 18 or later.

```bash
git clone https://github.com/qorvexconsulting1/Qorvex-Agentic-Architecture-Designer.git
cd Qorvex-Agentic-Architecture-Designer
tar xzf qorvex-deployment.tar.gz ./src   # app entry files ship in this archive
npm install
npm run dev
```

This starts the interface. See the status table below for what a standalone copy does not do yet.

## Project status

Early preview.

| Area | State |
|---|---|
| Azure and vendor-neutral design flows | Built. Generating needs a Claude connection |
| Diagram, comparison and JSON export | Built. Diagrams need a Claude connection, saving needs storage |
| AWS and Google Cloud | Planned |
| Standalone hosting | Not ready yet: needs a server-side Claude API proxy, browser storage and Tailwind setup |

> [!IMPORTANT]
> Never put an Anthropic API key in front-end code. A hosted copy should call Claude through your own backend.

## Built with

[React 18](https://react.dev) · [Vite](https://vite.dev) · [Tailwind CSS](https://tailwindcss.com) · [Lucide](https://lucide.dev) · [Mermaid](https://mermaid.js.org) · [Claude API](https://docs.claude.com)

## Feedback

Found a problem or want another template? [Open an issue](https://github.com/qorvexconsulting1/Qorvex-Agentic-Architecture-Designer/issues).

## License

Proprietary. © Qorvex. All rights reserved.
