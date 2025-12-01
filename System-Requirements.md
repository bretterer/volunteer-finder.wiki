# System Requirements

## Functional Requirements
The system supports three distinct user roles: **Volunteer**, **Organization**, and **Administrator**.

### User Stories & Acceptance Criteria

#### Volunteer Stories
* **V1 - Profile Creation:** As a volunteer, I want to create a profile so that organizations can view my experience.
* **V2 - Search:** As a volunteer, I want to search for opportunities by category or date to find suitable events.
* **V3 - Application:** As a volunteer, I want to apply for an opportunity by uploading documents/resumes.
* **V4 - Notifications:** As a volunteer, I want to receive email notifications when my application status changes (Accepted/Declined).

#### Organization Stories
* **O1 - Profile Creation:** As an organization, I want to create a profile to manage applications.
* **O2 - Post Opportunity:** As an organization, I want to post opportunities with specific requirements (skills, time, description).
* **O3 - View Applicants:** As an organization, I want to view applicants for my opportunity to choose suitable volunteers.
* **O4 - Manage Decisions:** As an organization, I want to approve or decline volunteers.
* **O5 - Auto-Close:** As an organization, I want the opportunity to close automatically after all positions are filled.

#### Admin Stories
* **A1 - User Management:** As an admin, I want to manage accounts to ensure security (e.g., removing idle accounts).
* **A2 - Reporting:** As an admin, I want to generate reports to track activity.
* **A3 - Smart Matching:** As a system, I want to automatically match volunteers to opportunities based on skills and availability.

## Non-Functional Requirements
* **Performance:** Load pages within 3 seconds.
* **Security:** Secure password hashing; enforced role-based access.
* **Reliability:** 99% uptime; daily database backups.
* **Scalability:** Support up to 500 concurrent users.
* **Maintainability:** Modular Django architecture.