# 🎵 Spotify Local Live Event Discovery (MVP)

> **Product Management Internship — Take-Home Assessment**  
> Translating listener taste graphs and city location into hyper-local concert discovery and frictionless ticket handoffs.


## ⚡ 60-Second Executive Summary

* **The Problem:** Millions of listeners stream touring and independent artists daily on Spotify, yet **over 65% of concertgoers discover local live shows only after tickets sell out** because event discovery is fragmented across Instagram, group chats, and third-party ticketing platforms.
* **Target Beachhead Persona:** **Aarav (23)** — An everyday metro-city indie/touring music listener (60+ mins/day on Spotify) who attends 2–4 gigs a year but misses Early Bird sales due to fragmented event discovery.
* **MVP Solution:** Surface personalized local concerts directly inside high-intent Spotify surfaces—a **Home Feed "Concerts Near You" shelf** and an **Artist Page "On Tour Near You" module**—powered by city location and listening affinity, with a deep-linked handoff to official ticketing partners (e.g., BookMyShow, District).
* **North Star Metric:** **Weekly Qualified Ticket Click-Throughs (WQTC)** — unique weekly listeners who tap `Find Tickets` and load the partner checkout page, protected by **Daily Audio Streaming Minutes** as a core guardrail.

## 🧭 Repository Navigation

| Artifact | Path / Link | Description |
| :--- | :--- | :--- |
| **Product Requirements Document** | [`docs/PRD.md`](docs/PRD.md) | Full problem framing, RICE prioritization, user stories, functional specs, edge cases, and analytics schema. |
| **Wireframes & User Flow** | [`wireframes/`](wireframes/) | End-to-end user journey, Home/Artist entry points, ticket handoff, and empty/location-denied states. |
| **Parent Epic & Sprint Tasks** | [GitHub Issues Board](../../issues) | Standardized `.github/ISSUE_TEMPLATE/` templates, Parent Epic (`#1`), and P0 child tasks (`#2`–`#5`). |
| **Release Roadmap** | [GitHub Milestones](../../milestones) | Phased execution across Discovery & Design, MVP Core Build, and QA & Beta Launch. |

## 🖼️ User Flow & Wireframe Previews

### 1. End-to-End User Journey
![User Flow](wireframes/01-user-flow.png)

### 2. Entry Points (Home Shelf & Artist Page)
![Entry Points](wireframes/02-discovery-entry-points.png)

### 3. Event Detail Sheet & Partner Handoff
![Event Detail & Handoff](wireframes/03-event-detail-handoff.png)

### 4. Empty & Location-Denied Edge States
![Edge States](wireframes/04-empty-and-edge-states.png)

## 🗂️ Repository Structure

```text
pm-internship-assignment/
├── README.md                      # 60-second executive overview & quick links
├── docs/
│   └── PRD.md                     # Complete Product Requirements Document
├── wireframes/                    # Exported PNG wireframes & user flow diagrams
│   ├── 01-user-flow.png
│   ├── 02-discovery-entry-points.png
│   ├── 03-event-detail-handoff.png
│   └── 04-empty-and-edge-states.png
└── .github/
    └── ISSUE_TEMPLATE/
        ├── epic.md                # Standardized template for raising a Parent Epic
        └── task.md                # Standardized template for Engineering/Design Tasks
