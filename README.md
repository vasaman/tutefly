# IGNOU Final Year Project Synopsis: Tutefy – Tute Efficiently

**Product Name:** Tutefy – Tute Efficiently  
**Subtitle:** Online Coaching Center & Interactive Learning Management System (LMS)  
**Tagline:** *Featuring Structured Course Workspaces & Community-Driven Learning Requests*

| Particulars | Details |
| :--- | :--- |
| **Institution** | Indira Gandhi National Open University (IGNOU) — SOCIS |
| **Student Name** | [Your Full Name] |
| **Enrollment Number** | [Your Enrollment Number] |
| **Programme / Course Code** | [e.g., BCA (BCSP-064) / MCA (MCSP-232)] |
| **Regional / Study Centre** | [Your Regional & Study Centre Code] |
| **Project Guide Name & Designation** | [Guide's Name, Designation] |
| **Submission Date** | 31st December 2026 |

---

## 1. Introduction & Background

The rapid adoption of digital education has transformed how coaching institutes deliver academic content, conduct live classes, and track student progress. However, many small-to-medium coaching centers still rely on fragmented tools—such as messaging apps for announcements, video-conferencing links for live sessions, and static PDFs for study material—making it difficult for students to track their learning journey or request targeted academic support.

**Tutefy – Tute Efficiently** is a centralized web-based Online Coaching Center & Interactive Learning Management System (LMS) designed to bring course discovery, structured module-based learning, live classes, assessments, payments, and student-faculty collaboration under a single roof. A standout feature of Tutefy is the community-driven **Learning Requests** module inside each Course Workspace, allowing students to request specific video lectures, live sessions, study materials, practice quizzes, or assignment discussions, upvote peer requests, and track fulfillment status transparently.

---

## 2. Problem Statement

Existing manual or disconnected online coaching workflows suffer from several limitations:
- **Fragmented Learning Experience:** Students switch between multiple platforms to access recorded videos, live classes, assignments, quizzes, and announcements.
- **Lack of Structured Progress Tracking:** No unified dashboard or per-course workspace to track module completion, pending tasks, and overall progress.
- **Unorganized Student Doubt & Content Requests:** Requests for extra lectures, revision sessions, or study material get lost in chat threads with no voting mechanism to prioritize high-demand topics.
- **Manual Administrative Overhead:** Enrollment verification, receipt generation, refund tracking, and certificate issuance require manual intervention.

---

## 3. Project Objectives

- **Centralized Student Portal:** Provide an intuitive dashboard displaying upcoming live classes, pending assignments/quizzes, announcements, events, and overall learning progress.
- **Structured Course Catalog & Enrollment:** Enable students to browse, search, filter by category, read reviews/ratings, wishlist courses, and enroll with automated receipts.
- **Dedicated Course Workspace:** Organize every enrolled course into a self-contained workspace with a Course Home, hierarchical Learning Path (Modules → Chapters → Final Assessment), Live Classes, Discussion Forum, Feedback, and Certificate generation.
- **Community-Driven Learning Requests:** Allow students to submit, upvote, and track requests for video lectures, live sessions, study materials, practice quizzes, and assignment discussions.
- **Role-Based Instructor & Admin Controls:** Equip instructors to manage content and fulfill learning requests, and administrators to oversee users, courses, payments, refunds, events, gallery, and support tickets.

---

## 4. System Scope & Complete Module Hierarchy

Tutefy operates across three role-based portals: **Student**, **Instructor (Faculty)**, and **Administrator**.

### 4.1 Student Portal Hierarchy

```mermaid
flowchart TD
    S([Tutefy Student Portal]) --> D[Dashboard]
    S --> P[My Profile]
    S --> CC[Course Catalog]
    S --> MC[My Courses]
    S --> PAY[Payments]
    S --> INFO[Events / Gallery / Notifications / Help & Support]

    D --> D1["Welcome, Continue Learning, Recently Accessed Course"]
    D --> D2["Upcoming Live Classes, Pending Assignments & Quizzes"]
    D --> D3["Notifications, Announcements, Latest Events, Overall Progress"]

    P --> P1["View/Edit Profile, Change Password, Picture, Account Settings"]

    CC --> CC1["Browse, Search, Categories, Wishlist"]
    CC --> CC2["Course Details, Reviews & Ratings, Enroll Now"]

    PAY --> PAY1["Purchase History, Receipts, Refund Requests"]

    MC --> CW[["Course Workspace (Per Enrolled Course)"]]
    style CW fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

### 4.2 Course Workspace & Learning Requests Breakdown

```mermaid
flowchart TD
    CW([Course Workspace]) --> CH[Course Home]
    CW --> LP[Learning Path]
    CW --> LC[Live Classes]
    CW --> DF[Discussion Forum]
    CW --> LR[Learning Requests]
    CW --> CF[Course Feedback]
    CW --> CERT[Certificate]

    CH --> CH1["Overview, Instructor Details, Learning Objectives, Progress Tracker, Announcements"]

    LP --> M1["Module 1 (Chapters 1..N)"]
    LP --> M2["Module 2 (Chapters 1..N)"]
    LP --> FA["Final Assessment"]

    LR --> LR1["Create Request: Video Lecture, Live Session, Study Material, Practice Quiz, Assignment Discussion"]
    LR --> LR2["Community: Vote on Requests"]
    LR --> LR3["Tracking: My Requests, Request Status, Completed Requests"]
```

### 4.3 Instructor / Faculty Module

| Module | Responsibilities |
| :--- | :--- |
| **Course Content Management** | Create/edit Modules, Chapters, video lectures, study materials, and Final Assessments |
| **Live Class Management** | Schedule live classes, share meeting links, mark attendance, and upload recordings |
| **Learning Requests Queue** | View student requests sorted by vote count, update status (Pending / In Progress / Completed), and link fulfilled content |
| **Evaluation & Forum** | Review submitted assignments/quizzes, moderate Discussion Forum, and post course Announcements |

### 4.4 Administrator Module

| Module | Responsibilities |
| :--- | :--- |
| **User & Role Management** | Manage Student and Instructor accounts, permissions, and account status |
| **Course & Category Control** | Approve/publish courses, manage Categories, Reviews, and featured listings |
| **Payments & Refunds** | Track transactions, generate Receipts, and review/process Refund Requests |
| **Platform Content & Support** | Manage global Events, Gallery, Announcements, Notifications, and Help & Support tickets |

---

## 5. System Design, Data Flow & Database Schema

### 5.1 Context-Level (0-Level DFD)

```mermaid
flowchart LR
    ST[Student] -->|Browse, Enroll, Payment, Learning Requests & Votes| SYS((Tutefy LMS))
    SYS -->|Course Workspace, Live Classes, Receipts, Certificates| ST

    IN[Instructor] -->|Upload Modules, Schedule Live Classes, Fulfill Requests| SYS
    SYS -->|Student Enrollments, Vote-Sorted Request Queue| IN

    AD[Administrator] -->|Manage Users, Courses, Refunds, Events, Support| SYS
    SYS -->|Analytics, Transaction Reports, Support Tickets| AD
```

### 5.2 1-Level Data Flow Diagram (DFD)

```mermaid
flowchart TD
    ST[Student] --> P1(1.0 Auth & Profile)
    ST --> P2(2.0 Course Catalog & Enrollment)
    P2 --> P3(3.0 Payments & Receipts)
    P3 --> DB1[(users & payments)]
    P2 --> P4(4.0 Course Workspace & Learning Path)
    P4 --> DB2[(courses, modules & enrollments)]
    ST --> P5(5.0 Learning Requests & Voting)
    P5 --> DB3[(learning_requests & votes)]
    IN[Instructor] --> P4
    IN --> P5
    AD[Administrator] --> P6(6.0 Events, Gallery & Support)
    P6 --> DB4[(notifications & support_tickets)]
```

### 5.3 Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o{ ENROLLMENTS : enrolls
    USERS ||--o{ PAYMENTS : makes
    USERS ||--o{ LEARNING_REQUESTS : submits
    USERS ||--o{ REQUEST_VOTES : casts
    USERS ||--o{ SUPPORT_TICKETS : raises
    COURSES ||--o{ ENROLLMENTS : has
    COURSES ||--o{ MODULES : contains
    COURSES ||--o{ LIVE_CLASSES : schedules
    COURSES ||--o{ LEARNING_REQUESTS : receives
    MODULES ||--o{ CHAPTERS : includes
    LEARNING_REQUESTS ||--o{ REQUEST_VOTES : gathers

    USERS {
        int user_id PK
        string name
        string email
        string password_hash
        string role
    }
    COURSES {
        int course_id PK
        string title
        string category
        int instructor_id FK
        float price
        float rating_avg
        string status
    }
    ENROLLMENTS {
        int enrollment_id PK
        int student_id FK
        int course_id FK
        float progress_pct
        string certificate_url
    }
    MODULES {
        int module_id PK
        int course_id FK
        string title
        int order_no
    }
    CHAPTERS {
        int chapter_id PK
        int module_id FK
        string content_type
        string resource_url
    }
    LIVE_CLASSES {
        int class_id PK
        int course_id FK
        string title
        datetime scheduled_at
        string meeting_link
    }
    LEARNING_REQUESTS {
        int request_id PK
        int course_id FK
        int student_id FK
        string request_type
        string title
        int votes_count
        string status
    }
    REQUEST_VOTES {
        int vote_id PK
        int request_id FK
        int student_id FK
    }
    PAYMENTS {
        int payment_id PK
        int student_id FK
        int course_id FK
        float amount
        string status
        string receipt_no
    }
    SUPPORT_TICKETS {
        int ticket_id PK
        int user_id FK
        string subject
        string status
    }
```

---

## 6. Development Methodology & Project Schedule

**Tutefy – Tute Efficiently** follows an Iterative Agile-SDLC approach divided into six clear phases:

| Phase | Target Timeline | Key Deliverables |
| :--- | :--- | :--- |
| **Phase 1: Requirements & Synopsis** | December 2026 | Finalize hierarchy, DFD, ER schema, and submit synopsis (by 31 Dec 2026) |
| **Phase 2: UI/UX & Database Design** | January 2027 | Wireframes for Student/Instructor/Admin portals and database setup |
| **Phase 3: Core Backend & Auth** | February 2027 | User authentication, role management, Course Catalog, and Payments |
| **Phase 4: Course Workspace & Requests** | March 2027 | Learning Path, Live Classes, Forum, Learning Requests + Voting, Certificates |
| **Phase 5: Testing & Bug Fixing** | April 2027 | Unit testing, integration testing, responsiveness, and security checks |
| **Phase 6: Documentation & Submission** | May 2027 | Final IGNOU project report, user manual, and viva preparation |

---

## 7. Hardware & Software Requirements

| Category | Specification |
| :--- | :--- |
| **Frontend Technology** | React.js / Next.js (or HTML5, CSS3, JavaScript, Tailwind CSS) |
| **Backend Technology** | Node.js with Express.js (or Python Django / PHP Laravel) |
| **Database** | PostgreSQL / MySQL or MongoDB |
| **Authentication & Media** | JWT Authentication, cloud storage for videos/materials, email notifications |
| **Version Control & Tools** | Git, GitHub, VS Code, Postman, Mermaid.js / Draw.io |
| **Client Hardware** | Modern PC/Laptop/Smartphone with 4 GB+ RAM and stable internet |
| **Server Hardware (Min)** | 2 vCPU, 4 GB RAM, 40 GB SSD cloud instance |

---

## 8. Future Scope

- **AI-Assisted Study Recommendations:** Suggest next chapters or practice quizzes based on student quiz performance.
- **Mobile Application:** Native Android/iOS apps with push notifications for live classes and request status updates.
- **Integrated Payment Gateway:** Full production integration with UPI/Card gateways (e.g., Razorpay/Stripe) for instant enrollment.
- **Gamification:** Badges, streaks, and course leaderboards to boost student engagement.

---

## 9. References

- IGNOU School of Computer and Information Sciences (SOCIS) Project Guidelines.
- Pressman, R. S., & Maxim, B. R. — *Software Engineering: A Practitioner's Approach*.
- Silberschatz, A., Korth, H. F., & Sudarshan, S. — *Database System Concepts*.
- Official documentation for React, Node.js, PostgreSQL/MySQL, and Mermaid.js / Draw.io.
