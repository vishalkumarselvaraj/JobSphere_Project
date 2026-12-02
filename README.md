 <div align="center">

# 💼 JobSphere

### Full Stack Job Portal and Recruitment Management System

A full-stack web application developed to connect employers and job seekers through a single platform. It allows users to create, manage, search, and explore job opportunities with an easy-to-use interface.

**Developed by Vishal Kumar S.**

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.1-6DB33F?style=for-the-badge&logo=spring)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss)

</div>

---

## 📌 Project Overview

JobSphere is a full-stack job portal designed to make job searching and job management easier. It provides a platform where job providers can publish job vacancies and job seekers can explore available opportunities.

The application allows users to search for jobs, filter opportunities based on location and job type, view detailed job information, and manage job postings.

The frontend is developed using React.js, while the backend is developed using Java Spring Boot. MongoDB is used to store and manage job-related information.

## ✨ Key Features

### 👨‍💼 Job Management
- Create and publish new job opportunities.
- Update existing job details.
- Delete job postings.
- Manage job information through structured forms.

### 👨‍💻 Job Search
- View all available job opportunities.
- Search jobs using keywords.
- Filter jobs based on location.
- Filter jobs based on job type.
- View detailed job descriptions.

### 🔎 Search Functionality
- Search jobs using job titles, company names, skills, and descriptions.
- Supports case-insensitive keyword searching.
- Retrieve matching job results from MongoDB.

### 🎨 User Interface
- Responsive and user-friendly design.
- Easy navigation between different pages.
- Organized job listings with detailed information.
- Modern interface using Tailwind CSS.

### 🧪 Demo Mode
- Supports demo mode using browser LocalStorage.
- Displays sample job listings without requiring a backend connection.
- Allows demonstration of basic job management operations.

---

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Frontend | React.js 19 |
| Styling | Tailwind CSS 4 |
| Build Tool | Vite 6 |
| Routing | React Router 7 |
| HTTP Client | Axios |
| Backend | Java 17 |
| Framework | Spring Boot 3.4.1 |
| Database | MongoDB |
| API | REST API |
| API Documentation | Swagger / OpenAPI |
| Version Control | Git & GitHub |

---

## 🏗️ System Architecture

The application follows a three-layer architecture.

```mermaid
flowchart TD
    A[User / Browser]
    B[Frontend - React.js]
    C[Backend - Java Spring Boot]
    D[REST API]
    E[MongoDB Database]

    A <--> B
    B <--> D
    D <--> C
    C <--> E
```

### Architecture Explanation

1. **Frontend:** React.js provides the user interface and handles user interactions.
2. **Backend:** Java Spring Boot processes requests and manages application logic.
3. **REST API:** Connects the frontend and backend for data communication.
4. **Database:** MongoDB stores and retrieves job-related information.

---

## 📂 Project Structure

```text
JobSphere/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/jobsphere/joblisting/
│   │   │   │   ├── controller/
│   │   │   │   │   └── PostController.java
│   │   │   │   │
│   │   │   │   ├── model/
│   │   │   │   │   └── Post.java
│   │   │   │   │
│   │   │   │   └── repository/
│   │   │   │       ├── PostRepository.java
│   │   │   │       ├── SearchRepository.java
│   │   │   │       └── SearchRepositoryImpl.java
│   │   │   │
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   │
│   │   └── test/
│   ├── pom.xml
│   └── mvnw.cmd
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   └── JobForm.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Feed.jsx
│   │   │   ├── Create.jsx
│   │   │   ├── Dashboard.js
│   │   │   └── JobDetails.jsx
│   │   │
│   │   ├── services/
│   │   │   └── jobService.js
│   │   │
│   │   └── data/
│   │       └── demoJobs.js
│   │
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java JDK 17
- Node.js and npm
- MongoDB Atlas account or a MongoDB connection URI
- Visual Studio Code or IntelliJ IDEA
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/JobSphere.git
```

Navigate to the project folder:

```bash
cd JobSphere
```

### 2. Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Set your MongoDB connection URI in PowerShell:

```powershell
$env:MONGODB_URI="YOUR_MONGODB_CONNECTION_STRING"
```

Run the Spring Boot application:

```powershell
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

The backend will run at:

```text
http://localhost:8080
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install the dependencies:

```bash
npm install
```

Configure the `.env` file:

```env
VITE_API_URL=http://localhost:8080
VITE_DEMO_MODE=false
```

Start the frontend:

```bash
npm run dev
```

The frontend will run at:

```text
http://localhost:5173
```

---

## 📚 REST API Endpoints

The backend provides REST APIs to manage job information.

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/allPosts` | Retrieve all job listings |
| GET | `/posts/{text}` | Search for jobs |
| POST | `/post` | Create a new job |
| PUT | `/post` | Update job details |
| DELETE | `/post/{id}` | Delete a job |

### API Documentation

Swagger UI is available when the backend is running:

```text
http://localhost:8080/swagger-ui/index.html
```

---

## 💡 Future Enhancements

- User registration and login authentication.
- Separate employer and job seeker dashboards.
- Online job application submission.
- Resume upload and management.
- Application tracking system.
- Email notifications for job opportunities.
- AI-based job recommendations.

---

## 🎯 Project Objective

The main objective of JobSphere is to simplify the job searching and recruitment process by providing an easy-to-use platform for managing job opportunities.

This project demonstrates full-stack development concepts, REST API integration, database management, and CRUD operations using modern web technologies.

---

## 👨‍💻 Developer

**Vishal Kumar S.**

B.Tech – Information Technology

**Project:** JobSphere – Full Stack Job Portal and Recruitment Management System

**Technologies:** React.js | Java | Spring Boot | MongoDB | Tailwind CSS

---

<div align="center">

### Built with ❤️ using Java Full Stack Technologies

</div>
