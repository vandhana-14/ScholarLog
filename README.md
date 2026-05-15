# Student Attendance Management System

A comprehensive web-based application designed to manage student information and daily attendance tracking. Built with Flask and PostgreSQL.

## Features

- **Student Management**: Add, view, update, and delete student records.
- **Attendance Tracking**: Simple check-in and check-out functionality for students.
- **Filtering & Search**: Efficiently search students and filter attendance records by date.
- **Bulk Actions**: Easily toggle status (Active/Inactive) or delete multiple records in bulk.
- **Document Support**: Upload and store student-related documents (resumes, etc.).

---

## User Interface Highlights

### Dashboard
Overview of attendance records.
![Home Page](image/Home.png)

### Student Entry Form
Register new students in the system.
![Student Entry Form](image/Student%20Entry%20Form.png)

### Student Management
View and manage the list of registered students.
![View Students](image/Student%20Details.png)

### Attendance Entry
Mark daily attendance for students.
![Attendance Entry](image/Attendance%20Entry.png)

---

## Technical Stack

- **Backend**: Python, Flask
- **Database**: PostgreSQL
- **Frontend**: HTML, CSS, JavaScript

---

## Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**:
   Create a `.env` file based on `.env.example` and populate it with your database credentials and `FLASK_SECRET_KEY`.

4. **Initialize Database**:
   Run the SQL scripts provided in `schema.sql` on your PostgreSQL instance.

5. **Run the Application**:
   ```bash
   python app.py
   ```

---

## License

This project is licensed under the MIT License.
