<div align="center">

![Logo](1797338733725.png)

# DSI — Disaster Survival Intelligence

### *Your offline survival copilot — works when the network doesn't*

![Platform](https://img.shields.io/badge/Platform-Android--First-3DDC84?style=flat-square&logo=android&logoColor=white)
![Architecture](https://img.shields.io/badge/Mode-Offline--First-0969DA?style=flat-square)
![AI Runtime](https://img.shields.io/badge/AI-FunctionGemma%20270M%20%7C%20LiteRT-8A2BE2?style=flat-square)
![Hackathon](https://img.shields.io/badge/iQOO%20Builders%20Cup-Open%20Category-E11D48?style=flat-square)
![Stage](https://img.shields.io/badge/Stage-Ideation%20Submission-F59E0B?style=flat-square)

</div>

> [!IMPORTANT]
> **The Promise:** Practical, context-aware emergency guidance and nearby coordination on your phone, with no internet, no cloud services and no live support agent. Everything runs on the phone, in airplane mode.

---

## 📑 Table of Contents

- [1. The Problem: Emergencies Don't Wait for Connectivity](#1-the-problem-emergencies-dont-wait-for-connectivity)
- [2. The Solution: DSI](#2-the-solution-dsi)
- [3. User Flow](#3-user-flow)
- [4. Core Modules & Scope](#4-core-modules--scope)
- [5. Functional Architecture](#5-functional-architecture)
- [6. Safety & Trust](#6-safety--trust)
- [7. MVP Service Levels & Delivery Plan](#7-mvp-service-levels--delivery-plan)
- [8. iQOO Builders Cup Alignment](#8-iqoo-builders-cup-alignment)
- [9. Design Convictions](#9-design-convictions)

---

## 1. The Problem: Emergencies Don't Wait for Connectivity

Natural disasters, internet shutdowns, trail accidents and travel emergencies can cut a person off from the network just when the information and tools they need matter most. Without a network the danger is not only *not knowing what happened*. Four problems hit at the same time: **no clear decision, no way to find people, no access to resources, no way to save energy.**

| Layer | What breaks | Real-world impact |
| :--- | :--- | :--- |
| **1. Information vacuum** | Warnings don't arrive, online maps don't load, and nothing can be checked. | People freeze between "stay or go?" and "which way?". **Not knowing what to do is more dangerous than not knowing what happened.** Advice that does exist is scattered across apps and documents, and generic advice ignores the people, supplies and surroundings involved. |
| **2. Coordination breakdown** | No calls, no live location, no way to report safety. | Groups get separated. People who need help can't be found, and people who can help don't know where to go. |
| **3. Resource disconnection** | Digital payments, charging-point lookups and medical records fail. | Bystanders can't see an injured person's allergies or blood type. People don't know where power, water or a shelter is. |
| **4. Energy depletion** | Panic use and constant signal searching drain the battery. | **When the phone dies, offline AI, stored data and coordination all go with it.** Stress also makes long articles and chatty bots useless. People need short, prioritized actions. |

> [!TIP]
> **The Opportunity:** One dependable, offline-first companion that turns trusted survival information, nearby people and the phone's own battery budget into a clear list of next actions.

*Out of scope:* offline payments. DSI acknowledges this pain point but does not try to solve it.

---

## 2. The Solution: DSI

### An Offline AI Mission Companion

**DSI (Disaster Survival Intelligence)** combines:
- a small on-device AI, the **Offline Survival Copilot**, wrapped in a rule-based safety layer
- bundled offline **libraries** (procedures) and **facility datasets** (places)
- a lightweight **mission manager**
- **nearby phone-to-phone messaging**
- an **energy budget advisor**

> [!TIP]
> DSI is described from two angles. The **[User Flow](#3-user-flow)** shows the journey a person takes through the app. The **[Functional Architecture](#5-functional-architecture)** shows the modules, data and platform components that carry out that journey.

### Primary Scenario: Trail Emergency Walkthrough

> Before a weekend trek in the **Western Ghats**, two hikers install DSI with the regional *First Aid*, *Shelter*, *Water & Signaling* and *Flora & Hazards* libraries and the district **facility pack** (forest checkposts, ranger posts, PHCs). Night falls on the trail. They have no cell signal, 1 litre of water, a headlamp and one twisted ankle. They switch to **airplane mode** and describe the situation in **DSI**.
>
> DSI pulls first-aid and overnight-shelter passages with labelled illustrations. It creates a prioritized mission: *stabilize ankle*, *assess shelter before full dark*, *ration water*. It logs their inventory. On request it gives the **bearing and distance to the nearest ranger post** (for example *"2.1 km, bearing 48° NE"*), worked out on the phone from GPS and the facility pack, with no map tiles. It also warns that battery left at the current drain rate is shorter than the walk.
>
> One hiker goes ahead to look for a signal. The two phones stay in touch over **nearby phone-to-phone messaging**: the other hiker's typed `SOS` and `NEED_WATER` messages arrive, and DSI summarizes them. When the hikers mark the shelter task complete and record water down to 300 ml, **DSI** proposes an updated plan.

### Secondary Scenario: Flood or Internet Shutdown

> During a flood with mobile data cut, a family member is separated in a crowded area. DSI on each phone exchanges typed SOS and status messages with nearby phones (`ROAD_STATUS: east road flooded`, `NEED_WATER: 3`). DSI turns them into a short local situation report and shows the bearing to the nearest listed relief shelter. If the user is incapacitated, an **emergency info card** is available on the lock screen.

### The Differentiator: A Mission, Not Just a Chatbot

A conventional chatbot answers one question at a time. Mesh apps only *transmit* messages. **DSI** keeps a local picture of the situation (mission, people, supplies, tasks, battery budget and nearby status reports), so its guidance changes as the situation does.

> [!NOTE]
> **Product Principle:** The AI recommends. Rules check it. The application executes. The LLM handles language and structured intent; it never invents facts, places or facility IDs. Missions, libraries, facility bearings, SOS and the emergency card all keep working when the model is not loaded.

---

## 3. User Flow

The journey a person takes through DSI, from preparation to an ongoing mission.

### Offline-First Mission Loop

```mermaid
flowchart TD
    A["1. Pre-Trip Prep (Optional)<br/>Download regional & domain offline libraries"] --> B["2. Situation Input<br/>Describe incident, group details & supplies"]
    B --> C["3. Local Retrieval<br/>SQLite FTS searches passages & illustrations"]
    C --> D["4. Mission Plan<br/>AI generates prioritized, citation-backed tasks"]
    D --> E["5. Device Tools<br/>On-demand GPS & Compass with permission"]
    E --> F["6. Track & Reassess<br/>Log completed tasks & supply changes"]
    F -->|Dynamically updates plan| D
```

### How It Works

1. **Prepare before you go (optional)** — Download domain- and region-specific survival **libraries** (e.g., *First Aid*, *Shelter*, *Water & Signaling*, *Regional Flora & Hazards*) indexed by location and season.
2. **Understand the situation** — The user describes what happened, who is with them, and what resources they have.
3. **Retrieve trusted guidance** — The app searches installed local libraries for relevant passages, illustrations, and source references.
4. **Create a mission** — The AI proposes prioritized, actionable tasks grounded in installed library citations.
5. **Use device capabilities when needed** — For example, retrieve GPS coordinates or a compass heading with user permission.
6. **Track and reassess** — Completed tasks and changed circumstances update the mission; the app can propose a revised plan.

---

## 4. Core Modules & Scope

| # | Module | What it does | Problem layer solved |
| :--- | :--- | :--- | :--- |
| 1 | **Decision Kernel** (Offline Survival Copilot) | Turns natural-language input into structured tool calls with FunctionGemma 270M. Rules apply hard constraints before and after the model. Answers cite **library, section and source**, and say so explicitly when no local match exists. | Information vacuum |
| 2 | **Mission & Inventory** | Prioritized tasks with `pending`, `in-progress`, `completed` and `blocked` states. Records the people in the group, their supplies and quantities. Reassesses when facts change. Survives app restarts. | Information vacuum, resource disconnection |
| 3 | **Energy Butler** | Converts battery %, drain rate and temperature into **time left to act**, for example *"2 h left, shelter is 1.5 h away; leave now."* Gives on-demand advice and switches the app to low-battery mode. | Energy depletion |
| 4 | **Mesh Relay** | Exchanges typed SOS and status messages with nearby phones over Bluetooth and Wi-Fi Direct (Nearby Connections), with no internet. The AI summarizes what it receives into a local situation report. | Coordination breakdown |
| 5 | **Emergency ID** | An encrypted profile with blood type, allergies, conditions and contacts. Shows a minimal **emergency info card** on the lock screen. The user can opt to attach fields to an SOS. | Resource disconnection (medical info) |

**Offline device tools used by these modules:**
- GPS coordinates and compass heading, on demand.
- **Bearing and distance to the nearest facility** (shelter, hospital, water, power or charging point), calculated on the phone from the bundled facility pack. No map tiles needed.

### Scope (single source of truth)

| Tier | Features |
| :--- | :--- |
| **MVP (6 days)** | Text-first Decision Kernel (FunctionGemma 270M + rules); bundled core library pack and one curated district facility pack (with extensible manifest); local retrieval with citations; mission tracking; inventory and profile; GPS, compass and bearing to facility; single-hop mesh SOS and status messages with AI summary; energy estimator and low-battery mode; emergency info card; no-LLM fallback (Tier 0). |
| **Stretch** | Multi-hop relay through a third phone; opt-in *Guardian* check-in timer that sends SOS if not cancelled; text-to-speech guidance and offline voice input; Gemma 4 E2B enhanced tier on phones with 8 GB+ RAM. |
| **Post-MVP** | Automatic fall detection; offline map tiles; downloading library packs from a catalog; camera features; multiple languages; offline payment guidance. |

---

## 5. Functional Architecture

How DSI is built: the modules, data and Android components behind the [User Flow](#3-user-flow). This architecture comes from the iQOO Builders Cup planning session (Decision Kernel, Mesh Relay, Energy Butler, Emergency ID), combined with the Mission & Inventory module from the original design.

### 5.1 Model Tiers & the Rule Safety Layer

| Tier | Runs on | What it does |
| :--- | :--- | :--- |
| **Tier 0: no LLM** | Every supported phone, and whenever the model is not loaded | Rules, library browsing and search, mission templates, facility bearing, mesh SOS, energy estimates, emergency card |
| **Tier 1: FunctionGemma 270M** *(primary)* | Phones with 4 GB+ RAM (to be confirmed on our iQOO test phones) | Intent parsing, structured function calls, filling mission templates, short explanations |
| **Tier 2: Gemma 4 E2B** *(stretch)* | Phones with 8 GB+ RAM | Richer wording and summaries, using the same tools and the same rule layer |

Each request goes through: **pre-rules → model (at most 3 tool-call rounds) → post-validator → execute.** The validator rejects any facility ID, library citation or task state change that does not exist in local data, and falls back to the next valid candidate or to a Tier 0 template.

### 5.2 Component Diagram

```mermaid
flowchart TB
    subgraph UI["Presentation: Jetpack Compose"]
        U1["Chat & Mission Dashboard"]
        U2["Library Browser"]
        U3["Compass / Bearing View"]
        U4["Mesh Status & Emergency Card"]
    end

    subgraph KERNEL["Decision Kernel"]
        K1["Pre-Rules<br/>battery, high-risk intents"]
        K2["FunctionGemma 270M<br/>LiteRT, intent + tool calls"]
        K3["Post-Validator<br/>IDs, citations, state changes"]
        K1 --> K2 --> K3
    end

    subgraph TOOLS["Tool Registry: Kotlin, permission-checked"]
        T1["Library Search"]
        T2["Facility Finder"]
        T3["Location & Compass"]
        T4["Mission & Inventory"]
        T5["Energy Butler"]
        T6["Mesh Relay"]
        T7["Emergency ID"]
    end

    subgraph DATA["Local Data"]
        D1[("Room / SQLite<br/>missions, tasks, inventory, people")]
        D2[("Library FTS + Facility Pack")]
        D3[("Keystore-encrypted Profile")]
    end

    subgraph PLATFORM["Android Platform"]
        P1["LiteRT runtime"]
        P2["Nearby Connections<br/>Bluetooth + Wi-Fi Direct"]
        P3["Fused Location & Rotation Vector Sensor"]
        P4["BatteryManager & Thermal API"]
        P5["Notifications / Lock-screen Card"]
    end

    UI --> KERNEL
    UI --> TOOLS
    K3 --> TOOLS
    K2 --> P1
    T1 --> D2
    T2 --> D2
    T4 --> D1
    T7 --> D3
    T3 --> P3
    T5 --> P4
    T6 --> P2
    T7 --> P5
    T6 --> K2
```

### 5.3 Module Decisions

| Module | Technical choice | Why |
| :--- | :--- | :--- |
| Decision Kernel | FunctionGemma 270M on LiteRT, fine-tuned on the DSI tool registry, plus rule pre- and post-checks | Small, fast and low on memory and battery, so it can run on far more phones than a 2B+ model. Rules and templates do the reasoning-heavy work the model is weak at. |
| Retrieval | SQLite FTS over curated library entries; facility lookup by type and distance | Deterministic, explainable and cheap. Every answer carries a citation. |
| Mission & Inventory | Room entities; plans built from vetted task templates | State survives restarts and works without the model. |
| Mesh Relay | Nearby Connections `P2P_CLUSTER`, single-hop; message format already carries `ttl` and `hop_count` | Bluetooth and Wi-Fi Direct with no internet or setup server. Multi-hop relay is a stretch goal, added in the app layer. |
| Energy Butler | Rule-based estimator from `BatteryManager` and the thermal status; the model only phrases the advice | Deterministic numbers. Runs in under 1 s with no model. |
| Emergency ID | Keystore-encrypted profile; public-visibility notification and a `showWhenLocked` card | Minimal disclosure; readable by a bystander without unlocking the phone. |
| Navigation | Haversine distance plus initial bearing, adjusted for magnetic declination (`GeomagneticField`); sunset time computed on the phone | Gives "walk 2.1 km NE" without map tiles. |

### 5.4 Data Model

<details>
<summary><strong>📐 View entity diagram</strong></summary>

```mermaid
erDiagram
    MISSION ||--o{ TASK : contains
    MISSION ||--o{ PERSON : involves
    MISSION ||--o{ INVENTORY_ITEM : tracks
    TASK }o--o{ LIBRARY_ENTRY : cites
    TASK }o--o| FACILITY : targets
    LIBRARY ||--o{ LIBRARY_ENTRY : holds
    PEER ||--o{ MESH_MESSAGE : sends
    MISSION {
        string mission_id
        string title
        string status
        long created_at
        string summary
    }
    TASK {
        string task_id
        string mission_id
        string template_id
        int priority
        string state
    }
    PERSON {
        string person_id
        string name
        string notes
    }
    INVENTORY_ITEM {
        string item_id
        string name
        float quantity
        string unit
    }
    LIBRARY {
        string library_id
        string domain
        string version
    }
    LIBRARY_ENTRY {
        string entry_id
        string section
        string text
        string source_citation
        string safety_policy
    }
    FACILITY {
        string facility_id
        string type
        double lat
        double lon
        string status
        string source
        long verified_at
    }
    PEER {
        string peer_id
        long last_seen
    }
    MESH_MESSAGE {
        string msg_id
        string type
        int ttl
        int hop_count
        long created_at
    }
```

The emergency profile (blood type, allergies, conditions, contacts) is kept outside Room, encrypted with Android Keystore. Battery samples are kept in a short in-memory buffer used to calculate the drain rate.

</details>

### 5.5 Knowledge Schemas

<details>
<summary><strong>📚 View library & facility pack schemas</strong></summary>

**Guidance library** (procedures):

```json
{
  "library_id": "core_first_aid_v1",
  "domain": "first_aid | shelter | water_signaling | flora_hazards",
  "title": "Wilderness First Aid & Trauma",
  "version": "1.0.0",
  "region_tags": ["western_ghats", "himalaya", "all_india"],
  "season_tags": ["monsoon", "all_seasons"],
  "entries": [
    {
      "entry_id": "fa_ankle_001",
      "section": "4.2 Ankle sprain",
      "text": "Reviewed, concise procedural guidance...",
      "illustration_asset": "assets/diagrams/ankle_wrap.png",
      "source_citation": "<reviewed source, section>",
      "safety_policy": "STANDARD_GUIDANCE | HAZARD_WARNING_ONLY | REFUSE_IDENTIFICATION"
    }
  ]
}
```

**Facility pack** (places):

```json
{
  "pack_id": "district_pack_v1",
  "region": "<district>",
  "source": "<public dataset, licence verified>",
  "last_updated": "YYYY-MM-DD",
  "facilities": [
    {
      "facility_id": "shelter_0042",
      "type": "shelter | hospital | phc | ranger_post | water | power",
      "name": "Govt. School Relief Shelter",
      "lat": 0.0,
      "lon": 0.0,
      "status": "open | closed | unknown",
      "verified_at": "YYYY-MM-DD"
    }
  ]
}
```

Both pack types are listed in one library manifest. The app shows each pack's `last_updated` date so users can judge how fresh the data is.

</details>

### 5.6 Tool Registry

| Tool | Purpose | Guard |
| :--- | :--- | :--- |
| `search_library(query, domain?)` | FTS passages with citations | Filtered by `safety_policy` |
| `find_nearest_facility(type)` | Nearest valid facility, with distance and bearing | Facility ID must exist and not be `closed` |
| `get_location()` / `get_heading()` | GPS fix and compass heading | Runtime permission; on demand only |
| `create_mission(template_id, params)` | Builds a mission from a vetted template | Template must exist |
| `update_task(task_id, state)` | Changes a task's state | Only valid state transitions allowed |
| `update_inventory(item, quantity)` | Records supply changes | Quantity must be 0 or more |
| `estimate_survival_time(mode?)` | Battery time remaining for a given usage mode | Deterministic; never generated by the LLM |
| `send_mesh_message(type, payload)` | Sends an SOS or status message | Typed messages only; the user confirms each send |
| `show_emergency_card()` | Shows the lock-screen card | Only fields the user has opted to share |

### 5.7 Mesh Message Format

<details>
<summary><strong>📡 View message format</strong></summary>

```json
{
  "msg_id": "uuid",
  "origin_id": "ephemeral-device-id",
  "type": "SOS | NEED_WATER | NEED_MEDICAL | ROAD_STATUS | SAFE | INFO",
  "priority": "HIGH | NORMAL",
  "ttl": 3,
  "hop_count": 0,
  "created_at": 0,
  "location": { "lat": 0.0, "lon": 0.0, "accuracy_m": 0 },
  "payload": "short text",
  "medical": { "blood_type": "opt-in", "allergies": "opt-in" }
}
```

Single-hop in the MVP. `msg_id` deduplication, `ttl` and `hop_count` are already in the format, so the multi-hop relay (stretch) is an app-layer addition that needs no format change. The AI summary is built from counts of typed messages and the model only phrases it, so the model never invents a report.

</details>

### 5.8 Energy Estimator

```
drain_rate(mode)    = observed %/min (moving average), seeded by a per-mode profile measured on-device
survival_min(mode)  = battery_pct / drain_rate(mode)
thermal_factor      = 1.0 normally; > 1.0 when PowerManager thermal status ≥ SEVERE
time_to_target_min  = distance_to_facility / walking_speed (+ terrain margin)
advice              = rules compare survival_min, time_to_target_min and minutes to sunset
```

Escalation levels:
1. **Advice**, worded by the model.
2. **Warning banner.**
3. **The app reduces its own drain**: unloads the model, duty-cycles the mesh, switches to a dark, minimal UI, and opens the airplane-mode settings screen for the user.

The user can override any of these.

### 5.9 Android Permissions & Feasibility Notes

- **Permissions:**
  - `ACCESS_FINE_LOCATION`
  - `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`
  - `NEARBY_WIFI_DEVICES` (Android 13+)
  - `POST_NOTIFICATIONS`

  All are requested during setup, before any emergency, so first use needs no network or setup.
- **Airplane mode:** third-party apps cannot switch it programmatically. DSI recommends it and opens the settings screen. Bluetooth can be turned back on while airplane mode is active.
- **Bluetooth:** apps targeting Android 13+ cannot switch it on silently. DSI uses the system enable prompt.
- **Lock screen:** apps cannot write the system lock-screen text. DSI uses a public-visibility notification and a `showWhenLocked` card.
- **Multi-hop:** Nearby Connections is single-hop. Relaying must be built in the app (stretch). Signal-strength-based "walk toward people" guidance is not in scope.
- **Continuous sensors:** no always-on GPS, microphone, camera, accelerometer or background inference. This is why automatic fall detection is post-MVP.

### 5.10 Decision Records

<details>
<summary><strong>🧭 Why these trade-offs</strong></summary>

- **Why FunctionGemma 270M instead of a larger model?** In an emergency, latency, memory and battery matter more than eloquence, and a model that runs on *every* iQOO phone fits disaster response better than one limited to flagships. The known weakness is long reasoning and summarization, which DSI handles by keeping that work out of the model. Rules, templates and typed-message counts do the reasoning; the model parses intent, calls tools and phrases results. Gemma 4 E2B is an optional enhanced tier for 8 GB+ phones.
- **Why not Gemini Nano?** It depends on AICore system support and an over-the-network model download, which breaks zero-network setup, and its availability on iQOO phones is unconfirmed.
- **Why no automatic airplane-mode toggle?** Android does not allow it. Guided prompts plus the app cutting its own drain is the honest design.
- **Why no continuous sensors?** Battery is a survival resource, and OEM background-process killing makes always-on services unreliable. Every sensor is used on demand.
- **Why single-hop mesh first?** It is reliable to demo with two phones in six days. The message format already supports multi-hop.

</details>

---

## 6. Safety & Trust

> [!CAUTION]
> **Strict Foraging & Medical Boundaries:** Even when a regional flora/fungi library is installed, DSI will **never** confirm wild mushrooms or unknown plants as safe to eat, and will **never** claim reliable medical diagnosis or medication advice. Instead, it surfaces reviewed hazard warnings (such as toxic lookalike risks), displays reference illustrations, and pivots the mission toward hydration, energy conservation, shelter, and signaling.

* **Citation Grounding:** Guidance comes from reviewed library entries and cites library, section and source.
* **No Invented Places:** The model cannot create locations, routes or facility IDs. Every place comes from the facility pack and is checked before it is shown.
* **Explicit Knowledge Boundaries:** DSI says clearly when a question falls outside the installed libraries, rather than presenting model guesses as verified facts.
* **Permission & Tool Validation:** Location and sensor tools need explicit user permission and real device readings. Structured plans and tool calls are validated before mission data changes.
* **Minimal Disclosure:** Emergency card and SOS medical fields are opt-in and limited to life-critical information.
* **Resilient Fallback (Tier 0):** Libraries, illustrations, missions, facility bearings, SOS and the emergency card all work if the model fails to load or memory is low.
* **Clear Disclaimer:** DSI is an emergency aid, not a substitute for professional emergency services or trained medical help when they are available.

---

## 7. MVP Service Levels & Delivery Plan

### Measurable MVP Targets

> *Note: These are **engineering targets to validate on our iQOO test phones (4 GB+ RAM floor)**, not guarantees of performance on every phone.*

| Area | MVP Commitment / Acceptance Target |
| :--- | :--- |
| **Offline operation** | Core AI, library search, missions, facility bearing, mesh and inventory all work in airplane mode after the one-time setup. |
| **Network independence** | No core runtime flow needs a network request, including the first launch after setup. |
| **UI & mission load** | Dashboard cold start **< 2 s**, so libraries and active missions are usable while the model loads in the background. |
| **AI responsiveness** | First streamed token **< 1 s** once FunctionGemma 270M is loaded. Cold-load and warm-session times are measured and reported. |
| **Mission plan** | Prioritized mission created **< 5 s** for the defined test scenarios. |
| **Agent control** | At most **3 tool-call rounds** per request; no autonomous background agent loop. |
| **Energy estimate** | Survival-time estimate **< 1 s**, with no LLM involved. |
| **Mesh SOS** | SOS delivered to a connected nearby phone **< 10 s** after the user confirms. |
| **Mission persistence** | Mission and task changes are saved on the phone and recovered after an app restart. |
| **Power use** | No continuous GPS, microphone, camera, accelerometer or background inference; sensors run on demand. |
| **Graceful degradation** | Tier 0 features stay fully usable with the model unloaded. |
| **Safety** | Tool calls are validated. Safety-critical content is source-grounded and reviewed before inclusion. Refusal policies for high-risk identification or diagnosis are enforced. |

<details>
<summary><strong>📏 Measured results (filled in on Day 1 and Day 5)</strong></summary>

| Metric | Device | Result |
| :--- | :--- | :--- |
| Model load time (cold) | iQOO _TBD_ | _to be measured_ |
| Prefill / decode tokens per second | iQOO _TBD_ | _to be measured_ |
| Peak app RAM with model loaded | iQOO _TBD_ | _to be measured_ |
| Battery drain per hour: idle / mesh on / inference | iQOO _TBD_ | _to be measured_ |

</details>

### Six-Day MVP Delivery Plan

| Day | Focus Area | Key Deliverables |
| :--- | :--- | :--- |
| **Day 1** | `Core` | Android foundation, Room schema, library FTS and facility pack, FunctionGemma 270M on LiteRT running offline on the iQOO test phone, baseline measurements. |
| **Day 2** | `Kernel` | Tool registry, FunctionGemma fine-tune / prompt set, rule pre- and post-checks, mission task templates, citations, nearest facility with bearing. |
| **Day 3** | `Mission` | Mission creation, task tracking, inventory, profile and emergency card, compass and bearing UI. |
| **Day 4** | `Mesh` | Nearby Connections single-hop SOS and status messages, typed-message summary. |
| **Day 5** | `Energy & Polish` | Energy estimator and escalation, low-battery mode, Tier 0 fallback, minimal Compose UI including the library browser, memory and latency profiling. |
| **Day 6** | `Validation` | Two-phone airplane-mode end-to-end test, restart and performance tests, demo rehearsal, Office Kit usage log. |

### What Success Looks Like

A user verifies their offline packs and switches to airplane mode. They describe an emergency and get guidance that cites local libraries. They create a prioritized mission, see the bearing and distance to the nearest facility, and exchange an SOS with a nearby phone. They update supplies and task progress, and reopen the app with the mission intact. All of this happens on an iQOO phone with no network.

---

## 8. iQOO Builders Cup Alignment

> *The scoring weights below are from our reading of the competition brief and will be checked against the official rules.*

| Scoring Item | Weight | How DSI Addresses It |
| :--- | :---: | :--- |
| **iQOO Office Kit Usage** | 25% | Used throughout the build: phone-screen mirroring for on-device debugging, file transfer to deploy the model and the library and facility packs, and remote control to show two-phone mesh interaction. Usage is logged on Day 6. |
| **Phone-First Execution** | 25% | Everything runs on the iQOO phone: inference, retrieval, missions, mesh and energy estimation. No cloud, no external hardware. The demo runs entirely in airplane mode. |
| **AI-Native Build** | 20% | AI is the decision interface, not a chat window bolted on: function calling into a validated tool registry, mission planning, situation summaries, and energy advice in plain language. |
| **Problem Fit** | 20% | Each module maps to one of the four problem layers: information vacuum, coordination breakdown, resource disconnection and energy depletion. |
| **Craft & Pitch** | 10% | A clear two-phone demo, honest trade-offs (270M vs 2B+, rules plus LLM, no auto-toggles) and ready answers for cross-examination. |

### Demo Script (5 minutes)

```mermaid
sequenceDiagram
    participant J as Judge
    participant P1 as iQOO Phone A
    participant P2 as iQOO Phone B
    participant AI as Decision Kernel (on-device)
    participant M as Nearby Mesh

    J->>P1: Turn on airplane mode (Bluetooth re-enabled)
    Note over P1,P2: Network fully cut, no cloud
    J->>P1: "Twisted ankle on the trail, 1 L water, battery 15%"
    P1->>AI: FunctionGemma parses intent and calls tools
    AI->>AI: Pre-rules: battery < 20%, add energy advice
    AI->>P1: Mission: stabilize ankle, shelter, ration water (cited)
    P1->>P1: Bearing 48 deg NE, 2.1 km to ranger post, battery lasts ~3 h
    J->>P1: Send SOS
    P1->>M: SOS + location (user confirmed)
    M->>P2: SOS received
    P2->>AI: Summarize nearby messages
    AI->>P2: "1 SOS: injured hiker 2.1 km SW, needs water"
    J->>P1: Open emergency card on lock screen
    P1->>P1: Shows blood type and allergies (opt-in fields)
    J->>P1: Simulate model unavailable
    P1->>P1: Tier 0: mission, bearing, SOS still work
```

<details>
<summary><strong>🎤 Judge Q&A (cross-examination prep)</strong></summary>

- **Why not a bigger model?** A 270M model runs on far more iQOO phones, starts faster and drains less battery. DSI is designed so the model never has to reason about facts on its own: rules and templates do that, and the model handles language and tool calls. Gemma 4 E2B is an optional upgrade on 8 GB+ phones.
- **Hallucinations could be fatal. How do you prevent them?** Rules run before and after the model. The model chooses from local data rather than generating it. A shelter that isn't in the facility pack, or is marked closed, is rejected and the next valid option is used.
- **Why not use the cloud?** When the network is down, the cloud is unavailable. On-device is the point of the product, not a compromise.
- **Isn't this just battery saver?** Battery saver reduces consumption. DSI tells you *how much time you have to act*: "2 h of battery, shelter is 1.5 h away, sunset in 1 h; leave now."
- **Can the app switch airplane mode or Bluetooth itself?** No. Android blocks this for apps. DSI guides the user and cuts its own power use, which is the honest and reliable design.
- **Bluetooth range is short. How do you find people?** In the MVP, nearby phones exchange typed SOS and status messages over Bluetooth and Wi-Fi Direct. The message format already supports multi-hop relay, our stretch goal, to extend reach through other DSI phones.
- **Many mesh apps need internet on first launch.** DSI does all its setup at install time: the model, packs and permissions. First use needs no network.
- **Isn't broadcasting medical data a privacy risk?** Only fields the user opts in to are shared, they are limited to life-critical data, and each SOS is sent only after the user confirms. The profile is encrypted on the phone.

</details>

### Risks & Mitigations

| Risk | Mitigation |
| :--- | :--- |
| 270M model too weak for planning or summaries | Rules and templates carry the reasoning. Fine-tune on the tool registry. E2B tier is a stretch option. Tier 0 always works. |
| On-device latency or memory on lower-end phones | Small model, background loading, and Tier 0 features that never wait for the model. Measured on Day 1. |
| Mesh delivery is unreliable in a live demo | Single-hop between two rehearsed phones, user-confirmed resends, and SOS deduplication. |
| Facility data is outdated | Curated public dataset with a visible `last_updated` and per-record `verified_at`; refreshed whenever a network is available. |
| Battery drains too fast | Energy Butler escalation, no continuous sensors, a duty-cycled mesh, and the model unloaded at low battery. |
| OEM background-process killing | No dependence on background services in the MVP; everything runs in the foreground. |

---

## 9. Design Convictions

Both of our independent planning tracks reached these principles:

1. **Offline-first, proven in airplane mode.** No cloud at runtime.
2. **On-device model**, chosen for latency, memory and battery.
3. **The AI recommends, rules check and the app executes.** The LLM never decides facts.
4. **Grounded in a bundled local knowledge base.** Every place and procedure has a source.
5. **Next actions, not articles.** A mission, not a chatbot.
6. **Battery is a survival resource**, so the design treats it as a hard constraint.
7. **All setup happens at install time.** First use needs no network.
8. **Personal and medical data stay on the phone** and are shared only by explicit opt-in.
9. **Structured tool calls** are the only way the AI changes anything.
10. **Graceful degradation.** The app stays useful when the AI is unavailable.

---

<div align="center">

**DSI (Disaster Survival Intelligence): clear next steps, nearby coordination, local intelligence. No network needed after setup.**

</div>
