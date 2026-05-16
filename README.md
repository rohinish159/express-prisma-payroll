# Incubyte Salary Management Kata

A production-ready REST API for employee salary management built with Node.js, Express, TypeScript, Prisma, and SQLite.

This project was developed using a strict TDD (Test-Driven Development) workflow.

---

# Tech Stack

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- SQLite
- Jest
- Supertest

---

# Features

## Employee CRUD APIs

- Create Employee
- Get All Employees
- Get Employee By ID
- Update Employee
- Delete Employee

## Salary Calculation API

Calculate deductions and net salary based on employee country.

### Deduction Rules

| Country        | Deduction |
| -------------- | ---------- |
| India          | 10%        |
| United States  | 12%        |
| Other Countries| 0%         |

## Salary Metrics APIs

### Country Metrics

Returns:

- Minimum salary
- Maximum salary
- Average salary

### Job Title Metrics

Returns:

- Average salary by job title

---

# Project Setup

## Clone Repository

```bash
git clone <repository-url>
cd incubyte-salary-management-kata
```

---

# Install Dependencies

```bash
npm install
```

---

# Setup Database

Run Prisma migration:

```bash
npx prisma migrate dev --name init
```

---

# Run Application

```bash
npm run dev
```

Server runs on:

```bash
http://localhost:3000
```

---

# Run Tests

```bash
npm test
```

---

# API Endpoints

# Employee APIs

## Create Employee

### POST `/employees`

Request Body:

```json
{
  "fullName": "Rohini Shinde",
  "jobTitle": "Software Engineer",
  "country": "India",
  "salary": 100000
}
```

---

## Get All Employees

### GET `/employees`

---

## Get Employee By ID

### GET `/employees/:id`

---

## Update Employee

### PUT `/employees/:id`

Request Body:

```json
{
  "salary": 150000
}
```

---

## Delete Employee

### DELETE `/employees/:id`

---

# Salary Calculation API

## GET `/employees/:id/salary`

Response:

```json
{
  "employeeId": 1,
  "grossSalary": 100000,
  "deduction": 10000,
  "netSalary": 90000,
  "country": "India"
}
```

---

# Salary Metrics APIs

## Country Metrics

### GET `/metrics/country/:country`

Example:

```bash
GET /metrics/country/India
```

Response:

```json
{
  "country": "India",
  "minSalary": 100000,
  "maxSalary": 200000,
  "averageSalary": 150000
}
```

---

## Job Title Metrics

### GET `/metrics/job-title/:title`

Example:

```bash
GET /metrics/job-title/Developer
```

Response:

```json
{
  "jobTitle": "Developer",
  "averageSalary": 150000
}
```

---

# Project Structure

```bash
src/
├── controllers/
├── services/
├── repositories/
├── routes/
├── tests/
├── app.ts
└── server.ts
```

---

# Testing Strategy

This project follows strict TDD principles:

1. Write failing test
2. Implement minimal code
3. Refactor code

Tests cover:

- Employee CRUD operations
- Salary calculation endpoint
- Salary metrics endpoints
- Edge cases

---

# Database

SQLite is used as the database.

Prisma ORM is used for database access and migrations.

---

# Assumptions

- Salary values are positive numbers
- Country names are case-sensitive
- Employee IDs are auto-generated

---

# AI Usage

AI tools used during development:

- ChatGPT for:
  - Project scaffolding
  - Test case suggestions
  - README drafting
  - API structure guidance

All implementation, debugging, architecture decisions, and validations were manually reviewed and completed.

---

# Future Improvements

- Swagger/OpenAPI documentation
- Docker support
- Authentication & Authorization
- Pagination
- Request validation middleware
- Centralized error handling

---

# Author

Rohini Shinde