# Hospital Management System — Complete Project Documentation

## 1. Project Overview

**Hospital Management System** is a comprehensive, role-based hospital management system built with Next.js 16, TypeScript, and Ant Design. It provides a frontend-only demonstration of hospital workflow management with role-based access control for administrators, doctors, and auxiliary nurses.

### What problem does it solve?
Hospitals need systems to:
- Manage patient records and assignments
- Schedule appointments and track doctor availability
- Handle triage (nurse assessment of patient complaints)
- Maintain electronic medical records (EMR)
- Provide role-based access to sensitive medical data

This system demonstrates all of these features using mock data — no backend required — making it perfect for demonstrations and prototyping.

---

## 2. Live Deployment

**URL:** https://hospital-system-management-nhk9wb47r.vercel.app

---

## 3. Login Credentials

### Administrator
| Field | Value |
|-------|-------|
| Email | admin@lagosmedical.com |
| Password | admin123 |
| Department | Administration |
| Access | Full system access |

### Doctors
| Username | Password | Name | Department |
|----------|----------|------|------------|
| adeleke | adeleke123 | Dr. Ngozi Adeleke | Cardiology |
| okoro | okoro123 | Dr. Emeka Okoro | General Medicine |
| bakare | bakare123 | Dr. Tunde Bakare | Orthopedics |
| yusuf | yusuf123 | Dr. Aisha Yusuf | Pediatrics |
| nwosu | nwosu123 | Dr. Chinedu Nwosu | Neurology |

### Auxiliary Nurses
| Username | Password | Name | Department |
|----------|----------|------|------------|
| nurse_amaka | nurse123 | Amaka Okafor | General Triage |
| nurse_grace | nurse123 | Grace Adebayo | General Triage |
| nurse_chinedu | nurse123 | Chinedu Eze | General Triage |
| nurse_funmilayo | nurse123 | Funmilayo Adewale | General Triage |
| nurse_kelechi | nurse123 | Kelechi Nnamdi | General Triage |

---

## 4. Key Pages

### Main Pages
- **Root (`/`)** — Redirects to login or dashboard
- **Login (`/login`)** — Sign in page with all user accounts
- **Dashboard** — Main dashboard (personalized per role after login)
- **Profile (`/profile`)** — User profile page
- **Settings (`/settings`)** — User settings page

### Modules (All Accessible After Login)
- `/patients` — Patient management
- `/clinical` — Clinical services
- `/laboratory` — Laboratory services
- `/radiology` — Radiology and imaging
- `/pharmacy` — Pharmacy management
- `/inventory` — Inventory and stock
- `/billing` — Billing and invoices
- `/staff` — Staff management
- `/reports` — Reports and analytics
- `/emergency` — Emergency services
- `/triage` — Triage center
- `/admin` — Administration
- And 200+ more pages

---

## 5. Features

| Feature | Description |
|---------|-------------|
| Role-Based Access Control (RBAC) | Administrator, Doctors, Auxiliary Nurses |
| Frontend-Only Authentication | No backend required for demonstration |
| Department-Based Data Segregation | Each doctor sees only their assigned patients |
| Auxiliary Nurse Triage System | Nurses receive complaints and assign patients |
| Doctor Availability Scheduling | Track availability by day and time slots |
| Real-time Notifications | Doctors receive appointment alerts |
| Department Color Coding | Visual distinction per department |
| Comprehensive Patient Management | 12 patients with realistic medical data |
| EMR System | Electronic Medical Records with 9 records |
| Multi-Department Support | Cardiology, General Medicine, Orthopedics, Pediatrics, Neurology |

---

## 6. Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 16.1.6 (App Router) |
| Language | TypeScript 5.0 |
| UI Library | Ant Design 6.2.2 |
| Styling | Tailwind CSS 4.0 |
| State Management | React Context API |
| Icons | Ant Design Icons |
| Data | Mock data (localStorage) |

---

## 7. Role-Based Features

### Administrator
- Full patient list (all 12 patients)
- User management (all user accounts)
- Clinical modules (all clinical features)
- Reports (generate and view all reports)
- Admin panel (system configuration)

### Doctor
- Only assigned patients (data privacy by design)
- Own appointments
- Notifications (new appointment alerts)
- Department stats
- Create EMR records

### Auxiliary Nurse
- Triage center (main interface)
- Patient list (all patients for selection)
- Quick actions
- Create triage assessments

---

## 8. Triage Workflow

