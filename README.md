# Notes Management REST API

A production-ready backend REST API built with **Node.js**, **Express.js**, **MongoDB**, and **Mongoose**, following **MVC architecture** principles. Covers full CRUD operations, advanced filtering, search, sorting, and pagination.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Folder Structure](#folder-structure)
- [Installation](#installation)
- [Running the Server](#running-the-server)
- [API Reference](#api-reference)
- [Response Format](#response-format)
- [HTTP Status Codes](#http-status-codes)
- [Testing](#testing)
- [Git Workflow](#git-workflow)
- [Author](#author)

---

## Project Overview

This project is a step-by-step exploration of backend fundamentals, organized across three assignments.

### Assignment 01 — Core Foundations
- CRUD operations
- REST API design principles
- MongoDB integration
- Mongoose schema design
- MVC architecture

### Assignment 02 — Query & Pagination
- Route parameters
- Query parameters
- Pagination
- Sorting
- Advanced filtering

### Assignment 03 — Search & Combined Queries
- Search APIs using regex
- Combined query pipelines
- Search + filter + sort + pagination
- Master query endpoint
- Production-level query handling

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Node.js | Runtime environment |
| Express.js | Web framework |
| MongoDB | Database |
| Mongoose | ODM (Object Document Mapper) |
| Dotenv | Environment variable management |
| Nodemon | Development auto-restart |

---

## Folder Structure

```
notes-app/
│
├── src/
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   └── note.model.js
│   │
│   ├── controllers/
│   │   └── note.controller.js
│   │
│   ├── routes/
│   │   └── note.routes.js
│   │
│   ├── middlewares/
│   │
│   ├── app.js
│   └── index.js
│
├── .env
├── .env.example
├── package.json
└── README.md
```

---

## Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd notes-app
```

**2. Install dependencies**

```bash
npm install
```

> This installs all packages listed in `package.json`, including `express`, `mongoose`, `dotenv`, and `nodemon`.

**3. Configure environment variables**

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

---

## Running the Server

**Development** (with auto-restart via Nodemon):

```bash
npm run dev
```

**Production:**

```bash
npm start
```

---

## API Reference

### Core CRUD

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/notes` | Create a note |
| `POST` | `/api/notes/bulk` | Create multiple notes |
| `GET` | `/api/notes` | Get all notes |
| `GET` | `/api/notes/:id` | Get a note by ID |
| `PUT` | `/api/notes/:id` | Replace a note |
| `PATCH` | `/api/notes/:id` | Update specific fields |
| `DELETE` | `/api/notes/:id` | Delete a note |
| `DELETE` | `/api/notes/bulk` | Delete multiple notes |

---

### Assignment 02 — Filtering, Sorting & Pagination

**Route Parameters**

```
GET /api/notes/category/:category
GET /api/notes/status/:isPinned
GET /api/notes/:id/summary
```

**Query Parameters**

```
GET /api/notes/filter
GET /api/notes/filter/pinned
GET /api/notes/filter/category
GET /api/notes/filter/date-range
```

**Pagination**

```
GET /api/notes/paginate
GET /api/notes/paginate/category/:category
```

**Sorting**

```
GET /api/notes/sort
GET /api/notes/sort/pinned
```

---

### Assignment 03 — Search & Combined Queries

**Search**

```
GET /api/notes/search
GET /api/notes/search/content
GET /api/notes/search/all
```

**Combined**

```
GET /api/notes/filter-sort
GET /api/notes/filter-paginate
GET /api/notes/sort-paginate
GET /api/notes/search-filter
GET /api/notes/search-sort-paginate
GET /api/notes/filter-sort-paginate
```

**Master Query Endpoint**

```
GET /api/notes/query
```

Accepts all query parameters simultaneously — search, filter, sort, and paginate in a single request.

---

## Response Format

**Success**

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {}
}
```

**Error**

```json
{
  "success": false,
  "message": "Error message",
  "data": null
}
```

---

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | OK — request succeeded |
| `201` | Created — resource created successfully |
| `400` | Bad Request — invalid or missing input |
| `404` | Not Found — resource does not exist |
| `500` | Internal Server Error — unexpected failure |

---

## Testing

APIs tested using:

- **Postman** — manual endpoint testing
- **MongoDB Atlas** — cloud database verification
- **Local development environment** — end-to-end flow

---

## Git Workflow

Commit after each meaningful change. Follow conventional commit messages:

```bash
git add .
git commit -m "feat: add create note endpoint (POST /api/notes)"
```

**Common prefixes:**

| Prefix | Use case |
|--------|----------|
| `feat:` | New feature or endpoint |
| `fix:` | Bug fix |
| `refactor:` | Code restructure without behavior change |
| `docs:` | README or documentation update |
| `chore:` | Config, tooling, or dependency changes |

---

## Author

**Bhavy Talaviya**
Built while learning backend development with Node.js and MongoDB.
