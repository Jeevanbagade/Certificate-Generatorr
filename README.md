# Certificate, Enrolment & User Verification Management System

A full-stack production-ready system for managing student certificates, enrolments, and public verification.

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    nginx (port 80/443)                   │
│            Reverse proxy + static file serving           │
└──────────┬───────────────────────────┬──────────────────┘
           │                           │
    ┌──────▼──────┐             ┌──────▼──────┐
    │  Next.js 14 │             │  Rust/Axum  │
    │  Frontend   │────API─────▶│   Backend   │
    │  (port 3000)│             │  (port 8080)│
    └─────────────┘             └──────┬──────┘
                                       │
                                ┌──────▼──────┐
                                │ PostgreSQL   │
                                │  Database   │
                                └─────────────┘
```

## ⚡ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Rust, Axum 0.7, SQLx 0.8 |
| Database | PostgreSQL 16 |
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Auth | JWT (jsonwebtoken), Argon2id passwords |
| PDF | printpdf |
| Email | lettre (SMTP) |
| Proxy | nginx |
| Container | Docker, docker-compose |

## 🚀 Quick Start (Docker — Recommended)

```bash
# 1. Clone and enter the project
git clone <your-repo> cert-system && cd cert-system

# 2. Copy environment file and configure
cp .env.example .env
# Edit .env — at minimum set JWT_SECRET and POSTGRES_PASSWORD

# 3. Start all services
docker-compose up -d

# 4. Access the system
open http://localhost          # Admin dashboard (via nginx)
open http://localhost/verify   # Public verification portal
```

### Default Login
| Field | Value |
|---|---|
| Email | `admin@company.com` |
| Password | `Admin@123456` |

> ⚠️ **Change the default password immediately after first login!**

---

## 💻 Local Development (Without Docker)

### Prerequisites
- **Rust** 1.80+ — [Install](https://rustup.rs)
- **Node.js** 20+ — [Install](https://nodejs.org)
- **PostgreSQL** 16+ running locally

### 1. Database Setup
```bash
# Create database and user
psql -U postgres -c "CREATE USER certuser WITH PASSWORD 'certpass';"
psql -U postgres -c "CREATE DATABASE certdb OWNER certuser;"
```

### 2. Backend
```bash
cd backend

# Copy and configure .env
cp .env.example .env
# Edit DATABASE_URL, JWT_SECRET, etc.

# Install sqlx-cli (first time only)
cargo install sqlx-cli --no-default-features --features rustls,postgres

# Run migrations (or let the app auto-migrate on startup)
sqlx migrate run

# Start the server
cargo run
# Server starts at http://localhost:8080
```

### 3. Frontend
```bash
cd frontend

# Install dependencies
npm install

# Copy and configure environment
cp .env.local.example .env.local

# Start development server
npm run dev
# Dashboard at http://localhost:3000
```

---

## 🔑 Default Login Credentials

```
Email:    admin@company.com
Password: Admin@123456
```

> **The application auto-generates a proper Argon2id hash on first boot.**  
> Change this password immediately in production via Settings → Change Password.

---

## 🆔 Unique Identifier System

Every record has a human-readable, tamper-evident code:

| Code Type | Format | Example |
|---|---|---|
| User/Student | `USR-{8 chars}` | `USR-AB3X7K2M` |
| Enrolment | `ENR-{YYYY}-{6 chars}` | `ENR-2026-XK7P3Q` |
| Certificate Number | `CERT-{YYYY}-{6 digits}` | `CERT-2026-000125` |
| Certificate Verification | `CVC-{YYYY}-{8 chars}` | `CVC-2026-MX3K7P2A` |

Characters used: `ABCDEFGHJKMNPQRSTUVWXYZ23456789` (no ambiguous chars like 0/O/I/L)

---

## 🔍 Public Verification

Anyone can verify a certificate, enrolment, or user at the public portal:

```
http://yourdomain.com/verify
```

Or directly via URL:
- `https://yourdomain.com/verify/certificate/CVC-2026-ABCD1234`
- `https://yourdomain.com/verify/user/USR-AB3K7X2M`
- `https://yourdomain.com/verify/enrolment/ENR-2026-XK7P3Q`

