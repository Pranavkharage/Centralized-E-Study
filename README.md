# AssetTrack – IT Asset Management System

**A Full-Stack Enterprise IT Asset Management Application**

AssetTrack is a web-based IT Asset Management System developed to simplify organizational asset tracking and management.

The application provides centralized management of employees, IT assets, assignments, returns, warranty records and maintenance activities through an administrator dashboard.

Built using Java 21, Spring Boot 3.5.7, React.js and TiDB Cloud, AssetTrack follows a layered monolithic architecture with RESTful API communication.

<p align="center">
  <img src="screenshots/Dashboard.png" width="90%" alt="AssetTrack dashboard"/>
</p>

## Live Application

**Live Demo:** [https://assettrack-w0w7.onrender.com](https://assettrack-w0w7.onrender.com)

**GitHub:** [https://github.com/Pranavkharage/AssetTrack](https://github.com/Pranavkharage/AssetTrack)

## Key Features

### 1. Authentication and Authorization
- Admin and employee login.
- JWT-based authentication.
- Password hashing.
- Role-based access control.

### 2. Employee Management
- Employee registration and management.
- Unique employee codes.
- Department and designation information.
- Employee login credentials.

### 3. Asset Management
- Asset registration and inventory management.
- Unique asset codes and serial numbers.
- Asset categories and brands.
- Model, purchase date and purchase price.
- Vendor information.
- Asset availability tracking.

### 4. Asset Assignment and Returns
- Assign assets to employees.
- Maintain assignment records.
- Track assigned assets.
- Record asset returns.
- Monitor asset allocation.

### 5. Warranty Management
- Maintain asset warranty records.
- Track warranty start and end dates.
- Identify expired warranties.
- Monitor upcoming warranty expirations.

### 6. Maintenance Management
- Report damaged or faulty assets.
- Record reported issues.
- Track maintenance status.
- Record repair costs.
- Maintain repair resolutions.

**Maintenance lifecycle:**

`Pending → In Progress → Completed`

### 7. Dashboard and Reports
- Asset inventory overview.
- Employee information.
- Assignment tracking.
- Warranty information.
- Maintenance reports.

## Screenshots

### 1. Authentication

<p align="center">
  <img src="screenshots/Login.png" width="49%" alt="Admin login"/>
  <img src="screenshots/User_login.png" width="49%" alt="Employee login"/>
</p>

<p align="center">
  <img src="screenshots/User_login_overview.png" width="90%" alt="Employee login overview"/>
</p>

### 2. Admin Dashboard

<p align="center">
  <img src="screenshots/Dashboard.png" width="90%" alt="AssetTrack dashboard"/>
</p>

### 3. Employee Management

<p align="center">
  <img src="screenshots/Employees.png" width="90%" alt="Employee listing"/>
</p>

<p align="center">
  <img src="screenshots/Add_employee.png" width="90%" alt="Add employee"/>
</p>

### 4. Asset Management

<p align="center">
  <img src="screenshots/Assets.png" width="90%" alt="Asset inventory"/>
</p>

<p align="center">
  <img src="screenshots/Add_asset.png" width="90%" alt="Add asset"/>
</p>

### 5. Asset Assignment

<p align="center">
  <img src="screenshots/Assignments.png" width="90%" alt="Asset assignments"/>
</p>

### 6. Warranty Management

<p align="center">
  <img src="screenshots/Warranty.png" width="90%" alt="Warranty management"/>
</p>

### 7. Maintenance Management

<p align="center">
  <img src="screenshots/Maintenance.png" width="90%" alt="Maintenance management"/>
</p>

<p align="center">
  <img src="screenshots/Maintenance_reports.png" width="90%" alt="Maintenance reports"/>
</p>

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Java 21, Spring Boot 3.5.7 |
| Security | Spring Security, JWT |
| Database | TiDB Cloud (MySQL-compatible) |
| ORM | Spring Data JPA, Hibernate |
| API Architecture | RESTful APIs |
| API Testing | Postman |
| Build Tool | Maven |
| Deployment | Render |
| Version Control | Git, GitHub |

## Application Architecture

AssetTrack follows a layered monolithic architecture.

### Frontend Layer
- React.js
- JavaScript
- CSS
- REST API integration

### Backend Layers

**Controller Layer**
- Handles HTTP requests.
- Exposes REST API endpoints.

**Service Layer**
- Contains business logic.
- Handles employee, asset, assignment and maintenance operations.

**Repository Layer**
- Handles database access through Spring Data JPA.

**Entity Layer**
- Represents relational database entities.

**Security Layer**
- Handles authentication and authorization.

### Database Layer

TiDB Cloud stores the application data.

The database contains eight main tables:

1. `users`
2. `roles`
3. `employees`
4. `categories`
5. `assets`
6. `assignments`
7. `warranties`
8. `maintenance_records`

## Core Application Workflows

### Employee and Asset Registration
1. Administrator logs in.
2. Employee information is registered.
3. Assets are added to inventory.
4. Asset details are stored in the database.

### Asset Assignment
1. Administrator selects an available asset.
2. An employee is selected.
3. Assignment details are submitted.
4. Asset allocation is recorded.

### Asset Return
1. Administrator selects an active assignment.
2. Return details are recorded.
3. Asset availability is updated.

### Warranty Tracking
1. Warranty information is registered.
2. Warranty dates are maintained.
3. Warranty status and expiry information are monitored.

### Maintenance Tracking
1. An employee or administrator reports an asset issue.
2. A maintenance record is created.
3. Maintenance status is updated.
4. Repair cost and resolution are recorded.
5. Completed repairs are reflected in maintenance records.

## Project Structure

```text
AssetTrack/
├── src/
│   └── main/
│       ├── java/
│       │   └── application source code
│       └── resources/
│           └── application.properties
├── frontend/
│   ├── src/
│   └── public/
├── screenshots/
├── pom.xml
└── README.md
```

*Adjust directory names if your actual repository uses a different frontend or package structure.*

## Local Installation

### Prerequisites
- Java 21
- Maven
- Node.js and npm
- TiDB Cloud or a MySQL-compatible database

### Backend Configuration

Configure these environment variables:

```properties
DB_URL=your_database_url
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
```

Run the backend:

```bash
mvn spring-boot:run
```

### Frontend Configuration

Navigate to the React frontend directory:

```bash
npm install
npm run dev
```

Configure the frontend API base URL to point to your local backend.

## Deployment

AssetTrack is deployed on Render.

- React frontend.
- Spring Boot backend.
- TiDB Cloud relational database.

Database credentials and sensitive configuration values are maintained through environment variables.

## Future Enhancements
- Asset depreciation tracking.
- Automated warranty notifications.
- Advanced maintenance analytics.
- Asset utilization reports.
- Exportable inventory reports.

## Author

**Pranav Sanjay Kharage**

B.E. Computer Engineering | Java Full-Stack Developer

- GitHub: [https://github.com/Pranavkharage](https://github.com/Pranavkharage)
- LinkedIn: [https://linkedin.com/in/pranav-kharage-824354258/](https://linkedin.com/in/pranav-kharage-824354258/)
