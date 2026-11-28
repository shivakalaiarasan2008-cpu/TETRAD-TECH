<div align="center">

# AI-Powered Landslide Prediction & Disaster Response

### Early risk warnings • Multi-channel alerts • Coordinated rescue and relief

**K! Hacks 4.0 · Disaster Management · Team TETRAD TECH**

<a href="https://www.youtube.com/@shakti-p4n"><img src="https://img.shields.io/badge/WATCH%20ON-YOUTUBE-FF0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch on YouTube" height="38"></a>
&nbsp;&nbsp;
<a href="https://tnsdma-command-centre.onrender.com/"><img src="https://img.shields.io/badge/OPEN%20PROTOTYPE-LIVE%20SMS%20%2B%20AI%20AGENT%20CALL-2563EB?style=for-the-badge&amp;logo=rocket&amp;logoColor=white" alt="Open the prototype for live SMS and AI-powered agent calls" height="38"></a>

</div>

---

## 🌍 Overview

When a disaster strikes, warnings, calls for help, rescue teams, and relief supplies are often handled through separate systems. This slows the response and can leave remote communities unreached.

We're designing an **AI-powered platform for landslide risk prediction and disaster response**. It brings together **environmental data, risk maps, multi-channel alerts, offline-friendly emergency reporting, victim prioritization, rescue coordination, and drone relief** in a single workflow.

The system estimates landslide risk, alerts people in affected zones, collects emergency reports, and shows responders where help is needed. It is built to **support emergency authorities, not replace their judgment**.

> **Our goal:** Warn people earlier, reach them through more than one channel, and help responders act faster with a shared picture of the situation.

**The problem we're tackling**

- **Delayed response:** Reactive processes slow down intervention.
- **Communication gaps:** SMS, calls, radio, and messaging work in isolation.
- **Poor victim tracking:** Responders may not know who needs help or where.
- **Weak resource coordination:** Teams, shelters, and supplies are hard to allocate.
- **Limited access:** People without smartphones or internet can be left out.

## 🌧️ Disaster Scenarios

*Illustrative images showing the kinds of situations the proposed system aims to support.*

<table>
  <tr>
    <td align="center"><img src="assets/disaster-scenarios/flood-rescue.jpeg" alt="Flood rescue by boat" width="320"><br><strong>Flood rescue</strong></td>
    <td align="center"><img src="assets/disaster-scenarios/landslide-road.jpeg" alt="Landslide debris blocking a road" width="320"><br><strong>Landslide road blockage</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/disaster-scenarios/flooded-community-aerial.jpeg" alt="Aerial view of a flooded community" width="320"><br><strong>Flooded community</strong></td>
    <td align="center"><img src="assets/disaster-scenarios/damaged-building.jpeg" alt="Building damaged by a disaster" width="320"><br><strong>Building damage</strong></td>
  </tr>
</table>

---

## 🚀 Key Features

| Feature | How it works | What you get |
|---|---|---|
| Landslide risk prediction | ML models using rainfall, slope, soil moisture, terrain, and history | Earlier identification of vulnerable zones |
| Live risk map | Geospatial layers updated with new data and reports | A shared view for responders |
| Multi-channel alerts | WhatsApp, SMS, email, and voice-call agents | More ways to reach people |
| USSD emergency reporting | Menu-based reporting over the mobile network, without internet | Access from basic phones |
| Location capture | GPS when shared; manual or operator-supported location for USSD | Better targeting of rescue efforts |
| Victim prioritization | Rules and signals ranked by urgency | Critical cases surface first |
| Evacuation guidance | Nearby relief camps and safer route suggestions | Clearer movement to safety |
| Rescue coordination | Team assignment, routes, shelters, and resources | Less duplicated effort |
| Drone relief (concept) | Food and medicine delivery to cut-off areas | Support where roads are blocked |
| Human oversight | Authority approval for critical alerts and dispatches | Accountable decisions |

*Risk scores support decisions. They don't guarantee that a landslide will or won't happen.*

---

## 🛠️ Software Stack

The technology we propose for the prototype:

| Layer | Technology | What it's for |
|---|---|---|
| Frontend | React + TypeScript | Disaster management dashboard |
| Maps | Leaflet + OpenStreetMap | Risk zones, reports, shelters, routes |
| Backend API | Python + FastAPI | Data intake and orchestration |
| AI/ML | scikit-learn, XGBoost | Landslide risk classification |
| Geospatial | GeoPandas + PostGIS | Terrain and location analysis |
| Database | PostgreSQL | Reports, alerts, teams, audit records |
| Background jobs | Celery + Redis | Data refresh and alert delivery |
| Messaging | SMS, WhatsApp, voice, and email provider APIs | Alert delivery |
| Offline access | USSD gateway (simulator for the prototype) | Reporting without internet |
| Testing | pytest + HTTPX | Unit and API tests |
| Deployment | Docker + CI/CD | Reproducible builds |

---

## ⚙️ Hardware Components

The proposed relief drone and its supporting hardware:

