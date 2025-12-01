# Architecture & Technology

## Tech Stack
* **Language:** Python 3.9+
* **Framework:** Django 4.2 (with OOP principles)
* **Database:** SQLite (Development), PostgreSQL (Production capability)
* **AI/ML:** OpenAI API (`gpt-4o-mini`) for Resume Scoring
* **IDE:** VS Code / Visual Studio
* **Version Control:** Git & GitHub Flow

## Database Schema Overview
The database is normalized to handle the relationships between users, opportunities, and applications.
* **Users:** Extends Django Auth for Volunteers/Orgs/Admins.
* **Opportunities:** Linked to Organization; contains description, dates, and required skills.
* **Applications:** Links Volunteer to Opportunity; tracks status (Pending, Accepted, Rejected).
* **Resumes:** specific model handling file uploads and extracted text.
* **Scores:** Stores the AI-generated compatibility score (0-100) and rationale.

## Use Case Diagram
![Use Case Diagram](https://raw.githubusercontent.com/bretterer/volunteer-finder/main/docs/use_case_diagram.png)
*(Note: Upload the image from "System Requirements" source to your repo and link it here).*