# ✅ Jerrygram Initial Setup Checklist

This document outlines the initial configuration steps for the Jerrygram project, including PostgreSQL setup, backend API setup, and development environment preparation.

---

## 1️⃣ PostgreSQL & pgAdmin Setup

- [ ] Reinstall PostgreSQL
- [ ] Ensure pgAdmin4 is installed
- [ ] Create a new database named `Jerrygram` in pgAdmin (OID is auto-assigned and does not require manual input)


## 2️⃣ ASP.NET Core Backend (C#) Setup

- [ ] Create an `ASP.NET Core Web API` project in Visual Studio (under `backend-dotnet/` folder)
- [ ] Install necessary NuGet packages:
  - `Npgsql.EntityFrameworkCore.PostgreSQL`
- [ ] Add PostgreSQL connection string to `appsettings.json`
- [ ] Create `DbContext` class
- [ ] Define entity models (e.g., User, Post, Comment, etc.)
- [ ] Run EF Core migration and update the database:
  ```bash
  dotnet ef migrations add InitialCreate
  dotnet ef database update
  ```


## 3️⃣ Authentication & Authorization

- [ ] Implement JWT authentication
- [ ] Create signup/login APIs
- [ ] Use password hashing (`ASP.NET Core Identity` or `BCrypt`)


## 4️⃣ Basic API Implementation

- [ ] User API (`GET /users/{id}`, `POST /users`, etc.)
- [ ] Post API (`GET /posts`, `POST /posts`, etc.)
- [ ] Comment API (`POST /comments`, `GET /posts/{id}/comments`, etc.)
- [ ] Follow/Unfollow API


## 5️⃣ Additional Required Features

- [ ] Configure Swagger (OpenAPI)
- [ ] Test APIs with Postman
- [ ] Integrate Azure Blob Storage (for image upload)
- [ ] Integrate Azure OpenAI (for AI chatbot)


---

## 📋 Collaboration Tools Usage Guide

### GitHub Wiki
- Project structure and tech stack overview
- ERD and database schema
- API specifications (Markdown format)
- Setup guides and initialization procedures

### Jira
- Epic: Backend Initial Setup
- Tasks: PostgreSQL setup, backend initialization, entity design, API development
- Sprint-based task management with status tracking (To Do / In Progress / Done)

### Confluence
- Technical architecture docs (auth system, image upload, chatbot integration)
- Meeting notes and decision logs
- Deployment and operation documentation

---

> 📌 This checklist can also be saved as `docs/setup.md` in the GitHub Wiki and should be updated regularly.

