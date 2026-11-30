# 🎓 CareerBridge — Student & Admin Opportunity Portal

**CareerBridge** is a full-stack web portal designed to connect students with internships and full-time job opportunities while giving administrators and recruiters a streamlined workspace to publish roles and manage applicants[cite: 1, 2, 3, 5].

---



## ✨ Features

### 👨‍🎓 Student Portal
* **Unified Authentication:** Role-based registration and login with inline validation alerts[cite: 1].
* **Personalized Dashboard:** Displays academic profile summary (`Course`, `Graduation Year`, `Resume` status), real-time application counters, and recommended openings[cite: 2].
* **Smart Search & Filtering:** Browse active internships and full-time jobs filtered by keyword, role type, and location (`Remote` or city-based)[cite: 3].
* **One-Click Apply:** Submit applications instantly using saved student profile data and resume links, backed by automatic duplicate-submission prevention[cite: 4].
* **Private Application Tracker:** Real-time visibility into personal application statuses with color-coded hiring stage badges[cite: 5].

### 🛠️ Admin / Recruiter Portal
* **Opportunity Management:** Search, filter (`Active`, `Draft`, `Closed`), edit, and delete posted listings[cite: 5, 6].
* **Role Publishing:** Structured two-column form to define job descriptions, eligibility criteria, deadlines, and visibility states[cite: 6, 7].
* **Applicant Review:** Inspect applicant rosters per listing and update candidate statuses across the recruitment pipeline[cite: 6, 11].

---

## 🖥️ Application Walkthrough (7-Screen Flow)

| Screen | Route | Role | Purpose |
| :--- | :--- | :--- | :--- |
| **1. Authentication** | `/auth` | Public | Login / Register toggle with Student & Admin role selection[cite: 1]. |
| **2. Student Dashboard** | `/student/dashboard` | Student | Academic summary, status counters (`Applied`, `Under Review`, `Selected`), and recommended roles[cite: 2]. |
| **3. Opportunity Listing** | `/opportunities` | Student | Multi-criteria search & filter bar with color-coded `Internship` and `Full-Time` badges[cite: 3]. |
| **4. Opportunity Details** | `/opportunities/:id` | Student | Full role specification, eligibility rules, employer info, and One-Click Apply[cite: 4]. |
| **5. My Applications** | `/student/applications` | Student | Private log of submitted applications with color-coded status badges[cite: 5]. |
| **6. Admin Management** | `/admin/opportunities` | Admin | Control panel to manage listings (`Edit`, `Delete`, `Apps`) and filter by status[cite: 5, 6]. |
| **7. Create / Edit Role** | `/admin/opportunities/new` | Admin | Form for role metadata, eligibility criteria, deadline, and visibility (`Active`/`Draft`/`Closed`)[cite: 6, 7]. |

---

## 🗄️ Database Schema & ER Design

The MVP relational schema consists of four core entities[cite: 8, 9, 12]:

* **`Users`:** Stores shared authentication credentials (`user_id`, `name`, `email`, `password_hash`, `role` [`STUDENT` | `ADMIN`], `created_at`)[cite: 8, 12].
* **`StudentProfiles`:** Linked `1:0..1` to `Users` via `user_id`; stores `course`, `graduation_year`, and `resume_link`[cite: 8, 12].
* **`Opportunities`:** Created by Admins (`created_by` FK); stores `title`, `organization`, `description`, `type`, `location`, `eligibility`, `deadline`, and `status`[cite: 9, 12].
* **`Applications`:** Junction table linking `student_id` and `opportunity_id` with `applied_at`, `status`, and `resume_link`[cite: 9, 12]. Enforces `UNIQUE(student_id, opportunity_id)` to prevent duplicate applications[cite: 11, 12].

---

## 🔌 REST API Reference

### Authentication
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user (`name`, `email`, `password`, `course`, `graduation_year`)[cite: 10]. |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and return auth token + user role[cite: 10]. |

### Opportunities
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/opportunities` | Public / User | List & filter active opportunities (`?search=&type=&location=`)[cite: 10]. |
| `GET` | `/api/opportunities/:id` | Public / User | Fetch full details for a specific opportunity[cite: 10]. |
| `POST` | `/api/opportunities` | Admin | Publish a new internship or job opportunity[cite: 10]. |
| `PATCH` | `/api/opportunities/:id` | Admin | Update an existing opportunity's details or status[cite: 10]. |
| `DELETE` | `/api/opportunities/:id` | Admin | Delete or deactivate an opportunity[cite: 10]. |

### Applications
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/applications` | Student | Submit an application (`opportunity_id`, optional `resume_link`)[cite: 10]. |
| `GET` | `/api/applications/my` | Student | Retrieve the logged-in student's application history[cite: 10]. |
| `PATCH` | `/api/applications/:id/status` | Admin | Advance or update an applicant's hiring stage[cite: 10]. |

---

## ⚙️ Application Lifecycle & Business Rules

### 5-Stage Hiring Pipeline
1. **`Submitted`** *(Gray)* — Recorded automatically upon student submission[cite: 5, 11].
2. **`Under Review`** *(Amber)* — Recruiter/Admin is screening the student's profile and resume[cite: 5, 11].
3. **`Shortlisted`** *(Blue)* — Candidate meets eligibility criteria and advances to the next stage[cite: 5, 11].
4. **`Selected`** *(Green)* — Official offer extended to the candidate[cite: 5, 11].
5. **`Rejected`** *(Red)* — Application did not move forward[cite: 5, 11].

### Core Constraints
* **Active Window Enforcement:** Students can only apply when an opportunity's status is `Active` and the current timestamp is on or before the `deadline`[cite: 11].
* **Duplicate Prevention:** Blocked at both the API validation layer and via a composite database constraint `UNIQUE (student_id, opportunity_id)`[cite: 11].
* **Strict Data Privacy:** Students can only query and view records matching their authenticated `student_id`[cite: 11].
* **Immutable Submissions:** Once submitted, application records cannot be edited by students to preserve audit integrity[cite: 11].

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone [https://github.com/your-username/careerbridge.git](https://github.com/your-username/careerbridge.git)
cd careerbridge

# 2. Install dependencies
npm install

# 3. Configure environment variables (.env)
# DATABASE_URL=your_database_connection_string
# JWT_SECRET=your_secret_key

# 4. Run database migrations & start the development server
npm run dev
