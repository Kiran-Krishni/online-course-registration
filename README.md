# Online Course Registration System

A web application for registering students in external courses, built with PHP and MySQL.

## Features

**Student**
- Log in with registration number and password
- Enroll in a course after pincode verification
- View and print enrollment history
- Update profile, photo and password
- Read news

**Admin**
- Manage course intakes, durations, departments and courses
- Register and manage students
- View enrollment history and student login logs
- Publish news

## Technologies
PHP, MySQL, HTML, CSS, JavaScript, jQuery, Bootstrap

## Setup (XAMPP)
1. Download this repository and copy the `onlinecourse` folder into `htdocs`.
2. Start Apache and MySQL.
3. In phpMyAdmin, import `database/onlinecourse.sql` (it creates the `onlinecourse` database).
4. If your MySQL login is not `root` with an empty password, edit both
   `onlinecourse/includes/config.php` and `onlinecourse/admin/includes/config.php`.
5. Open `http://localhost/onlinecourse/`

## Demo logins (local testing only)

| Role | Username | Password | Pincode |
|---|---|---|---|
| Admin | `admin` | `Test@123` | - |
| Student | `DEMO001` | `Test@123` | `123456` |

## Note
This is a learning project. It is not ready for a live server: it needs prepared
statements, stronger password hashing and file upload checks.
