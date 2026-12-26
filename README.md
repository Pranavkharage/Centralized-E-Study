# Centralized E-Study Platform

A full-stack online learning platform designed to provide centralized study materials, topic-wise learning, quiz practice, interview preparation, and learning progress tracking. It separates student and administrator workflows so learners can study and track attempts while administrators manage users, subjects, and content.

- **Live Demo:** https://centralized-e-study.onrender.com
- **GitHub Repository:** https://github.com/Pranavkharage/Centralized-E-Study

## Key Features

1. **User Authentication**
   - Registration, login, and account management.
   - Role-based access control (`STUDENT` / `ADMIN`) secured with Spring Security and JWT.
2. **Subject & Topic Management**
   - Centralized subject catalog with topic-wise learning modules.
   - Dynamic content loading from MongoDB Atlas.
   - Admin CRUD controls for subjects and study resources.
3. **Quiz System**
   - Interactive topic-based practice quizzes and an AI Quiz interface.
   - Quiz submission and attempt history tracking.
4. **Learning Progress**
   - Dashboard tracking quiz attempts, completion status, and study activity.
5. **Interview Preparation**
   - Dedicated Q&A section organized for programming and technical interviews.
6. **Admin Dashboard**
   - Separate administrator sign-in, user management, and subject/content moderation.
7. **User Interface**
   - Responsive React interface with light and dark dashboard themes.

## Screenshots

### 1. Authentication
<p align="center">
  <img src="screenshots/Login.png" width="48%" alt="Login page" />
  <img src="screenshots/Registration.png" width="48%" alt="Registration page" />
</p>

### 2. Admin Dashboard
<p align="center">
  <img src="screenshots/Admin_login.png" width="48%" alt="Administrator login" />
  <img src="screenshots/Admin_panel.png" width="48%" alt="Administrator dashboard" />
</p>

### 3. User & Subject Management
<p align="center">
  <img src="screenshots/Handling_users.png" width="48%" alt="User management" />
  <img src="screenshots/Adding_subjects.png" width="48%" alt="Adding subjects" />
</p>

### 4. Subjects & Learning Content
<p align="center">
  <img src="screenshots/Subjects.png" width="90%" alt="Subjects and topics" />
</p>

### 5. Quiz & Interview Preparation
<p align="center">
  <img src="screenshots/Ai_quiz.png" width="48%" alt="AI quiz" />
  <img src="screenshots/Interview_QA.png" width="48%" alt="Interview questions and answers" />
</p>

### 6. Learning Progress
<p align="center">
  <img src="screenshots/My_progress.png" width="90%" alt="Learning progress" />
</p>

### 7. Dashboard Themes
<p align="center">
  <img src="screenshots/White_theme_dashboard.png" width="48%" alt="Light theme dashboard" />
  <img src="screenshots/Black_theme_dashboard.png" width="48%" alt="Dark theme dashboard" />
</p>

## Technology Stack

| Component | Technology |
| :--- | :--- |
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Java 21, Spring Boot |
| Security | Spring Security, JWT |
| Relational Database | TiDB Cloud (MySQL-compatible) |
| NoSQL Database | MongoDB Atlas |
| ORM | Spring Data JPA, Hibernate |
| API Architecture | RESTful APIs |
| API Testing | Postman |
| Build Tool | Maven |
| Deployment | Render |
| Version Control | Git, GitHub |

## Database Architecture

The platform uses a polyglot persistence model:

- **TiDB Cloud (MySQL-compatible):** Stores user accounts, roles, and relational metadata.
- **MongoDB Atlas:** Stores flexible subject, topic, and study-resource documents loaded dynamically.

## Application Architecture

- **Frontend:** React SPA communicating with backend REST endpoints.
- **Backend (Layered Spring Boot):**
  - **Controller Layer:** HTTP routing and REST API contracts.
  - **Service Layer:** Business logic, quiz evaluation, and progress aggregation.
  - **Repository Layer:** Spring Data JPA and NoSQL data access.
  - **Model / Entity Layer:** Domain entities and DTOs.
  - **Security Layer:** Authentication filters, password encoding, and JWT validation.

## Project Structure

```text
Centralized-E-Study/
├── src/
│   └── main/
│       ├── java/        # Application source code
│       └── resources/   # Spring configuration files
├── frontend/
│   ├── src/
│   └── public/
├── database/
├── postman/
├── screenshots/
├── pom.xml
└── README.md
