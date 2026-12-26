# Centralized E-Study Platform

A full-stack online learning platform designed to provide centralized study materials, topic-wise learning, quiz practice, interview preparation, and learning progress tracking.
The platform includes separate student and administrator functionality, allowing students to access learning resources and quizzes while administrators manage users, subjects, and study content.

## Live Application
- Live Demo: https://centralized-e-study.onrender.com
- GitHub Repository: https://github.com/Pranavkharage/Centralized-E-Study

## Key Features
### 1. User Authentication
- User registration and login.
- Secure authentication using Spring Security.
- Role-based access for students and administrators.
- User account management.

### 2. Subject and Topic Management
- Centralized collection of subjects and topics.
- Dynamic loading of study content from MongoDB Atlas.
- Administrator functionality to add and manage subjects.
- Organized topic-wise learning resources.

### 3. Quiz System
- Interactive quiz practice.
- AI Quiz interface.
- Topic-based quiz activities.
- Quiz submission and attempt tracking.

### 4. Learning Progress
- Track quiz attempts.
- View learning progress.
- Monitor learning activity through the dashboard.

### 5. Interview Preparation
- Dedicated Interview Q&A section.
- Organized technical interview questions and answers.
- Supports programming and technical interview preparation.

### 6. Admin Dashboard
- Dedicated administrator login.
- Dashboard for platform management.
- User management.
- Subject and study-content management.

### 7. User Interface
- Responsive React-based interface.
- Light and dark dashboard themes.
- Organized navigation and learning sections.

## Screenshots
### Authentication
<p align="center">
  <img src="screenshots/Login.png" width="48%" alt="Login page"/>
  <img src="screenshots/Registration.png" width="48%" alt="Registration page"/>
</p>

### Admin Dashboard
<p align="center">
  <img src="screenshots/Admin_login.png" width="48%" alt="Administrator login"/>
  <img src="screenshots/Admin_panel.png" width="48%" alt="Administrator dashboard"/>
</p>

### User Management and Subject Management
<p align="center">
  <img src="screenshots/Handling_users.png" width="48%" alt="User management"/>
  <img src="screenshots/Adding_subjects.png" width="48%" alt="Adding subjects"/>
</p>

### Subjects and Learning Content
<p align="center">
  <img src="screenshots/Subjects.png" width="90%" alt="Subjects and topics"/>
</p>

### Quiz and Interview Preparation
<p align="center">
  <img src="screenshots/Ai_quiz.png" width="48%" alt="AI quiz"/>
  <img src="screenshots/Interview_QA.png" width="48%" alt="Interview questions and answers"/>
</p>

### Learning Progress
<p align="center">
  <img src="screenshots/My_progress.png" width="90%" alt="Learning progress"/>
</p>

### Dashboard Themes
<p align="center">
  <img src="screenshots/White_theme_dashboard.png" width="48%" alt="Light theme dashboard"/>
  <img src="screenshots/Black_theme_dashboard.png" width="48%" alt="Dark theme dashboard"/>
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
The application uses a hybrid database approach.

### TiDB Cloud
- MySQL-compatible relational database.
- Stores user registration and relational application data.

### MongoDB Atlas
- Stores subject and topic-based learning content.
- Provides dynamically loaded study resources.

This approach uses relational storage for structured application data and document storage for flexible educational content.

## Application Architecture
The application follows a layered Spring Boot backend architecture with a React frontend.

### Frontend
- React.js
- JavaScript
- HTML and CSS
- REST API integration

### Backend
- Controller Layer – Handles HTTP requests and REST endpoints.
- Service Layer – Handles application business logic.
- Repository Layer – Manages database operations.
- Model/Entity Layer – Represents application data.
- Security Layer – Handles authentication and authorization.

### Databases
- TiDB Cloud
- MongoDB Atlas

## Project Structure
```text
Centralized-E-Study/
├── src/
│   └── main/
│       ├── java/
│       │   └── application source code
│       └── resources/
├── frontend/
│   ├── src/
│   └── public/
├── database/
├── postman/
├── screenshots/
├── pom.xml
└── README.md
```

## Local Setup
### Prerequisites
- Java 21
- Maven
- Node.js and npm
- MongoDB Atlas account
- TiDB Cloud account or compatible MySQL database

### Backend Configuration

Configure these environment variables:

```text
DB_URL=your_database_url
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
DB_URI=your_database_uri

```

Run the Backend
```bash
mvn spring-boot:run
```

### Frontend Configuration

Navigate to the React frontend directory:

```bash
cd frontend
npm install
npm run dev
```

Configure the frontend API base URL to point to your running backend.

## Deployment
The application is deployed using Render.
The deployed application connects to:
- TiDB Cloud for relational data.
- MongoDB Atlas for educational content.
Sensitive configuration values are maintained through environment variables.

## Future Enhancements
- More subject-wise learning resources.
- Additional quiz categories and question banks.
- Advanced learning analytics.
- Improved progress visualization.
- More interview preparation content.

## Author

**Pranav Sanjay Kharage**

B.E. Computer Engineering | Java Full-Stack Developer

- Portfolio: https://pranavkharage.netlify.app/
- GitHub: https://github.com/Pranavkharage
- LinkedIn: https://linkedin.com/in/pranav-kharage-824354258/
