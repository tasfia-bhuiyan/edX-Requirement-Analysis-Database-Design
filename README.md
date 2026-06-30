# edX Learning Management System

# **What is edX?**

**edX** is an online learning platform that offers a wide range of courses, professional programs, and certifications from leading universities and organizations around the world. It enables learners to study remotely through video lessons, quizzes, assignments, and interactive learning activities, providing a flexible and accessible way to develop new knowledge and skills.

# REQUIREMENT ANALYSIS

#### **1. Who are The Users**

- **Super Admin**
    - Full platform control
    - Manage permissions and settings
    - Manage institution partnerships
    - Access financial reports
    - Ensure compliance and security
- **Admin**
    - Manage users and courses
    - Moderate content
    - Process financial aid and refunds
    - Monitor platform analytics
- **Instructor**
    - Create and manage courses
    - Upload videos and learning materials
    - Create quizzes and assignments
    - Monitor learner performance
- **Student**
    - Register and manage account
    - Enroll in courses
    - Access learning materials
    - Complete assessments
    - Earn certificates
    - Track learning progress
- **Partner Institution**
    - Publish courses and programs
    - Manage institution profile
    - Monitor enrollment and performance
    - Issue verified credentials
- **Guest Visitor**
    - Browse course catalog
    - Search courses and programs
    - View course details
    - Watch preview videos

**2. Functional Requirements**

- **Authentication System**
    - User Registration
    - User Login
    - Logout
    - Email Verification
    - Password Recovery
    - Two-Factor Authentication
    - Social Login (Google, Facebook)
- **RBAC**
    - Role management
    - Permission management
- **Course System**
    - Create course
    - Edit course
    - Publish/Unpublish course
    - Course scheduling
    - Free vs paid certificate
- **Assignment System**
    - Upload assignment
    - Grade assigment
- **Course Discovery System**
    - Search Courses
    - Filter Courses
    - Browse Categories
    - Personalized Recommendations
    - View Course Details
- **Enrollment System**
    - Free Audit Enrollment
    - Verified Certificate Enrollment
    - Program Enrollment
    - Enrollment Tracking
    - Enrollment History
- **Learning Management System**
    - Video Lecture Streaming
    - Reading Materials
    - Downloadable Resources
    - Progress Tracking
    - Resume Learning
- **Assessment System**
    - Multiple Choice Questions (MCQ)
    - Timed Assessments
    - Open Response Assessments
    - Peer-Reviewed Assignments
    - Assignment Submission
    - Auto Grading
- **Grading System**
    - Grade Calculation
    - Grade Breakdown
    - Grade Feedback
    - Grade Export
- **Certification System**
    - Certificate Generation
    - Certificate Download
    - Certificate Verification
    - Credential Sharing
- **Program Management**
    - Professional Certificates
    - MicroMasters Programs
    - Degree Programs
    - Executive Education Programs
- **Payment System**
    - Course Purchase
    - Subscription Management
    - Financial Aid Application
    - Refund Processing
    - Invoice Generation
- **Communication System**
    - Course Announcements
    - Discussion Forums
    - Email Notifications
    - Assignment Reminders
- **Analytics & Reporting**
    - Learner Progress Reports
    - Course Analytics
    - Enrollment Analytics
    - Performance Reports

**3. Non-Functional Requirements**

- **Performance**
    - Fast page loading
    - Efficient course search
    - Smooth video streaming
    - Support millions of learners
- **Security**
    - Password Hashing
    - Secure Authentication
    - Data Encryption
    - CSRF Protection
    - XSS Protection
    - SQL Injection Preventation
- **Reliability**
    - Automatic Progress Saving
    - Consistent Data Storage
    - Error Recovery Mechanisms
- **Availability**
    - 99.9% Uptime
    - Backup and Recovery Support
    - Fault-Tolerant Infrastructure
- **Scalability**
    - Cloud-Based Infrastructure
    - Load Balancing
    - Distributed Storage
    - CDN Support
- **Accessibility**
    - Closed Captions
    - Keyboard Navigation
    - Screen Reader Support
    - Multi-Language Support
- **Usability**
    - Responsive Design
    - Mobile Compatibility
    - User-Friendly Navigations
- **Maintainability**
    - Modular Architecture
    - API Documentation
    - Logging and Monitoring
    - Automated Testing

**4. Software Requirement Specification(SRS)**

- Project Overview
- Main Features
- User Roles
- User Workflow
- Database Overview
- API Overview
- Security Rules
- Business Rules

**SYSTEM DESIGN**

- Frontend(React.js, Django)
- Backend(python,Django)
- Database(Mysql)
- Cache (Redis)
- Queue(celery)
- Video Storage(AWS S3)
- Search(Elastic search)
- Deployment (Docker)

**DATABASE DESIGN**

- System Analysis
- Entity Design(tables)
- Relationship Design
- ERD planning
- Scalability
- Future Expansion

ERD:

- Entities(Tables)
- Attributes(Columns)
- Relationships
- Foreign Keys
- Database Structure

**edX MODULES**

- Authentication
- Role & Permission Management Module
- User Management
- Course Catalog
- Course Authoring
- Enrollment System
- Learning Content Module
- Assessment
- Grading System
- Progress Tracking
- Certificate Module
- Program Management
- Payment & Financial Aid
- Discussion Forums
- Notification System
- Analytics & Reporting
- Institution Management
- Certificate Verification

![diagram-export-6-30-2026-12_08_55-PM.png](diagram-export-6-30-2026-12_08_55-PM.png)

[code.txt](code.txt)