| Component | Role |
|---|---|
| Drone frame | Carries the electronics and payload |
| Brushless motors + propellers | Lift and movement |
| Electronic speed controllers (ESC) | Control motor speed |
| Flight controller | Stabilization and navigation |
| GPS module | Positioning and waypoint flight |
| Camera | Visual assessment of the area |
| Communication module | Link between the drone and the ground station |
| Battery | Power supply |
| Ultrasonic sensor | Short-range distance sensing near the ground |
| Environmental sensors (optional) | Rainfall and soil moisture readings |

*Real flights must follow India's drone rules, including airspace restrictions. Payload, range, and bad-weather limits still need testing.*

### Drone concept and component images

<p align="center">
  <img src="assets/drone-components/complete-drone-concept.jpeg" alt="Illustrative concept of a multi-rotor relief drone" width="640">
  <br><strong>Illustrative relief-drone concept</strong>
</p>

| Component | Component | Component |
|---|---|---|
| <img src="assets/drone-components/quadcopter-frame.jpeg" alt="Carbon-fiber quadcopter frame" width="200"><br><strong>Quadcopter frame</strong> | <img src="assets/drone-components/brushless-motor-propeller.jpeg" alt="Brushless motor and propeller" width="200"><br><strong>Brushless motor and propeller</strong> | <img src="assets/drone-components/electronic-speed-controller.jpeg" alt="Electronic speed controller" width="200"><br><strong>Electronic speed controller (ESC)</strong> |
| <img src="assets/drone-components/flight-controller.jpeg" alt="Flight controller board" width="200"><br><strong>Flight controller</strong> | <img src="assets/drone-components/gps-receiver-antenna.jpeg" alt="GPS receiver and antenna" width="200"><br><strong>GPS receiver and antenna</strong> | <img src="assets/drone-components/camera-gimbal.jpeg" alt="Camera mounted on a gimbal" width="200"><br><strong>Camera and gimbal</strong> |
| <img src="assets/drone-components/telemetry-radio-module.jpeg" alt="Telemetry radio module with antenna" width="200"><br><strong>Telemetry radio module</strong> | <img src="assets/drone-components/lipo-battery.jpeg" alt="LiPo battery pack" width="200"><br><strong>LiPo battery</strong> | <img src="assets/drone-components/ultrasonic-distance-sensor.jpeg" alt="HC-SR04 ultrasonic distance sensor" width="200"><br><strong>Ultrasonic distance sensor</strong> |

---

## 🧩 Software Modules

| Module | What it does |
|---|---|
| Data ingestion | Collects and validates environmental and historical data |
| Risk engine | Predicts and classifies landslide risk |
| Zone mapping | Identifies affected areas and updates the live map |
| Alert orchestration | Sends warnings and tracks delivery status |
| Emergency reporting | Receives online and USSD requests |
| Prioritization | Ranks requests by urgency |
| Rescue coordination | Manages teams, routes, shelters, and resources |
| Drone mission planner | Plans relief deliveries for operator approval |
| Dashboard | Monitoring, review, and decisions |
| Audit logging | Records alerts, actions, and approvals |

**Example risk-response levels** (illustrative only, thresholds not yet validated):

| Level | Example condition | What happens |
|---|---|---|
| Low | Normal readings | Continue monitoring |
| Moderate | Rising rainfall or soil moisture | Update the map and watch closely |
| High | Model flags a vulnerable zone | Authority reviews and issues a warning |
| Emergency | Confirmed event or urgent reports | Activate rescue and relief workflow |

---

## 🧪 Prototype Workflow

```mermaid
flowchart TD
    A[Environmental Data] --> B[Processing and Validation]
    B --> C[AI Risk Prediction]
    C --> D{Risk Level}
    D -->|Low / Moderate| E[Monitoring and Live Map Update]
    E --> A
    D -->|High| F[Authority Review]
    F -->|Not confirmed| E
    F -->|Approved| G[Alerts: WhatsApp, SMS, Email, Voice]
    G --> H[Emergency Reports: Online or USSD]
    H --> I[Victim Prioritization]
    I --> J[Rescue Coordination]
    J --> K[Ground Rescue]
    J --> L[Drone Relief]
    K --> M[Dashboard and Audit Update]
    L --> M
    M --> A
```

| Stage | Input | Processing | Output |
|---|---|---|---|
| 1. Collect | Rainfall, slope, soil, history | Validation and cleaning | Usable dataset |
| 2. Predict | Processed data | Risk classification | Risk level per zone |
| 3. Review | High-risk zones | Authority confirmation | Approved warning |
| 4. Alert | Affected zone | Multi-channel delivery | Alerts and delivery status |
| 5. Report | Online or USSD requests | Location capture | Emergency cases |
| 6. Respond | Prioritized cases | Team and resource allocation | Rescue and relief tasks |
| 7. Reassess | Field feedback | Map and risk update | Current situation view |

---

## 🧮 Power Optimization Strategies

- **Adaptive monitoring:** Sample more often during heavy rain and less often in calm conditions.
- **Low-power sensors:** Let field nodes sleep between readings and send compact data.
- **Lightweight models first:** Use classical ML before heavier neural networks.
- **Scheduled computing:** Recalculate risk only when new data arrives.
- **Efficient drone missions:** Plan short routes, limit payload, and keep a battery reserve for return.
- **Backup power:** Plan solar or battery support for field equipment.

