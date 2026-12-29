<div align="center">

# KIZUNA

### AI-Powered Automatic Block Planning for Maximizing Asset Availability in Railway Operations

*Coordinating maintenance with train operations, so tracks stay available and disruption stays low.*

</div>

---

## Contents

1. [Overview](#1-overview)
2. [The problem](#2-the-problem)
3. [The solution](#3-the-solution)
4. [Key capabilities](#4-key-capabilities)
5. [ML-based maintenance risk intelligence](#5-ml-based-maintenance-risk-intelligence)
6. [Train impact analysis](#6-train-impact-analysis)
7. [Maintenance window intelligence](#7-maintenance-window-intelligence)
8. [Conflict detection](#8-conflict-detection)
9. [Joint block planning](#9-joint-block-planning)
10. [Constraint-based optimization](#10-constraint-based-optimization)
11. [Planning horizons](#11-planning-horizons)
12. [System architecture](#12-system-architecture)
13. [Technology stack](#13-technology-stack)
14. [Backend API](#14-backend-api)
15. [Dashboard modules](#15-dashboard-modules)
16. [Application screens](#16-application-screens)
17. [Administration interface](#17-administration-interface)
18. [Explainability](#18-explainability)
19. [Security](#19-security)
20. [Project structure](#20-project-structure)
21. [Installation](#21-installation)
22. [API proxy](#22-api-proxy)
23. [Prototype dataset](#23-prototype-dataset)
24. [What makes KIZUNA different](#24-what-makes-kizuna-different)
25. [Future scope](#25-future-scope)
26. [Project objective](#26-project-objective)
27. [Team and license](#27-team-and-license)

---

## 1. Overview

**KIZUNA** is a railway maintenance and block-planning platform that coordinates maintenance work with train operations.

On most railways, maintenance requests come from separate departments (Track, Signal, Electrical, Engineering) and are planned on their own. Overlapping requirements then lead to repeated traffic blocks, disrupted services, wasted maintenance windows, clashes with train movements, and difficulty deciding which work is most critical.

KIZUNA replaces that with a single, data-driven planning process. It brings together:

| Capability | Purpose |
|---|---|
| Maintenance task management | Create, track and update work |
| Defect intelligence | Bring in defects from operational systems |
| Timetable analysis | Understand train movements |
| Section occupancy analysis | See when sections are in use |
| Priority scoring | Rank work in an explainable way |
| ML maintenance risk intelligence | Flag unusual or high-risk tasks |
| Conflict detection | Catch clashes before execution |
| Automated block planning | Group compatible work |
| Constraint-based optimization | Produce feasible schedules |
| Daily, weekly and monthly planning | Plan across horizons |

**Goal:** maximize **asset availability** while minimizing **operational disruption**.

---

## 2. The problem

Maintenance depends on track sections and operating windows being available. A task can be technically possible and still be hard to run, for example when:

- several trains occupy the section during the requested period;
- another department needs the same section;
- the available window is too short;
- the task has a high operational impact;
- critical work competes with lower-impact work.

Traditional planning treats each request in isolation. KIZUNA adds a coordination layer that looks at **maintenance needs and train operations together**.

---

## 3. The solution

```mermaid
flowchart TD
    SRC["TMS / SMMS / TDMS"] --> NORM["Data normalization"]
    NORM --> DB[("Railway operational database")]
    DB --> M["Maintenance tasks"]
    DB --> D["Defects"]
    DB --> T["Train timetable"]
    DB --> S["Train stops"]
    DB --> C["Corridor availability"]
    M & D & T & S & C --> PRI["Priority and risk intelligence"]
    PRI --> IMP["Train impact analysis"]
    IMP --> CON["Conflict detection"]
    CON --> JB["Joint block builder"]
    JB --> OPT["CP-SAT optimization"]
    OPT --> PLAN["Daily / weekly / monthly plans"]
    PLAN --> DASH["KIZUNA dashboard"]
```

The system moves from **individual maintenance requests** to **coordinated operational blocks**.

---

## 4. Key capabilities

### 4.1 Maintenance management

Teams can create, monitor, update and manage maintenance activities. Each task carries:

| Field | Field | Field |
|---|---|---|
| Title | Description | Railway section |
| Department | Criticality | Severity |
| Urgency | Duration | Status |
| Planned date | | |

### 4.2 Defect management

Defects from operational sources are linked to:

| Field | Field |
|---|---|
| Asset | Asset type |
| Railway section | Source system |
| Severity | Criticality |
| Reporting time | Due date |
| Status | |

### 4.3 Priority intelligence

Priority is calculated from several operational factors:

| Factor | Factor | Factor |
|---|---|---|
| Criticality | Severity | Urgency |
| Train impact | Failure risk | Overdue risk |
| Traffic density | Maintenance-window scarcity | Duration impact |

The score maps to one of four levels: **Critical, High, Medium, Low**. The contributing factors are shown, so the ranking is explainable rather than a black box.

---

## 5. ML-based maintenance risk intelligence

A separate ML layer provides maintenance risk intelligence. The current version uses **unsupervised anomaly detection**, because the available railway dataset does not have enough historical failure labels for reliable supervised failure prediction.

**Inputs:** criticality, severity, urgency, train impact, overdue duration, task duration and other operational characteristics.

**Outputs:** ML risk score, risk level, model confidence, anomaly indication and model information.

**Why anomaly detection?** The data has no reliable label of the form *task → failure occurred / did not occur*. Training a supervised failure model without such labels can give misleading results. KIZUNA therefore uses ML as a **risk-intelligence and anomaly-detection layer** and keeps the operational priority engine explainable.

---

## 6. Train impact analysis

KIZUNA works out how many trains a maintenance section affects, using train master data, stop sequences, arrival and departure times, and section transitions. For each requested section it identifies the trains occupying it and calculates the operational impact. Both the priority and planning layers use this result.

---

## 7. Maintenance window intelligence

Available periods between train movements are compared with the length of each maintenance activity, and window availability feeds into priority and block planning. This lets KIZUNA answer:

> **When can this maintenance activity run with the least operational disruption?**

---

## 8. Conflict detection

Before a task is planned, KIZUNA can flag:

- train movement conflicts
- overlapping maintenance activities
- section conflicts
- insufficient maintenance windows
- operationally constrained periods

Planners see these problems before execution.

---

## 9. Joint block planning

Joint block planning is a core concept. Instead of giving each task its own block, KIZUNA looks for activities that can be coordinated.

```mermaid
flowchart LR
    subgraph Traditional
        A1[Task A] --> B1[Block]
        A2[Task B] --> B2[Block]
        A3[Task C] --> B3[Block]
    end
    subgraph KIZUNA
        K1[Task A] --> J[Joint operational block]
        K2[Task B] --> J
        K3[Task C] --> J
    end
```

Compatible activities share one coordinated window, which means fewer repeated traffic blocks and better use of available windows.

---

## 10. Constraint-based optimization

Planning uses **Google OR-Tools CP-SAT**. The optimizer considers:

| Constraint | Constraint |
|---|---|
| Maintenance duration | Section availability |
| Train occupancy | Task conflicts |
| Planning windows | Task compatibility |
| Operational priorities | |

It searches for feasible, coordinated schedules instead of simply sorting tasks.

---

## 11. Planning horizons

| Horizon | Used for |
|---|---|
| **Daily** | Immediate operational maintenance decisions |
| **Weekly** | Coordinating work across the upcoming operating week |
| **Monthly** | Broader maintenance planning and resource visibility |

---

## 12. System architecture

```mermaid
flowchart TD
    SRC["Railway data sources<br/>TMS / SMMS / TDMS"] --> NORM[Data normalization]
    NORM --> PG[(PostgreSQL)]
    PG --> M[Maintenance]
    PG --> D[Defects]
    PG --> T[Train data]
    M & D & T --> PE[Priority engine]
    PE --> ML[ML risk intelligence]
    ML --> TI[Train impact engine]
    TI --> CD[Conflict detection]
    CD --> JB[Joint block builder]
    JB --> CP[CP-SAT optimizer]
    CP --> PL["Planning engine<br/>daily / weekly / monthly"]
    PL --> UI[KIZUNA dashboard]
```

---

## 13. Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 19 |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Backend | FastAPI (Python) |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Optimization | Google OR-Tools CP-SAT |
| Authentication | JWT |
| Password security | bcrypt |
| ML | Python-based anomaly / risk intelligence |
| Data | Railway operational CSV datasets |

---

## 14. Backend API

KIZUNA exposes REST APIs through FastAPI.

| Group | Method and path |
|---|---|
| **Railway data** | `GET /api/trains/stations` · `GET /api/trains/trains` · `GET /api/trains/train-stops` |
| **Maintenance** | `GET /api/maintenance` · `POST /api/maintenance` · `GET /api/maintenance/priorities` · `GET /api/maintenance/{task_id}` · `PATCH /api/maintenance/{task_id}` · `DELETE /api/maintenance/{task_id}` · `GET /api/maintenance/{task_id}/conflicts` |
| **Defects** | `GET /api/defects` · `GET /api/defects/priorities` · `POST /api/defects` |
| **Planning** | `POST /api/optimizer/run` · `POST /api/planning/weekly` · `POST /api/planning/monthly` · `GET /api/planning/tasks` |
| **Scenario analysis** | `POST /api/scenario/simulate` |
| **Administration** | `POST /api/admin/login` · `GET /api/admin/me` · `GET /api/admin/users` · `POST /api/admin/users` · `DELETE /api/admin/users/{user_id}` · `GET /api/admin/department-data` |
| **Health** | `GET /api/health` |

---

## 15. Dashboard modules

| User dashboard | Admin dashboard |
|---|---|
| Dashboard | Overview |
| Network Control | Live Map |
| Maintenance | Users |
| Predictive Maintenance | Departments |
| Defects | Railway Network |
| Train Movements | Predictive Maintenance |
| Block Planning | System Logs |
| Optimization | Data Management |
| Plan History | |

---

## 16. Application screens

Screenshots live in `screenshots/`, each with a short description so this README doubles as product documentation.

### 16.1 Login

Sign-in for users and administrators.

![Login](screenshots/login.png)

### 16.2 User dashboard

An operational overview of maintenance activity, planning status and network information.

![User dashboard](screenshots/User_dashboard.png)

### 16.3 Network control

A visual map of railway sections and the operational information needed for maintenance planning.

![Network control](screenshots/network_control.png)

### 16.4 Maintenance management

Monitor and manage tasks across sections. Each row shows task, department, criticality, severity, urgency, duration, status and planned date.

![Maintenance, part 1](screenshots/mtask_1.png)
![Maintenance, part 2](screenshots/mtask_2.png)

### 16.5 Predictive maintenance

Risk intelligence from the priority engine and ML anomaly detection, highlighting high-risk tasks, unusual patterns, overall risk and task-level risk.

![Predictive maintenance](screenshots/pmain_3.png)

### 16.6 Maintenance risk review

A detailed view of one task: risk summary, priority assessment, risk factors, operational and train impact, planning context and maintenance information.

![Risk review, part 1](screenshots/pmain_1.png)
![Risk review, part 2](screenshots/pmain_2.png)

### 16.7 Defect management

Visibility into reported defects and their operational characteristics.

![Defects](screenshots/defects.png)

### 16.8 Train movements

Train movement and timetable data used for planning and train-impact analysis.

![Train movements](screenshots/train_movements.png)

### 16.9 Block planning

The interface for grouping maintenance activities into operational blocks.

![Block planning](screenshots/block_planning.png)

### 16.10 Optimization

Runs constraint-based optimization to produce feasible plans within railway operational constraints.

![Optimization, part 1](screenshots/op_1.png)
![Optimization, part 2](screenshots/op_2.png)

### 16.11 Plan history

Previously generated maintenance plans and planning history.

![Plan history, part 1](screenshots/pl_1.png)
![Plan history, part 2](screenshots/pl_2.png)
![Plan history, part 3](screenshots/pl_3.png)

---

## 17. Administration interface

| Screen | Purpose | Image |
|---|---|---|
| **Overview** | High-level view of system activity and operational planning | ![Admin overview](screenshots/ad_overview.png) |
| **Predictive maintenance** | Central visibility of maintenance risk across departments | ![Admin PM 1](screenshots/pm_1.png) ![Admin PM 2](screenshots/pm_2.png) |
| **Departments** | Department-level operational and maintenance information | ![Departments](screenshots/department_ad.png) |
| **Railway network** | Network and section-level information | ![Network](screenshots/admin_nc.png) |
| **User management** | Manage platform users and access | ![Users](screenshots/ad_um.png) |
| **Data management** | Access operational railway datasets | ![Data](screenshots/ad_dm.png) |
| **System status** | System-level operational and service information | ![Status](screenshots/admin_syschk.png) |

---

## 18. Explainability

KIZUNA keeps three intelligence layers separate:

| Layer | Role |
|---|---|
| **Operational priority** | Shows exactly which factors make up a task's score |
| **ML risk intelligence** | Spots unusual operational patterns and adds risk information |
| **Optimization** | CP-SAT checks operational constraints and produces feasible plans |

Keeping them apart makes the system easier to understand, validate and demonstrate.

---

## 19. Security

- JWT-based authentication
- Separate user and administrator access
- bcrypt password hashing
- Protected administrative APIs
- Token-based API authorization

---

## 20. Project structure

```text
KIZUNA/
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── DashboardLayout.jsx
│   │   ├── UserSidebar.jsx
│   │   ├── AdminSidebar.jsx
│   │   ├── Maintenance.jsx
│   │   ├── PredictiveMaintenance.jsx
│   │   ├── MaintenanceRiskReview.jsx
│   │   ├── BlockPlanning.jsx
│   │   ├── Optimization.jsx
│   │   └── ...
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── main.py
│   ├── data/
│   └── requirements.txt
├── docs/
│   └── screenshots/
└── README.md
```

---

## 21. Installation

**Prerequisites:** Python 3.10+, Node.js 18+, PostgreSQL, Git.

### Backend

```bash
cd backend
python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

Install dependencies, configure the database connection through the project's environment configuration, and start the server:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

| | URL |
|---|---|
| Backend | http://localhost:8000 |
| API docs | http://localhost:8000/docs |

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite dev server prints the frontend URL in the terminal.

---

## 22. API proxy

In development the frontend reaches the backend through the Vite proxy.

```mermaid
flowchart LR
    F[Frontend] -- "/api/*" --> V[Vite proxy] --> A[FastAPI] --> P[(PostgreSQL)]
```

---

## 23. Prototype dataset

The prototype uses railway operational data covering stations, trains, train stops, railway sections, maintenance activities and defects.

| Dataset | Records |
|---|---:|
| Stations | 7 |
| Trains | 42 |
| Train stops | 188 |

It demonstrates train-impact analysis, maintenance-window analysis and coordinated block planning.

---

## 24. What makes KIZUNA different

Maintenance should not be planned apart from train operations. Rather than running the two side by side, KIZUNA combines them:

```mermaid
flowchart LR
    A[Maintenance] --> Z
    B[Defects] --> Z
    C[Train operations] --> Z
    D[Risk intelligence] --> Z
    E[Operational windows] --> Z
    F[Optimization] --> Z
    Z[Coordinated block plan]
```

The result is maintenance planning that is more operationally aware and easier to explain.

---

## 25. Future scope

- Real-time TMS / SMMS / TDMS integration
- Live railway telemetry
- Historical maintenance failure labels
- Supervised failure prediction
- Advanced resource allocation
- Crew and equipment constraints
- Real-time disruption handling
- Network-wide optimization
- Digital twin integration
- Continuous model monitoring
- Production-grade railway deployment

---

## 26. Project objective

KIZUNA aims to give railway planners one decision-support system that answers:

> **What maintenance needs to be done, how important is it, what operational impact will it create, and when should compatible activities be executed together?**

By combining operational intelligence, ML-assisted risk analysis and constraint-based optimization, it provides a foundation for coordinated railway maintenance planning.

---

## 27. Team and license

**KIZUNA Team**

This project is developed as a prototype.
