# Hospital Enterprise Helpdesk & Ticket Management System
## Product Requirement Document (PRD) — Frontend & Backend Development

**Version:** 1.0  
**Date:** June 12, 2026  
**Status:** Draft for AI Agent Development  
**Target:** Full-Stack Implementation (Web + API)

---

## 1. Executive Summary

This document provides the complete technical specification for the Hospital Enterprise Helpdesk & Ticket Management System. It serves as the single source of truth for an AI Agent tasked with implementing the full-stack application — frontend (React.js) and backend (Laravel 12 REST API).

The system is a **multi-tenant, multi-department** ticketing platform serving IT, Maintenance, Housekeeping, HR, Accounts, Nursing, Biomedical, and other hospital departments through a centralized helpdesk interface.

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Web App    │  │  Mobile App  │  │  Notification Svcs   │  │
│  │  (React.js)  │  │ (React Native│  │  (Email/SMS/Push)    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────────────────┘  │
└─────────┼──────────────────┼────────────────────────────────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY LAYER                           │
│              Laravel 12 REST API (JSON over HTTPS)               │
│         JWT Authentication • Rate Limiting • CORS                │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Ticket     │  │   User &     │  │   Notification       │  │
│  │   Engine     │  │   RBAC       │  │   Engine             │  │
│  ├──────────────┤  ├──────────────┤  ├──────────────────────┤  │
│  │   SLA &      │  │   Workflow   │  │   Reporting &        │  │
│  │   Escalation │  │   Engine     │  │   Analytics          │  │
│  ├──────────────┤  ├──────────────┤  ├──────────────────────┤  │
│  │   Department │  │   Audit      │  │   File Upload        │  │
│  │   Router     │  │   Logger     │  │   (S3/Local)         │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │    MySQL     │  │   Redis      │  │   Queue (DB/SQS)     │  │
│  │  (Primary)   │  │  (Cache/Sess)│  │   (Background Jobs)    │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React.js | 18+ | SPA Web Application |
| Styling | Tailwind CSS | 3.4+ | Utility-first CSS |
| State | Redux Toolkit | 2.0+ | Global state management |
| Server State | React Query | 5.0+ | API caching, sync, mutations |
| HTTP Client | Axios | 1.6+ | API communication |
| Backend | Laravel | 12.x | REST API, business logic |
| Auth | JWT (tymon/jwt-auth) | 2.0+ | Stateless authentication |
| Database | MySQL | 8.0+ | Primary data store |
| Cache | Redis | 7.0+ | Session, cache, rate limiting |
| Queue | Laravel Queue (DB driver) | — | Background jobs |
| Search | Laravel Scout (optional) | — | Ticket search indexing |

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram (Core Tables)

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     users       │     │  departments    │     │   categories    │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id (PK)         │     │ id (PK)         │     │ id (PK)         │
│ name            │     │ name            │     │ department_id   │
│ email           │     │ code            │     │ name            │
│ password        │     │ description     │     │ description     │
│ phone           │     │ is_active       │     │ sla_hours       │
│ role_id (FK)    │◄────┤ is_active       │     │ is_active       │
│ department_id   │────►│ created_at      │     │ created_at      │
│ is_active       │     │ updated_at      │     │ updated_at      │
│ created_at      │     └─────────────────┘     └─────────────────┘
│ updated_at      │
└─────────────────┘
         │
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     roles       │     │    tickets      │     │ ticket_comments │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id (PK)         │     │ id (PK)         │     │ id (PK)         │
│ name            │     │ ticket_number   │     │ ticket_id (FK)  │
│ slug            │     │ title           │     │ user_id (FK)    │
│ permissions     │     │ description     │     │ comment         │
│ is_active       │     │ department_id   │────►│ is_internal     │
│ created_at      │     │ category_id     │     │ attachments     │
│ updated_at      │     │ requester_id    │     │ created_at      │
└─────────────────┘     │ assignee_id     │     │ updated_at      │
                        │ priority        │     └─────────────────┘
                        │ status          │
                        │ source          │     ┌─────────────────┐
                        │ sla_deadline    │     │ticket_attachments│
                        │ resolved_at     │     ├─────────────────┤
                        │ created_at      │     │ id (PK)         │
                        │ updated_at      │     │ ticket_id (FK)  │
                        └─────────────────┘     │ file_name       │
                                 │               │ file_path       │
                                 │               │ file_size       │
                                 ▼               │ mime_type       │
                        ┌─────────────────┐     │ uploaded_by     │
                        │  ticket_history │     │ created_at      │
                        ├─────────────────┤     └─────────────────┘
                        │ id (PK)         │
                        │ ticket_id (FK)  │     ┌─────────────────┐
                        │ user_id (FK)    │     │   escalations   │
                        │ field_name      │     ├─────────────────┤
                        │ old_value       │     │ id (PK)         │
                        │ new_value       │     │ ticket_id (FK)  │
                        │ created_at      │     │ escalated_by    │
                        └─────────────────┘     │ escalated_to    │
                                                  │ reason          │
                                                  │ level           │
                                                  │ created_at      │
                                                  └─────────────────┘
```

### 3.2 Table Specifications

#### `users`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| name | VARCHAR(255) | NOT NULL | Full name |
| email | VARCHAR(255) | UNIQUE, NOT NULL | Login email |
| password | VARCHAR(255) | NOT NULL | Hashed password (bcrypt) |
| phone | VARCHAR(20) | NULL | Contact number |
| avatar | VARCHAR(255) | NULL | Profile image path |
| role_id | BIGINT UNSIGNED | FK → roles.id | User role |
| department_id | BIGINT UNSIGNED | FK → departments.id, NULL | Assigned department |
| is_active | BOOLEAN | DEFAULT TRUE | Account status |
| email_verified_at | TIMESTAMP | NULL | Email verification |
| last_login_at | TIMESTAMP | NULL | Last login timestamp |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Record creation |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Record update |

**Indexes:** `email` (UNIQUE), `role_id`, `department_id`, `is_active`

#### `roles`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| name | VARCHAR(100) | NOT NULL | Display name (e.g., "System Admin") |
| slug | VARCHAR(100) | UNIQUE, NOT NULL | Machine name (e.g., "system_admin") |
| permissions | JSON | NULL | Array of permission strings |
| is_active | BOOLEAN | DEFAULT TRUE | Status |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

**Seed Data:**
- `system_admin` — Full system access
- `executive` — Dashboards, reports, KPIs only
- `department_manager` — SLA, performance, team oversight
- `team_lead` — Workload monitoring, escalations
- `technician` — Ticket resolution, assignments
- `helpdesk_agent` — Triage, routing, assignment
- `end_user` — Create tickets, track own tickets

#### `departments`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| name | VARCHAR(100) | NOT NULL | Department name |
| code | VARCHAR(20) | UNIQUE, NOT NULL | Short code (e.g., "IT", "MAINT") |
| description | TEXT | NULL | Details |
| color | VARCHAR(7) | DEFAULT '#3B82F6' | UI color hex |
| icon | VARCHAR(50) | NULL | Lucide icon name |
| is_active | BOOLEAN | DEFAULT TRUE | Status |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

**Seed Data:** IT, Software Support, Hardware Support, Network Support, Biomedical Engineering, Maintenance, Housekeeping, Nursing, HR, Accounts & Finance, Administration, Security, Pharmacy, Laboratory, Operations, Procurement, Facilities Management.

#### `categories`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| department_id | BIGINT UNSIGNED | FK → departments.id | Parent department |
| name | VARCHAR(100) | NOT NULL | Category name |
| description | TEXT | NULL | Details |
| sla_hours | INT UNSIGNED | DEFAULT 24 | SLA resolution time in hours |
| priority_default | ENUM('low','medium','high','critical') | DEFAULT 'medium' | Default priority |
| is_active | BOOLEAN | DEFAULT TRUE | Status |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

**Seed Examples:**
- IT: Application Errors (4h), Login Issues (2h), Email Problems (4h), Printer Issues (8h), Network Issues (2h)
- Maintenance: Electrical Faults (24h), AC Issues (12h), Plumbing (24h), Facility Maintenance (48h)
- Housekeeping: Cleaning Requests (4h), Waste Management (8h)
- HR: Employee Services (48h), Documentation (24h)
- Accounts: Payment Queries (24h), Financial Approvals (72h)

#### `tickets`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| ticket_number | VARCHAR(20) | UNIQUE, NOT NULL | Auto-generated (e.g., "TKT-2026-000001") |
| title | VARCHAR(255) | NOT NULL | Brief summary |
| description | LONGTEXT | NOT NULL | Detailed issue description |
| department_id | BIGINT UNSIGNED | FK → departments.id | Target department |
| category_id | BIGINT UNSIGNED | FK → categories.id | Issue category |
| requester_id | BIGINT UNSIGNED | FK → users.id | Ticket creator |
| assignee_id | BIGINT UNSIGNED | FK → users.id, NULL | Assigned technician |
| priority | ENUM('low','medium','high','critical') | DEFAULT 'medium' | Urgency level |
| status | ENUM('open','in_progress','on_hold','resolved','closed','cancelled') | DEFAULT 'open' | Current state |
| source | ENUM('web','mobile','email','phone','walk_in') | DEFAULT 'web' | Origin channel |
| sla_deadline | TIMESTAMP | NULL | Calculated deadline |
| sla_breached | BOOLEAN | DEFAULT FALSE | SLA breach flag |
| resolved_at | TIMESTAMP | NULL | Resolution timestamp |
| closed_at | TIMESTAMP | NULL | Closure timestamp |
| satisfaction_rating | TINYINT UNSIGNED | NULL | 1-5 star rating |
| satisfaction_comment | TEXT | NULL | Feedback text |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

**Indexes:** `ticket_number` (UNIQUE), `department_id`, `category_id`, `requester_id`, `assignee_id`, `status`, `priority`, `sla_deadline`, `created_at` (composite for reporting)

**Auto-generated ticket_number format:** `TKT-{YYYY}-{SEQUENCE}` where SEQUENCE is 6-digit zero-padded, auto-incrementing per year.

#### `ticket_comments`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| ticket_id | BIGINT UNSIGNED | FK → tickets.id, CASCADE | Parent ticket |
| user_id | BIGINT UNSIGNED | FK → users.id | Comment author |
| comment | LONGTEXT | NOT NULL | Comment body |
| is_internal | BOOLEAN | DEFAULT FALSE | Internal note vs public reply |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `ticket_attachments`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| ticket_id | BIGINT UNSIGNED | FK → tickets.id, CASCADE | Parent ticket |
| comment_id | BIGINT UNSIGNED | FK → ticket_comments.id, NULL, CASCADE | Optional comment attachment |
| file_name | VARCHAR(255) | NOT NULL | Original filename |
| file_path | VARCHAR(500) | NOT NULL | Storage path |
| file_size | BIGINT UNSIGNED | NOT NULL | Size in bytes |
| mime_type | VARCHAR(100) | NOT NULL | MIME type |
| uploaded_by | BIGINT UNSIGNED | FK → users.id | Uploader |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `ticket_history` (Audit Trail)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| ticket_id | BIGINT UNSIGNED | FK → tickets.id, CASCADE | Parent ticket |
| user_id | BIGINT UNSIGNED | FK → users.id | Actor |
| field_name | VARCHAR(50) | NOT NULL | Changed field (e.g., "status", "assignee_id") |
| old_value | TEXT | NULL | Previous value |
| new_value | TEXT | NULL | New value |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `escalations`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| ticket_id | BIGINT UNSIGNED | FK → tickets.id, CASCADE | Escalated ticket |
| escalated_by | BIGINT UNSIGNED | FK → users.id | Who escalated |
| escalated_to | BIGINT UNSIGNED | FK → users.id | Who received escalation |
| level | TINYINT UNSIGNED | DEFAULT 1 | Escalation level (1-3) |
| reason | TEXT | NOT NULL | Escalation reason |
| is_resolved | BOOLEAN | DEFAULT FALSE | Resolution status |
| resolved_at | TIMESTAMP | NULL | Resolution time |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `notifications`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| user_id | BIGINT UNSIGNED | FK → users.id, CASCADE | Recipient |
| type | VARCHAR(50) | NOT NULL | Notification type |
| title | VARCHAR(255) | NOT NULL | Notification title |
| message | TEXT | NOT NULL | Body |
| data | JSON | NULL | Structured payload |
| ticket_id | BIGINT UNSIGNED | FK → tickets.id, NULL | Related ticket |
| is_read | BOOLEAN | DEFAULT FALSE | Read status |
| read_at | TIMESTAMP | NULL | Read timestamp |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

**Indexes:** `user_id`, `is_read`, `created_at` (composite)

#### `slas` (SLA Configuration)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| department_id | BIGINT UNSIGNED | FK → departments.id, NULL | Department scope |
| category_id | BIGINT UNSIGNED | FK → categories.id, NULL | Category scope |
| priority | ENUM('low','medium','high','critical') | NOT NULL | Applicable priority |
| response_time_minutes | INT UNSIGNED | NOT NULL | First response SLA |
| resolution_time_hours | INT UNSIGNED | NOT NULL | Resolution SLA |
| business_hours_only | BOOLEAN | DEFAULT TRUE | Count only business hours |
| is_active | BOOLEAN | DEFAULT TRUE | Status |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `business_hours`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| day_of_week | TINYINT UNSIGNED | NOT NULL | 0=Sunday, 6=Saturday |
| is_working_day | BOOLEAN | DEFAULT TRUE | Working day flag |
| open_time | TIME | DEFAULT '08:00:00' | Opening time |
| close_time | TIME | DEFAULT '17:00:00' | Closing time |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

#### `holidays`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT UNSIGNED | PK, Auto Increment | Unique identifier |
| name | VARCHAR(100) | NOT NULL | Holiday name |
| date | DATE | NOT NULL | Holiday date |
| is_recurring | BOOLEAN | DEFAULT FALSE | Annual recurrence |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | — |

---

## 4. API Specification

### 4.1 Base URL & Headers

```
Base URL: /api/v1
Content-Type: application/json
Accept: application/json
Authorization: Bearer {jwt_token}
```

### 4.2 Authentication Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/auth/login` | Email/password login | No |
| POST | `/auth/refresh` | Refresh JWT token | Yes |
| POST | `/auth/logout` | Invalidate token | Yes |
| GET | `/auth/me` | Current user profile | Yes |
| PUT | `/auth/me` | Update profile | Yes |
| POST | `/auth/change-password` | Change password | Yes |
| POST | `/auth/forgot-password` | Request reset link | No |
| POST | `/auth/reset-password` | Reset with token | No |

**Request: POST /auth/login**
```json
{
  "email": "user@hospital.com",
  "password": "securePassword123",
  "device_name": "web_browser"
}
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "bearer",
    "expires_in": 3600,
    "refresh_token": "def502...",
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "user@hospital.com",
      "role": {
        "id": 1,
        "name": "System Administrator",
        "slug": "system_admin"
      },
      "department": {
        "id": 1,
        "name": "Information Technology",
        "code": "IT"
      },
      "permissions": ["ticket.create", "ticket.view.all", "user.manage"]
    }
  }
}
```

### 4.3 Ticket Endpoints

| Method | Endpoint | Description | Auth | Permissions |
|--------|----------|-------------|------|-------------|
| GET | `/tickets` | List tickets (paginated, filtered) | Yes | ticket.view.own / ticket.view.all / ticket.view.department |
| POST | `/tickets` | Create new ticket | Yes | ticket.create |
| GET | `/tickets/{id}` | Get ticket details | Yes | ticket.view.own / ticket.view.all |
| PUT | `/tickets/{id}` | Update ticket | Yes | ticket.edit.own / ticket.edit.all |
| DELETE | `/tickets/{id}` | Delete ticket (soft delete) | Yes | ticket.delete |
| POST | `/tickets/{id}/assign` | Assign ticket to user | Yes | ticket.assign |
| POST | `/tickets/{id}/status` | Update status | Yes | ticket.status.update |
| POST | `/tickets/{id}/priority` | Update priority | Yes | ticket.priority.update |
| POST | `/tickets/{id}/escalate` | Escalate ticket | Yes | ticket.escalate |
| POST | `/tickets/{id}/resolve` | Mark resolved | Yes | ticket.resolve |
| POST | `/tickets/{id}/close` | Close ticket | Yes | ticket.close |
| POST | `/tickets/{id}/reopen` | Reopen ticket | Yes | ticket.reopen |
| POST | `/tickets/{id}/comments` | Add comment | Yes | ticket.comment |
| GET | `/tickets/{id}/comments` | List comments | Yes | ticket.view.own / ticket.view.all |
| POST | `/tickets/{id}/attachments` | Upload attachment | Yes | ticket.attachment.upload |
| GET | `/tickets/{id}/history` | View audit trail | Yes | ticket.view.own / ticket.view.all |
| POST | `/tickets/{id}/rating` | Submit satisfaction rating | Yes | ticket.rate |

**Request: GET /tickets (Query Parameters)**
```
?page=1&per_page=25&status=open,in_progress&priority=high,critical
&department_id=1&category_id=5&assignee_id=10&requester_id=5
&search=printer&date_from=2026-06-01&date_to=2026-06-12
&sort_by=created_at&sort_order=desc&sla_breached=true
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "data": [
      {
        "id": 1,
        "ticket_number": "TKT-2026-000001",
        "title": "Printer not responding on Floor 3",
        "description": "The HP LaserJet on Floor 3 nursing station is not responding...",
        "department": { "id": 1, "name": "IT", "color": "#3B82F6" },
        "category": { "id": 4, "name": "Printer Issues", "sla_hours": 8 },
        "requester": { "id": 5, "name": "Sarah Johnson", "avatar": "..." },
        "assignee": { "id": 10, "name": "Mike Chen", "avatar": "..." },
        "priority": "high",
        "status": "in_progress",
        "source": "web",
        "sla_deadline": "2026-06-12T18:00:00Z",
        "sla_breached": false,
        "time_remaining": "4h 30m",
        "comments_count": 3,
        "attachments_count": 1,
        "created_at": "2026-06-12T10:00:00Z",
        "updated_at": "2026-06-12T12:30:00Z"
      }
    ],
    "meta": {
      "current_page": 1,
      "per_page": 25,
      "total": 156,
      "last_page": 7,
      "from": 1,
      "to": 25
    }
  }
}
```

**Request: POST /tickets**
```json
{
  "title": "Air conditioning not working in Ward B",
  "description": "The AC unit in Ward B room 205 is blowing warm air. Temperature is currently 28°C.",
  "department_id": 6,
  "category_id": 12,
  "priority": "high",
  "source": "web",
  "attachments": ["file_upload_token_1", "file_upload_token_2"]
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Ticket created successfully",
  "data": {
    "id": 157,
    "ticket_number": "TKT-2026-000157",
    "title": "Air conditioning not working in Ward B",
    "status": "open",
    "sla_deadline": "2026-06-12T22:00:00Z",
    "created_at": "2026-06-12T10:00:00Z"
  }
}
```

### 4.4 Dashboard & Analytics Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/dashboard/summary` | KPI cards data | Yes |
| GET | `/dashboard/tickets-by-status` | Status distribution | Yes |
| GET | `/dashboard/tickets-by-priority` | Priority distribution | Yes |
| GET | `/dashboard/tickets-by-department` | Department breakdown | Yes |
| GET | `/dashboard/sla-performance` | SLA compliance metrics | Yes |
| GET | `/dashboard/team-workload` | Team workload chart | Yes |
| GET | `/dashboard/ticket-trends` | Ticket volume over time | Yes |
| GET | `/dashboard/recent-activity` | Recent system activity | Yes |
| GET | `/dashboard/my-tickets` | Current user's ticket summary | Yes |

**Response: GET /dashboard/summary**
```json
{
  "success": true,
  "data": {
    "total_tickets": 1247,
    "open_tickets": 156,
    "in_progress_tickets": 89,
    "resolved_today": 34,
    "sla_breached": 12,
    "avg_resolution_time": "6h 45m",
    "pending_assignments": 23,
    "my_open_tickets": 5,
    "my_assigned_tickets": 8,
    "unread_notifications": 7
  }
}
```

### 4.5 Notification Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/notifications` | List notifications | Yes |
| GET | `/notifications/unread-count` | Unread count | Yes |
| POST | `/notifications/{id}/read` | Mark as read | Yes |
| POST | `/notifications/read-all` | Mark all as read | Yes |
| DELETE | `/notifications/{id}` | Delete notification | Yes |

### 4.6 Department & Category Endpoints

| Method | Endpoint | Description | Auth | Permissions |
|--------|----------|-------------|------|-------------|
| GET | `/departments` | List all departments | Yes | — |
| GET | `/departments/{id}` | Department details | Yes | — |
| POST | `/departments` | Create department | Yes | department.manage |
| PUT | `/departments/{id}` | Update department | Yes | department.manage |
| DELETE | `/departments/{id}` | Delete department | Yes | department.manage |
| GET | `/departments/{id}/categories` | List categories | Yes | — |
| GET | `/categories` | List all categories | Yes | — |
| POST | `/categories` | Create category | Yes | category.manage |
| PUT | `/categories/{id}` | Update category | Yes | category.manage |
| DELETE | `/categories/{id}` | Delete category | Yes | category.manage |

### 4.7 User Management Endpoints

| Method | Endpoint | Description | Auth | Permissions |
|--------|----------|-------------|------|-------------|
| GET | `/users` | List users | Yes | user.view |
| POST | `/users` | Create user | Yes | user.create |
| GET | `/users/{id}` | User details | Yes | user.view |
| PUT | `/users/{id}` | Update user | Yes | user.edit |
| DELETE | `/users/{id}` | Delete user | Yes | user.delete |
| POST | `/users/{id}/activate` | Activate user | Yes | user.edit |
| POST | `/users/{id}/deactivate` | Deactivate user | Yes | user.edit |
| GET | `/users/{id}/tickets` | User's tickets | Yes | user.view |

### 4.8 Report Endpoints

| Method | Endpoint | Description | Auth | Permissions |
|--------|----------|-------------|------|-------------|
| GET | `/reports/performance` | Performance report | Yes | report.view |
| GET | `/reports/sla` | SLA compliance report | Yes | report.view |
| GET | `/reports/department` | Department analytics | Yes | report.view |
| GET | `/reports/technician` | Technician performance | Yes | report.view |
| GET | `/reports/ticket-volume` | Ticket volume report | Yes | report.view |
| GET | `/reports/export` | Export report (PDF/Excel) | Yes | report.export |

### 4.9 File Upload Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/uploads/temp` | Upload temporary file | Yes |
| POST | `/uploads/attach` | Attach file to ticket | Yes |
| GET | `/uploads/{path}` | Download file | Yes |

### 4.10 Standard Response Format

**Success Response (200/201):**
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { ... },
  "meta": { ... }
}
```

**Error Response (4xx/5xx):**
```json
{
  "success": false,
  "message": "Validation failed",
  "errors": {
    "email": ["The email field is required."],
    "password": ["The password must be at least 8 characters."]
  },
  "code": 422
}
```

**HTTP Status Codes:**
- `200` — Success
- `201` — Created
- `400` — Bad Request
- `401` — Unauthorized
- `403` — Forbidden (insufficient permissions)
- `404` — Not Found
- `422` — Validation Error
- `429` — Too Many Requests
- `500` — Server Error

---

## 5. Frontend Specification

### 5.1 Application Structure

```
src/
├── api/                    # Axios instances & API service functions
│   ├── axios.js
│   ├── auth.js
│   ├── tickets.js
│   ├── dashboard.js
│   ├── notifications.js
│   ├── users.js
│   ├── departments.js
│   └── reports.js
├── components/             # Reusable UI components
│   ├── common/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Select.jsx
│   │   ├── Modal.jsx
│   │   ├── Table.jsx
│   │   ├── Pagination.jsx
│   │   ├── Badge.jsx
│   │   ├── Avatar.jsx
│   │   ├── Skeleton.jsx
│   │   ├── EmptyState.jsx
│   │   ├── LoadingSpinner.jsx
│   │   └── Toast.jsx
│   ├── layout/
│   │   ├── Sidebar.jsx
│   │   ├── Header.jsx
│   │   ├── NotificationBell.jsx
│   │   ├── Breadcrumb.jsx
│   │   └── Layout.jsx
│   ├── tickets/
│   │   ├── TicketCard.jsx
│   │   ├── TicketTable.jsx
│   │   ├── TicketKanban.jsx
│   │   ├── TicketFilters.jsx
│   │   ├── TicketStatusBadge.jsx
│   │   ├── PriorityBadge.jsx
│   │   ├── TicketDetail.jsx
│   │   ├── CommentThread.jsx
│   │   ├── TicketHistory.jsx
│   │   └── CreateTicketModal.jsx
│   └── dashboard/
│       ├── KPICard.jsx
│       ├── ChartCard.jsx
│       ├── StatusChart.jsx
│       ├── PriorityChart.jsx
│       ├── DepartmentChart.jsx
│       ├── TrendChart.jsx
│       └── RecentActivity.jsx
├── hooks/                  # Custom React hooks
│   ├── useAuth.js
│   ├── useTickets.js
│   ├── useNotifications.js
│   ├── useDashboard.js
│   ├── usePermissions.js
│   └── useDebounce.js
├── store/                  # Redux Toolkit slices
│   ├── store.js
│   ├── slices/
│   │   ├── authSlice.js
│   │   ├── ticketSlice.js
│   │   ├── notificationSlice.js
│   │   ├── uiSlice.js
│   │   └── dashboardSlice.js
│   └── thunks/
│       ├── authThunks.js
│       └── ticketThunks.js
├── pages/                  # Route-level pages
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── Tickets/
│   │   ├── TicketList.jsx
│   │   ├── TicketDetail.jsx
│   │   └── TicketCreate.jsx
│   ├── Users/
│   │   ├── UserList.jsx
│   │   └── UserDetail.jsx
│   ├── Departments/
│   │   └── DepartmentList.jsx
│   ├── Reports/
│   │   └── ReportDashboard.jsx
│   ├── Settings/
│   │   ├── Profile.jsx
│   │   └── SystemSettings.jsx
│   └── NotFound.jsx
├── routes/                 # Route configuration
│   ├── AppRoutes.jsx
│   └── ProtectedRoute.jsx
├── utils/                  # Utilities
│   ├── constants.js
│   ├── helpers.js
│   ├── formatters.js
│   └── validators.js
├── styles/                 # Global styles
│   └── index.css
├── App.jsx
└── main.jsx
```

### 5.2 Routing Structure

| Route | Component | Auth Required | Permissions |
|-------|-----------|---------------|-------------|
| `/login` | Login | No | — |
| `/` | Dashboard | Yes | — |
| `/tickets` | TicketList | Yes | ticket.view.own / ticket.view.all |
| `/tickets/:id` | TicketDetail | Yes | ticket.view.own / ticket.view.all |
| `/tickets/new` | TicketCreate | Yes | ticket.create |
| `/users` | UserList | Yes | user.view |
| `/users/:id` | UserDetail | Yes | user.view |
| `/departments` | DepartmentList | Yes | department.view |
| `/reports` | ReportDashboard | Yes | report.view |
| `/settings/profile` | Profile | Yes | — |
| `/settings/system` | SystemSettings | Yes | system.manage |
| `*` | NotFound | No | — |

### 5.3 State Management (Redux Toolkit)

**authSlice:**
- `user`: Current user object
- `token`: JWT access token
- `refreshToken`: JWT refresh token
- `isAuthenticated`: Boolean
- `isLoading`: Boolean
- `error`: String

**ticketSlice:**
- `tickets`: Array of ticket objects
- `selectedTicket`: Single ticket detail
- `filters`: Active filter state
- `pagination`: Page, perPage, total
- `viewMode`: 'table' | 'kanban'
- `isLoading`: Boolean
- `error`: String

**notificationSlice:**
- `notifications`: Array
- `unreadCount`: Number
- `isOpen`: Boolean (dropdown state)

**uiSlice:**
- `sidebarOpen`: Boolean
- `theme`: 'dark' (fixed, no light mode)
- `toasts`: Array of toast notifications
- `modal`: Active modal state

### 5.4 React Query Configuration

```javascript
// Query client setup
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,    // 5 minutes
      cacheTime: 10 * 60 * 1000,   // 10 minutes
      retry: 2,
      refetchOnWindowFocus: false,
    },
  },
});

