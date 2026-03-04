# Case Study: Smart-Ed Backend for DEPED Mabalacat Division Office

## Overview
Smart-Ed Backend is a Laravel 11 API built for the DEPED Mabalacat Division Office to collect, manage, and publish school data.

The platform serves two groups:
- Internal users (division administrators, leadership, and school accounts) through secured endpoints
- Public users through read-only transparency endpoints

Its main function is to centralize school reporting and make approved information accessible in a consistent and accountable way.

---

## Project Context
Before Smart-Ed, school reporting was often handled through disconnected files and manual follow-ups. This made it difficult to:
- monitor submission status across schools,
- validate and review data quickly,
- protect sensitive workflows with role-based access,
- and publish reliable public information.

The project objective was to provide a single backend platform for secure internal operations and transparent public data access.

---

## Solution Implemented
The backend was implemented as a modular Laravel API with the following capabilities:

1. **Secure Authentication and Authorization**
   - Token-based authentication using Laravel Sanctum
   - Policy-driven authorization with role/permission checks

2. **Structured Submission Workflow**
   - Submission lifecycle management with review actions (`approve` and `return`)
   - Deterministic submission numbers generated from academic year, school code, and submission type

3. **School Data Management**
   - Academic year, school, enrollment, resource, and KPI data modules
   - Dedicated school account endpoints for school-owned enrollment/resource data views

4. **Operational Visibility**
   - Notifications with mark-as-read endpoint
   - Activity logs for traceability
   - Dashboard endpoint for summarized internal monitoring

5. **Public Transparency Layer**
   - Public API namespace (`/api/public/*`) for home data, announcements, schools, enrollment data, resource data, KPI data, and division leadership information

6. **Realtime Readiness**
   - Broadcasting setup and private channels for authenticated, role-relevant updates

---

## Technology Stack
- Laravel 11 (PHP 8.2+)
- Laravel Sanctum
- Spatie packages: Permission, Activitylog, Query Builder, Searchable
- Pusher-compatible broadcasting support
- Scramble for API documentation (`/docs/api`)

---

## Core API Scope
Implemented route groups include:
- Authentication: `POST /api/login`, `POST /api/logout`
- Internal data management: users, academic years, schools, submissions, KPI, enrollment, resource, announcements, and division leadership
- Workflow actions: `POST /api/submissions/{submission}/approve`, `POST /api/submissions/{submission}/return`
- Monitoring: `GET /api/dashboard`, `GET /api/activity-logs`, notifications endpoints
- Public transparency: `/api/public/home`, `/api/public/announcements`, `/api/public/schools`, `/api/public/enrollment-data`, `/api/public/resource-data`, `/api/public/kpi-data`, `/api/public/division-leaderships`

---

## UI Screenshots
Latest interface screenshots for documentation and collaboration:



### Public UI
![Public Landing Page](screenshots/Public%20Page%20-%20Landing%20Page.png)
![Public Division Overview](screenshots/Public%20Page%20-%20Division%20Overview.png)
![Public Announcements](screenshots/Public%20Page%20-%20Announcements.png)

### User Dashboard
![User Dashboard](screenshots/Admin%20-%20Dashboard.png)
![Admin Division Overview](screenshots/Admin%20-%20Division%20Overview.png)
![Admin News and Alerts](screenshots/Admin%20-%20News%20%26%20Alerts.png)
![Admin Schools Directory](screenshots/Admin%20-%20Schools%20Directory.png)
![Admin Submissions](screenshots/Admin%20-%20Submissions.png)
![Admin System Management](screenshots/Admin%20-%20System%20Management.png)
---

## Outcomes
- Centralized and standardized school data submission workflows
- Improved review and monitoring through explicit status transitions and logs
- Clear separation between secured internal operations and public-facing transparency endpoints
- Stronger foundation for division-wide reporting and future analytics features
