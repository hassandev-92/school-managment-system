# Student Management System (SMS)

## Project Overview

Student Management System (SMS) is a full-stack, web-based application designed to manage student attendance, courses, and teacher records. The system aims to reduce manual record keeping and provide a simple interface for organizing academic information.

This project is being developed as part of the Programming Fundamentals (PF) lab course.

**Project status:** In development. The features below describe the planned project scope.

## Academic Information

| Field | Details |
| --- | --- |
| University | Sir Syed University of Engineering & Technology (SSUET) |
| Department | Software Engineering |
| Course | SWE102L – Programming Fundamentals |
| Semester / Section | 1st / E |
| Batch | 2026F |
| Project Type | Full-Stack Web Application |

## Project Objectives

- Reduce manual attendance and academic record keeping.
- Store and organize academic records in one system.
- Calculate student attendance percentages automatically.
- Identify students with attendance below 75%.
- Manage course information and teacher assignments.
- Apply programming fundamentals to a real-world problem.

## Main Features / Modules

### 1. Attendance Management System

This module manages student attendance records.

- Enter student names and roll numbers.
- Select a course and attendance date.
- Mark students as Present or Absent.
- View previous attendance records.
- Calculate attendance percentages automatically.
- Highlight students with attendance below 75%.

Attendance percentage is calculated using:

```text
Attendance Percentage = (Classes Attended / Total Recorded Classes) × 100
```

If no classes have been recorded, the percentage is shown as N/A rather than dividing by zero.

### 2. Course Management System

This module manages academic courses and their details.

- Add new courses with course names and course codes.
- View the list of available courses.
- Update existing course information.
- Delete courses when appropriate.
- Assign teachers to courses.

### 3. Teacher Management System

This module maintains teacher records and course assignments.

- Add teachers with their names and unique teacher IDs.
- View teacher records.
- Update teacher information.
- Delete teacher records when appropriate.
- View courses assigned to each teacher.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| React.js | Frontend and user interface |
| JavaScript | Frontend logic |
| HTML / CSS | Page structure and styling |
| Python | Backend and application logic |
| MongoDB | Database and record storage |
| Visual Studio Code | Code editor |
| Git / GitHub | Version control and team collaboration |

Flask is a proposed Python backend framework for connecting the React frontend to the backend through an API. The final backend framework will be documented when confirmed.

## System Architecture

```text
React.js Frontend
        |
        | HTTP / API Requests
        v
Python Backend
        |
        | Database Operations
        v
MongoDB Database
```

The frontend displays forms, tables, and records. The Python backend processes requests, validates data, calculates attendance, and communicates with MongoDB. MongoDB stores the academic records.

## Proposed Application Workflow

```text
Main Dashboard
    |-- Attendance Management
    |   |-- Mark Attendance
    |   |-- View Attendance Records
    |   |-- Attendance Percentage
    |
    |-- Course Management
    |   |-- Add / View / Update / Delete Courses
    |   |-- Assign Teacher
    |
    |-- Teacher Management
        |-- Add / View / Update / Delete Teachers
        |-- View Assigned Courses
```

## Proposed Database Design

| Collection | Example Fields |
| --- | --- |
| students | roll_number, name |
| teachers | teacher_id, name |
| courses | course_code, course_name, teacher_id |
| attendance | roll_number, course_code, date, status |

Student records support the attendance module and are not a separate main module. Roll numbers, teacher IDs, and course codes should be unique in their respective collections. Attendance records should not be duplicated for the same student, course, and class session. If multiple sessions occur on the same date, a session identifier can be added.

## Programming Fundamentals Concepts

The project will apply Python programming concepts such as:

- Variables and data types for storing information.
- Operators for attendance calculations.
- Conditional statements for validation and attendance warnings.
- Boolean expressions for checking conditions.
- Loops for processing multiple records.
- Functions for organizing reusable backend logic.
- Lists and dictionaries for handling structured data.

## Proposed Folder Structure

```text
student-management-system/
|-- frontend/          # React application
|-- backend/           # Python application and API
|-- README.md          # Project documentation
|-- .gitignore         # Files excluded from Git
```

The actual folder structure may change during development.

## Installation and Setup

### Requirements

- Python 3
- Node.js and npm
- MongoDB (local installation or MongoDB Atlas)
- Git
- Visual Studio Code or another code editor

### General Setup

1. Clone the team's GitHub repository and open the project folder.
2. Install the frontend dependencies using npm once the frontend package configuration is available.
3. Create a Python virtual environment and install the backend dependencies once the requirements file is available.
4. Configure the MongoDB connection using environment variables. Do not commit database credentials to GitHub.
5. Start the Python backend server and the React development server using the commands defined by the project.
6. Open the frontend in a web browser.

Exact installation commands, environment variable names, and server URLs will be added after the application is configured and tested.

## Group Members

| S.No. | Student Name | Role |
| --- | --- | --- |
| 1 | Hassan | Group Leader |
| 2 | To be added | Member |
| 3 | To be added | Member |
| 4 | To be added | Member |

## Expected Outcome

The completed Student Management System will provide a simple and organized platform for managing student attendance, courses, and teachers. It will demonstrate the practical use of Python programming fundamentals, web development, and database management in an academic environment.

---

Developed as a Programming Fundamentals Lab Project – SSUET, Batch 2026F.
