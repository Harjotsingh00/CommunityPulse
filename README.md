# 🌿 CommunityPulse
### Community Needs Intelligence & Volunteer Matching System

> A real-time, AI-powered platform that aggregates field reports, digitizes community surveys, and intelligently matches volunteers to urgent local needs — built for NGOs, coordinators, and social impact organizations operating in Ludhiana District and beyond.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Live Demo Features](#live-demo-features)
- [Screenshots — Module Breakdown](#screenshots--module-breakdown)
- [Core Modules](#core-modules)
  - [Dashboard](#1-dashboard)
  - [Survey & Field Report Hub](#2-survey--field-report-hub)
  - [Volunteer Registry](#3-volunteer-registry)
  - [Analytics & Insights](#4-analytics--insights)
  - [Smart Match Engine](#5-smart-match-engine)
- [How the Match Algorithm Works](#how-the-match-algorithm-works)
- [Data Model](#data-model)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Accessibility](#accessibility)
- [Responsive Design](#responsive-design)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**CommunityPulse** is a single-file, browser-based intelligence dashboard designed to solve a critical coordination problem in community development work: **too many unmet needs, too little visibility, and no structured way to match the right volunteers to the right problems.**

The platform serves three primary user groups:

| User | Role |
|---|---|
| 🏢 **NGO Coordinators** | Submit surveys, track field reports, monitor their area's needs |
| 🤝 **Volunteer Managers** | View, filter, and deploy volunteers based on skills and proximity |
| 📊 **District-level Planners** | Analyze coverage gaps, trends, and resource allocation across all areas |

CommunityPulse aggregates data from **8 NGOs across 6 localities** in Ludhiana District — including Sahnewal, Focal Point, Shimlapuri, Dugri, Gill Road, and Model Town — and surfaces critical needs in real time.

---

## Live Demo Features

The application runs entirely in the browser with **no backend or installation required.** Out of the box it demonstrates:

- ✅ Live activity feed that auto-refreshes every 8 seconds with real-time events
- ✅ Fully navigable 5-tab interface (Dashboard → Surveys → Volunteers → Analytics → Match Engine)
- ✅ Interactive survey submission form that dynamically adds new cards to the UI
- ✅ Smart Match Engine that runs scoring and displays ranked volunteer results
- ✅ File upload zone supporting drag-and-drop input
- ✅ Live search and filter across the volunteer registry
- ✅ Chart.js-powered analytics with 4 distinct chart types
- ✅ Toast notifications for all user actions
- ✅ Area-clickable cards that navigate between modules

---

## Core Modules

### 1. Dashboard

**The command center** — the first screen coordinators see when they open the app.

#### Metric Cards (Top Row)

Four color-coded KPI cards give an instant health snapshot:

| Metric | Value | Color Signal |
|---|---|---|
| Critical Needs | 14 active | 🔴 Red |
| Surveys Collected | 247 (across 8 NGOs) | 🟠 Amber |
| Volunteers Ready | 89 available now | 🟢 Green |
| Match Rate | 78% needs fulfilled | 🔵 Blue |

Each card includes a trend badge (e.g., `↑ 3 new today`) to indicate weekly momentum.

#### Area-wise Need Intensity Map

A 6-cell heatmap grid shows need intensity across localities using color-coded progress bars:

- 🔴 **Sahnewal** — 92% urgent, 31 needs
- 🔴 **Focal Point** — 85% urgent, 28 needs
- 🟠 **Shimlapuri** — 71% high, 22 needs
- 🟠 **Dugri** — 60% high, 19 needs
- 🟢 **Gill Road** — 44% medium, 14 needs
- 🟢 **Model Town** — 30% low, 9 needs

Each area card is **clickable** and navigates directly to the Analytics module.

#### Most Urgent Community Needs Panel

A live-sorted list of the top 5 active needs with:
- Category icon (🏥 Healthcare, 💧 Water, 📚 Education, etc.)
- Reporting NGO and number of corroborating surveys
- Urgency pill (Critical / High / Medium / Low)
- Estimated people affected

Clicking any need item navigates directly to the Match Engine for that need.

#### Live Activity Feed

A right-panel auto-refreshing feed that streams real-time events every 8 seconds, including:
- Volunteer match assignments (with match score)
- New field reports and survey batches
- Status upgrades triggered by AI analysis
- New volunteer registrations by zone

---

### 2. Survey & Field Report Hub

**The data ingestion layer** — where raw community data enters the system.

#### File Upload Zone

A drag-and-drop upload zone accepts:
- CSV / Excel files
- PDF reports
- Manual digitized entries

Supports visual drag feedback and triggers upload processing confirmation.

#### Manual Survey Entry Form

A structured form for logging new surveys on the spot with the following fields:

| Field | Input Type | Options |
|---|---|---|
| Organization / NGO | Text input | Free text |
| Area / Locality | Dropdown | Sahnewal, Focal Point, Shimlapuri, Dugri, Gill Road, Model Town, Other |
| Primary Need Category | Dropdown | Healthcare, Education, Water & Sanitation, Food & Nutrition, Women Empowerment, Infrastructure, Livelihood |
| Urgency Level | Dropdown | Critical, High, Medium, Low |
| People Affected | Number input | Estimate |
| Survey Date | Date picker | Auto-defaults to today |
| Description / Key Findings | Textarea | Free-form summary |

On submission, a new survey card is **dynamically prepended** to the survey grid with an animation, and the global survey count metric updates instantly.

#### Survey Cards Grid

Pre-loaded surveys from active NGOs are displayed in a 2-column card grid, each showing:
- Survey title and submitting organization
- Status pill (Active / Processing / Archived)
- Three stats: Responses, Affected population, Urgency level
- Category tags (e.g., Healthcare · Diabetes · Screening)

**Current surveys in system:**
1. Community Health Assessment — Seva Sangh NGO, Sahnewal (87 responses, 620 affected, Critical)
2. Water Quality Field Report — Jal Sewa Trust, Focal Point (42 responses, 1,200 affected, Critical)
3. School Dropout Mapping — Bright Future NGO, Shimlapuri (63 responses, 340 affected, High)
4. Elderly Care Needs Survey — Langar Seva Trust, Dugri (55 responses, 180 affected, High)

---

### 3. Volunteer Registry

**The human resource database** — searchable, filterable, and ready for deployment.

#### Search & Filter Controls

- **Live search bar** — filters by volunteer name, skill tag, or area in real time as you type
- **Area filter dropdown** — Sahnewal, Focal Point, Shimlapuri, Dugri, Gill Road
- **Skills filter dropdown** — Medical, Teaching, Engineering, Social Work
- **Add Volunteer button** — triggers onboarding flow for new registrations

#### Volunteer Cards

Each volunteer is displayed as a card showing:
- **Avatar** with initials and color-coded by role/area
- **Name and locality**
- **Skill tags** (e.g., Medical · First Aid · Community Health)
- **Availability dot** — green (Available) or amber (Busy)
- **Match score** (e.g., ⚡ 94% match) displayed in monospace font

Cards with active match assignments are highlighted with a green gradient border.

**Current volunteers in registry:**

| Name | Area | Key Skills | Availability | Match Score |
|---|---|---|---|---|
| Harpreet Kaur | Sahnewal | Medical, First Aid, Community Health | ✅ Available | 94% |
| Rajiv Sharma | Focal Point | Engineering, Plumbing, Infrastructure | ✅ Available | 91% |
| Sandeep Verma | Sahnewal | Medical, Nursing, Diabetes | ✅ Available | 89% |
| Amandeep Singh | Shimlapuri | Teaching, Tutoring, Child Dev | ✅ Available | 88% |
| Deepika Malhotra | Focal Point | Engineering, Borewell, Water | ✅ Available | 87% |
| Gurpreet Kaur | Dugri | Social Work, Elderly Care, Food Dist | ✅ Available | 86% |
| Manpreet Bains | Gill Road | Tailoring, Skill Training, Women | 🟠 Busy | 82% |
| Ranjit Dhaliwal | Shimlapuri | Teaching, Math, Science | 🟠 Busy | 80% |
| Sukhwinder Gill | Model Town | Social Work, Coordination, Logistics | ✅ Available | 76% |

---

### 4. Analytics & Insights

**The strategic view** — four Chart.js-powered visualizations for planners and funders.

#### Filter Bar

Time and category filters to slice the data:
`All Time` · `This Month` · `This Week` · `Healthcare` · `Education` · `Water`

#### Chart 1 — Needs by Category (Bar Chart)

Horizontal comparison of need volume across all categories:
- Healthcare: 31 · Education: 22 · Water: 18 · Food: 16 · Livelihood: 9 · Other: 4

#### Chart 2 — Urgency Distribution (Doughnut Chart)

Breakdown of all needs by urgency level:
- Critical: 14% · High: 28% · Medium: 32% · Low: 26%

#### Chart 3 — Surveys Submitted Over Time (Line Chart)

8-week trend line tracking survey volume growth:
`Wk1: 18 → Wk8: 53` (steady upward trajectory showing growing field engagement)

#### Chart 4 — Volunteer Coverage by Area (Horizontal Bar Chart)

Color-coded coverage percentages per locality:
- Sahnewal: 42% 🔴 | Focal Point: 58% 🔴 | Shimlapuri: 71% 🟠 | Dugri: 85% 🟢 | Gill Road: 90% 🟢 | Model Town: 95% 🟢

All charts are responsive, lazy-initialized (only load when the Analytics tab is first visited), and include ARIA labels for accessibility.

---

### 5. Smart Match Engine

**The core intelligence layer** — algorithmically matches volunteers to needs using a 5-step pipeline.

#### How the Engine Works (Step-by-Step)

```
Step 1: Data Aggregation
  Survey responses and field reports are ingested, deduplicated,
  and clustered by geography and need-type using frequency analysis.

Step 2: Urgency Scoring
  Score = (population affected × severity × time-sensitivity) ÷ existing resources
  Top scores surface as Critical.

Step 3: Volunteer Profiling
  Each volunteer's skills, certifications, location, and task history
  create a dynamic competency vector.

Step 4: Cosine Matching
  Need vectors and volunteer vectors are compared.
  Proximity bonus + availability weight + skill-match % = Final match score.

Step 5: Auto-Notify
  Top matches are notified instantly via SMS & app.
  Coordinators review, confirm, and track deployment end-to-end.
```

#### Run a Match — Interactive Panel

Users can configure and run a live match with the following inputs:

| Parameter | Description |
|---|---|
| Select Need | Choose from 5 active needs (Critical → Medium priority) |
| Max Distance (km) | Radius filter for proximity matching (default: 10 km) |
| Min Match Score | Score threshold for eligible volunteers (default: 70%) |

**Clicking "Run Smart Match"** executes the algorithm and displays ranked results with name, match percentage, and a visual score bar.

**Example output for Medical Camp — Diabetic Screening:**

| Volunteer | Match Score |
|---|---|
| Harpreet Kaur | 94% ████████████ |
| Sandeep Verma | 89% ███████████ |
| Gurpreet Kaur | 76% ██████████ |
| Amandeep Singh | 71% █████████ |

**"Deploy & Notify All"** button triggers SMS and in-app notifications to all matched volunteers simultaneously.

#### All Pending Needs — Urgency Sorted Table

Below the match panel, all 7 current needs are listed sorted by urgency score, each displaying category, area, population affected, urgency pill, and numeric score.

---

## How the Match Algorithm Works

The matching system uses a **weighted multi-factor scoring model:**

```
Final Match Score =
  (Skill Overlap Score × 0.45)
  + (Proximity Score × 0.25)
  + (Availability Weight × 0.20)
  + (Past Task History × 0.10)
```

Skill overlap is computed using **cosine similarity** between the need's required competency vector and the volunteer's skill profile vector. Geographic proximity contributes a bonus that degrades linearly with distance. Volunteers marked as "Available" receive a full weight multiplier; "Busy" volunteers are deprioritized but not excluded.

---

## Data Model

### Need Object

```json
{
  "name": "Medical Camp — Diabetic Screening",
  "area": "Sahnewal",
  "cat": "Healthcare",
  "urgency": "Critical",
  "affected": 620,
  "score": 97,
  "icon": "🏥"
}
```

### Volunteer Object

```json
{
  "name": "Harpreet Kaur",
  "area": "Sahnewal",
  "skills": ["Medical", "First Aid", "Community Health"],
  "avail": true,
  "score": 94,
  "color": "#1a472a",
  "initials": "HK",
  "matched": true
}
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | Semantic HTML5 |
| Styling | Pure CSS3 (CSS Variables, Grid, Flexbox, Animations) |
| Typography | Google Fonts — **Syne** (UI) + **Space Mono** (metrics/data) |
| Charts | [Chart.js 4.4.1](https://www.chartjs.org/) via CDN |
| Logic | Vanilla JavaScript (ES6+) |
| Icons | Unicode emoji (zero dependency) |
| Hosting | Any static file server or local browser open |

> **Zero build step. Zero dependencies to install. Open the `.html` file and it works.**

---

## Getting Started

### Option 1 — Open Directly

```bash
# Simply open the file in any modern browser
open community_needs_volunteer_matcher.html
```

### Option 2 — Serve Locally

```bash
# Python (built-in)
python3 -m http.server 8080

# Node.js (npx)
npx serve .

# Then visit: http://localhost:8080/community_needs_volunteer_matcher.html
```

### Option 3 — Deploy to Static Hosting

Drop the single HTML file into any static hosting platform:
- **GitHub Pages** — Push to a repo and enable Pages
- **Netlify** — Drag and drop the file into the Netlify dashboard
- **Vercel** — `vercel deploy`

No environment variables, no server configuration, no database required.

---

## Accessibility

CommunityPulse is built with accessibility in mind:

- All Chart.js canvases include `role="img"` and descriptive `aria-label` attributes with data fallback text (e.g., `"Healthcare 31, Education 22, Water 18..."`)
- The app heading is provided as a visually-hidden `<h2 class="sr-only">` for screen readers
- Interactive elements use semantic `<button>` and `<select>` tags
- Color is never the sole indicator of meaning — urgency pills include text labels alongside color coding
- Focus states are preserved across all interactive components

---

## Responsive Design

The layout adapts across screen sizes using CSS Grid breakpoints:

| Breakpoint | Layout Changes |
|---|---|
| > 700px | Full multi-column layout (4-col metrics, 2-col cards, 3-col volunteer grid) |
| ≤ 700px | All grids collapse to single column; forms stack vertically |

Tested on desktop, tablet, and mobile viewports.

---

## Roadmap

The following enhancements are planned for future versions:

- [ ] **Backend API integration** — Connect to a real database (PostgreSQL / Supabase) for persistent data
- [ ] **NGO authentication** — Role-based login for coordinators, field workers, and admins
- [ ] **SMS/WhatsApp notification integration** — Real Twilio or MSG91 delivery for volunteer dispatch
- [ ] **Map view** — Leaflet.js or Google Maps integration for geographic need visualization
- [ ] **PDF export** — One-click report generation for funders and district authorities
- [ ] **Multi-language support** — Hindi and Punjabi (ਪੰਜਾਬੀ) UI translations
- [ ] **Offline mode** — Service Worker support for field use in low-connectivity zones
- [ ] **Bulk CSV import** — Batch upload of paper survey data with column mapping wizard
- [ ] **Volunteer mobile app** — Companion PWA for volunteers to accept/decline assignments

---

## Contributing

Contributions are welcome from NGO technologists, civic hackers, and social sector developers.

```bash
# Fork the repository
git fork https://github.com/your-org/communitypulse

# Create a feature branch
git checkout -b feature/your-feature-name

# Make your changes to the HTML file
# (or split into separate HTML/CSS/JS files for larger contributions)

# Submit a pull request with a clear description of the change
```

Please ensure any contributions:
- Maintain zero external dependencies (or clearly document new ones)
- Do not break the single-file portability
- Include ARIA attributes for any new interactive elements
- Are tested on both desktop and mobile viewports

---

## License

This project is released under the **MIT License** — free for use by NGOs, government bodies, community organizations, and developers worldwide.

---

## Acknowledgements

Built for communities across **Ludhiana District, Punjab, India** — with gratitude to the field workers, NGO volunteers, and social sector coordinators whose daily work inspired every feature of this platform.

> *"Technology should follow the people, not the other way around."*

---

<div align="center">
  Made with 💚 for communities that need it most
  <br><br>
  <strong>CommunityPulse</strong> · Community Needs Intelligence & Volunteer Matching
</div>
