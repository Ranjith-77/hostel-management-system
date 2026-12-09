# Hostel Management System

A full-stack Hostel Management System built with Java Spring Boot and React.

## Tech Stack
- **Backend**: Java 17, Spring Boot 3.2, Spring Data JPA, Spring Security (JWT), MySQL.
- **Frontend**: React (Vite), Bootstrap 5, Axios.
- **Database**: MySQL.

## Prerequisites
- Java 17+
- Maven
- Node.js & npm
- MySQL Server

## Setup Instructions

### Backend
1. Navigate to `HostelManagementSystem` folder.
2. Update `src/main/resources/application.properties` with your MySQL credentials.
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```
   The backend will start on `http://localhost:8080`.

### Frontend
1. Navigate to `hostel-frontend` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   The frontend will start on `http://localhost:5173`.

## Features
- **Admin**: Manage rooms, students, allocations, complaints, and view dashboards.
- **Student**: Register, login, view profile, raise complaints, log entry/exit.
- **Room Allocation**: Automated greedy algorithm to assign rooms based on availability and preferences.

## Default Login
- Register a new student via the "Register" link on the login page.
- To create an Admin, you may need to manually insert a record into the `users` table with `role = 'ADMIN'` or modify the registration code temporarily.
