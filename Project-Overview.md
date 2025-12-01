# Project Overview

## System Purpose
Volunteer Match allows organizations to post opportunities and students to browse, apply, and track their volunteer involvement. The goal is to efficiently match volunteers with organizations that need specific skills.

## Core Functionality
1.  **Students (Volunteers):** Can browse/search for opportunities, upload resumes, apply for roles, and manage their volunteer history.
2.  **Organizations:** Can create profiles, post opportunities (with descriptions, dates, skills needed), view applicants, and manage approval/rejection.
3.  **Admins:** Oversee data, manage users, and view system analytics/reports.

## Main Components
The system is divided into seven logical sections to facilitate modular development:
1.  **Front-End UI:** Interface for browsing and management.
2.  **Back-End:** Logic for posting, application management, and access control.
3.  **Database:** Stores profiles, postings, applications, and logs.
4.  **Authentication:** Secure sign-in and Role-Based Access Control (RBAC).
5.  **Matching Engine:** Analyzes skills and availability to score candidates.
6.  **Notification Service:** Emails for application updates (Accept/Reject).
7.  **Admin & Reporting:** Analytics on active opportunities and user activity.