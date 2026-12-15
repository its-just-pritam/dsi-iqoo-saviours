<div align="center">

![Logo](1797338733725.png)

# DSI — Disaster Survival Intelligence

### *Your AI survival companion — works when the network doesn't*

![Platform](https://img.shields.io/badge/Platform-Android--First-3DDC84?style=flat-square&logo=android&logoColor=white)
![Architecture](https://img.shields.io/badge/Mode-Offline--First-0969DA?style=flat-square)
![AI Runtime](https://img.shields.io/badge/AI-FunctionGemma%20270M%20%7C%20Gemini%20Nano-8A2BE2?style=flat-square)
![Stage](https://img.shields.io/badge/Stage-Ideation%20Submission-F59E0B?style=flat-square)

</div>

> [!IMPORTANT]
> **The Promise:** Practical, context-aware emergency guidance on your phone — without relying on internet connectivity, cloud services, or a live support agent.

---

## 📑 Table of Contents

- [1. The Problem: Emergencies Don't Wait for Connectivity](#1-the-problem-emergencies-dont-wait-for-connectivity)
- [2. The Solution: DSI](#2-the-solution-dsi)
- [3. Core Features](#3-core-features)
- [4. Functional Architecture](#4-functional-architecture)
- [5. Technical Approach, Reliability & Safety](#5-technical-approach-reliability--safety)
- [6. MVP Service Levels & Delivery Commitments](#6-mvp-service-levels--delivery-commitments)
- [7. Interactive Mockup](#7-interactive-mockup)

---

## 1. The Problem: Emergencies Don't Wait for Connectivity

When people face a natural disaster, accident, travel emergency, or outdoor survival situation, the information and tools they need may be hardest to access.

| Challenge | Real-World Impact |
| :--- | :--- |
| **Connectivity can disappear** | Mobile networks and internet access may be unavailable or unreliable. |
| **Advice is fragmented** | Survival guides, maps, checklists, and emergency tools are spread across different apps and documents. |
| **Generic information isn't enough** | The right next step depends on the people involved, available supplies, surroundings, and what has already been done. |
| **Stress makes decisions harder** | People need clear, prioritized actions — not long articles or an overwhelming chatbot conversation. |
| **Battery is a limited resource** | An emergency app must avoid unnecessary background activity and power-hungry features. |

> [!TIP]
> **The Opportunity:** Build one dependable, phone-first offline companion that turns trusted survival information and a person's current situation into a clear set of next actions.

---

## 2. The Solution: DSI

### An Offline AI Mission Companion

**DSI (Disaster Survival Intelligence)** combines a local AI model, modular offline reference **libraries**, and a lightweight mission manager.

### User Flow

```mermaid
%%{init: {'theme':'base', 'flowchart':{'curve':'basis','wrappingWidth':320}, 'themeVariables':{'fontSize':'16px','background':'#0d0d0d','primaryColor':'#141414','primaryTextColor':'#f2f2f2','primaryBorderColor':'#cfcfcf','lineColor':'#e6e6e6','secondaryColor':'#1c1c1c','tertiaryColor':'#1c1c1c','clusterBkg':'#1c1c1c','clusterBorder':'#5c5c5c','edgeLabelBackground':'#0d0d0d','titleColor':'#f2f2f2','textColor':'#f2f2f2'}}}%%
flowchart LR
    subgraph FLOW[" "]
    A("1. Pre-Trip Prep (Optional)<br/>Download regional & domain offline libraries") --> B("2. Situation Input<br/>Describe incident, group details & supplies")
    B --> C("3. Local Retrieval<br/>SQLite FTS searches<br/>passages & illustrations")
    C --> D("4. Mission Plan<br/>AI generates prioritized,<br/>citation-backed tasks")
    D --> E("5. Device Tools<br/>On-demand GPS & Compass,<br/>with user permission")
    E --> F("6. Track & Reassess<br/>Log completed tasks<br/>& changes to supplies")
    F -. Dynamically updates plan .-> D
    end

    style FLOW fill:#0d0d0d,stroke:#0d0d0d
```

### How It Works

1. **Prepare before you go (optional)** — Download domain- and region-specific survival **libraries** (e.g., *First Aid*, *Shelter*, *Water & Signaling*, *Regional Flora & Hazards*) indexed by location and season.
2. **Understand the situation** — The user describes what happened, who is with them, and what resources they have.
3. **Retrieve trusted guidance** — The app searches installed local libraries for relevant passages, illustrations, and source references.
4. **Create a mission** — The AI proposes prioritized, actionable tasks grounded in installed library citations.
5. **Use device capabilities when needed** — For example, retrieve GPS coordinates or a compass heading with user permission.
6. **Track and reassess** — Completed tasks and changed circumstances update the mission; the app can propose a revised plan.

### Example Scenario (End-to-End Flow)

> **Trail Emergency Walkthrough:**
> Before a weekend hike, two hikers download the regional *First Aid*, *Shelter*, and *Local Flora & Hazards* libraries. Caught after sunset on a trail with no cell signal, 1 liter of water, a headlamp, and a twisted ankle, they switch to **airplane mode** and describe their situation in **DSI**.
>
> The agent retrieves local first-aid and overnight-shelter passages with labeled illustrations, creates a prioritized mission (*stabilize ankle*, *assess shelter before dark*, *ration water*), logs their inventory, and fetches GPS coordinates on demand. When they mark shelter complete and note water is down to 300 ml, **DSI** updates the mission plan accordingly.

### The Differentiator: A Mission, Not Just a Chatbot

A conventional chatbot answers one question at a time. **DSI** maintains a local picture of the situation — mission, people, supplies, tasks, and progress — so guidance can reflect what has changed.

> [!NOTE]
> **Product Principle:** The AI recommends; the application validates and executes. The mission record remains available even if the AI model is temporarily unavailable.

---

## 3. Core Features

### 1. Offline AI Survival Copilot

* On-device language model; **no cloud inference** for core assistance.
* Conversational guidance with concise, readable responses.
* Answers grounded in installed offline libraries, citing **library name, section, and source** (with explicit notices if a relevant library isn't installed or no local match exists).
* Zero network required after the model and selected libraries have been installed.

### 2. Modular Offline Reference Libraries

* Organized into topic-specific directories (**libraries**) such as *First Aid*, *Shelter*, *Water & Signaling*, and *Regional Hazards*.
* Contains reviewed, proven reference entries with concise text, diagrams, and labeled illustrations.
* Indexed by **domain, geographic region, and season/time** so retrieval prioritizes locally and seasonally relevant guidance.
* Remains directly browsable offline even without AI inference.

### 3. AI Mission Planner

* Turns a situation into prioritized tasks and a practical checklist.
* Tracks `pending`, `in-progress`, `completed`, and `blocked` actions.
* Reassesses the plan when important facts change — for example, supplies run out or a hazard appears.
* Saves mission state locally so it can be resumed after the app is closed.

### 4. Personal Survival Profile & Inventory

* Records the people in the group, relevant emergency notes, and available supplies.
* Lets users update quantities as items are used.
* Provides the agent with verified context instead of making it guess what resources are available.

### 5. Essential Offline Device Tools

* **GPS coordinates** and **compass heading**, on demand and subject to device capability and permissions.
* **Low-battery mode** reduces optional activity and keeps the interface simple.
* **Device health & power recovery** uses battery telemetry, location data, and AI to alert users and locate nearby charging points or power supplies via offline maps.

### 6. One-Way SOS Alerts

* **Manual trigger only:** the user raises an SOS.
* Each alert carries the user's **profile, medical info, and GPS coordinates** to nearby users.
* **Receives SOS alerts** raised by nearby users and shows them in the app.
* One-way alerts only: **no two-way messaging** or chat.

<details>
<summary><strong>📌 View Initial MVP Scope vs. Future Enhancements</strong></summary>

* **Initial MVP Scope:** Text-first AI, a pre-bundled core library pack (with extensible library manifest support), local knowledge retrieval, mission tracking, inventory, one-way SOS alerts (send & receive), GPS, and compass. A **lock-screen medical card** gives responders key details without unlocking the phone.
* **Future Enhancements (Post-MVP):** Multi-pack catalog downloads, camera intelligence, and offline maps.
* **To Be Decided (TBD):** Voice interaction (speech input and spoken TTS guidance) is a planned feature; its delivery phase is still to be decided.

</details>

---

## 4. Functional Architecture

```mermaid
%%{init: {'theme':'base', 'flowchart':{'curve':'basis','wrappingWidth':320}, 'themeVariables':{'fontSize':'16px','background':'#0d0d0d','primaryColor':'#141414','primaryTextColor':'#f2f2f2','primaryBorderColor':'#cfcfcf','lineColor':'#e6e6e6','secondaryColor':'#1c1c1c','tertiaryColor':'#1c1c1c','clusterBkg':'#1c1c1c','clusterBorder':'#5c5c5c','edgeLabelBackground':'#0d0d0d','titleColor':'#f2f2f2','textColor':'#f2f2f2'}}}%%
flowchart LR
    subgraph ARCH[" "]
    direction LR
    subgraph L3["Layer 3: Emergency SOS & Medical Profile"]
        direction TB
        D1("Medical Profile<br/>Blood Type / Allergies<br/>Emergency Contacts")
        D2("Manual SOS Trigger<br/>User-Initiated Only")
        D3("SOS Broadcast<br/>One-Way Alert<br/>Profile, Medical Info<br/>& GPS Coordinates")
        D4("Nearby SOS Receiver<br/>Alerts Raised by<br/>Nearby Users")
        D5("Lock Screen<br/>Medical Card")
        D1 --> D3
        D2 --> D3
        D1 --> D5
        D3 ~~~ D4
    end

    subgraph L1["Layer 1: Offline Decision Kernel (On-Device AI)"]
        direction TB
        A1("User Text Input<br/>Voice: TBD") --> A2("On-Device LLM<br/>FunctionGemma 270M<br/>Gemini Nano")
        A2 --> A3("Intent Parser<br/>Function Calling")
        A3 --> A4("Decision Engine<br/>Rule + LLM Hybrid")
        A4 --> A5("Action Executor<br/>UI Alert<br/>TTS: TBD")
        A6("Offline Knowledge Base<br/>Shelters / Hospitals<br/>Routes") --> A4
        A7("Battery Monitor") --> A4
    end

    subgraph L2["Layer 2: Energy-Aware Survival Butler"]
        direction TB
        C1("Battery Monitor<br/>Level / Temp<br/>Drain Rate") --> C2("Survival Time<br/>Estimator<br/>Remaining Hours")
        C2 --> C3("Energy Allocation<br/>Advisor<br/>LLM Natural-Language<br/>Output")
        C3 --> C4("Auto Power Mode<br/>Airplane Mode<br/>Low-Power UI")
    end

    L3 -- "SOS alerts" --> L1
    L1 <-- "Energy advice" --> L2
    end

    style ARCH fill:#0d0d0d,stroke:#0d0d0d
```
---

## 5. Technical Approach, Reliability & Safety

### Designed for Offline Operation

* **Platform:** Native Android application using **Kotlin** and **Jetpack Compose**.
* **AI Runtime:** **FunctionGemma 270M** (primary) running fully on-device for function calling, with **Gemini Nano** via Android AICore as the fallback.
* **Agent Architecture:** A single, bounded agent combines planning with approved tool calls. Kotlin validates tool inputs, permissions, and state changes.
* **Persistence:** **Room / SQLite** stores missions, tasks, inventory, installed library manifests, and conversation summaries on the device.
* **Zero Backend Dependency:** Core mission, knowledge, and AI flows are designed to run locally after setup.

### Knowledge & Library Schema

Curated offline libraries stored locally with SQLite full-text search (FTS) and metadata indexing:

```json
{
  "library_id": "core_first_aid_v1",
  "domain": "first_aid | shelter | water | flora_hazards",
  "title": "Wilderness First Aid & Trauma",
  "version": "1.0.0",
  "region_tags": ["north_america", "temperate_forest"],
  "season_tags": ["all_seasons"],
  "entries": [
    {
      "text": "Reviewed, concise procedural guidance...",
      "illustration_asset": "assets/diagrams/ankle_wrap.png",
      "source_citation": "Wilderness Medical Reference, Sec. 4.2",
      "safety_policy": "STANDARD_GUIDANCE"
    }
  ]
}
```

### Safety & Trust Commitments

> [!CAUTION]
> **Strict Foraging & Medical Boundaries:** Even when a regional flora/fungi library is installed, DSI will **never** confirm wild mushrooms or unknown plants as safe to eat, and will **never** claim reliable medical diagnosis or medication advice. Instead, it surfaces reviewed hazard warnings (such as toxic lookalike risks), displays reference illustrations, and pivots the mission toward hydration, energy conservation, shelter, and signaling.

* **Citation Grounding:** Ground guidance in reviewed library entries; cite library and source where available.
* **Explicit Knowledge Boundaries:** Explicitly flag when a query falls outside installed libraries rather than presenting model-generated guesses as verified facts.
* **Permission & Tool Validation:** Require explicit user permission and actual device results for location/sensor tools; validate structured plans and tool calls before mutating mission data.
* **Resilient Fallback:** Provide full access to installed libraries, illustrations, and mission state if model initialization fails or device memory is constrained.
* **Clear Disclaimer:** Make clear that the app is an emergency aid, not a substitute for professional emergency services or trained medical help when available.

---

## 6. MVP Service Levels & Delivery Commitments

### Measurable MVP Targets

> *Note: These are **engineering targets to validate on the selected 6–8 GB Android test device**, not claims of guaranteed performance across all phones.*

| Area | MVP Commitment / Acceptance Target |
| :--- | :--- |
| **Offline operation** | Core AI, library search, mission, and inventory flows work in airplane mode after one-time model and content setup. |
| **Network independence** | No network request is required for core runtime flows. |
| **UI & mission load** | Target dashboard cold start **< 2 seconds** so installed libraries and active missions are immediately accessible while the model initializes asynchronously. |
| **AI responsiveness** | Target first streamed token within **2 seconds** on a validated 6–8 GB device once the model is loaded in memory; measure and report actual cold-load and warm-session results. |
| **Routine answers** | Target a concise response within **15 seconds** for defined test prompts on the validated device. |
| **Agent control** | Maximum **3 tool-call rounds** per request; no autonomous background agent loop. |
| **Mission persistence** | Mission and task changes are saved locally and recover after app restart. |
| **Power use** | No continuous GPS, microphone, camera, or background inference; optional sensors are activated on demand. |
| **SOS alerts** | Manual trigger only; each alert carries profile, medical info, and last known coordinates; received alerts surface in the UI. |
| **Graceful degradation** | Installed libraries, illustrations, mission state, and inventory remain accessible if AI inference fails or memory pressure occurs. |
| **Safety** | Tool calls are validated; safety-critical content is source-grounded, reviewed before inclusion, and bound by strict refusal policies for high-risk identification/diagnosis. |

### Six-Day MVP Delivery Plan

| Day | Focus Area | Key Deliverables |
| :--- | :--- | :--- |
| **Day 1** | `Core` | Android foundation, FunctionGemma 270M / Gemini Nano integration, and offline inference proof on target device. |
| **Day 2** | `Core` | Agent tool registry, library manifest schema, SQLite FTS search (with region/season tags), and source citations. |
| **Day 3** | `Core` | Mission creation, structured plans, task tracking, and Room persistence. |
| **Day 4** | `Core + SOS` | Inventory and emergency profile; one-way SOS alerts (send & receive); on-demand GPS and compass *(stretch if Day 1–3 require extra hardening)*. |
| **Day 5** | `Polish` | Minimal Compose UI (including offline library browser), error/fallback handling, low-battery behavior, and memory/latency profiling. |
| **Day 6** | `Validation` | Airplane-mode, restart, performance, and end-to-end scenario testing; prepare demonstration. |

### What Success Looks Like

A user can download or verify their offline libraries, switch to airplane mode, describe an emergency, receive guidance grounded in local library citations, create a prioritized mission, update supplies and task progress, raise an SOS alert, and reopen the app with the mission intact.

---

## 7. Interactive Mockup

Open the [live interactive demo](https://its-just-pritam.github.io/dsi-iqoo-saviours/) or open [`mockups/dsi-demo.html`](mockups/dsi-demo.html) in a browser and pick a feature clip from the menu.

| Key | Action |
| :--- | :--- |
| `Space` | Play the current clip |
| `←` / `→` | Previous / next clip |
| `R` | Restart the current clip |
| `M` / `Esc` | Show or hide the clip menu |

> [!TIP]
> Link straight to a clip with `#clipN` (e.g. `dsi-demo.html#clip3`), and change playback speed with `?speed=2`.

---

<div align="center">

**DSI (Disaster Survival Intelligence) — Clear next steps. Local intelligence. No network required after setup.**

</div>