---

## 📅 Hackathon Development Plan

| Phase | Focus | What we'll deliver |
|---|---|---|
| 1. Foundation | Repo setup, API skeleton, sample data | Working data intake |
| 2. Prediction | Data preparation and baseline model | Risk levels for sample zones |
| 3. Map & alerts | Dashboard, risk map, test alerts | Risk score to SMS demo |
| 4. Reporting | Online form and USSD simulator | Reports shown on the map |
| 5. Response | Prioritization and team assignment | Rescue coordination view |
| 6. Presentation | Testing, drone concept, demo video | Final submission |

**Project status**

- [ ] Data ingestion and validation
- [ ] Landslide risk model
- [ ] Live risk map and dashboard
- [ ] Multi-channel alerts
- [ ] USSD reporting simulator
- [ ] Victim prioritization
- [ ] Rescue coordination and evacuation guidance
- [ ] Drone relief prototype
- [ ] Automated tests and evaluation report

*We only tick a task once it's actually built and tested.*

**Safety, privacy & responsible AI:** Official agencies remain the authority for public warnings. Critical alerts need human approval. We collect only the location and contact data needed for response, restrict access to it, set retention limits, record actions, and monitor both missed events and false alarms.

---

## 📊 Results & Impact

**Results:** We haven't reported any measured results yet. Performance numbers will be published only after reproducible tests on permissioned or clearly marked synthetic data.

**How we'll evaluate it**

| Metric | What it tells us |
|---|---|
| Recall | How many landslide events the model catches |
| Precision / F1 | How reliable the warnings are |
| False-alarm rate | How often warnings are raised without an event |
| Warning lead time | Time between a warning and an event |
| Alert delivery rate | Share of test alerts delivered |
| Processing latency | Time from new data or report to dashboard update |
| Location accuracy | How close captured locations are to the true ones |

**Test scenarios:** heavy-rain data; missing or faulty readings; duplicate reports; reports without GPS; weak or failed message delivery; blocked evacuation routes; rejected alerts; unauthorized access.

**What we hope to achieve**

- Support earlier warnings in landslide-prone areas.
- Reach people with and without internet access.
- Give responders one shared view of risk and requests.
- Improve the allocation of teams, shelters, and supplies.
- Build a foundation that can later extend to floods and cyclones.

**Who it's for:** Disaster management authorities and district administrations first, followed by emergency responders, NGOs, infrastructure operators, and vulnerable communities.

---

## 🧭 Existing Landscape

| System / approach | Typical focus | How we aim to complement it |
|---|---|---|
| NDMA SACHET | Official geo-targeted disaster alerts | Add two-way reporting and response tracking |
| GSI Bhusanket / Bhooskhalan | Landslide data and forecasts | Link risk information with local response workflows |
| Manual coordination | Calls, radio, and human-led tracking | Shared dashboard and recorded actions |
| Standalone monitoring tools | Isolated sensor or weather data | Combine data, reports, and resources |

*Integration with any official system would require permission from the relevant agency.*

---

## 📁 Repository Structure

Planned layout:

```text
.
├── frontend/                 # Dashboard and risk map
├── backend/
│   ├── api/                  # FastAPI routes
│   ├── services/             # Alerts, reporting, coordination
│   ├── ml/                   # Training and prediction
│   └── models/               # Database models
├── drone/                    # Mission planning and simulation
├── data/                     # Sample or permissioned data only
├── tests/
├── docs/
├── .env.example
├── requirements.txt
└── README.md
```

## ▶️ Getting Started

These steps apply once the application code is added.

```bash
# 1. Clone the repository (replace with your repo details)
git clone https://github.com/<username>/<repository>.git
cd <repository>

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Copy .env.example to .env and fill in your local values

# 5. Start the API (adjust the module path to match the app)
uvicorn backend.api.main:app --reload
```

Please never commit real secrets, API keys, personal data, or victim locations.

## 📚 References

1. [SACHET National Disaster Alert Portal, NDMA](https://sachet.ndma.gov.in/)
2. [Bhusanket Landslide Portal, Geological Survey of India](https://bhusanket.gsi.gov.in/)
3. [India's SACHET Public Warning System: A Case Study, GSMA](https://www.gsma.com/solutions-and-impact/connectivity-for-good/mobile-for-development/wp-content/uploads/2025/05/Indias-SACHET-Public-Warning-System.pdf)
4. [Digital Sky Platform, DGCA](https://digitalsky.dgca.gov.in/)

*These sources are background reading. They don't measure how well this project performs.*

## 👥 Team

**TETRAD TECH**
**Bannari Amman Institute of Technology**
**Problem track:** Disaster Management

| Name | Role | Department | Year |
|---|---|---|---|
| Kavin Barath | Team Lead | CSE | 1 |
| Shakti K | Member | CSE | 1 |
| Dhivakar B | Member | AIDS | 1 |
| Pravin Kumar Thanigaivel | Member | IT | 1 |

---

<div align="center">

**Predict the risk. Reach the people. Coordinate the rescue.**

</div>