// Key patterns
const ticketKeys = {
  all: ['tickets'],
  lists: (filters) => ['tickets', 'list', filters],
  detail: (id) => ['tickets', 'detail', id],
  comments: (id) => ['tickets', 'comments', id],
  history: (id) => ['tickets', 'history', id],
};

const dashboardKeys = {
  summary: ['dashboard', 'summary'],
  charts: ['dashboard', 'charts'],
};

const notificationKeys = {
  all: ['notifications'],
  unread: ['notifications', 'unread'],
};
```

### 5.5 Axios Interceptor Setup

```javascript
// Request interceptor: Attach JWT token
axios.interceptors.request.use((config) => {
  const token = store.getState().auth.token;
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response interceptor: Handle 401, refresh token, queue requests
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      const refreshToken = store.getState().auth.refreshToken;
      try {
        const { data } = await axios.post('/api/v1/auth/refresh', { refresh_token: refreshToken });
        store.dispatch(setToken(data.data.access_token));
        originalRequest.headers.Authorization = `Bearer ${data.data.access_token}`;
        return axios(originalRequest);
      } catch (refreshError) {
        store.dispatch(logout());
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }
    return Promise.reject(error);
  }
);
```

### 5.6 Permission-Based UI Rendering

```javascript
// usePermissions hook
const usePermissions = () => {
  const user = useSelector(state => state.auth.user);
  const hasPermission = (permission) => user?.permissions?.includes(permission) || user?.role?.slug === 'system_admin';
  const hasAnyPermission = (permissions) => permissions.some(p => hasPermission(p));
  const hasRole = (roleSlug) => user?.role?.slug === roleSlug;
  return { hasPermission, hasAnyPermission, hasRole };
};