**API endpoints (no auth required):**
```
GET /api/verify?code=<any-code>          # auto-detect type
GET /api/verify/certificate/<code>
GET /api/verify/user/<code>
GET /api/verify/enrolment/<code>
```

---

## 📜 Certificate Generation Workflow

1. **Create User** — Add student with details; system assigns unique `USR-` code
2. **Create Enrolment** — Link user to a program; system assigns unique `ENR-` code
3. **Upload Template** — Upload a background image (PNG/JPG); configure field positions
4. **Generate Certificate** — Select user → enrolment → template → issue
   - System generates unique `CERT-` number and `CVC-` verification code
   - PDF is auto-generated with template overlay
5. **Share/Email** — Email PDF to student or share verification link

---

## 📥 Bulk Import

Upload a CSV to create multiple certificates at once.

**CSV format** (`sample-data/sample_bulk_import.csv`):
```csv
name,email,student_id,department,course,institution,program_name,activity_type,start_date,end_date,duration,performance
Rahul Kumar,rahul@example.com,STU-001,Computer Science,B.Tech CSE,University,Ethical Hacking Internship,Internship,2026-01-01,2026-03-31,3 Months,Excellent
```

**API:** `POST /api/certificates/bulk` with `{ "records": [...] }`

---

## 🌐 API Reference

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Login → returns JWT |
| GET | `/api/auth/me` | Current user info |
| POST | `/api/auth/change-password` | Change password |

### Users
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | List (paginated, searchable) |
| POST | `/api/users` | Create user |
| GET | `/api/users/:id` | Get user |
| PUT | `/api/users/:id` | Update user |
| DELETE | `/api/users/:id` | Soft-delete user |
| GET | `/api/users/:id/history` | Full enrolment + cert history |
| GET | `/api/users/:id/certificates` | All certificates |

### Enrolments
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/enrolments` | List enrolments |
| POST | `/api/enrolments` | Create enrolment |
| GET/PUT/DELETE | `/api/enrolments/:id` | CRUD |

### Certificates
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/certificates` | List certificates |
| POST | `/api/certificates` | Create & generate PDF |
| GET/PUT | `/api/certificates/:id` | CRUD |
| POST | `/api/certificates/:id/revoke` | Revoke certificate |
| POST | `/api/certificates/:id/reissue` | Reissue certificate |
| GET | `/api/certificates/:id/pdf` | Download PDF |
| POST | `/api/certificates/:id/email` | Email certificate |
| POST | `/api/certificates/bulk` | Bulk create |

### Programs / Templates / Signatures / Stamps
All follow standard CRUD: `GET /api/{resource}`, `POST /api/{resource}`, `GET/PUT/DELETE /api/{resource}/:id`

### Dashboard & Reports
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard/stats` | All dashboard statistics |
| GET | `/api/reports/certificates` | Certificate report |
| GET | `/api/reports/enrolments` | Enrolment report |
| GET | `/api/reports/verification-activity` | Verification counts |

### Verification (Public, No Auth)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/verify?code=X` | Auto-detect and verify |
| GET | `/api/verify/certificate/:code` | Verify certificate |
| GET | `/api/verify/user/:code` | Verify user |
| GET | `/api/verify/enrolment/:code` | Verify enrolment |

---

## ⚙️ Environment Variables

