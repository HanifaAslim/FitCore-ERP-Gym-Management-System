# FitCore ERP — Gym Management System
## Comprehensive Requirements & Software Engineering Project Report

---

## 1. INTRODUCTION

FitCore ERP is a comprehensive, multi-role Gym and Fitness Center Management ERP system designed to streamline fitness facility operations. The application automates core workflow processes including member registration, subscription renewal tracking, automated membership expiration warnings, trainer allocation, fitness class schedules, attendance monitoring, role-based dashboards, and managerial analytics reports.

The primary goal of FitCore ERP is to replace fragmented manual registers with a centralized, secure digital platform. By leveraging Role-Based Access Control (RBAC), administrative staff, fitness trainers, and registered gym members interact with tailored interfaces specific to their operational scope.

---

## 2. TECHNOLOGY STACK

The FitCore ERP platform is built using a modern full-stack web technology architecture optimized for performance, security, and developer productivity:

| Layer | Technology / Framework | Purpose & Role |
|---|---|---|
| **Backend Language** | PHP 8.3 (Vanilla Architecture) | Server-side routing, business logic, session security, CSRF protection |
| **Database Engine** | MySQL 8.4 (via Laragon) | Relational storage for users, members, trainers, classes, history logs |
| **Frontend Stack** | HTML5, Vanilla CSS3, JavaScript | Responsive dark-mode UI with custom glassmorphism design system |
| **Web Server** | Apache 2.4 (Laragon Virtual Host) | Virtual host routing (`http://gym.test`) and `.htaccess` clean rewrites |
| **Tooling & Testing** | Selenium & Python PIL | Automated browser testing, regression validation, and screenshot capture |

---

## 3. PAGE-BY-PAGE DESCRIPTION

Below is an in-depth breakdown of each module and page within the FitCore ERP web application:

### 1. Authentication & Login Portal (`01_login_page.png`)
Provides secure entry for all system roles (Admin, Staff, Trainer, Member) with custom FitCore ERP dark branding, password verification, and CSRF token validation.

### 2. Administrative Overview Dashboard (`02_admin_dashboard.png`)
Displays high-level KPI metrics including active members, total trainers, active classes, upcoming membership expirations, and quick navigation actions.

### 3. Member Directory & Status Tracking (`03_members_management.png`)
Lists all registered gym members with real-time membership status indicators (Active, Expiring Soon, Expired), join dates, and action shortcuts.

### 4. Member Registration Portal (`04_add_member.png`)
Form interface to onboard new members, assign plan durations (1 Month, 3 Months, 6 Months, 1 Year), set start dates, and log initial payments.

### 5. Fitness Trainers Directory (`05_trainers_management.png`)
Manages gym trainers, displaying specializations, assigned fitness classes, contact details, and status.

### 6. Trainer Onboarding Form (`06_add_trainer.png`)
Allows administrators to add new certified trainers, assign user credentials, specify fitness specializations, and input bio details.

### 7. Fitness Classes & Schedules (`07_classes_management.png`)
Overview of group fitness classes (e.g., CrossFit, Yoga, HIIT), assigned trainers, schedule times, capacity, and current enrolled member counts.

### 8. Member Attendance Module (`08_attendance_tracking.png`)
Logs daily gym check-ins and class participation, allowing staff to search members and record attendance timestamps.

### 9. Managerial Reports & Financial Analytics (`09_analytics_reports.png`)
Provides operational insights, revenue summaries by membership package, plan distribution metrics, and active vs. expired member breakdown.

### 10. Automated Expiry Notifications (`10_notifications_center.png`)
Alert center highlighting members whose subscriptions expire within 3 days, triggering automated renewal reminders.

### 11. Trainer Portal Dashboard (`11_trainer_dashboard.png`)
Tailored interface for fitness trainers to view their scheduled classes, enrolled member rosters, and daily training sessions.

### 12. Member Self-Service Dashboard (`12_member_dashboard.png`)
Personal portal for gym members to view active plan validity, remaining days, enrolled fitness classes, and notification alerts.

---

## 4. WHAT YOU LEARNED

Throughout the development of the FitCore ERP platform, several key technical and engineering skills were developed and reinforced:

- **Architecture & Routing:** Architecting clean single-entry-point (`index.php`) routing pattern without heavy frameworks, enforcing strict Separation of Concerns.
- **Role-Based Security:** Implementing granular Role-Based Access Control (RBAC) middleware for 4 distinct user roles (Admin, Staff, Trainer, Member).
- **Database Normalization:** Designing normalized relational MySQL schemas with foreign keys, relational integrity, and automated date logic for membership expiration.
- **Modern UX/UI Engineering:** Creating a high-end dark-mode visual interface with custom CSS design tokens, responsive CSS Grid layout, glassmorphism, and branded image logo assets.
- **Automated QA & DevOps:** Utilizing Python Selenium WebDriver for headless UI regression testing and automated document generation.

---

## 5. CHALLENGES FACED & SOLUTIONS

| Challenge Category | Problem Description | Implemented Solution |
|---|---|---|
| **Automated Expiration** | Membership statuses needed real-time updating without cron jobs. | Built an automated update helper `update_member_statuses()` executed on page load. |
| **Logo Dark Blending** | Initial logo had a solid white square box breaking the dark theme. | Designed a dark-mode transparent logo and processed PNG alpha transparency in Python. |
| **Laragon DNS Setup** | Domain `http://gym.test` wasn't resolving initially due to missing hosts entry. | Re-registered Apache virtual host rules in Laragon and updated Windows hosts DNS mappings. |

---

## 6. CONCLUSION

The FitCore ERP Gym Management System successfully fulfills all operational and functional requirements specified for modern fitness center software. By providing role-specific user experiences, automated membership tracking, class scheduling, and management reporting, the application significantly enhances operational efficiency.

The project demonstrates complete end-to-end software development competency—from requirements gathering, database architecture, backend security, and UI design to automated testing and documentation.