// Usage in components
const { hasPermission } = usePermissions();
{hasPermission('ticket.delete') && <DeleteButton />}
```

---

## 6. Backend Specification (Laravel 12)

### 6.1 Project Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Api/
│   │   │   ├── AuthController.php
│   │   │   ├── TicketController.php
│   │   │   ├── DashboardController.php
│   │   │   ├── NotificationController.php
│   │   │   ├── UserController.php
│   │   │   ├── DepartmentController.php
│   │   │   ├── CategoryController.php
│   │   │   ├── ReportController.php
│   │   │   ├── UploadController.php
│   │   │   └── EscalationController.php
│   │   └── Controller.php
│   ├── Middleware/
│   │   ├── JwtAuthenticate.php
│   │   ├── CheckPermission.php
│   │   ├── RateLimitByUser.php
│   │   └── LogApiRequests.php
│   ├── Requests/
│   │   ├── Auth/
│   │   │   ├── LoginRequest.php
│   │   │   └── ChangePasswordRequest.php
│   │   ├── Ticket/
│   │   │   ├── CreateTicketRequest.php
│   │   │   ├── UpdateTicketRequest.php
│   │   │   ├── UpdateStatusRequest.php
│   │   │   └── AddCommentRequest.php
│   │   ├── User/
│   │   │   ├── CreateUserRequest.php
│   │   │   └── UpdateUserRequest.php
│   │   └── Department/
│   │       ├── CreateDepartmentRequest.php
│   │       └── CreateCategoryRequest.php
│   └── Resources/
│       ├── UserResource.php
│       ├── TicketResource.php
│       ├── TicketListResource.php
│       ├── CommentResource.php
│       ├── NotificationResource.php
│       ├── DepartmentResource.php
│       ├── DashboardResource.php
│       └── ActivityResource.php
├── Models/
│   ├── User.php
│   ├── Role.php
│   ├── Department.php
│   ├── Category.php
│   ├── Ticket.php
│   ├── TicketComment.php
│   ├── TicketAttachment.php
│   ├── TicketHistory.php
│   ├── Escalation.php
│   ├── Notification.php
│   ├── Sla.php
│   ├── BusinessHour.php
│   └── Holiday.php
├── Services/
│   ├── TicketService.php
│   ├── SlaService.php
│   ├── NotificationService.php
│   ├── EscalationService.php
│   ├── ReportService.php
│   ├── UploadService.php
│   └── AuthService.php
├── Repositories/
│   ├── TicketRepository.php
│   ├── UserRepository.php
│   └── DashboardRepository.php
├── Events/
│   ├── TicketCreated.php
│   ├── TicketAssigned.php
│   ├── TicketStatusChanged.php
│   ├── TicketEscalated.php
│   ├── SlaBreached.php
│   └── CommentAdded.php
├── Listeners/
│   ├── SendTicketNotification.php
│   ├── UpdateSlaDeadline.php
│   ├── LogTicketActivity.php
│   └── CheckEscalationRules.php
├── Jobs/
│   ├── SendEmailNotification.php
│   ├── SendSmsNotification.php
│   ├── SendPushNotification.php
│   ├── GenerateDailyReport.php
│   ├── CheckSlaDeadlines.php
│   └── ProcessEscalations.php
├── Policies/
│   ├── TicketPolicy.php
│   └── UserPolicy.php
├── Providers/
│   ├── AppServiceProvider.php
│   ├── AuthServiceProvider.php
│   └── EventServiceProvider.php
└── Helpers/
    └── helpers.php

config/
├── jwt.php
├── permissions.php
└── hospital.php

routes/
├── api.php
└── console.php

database/
├── migrations/
├── seeders/
│   ├── RoleSeeder.php
│   ├── DepartmentSeeder.php
│   ├── CategorySeeder.php
│   ├── UserSeeder.php
│   └── SlaSeeder.php
└── factories/
```

