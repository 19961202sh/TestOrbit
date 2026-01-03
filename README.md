
---

# TestOrbit – Online Examination Management System

## 📘 Project Summary
**TestOrbit** is a Java-based web application designed to manage online examinations efficiently. It allows administrators or lecturers to create and manage exams, questions, and student results through a simple JSP-based interface powered by Java Servlets. The system uses a relational database to securely store exam data and results.

This project is suitable for academic use and demonstrates core concepts of Java web development using **JSP, Servlets, and JDBC**.

---

## ✨ Features
- Admin / Lecturer login
- Create, update, and delete exams
- Add and manage question banks
- Schedule examinations
- Insert and update student results
- View exam and result dashboards
- JSP-based user interface with servlet controllers

---

## 🛠️ Tech Stack
- Java (JSP & Servlets)
- JDBC
- MySQL (or any relational database)
- Apache Tomcat
- HTML / CSS

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites
- JDK 8 or higher  
- Apache Tomcat (version 9 recommended)  
- MySQL Server  
- IDE (Eclipse or IntelliJ IDEA recommended)

---

### 2️⃣ Database Setup
1. Create the database:
   ```sql
   CREATE DATABASE online_examination_management;


2. Update database credentials in:

   ```
   DatabaseConnection.java
   ```

3. Create the required tables
   *(if an SQL schema file is not provided)*

---

### 3️⃣ Run the Project

#### ✅ Option A: Using an IDE (Recommended)

1. Import the project as a **Dynamic Web Project**
2. Configure **Apache Tomcat** in the IDE
3. Run the project on the server
4. Open in browser:

   ```
   http://localhost:8080/TestOrbit/
   ```

#### ✅ Option B: Using Tomcat (WAR Deployment)

1. Package the project as a `.war` file
2. Copy it to:

   ```
   <Tomcat>/webapps/
   ```
3. Start Tomcat
4. Open the application in your browser

---

## 📁 Project Structure (Overview)

```
src/
 └── controller/        → Servlet classes
webapp/
 ├── JSP pages          → UI views
 └── WEB-INF/
     └── lib/           → JDBC & external libraries
```

---

## 📝 Notes

* Ensure the database server is running before starting the application
* JDBC driver must be added to `WEB-INF/lib`
* This project does not use Maven or Gradle

---

## 📌 Future Improvements

* Add role-based authentication
* Improve UI / UX
* Add Maven or Gradle support
* Provide SQL schema file

---



