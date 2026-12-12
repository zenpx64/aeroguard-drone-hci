# AeroGuard — Disaster Response Drone Mission Control Interface

Human-centered mission control interface for disaster-response drone operations, developed for **Applied Human–Computer Interaction** (FAST-NUCES Islamabad, Fall 2026 — Project 3: *Disaster Management through Drones*).

- **Team (Section D):** Zainab Nisar (`24I-0838`), Danial Amin (`24I-0669`), Ahmed Hussain (`24I-0636`)
- **Interactive Prototype:** [AeroGuard Figma Design](https://www.figma.com/design/K2ExfM0iItrQmFQNzEJp2U/AeroGuard?node-id=0-1&t=mselhzuW1vNieQJr-0)

> **Scope & simulation notice:** AeroGuard is an interactive Figma design prototype (`S1`–`S17` mission states and safety/recovery flows). Map layers, thermal imagery, aircraft telemetry, and rescue handoff receipts are simulated demonstration states, not a live connected UAV ground control station.

---

## Problem & Target Users

Emergency drone operators work under time pressure, changing weather, degraded GPS/communications, and strict battery constraints while coordinating with incident command and ground rescue teams. Crowded displays or competing alerts increase cognitive load and risk unsafe launch decisions or delayed survivor handoffs.

- **Primary user:** Trained emergency-response drone operator or monitoring officer supervising search coverage, aircraft health, thermal/RGB detections, and coordinate handoff to field teams.
- **Explicit boundary:** Civilians are beneficiaries of rescue operations, not interface users. *(An early Assignment 2 draft explored a citizen-requester concept in `Persona_and_Video_Script.docx`, before the team aligned the formal Assignment 2 report and prototype around the trained operator role.)*

---

## User Research & Requirements

Requirements were grounded in four practitioner interviews/chats (`I1`–`I4`):

| ID | Participant Background | Evidence Format | Key Contributions & Limitations |
| --- | --- | --- | --- |
| `I1` | Police Communication Officer (7 years, Punjab Safe Cities Authority); 2025 Muzaffargarh flood-rescue drone operations | Live video interview (transcribed & translated) | Thermal night detection, GPS coordinate handoff to rescue boats, ~20% battery return threshold, Return-to-Home on link loss, danger-based urgency prioritization |
| `I2` | UAS Air Traffic Control Officer, pilot, and aerospace engineer | Written interview | Route planning, satellite/GPS degradation warnings, pause/manual fallback before resuming |
| `I3` | Certified drone pilot (DJI Matrice 4T) & disaster-risk practitioner | Written interview | Pre-flight checks, weather limits, marking damaged infrastructure/flooded areas, glanceability under pressure *(primary experience in mapping/surveillance)* |
| `I4` | GIS / remote-sensing analyst | Written chat | Monitoring cues (urgency, confidence, accessibility) *(explicitly reports no direct drone-piloting experience; treated as proxy evidence)* |

From these interviews, the team derived **10 consolidated findings (`F1`–`F10`)**, a composite operator persona (**Ayesha Khan**, illustrative demographics tied to `I1`–`I3` operational needs), and **18 functional requirements (`FR-01`–`FR-18`)** spanning authentication, incident selection, offline maps, aircraft readiness, no-fly-zone route validation, pre-flight gating, live monitoring, survivor verification/handoff, hazard detours, critical battery handling, failsafes, and post-mission summary.

---

## Design Process & Prototypes

### 1. Low-Fidelity Paper Prototype (`HCI_A2/prototype/`)

A two-sheet hand-drawn prototype mapped the end-to-end operator journey and explicit error/recovery branches before high-fidelity UI work:

- **Sheet 1 (`S1`–`S6b`):** Operator sign-in (`S1`/`S1e`), incident selection (`S2`/`S2e`), disaster map & offline fallback (`S3`/`S3e`), drone fleet assignment (`S4`/`S4e`), flight-path planning with no-fly-zone and out-of-bounds recovery (`S5`/`S5e1`/`S5e2`/`S5b`), and pre-flight system checks with launch gating and diagnostic failure recovery (`S6`/`S6a`/`S6e`/`S6b`).
- **Sheet 2 (`S7`–`S17`):** Live Mission Home (`S7`), Survivor Verification & Rescue Handoff (`S8a`–`S10`, false-detection dismissal `S8a-err`, victim contact panel `S8b`), Hazard Alert & Detour Planning (`S11`–`S12b`, invalid-route error `S12a-err`), plus battery warnings (`S13`–`S15`), degraded GPS/link branches (`S-deg`, `S-err2`), emergency stop (`E-STOP`), and mission summary (`S17`).

| Sheet 1 — Setup & Pre-Flight (`S1`–`S6b`) | Sheet 2 — Live Mission, Survivor & Hazard Flows (`S7`–`S12b`) |
| :---: | :---: |
| ![Low-Fidelity Sheet 1](HCI_A2/prototype/20261008_162105.jpg) | ![Low-Fidelity Sheet 2](HCI_A2/prototype/PXL_20261012_182406717~2.jpg) |

### 2. High-Fidelity Interactive Figma Prototype

The Figma prototype translates the two-sheet architecture into a dark-mode mission-control dashboard (`TRAINING SIMULATION` banner, persistent left navigation across *Overview*, *Incident Map*, *Drone Fleet*, *Route Planner*, *Live Mission*, *Detections*, and *Reports*, and a persistent bottom telemetry strip).

| Drone Fleet Assignment (`S4`) | Flight Path Planner (`S5`) |
| :---: | :---: |
| ![Drone Fleet Assignment](docs/images/drone-fleet-assignment.png) | ![Flight Path Planner](docs/images/flight-path-planner.png) |
| **Thermal Survivor Detection (`S8a`)** | **Landing Confirmation (`S17`)** |
| ![Thermal Survivor Detection](docs/images/survivor-detection-thermal.png) | ![Landing Confirmation](docs/images/landing-confirmation.png) |

*(Screenshots above are captured directly from the team's 5-minute prototype walkthrough recording `i240636_i240669_i240838_HCIFINAL/HCI project.mp4`.)*

---

## Usability Principles & Inspection

In Assignment 3 (`AEROGUARD_Assignment_3_Ready_for_Screenshots.docx`), the interface was mapped against **Shneiderman's 8 Golden Rules (`S1`–`S8`)** and **Nielsen's 10 Usability Heuristics (`N1`–`N10`)**, explicitly separating overlapping criteria:

- **Consistency & Standards (`S1`, `N4`):** Persistent sidebar structure, labels, and active-section state across `S3`–`S7`; conventional `+`/`−` map zoom controls.
- **Efficiency & Shortcuts (`S2`, `N7`):** Guided multi-step mission setup for new launches coexists with a direct *Live Mission* sidebar jump for an already active mission.
- **Feedback vs. Closure (`S3`, `S4`):** Immediate highlight state changes when selecting rescue priority (`CRITICAL` / `HIGH` / `MODERATE`) vs. explicit handoff-confirmed state upon completing coordinate transmission.
- **Error Prevention vs. Recovery (`N5`, `S5`, `N9`):** Launch controls remain gated until pre-flight checks pass (`S6`); restricted-zone waypoints trigger inline correction (`S5e1`); failed diagnostics isolate the failing check with *Retry diagnostics* and *Cancel launch* (`S6e`).
- **Control, Reversal & Memory Load (`S6`, `S7`, `S8`, `N6`):** Pause/Resume controls during live monitoring, explicit route approval rather than forced auto-routing, persistent mission/telemetry strip across views, and visible aircraft capability checklists (`AG-04` thermal vs. `AG-02` charge vs. `AG-06` offline).

### Current Project Status & Evidence Limits
- **Completed:** User research (`I1`–`I4`), Assignment 2 report & low-fidelity paper prototypes, high-fidelity interactive Figma prototype, and 5-minute walkthrough recording (`HCI project.mp4`).
- **In progress / incomplete in local files:** `AEROGUARD_Assignment_3_Ready_for_Screenshots.docx` contains the written heuristic evaluations for all 18 principles (`S1`–`S8`, `N1`–`N10`) with placeholder team metadata and screenshot slots awaiting final annotated Figma captures.
- **No fabricated metrics:** No formal quantitative usability test scores, SUS ratings, or field deployment metrics are claimed.

---

## Repository Structure

```text
AeroGuard/
├── Project Description (Updated).pdf                  # Course brief (Project 3: Disaster Management through Drones)
├── Applied_HCI_Project_Rubric updated.docx            # Final project rubric
├── Applied_HCI_Assignment_3.docx                      # Assignment 3 brief (Shneiderman & Nielsen)
├── AEROGUARD_Assignment_3_Ready_for_Screenshots.docx  # Drafted 18-principle evaluation (awaiting screenshots)
├── HCI_A2/
│   ├── Assignment 2/
│   │   ├── Assignment2_HCI .pdf                       # Submitted Assignment 2 report (anonymized I1–I4 summaries)
│   │   └── HCI downloads/                             # Assignment brief, rubric, persona script, storyboard frames
│   │   # (Raw interview transcripts/chats & unredacted screenshots excluded via .gitignore for participant privacy)
│   └── prototype/                                     # Hand-drawn Sheet 1 & Sheet 2 scans
├── i240636_i240669_i240838_HCIFINAL/
│   ├── figma_link.txt                                 # Link to interactive Figma prototype
│   └── HCI project.mp4                                # 5-minute prototype video (excluded in .gitignore >100 MB)
├── docs/
│   └── images/                                        # High-fidelity prototype screenshots
├── .gitignore
└── README.md
```

---

## How to View the Prototype

1. Open the interactive design in Figma via `i240636_i240669_i240838_HCIFINAL/figma_link.txt` and switch to **Present** mode.
2. Follow the primary mission flow (*Overview → Incident Map → Drone Fleet → Route Planner → Pre-flight Checks → Live Mission → Detections → Rescue Handoff → Landing Confirmation*) or explore the pre-flight error (`S6e`), no-fly-zone (`S5e1`), and severe weather (`S11`) branches.