### 6.2 Key Service Implementations

#### TicketService

```php
class TicketService
{
    public function createTicket(array $data, User $requester): Ticket
    {
        $ticket = DB::transaction(function () use ($data, $requester) {
            // Generate ticket number
            $ticketNumber = $this->generateTicketNumber();

            // Calculate SLA deadline
            $slaDeadline = $this->slaService->calculateDeadline(
                $data['department_id'],
                $data['category_id'],
                $data['priority']
            );

            $ticket = Ticket::create([
                'ticket_number' => $ticketNumber,
                'title' => $data['title'],
                'description' => $data['description'],
                'department_id' => $data['department_id'],
                'category_id' => $data['category_id'],
                'requester_id' => $requester->id,
                'priority' => $data['priority'],
                'status' => 'open',
                'source' => $data['source'] ?? 'web',
                'sla_deadline' => $slaDeadline,
            ]);

            // Handle attachments
            if (!empty($data['attachments'])) {
                $this->uploadService->attachToTicket($data['attachments'], $ticket);
            }

            // Log creation
            $this->logHistory($ticket, 'created', null, null, $requester);

            // Dispatch events
            event(new TicketCreated($ticket));

            return $ticket;
        });

        return $ticket;
    }

    public function assignTicket(Ticket $ticket, User $assignee, User $actor): Ticket
    {
        $oldAssignee = $ticket->assignee_id;

        $ticket->update([
            'assignee_id' => $assignee->id,
            'status' => $ticket->status === 'open' ? 'in_progress' : $ticket->status,
        ]);

        $this->logHistory($ticket, 'assignee_id', $oldAssignee, $assignee->id, $actor);
        event(new TicketAssigned($ticket, $assignee));

        return $ticket->fresh();
    }

    public function updateStatus(Ticket $ticket, string $status, User $actor): Ticket
    {
        $oldStatus = $ticket->status;
        $updates = ['status' => $status];

        if ($status === 'resolved') {
            $updates['resolved_at'] = now();
        } elseif ($status === 'closed') {
            $updates['closed_at'] = now();
        }

        $ticket->update($updates);

        $this->logHistory($ticket, 'status', $oldStatus, $status, $actor);
        event(new TicketStatusChanged($ticket, $oldStatus, $status));

        return $ticket->fresh();
    }

    private function generateTicketNumber(): string
    {
        $year = now()->year;
        $lastTicket = Ticket::whereYear('created_at', $year)
            ->orderBy('id', 'desc')
            ->first();

        $sequence = $lastTicket 
            ? (int) substr($lastTicket->ticket_number, -6) + 1 
            : 1;

        return sprintf('TKT-%d-%06d', $year, $sequence);
    }
}
```

#### SlaService

```php
class SlaService
{
    public function calculateDeadline(int $departmentId, int $categoryId, string $priority): Carbon
    {
        // Get SLA configuration
        $sla = Sla::where(function ($query) use ($departmentId, $categoryId, $priority) {
            $query->where('department_id', $departmentId)
                  ->where('category_id', $categoryId)
                  ->where('priority', $priority);
        })->orWhere(function ($query) use ($departmentId, $priority) {
            $query->where('department_id', $departmentId)
                  ->whereNull('category_id')
                  ->where('priority', $priority);
        })->orWhere(function ($query) use ($priority) {
            $query->whereNull('department_id')
                  ->whereNull('category_id')
                  ->where('priority', $priority);
        })->where('is_active', true)
          ->orderByRaw('category_id IS NOT NULL DESC, department_id IS NOT NULL DESC')
          ->first();

        if (!$sla) {
            return now()->addHours(24); // Default fallback
        }

        if ($sla->business_hours_only) {
            return $this->addBusinessHours(now(), $sla->resolution_time_hours);
        }

        return now()->addHours($sla->resolution_time_hours);
    }

    public function addBusinessHours(Carbon $startTime, int $hours): Carbon
    {
        $current = $startTime->copy();
        $hoursRemaining = $hours;

        while ($hoursRemaining > 0) {
            $businessHours = BusinessHour::where('day_of_week', $current->dayOfWeek)
                ->where('is_working_day', true)
                ->first();

            if (!$businessHours || Holiday::where('date', $current->toDateString())->exists()) {
                $current->addDay()->setTimeFromTimeString($businessHours?->open_time ?? '08:00:00');
                continue;
            }

            $endOfDay = $current->copy()->setTimeFromTimeString($businessHours->close_time);
            $hoursToday = $current->diffInHours($endOfDay, false);

            if ($hoursToday >= $hoursRemaining) {
                $current->addHours($hoursRemaining);
                $hoursRemaining = 0;
            } else {
                $hoursRemaining -= max(0, $hoursToday);
                $current->addDay()->setTimeFromTimeString($businessHours->open_time);
            }
        }

        return $current;
    }

    public function checkBreaches(): void
    {
        $breachedTickets = Ticket::where('sla_breached', false)
            ->where('status', 'not in', ['resolved', 'closed', 'cancelled'])
            ->where('sla_deadline', '<', now())
            ->get();

        foreach ($breachedTickets as $ticket) {
            $ticket->update(['sla_breached' => true]);
            event(new SlaBreached($ticket));
        }
    }
}
```

#### NotificationService

```php
class NotificationService
{
    public function notifyTicketCreated(Ticket $ticket): void
    {
        // Notify department technicians
        $technicians = User::where('department_id', $ticket->department_id)
            ->where('is_active', true)
            ->whereHas('role', fn($q) => $q->whereIn('slug', ['technician', 'team_lead', 'department_manager']))
            ->get();

        foreach ($technicians as $user) {
            $this->createNotification($user, 'ticket_created', 
                "New Ticket: {$ticket->title}",
                "Ticket #{$ticket->ticket_number} has been created in your department.",
                $ticket->id
            );
        }

        // Notify requester
        $this->createNotification($ticket->requester, 'ticket_created',
            "Ticket Submitted: {$ticket->title}",
            "Your ticket #{$ticket->ticket_number} has been received. We'll update you shortly.",
            $ticket->id
        );
    }

    public function notifyTicketAssigned(Ticket $ticket, User $assignee): void
    {
        $this->createNotification($assignee, 'ticket_assigned',
            "Ticket Assigned: {$ticket->title}",
            "You have been assigned ticket #{$ticket->ticket_number}.",
            $ticket->id
        );
    }

    public function notifyStatusChange(Ticket $ticket, string $oldStatus, string $newStatus): void
    {
        $this->createNotification($ticket->requester, 'status_changed',
            "Ticket Updated: {$ticket->ticket_number}",
            "Status changed from {$oldStatus} to {$newStatus}.",
            $ticket->id
        );
    }

    public function notifySlaBreached(Ticket $ticket): void
    {
        $managers = User::whereHas('role', fn($q) => $q->whereIn('slug', ['department_manager', 'system_admin']))
            ->get();

        foreach ($managers as $manager) {
            $this->createNotification($manager, 'sla_breached',
                "SLA Breached: {$ticket->ticket_number}",
                "Ticket #{$ticket->ticket_number} has exceeded its SLA deadline.",
                $ticket->id
            );
        }
    }

    private function createNotification(User $user, string $type, string $title, string $message, ?int $ticketId = null): void
    {
        $notification = Notification::create([
            'user_id' => $user->id,
            'type' => $type,
            'title' => $title,
            'message' => $message,
            'ticket_id' => $ticketId,
        ]);

        // Queue email notification
        dispatch(new SendEmailNotification($user, $notification));

        // Queue push notification if mobile token exists
        if ($user->push_tokens) {
            dispatch(new SendPushNotification($user, $notification));
        }
    }
}
```

### 6.3 Middleware

**JwtAuthenticate:**
- Extract JWT from `Authorization: Bearer {token}` header
- Validate token signature and expiration
- Attach authenticated user to request
- Return 401 if invalid or expired

**CheckPermission:**
- Accept permission string as parameter
- Check if authenticated user has permission (via role.permissions JSON)
- System admin bypasses all permission checks
- Return 403 if insufficient permissions

