# Zuna — Human Resource Management System

**Zuna** is a full-stack, multi-tenant Enterprise Human Resource Management System (HRMS) designed to streamline workforce operations—combining biometric face-verified attendance, geofencing, global and local payroll processing, task compliance tracking, leave management, and real-time team communication in one unified platform.

---

## Key Features

### Attendance & Workforce Monitoring
- **Biometric Face Verification & Liveness Detection:** Dedicated Python FastAPI microservice (`face_service`) powered by DeepFace and OpenCV for face enrollment, template management, and anti-spoofing liveness checks.
- **Geofenced Check-In / Check-Out:** Interactive map-based geofence validation using Leaflet and Geoman, with multi-session attendance support and automated monitoring.
- **Regularization & SLA Tracking:** Automated overdue reporting thresholds, break management, and attendance regularization workflows.

### Payroll & Financial Compliance
- **Local & Global Payroll Engines:** Multi-currency support (`currencyEngine`), automated tax calculation (`taxCalculationEngine`), and payroll auditing (`payrollAuditService`).
- **WPS Export:** Built-in Wage Protection System (WPS) export support alongside PDF/Excel reporting (`jspdf`, `xlsx`).

### Tasks, Projects & Leave Management
- **Task Compliance & Hourly Reporting:** Real-time compliance supervision, project assignment, and hourly progress reporting.
- **Leave & Asset Management:** End-to-end leave requests, approval workflows, and company asset tracking.

### Security, Multi-Tenancy & Real-Time Collaboration
- **Multi-Tenant Workspaces & RBAC:** Company-scoped workspaces with granular role-based access control (`roles`, `companies`, `envSettings`).
- **Authentication & MFA:** JWT session validation, device detection, rate limiting, and email OTP multi-factor authentication via Nodemailer / Resend.
- **Audit Logging & Security Detection:** Comprehensive audit trails for sensitive HR and payroll actions.
- **Real-Time Chat & Notifications:** Live messaging and alerts powered by Socket.IO.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS v4, React Router, Framer Motion, Recharts, Leaflet, Lucide Icons |
| **Backend** | Node.js, Express, PostgreSQL (`pg`), Socket.IO, JWT, bcryptjs, Nodemailer, Resend |
| **Biometric Service** | Python, FastAPI, Uvicorn, DeepFace, OpenCV, NumPy, Pydantic |
| **Deployment** | Railway (`railway.json`, `nixpacks.toml`, `Procfile`), Vercel (`vercel.json`) |

---

## Repository Structure

```text
.
├── api/                 # Serverless API entry point (Vercel)
├── client/              # React + Vite frontend application
├── server/              # Node.js + Express REST & Socket.IO backend
│   ├── scripts/         # Database setup, migrations, and verification scripts
│   └── src/
│       ├── config/      # Database & app configuration
│       ├── controllers/ # Route handlers for all HRMS modules
│       ├── database/    # SQL migrations
│       ├── middlewares/ # Auth, rate limiting, session & audit middleware
│       ├── routes/      # Modular Express API routes
│       ├── services/    # Payroll, tax, compliance, face & notification services
│       ├── tests/       # Automated test suites (node --test)
│       └── utils/       # Financial math, geofence & transaction helpers
├── face_service/        # Python FastAPI microservice for face verification
├── package.json         # Root monorepo scripts & npm workspaces
├── railway.json         # Railway deployment configuration
└── vercel.json          # Vercel deployment configuration
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended) & **npm**
- **PostgreSQL** database
- **Python 3.10+** (for `face_service`)

### 1. Install Dependencies
```bash
npm run install:all
```

To set up the Python face verification service:
```bash
cd face_service
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Copy the example environment files and fill in your credentials:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

- **`server/.env`**: Configure `PORT`, `DATABASE_URL`, `JWT_SECRET`, `SMTP_*` (Nodemailer), and `RESEND_API_KEY` (MFA OTP).
- **`client/.env`**: Configure `VITE_API_URL` and `VITE_SOCKET_URL`.

### 3. Run Locally
Start the full development environment (client, server, and face service):
```bash
npm run dev:full
```

Or run services individually:
```bash
npm run dev:server   # Backend API & Socket.IO server
npm run dev:client   # Vite React frontend
```

---

## Running Tests

The backend includes automated test suites using Node's built-in test runner:

```bash
npm run test:verification
npm run test:findings
npm run test:face-startup
npm run test:mfa
```

---

## Documentation

Full system documentation is included in [`HRMS_COMPLETE_DOCUMENTATION.pdf`](./HRMS_COMPLETE_DOCUMENTATION.pdf).

---

## License

ISC
