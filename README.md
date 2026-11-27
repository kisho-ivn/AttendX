# AttendX – Smart Student Attendance & Project Management System

**One Platform. Every Student. Every Project.**

AttendX is a web-based Student Attendance and Project Management System designed to simplify academic administration, track student attendance, and manage group-based academic projects.

The platform combines dynamic QR code-based attendance, student group management, project abstract submission, task assignment, and project progress tracking in one centralized system.

---

## 🚀 Key Features

### 1. Authentication & User Management
- Secure user registration and login.
- JWT-based authentication.
- Role-Based Access Control (RBAC).
- Separate dashboards for Admin, Group Leaders, and Students.
- Secure password hashing.

### 2. Student & Group Management
- Register and manage student accounts.
- Create and manage project groups.
- Add or remove students from groups.
- Assign group leaders.
- View group members and group details.

### 3. QR Code-Based Attendance
- Generate dynamic QR codes for attendance sessions.
- Configure QR code expiry time.
- Students mark their own attendance by scanning QR codes.
- Validate authenticated students and group eligibility.
- Prevent duplicate attendance.
- Automatically reject expired QR codes.
- Monitor attendance in real time.
- Generate daily and monthly attendance reports.
- Export attendance reports as CSV/PDF.

### 4. Project Management
- Create and manage student projects.
- Add project descriptions, objectives, and technologies.
- Assign project supervisors.
- Set project deadlines.
- Monitor project status.

### 5. Abstract Submission
- Submit project abstracts in PDF format.
- Admin review and approval system.
- Approve, reject, or request modifications.
- Track abstract submission status.

### 6. Task & Progress Tracking
- Create and assign project tasks.
- Assign tasks to individual group members.
- Set task deadlines.
- Track Pending, In Progress, and Completed tasks.
- Submit daily or weekly progress updates.
- Upload project-related documents and screenshots.
- Monitor overall project progress.

### 7. Notifications
- Abstract approval and rejection notifications.
- Task assignment notifications.
- Upcoming deadline reminders.
- Project feedback notifications.

---

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| Admin | Manage students, groups, attendance sessions, projects, and abstract reviews |
| Group Leader | Manage group projects, submit abstracts, assign tasks, and monitor progress |
| Student | Scan QR codes, view attendance, access project details, and update assigned tasks |

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Styling | Tailwind CSS |
| Backend | Node.js |
| API Framework | Express.js |
| Database | PostgreSQL |
| Authentication | JWT |
| QR Generation | qrcode |
| QR Scanning | html5-qrcode |
| Real-time Updates | Socket.IO |
| File Storage | Supabase Storage / Cloudinary |
| Charts | Recharts |
| Version Control | Git & GitHub |

---

## 🏗️ System Architecture

```text
              AttendX
                 |
       +---------+---------+
       |                   |
    Frontend             Backend
    Next.js              Express.js
       |                   |
       |          +--------+--------+
       |          |        |        |
       |       Auth     Attendance Projects
       |          |        |        |
       +----------+--------+--------+
                          |
                      PostgreSQL
                          |
                  File Storage Service
```

---

## 📂 Project Structure

```text
attendx/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── lib/
│   └── public/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   │
│   └── server.js
│
├── database/
│   ├── migrations/
│   └── schema.sql
│
├── docs/
│
├── .gitignore
└── README.md
```

---

## 🗄️ Main Database Tables

| Table | Purpose |
|---|---|
| users | Authentication and user roles |
| students | Student information |
| groups | Student group details |
| group_members | Group membership |
| attendance_sessions | Attendance session and QR details |
| attendance | Student attendance records |
| projects | Project information |
| abstracts | Abstract submissions and reviews |
| project_updates | Project progress updates |
| tasks | Project task assignments |
| notifications | User notifications |
| audit_logs | Important administrative activity history |

---

## ⚙️ Installation & Setup

### Prerequisites

Install the following before starting:

- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/attendx.git
cd attendx
```

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env.local` file:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=5000
DATABASE_URL=postgresql://username:password@localhost:5432/attendx
JWT_SECRET=your_secure_secret
CLIENT_URL=http://localhost:3000
```

Start the backend:

```bash
npm run dev
```

### 4. Database Setup

Create a PostgreSQL database named:

```sql
CREATE DATABASE attendx;
```

Run the database migrations or execute the schema file after it has been prepared.

---

## 🌿 Git Branching Strategy

The project follows a feature-based Git workflow.

| Branch | Purpose |
|---|---|
| main | Stable production version |
| development | Integration branch |
| feature/auth-group-management | Authentication and group management |
| feature/qr-attendance | QR attendance module |
| feature/project-management | Project management module |

### Development Workflow

1. Pull the latest changes from `development`.
2. Create your assigned feature branch.
3. Implement your assigned tasks.
4. Commit your changes.
5. Push your feature branch.
6. Create a Pull Request into `development`.
7. Review and test before merging.

Example:

```bash
git checkout development
git pull origin development

git checkout -b feature/auth-group-management

git add .
git commit -m "feat: implement authentication module"

git push -u origin feature/auth-group-management
```

---

## 👨‍💻 Development Team

AttendX is developed collaboratively by three developers.

| Developer | Assigned Module |
|---|---|
| Developer 01 | Authentication & Student Group Management |
| Developer 02 | QR Code Attendance Management |
| Developer 03 | Project Management & Progress Tracking |

Each developer is responsible for implementing, testing, and documenting their assigned module.

---

## 🔐 Security Considerations

- Secure password hashing.
- JWT-based authentication.
- Role-based authorization.
- Backend QR token validation.
- QR code expiry validation.
- Duplicate attendance prevention.
- File upload validation.
- Protected API endpoints.
- Administrative audit logs.

---

## 🎯 Project Objectives

- Reduce manual attendance management.
- Improve attendance accuracy.
- Simplify student group administration.
- Centralize academic project management.
- Improve collaboration among group members.
- Monitor individual task contributions.
- Provide better visibility into project progress.

---

## 📌 Project Status

**Development in Progress**

New features and improvements will be added throughout the development process.

---

## 📄 License

This project is developed for educational and academic purposes.