**RateLimitByUser:**
- Rate limit: 100 requests per minute per user
- Rate limit: 10 login attempts per minute per IP
- Use Redis for rate limit storage
- Return 429 with `Retry-After` header if exceeded

### 6.4 Background Jobs & Scheduling

**Queue Workers (Database Driver):**
```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    // Check SLA breaches every 5 minutes
    $schedule->job(new CheckSlaDeadlines())->everyFiveMinutes();

    // Process pending escalations every 10 minutes
    $schedule->job(new ProcessEscalations())->everyTenMinutes();

    // Send daily summary report at 8:00 AM
    $schedule->job(new GenerateDailyReport())->dailyAt('08:00');

    // Clean old notifications (30+ days) weekly
    $schedule->command('notifications:cleanup')->weekly();
}
```

### 6.5 Event-Listener Mapping

```php
// EventServiceProvider
protected $listen = [
    TicketCreated::class => [
        SendTicketNotification::class,
        UpdateSlaDeadline::class,
    ],
    TicketAssigned::class => [
        SendTicketNotification::class,
        LogTicketActivity::class,
    ],
    TicketStatusChanged::class => [
        SendTicketNotification::class,
        LogTicketActivity::class,
        CheckEscalationRules::class,
    ],
    TicketEscalated::class => [
        SendTicketNotification::class,
        LogTicketActivity::class,
    ],
    SlaBreached::class => [
        SendTicketNotification::class,
        LogTicketActivity::class,
    ],
    CommentAdded::class => [
        SendTicketNotification::class,
    ],
];
```

---

## 7. Authentication & Authorization

### 7.1 JWT Authentication Flow

```
┌─────────┐                    ┌─────────┐                    ┌─────────┐
│  Client │ ──POST /login────► │ Laravel │ ──Validate─────► │  MySQL  │
│         │    {email, pass}   │         │    Credentials     │         │
│         │                    │         │◄───User Data───── │         │
│         │◄─JWT Tokens────────│         │                    │         │
│         │  {access, refresh} │         │                    │         │
│         │                    │         │                    │         │
│         │ ──API Request────► │         │ ──Verify JWT─────► │  Redis  │
│         │  Authorization:     │         │    (Blacklisted?)  │         │
│         │  Bearer {token}     │         │◄───Valid/Invalid──│         │
│         │                    │         │                    │         │
│         │◄─401 Unauthorized──│         │  [If expired]      │         │
│         │                    │         │                    │         │
│         │ ──POST /refresh──► │         │ ──Verify Refresh──►│  Redis  │
│         │   {refresh_token}  │         │                    │         │
│         │◄─New Tokens────────│         │◄───Valid──────────│         │
│         │                    │         │                    │         │
│         │ ──POST /logout───► │         │ ──Blacklist JWT──►│  Redis  │
│         │                    │         │    Store in BL     │         │
└─────────┘                    └─────────┘                    └─────────┘
```

### 7.2 Role-Based Access Control (RBAC)

**Permission List:**

| Permission | Description | Roles |
|-----------|-------------|-------|
| `ticket.create` | Create new tickets | All roles |
| `ticket.view.own` | View own tickets | end_user, helpdesk_agent, technician |
| `ticket.view.department` | View department tickets | team_lead, department_manager |
| `ticket.view.all` | View all tickets | system_admin, executive |
| `ticket.edit.own` | Edit own tickets | end_user |
| `ticket.edit.all` | Edit any ticket | helpdesk_agent, technician, team_lead, department_manager, system_admin |
| `ticket.delete` | Delete tickets | system_admin |
| `ticket.assign` | Assign tickets to users | helpdesk_agent, team_lead, department_manager, system_admin |
| `ticket.status.update` | Change ticket status | technician, team_lead, department_manager, system_admin |
| `ticket.priority.update` | Change priority | helpdesk_agent, team_lead, department_manager, system_admin |
| `ticket.escalate` | Escalate tickets | technician, team_lead, department_manager |
| `ticket.resolve` | Mark as resolved | technician, team_lead, department_manager |
| `ticket.close` | Close tickets | helpdesk_agent, technician, team_lead, requester (own) |
| `ticket.reopen` | Reopen closed tickets | helpdesk_agent, team_lead, requester (own) |
| `ticket.comment` | Add comments | All roles |
| `ticket.attachment.upload` | Upload attachments | All roles |
| `ticket.rate` | Submit satisfaction rating | end_user (own tickets) |
| `user.view` | View users | system_admin, department_manager, team_lead |
| `user.create` | Create users | system_admin, department_manager |
| `user.edit` | Edit users | system_admin, department_manager |
| `user.delete` | Delete users | system_admin |
| `department.manage` | Manage departments | system_admin |
| `category.manage` | Manage categories | system_admin, department_manager |
| `report.view` | View reports | system_admin, executive, department_manager |
| `report.export` | Export reports | system_admin, executive, department_manager |
| `system.manage` | System configuration | system_admin |
| `notification.view` | View notifications | All roles |

### 7.3 Ticket Visibility Rules

```php
// TicketPolicy::view()
public function view(User $user, Ticket $ticket): bool
{
    // User can view if:
    // 1. They are the requester
    if ($user->id === $ticket->requester_id) return true;

    // 2. They are the assignee
    if ($user->id === $ticket->assignee_id) return true;

    // 3. They are in the same department and have department view permission
    if ($user->department_id === $ticket->department_id && 
        $user->hasPermission('ticket.view.department')) return true;

    // 4. They have global view permission
    if ($user->hasPermission('ticket.view.all')) return true;

    // 5. They are system admin
    if ($user->role->slug === 'system_admin') return true;

    return false;
}
```

---

## 8. Notification System

### 8.1 Notification Channels

| Channel | Trigger Events | Recipient |
|---------|---------------|-----------|
| **In-App** | All events | Relevant users |
| **Email** | Ticket created, assigned, status changed, SLA breached, escalated | Requester, assignee, managers |
| **SMS** | SLA breached, critical ticket created, escalation | Managers, assignees |
| **Push** | All events (if mobile app installed) | Relevant users |

### 8.2 Notification Templates

**Email: Ticket Created**
```
Subject: [Ticket #{number}] {title} - Submitted
Body:
Hello {name},

Your ticket has been successfully submitted.

Ticket Number: {ticket_number}
Title: {title}
Department: {department}
Category: {category}
Priority: {priority}
SLA Deadline: {sla_deadline}

You can track the status here: {ticket_url}

---
Hospital Enterprise Helpdesk
```

**Email: Ticket Assigned**
```
Subject: [Ticket #{number}] Assigned to You
Body:
Hello {name},

You have been assigned a new ticket.

Ticket Number: {ticket_number}
Title: {title}
Priority: {priority}
SLA Deadline: {sla_deadline}

Please review and begin work immediately.

View Ticket: {ticket_url}
```

**Email: SLA Breached**
```
Subject: [URGENT] SLA Breached - Ticket #{number}
Body:
Hello {name},

Ticket #{ticket_number} has exceeded its SLA deadline.

Title: {title}
Department: {department}
Assigned To: {assignee}
Deadline: {sla_deadline}
Current Status: {status}

Immediate action is required.

View Ticket: {ticket_url}
```

### 8.3 In-App Notification Payload

```json
{
  "id": 1,
  "type": "ticket_assigned",
  "title": "Ticket Assigned: Printer not responding",
  "message": "You have been assigned ticket #TKT-2026-000001.",
  "data": {
    "ticket_id": 1,
    "ticket_number": "TKT-2026-000001",
    "title": "Printer not responding on Floor 3",
    "priority": "high",
    "status": "in_progress"
  },
  "is_read": false,
  "read_at": null,
  "created_at": "2026-06-12T10:30:00Z"
}
```

---

## 9. SLA & Escalation Engine

### 9.1 SLA Configuration Matrix

| Priority | Default Response | Default Resolution | Business Hours |
|----------|-----------------|-------------------|----------------|
| Critical | 15 minutes | 2 hours | Yes |
| High | 1 hour | 8 hours | Yes |
| Medium | 4 hours | 24 hours | Yes |
| Low | 8 hours | 72 hours | Yes |

### 9.2 Escalation Rules

| Level | Trigger | Action | Notify |
|-------|---------|--------|--------|
| **Level 1** | 50% of SLA elapsed, status = open | Auto-assign to available technician | Team Lead |
| **Level 2** | 75% of SLA elapsed, status ≠ resolved | Escalate to Team Lead + Department Manager | Team Lead, Manager |
| **Level 3** | SLA breached | Escalate to Department Manager + System Admin | Manager, Admin, Executive |

### 9.3 Escalation Job Logic

```php
class ProcessEscalations implements ShouldQueue
{
    public function handle(): void
    {
        $tickets = Ticket::where('status', 'not in', ['resolved', 'closed', 'cancelled'])
            ->where('sla_breached', false)
            ->get();

        foreach ($tickets as $ticket) {
            $slaProgress = $this->calculateSlaProgress($ticket);

            if ($slaProgress >= 0.5 && $ticket->assignee_id === null) {
                // Level 1: Auto-assign
                $technician = $this->findAvailableTechnician($ticket->department_id);
                if ($technician) {
                    app(TicketService::class)->assignTicket($ticket, $technician, SystemUser::first());
                    event(new TicketEscalated($ticket, 1, 'Auto-assigned due to SLA threshold'));
                }
            }

            if ($slaProgress >= 0.75 && $ticket->status !== 'resolved') {
                // Level 2: Escalate to leads
                event(new TicketEscalated($ticket, 2, 'SLA at 75%, resolution required'));
            }

            if ($ticket->sla_deadline < now()) {
                // Level 3: SLA breached
                $ticket->update(['sla_breached' => true]);
                event(new SlaBreached($ticket));
                event(new TicketEscalated($ticket, 3, 'SLA deadline breached'));
            }
        }
    }
}
```

---

## 10. File Upload System

### 10.1 Supported File Types

| Type | Extensions | Max Size |
|------|-----------|----------|
| Images | jpg, jpeg, png, gif, webp | 5 MB |
| Documents | pdf, doc, docx, xls, xlsx, txt | 10 MB |
| Archives | zip, rar | 20 MB |

### 10.2 Upload Flow

```
1. Client uploads file → POST /api/v1/uploads/temp
2. Server validates file (type, size, virus scan optional)
3. Server stores in temporary storage (local disk or S3)
4. Server returns temporary file token
5. Client includes token in ticket creation/update request
6. On ticket creation, server moves files from temp to permanent storage
7. Files organized: /tickets/{ticket_id}/{filename}
```

### 10.3 Security Measures