### Backend (`.env`)
| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | ✅ | — | PostgreSQL connection string |
| `JWT_SECRET` | ✅ | — | Min 32 chars, random string |
| `JWT_EXPIRES_IN_HOURS` | | `24` | Token lifetime in hours |
| `UPLOAD_DIR` | | `./uploads` | File upload directory |
| `SERVER_HOST` | | `0.0.0.0` | Bind address |
| `SERVER_PORT` | | `8080` | Bind port |
| `CORS_ORIGINS` | | `http://localhost:3000` | Comma-separated allowed origins |
| `MAX_UPLOAD_SIZE_MB` | | `10` | Max upload file size |
| `SMTP_HOST` | | — | SMTP server hostname |
| `SMTP_PORT` | | `587` | SMTP port |
| `SMTP_USERNAME` | | — | SMTP auth username |
| `SMTP_PASSWORD` | | — | SMTP auth password |
| `SMTP_FROM_EMAIL` | | — | From email address |
| `SMTP_FROM_NAME` | | — | From display name |
| `RUST_LOG` | | `info` | Log level |

### Frontend (`.env.local`)
| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend URL (e.g., `http://localhost:8080`) |
| `NEXT_PUBLIC_VERIFY_DOMAIN` | Public URL for verification links |

---

## 🗄️ Database Migrations

Migrations run **automatically on startup**. They live in `backend/migrations/`.

To run manually:
```bash
cd backend
sqlx migrate run
```

To revert:
```bash
sqlx migrate revert
```

---

## 📁 File Uploads

Files are stored under `UPLOAD_DIR` (default: `./uploads`):

| Subdirectory | Contents |
|---|---|
| `uploads/templates/` | Certificate template background images |
| `uploads/signatures/` | Authorized person signature images |
| `uploads/stamps/` | Company seal/stamp images |
| `uploads/photos/` | Student profile photos |
| `uploads/pdfs/` | Generated certificate PDFs |

Accessible via `GET /uploads/<subdir>/<filename>`.

---

## 🔐 Roles & Permissions

| Role | Capabilities |
|---|---|
| `ADMIN` | Full access — all CRUD, settings, audit logs |
| `CERTIFICATE_MANAGER` | Manage users, enrolments, certificates (no settings/audit) |
| `VIEWER` | Read-only access |

---

## 🛡 Security Notes (Production Checklist)

- [ ] Change default admin password immediately
- [ ] Set a strong, random `JWT_SECRET` (64+ chars)
- [ ] Set `POSTGRES_PASSWORD` to a strong password
- [ ] Configure `CORS_ORIGINS` to your actual domain only
- [ ] Enable HTTPS in nginx (`docker/nginx.conf` has SSL template)
- [ ] Set `RUST_LOG=warn` in production
- [ ] Mount `backend_uploads` volume on persistent storage
- [ ] Set up regular PostgreSQL backups
- [ ] Consider running behind Cloudflare or similar WAF

---

## 🐳 Docker Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all
docker-compose down

# Rebuild after code changes
docker-compose up -d --build

# Database shell
docker-compose exec postgres psql -U certuser -d certdb

# Or use the Makefile shortcuts
make up
make logs
make db-shell
make down
```

---

## 🔧 Troubleshooting

**Backend won't start:**
- Check `DATABASE_URL` is reachable
- Ensure PostgreSQL is running
- Check `RUST_LOG=debug` for details

**Login fails with "Invalid credentials":**
- Wait for startup log: `✅ Admin password initialized`
- First boot sets the admin password — wait ~5 seconds
- Default: `admin@company.com` / `Admin@123456`

**PDF not generated:**
- Check template is uploaded and assigned to certificate
- Ensure `uploads/pdfs/` directory exists and is writable
- Check backend logs for printpdf errors

**Frontend can't reach backend:**
- Check `NEXT_PUBLIC_API_URL` in `.env.local`
- Ensure CORS_ORIGINS includes your frontend URL

**Emails not sending:**
- Verify SMTP credentials
- Gmail: use an App Password (not your account password)
- Check port 587 is not blocked by firewall

---

## 📝 License

MIT License — see [LICENSE](LICENSE) for details.
