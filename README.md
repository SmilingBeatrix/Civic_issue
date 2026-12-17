# 🏙️ CivicIssue — Report Local Problems. Build Better Cities.

> **A full-stack MERN civic issue reporting and resolution platform.**  
> Citizens, Field Workers, Department Officers, and Admins — all connected through one real-time, role-based platform backed by MongoDB.

[![Live Demo](https://img.shields.io/badge/🚀_LIVE_DEMO-CIVIC--ISSUE--E82D.ONRENDER.COM-4c1?style=for-the-badge)](https://civic-issue-e82d.onrender.com/)
[![GitHub](https://img.shields.io/badge/GITHUB-SMILINGBEATRIX%2FCIVIC--ISSUE-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SmilingBeatrix/civic-issue)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)
# 🏙️ CivicIssue — Report Local Problems. Build Better Cities.

A full-stack web platform connecting citizens, field workers, department officers, and municipal admins to report, track, and resolve civic issues in real time.

> *"Every report, status update, image upload, and resolution is persisted in the database—no mock data, no fake state."*

---

## 🎯 About the Project

**CivicIssue** replaces slow, paper-based municipal grievance systems with a transparent, role-aware web application. Citizens can report local issues (potholes, garbage overflow, broken streetlights, water leaks, etc.) with photos and location details, while authorities manage assignments, track SLAs, and resolve complaints through a unified dashboard.

This project demonstrates:
- Role-Based Access Control (RBAC) across distinct user roles with protected routes.
- End-to-end issue lifecycle tracking: *Submitted → Acknowledged → Assigned → In Progress → Resolved*.
- Media upload support for evidence photos (before & after resolution).
- Real-time notifications and status updates across dashboards.
- Analytics and reporting for resolution times, hotspots, and department performance.

---

## 🚀 Live Demo

| Resource | Link |
| :--- | :--- |
| **Frontend + Backend** | [https://civic-issue-e82d.onrender.com/](https://civic-issue-e82d.onrender.com/) |
| **Repository** | `https://github.com/<your-username>/<your-repo-name>` |

### Demo Credentials *(Update with your seeded accounts)*

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@civicissue.com` | `Admin@123` |
| **Department Officer** | `officer@civicissue.com` | `Officer@123` |
| **Field Worker / Staff** | `staff@civicissue.com` | `Staff@123` |
| **Citizen** | `citizen@civicissue.com` | `Citizen@123` |

> **Note:** The Render free tier sleeps after inactivity. The first request may take 30–50 seconds to cold-start.

---

## ✨ Core Features

### 👥 For Citizens
- **Issue Reporting** — Submit civic complaints with title, category, description, priority, location/address, and photo evidence.
- **Live Status Tracking** — Follow each report through every stage with a complete resolution timeline.
- **Interactive Issue Feed** — Browse, search, and filter reported issues in the area by category or status.
- **Upvoting & Community Support** — Upvote existing issues to highlight urgent community problems and avoid duplicates.
- **Feedback & Rating** — Rate resolution quality once an issue is marked *Resolved*.
- **Personal Dashboard** — View submitted reports, notifications, and resolution history.

### 🛠️ For Field Workers / Staff
- **Assigned Tasks View** — See all assigned issues sorted by priority and deadline.
- **Status Updates** — Mark issues as *In Progress* or *Resolved* with field notes.
- **Resolution Proof** — Upload "after" photos to verify completed work.
- **Location Navigation** — Access issue location details for faster on-site response.

### 🏢 For Department Officers
- **Department Queue** — View and triage incoming reports filtered by department (Roads, Sanitation, Water, Electricity, etc.).
- **Task Assignment** — Assign issues to available field workers and set priority levels.
- **Duplicate & Spam Management** — Merge or reject invalid/duplicate submissions with a reason.
- **Announcements** — Broadcast public updates or maintenance notices to affected residents.

### 🛡️ For Admin
- **City-Wide Analytics** — Track total reports, resolution rates, average turnaround time, and category/ward hotspots.
- **User & Role Management** — Approve, suspend, or manage citizen, officer, and staff accounts.
- **Category & Department Control** — Add, edit, or configure issue categories and SLA timelines.
- **Audit Logs** — Maintain a history of sensitive actions, assignments, and status changes.

---

## 🔄 Issue Resolution Workflow

| Stage | Description | Responsible Role |
| :--- | :--- | :--- |
| **1. Submitted** | Citizen logs an issue with details, location, and optional photo | Citizen |
| **2. Reviewed** | Officer verifies the report, sets priority, and checks for duplicates | Department Officer |
| **3. Assigned** | Task is dispatched to the relevant department or field worker | Department Officer |
| **4. In Progress** | On-site work is underway; updates are posted to the timeline | Field Worker / Staff |
| **5. Resolved** | Work is completed with optional proof photo; citizen is notified | Field Worker / Officer |
| **6. Closed / Rated** | Citizen confirms resolution and submits feedback | Citizen |

---

## 🛠️ Tech Stack

*(Adjust to match your exact repository)*

### Backend
- Node.js & Express.js
- MongoDB & Mongoose (or PostgreSQL / SQL database)
- JWT Authentication (with secure cookies / role middleware)
- Multer & Cloudinary (for image uploads)
- Security & Validation (CORS, Helmet, rate limiting, Zod/Joi)

### Frontend
- React.js + Vite (or HTML/CSS/JS)
- State Management (Redux Toolkit / Context API)
- React Router with protected role guards
- Charts / Analytics (Recharts / Chart.js)
- Icons (Lucide React / Font Awesome)
- Toast Notifications (Sonner / React Hot Toast)

### DevOps
- **Hosting:** Render (Web Service)
- **Database:** MongoDB Atlas
- **Version Control:** GitHub

---

## 🏗️ System Architecture

```text
┌─────────────────────┐       HTTP / REST API       ┌─────────────────────┐
│   React Frontend    │ ◄─────────────────────────► │   Express Backend   │
│  (Citizen / Staff   │                             │  (Auth, RBAC, CRUD, │
│   / Admin Portals)  │                             │   File Uploads)     │
└─────────────────────┘                             └──────────┬──────────┘
                                                               │
                                       ┌───────────────────────┴───────────────────────┐
                                       ▼                                               ▼
                             ┌──────────────────┐                            ┌──────────────────┐
                             │  MongoDB Atlas   │                            │    Cloudinary    │
                             │ (Issues, Users,  │                            │ (Issue & Proof   │
                             │  Logs, Comments) │                            │     Images)      │
                             └──────────────────┘                            └──────────────────┘
