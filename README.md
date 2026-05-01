# EAGLE INTRANET

Secure full-stack intranet MVP for a US-based RCM medical billing company. The application covers the first operating slice of the employee lifecycle:

Authentication -> HRMS -> Attendance -> Leave -> Productivity -> Dashboards -> Reports

## Stack

- Frontend: React + TypeScript + Vite
- Backend: Node.js + Express + TypeScript
- Database: PostgreSQL with UUID primary keys
- File storage: S3-compatible private storage, with a local private fallback for development
- Authentication: JWT with bcrypt password hashing

## Modules

- Authentication and RBAC: login by email or employee ID, password reset token flow, roles, permissions, backend permission enforcement
- HRMS: employee CRUD, departments, designations, managers, DOJ, status, reporting hierarchy
- Attendance: daily register, shifts, status, regularization request and review
- Leave: leave types, balances, request workflow, approval workflow
- Productivity: RCM daily entries by client, process, work type, target, completed, errors, calculated productivity percent, review workflow
- Tasks: assignments, priorities, due dates, status tracking
- Dashboards: employee, manager, HR, and leadership data surfaces from the same secured summary endpoint
- Reports: filterable CSV and Excel exports
- Documents: private upload, metadata, role-aware listing, signed/private download
- Audit logs: user action tracking for sensitive workflows
- Payroll readiness: payroll periods, employee pay attributes, period calculations, export batches
- SSO readiness: OIDC/SAML provider configuration, user identity links, session records
- Biometric attendance: device registry, employee device profiles, punch import batches, attendance reconciliation
- Analytics: materialized views for productivity, errors, attendance, and client/process trends

## Database

The normalized schema lives in [001_initial_schema.sql](./backend/migrations/001_initial_schema.sql). It includes:

`users`, `roles`, `permissions`, `role_permissions`, `employees`, `departments`, `shifts`, `attendance`, `leave_types`, `leave_balances`, `leave_requests`, `clients`, `processes`, `productivity_entries`, `tasks`, `documents`, and `audit_logs`.

Future integration tables and reporting views live in [002_future_integrations.sql](./backend/migrations/002_future_integrations.sql). It adds payroll periods/export batches, SSO providers/session tables, biometric import/reconciliation tables, and analytics materialized views.

## Local Setup

1. Copy environment variables:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Start Postgres and optional MinIO:

   ```powershell
   docker compose up -d
   ```

3. Install dependencies:

   ```powershell
   npm install
   ```

4. Create schema and seed demo data:

   ```powershell
   npm run migrate
   npm run seed
   ```

5. Start the app:

   ```powershell
   npm run dev
   ```

Frontend: http://localhost:5173  
Backend: http://localhost:4000/health

Demo users all use `Eagle@12345` after seeding:

- `admin@eagle.local` - Super Admin
- `hr@eagle.local` - HR Admin
- `ops.manager@eagle.local` - Operations Manager
- `team.lead@eagle.local` - Team Lead
- `employee@eagle.local` - Employee
- `leadership@eagle.local` - Leadership

## Security Notes

- Passwords are hashed with bcrypt.
- JWT access is verified on every protected API route.
- RBAC is enforced in the backend; the frontend only hides unavailable navigation.
- Production must run behind HTTPS.
- Document files are never served as public static files. Use S3-compatible private buckets in production.
- Do not store PHI unless the deployment, policies, audit controls, BAA coverage, retention, encryption, and access workflows are HIPAA compliant.
- Rotate `JWT_SECRET` and all storage/database credentials before production use.

## Future Integration Points

- Payroll: use the Payroll screen to create periods, calculate period employees from attendance and leave data, and generate CSV export batches.
- SSO: use the SSO screen to configure OIDC/SAML providers and keep mapped users on the same `roles` and `permissions` model. Real assertion/callback handling can be layered onto the provider tables.
- Biometric attendance: register devices, map employee biometric codes, import punch JSON, and reconcile matched punches into `attendance`.
- Analytics: refresh and read materialized views from the Analytics screen for productivity, errors, attendance, and client/process trends.
