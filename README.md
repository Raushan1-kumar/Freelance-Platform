# GigSpace

A full-stack freelancing marketplace that connects employers and freelancers with role-based workflows, application management, escrow-style payments, invitations, reviews, and search/recommendation features.

This repository contains a React frontend and a Node.js/Express + MongoDB backend.

## Table of Contents

- [Overview](#overview)
- [Core Features](#core-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Business Workflows](#business-workflows)
- [Data Model](#data-model)
- [API Surface](#api-surface)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database Seeding](#database-seeding)
- [Scripts](#scripts)
- [Implementation Notes](#implementation-notes)
- [Roadmap Ideas](#roadmap-ideas)

## Overview

GigSpace is a role-driven marketplace with three user roles:

- `freelancer`: discover projects, apply, receive invitations, work on assigned jobs, receive reviews
- `employer`: create/manage projects, review proposals, invite freelancers, fund/release escrow, leave reviews
- `admin`: resolve escrow disputes (through escrow APIs)

The platform focuses on practical hiring flows:

1. Employer posts project
2. Freelancer applies (or gets invited)
3. Employer accepts one proposal
4. Project moves to `in-progress`
5. Employer funds escrow
6. Employer releases payment when work is done
7. Project moves to `completed`
8. Employer leaves review

## Core Features

### Authentication and Authorization

- JWT-based authentication (`Bearer <token>`)
- Middleware-level route protection
- Role-based access control for employer/freelancer/admin actions

### Project Lifecycle Management

- Employers can create, update, soft-delete, and change project status
- Public listing for active `open` projects
- Category filtering and detailed project view

### Application Management

- Freelancers submit proposals with bid and delivery estimate
- Duplicate application prevention (same freelancer + same project)
- Employer accepts one proposal and remaining pending proposals are auto-rejected
- Application withdrawal/rejection support

### Escrow and Payment State Tracking

- One escrow record per project
- Escrow states: `funded`, `released`, `refunded`, `disputed`
- Transaction timeline stored on escrow documents
- Dispute raise and admin resolution flow

### Reviews and Reputation

- Employer-only review creation for completed projects
- Rating + optional communication/quality/timeliness sub-ratings
- Automatic freelancer rating aggregation (`averageRating`, `totalReviews`)

### Search and Recommendation

- Job search: keyword, skill, category, budget range, sorting, pagination
- Freelancer search: skill, keyword, minimum rating, sorting, pagination
- Global search across projects and freelancers
- Skill suggestions and category statistics
- Personalized recommendations based on freelancer skills

### Invitation Workflow

- Employers can invite freelancers to specific projects
- Freelancers can accept/decline invitations
- Duplicate invitation prevention per project/freelancer pair

## Architecture

### Backend

- Express server with modular route/controller organization
- MongoDB via Mongoose schemas
- Auth middleware (`protect`) + role middleware (`roleCheck`)
- Business logic split by domain controllers:
  - auth, user, project, application, escrow, review, search, invitation

### Frontend

- React + Vite SPA with React Router
- Role-aware UI and navigation
- Local storage based session state (`token`, `userId`, `userRole`)
- Screens for:
  - auth (login/register)
  - dashboard
  - project creation/details/manage
  - search (projects/freelancers/AI matches)
  - profile
  - invitations inbox
  - payment/review history

## Tech Stack

### Backend

- Node.js
- Express
- MongoDB + Mongoose
- JWT (`jsonwebtoken`)
- Password hashing (`bcryptjs`)
- CORS + dotenv

### Frontend

- React
- React Router
- Vite
- Tailwind (configured) + custom CSS tokens/components

## Repository Structure

```text
Nanda/
  backend/
    config/
      db.js
    controllers/
    middleware/
    models/
    routes/
    API_README.md
    seed.js
    seedData.js
    seedExtras.js
    server.js
    package.json
  frontend/
    public/
    src/
      pages/
      App.jsx
      main.jsx
      index.css
    package.json
```

## Business Workflows

### Project Lifecycle

- `open` -> `in-progress` -> `completed`
- Can become `cancelled` through deletion/status update/refund path

### Application Lifecycle

- `pending` -> `accepted` or `rejected` or `withdrawn`
- Accepting one proposal auto-rejects other pending proposals for that project

### Escrow Lifecycle

- `funded` -> `released`
- `funded` -> `refunded`
- `funded` -> `disputed` -> resolved to `released` or `refunded`

### Invitation Lifecycle

- `pending` -> `accepted` or `declined`

## Data Model

Main collections:

- `User`: role, profile, freelancer skills/bio/ratings, employer company fields
- `Project`: employer, assigned freelancer, budget/deadline/category/status
- `Application`: project + freelancer proposal, status and rejection note
- `Escrow`: project-scoped payment state and transaction logs
- `Review`: employer-to-freelancer feedback with rating breakdown
- `Invitation`: employer invite to freelancer for a project

Important indexes:

- `Project`: text index on title + description
- `Application`: unique `(project, freelancer)`
- `Escrow`: unique `project`
- `Review`: unique `(project, employer)`
- `Invitation`: unique `(project, freelancer)`

## API Surface

Base URL: `http://localhost:5000/api`

Modules:

- `/auth` - register, login, logout
- `/user` - profile, update, password change, public freelancers listing
- `/projects` - public listing/details + employer project management
- `/applications` - proposal submission/review/accept/reject/withdraw
- `/escrow` - fund/release/refund/dispute/resolve + listing
- `/reviews` - add/update/delete/fetch review flows
- `/search` - jobs/freelancers/global/skills/categories/recommendations
- `/invitations` - send, list, and respond to invites

A dedicated backend API reference is also available at:

- `backend/API_README.md`

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+
- MongoDB instance (local or cloud)

### 1) Clone and install dependencies

```bash
# from repository root
cd backend
npm install

cd ../frontend
npm install
```

### 2) Configure backend environment

Create `backend/.env`:

```env
MONGO_URI=<your_mongodb_connection_string>
JWT_SECRET=<your_strong_jwt_secret>
PORT=5000
```

### 3) Start backend

```bash
cd backend
npm run dev
```

Backend runs at `http://localhost:5000`.

### 4) Start frontend

```bash
cd frontend
npm run dev
```

Frontend runs at Vite default host/port (typically `http://localhost:5173`).

## Environment Variables

Backend reads:

- `MONGO_URI` (required): MongoDB connection string
- `JWT_SECRET` (required): JWT signing key
- `PORT` (optional): defaults to `5000`

## Database Seeding

The backend includes standalone seeding scripts:

- `seed.js` / `seedData.js`: create sample employer + projects
- `seedExtras.js`: create sample applications, escrow entries, reviews, invitations

Run manually from `backend/`:

```bash
node seedData.js
node seedExtras.js
```

## Scripts

### Backend (`backend/package.json`)

- `npm run dev` - start backend with nodemon
- `npm start` - start backend with node

### Frontend (`frontend/package.json`)

- `npm run dev` - start Vite dev server
- `npm run build` - production build
- `npm run preview` - preview production build
- `npm run lint` - run ESLint

## Implementation Notes

- Frontend API calls are currently hardcoded to `http://localhost:5000`.
- Session auth is stored in `localStorage` (`token`, `userId`, `userRole`).
- `adminRoutes.js` and `adminController.js` exist as placeholders; admin dispute resolution currently happens via escrow routes.
- Backend `API_README.md` is present and useful, but some implementation details in code may have evolved beyond the doc.
- The root README (this file) is intended to be the canonical high-level project guide.

## Roadmap Ideas

- Centralize API base URL using environment config (`VITE_API_BASE_URL`)
- Add automated tests (unit + integration + E2E)
- Add refresh token strategy / token invalidation layer
- Add proper file upload pipeline for proposal attachments
- Add CI workflow for lint/test/build checks
- Add deployment guides (Docker + cloud)
