# UI Component Library with Build Checks (Assignment 13)

## Student Information

**Name:** Navdeep Sidhu
**Course:** Full-Stack Web Development
**Assignment:** Coding Assignment 13: UI Component Library with Build Checks

---

## Project Overview

This project is an extension of Assignment 12, where a reusable React UI Component Library was developed.

In this assignment, code quality and deployment processes were enhanced by integrating:

- Pre-commit hooks using Husky
- Code formatting with Prettier
- Code linting with ESLint
- Automated testing with Jest
- Continuous Integration using GitHub Actions
- Docker containerization for production deployment

The goal is to ensure that all code meets quality standards before being committed and deployed.

---

## Technologies Used

- React + TypeScript
- Vite
- Styled Components
- Jest (Testing)
- ESLint (Code Linting)
- Prettier (Code Formatting)
- Husky (Pre-commit hooks)
- GitHub Actions (CI/CD)
- Docker + Nginx (Deployment)

---

## Running the Application (Docker)

### Step 1: Build Docker Image

```bash
docker build -t sidhu_navdeep_coding_assignment13 .
```

### Step 2: Run Docker Container

```bash
docker run -d --name sidhu_navdeep_coding_assignment13 -p 8018:80 sidhu_navdeep_coding_assignment13
```

### Step 3: Open in Browser

```
http://localhost:8018
```

---

## Code Quality Checks

### Pre-commit Hooks (Husky)

Husky is configured to run checks before every commit.

### Checks performed:

- ESLint → Ensures code quality and detects issues
- Prettier → Ensures consistent code formatting
- Jest Tests → Ensures functionality is not broken

If any of these fail, the commit is blocked.

---

## Continuous Integration (GitHub Actions)

A CI pipeline is configured using GitHub Actions.

### Workflow includes:

- Install dependencies
- Run ESLint
- Run Prettier
- Run Tests

This ensures that even if local checks are bypassed, all code is validated on GitHub.

---

## Docker Configuration

The application is containerized using Docker with a multi-stage build:

### Stage 1:

- Uses Node.js to build the React application

### Stage 2:

- Uses Nginx to serve the production build

### Port Configuration:

- Internal container port: **80**
- External mapped port: **8018**

---

## Project Structure

```
src/
  components/
    Button/
    Card/
    Dropdown/
    HeroImage/
    Img/
    Label/
    RadioButton/
    Table/
    Text/

.husky/
.github/workflows/
Dockerfile
eslint.config.ts
.prettierrc
```

---

## Key Features

- Reusable UI components
- Fully tested components
- Automated code quality checks
- CI/CD pipeline integration
- Dockerized deployment

---

## Learning Outcomes

- Integrated build tools for code quality
- Implemented pre-commit validation workflow
- Built CI/CD pipeline using GitHub Actions
- Containerized application for production deployment

---

## Conclusion

This project demonstrates a complete modern development workflow including code quality enforcement, automated testing, continuous integration, and container-based deployment.

---