1. Select patient from dropdown
2. Enter chief complaint
3. System auto-detects department
4. Assess severity (Routine/Urgent/Critical)
5. Choose appointment date
6. View available doctors
7. Select doctor and time
8. Submit — doctor receives notification

---

## 9. Doctor Availability Example

| Doctor | Department | Working Days | Slots/Day |
|--------|------------|--------------|-----------|
| Dr. Ngozi Adeleke | Cardiology | Mon, Wed, Fri | 6 |
| Dr. Emeka Okoro | General Medicine | Mon, Tue, Thu, Fri | 8 |
| Dr. Aisha Yusuf | Pediatrics | Mon-Fri | 8 |

---

## 10. Department Color Coding

| Department | Primary Color | Gradient |
|------------|--------------|----------|
| Cardiology | Red | #EF4444 → #DC2626 |
| General Medicine | Blue | #3B82F6 → #2563EB |
| Orthopedics | Orange | #F59E0B → #D97706 |
| Pediatrics | Purple | #A855F7 → #9333EA |
| Neurology | Green | #10B981 → #059669 |
| Administration | Indigo | #6366F1 → #4F46E5 |
| Auxiliary Nurse | Pink | #EC4899 → #DB2777 |

---

## 11. Data Summary

| Entity | Count |
|--------|-------|
| Administrator | 1 |
| Doctors | 5 (one per department) |
| Auxiliary Nurses | 5 |
| **Total Users** | **11** |
| Patients | 12 |
| EMR Records | 9 |
| Departments | 6 |

---

## 12. Patient-Doctor Assignments

| Patient | Doctor | Department |
|---------|--------|------------|
| Chukwuemeka Okonkwo | Dr. Ngozi Adeleke | Cardiology |
| Adanna Okafor | Dr. Emeka Okoro | General Medicine |
| Olufemi Adebayo | Dr. Ngozi Adeleke | Cardiology |
| Chioma Eze | Dr. Chinedu Nwosu | Neurology |
| Ibrahim Musah | Dr. Emeka Okoro | General Medicine |
| Bimpe Alake | Dr. Aisha Yusuf | Pediatrics |
| Tobi Okafor | Dr. Aisha Yusuf | Pediatrics |
| Chisom Eze | Dr. Aisha Yusuf | Pediatrics |
| Obiora Nwosu | Dr. Aisha Yusuf | Pediatrics |
| Amina Okonkwo | Dr. Aisha Yusuf | Pediatrics |
| Emeka Adebayo | Dr. Aisha Yusuf | Pediatrics |
| Zainab Musah | Dr. Aisha Yusuf | Pediatrics |

---

## 13. Getting Started

### Prerequisites
- Node.js 18+
- npm, yarn, pnpm, or bun

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/IbnAbubakri/Hospital-System-Management.git
cd Hospital-System-Management

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open http://localhost:3000
```

### Available Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

### Environment Variables
No environment variables required — this is a frontend-only demo using mock data.

---

## 14. Project Structure

```
hospital-frontend/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx
│   ├── (dashboard)/
│   │   └── page.tsx
│   ├── patients/
│   ├── clinical/
│   ├── triage/
│   ├── layout.tsx
│   └── ...
├── components/
│   ├── layout/
│   ├── shared/
│   └── ...
├── lib/
│   ├── contexts/AuthContext.tsx
│   ├── departmentColors.ts
│   ├── patientAssignments.ts
│   ├── emrAssignments.ts
│   ├── dataFilters.ts
│   └── mockData.ts
├── PRD.md              # Product Requirements Document
├── business.md         # Business documentation
├── custom-server.js    # Custom server configuration
├── netlify.toml        # Netlify deployment config
└── package.json
```

---

## 15. Data Storage

Currently, all data is stored in the browser's localStorage:
- Data persists across sessions
- Data is specific to your browser
- Clearing browser data will reset the system

---

## 16. Troubleshooting

| Problem | Solution |
|---------|----------|
| Cannot see all patients | Doctors only see assigned patients (by design for privacy) |
| Cannot create EMR | Only Doctors and Administrators can create EMRs |
| Triage appointment didn't create | Check all fields, doctor availability, and time slot |
| No notifications | Only Doctors receive notifications |

---

## 17. Future Enhancements

- Real backend API integration
- Real-time WebSocket notifications
- SMS/email notifications for appointments
- Advanced reporting and analytics
- Multi-facility support

---

## 18. License

This project is for demonstration purposes.

---

## 19. Contact

**Abubakri Faaruq Adebowale**  
GitHub: [@IbnAbubakri](https://github.com/IbnAbubakri)  
Email: faruqsuzay@gmail.com
