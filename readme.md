# Club Management System

## Overview

A centralized web application for managing clubs, memberships, events, and certificates with role-based access control.

---

## Tech Stack

**Frontend**

* Next.js (App Router)
* React

**Backend**

* Next.js API Routes
* Node.js
* JWT Authentication
* Role-Based Access Control (RBAC)

**Database**

* PostgreSQL
* Prisma ORM

**DevOps & Infrastructure**

* Docker
* GitHub Actions (CI/CD)
* Cloud deployment (Vercel / AWS)

---

## Core Features

* User authentication (Sign Up / Sign In)
* Role-based dashboards
* Club creation and management
* Membership approval workflow
* Event creation and registration
* Certificate upload and download
* Protected APIs and routes

---

## Functional Requirements

* Users can register and log in securely
* Role-based access is enforced across the system
* Clubs can manage members and events
* Users can register for events
* Certificates can be issued and downloaded

---

## Non-Functional Requirements

* API response time under 300ms for common requests
* Supports 100+ concurrent users
* Secure password storage and authentication
* Reliable data persistence using PostgreSQL
* Responsive and user-friendly UI

---

## Project Structure

```
project-root/
├── app/                # Next.js app router
├── components/         # Reusable UI components
├── lib/                # Utilities and helpers
├── prisma/             # Database schema and migrations
├── pages/api/          # Backend API routes
├── public/             # Static assets
└── README.md
```

---

## Setup Instructions

1. Clone the repository

   ```bash
   git clone <repository-url>
   cd project-root
   ```

2. Install dependencies

   ```bash
   npm install
   ```

3. Configure environment variables

   ```bash
   DATABASE_URL=
   JWT_SECRET=
   ```

4. Run database migrations

   ```bash
   npx prisma migrate dev
   ```

5. Start the development server

   ```bash
   npm run dev
   ```

---

## Testing

* Unit testing for backend APIs
* Manual testing for core user flows
* Integration testing for frontend-backend interaction

---

## Deployment

* Frontend deployed using Vercel
* Backend containerized with Docker
* PostgreSQL hosted on managed cloud service
* CI/CD pipeline using GitHub Actions

---

## MVP Scope

* Authentication
* Role-based dashboards
* Club and membership management
* Event management
* Certificate handling
* Deployed and demo-ready application

## Environment-Aware Builds

The project is designed to support multiple environments to ensure safe and reliable deployments.

The following environments are used:

.env.development  
.env.staging  
.env.production  

Each environment contains its own configuration such as API


