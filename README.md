# WorkVault

<h1 align="center">WorkVault</h1>

<h3 align="center">Your Career. Your Work. Your Complete Professional History.</h3>

<p align="center">
  A centralized platform to manage your professional journey, companies, employment history, projects, daily work, achievements, and career growth.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Project Status" />
  <img src="https://img.shields.io/badge/Frontend-Next.js-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/Language-TypeScript-blue?style=for-the-badge&logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql" alt="PostgreSQL" />
</p>

<p align="center">
  <strong>One Professional Journey. Every Company. Every Project. Every Achievement.</strong>
</p>

---

## Table of Contents

- [About WorkVault](#-about-workvault)
- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Core Features](#-core-features)
- [Application Modules](#-application-modules)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Database Design](#-database-design)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [Security](#-security)
- [Development Roadmap](#-development-roadmap)
- [Testing Strategy](#-testing-strategy)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)
- [Project Vision](#-project-vision)

---

## 📌 About WorkVault

**WorkVault** is a personal professional work-history management platform designed to help individuals maintain a complete and organized record of their careers.

Most professionals work with different companies, contribute to multiple projects, learn new technologies, complete tasks, and achieve important milestones throughout their careers.

However, this information is often scattered across documents, spreadsheets, emails, notes, and different platforms.

WorkVault aims to bring all this information together in one centralized application.

It allows users to maintain a detailed, company-wise and employment-period-wise record of their professional journey.

Whether you are working at your first company, switching organizations, working on multiple projects, or returning to a previous employer, WorkVault is designed to preserve your complete professional history.

### Our Philosophy

> Your professional history belongs to you, not to your current employer.

---

## 🎯 The Problem

Professionals often face difficulties maintaining their work history.

- Important project details get forgotten over time.
- Daily activities are not documented consistently.
- Technical contributions become difficult to remember.
- Previous company experiences become scattered.
- Achievements are difficult to collect when updating a resume.
- Technologies used in previous projects are forgotten.
- Employment history is maintained across multiple documents.
- Switching companies creates disconnected professional records.

WorkVault is being designed to solve these problems through structured career documentation.

---

## 💡 Our Solution

WorkVault provides a centralized system to organize professional information.

The application follows a simple organizational hierarchy:

```text
WorkVault
   │
   ├── Companies
   │     │
   │     ├── Employment Periods
   │     │      │
   │     │      ├── Projects
   │     │      │      ├── Project Details
   │     │      │      ├── Technologies
   │     │      │      └── Responsibilities
   │     │      │
   │     │      ├── Work Journal
   │     │      ├── Tasks
   │     │      ├── Achievements
   │     │      └── Learning Records
   │     │
   │     └── Historical Employment Records
   │
   ├── Career Timeline
   ├── Skills & Technologies
   ├── Certifications
   └── Reports & Exports
```

### Important Design Principle

Changing companies must never mean losing previous professional records.

For example:

```text
Company A
   └── Employment Period 1
          ├── Projects
          ├── Tasks
          └── Work History

Company B
   └── Employment Period 1
          ├── Projects
          ├── Tasks
          └── Work History

Company A
   └── Employment Period 2
          ├── New Projects
          ├── New Tasks
          └── New Work History
```

If a user leaves a company and joins it again later, the application will create a new employment period rather than overwrite the previous one.

---

## ✨ Core Features

| Feature | Description |
|---|---|
| Dashboard | Overview of career statistics and recent activities. |
| Company Management | Maintain records of all previous and current companies. |
| Employment History | Track job roles, joining dates, leaving dates, and employment periods. |
| Project Management | Organize projects under the relevant company and employment period. |
| Work Journal | Maintain daily records of professional activities. |
| Task Management | Track tasks, priorities, deadlines, and completion status. |
| Technology Tracking | Maintain technologies, frameworks, languages, and tools. |
| Achievements | Record accomplishments and important milestones. |
| Learning Management | Track courses, certifications, and learning activities. |
| Career Timeline | View professional experience chronologically. |
| Reports | Generate structured career and project reports. |
| Data Export | Export selected professional information. |
| Document Management | Maintain relevant professional documents and attachments. |

*These are planned application capabilities. Features will be marked complete as they are implemented.*

---

## 🧩 Application Modules

### 1. Dashboard

A centralized overview of the user's professional journey.

Planned information:

- Total companies worked with.
- Total employment periods.
- Total projects.
- Total recorded work activities.
- Completed and pending tasks.
- Technologies used.
- Recent achievements.
- Career timeline summary.

### 2. Company Management

Maintain complete information about organizations.

Planned fields:

- Company name.
- Company logo.
- Industry.
- Website.
- Location.
- Company description.
- Employment relationship.

### 3. Employment History

Maintain each employment period separately.

Planned information:

- Company.
- Job title.
- Employment type.
- Department.
- Joining date.
- Leaving date.
- Current employment status.
- Responsibilities.
- Notes.

### 4. Project Management

Maintain professional project information.

Planned information:

- Project name.
- Associated company.
- Employment period.
- Project description.
- Start and end dates.
- Project status.
- Role and responsibilities.
- Technologies used.
- Important contributions.
- Related documents.

### 5. Work Journal

Record daily professional activities.

Planned information:

- Activity date.
- Associated company.
- Employment period.
- Related project.
- Work description.
- Time spent, where applicable.
- Technologies used.
- Work category.
- Notes and attachments.

### 6. Task Management

Organize work activities and responsibilities.

Planned capabilities:

- Create and update tasks.
- Assign priorities.
- Set due dates.
- Track task status.
- Associate tasks with projects.
- Record completion details.

### 7. Technologies & Skills

Maintain a centralized technology library.

Examples:

- JavaScript
- TypeScript
- React
- Next.js
- Node.js
- Python
- FastAPI
- PostgreSQL
- MongoDB
- Git

Technologies can be associated with projects and professional experiences.

### 8. Achievements

Maintain a record of professional accomplishments.

Examples:

- Completed major projects.
- Improved application performance.
- Implemented important features.
- Solved complex technical problems.
- Received awards or recognition.

### 9. Learning & Certifications

Organize professional learning information.

Planned information:

- Course name.
- Platform or institution.
- Learning category.
- Start and completion dates.
- Certification details.
- Credential URL.
- Supporting documents.

### 10. Career Timeline

A chronological overview of professional growth.

The timeline will display:

- Company joining and leaving periods.
- Job role changes.
- Project milestones.
- Important achievements.
- Learning milestones.

### 11. Reports & Exports

Generate useful professional reports.

Planned reports:

- Complete employment history.
- Company-wise work history.
- Project-wise technical experience.
- Technology usage summary.
- Monthly work summary.
- Achievement report.
- Career timeline.

Planned export formats include PDF and CSV.

---

## 🛠 Technology Stack

WorkVault uses a modern frontend and Python backend architecture.

### Frontend

| Technology | Purpose |
|---|---|
| Next.js | Application framework |
| React | UI development |
| TypeScript | Type safety |
| SCSS | Styling and design system |
| SCSS Modules | Component-level styling |
| Redux Toolkit | Application state management |
| RTK Query | API communication and caching |
| React Hook Form | Form management |
| Zod | Form and data validation |
| Lucide React | Icons |
| Recharts | Data visualization |
| date-fns | Date formatting and manipulation |
| Sonner | Notifications |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API framework |
| Pydantic | Data validation |
| SQLAlchemy 2.x | Database ORM |
| Alembic | Database migrations |
| PostgreSQL Driver | Database connectivity |
| JWT | Authentication tokens |
| Argon2id | Password hashing |
| Pytest | Backend testing |
| HTTPX | API testing |

### Database & File Storage

| Technology | Purpose |
|---|---|
| PostgreSQL | Primary relational database |
| Prisma Postgres | Hosted PostgreSQL provider |
| Cloudinary / Object Storage | File and image storage |

**Database architecture:** WorkVault uses SQLAlchemy for database operations. Prisma Postgres is the planned hosting provider, not the application's ORM.

### Development Tools

- Visual Studio Code
- Git
- GitHub
- Postman
- Python Virtual Environment
- Node.js and npm
- Browser Developer Tools

---

## 🏗 System Architecture

WorkVault follows a separated frontend and backend architecture.

```text
                  USER
                    │
                    ▼
          NEXT.JS FRONTEND
                    │
                    ▼
          REDUX TOOLKIT / RTK
                    │
                    ▼
              REST API
                    │
                    ▼
             FASTAPI BACKEND
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
    BUSINESS LOGIC       AUTHENTICATION
          │                   │
          └─────────┬─────────┘
                    │
                    ▼
             SQLALCHEMY ORM
                    │
                    ▼
              POSTGRESQL
                    │
                    ▼
             DATA STORAGE

        FILES / DOCUMENTS
                    │
                    ▼
           OBJECT STORAGE
```

### Architecture Principles

- Frontend and backend separation.
- Feature-based application organization.
- Reusable components and services.
- Centralized API communication.
- Relational database design.
- Structured validation.
- Maintainable business logic.
- Scalable module organization.

---

## 📁 Project Structure

The repository follows a monorepo approach, keeping frontend, backend, and documentation in one repository.

```text
WorkVault/
│
├── frontend/
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   ├── (dashboard)/
│   │   │   ├── layout.tsx
│   │   │   └── globals.scss
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   └── charts/
│   │   │
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── companies/
│   │   │   ├── employment/
│   │   │   ├── projects/
│   │   │   ├── work-journal/
│   │   │   ├── tasks/
│   │   │   ├── technologies/
│   │   │   ├── achievements/
│   │   │   ├── learning/
│   │   │   ├── career-timeline/
│   │   │   └── reports/
│   │   │
│   │   ├── store/
│   │   │   ├── api/
│   │   │   ├── slices/
│   │   │   ├── hooks.ts
│   │   │   └── store.ts
│   │   │
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── schemas/
│   │   ├── types/
│   │   └── styles/
│   │       ├── abstracts/
│   │       ├── base/
│   │       ├── components/
│   │       ├── layout/
│   │       └── themes/
│   │
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── utils/
│   │   └── main.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── requirements.txt
│   └── alembic.ini
│
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   └── project-planning/
│
├── .gitignore
└── README.md
```

*The structure represents the planned architecture and may evolve during development.*

---

## 🗄 Database Design

PostgreSQL will be the primary database.

The database is planned around related entities that preserve the relationship between companies, employment periods, projects, and professional activities.

### Planned Core Entities

| Entity | Responsibility |
|---|---|
| Users | User account information |
| Companies | Company records |
| Employment | Individual employment periods |
| Projects | Professional project records |
| Work Entries | Daily work journal entries |
| Tasks | Work-related tasks |
| Technologies | Technology library |
| Project Technologies | Project and technology relationships |
| Achievements | Professional accomplishments |
| Learning Records | Courses and learning activities |
| Certifications | Certification records |
| Attachments | Stored file metadata |

### Important Data Relationship

```text
USER
 │
 ├── COMPANIES
 │
 ├── EMPLOYMENT
 │      │
 │      ├── PROJECTS
 │      │      └── PROJECT TECHNOLOGIES
 │      │
 │      ├── WORK ENTRIES
 │      │
 │      ├── TASKS
 │      │
 │      └── ACHIEVEMENTS
 │
 ├── TECHNOLOGIES
 │
 ├── LEARNING RECORDS
 │
 └── CERTIFICATIONS
```

### Historical Data Preservation

Each employment record will have its own unique identifier.

A company can have multiple employment records for the same user.

This allows WorkVault to support:

- Multiple companies.
- Multiple roles within a company.
- Rejoining a previous company.
- Separate project histories for each employment period.
- Historical records without overwriting previous data.

---

## 🚀 Getting Started

The application is currently under development. The following setup instructions describe the planned local development environment.

### Prerequisites

Install the following tools before development:

| Software | Purpose |
|---|---|
| Node.js | Frontend development |
| npm | Package management |
| Python | Backend development |
| Git | Version control |
| PostgreSQL | Database |
| VS Code | Code editor |

### 1. Clone the Repository

```bash
git clone https://github.com/amolpawar24/workvault.git
```

Navigate to the project directory:

```bash
cd workvault
```

### 2. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

### 3. Backend Setup

Open another terminal and navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

**Windows:**

```bash
py -m venv .venv
```

Activate the environment:

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install backend dependencies once `requirements.txt` is configured:

```bash
pip install -r requirements.txt
```

Start the FastAPI server once the application entry point is implemented:

```bash
uvicorn app.main:app --reload
```

Backend address:

```text
http://localhost:8000
```

---

## ⚙ Environment Variables

Environment variables are used to configure application services.

### Frontend

Create:

```text
frontend/.env.local
```

Example:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000/api/v1
```

### Backend

Create:

```text
backend/.env
```

Example:

```env
APP_NAME=WorkVault
APP_ENV=development
DEBUG=true

DATABASE_URL=postgresql+psycopg://username:password@localhost:5432/workvault

JWT_SECRET_KEY=replace_with_a_secure_random_secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

FRONTEND_URL=http://localhost:3000
```

### Important Security Rules

- Never commit `.env` or `.env.local` files.
- Never expose backend secrets through `NEXT_PUBLIC_` variables.
- Use strong, randomly generated secrets.
- Keep production credentials separate from development credentials.
- Use `.env.example` files to document required configuration without sharing real secrets.

---

## 🔌 API Documentation

WorkVault will use a versioned REST API.

Planned API base URL:

```text
/api/v1
```

### Planned API Modules

| Module | Endpoint |
|---|---|
| Authentication | `/api/v1/auth` |
| Users | `/api/v1/users` |
| Companies | `/api/v1/companies` |
| Employment | `/api/v1/employment` |
| Projects | `/api/v1/projects` |
| Work Journal | `/api/v1/work-entries` |
| Tasks | `/api/v1/tasks` |
| Technologies | `/api/v1/technologies` |
| Achievements | `/api/v1/achievements` |
| Learning | `/api/v1/learning` |
| Certifications | `/api/v1/certifications` |
| Reports | `/api/v1/reports` |

### API Response Format

The API will follow a consistent response structure.

Example success response:

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Data retrieved successfully",
  "data": {},
  "meta": null
}
```

Example error response:

```json
{
  "success": false,
  "statusCode": 400,
  "message": "Invalid request",
  "data": null,
  "meta": null
}
```

### API Documentation Interface

FastAPI will provide interactive API documentation.

Once the backend is running:

```text
Swagger UI: http://localhost:8000/docs
ReDoc:      http://localhost:8000/redoc
```

---

## 🔐 Security

Security is an important part of WorkVault's architecture.

Planned security measures include:

- Secure user authentication.
- Password hashing using Argon2id.
- JWT-based authentication.
- Secure HTTP-only cookies where appropriate.
- Input validation using Pydantic and Zod.
- User-level data access restrictions.
- Protected API endpoints.
- Environment-based secret management.
- Secure file upload validation.
- Database access controls.
- Appropriate CORS configuration.

WorkVault is intended to keep professional records private and accessible only to their authorized owner.

---

## 📅 Development Roadmap

Development will follow a structured implementation plan.

### Phase 1 — Project Foundation

- [ ] GitHub repository setup
- [ ] Frontend initialization
- [ ] Backend initialization
- [ ] Project architecture
- [ ] SCSS design system
- [ ] PostgreSQL connection
- [ ] Environment configuration

### Phase 2 — Authentication

- [ ] User registration
- [ ] User login
- [ ] Authentication middleware
- [ ] Password hashing
- [ ] Protected frontend routes
- [ ] User profile management

### Phase 3 — Company & Employment

- [ ] Company management
- [ ] Employment history
- [ ] Multiple employment periods
- [ ] Previous company rejoining support
- [ ] Company-wise history

### Phase 4 — Project Management

- [ ] Project creation
- [ ] Project details
- [ ] Project status management
- [ ] Project responsibilities
- [ ] Technology associations
- [ ] Project attachments

### Phase 5 — Work Management

- [ ] Daily work journal
- [ ] Task management
- [ ] Task priorities
- [ ] Task status tracking
- [ ] Work activity history

### Phase 6 — Career Development

- [ ] Technology library
- [ ] Skills management
- [ ] Achievement management
- [ ] Learning records
- [ ] Certification management
- [ ] Career timeline

### Phase 7 — Reports & Analytics

- [ ] Dashboard analytics
- [ ] Company-wise reports
- [ ] Project-wise reports
- [ ] Monthly work reports
- [ ] Career history export
- [ ] PDF export
- [ ] CSV export

### Phase 8 — Production & Deployment

- [ ] Frontend testing
- [ ] Backend testing
- [ ] Security review
- [ ] Performance improvements
- [ ] Production database setup
- [ ] Frontend deployment
- [ ] Backend deployment
- [ ] Production verification

---

## 🧪 Testing Strategy

WorkVault will use separate testing tools for frontend and backend quality.

### Backend Testing

- Pytest
- HTTPX
- API integration tests
- Database tests
- Authentication tests
- Validation tests

### Frontend Testing

- Playwright
- Form validation tests
- User interaction tests
- Navigation tests
- End-to-end workflows

### Quality Goals

- Reliable data handling.
- Consistent API responses.
- Secure authentication.
- Correct employment history relationships.
- No accidental loss of historical records.
- Maintainable and reusable components.

---

## 🔮 Future Improvements

Potential future capabilities include:

- Resume generation from recorded professional history.
- AI-assisted work summaries.
- AI-assisted project documentation.
- Advanced career analytics.
- Skill growth tracking.
- Professional portfolio generation.
- Interview preparation from previous projects.
- Custom report templates.
- Automated backups.
- Importing career information from structured files.
- Advanced search and filtering.
- Mobile-friendly experience.

These are future possibilities, not currently implemented features.

---

## 🤝 Contributing

WorkVault is currently a personal development project.

The repository may evolve as new features, architectural improvements, and documentation are introduced.

For development contributions:

1. Fork the repository if collaboration is enabled.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

Use clear commit messages and maintain the existing project architecture.

---

## 📄 License

No open-source license has currently been selected.

Until a license is added to the repository, all rights are reserved by the project owner. Do not assume that the source code is licensed for redistribution or commercial reuse.

---

## 👨‍💻 Project Information

| Detail | Information |
|---|---|
| Project Name | WorkVault |
| Repository | `amolpawar24/workvault` |
| Project Type | Personal Career Management Platform |
| Architecture | Frontend + Backend Monorepo |
| Frontend | Next.js + TypeScript |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| Styling | SCSS |
| Status | In Development |

---

## 🌟 Project Vision

A career is built through years of work, learning, challenges, projects, and achievements.

Important details should not disappear when you switch companies or move to a new opportunity.

WorkVault aims to preserve that journey in one structured, organized, and secure platform.

<p align="center">
  <h2 align="center">WORKVAULT</h2>
  <p align="center"><strong>Your Professional Journey, Preserved.</strong></p>
</p>

<p align="center">
  Built with ❤️ using Next.js, Python, FastAPI, and PostgreSQL.
</p>