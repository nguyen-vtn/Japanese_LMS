# Japanese Learning Management System (Japanese LMS)

A web-based Learning Management System built with **Spring Boot** and **Microsoft SQL Server**, designed to streamline online Japanese language education. The platform supports three distinct user roles (**Admin**, **Instructor**, and **Student**) with end-to-end course delivery, lesson tracking, assignment submission, and automated/manual grading workflows.

---

## Key Features

### 1. Authentication & Role-Based Access Control (RBAC)
* Secure user registration, login, and password management powered by **Spring Security** and CSRF protection.
* Role-based routing and dashboard views tailored for **Admin**, **Instructor**, and **Student**.
* Profile management with customizable user details.

### 2. Student Portal
* **Course Discovery & Enrollment:** Browse available Japanese courses (grouped by proficiency levels), view course details, and enroll in classes.
* **Structured Learning:** Access courses organized into sections and lessons, view/download learning materials, and track lesson completion progress.
* **Assignments & Grading:** View upcoming assignments, submit coursework files online, and track grades along with instructor feedback.

### 3. Instructor Portal
* **Course & Curriculum Management:** Create and manage courses (including cover image uploads), organize content into sections/lessons, and attach learning materials.
* **Assignment & Assessment:** Create course assignments, review student submissions, and grade coursework with detailed feedback.
* **Instructor Dashboard:** Monitor active courses, student enrollments, and assessment statistics.

### 4. Administrator Portal
* **User & Account Management:** Create, update, and manage system accounts and role assignments.
* **Registration & System Oversight:** Review and approve user registrations, and monitor overall platform activity via the Admin Dashboard.

---

## Tech Stack

* **Backend:** Java, Spring Boot, Spring MVC, Spring Data JPA (Hibernate), Spring Security
* **Frontend:** Thymeleaf, HTML5, CSS3, JavaScript
* **Database:** Microsoft SQL Server
* **Build & Dependency Management:** Maven (with Maven Wrapper)
* **Version Control:** Git & GitHub

---

## Project Architecture

The codebase follows a modular, layered architecture (**Controller → Service → Repository → Entity**) separated by business domains:

```text
src/main/java/com/japaneselms/
├── account/        # Authentication, registration, user profiles, and role dashboards
├── assignment/     # Assignment creation, file storage, and student submissions
├── common/         # Global exception handling, pagination utilities, and CSRF advice
├── config/         # Spring Security configuration, password encoding, and admin seeding
├── course/         # Course catalog, enrollment logic, and instructor course management
├── entity/         # JPA entities (User, Course, CourseSection, Lesson, Assignment, Submission, etc.)
├── grading/        # Grading workflows, score calculation, and assessment results
├── learning/       # Lesson delivery, learning materials, and completion tracking
├── repository/     # Spring Data JPA repositories
└── util/           # Security and helper utilities
```

---

## Getting Started

### Prerequisites
* **JDK 17** (or compatible Java version configured in `pom.xml`)
* **Microsoft SQL Server**
* **Maven** (or use the included `./mvnw` wrapper)

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nguyen-vtn/Japanese_LMS.git
   cd Japanese_LMS
   ```

2. **Configure the Database:**
   * Create a new database in Microsoft SQL Server (e.g., `JapaneseLMS`).
   * Open `src/main/resources/application.properties` and update your database connection credentials:
     ```properties
     spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=JapaneseLMS;encrypt=true;trustServerCertificate=true
     spring.datasource.username=your_sql_username
     spring.datasource.password=your_sql_password
     ```

3. **Run the Application:**
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows, run `mvnw.cmd spring-boot:run`)*

4. **Access the Web App:**
   Open your browser and navigate to `http://localhost:8080`.

---

## Contributors
Developed collaboratively as a team software engineering project (HSF302 - FPT University).
