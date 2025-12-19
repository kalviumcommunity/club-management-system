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


## Understanding Cloud Deployments: Docker → CI/CD → AWS/Azure

### Docker & Containerization

The application is designed to be containerized using Docker to ensure consistency across development, staging, and production environments.

Docker is used to package the application along with its dependencies into a single container image. This eliminates environment-specific issues and ensures the application runs the same way everywhere.

Key concepts used:
- Dockerfile to define the application image
- Containers to run isolated instances of the app
- Images to version and distribute builds

---

### CI/CD Pipeline Automation

Continuous Integration and Continuous Deployment (CI/CD) is used to automate the build and deployment process.

A CI/CD pipeline using GitHub Actions performs the following steps:
- Triggered on code push or pull request
- Install dependencies and run checks
- Build the Docker image
- Deploy the application to the cloud environment

Automation improves reliability by reducing manual errors and ensuring consistent deployments.

---

### Cloud Deployment (AWS / Azure)

The containerized application is deployed to cloud platforms such as AWS or Azure using managed services.

Typical deployment flow:
- Docker image pushed to a container registry
- Application deployed using services like AWS ECS / EC2 or Azure App Service
- Environment variables injected at runtime
- Application exposed via a public endpoint

Cloud services provide scalability, high availability, and monitoring.

---

### Configuration & Secrets Management

Environment variables are used to manage configuration across environments.

Sensitive values such as database credentials and tokens are never hardcoded. They are securely stored using:
- GitHub Secrets for CI/CD pipelines
- Cloud secret managers (AWS Parameter Store / Azure Key Vault)

Secrets are injected during build or runtime, keeping them out of source control.

---

### Reflection & Learnings

This concept helped in understanding how modern applications move from local development to production environments.

Key learnings:
- Docker simplifies environment consistency
- CI/CD automation reduces deployment risks
- Cloud platforms make scaling and management easier
- Proper secrets management is critical for security

In future deployments, more focus would be placed on monitoring, rollback strategies, and infrastructure-as-code for better maintainability.
