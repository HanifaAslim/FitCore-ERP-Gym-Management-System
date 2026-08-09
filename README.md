# 🏋️ FitCore ERP — Integrated Gym & Fitness Center Management System

![PHP Version](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php)
![Database](https://img.shields.io/badge/Database-MySQL%208.4-4479A1?style=for-the-badge&logo=mysql)
![Environment](https://img.shields.io/badge/Environment-Laragon%20%2F%20Apache-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-CSRF%20%2B%20RBAC%20%2B%20PDO-22C55E?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 📌 Executive Summary & Project Overview

**FitCore ERP** is a full-featured, multi-tenant enterprise resource planning (ERP) platform built for modern gyms, fitness centers, and health clubs. The system eliminates paper-based registers and fragmented spreadsheets by providing a centralized digital hub for managing **memberships, subscription renewals, automated expiration warnings, trainer allocations, class scheduling, attendance tracking, and executive analytics reports**.

Architected around **Role-Based Access Control (RBAC)**, FitCore ERP serves four distinct user personas:
1. 👑 **Administrators**: Full system authority, user provisioning, financial analytics, reports.
2. 💼 **Staff Members**: Member onboarding, subscription renewals, attendance check-ins.
3. 🏋️ **Fitness Trainers**: Class roster management, assigned member tracking, training schedules.
4. 🧘 **Gym Members**: Self-service portal to monitor membership validity, enrolled classes, and alerts.

---

## 🚀 Key Features (A to Z)

### 🔑 Authentication & Security
- **Role-Based Access Control (RBAC)**: Enforces role permissions per endpoint (`admin`, `staff`, `trainer`, `member`).
- **CSRF Token Protection**: All POST forms include cryptographic `csrf_token()` generation and `verify_csrf()` checks.
- **PDO Prepared Statements**: 100% SQL injection prevention across all data access helpers.
- **Session Isolation & Secure Logout**: Destroys active sessions securely with instant redirect guards.

### 💳 Membership & Renewal Engine
- **Flexible Plans**: Supports 1 Month, 3 Months, 6 Months, and 12 Months (Annual) packages.
- **Automated Expiry Calculation**: Calculates exact end dates based on package selection.
- **Real-Time Expiry Evaluator**: `update_member_statuses()` executes on initial page render to dynamically update member statuses:
  - 🟢 `Active`: Membership valid for more than 3 days.
  - 🟡 `Expiring Soon`: Valid for 3 days or fewer.
  - 🔴 `Expired`: End date reached or passed.
- **Membership History Audit Trail**: Tracks full registration and renewal history in `membership_history`.

### 📅 Class & Trainer Management
- **Class Schedules**: Group fitness classes (CrossFit, Yoga, HIIT, Pilates, Boxing) with capacity limits.
- **Trainer Allocation**: Assign certified trainers to specific fitness classes with start/end time slots.
- **Member Class Enrollment**: Direct member enrollment with class capacity limits and duplicate prevention.

### 📋 Attendance Tracking
- **Check-In System**: Search active members and log attendance timestamps for daily workouts and classes.
- **History Logs**: Real-time attendance list with member names, timestamps, and notes.

### 🔔 Automated Notifications
- **Automated Expiration Alerts**: System automatically generates notification items when a member's plan reaches 3 days or fewer before expiry.
- **Unread Badge Counters**: Real-time notification counters in top navigation bar.

### 📊 Financial & Managerial Analytics
- **Executive KPI Cards**: Active members count, total trainers, active classes count, and pending expiry alerts.
- **Revenue Analytics**: Package distribution breakdowns, total revenue estimates, active vs expired member ratios.

---

## 🏗️ Architecture & Technology Stack

```
+-----------------------------------------------------------------------+
|                            CLIENT BROWSER                             |
|          (Modern Responsive HTML5 + Vanilla CSS3 Dark Theme)          |
+-----------------------------------------------------------------------+
                                   |
                                   v  HTTP Requests (http://gym.test)
+-----------------------------------------------------------------------+
|                           APACHE WEB SERVER                           |
|                       (.htaccess Rewrite Engine)                      |
+-----------------------------------------------------------------------+
                                   |
                                   v  Routing & Dispatch
+-----------------------------------------------------------------------+
|                      SINGLE ENTRY POINT (index.php)                   |
+-----------------------------------------------------------------------+
       |                           |                           |
       v Helper Layer              v Auth Middleware           v Page Router
+-------------------+     +-------------------+     +-------------------+
|   includes/db.php |     | includes/auth.php |     |   pages/*.php     |
| includes/helpers  |     |   (RBAC Guards)   |     | (Controller Views)|
+-------------------+     +-------------------+     +-------------------+
                                   |
                                   v PDO Connection
+-----------------------------------------------------------------------+
|                          MYSQL 8.4 DATABASE                           |
|                         (Database: gym_erp)                           |
+-----------------------------------------------------------------------+
```

| Layer | Component | Description |
|---|---|---|
| **Backend** | Native PHP 8.3+ | Single entry point pattern (`index.php?page=...`), zero heavy framework dependencies |
| **Database** | MySQL 8.4 (InnoDB) | Relational schema with foreign key constraints and indexed queries |
| **Frontend** | HTML5 / CSS3 | Custom dark-mode design system with glassmorphism and CSS Grid layout |
| **Dev Server** | Laragon 6.0 | Local Apache virtual host setup (`http://gym.test`) |
| **QA / Automation** | Selenium + Python | Headless automated UI testing and `.docx` report generation |

---

## 🗄️ Database Architecture & Schema Details

Database Name: `gym_erp`

```
  +------------------+          +------------------------+
  |      users       | 1      1 |        members         |
  +------------------+----------+------------------------+
  | id (PK)          |          | id (PK)                |
  | name             |          | user_id (FK -> users)  |
  | email            |          | phone                  |
  | password         |          | plan_name              |
  | role             |          | start_date             |
  +------------------+          | expiry_date            |
           | 1                  | status                 |
           |                    +------------------------+
           | 1                               | 1
  +------------------+                       |
  |     trainers     |                       | *
  +------------------+          +------------------------+
  | id (PK)          |          |   membership_history   |
  | user_id (FK)     |          +------------------------+
  | specialization   |          | id (PK)                |
  +------------------+          | member_id (FK)         |
           | 1                  | plan_name              |
           |                    | start_date             |
           | *                  | expiry_date            |
  +------------------+          +------------------------+
  |   gym_classes    |
  +------------------+
  | id (PK)          |
  | name             |
  | trainer_id (FK)  |
  | schedule_time    |
  | max_capacity     |
  +------------------+
```

### Table Definitions:

1. **`users`**: System user credentials & roles (`admin`, `staff`, `trainer`, `member`).
2. **`members`**: Member profile information, assigned plan, start/expiry dates, and status (`active`, `expiring_soon`, `expired`).
3. **`membership_history`**: Audit trail of every plan activation, renewal, and status update.
4. **`trainers`**: Instructor profiles linked to user accounts with fitness specializations and phone numbers.
5. **`gym_classes`**: Group fitness schedules assigned to trainers with capacity constraints.
6. **`class_members`**: Pivot table tracking member enrollments in specific gym classes.
7. **`attendance`**: Daily check-in timestamps and attendance notes.
8. **`notifications`**: Automated and administrative system alerts.

---

## 📁 Directory & File Structure

```
c:\laragon\www\gym\
├── .htaccess                   # Apache clean URL rewrite rules
├── config.php                  # Database credentials & app constants
├── database.sql                # Complete MySQL schema & initial seed data
├── index.php                   # Single entry point application router
├── install.php                 # Interactive one-click database installer
├── capture_all_pages.py        # Automated Selenium screenshot capture script
├── build_report_docx.py        # Automated python-docx report generator
├── FitCore_ERP_Project_Report.docx # Word submission report document
├── README_REPORT.md            # Assignment report markdown file
├── README.md                   # Complete A-Z project documentation
├── assets/
│   └── css/
│       └── style.css           # Complete dark-mode CSS design system
├── img/
│   └── logo.png                # High-res transparent FitCore ERP dark logo
├── includes/
│   ├── auth.php                # Authentication helper functions & RBAC guards
│   ├── db.php                  # PDO database connection handler
│   └── helpers.php             # Input sanitizer, CSRF, flash messaging, status helpers
├── pages/                      # Page Controller Views
│   ├── attendance.php          # Member attendance check-in module
│   ├── classes.php             # Fitness classes directory
│   ├── classes-add.php         # Create new fitness class
│   ├── classes-edit.php        # Edit fitness class schedule
│   ├── classes-enroll.php      # Member class enrollment
│   ├── dashboard.php           # Role-aware dynamic dashboard
│   ├── login.php               # Login portal with logo branding
│   ├── logout.php              # Session destruction controller
│   ├── member-classes.php      # Member enrolled classes view
│   ├── members.php             # Member management directory
│   ├── members-add.php         # Register new member
│   ├── members-edit.php        # Update member profile
│   ├── members-renew.php       # Subscription renewal portal
│   ├── members-view.php        # Detailed member summary card
│   ├── notifications.php       # Notifications management
│   ├── reports.php             # Executive analytics & financial report
│   ├── trainer-classes.php     # Trainer assigned classes view
│   ├── trainers.php            # Trainer directory
│   ├── trainers-add.php        # Register new trainer
│   ├── trainers-edit.php       # Edit trainer profile
│   └── users.php               # System user management
├── views/
    └── layout/
        ├── footer.php          # HTML layout footer
        ├── header.php          # HTML head, sidebar navigation, user badge
        └── nav.php             # Role-filtered navigation links
```

---

## 🛠️ Complete Installation & Setup Guide (A to Z)

### Prerequisites:
- **Laragon** (or XAMPP / WAMP with PHP 8.1+ and MySQL 8.0+)
- **Python 3.10+** (Optional, for automated QA scripts)

---

### Option 1: Quick Install via Laragon (Recommended)

1. **Place Project Directory**:
   Copy the `gym` folder into your Laragon `www` directory:
   ```
   C:\laragon\www\gym
   ```

2. **Database Import**:
   Open MySQL (via HeidiSQL or phpMyAdmin) and create database `gym_erp`:
   ```sql
   CREATE DATABASE IF NOT EXISTS gym_erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
   Import `C:\laragon\www\gym\database.sql`.

   *(Alternatively, visit `http://localhost/gym/install.php` in your browser to run the auto-installer!)*

3. **Virtual Host & Hostname Setup**:
   - Right-click Laragon tray icon -> **Apache -> Reload** (Laragon automatically creates `gym.test`).
   - Open browser and navigate to:
     - **`http://gym.test`**  OR  **`http://localhost/gym`**

---

### Option 2: Command Line Setup (Built-in PHP Server)

If running without Laragon, start the PHP dev server:
```bash
cd c:\laragon\www\gym
php -S 127.0.0.1:8000
```
Then visit **`http://127.0.0.1:8000`** in your browser.

---

## 🔐 Default Demo Accounts

All accounts use password: **`password`**

| Role | Email Credential | Access Level | Primary Dashboard Views |
|---|---|---|---|
| 👑 **Admin** | `admin@gym.com` | Full Control | Full KPI Dashboard, All Modules, Financial Reports |
| 💼 **Staff** | `staff@gym.com` | Manager | Member Onboarding, Subscription Renewals, Attendance |
| 🏋️ **Trainer** | `trainer@gym.com` | Instructor | Assigned Classes Roster, Member Attendance |
| 🧘 **Member** | `member@gym.com` | Self-Service | Membership Expiry Status, Class Enrollments |

---

## 🧪 Automated QA & Report Generation

This project includes automated testing and document builder scripts using Selenium WebDriver:

```bash
# 1. Install Python requirements
pip install selenium python-docx pillow requests

# 2. Run automated screenshot capture across all 12 pages
python capture_all_pages.py

# 3. Generate Word submission report (.docx)
python build_report_docx.py
```

Generated Output:
- `FitCore_ERP_Project_Report.docx` (Complete formatted submission report)
- `screenshots/*.png` (12 automated high-res screenshots)

---

## 🐞 Troubleshooting & FAQs

#### Q1: `http://gym.test` displays `DNS_PROBE_FINISHED_NXDOMAIN`
> **Fix**: Open Notepad as Administrator -> edit `C:\Windows\System32\drivers\etc\hosts` -> add line:
> ```
> 127.0.0.1    gym.test
> ```
> Or access via `http://localhost/gym`.

#### Q2: Database connection error
> **Fix**: Verify database credentials in `config.php`:
> ```php
> define('DB_HOST', 'localhost');
> define('DB_NAME', 'gym_erp');
> define('DB_USER', 'root');
> define('DB_PASS', '');
> ```

#### Q3: How do membership status updates work?
> **Fix**: `update_member_statuses()` is executed automatically on page initialization inside `includes/helpers.php`. No cron configuration required!

---

## 📜 License & Credits

Designed and developed for **FitCore ERP — Gym Management System**.
Built using PHP 8.3, MySQL 8.4, and custom Vanilla CSS.
License: MIT Open Source.