- File type validation by MIME type AND extension
- File size limits enforced server-side
- Filename sanitization (remove special characters)
- Storage outside web root (not publicly accessible)
- Files served through authenticated API endpoint
- Optional: Virus scanning with ClamAV

---

## 11. Reporting & Analytics

### 11.1 Report Types

| Report | Metrics | Filters | Format |
|--------|---------|---------|--------|
| **Performance** | Avg resolution time, first response time, tickets per agent | Date range, department, agent | Table, Chart |
| **SLA Compliance** | SLA met %, breached tickets, breach reasons | Date range, department, priority | Table, Chart |
| **Department** | Tickets by dept, resolution rate, workload | Date range | Chart, Table |
| **Technician** | Assigned, resolved, avg time, satisfaction | Date range, technician | Table |
| **Ticket Volume** | Created, resolved, open trends over time | Date range, department | Line Chart |
| **Satisfaction** | Rating distribution, feedback analysis | Date range | Chart, Table |

### 11.2 Dashboard KPIs

```javascript
const dashboardMetrics = {
  summary: {
    totalTickets: 'COUNT(*)',
    openTickets: "COUNT(*) WHERE status = 'open'",
    inProgressTickets: "COUNT(*) WHERE status = 'in_progress'",
    resolvedToday: "COUNT(*) WHERE DATE(resolved_at) = CURDATE()",
    slaBreached: "COUNT(*) WHERE sla_breached = true AND status NOT IN ('resolved','closed')",
    avgResolutionTime: "AVG(TIMESTAMPDIFF(HOUR, created_at, resolved_at))",
    pendingAssignments: "COUNT(*) WHERE assignee_id IS NULL AND status = 'open'",
  },
  charts: {
    byStatus: "SELECT status, COUNT(*) GROUP BY status",
    byPriority: "SELECT priority, COUNT(*) GROUP BY priority",
    byDepartment: "SELECT d.name, COUNT(*) GROUP BY department_id JOIN departments d",
    trends: "SELECT DATE(created_at), COUNT(*) GROUP BY DATE(created_at) ORDER BY DATE DESC LIMIT 30",
  }
};
```

### 11.3 Export Formats

- **PDF:** Generated via Laravel PDF package (dompdf/browsershot)
- **Excel:** Generated via Laravel Excel (maatwebsite/excel)
- **CSV:** Raw data export

---

## 12. Real-Time Features

### 12.1 Polling Strategy (Phase 1)

Since WebSockets add complexity, use intelligent polling for real-time updates:

```javascript
// Notification polling
useQuery({
  queryKey: notificationKeys.unread,
  queryFn: fetchUnreadCount,
  refetchInterval: 30000, // 30 seconds
  refetchIntervalInBackground: true,
});

// Ticket list polling (when visible)
useQuery({
  queryKey: ticketKeys.lists(filters),
  queryFn: () => fetchTickets(filters),
  refetchInterval: 60000, // 60 seconds
  refetchOnWindowFocus: true,
});
```

### 12.2 WebSocket Upgrade (Phase 2 — Optional)

- Laravel Echo + Pusher/Soketi for real-time notifications
- Broadcast events: TicketUpdated, NewNotification
- Frontend listens on private channels: `user.{userId}`

---

## 13. Development Phases & Milestones

### Phase 1: Foundation (Week 1-2)
- [ ] Laravel 12 project setup with JWT auth
- [ ] Database migrations and seeders
- [ ] Authentication API (login, refresh, logout, profile)
- [ ] RBAC middleware and permission system
- [ ] React project setup with Tailwind, Redux, React Query
- [ ] Login page and auth flow
- [ ] Protected route structure

### Phase 2: Core Ticket Module (Week 3-4)
- [ ] Ticket CRUD API (create, read, update, soft delete)
- [ ] Ticket filtering, sorting, pagination
- [ ] File upload system (temp → permanent)
- [ ] Ticket table view (React)
- [ ] Ticket kanban view (React)
- [ ] Ticket detail page with comments
- [ ] Ticket creation modal/form
- [ ] Ticket assignment workflow
- [ ] Status workflow (open → in_progress → resolved → closed)

### Phase 3: Department & Category Management (Week 5)
- [ ] Department CRUD API
- [ ] Category CRUD API with SLA hours
- [ ] Department list page
- [ ] Category management within departments
- [ ] Dynamic department routing

### Phase 4: SLA & Escalation Engine (Week 6)
- [ ] SLA calculation service (business hours)
- [ ] Business hours and holidays management
- [ ] SLA breach detection job
- [ ] Escalation rules engine
- [ ] Escalation job and notifications
- [ ] SLA display in ticket UI (countdown timer)

### Phase 5: Notification System (Week 7)
- [ ] In-app notification API
- [ ] Notification bell component with dropdown
- [ ] Email notification templates and queue
- [ ] SMS notification service (Twilio integration)
- [ ] Push notification structure (for future mobile)
- [ ] Mark as read / read all functionality

### Phase 6: Dashboard & Analytics (Week 8)
- [ ] Dashboard summary API
- [ ] Chart data APIs (status, priority, department, trends)
- [ ] KPI cards component
- [ ] Chart components (recharts or chart.js)
- [ ] Team workload view
- [ ] Recent activity feed

### Phase 7: User Management & Settings (Week 9)
- [ ] User CRUD API with role assignment
- [ ] User list and detail pages
- [ ] Profile settings page
- [ ] System settings (business hours, holidays)
- [ ] Role and permission viewer

### Phase 8: Reporting & Export (Week 10)
- [ ] Report API endpoints
- [ ] Report filters and date ranges
- [ ] PDF export functionality
- [ ] Excel export functionality
- [ ] Report dashboard page

### Phase 9: Polish & Optimization (Week 11-12)
- [ ] Dark mode UI refinement (only dark mode, no light)
- [ ] Responsive design optimization
- [ ] Loading states and skeleton screens
- [ ] Error handling and toast notifications
- [ ] Form validation and error messages
- [ ] API rate limiting and security hardening
- [ ] Performance optimization (query caching, eager loading)
- [ ] Code documentation and cleanup

---

## 14. API Development Checklist

### 14.1 Authentication Module
- [ ] `POST /api/v1/auth/login` — Validate credentials, issue JWT pair
- [ ] `POST /api/v1/auth/refresh` — Validate refresh token, issue new access token
- [ ] `POST /api/v1/auth/logout` — Blacklist JWT in Redis
- [ ] `GET /api/v1/auth/me` — Return authenticated user with role and permissions
- [ ] `PUT /api/v1/auth/me` — Update name, phone, avatar
- [ ] `POST /api/v1/auth/change-password` — Validate old password, update new
- [ ] `POST /api/v1/auth/forgot-password` — Generate reset token, send email
- [ ] `POST /api/v1/auth/reset-password` — Validate token, update password

### 14.2 Ticket Module
- [ ] `GET /api/v1/tickets` — Paginated list with filters (status, priority, dept, date, search)
- [ ] `POST /api/v1/tickets` — Create with validation, generate number, calculate SLA
- [ ] `GET /api/v1/tickets/{id}` — Full detail with requester, assignee, dept, category, comments, attachments, history
- [ ] `PUT /api/v1/tickets/{id}` — Update title, description, category, priority
- [ ] `DELETE /api/v1/tickets/{id}` — Soft delete (set deleted_at)
- [ ] `POST /api/v1/tickets/{id}/assign` — Update assignee_id, change status to in_progress
- [ ] `POST /api/v1/tickets/{id}/status` — Validate status transition, update timestamps
- [ ] `POST /api/v1/tickets/{id}/priority` — Update priority, recalculate SLA if needed
- [ ] `POST /api/v1/tickets/{id}/escalate` — Create escalation record, notify managers
- [ ] `POST /api/v1/tickets/{id}/resolve` — Set status=resolved, resolved_at=now
- [ ] `POST /api/v1/tickets/{id}/close` — Set status=closed, closed_at=now
- [ ] `POST /api/v1/tickets/{id}/reopen` — Set status=open, clear resolved/closed timestamps
- [ ] `GET /api/v1/tickets/{id}/comments` — List comments with user info
- [ ] `POST /api/v1/tickets/{id}/comments` — Add comment, handle internal flag
- [ ] `GET /api/v1/tickets/{id}/history` — Audit trail with user info
- [ ] `POST /api/v1/tickets/{id}/rating` — Validate 1-5 rating, store feedback

### 14.3 Dashboard Module
- [ ] `GET /api/v1/dashboard/summary` — Aggregate counts for KPI cards
- [ ] `GET /api/v1/dashboard/tickets-by-status` — Group by status with counts
- [ ] `GET /api/v1/dashboard/tickets-by-priority` — Group by priority with counts
- [ ] `GET /api/v1/dashboard/tickets-by-department` — Group by department with counts
- [ ] `GET /api/v1/dashboard/sla-performance` — Met vs breached counts
- [ ] `GET /api/v1/dashboard/team-workload` — Open tickets per technician
- [ ] `GET /api/v1/dashboard/ticket-trends` — Daily counts for last 30 days
- [ ] `GET /api/v1/dashboard/recent-activity` — Last 20 history records
- [ ] `GET /api/v1/dashboard/my-tickets` — Current user's ticket summary

### 14.4 Notification Module
- [ ] `GET /api/v1/notifications` — Paginated list for user
- [ ] `GET /api/v1/notifications/unread-count` — Count of unread notifications
- [ ] `POST /api/v1/notifications/{id}/read` — Mark single as read
- [ ] `POST /api/v1/notifications/read-all` — Mark all as read for user
- [ ] `DELETE /api/v1/notifications/{id}` — Delete notification

### 14.5 Department & Category Module
- [ ] `GET /api/v1/departments` — List all active departments
- [ ] `POST /api/v1/departments` — Create department (admin only)
- [ ] `PUT /api/v1/departments/{id}` — Update department
- [ ] `DELETE /api/v1/departments/{id}` — Soft delete (check for existing tickets)
- [ ] `GET /api/v1/departments/{id}/categories` — List categories for department
- [ ] `GET /api/v1/categories` — List all categories with department info
- [ ] `POST /api/v1/categories` — Create category with SLA config
- [ ] `PUT /api/v1/categories/{id}` — Update category
- [ ] `DELETE /api/v1/categories/{id}` — Soft delete

