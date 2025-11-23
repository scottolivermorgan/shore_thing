<p align="center">
  <img src="assets/main_logo.png" alt="Logo" width="200">
</p>

# Shore Thing

**Project Name:** Shore Thing 

**Purpose:** Multi-platform application with a web frontend, mobile app, backend services, cloud infrastructure, and a managed database.

**Goals:**  
- Deliver a Streamlit-based web app  
- Deliver a mobile application  
- Backend API with business logic and DB integration  
- Cloud infrastructure with IaC, CI/CD, and containerized deployments  
- Shared code and reusable components  

---

## High-Level Architecture
```
repo-root
├── apps
│   ├── web       → Streamlit frontend
│   ├── mobile    → Mobile app (React Native / Flutter)
│   └── backend   → API and business logic
├── packages
│   ├── shared    → Shared code/interfaces
│   └── ui        → Shared UI components
├── infra
│   ├── terraform → Cloud IaC
│   └── docker    → Docker base images
├── db
│   ├── schema    → Database migrations
│   └── seed      → Seed scripts
└── docs
    ├── README.md
    └── architecture.md
```




**High-Level Flow:**
1. User interacts with **web** or **mobile app**  
2. Frontend calls **backend API**  
3. Backend interacts with **DB** and performs business logic  
4. All components are containerized and deployed using **cloud infrastructure**  

---

## Components & Responsibilities

| Component | Tech / Stack | Responsibilities |
|-----------|--------------|-----------------|
| **Web Frontend** | Streamlit + Python | Render dashboards, handle user input, call backend API |
| **Mobile App** | React Native / Flutter | Native mobile experience, call backend API |
| **Backend** | FastAPI / Django / Node | Business logic, API endpoints, auth, DB queries |
| **Database** | PostgreSQL / MySQL | Persistent storage, schema migrations, seed data |
| **Shared Packages** | Python / TypeScript | Common models, validation, helper functions, UI components |
| **Infrastructure** | Terraform, Docker, Kubernetes | Cloud provisioning, CI/CD pipelines, container orchestration |

---

## Project Phases (Tickets / Milestones)

### Phase 1: Foundation
- [ ] Initialize monorepo with folder structure  
- [ ] Set up Python environment (Poetry/Pipenv)  
- [ ] Set up Docker + Docker Compose  
- [ ] Basic README and contribution guide  

### Phase 2: Web Frontend MVP
- [ ] Create basic Streamlit app  
- [ ] Display sample UI components  
- [ ] Connect to mock API (local JSON or stub)  
- [ ] Dockerize frontend  

### Phase 3: Backend MVP
- [ ] Initialize backend framework  
- [ ] Implement basic API endpoints  
- [ ] Connect to database (migrations + seed data)  
- [ ] Dockerize backend  

### Phase 4: Mobile App MVP
- [ ] Scaffold mobile app project  
- [ ] Implement basic screens (login, dashboard)  
- [ ] Connect to backend API  

### Phase 5: Infrastructure & Cloud
- [ ] Create Terraform scripts for cloud resources  
- [ ] Set up CI/CD for web, backend, mobile  
- [ ] Deploy containerized services  

### Phase 6: Integrations & Enhancements
- [ ] Shared packages for common logic/UI  
- [ ] Authentication & authorization  
- [ ] Logging, monitoring, error handling  

---

## Ticket Ideas for GitHub / Jira
- `FE-001`: Initialize Streamlit app with sample dashboard  
- `BE-001`: Create API endpoint for user login  
- `DB-001`: Add database migration for users table  
- `MOBILE-001`: Scaffold mobile project and sample screen  
- `INFRA-001`: Create Terraform module for PostgreSQL  
- `SHARED-001`: Create shared package for data validation  

---

## README Snippet Example
> **MyApp** is a multi-platform application with web, mobile, backend, and cloud infrastructure.  
> Current status: **Web frontend MVP in progress**  
>  
> **Repository Structure:**
