# YinYang Wushu Sanda and Taichi Center Management System

A web-based management application for the administration of a Wushu Sanda and Taichi training center. The system provides role-based access for administrators, instructors, and students, with modules for managing student and instructor records, classes, attendance, memberships, payments, progress, notices, and reports.

> **Academic Project:** Bachelor of Information and Communication Technology and Embedded Systems (BICTE)

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [User Roles](#user-roles)
- [Main Features](#main-features)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Database Setup](#database-setup)
- [Email Configuration for Password Reset](#email-configuration-for-password-reset)
- [Login](#login)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributors](#contributors)
- [License](#license)

## Project Overview

The YinYang Wushu Sanda and Taichi Center Management System is designed to support the day-to-day administrative activities of a martial arts training center. It centralizes information that may otherwise be maintained in separate paper records or spreadsheets. Access to system pages and operations is organized according to user roles.

The application is implemented using Core PHP and MySQL. It uses a browser-based interface and can be run locally with a PHP development environment such as XAMPP.

## Objectives

- Maintain organized records of students and instructors.
- Manage classes, schedules, and student class participation.
- Record and review student attendance.
- Manage membership plans, student memberships, and payment records.
- Record student progress and instructor feedback.
- Maintain notices and announcements.
- Provide dashboard information and reports to support administration.
- Restrict access to system functions according to user roles.

## User Roles

| Role | General access |
|---|---|
| **Admin** | Administrative dashboard and management functions, including user-related records, classes, attendance, memberships, payments, expenses, inventory, notices, reports, and settings. |
| **Instructor** | Instructor dashboard and relevant teaching functions, including attendance and student progress. |
| **Student** | Personal information and student-facing information made available by the system, such as attendance, membership, progress, and notices. |

The exact pages and actions available to each account are controlled by the application's role checks.

## Main Features

### Authentication and Accounts

- Login for Admin, Instructor, and Student roles.
- Session-based authentication and role-based page access.
- Password reset workflow using an email verification OTP.
- User profile access.

### Administration

- Dashboard with summary information.
- Student and instructor record management.
- Class and schedule management.
- Attendance management and attendance analytics.
- Membership plan and student membership management.
- Payment and fee record management.
- Expense and inventory records.
- Notice and announcement management.
- Student progress and grade-related records.
- Reports and system settings.

> Features listed here correspond to modules and files present in the supplied project. Availability of individual actions depends on the logged-in role and the current implementation.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Core PHP |
| Database | MySQL |
| Database access | MySQLi |
| Frontend | HTML5, CSS3, JavaScript |
| UI framework | Bootstrap 5 (used by the interface) |
| Charts | Chart.js (where included by the interface) |
| Icons | Font Awesome (where included by the interface) |
| Email library | PHPMailer |
| Dependency management | Composer |
| Local development environment | XAMPP (Apache and MySQL) |

## System Requirements

- Windows, Linux, or macOS.
- XAMPP or another compatible environment with Apache, PHP, and MySQL/MariaDB.
- PHP 8 or a compatible PHP 8.x release.
- PHP extensions required by the application, including `mysqli` and `openssl` for database and email functionality.
- Composer, for installing PHP dependencies.
- A modern web browser.

## Project Structure

```text
YinYang Wushu Sanda/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   │   └── gym.png
│   └── js/
│       └── main.js
├── config/
│   ├── config.php
│   ├── mail.example.php
│   └── mail.php                 # Local SMTP settings; keep private
├── database/
│   ├── migrations/
│   │   └── 20261120_password_reset_otp.sql
│   └── yinyang_center.sql
├── includes/
│   ├── db.php
│   ├── footer.php
│   ├── header.php
│   ├── mailer.php
│   ├── password_reset.php
│   ├── session_check.php
│   └── sidebar.php
├── vendor/                      # Composer dependencies, if installed
├── views/
│   ├── attendance.php
│   ├── attendance_analytics.php
│   ├── belts.php
│   ├── classes.php
│   ├── dashboard.php
│   ├── expenses.php
│   ├── instructors.php
│   ├── inventory.php
│   ├── logout.php
│   ├── membership.php
│   ├── membership_plans.php
│   ├── notices.php
│   ├── payments.php
│   ├── profile.php
│   ├── progress.php
│   ├── reports.php
│   ├── settings.php
│   ├── students.php
│   ├── student_grades.php
│   └── student_memberships.php
├── backup_db.php
├── composer.json
├── composer.lock
├── forgot-password.php
├── index.php
├── landing.php
├── login.php
├── verify-otp.php
└── README.md
```

Some folders (such as `controllers/`, `models/`, `reports/`, and `uploads/`) may be present for organization or runtime use even if they do not currently contain tracked files.

## Installation and Setup

The following steps describe a local setup using XAMPP on Windows.

### 1. Install and start XAMPP

1. Install XAMPP.
2. Open the XAMPP Control Panel.
3. Start **Apache** and **MySQL**.

### 2. Copy the project

1. Extract the project ZIP file.
2. Copy the `YinYang Wushu Sanda` folder into the XAMPP `htdocs` directory. For example:

   ```text
   C:\xampp\htdocs\YinYang Wushu Sanda
   ```

### 3. Configure the database connection

Open `config/config.php` and check the database settings. The supplied local defaults are:

```php
define('DB_HOST', 'localhost:3306');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'yinyang_center');
```

Change these values if your local MySQL configuration is different. Do not use development credentials on a public or production server.

### 4. Install PHP dependencies

Open Command Prompt or a terminal in the project directory and run:

```bash
composer install
```

This installs the PHPMailer dependency defined in `composer.json`.

### 5. Open the application

Visit the following URL in your browser:

```text
http://localhost/YinYang%20Wushu%20Sanda/
```

The application uses `includes/db.php` to create the database and required tables when the application initializes, subject to the MySQL account having permission to create databases and tables. You can also import the supplied SQL file manually as described below.

## Database Setup

### Option A: Automatic database initialization

1. Confirm that MySQL is running.
2. Check the database credentials in `config/config.php`.
3. Open the application in your browser.
4. The database initialization code in `includes/db.php` attempts to create the database and tables if they do not already exist.

### Option B: Import the SQL file using phpMyAdmin

1. Open `http://localhost/phpmyadmin/`.
2. Select **Import**.
3. Choose `database/yinyang_center.sql`.
4. Click **Import** or **Go** to execute the SQL file.
5. Confirm that the `yinyang_center` database and its tables have been created.
6. Reload the application.

The project also includes a migration for password-reset OTP fields:

```text
database/migrations/20261120_password_reset_otp.sql
```

For an existing database that predates this OTP feature, apply the migration once if those fields are not already present. Do not run a migration repeatedly without checking the current schema.

## Email Configuration for Password Reset

The password-reset process uses PHPMailer and an SMTP account to send a verification code.

1. Copy `config/mail.example.php` to `config/mail.php`.
2. Open `config/mail.php` and enter the SMTP details for your email provider.
3. Keep the real SMTP username and password private. Do not commit `config/mail.php` or publish credentials in screenshots or documentation.
4. Ensure the PHP `openssl` extension is enabled and the SMTP server/port settings are correct.
5. If using an existing database, confirm that the OTP migration has been applied.

Example configuration format:

```php
return [
    'SMTP_HOST' => 'smtp.example.com',
    'SMTP_PORT' => 587,
    'SMTP_USER' => 'your-smtp-username',
    'SMTP_PASS' => 'your-smtp-password',
    'MAIL_FROM' => 'noreply@example.com',
];
```

Use the values supplied by your email provider. The example values above are placeholders, not working credentials.

## Login

The database initialization code contains a default administrator account setup with the following development credentials:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin123` |

**Important:** These are default development credentials. Change the password immediately after the first successful login. Do not keep default credentials on a deployed system. If the account does not work, check whether the database initialization has completed and whether the administrator account already exists with a different password.

## Security Notes

- Use strong, unique passwords and change the default administrator password.
- Do not publish database or SMTP passwords.
- Keep `config/mail.php` out of version control.
- Use a least-privilege MySQL account outside local development instead of the default XAMPP root account.
- Disable public error display on a production server.
- Use HTTPS when deploying the application on a public server.
- Restrict access to backup files, debug utilities, and uploaded files.
- Review role permissions before deploying or adding new modules.

## Troubleshooting

| Problem | What to check |
|---|---|
| Apache does not start | Check whether another application is using the configured web-server port. |
| MySQL does not start | Check the MySQL service and port configuration in XAMPP. |
| Database connection error | Verify `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME` in `config/config.php`. |
| Database or tables are missing | Confirm that MySQL is running and that the database user can create databases and tables; alternatively import the SQL file through phpMyAdmin. |
| Password-reset email is not received | Check `config/mail.php`, SMTP credentials, port, TLS/SSL settings, `openssl`, and spam/junk folders. |
| Composer dependency error | Confirm Composer is installed and run `composer install` from the project directory. |

## Future Enhancements

Possible future improvements include:

- More detailed attendance and membership analytics.
- Improved mobile and tablet usability.
- Additional report export formats.
- Stronger deployment configuration and automated testing.
- Additional notification and communication options.

These are suggestions for future development and should not be interpreted as features already implemented.

## Contributors

**Project:** YinYang Wushu Sanda and Taichi Center Management System  
**Program:** Bachelor of Information and Communication Technology and Embedded Systems (BICTE)  
**Institution:** Jana Bhawana Campus, Lalitpur, Tribhuvan University  
**Project contributors:** Add the names of all project members here.

## License

No separate open-source license is included in the supplied project files. Unless a license is added, the project should be treated as an academic project and reused or redistributed only with the project owner's permission.