### 14.6 User Module
- [ ] `GET /api/v1/users` — Paginated list with filters (role, dept, active)
- [ ] `POST /api/v1/users` — Create user with role and department
- [ ] `GET /api/v1/users/{id}` — User detail with role, department, ticket counts
- [ ] `PUT /api/v1/users/{id}` — Update user info, role, department
- [ ] `DELETE /api/v1/users/{id}` — Soft delete (deactivate)
- [ ] `POST /api/v1/users/{id}/activate` — Reactivate user
- [ ] `POST /api/v1/users/{id}/deactivate` — Deactivate user
- [ ] `GET /api/v1/users/{id}/tickets` — User's tickets (paginated)

### 14.7 Report Module
- [ ] `GET /api/v1/reports/performance` — Resolution metrics with filters
- [ ] `GET /api/v1/reports/sla` — SLA compliance data
- [ ] `GET /api/v1/reports/department` — Department analytics
- [ ] `GET /api/v1/reports/technician` — Technician performance metrics
- [ ] `GET /api/v1/reports/ticket-volume` — Volume trends data
- [ ] `GET /api/v1/reports/export?type=pdf&report=performance` — Export endpoint

### 14.8 Upload Module
- [ ] `POST /api/v1/uploads/temp` — Upload temporary file, return token
- [ ] `POST /api/v1/uploads/attach` — Attach temp file to ticket/comment
- [ ] `GET /api/v1/uploads/{path}` — Download file (authenticated)

---

## 15. Frontend Development Checklist

### 15.1 Layout & Navigation
- [ ] **Sidebar:** Collapsible, department icons, active state highlighting, dark theme
- [ ] **Header:** Logo, search bar, notification bell with badge, user avatar dropdown
- [ ] **Notification Bell:** Dropdown with unread list, mark as read, view all link, real-time count
- [ ] **Breadcrumb:** Dynamic based on current route
- [ ] **Layout:** Responsive grid, sidebar collapses on mobile to hamburger menu

### 15.2 Ticket List Page (`/tickets`)
- [ ] **View Toggle:** Table icon + Kanban icon buttons, active state highlight
- [ ] **Table View:** Sortable columns, row hover effects, status/priority colored badges, action dropdown
- [ ] **Kanban View:** Columns per status (Open, In Progress, On Hold, Resolved), drag cards, card shows ticket number, title, priority, assignee avatar, SLA timer
- [ ] **Filters:** Status multi-select, Priority multi-select, Department dropdown, Category dropdown, Date range picker, Search input, Assigned to me toggle
- [ ] **Pagination:** Page numbers, per-page selector (25/50/100)
- [ ] **Quick Actions:** Create ticket button, export button

### 15.3 Ticket Detail Page (`/tickets/:id`)
- [ ] **Header:** Ticket number, title, status badge, priority badge, action buttons (assign, resolve, close, escalate)
- [ ] **Info Panel:** Requester info, Department, Category, Created date, SLA deadline with countdown, Source
- [ ] **Description:** Formatted text with attachment thumbnails
- [ ] **Comments Thread:** Chronological list, internal notes styled differently, user avatars, timestamps, reply button
- [ ] **Add Comment:** Text area, internal note checkbox, attachment upload, submit button
- [ ] **History Tab:** Audit trail table (field, old value, new value, user, timestamp)
- [ ] **Attachments:** Grid of file cards with download links

### 15.4 Create Ticket Modal/Page
- [ ] **Form Fields:** Title (required), Description (rich text or textarea), Department (dropdown), Category (cascading dropdown), Priority (dropdown), Attachments (drag & drop)
- [ ] **Validation:** Real-time validation, error messages
- [ ] **Auto-routing:** Category selection auto-fills department
- [ ] **Submit:** Loading state, success redirect, error handling

### 15.5 Dashboard Page (`/`)
- [ ] **KPI Cards:** Total tickets, Open, In Progress, Resolved Today, SLA Breached, Avg Resolution Time, My Tickets, Unread Notifications — each with icon, trend indicator, click to filter
- [ ] **Status Chart:** Doughnut chart (Open, In Progress, On Hold, Resolved, Closed)
- [ ] **Priority Chart:** Bar chart (Critical, High, Medium, Low)
- [ ] **Department Chart:** Horizontal bar chart
- [ ] **Trend Chart:** Line chart (last 30 days)
- [ ] **Team Workload:** Table or bar chart of open tickets per technician
- [ ] **Recent Activity:** Feed of latest ticket updates

### 15.6 User Management Pages
- [ ] **User List:** Table with avatar, name, email, role, department, status, actions
- [ ] **User Detail:** Profile info, ticket history, activity log
- [ ] **Create/Edit User:** Form with validation, role selection, department assignment

### 15.7 Settings Pages
- [ ] **Profile:** Edit name, email, phone, avatar, change password
- [ ] **System Settings:** Business hours configuration, holiday management, SLA defaults (admin only)

### 15.8 Common Components
- [ ] **Button:** Primary, secondary, danger, ghost variants, loading state, icon support
- [ ] **Input:** Text, email, password, textarea, with label, error state, icon prefix
- [ ] **Select:** Single and multi-select, searchable, clearable
- [ ] **Modal:** Centered overlay, close button, backdrop click to close, size variants
- [ ] **Table:** Sortable headers, pagination, empty state, loading skeleton
- [ ] **Badge:** Status colors, priority colors, department colors, size variants
- [ ] **Avatar:** Image fallback to initials, size variants, online indicator
- [ ] **Toast:** Success, error, warning, info variants, auto-dismiss, position top-right
- [ ] **Skeleton:** Loading placeholders for cards, tables, charts
- [ ] **Empty State:** Icon, message, action button
- [ ] **Date Picker:** Range selection, single date, dark theme
- [ ] **File Upload:** Drag & drop zone, file list, progress, removal

---

## 16. Security Requirements

### 16.1 Authentication Security
- [ ] Passwords hashed with bcrypt (cost factor 12+)
- [ ] JWT tokens expire in 1 hour (access) / 7 days (refresh)
- [ ] Refresh tokens stored hashed in database
- [ ] Token blacklist in Redis for logout
- [ ] Rate limiting on login endpoint (10 attempts per IP per minute)
- [ ] Account lockout after 5 failed attempts (15 minutes)
- [ ] Password requirements: 8+ chars, uppercase, lowercase, number, symbol

### 16.2 API Security
- [ ] HTTPS only (TLS 1.2+)
- [ ] CORS configured for specific origins
- [ ] Rate limiting: 100 requests per minute per user
- [ ] Input validation on all endpoints (Form Requests)
- [ ] SQL injection prevention (Eloquent ORM, parameterized queries)
- [ ] XSS prevention (escape output, sanitize HTML in descriptions)
- [ ] CSRF protection not needed for stateless JWT API
- [ ] File upload validation (type, size, extension)
- [ ] Files stored outside web root, served via authenticated endpoint

### 16.3 Data Security
- [ ] Sensitive data encrypted at rest (passwords, tokens)
- [ ] Database credentials in environment variables
- [ ] JWT secret in environment variables
- [ ] Regular database backups
- [ ] Soft deletes for audit trail
- [ ] Activity logging for all ticket changes

---

## 17. Performance Requirements

### 17.1 API Performance
- [ ] Ticket list response: < 500ms for 25 records
- [ ] Ticket detail response: < 300ms
- [ ] Dashboard summary: < 300ms
- [ ] Database queries optimized with eager loading
- [ ] Database indexes on foreign keys, status, priority, created_at
- [ ] Query caching for reference data (departments, categories) — 5 minutes
- [ ] Pagination on all list endpoints (default 25, max 100)

### 17.2 Frontend Performance
- [ ] Initial bundle size: < 500KB gzipped
- [ ] Code splitting by route (lazy loading)
- [ ] Image optimization (WebP format, lazy loading)
- [ ] React Query caching (staleTime 5 minutes)
- [ ] Debounced search input (300ms)
- [ ] Virtual scrolling for large lists (if > 100 items)
- [ ] Skeleton screens for loading states

---

## 18. Error Handling

### 18.1 API Error Handling

```php
// Global exception handler
public function render($request, Throwable $exception)
{
    if ($request->expectsJson()) {
        if ($exception instanceof ValidationException) {
            return response()->json([
                'success' => false,
                'message' => 'Validation failed',
                'errors' => $exception->errors(),
                'code' => 422
            ], 422);
        }

        if ($exception instanceof AuthenticationException) {
            return response()->json([
                'success' => false,
                'message' => 'Unauthenticated',
                'code' => 401
            ], 401);
        }

        if ($exception instanceof AuthorizationException) {
            return response()->json([
                'success' => false,
                'message' => 'Forbidden',
                'code' => 403
            ], 403);
        }

        if ($exception instanceof ModelNotFoundException) {
            return response()->json([
                'success' => false,
                'message' => 'Resource not found',
                'code' => 404
            ], 404);
        }

        // Log unexpected errors
        Log::error($exception);

        return response()->json([
            'success' => false,
            'message' => 'Server error',
            'code' => 500
        ], 500);
    }

    return parent::render($request, $exception);
}
```

### 18.2 Frontend Error Handling

- [ ] Global error boundary for React components
- [ ] API error interception (401 → redirect to login, 403 → show forbidden message)
- [ ] Form validation errors displayed inline
- [ ] Network error detection and retry logic
- [ ] Toast notifications for all API actions (success/error)
- [ ] Loading states for all async operations

---

## 19. Testing Requirements

### 19.1 Backend Testing

```php
// Feature Tests
- Authentication flow (login, refresh, logout)
- Ticket CRUD operations
- Ticket status workflow transitions
- Permission-based access control
- SLA calculation accuracy
- File upload validation
- Notification dispatching
- Report generation

// Unit Tests
- SlaService::calculateDeadline()
- TicketService::generateTicketNumber()
- NotificationService::notifyTicketCreated()
- Permission helper functions
```

### 19.2 Frontend Testing

```javascript
// Component Tests (Vitest + React Testing Library)
- Login form validation and submission
- Ticket list filtering and sorting
- Kanban board drag interactions
- Notification bell dropdown
- Modal open/close behavior
- Permission-based rendering

// Integration Tests
- Full ticket creation flow
- Authentication flow
- Dashboard data loading
```

---

## 20. Deployment Requirements

### 20.1 Server Requirements
- PHP 8.3+
- MySQL 8.0+
- Redis 7.0+
- Node.js 20+ (for build)
- Nginx or Apache
- SSL Certificate

### 20.2 Environment Variables

