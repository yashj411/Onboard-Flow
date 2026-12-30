# OnboardFlow: Employee Onboarding Automation Platform

> **About this document:** This product was built for Gruve and its clients. Source code, screenshots, and client-specific details are proprietary — this case study describes the architecture and capabilities at a general level.

## Contents

- [Overview](#overview)
- [Quantitative Metrics](#quantitative-metrics)
- [Technology Stack](#technology-stack)
- [Key Capabilities](#key-capabilities)
- [Architecture](#architecture)

## Overview

### The problem

Bringing a new employee on board involves recruitment, HR, IT, legal and the hiring manager. Each team uses its own tools, and many steps depend on another team finishing first. For example, a contractor's legal paperwork must be complete before a laptop is requested.

This makes manual coordination difficult:

- The same candidate details are entered into several systems.
- Joining dates change after work has already started.
- Rules differ by region, office and type of worker.
- It is hard to see which step is delayed and who needs to act.
- Personal and salary information must be protected throughout.

### What we built

We built a web platform that manages onboarding from candidate registration to the creation of the employee's HR record.

A recruiter enters the candidate's details once. The platform then plans the required tasks, creates support tickets, sends emails, tracks progress and asks HR to approve the final record. If the joining date changes, it updates the remaining work without repeating completed steps.

Generative AI is used in two controlled places:

1. **Reading employment documents** to suggest form values, which a person reviews.
2. **Writing short report summaries** from figures already calculated by the database.

Fixed business rules control the workflow itself. The AI does not choose steps or take actions on its own.

## Technology Stack

| Area | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript, Vite, Redux Toolkit, RTK Query, React Hook Form, Tailwind CSS, Recharts |
| **Backend** | Python 3.12, FastAPI, Pydantic, SQLAlchemy, Alembic, HTTPX, Jinja2 |
| **Generative AI** | Anthropic Claude API, OpenAI-compatible LLM API, JSON Schema structured output, prompt engineering |
| **Document processing** | pypdf, PDF.js |
| **Data** | PostgreSQL, Redis, SQL Server (read-only employee lookup) |
| **Security** | OAuth 2.0 with PKCE, role-based access control |
| **Testing and quality** | pytest, Vitest, Ruff, ESLint |
| **DevOps** | Docker, nginx, continuous integration, scripted deployment |

### Cloud and enterprise services

| Service | Use |
|---|---|
| Azure Container Apps | Hosts the frontend and backend containers |
| Azure Container Registry | Stores container images |
| Azure Blob Storage | Stores static media |
| Microsoft Entra ID | Single sign-on |
| Microsoft Graph | Sends email |
| SharePoint | Stores candidate documents |
| Cloud HR platform | Holds the final employee record |
| Cloud helpdesk platform | Manages legal, hardware and account requests |

## Key Capabilities

### 1. Candidate registration

A guided form collects candidate, job, location and equipment details. The fields change for employees, contractors and remote workers, and the data is checked in both the browser and the API.

**Technologies:** React, React Hook Form, Zod, FastAPI, Pydantic, SharePoint

### 2. AI-assisted document extraction

An optional feature reads offer letters and contractor documents and suggests form values. Because AI output can be wrong, several checks are applied:

- The model must return data in a fixed structure.
- Unlikely dates, emails and amounts are removed.
- Values such as job title and location must match an approved option.
- Missing information is left blank instead of guessed.
- A person reviews the suggestions and can undo them before submitting.

**Technologies:** LLM API, JSON Schema, Pydantic, pypdf, PDF.js, Fuse.js

### 3. Workflow planning

The platform creates a task plan using the joining date, region, worker type and equipment needs. Each task has a scheduled time and can wait for another task to finish. The candidate's workflow and tasks are saved together, so a partial plan is never stored.

**Technologies:** Python, PostgreSQL, SQLAlchemy

### 4. Safe rescheduling

When a joining date changes, the platform compares the current tasks with the new plan. It moves, adds, cancels or restarts tasks as needed, while completed work stays unchanged.

**Technologies:** Python, PostgreSQL transactions and row locks

### 5. Reliable background processing

Background workers run scheduled tasks and recover from interruptions. They include:

- Database locks so that two workers do not claim the same task
- Time-limited task ownership so that work can resume after a crash
- Execution keys that reduce duplicate actions
- Retries with increasing delays for temporary failures
- A separate waiting state for steps that depend on people

**Technologies:** Python asyncio, PostgreSQL, Redis, Tenacity

### 6. Helpdesk integration

The platform creates legal, hardware and account requests at the right time. It checks their status regularly and starts the next step when a request is complete.

**Technologies:** REST APIs, FastAPI, PostgreSQL

### 7. Human-approved HR record creation

HR reviews the candidate's details and confirms the action before an employee record is created. The platform rejects the approval if key details changed after the page was opened. It also checks selected fields after saving them to the HR platform.

**Technologies:** React, FastAPI, SHA-256 change detection, HR platform API

### 8. Email automation and template management

The platform sends scheduled emails for different regions. Authorised staff can edit templates in a visual editor, view earlier versions and restore them. Shared limits help prevent duplicate messages and avoid sending too many at once.

**Technologies:** Microsoft Graph, TipTap, Jinja2, Redis, PostgreSQL

### 9. Dashboards and AI-written reports

Dashboards show onboarding progress, delays and support requests. For the weekly leadership report, SQL calculates every figure and an LLM writes a short explanation. If the AI service is unavailable, the report uses standard text instead.

**Technologies:** React, Recharts, SQL, Anthropic Claude API, Jinja2

### 10. Security and access control

Staff sign in with their company account. Access depends on both their role and the records they are allowed to see. Salary fields are encrypted, and important actions are recorded in an audit log.

**Technologies:** Microsoft Entra ID, OAuth 2.0 with PKCE, Fernet encryption, PostgreSQL

## Architecture

OnboardFlow has a React frontend and a FastAPI backend. The backend is a **modular monolith**: the API and background workers share one codebase, with separate modules for business rules, data access and external services.

### High-level system diagram

```mermaid
flowchart TB
    Users["HR, recruitment, IT, managers and leadership"]
    Web["<b>Frontend container</b><br/>React app served by nginx"]

    subgraph Backend["Backend container"]
        direction LR
        API["<b>FastAPI application</b><br/>Business rules, security, approvals"]
        Jobs["<b>Background workers</b><br/>Tasks, ticket updates, reports"]
    end

    Storage[("<b>Supporting storage</b><br/>Redis: cache and coordination<br/>SharePoint: documents<br/>Azure Blob Storage: static media<br/>SQL Server: employee lookup")]
    PG[("<b>PostgreSQL</b><br/>Business data<br/>Workflow state<br/>Task queue")]
    Services["<b>External services</b><br/>Microsoft Entra ID: sign-in<br/>LLM APIs: extraction and summaries<br/>HR platform: employee records<br/>Helpdesk platform: requests<br/>Microsoft Graph: email"]

    Users --> Web
    Web --> API
    API --> Storage
    API --> PG
    API --> Services
    Jobs --> Storage
    Jobs --> PG
    Jobs --> Services
```

Both containers run on **Azure Container Apps**. The API and workers exchange tasks through PostgreSQL, not through direct calls.

### How a request moves through the system

1. A recruiter submits the candidate form.
2. The API checks the data, stores the documents and saves the candidate.
3. The planner creates the workflow and its tasks in PostgreSQL.
4. Background workers run each task when it is due and its earlier steps are complete.
5. The platform checks helpdesk requests and updates progress.
6. HR reviews the details and approves the employee record.
7. Dashboards and reports show the latest status.

### Deployment

- **Containers:** the frontend and backend have separate multi-stage Docker images. nginx serves the frontend and forwards API requests.
- **Hosting:** images are stored in Azure Container Registry and run on Azure Container Apps.
- **Background work:** workers run alongside the API. PostgreSQL and Redis coordinate work between running copies.
- **Quality checks:** continuous integration runs linting and automated tests.
- **Releases:** scripts build and deploy each version, followed by health checks.
- **Database changes:** Alembic manages versioned schema updates.

### Main design choices

| Choice | Benefit | Trade-off |
|---|---|---|
| Use PostgreSQL as the task queue | Candidate data and tasks are saved together | Workers must check the database regularly |
| Use fixed rules for the workflow | Actions are predictable and easy to audit | New processes need code changes |
| Keep a person in the AI process | Mistakes can be corrected before saving | Some manual review remains |
| Calculate report figures in SQL | Numbers can be tested and repeated | New figures need new queries |
| Run the API and workers together | Simpler deployment | They share computing resources |

---

*Published as a technical case study only. The original source code and internal documentation are private.*