```env
# Application
APP_NAME="Hospital Helpdesk"
APP_ENV=production
APP_KEY=base64:...
APP_DEBUG=false
APP_URL=https://helpdesk.hospital.com

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=hospital_helpdesk
DB_USERNAME=helpdesk_user
DB_PASSWORD=secure_password

# Redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# JWT
JWT_SECRET=...
JWT_TTL=60
JWT_REFRESH_TTL=10080

# Mail
MAIL_MAILER=smtp
MAIL_HOST=smtp.hospital.com
MAIL_PORT=587
MAIL_USERNAME=helpdesk@hospital.com
MAIL_PASSWORD=...
MAIL_ENCRYPTION=tls

# SMS (Twilio)
TWILIO_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_FROM_NUMBER=...

# File Storage
FILESYSTEM_DISK=local
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=...

# Frontend
VITE_API_BASE_URL=https://helpdesk.hospital.com/api/v1
```

### 20.3 Deployment Steps

```bash
# 1. Clone repository
git clone ...
cd hospital-helpdesk

# 2. Backend setup
cd backend
composer install --no-dev --optimize-autoloader
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
php artisan migrate --force
php artisan db:seed --force
php artisan optimize

# 3. Frontend build
cd ../frontend
npm ci
npm run build

# 4. Web server config
# Nginx: serve frontend build, proxy /api to Laravel
# Configure SSL, gzip, caching headers

# 5. Queue worker
php artisan queue:work --sleep=3 --tries=3 --max-time=3600

# 6. Scheduler
crontab -e
* * * * * cd /path && php artisan schedule:run >> /dev/null 2>&1
```

---

## 21. Appendix

### 21.1 Ticket Status Workflow

```
                    ┌─────────┐
                    │  OPEN   │◄────────────────────────┐
                    └────┬────┘                         │
                         │                            │
              ┌──────────┼──────────┐                 │
              ▼          ▼          ▼                 │
        ┌─────────┐ ┌─────────┐ ┌─────────┐         │
        │ASSIGNED │ │ ON HOLD │ │CANCELLED│         │
        │(In Prog)│ │         │ │         │         │
        └────┬────┘ └────┬────┘ └─────────┘         │
             │           │                            │
             ▼           ▼                            │
        ┌─────────┐ ┌─────────┐                     │
        │RESOLVED │ │  OPEN   │─────────────────────┘
        └────┬────┘ └─────────┘
             │
             ▼
        ┌─────────┐
        │  CLOSED │
        └────┬────┘
             │
             ▼
        ┌─────────┐
        │ REOPEN  │────────────────────────────────────► OPEN
        └─────────┘
```

### 21.2 Priority Color Codes

| Priority | Background | Text | Border |
|----------|-----------|------|--------|
| Critical | `#7F1D1D` | `#FCA5A5` | `#DC2626` |
| High | `#7C2D12` | `#FDBA74` | `#EA580C` |
| Medium | `#713F12` | `#FDE047` | `#CA8A04` |
| Low | `#064E3B` | `#6EE7B7` | `#059669` |

### 21.3 Status Color Codes

| Status | Background | Text | Border |
|--------|-----------|------|--------|
| Open | `#1E3A8A` | `#93C5FD` | `#3B82F6` |
| In Progress | `#365314` | `#A3E635` | `#65A30D` |
| On Hold | `#581C87` | `#D8B4FE` | `#A855F7` |
| Resolved | `#064E3B` | `#6EE7B7` | `#059669` |
| Closed | `#374151` | `#9CA3AF` | `#6B7280` |
| Cancelled | `#450A0A` | `#FCA5A5` | `#DC2626` |

### 21.4 Department Color Palette

| Department | Color |
|-----------|-------|
| IT | `#3B82F6` |
| Maintenance | `#F59E0B` |
| Housekeeping | `#10B981` |
| HR | `#8B5CF6` |
| Accounts | `#EC4899` |
| Nursing | `#EF4444` |
| Security | `#6366F1` |
| Pharmacy | `#14B8A6` |
| Laboratory | `#F97316` |
| Biomedical | `#06B6D4` |

### 21.5 Dark Theme Color Palette

```css
:root {
  /* Backgrounds */
  --bg-primary: #0F172A;      /* Main background */
  --bg-secondary: #1E293B;    /* Card/panel background */
  --bg-tertiary: #334155;     /* Elevated elements */
  --bg-hover: #27354F;        /* Hover state */
  --bg-active: #1E293B;       /* Active state */

  /* Text */
  --text-primary: #F1F5F9;    /* Headings, primary text */
  --text-secondary: #94A3B8;  /* Body text, descriptions */
  --text-muted: #64748B;      /* Placeholders, disabled */
  --text-inverse: #0F172A;    /* Text on colored backgrounds */

  /* Borders */
  --border-primary: #334155;  /* Card borders, dividers */
  --border-secondary: #475569; /* Input borders */
  --border-focus: #60A5FA;    /* Focused input border */

  /* Accents */
  --accent-primary: #3B82F6;  /* Primary buttons, links */
  --accent-primary-hover: #2563EB;
  --accent-secondary: #6366F1; /* Secondary actions */
  --accent-success: #10B981;
  --accent-warning: #F59E0B;
  --accent-danger: #EF4444;
  --accent-info: #06B6D4;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.5);

  /* Sidebar */
  --sidebar-bg: #0F172A;
  --sidebar-active: #1E293B;
  --sidebar-active-border: #3B82F6;

  /* Header */
  --header-bg: #1E293B;
  --header-border: #334155;
}
```

### 21.6 Font Stack

```css
/* Primary font for UI elements, headings, body text */
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;

/* Monospace for ticket numbers, timestamps, code */
--font-mono: 'Fira Code', 'Fira Mono', 'JetBrains Mono', monospace;

/* Numbers and data (tabular) */
--font-numbers: 'Inter', 'Roboto', sans-serif;

/* Global font settings */
font-family: var(--font-primary);
font-feature-settings: 'tnum' 1, 'liga' 1; /* Tabular numbers, ligatures */
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
```

**Google Fonts Import:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
```

---

## 22. AI Agent Implementation Notes

### 22.1 Development Order for AI Agent

1. **Start with Backend Foundation:**
   - Set up Laravel 12 project with JWT authentication
   - Create all database migrations
   - Implement seeders for roles, departments, categories, SLAs
   - Build authentication API endpoints
   - Implement middleware (JWT auth, permissions, rate limiting)

2. **Build Core Ticket API:**
   - Implement Ticket model with all relationships
   - Build TicketService with SLA calculation
   - Create all ticket endpoints (CRUD, assign, status, comments, history)
   - Implement file upload service
   - Add event listeners for notifications

3. **Build Dashboard & Analytics API:**
   - Implement aggregation queries
   - Create dashboard endpoints
   - Optimize with database indexes and caching

4. **Set Up Frontend React Project:**
   - Initialize with Vite, React 18, Tailwind CSS
   - Configure Redux Toolkit and React Query
   - Set up Axios with interceptors
   - Create route structure and protected routes

5. **Implement Authentication Flow:**
   - Login page with form validation
   - JWT token management in Redux
   - Auto-refresh token logic
   - Logout functionality

6. **Build Layout Components:**
   - Sidebar with department navigation
   - Header with notification bell
   - Responsive layout grid

7. **Implement Ticket List (Table + Kanban):**
   - Ticket table with sorting, filtering, pagination
   - Kanban board with status columns
   - View toggle (table icon / kanban icon)
   - Ticket cards with SLA timer

8. **Build Ticket Detail Page:**
   - Ticket info display
   - Comment thread with add comment
   - History/audit trail tab
   - Attachment display
   - Action buttons (assign, resolve, close, escalate)

9. **Implement Dashboard:**
   - KPI cards grid
   - Charts (status, priority, department, trends)
   - Recent activity feed

10. **Build Notification System:**
    - Notification bell component
    - Dropdown with unread list
    - Real-time polling
    - Mark as read functionality

11. **Add User Management:**
    - User list and detail pages
    - Create/edit user forms
    - Role and department assignment

12. **Implement Reports:**
    - Report dashboard with filters
    - Chart visualizations
    - Export functionality

13. **Final Polish:**
    - Dark theme refinement
    - Loading states and skeletons
    - Error handling and toasts
    - Form validation
    - Responsive design
    - Performance optimization

### 22.2 Critical Implementation Details

**Ticket Number Generation:**
- Must be atomic (use database transaction or unique constraint)
- Format: `TKT-{YYYY}-{SEQUENCE}` where SEQUENCE is 6-digit, zero-padded
- Reset sequence each year
- Use database lock or Laravel's `lockForUpdate()` to prevent duplicates

**SLA Calculation:**
- Must account for business hours only (if configured)
- Must skip holidays
- Must handle timezone correctly (store all times in UTC, display in local)
- Recalculate if priority or category changes

**Permission System:**
- Store permissions as JSON array in roles table
- Cache permissions in JWT payload to avoid database queries
- System admin role bypasses all checks
- Use Laravel Gates/Policies for resource-level authorization

**File Uploads:**
- Never trust client-side file type validation
- Validate by MIME type using `finfo_file()` or `mime_content_type()`
- Validate extension against whitelist
- Store files with hashed names (original name in database)
- Serve through authenticated controller, not direct URL

**Notification Performance:**
- Use database queue for email/SMS sending
- Batch notifications where possible
- Use Redis for unread count caching
- Implement notification deduplication (don't spam)

### 22.3 Common Pitfalls to Avoid

1. **N+1 Queries:** Always eager load relationships (`with('department', 'category', 'requester', 'assignee')`)
2. **Mass Assignment:** Use `$fillable` or `$guarded` on all models, validate in Form Requests
3. **Timezone Issues:** Store all timestamps in UTC, convert to user's timezone for display
4. **Race Conditions:** Use database transactions for ticket creation, assignment, status changes
5. **Memory Leaks:** Clear React Query cache on logout, unsubscribe from polling on unmount
6. **XSS:** Sanitize HTML in ticket descriptions (use DOMPurify), escape all output in React
7. **CSRF:** Not applicable for JWT API, but ensure cookies are `httpOnly` and `secure`
8. **File Path Traversal:** Sanitize file paths, never use user input directly in file operations

### 22.4 Testing Strategy for AI Agent

After each major module implementation:
1. Run Laravel migrations and seeders
2. Test API endpoints with Postman/Insomnia collection
3. Verify frontend components render correctly
4. Test user flows end-to-end (create ticket → assign → resolve → close)
5. Check responsive design on mobile viewport
6. Verify dark theme consistency across all pages
7. Test error states (network failure, validation errors, 403/404)

---

**End of Document**

*This PRD is intended for AI Agent implementation. All technical specifications, API contracts, database schemas, and component structures are provided for direct translation into code. The AI Agent should follow the development order in Section 22.1 and adhere to the critical implementation details in Section 22.2.*
