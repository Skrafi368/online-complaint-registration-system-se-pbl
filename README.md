# Online Complaint Registration System — Software Engineering PBL

A web-based **Online Complaint Registration System** built as part of the Software Engineering Project-Based Learning (PBL) curriculum. The platform automates citizen grievance lodging, ticket ID generation, departmental routing, real-time status tracking, SLA monitoring, resolution rate calculation, and analytical reporting.

## Project Details
* **Project Title:** Online Complaint Registration System
* **Tech Stack:** HTML, CSS, JavaScript, Bootstrap, Python (Flask), MySQL, Postman
* **Formula Implemented:** `Complaint Resolution Rate = (Complaints Resolved / Complaints Registered) × 100`

## Repository Structure
```text
├── docs/                  # PBL Project Documentation (Online Complaint Registration System0.pdf)
├── presentation/          # Project Presentation (Online_Complaint_Registration_System_PPT.pptx)
├── src/                   # Modular Source Code Snippets & MySQL Schema
│   ├── app.py             # Main Flask application entry point
│   ├── models.py          # Data models, ticket generator & resolution rate calculator
│   ├── schema.sql         # MySQL relational database schema & seed data
│   └── .env.example       # Sample environment configuration
├── apis/                  # REST API Implementation & Specifications
│   ├── routes.py          # RESTful endpoints mapped to TC01–TC10
│   └── api_spec.md        # Endpoint documentation, JSON payloads & cURL commands
├── requirements.txt       # Python dependencies
├── .gitignore             # Ignored cache & environment files
└── README.md              # Project overview and setup guide
```

## Core Modules (From Project Report)
1. **Login & Authentication:** Role-based access for Complainants, Department Officers, Grievance Heads, and Administrators.
2. **Complainant & Officer Management:** User profiles and departmental officer assignment.
3. **Department & Category Management:** Structured routing across departments (e.g., Municipal Water Supply, Roads, Electricity).
4. **Complaint Lodging & Ticket Generation:** Digital grievance submission with attachment proof and unique Ticket ID generation.
5. **Complaint Assignment & Tracking:** Real-time status updates (`Pending`, `In Progress`, `Resolved`, `Escalated`, `Closed`).
6. **Resolution & SLA Calculation:** Automated calculation of departmental resolution percentages and SLA compliance.
7. **Feedback & Report Generation:** Citizen ratings/feedback and administrative grievance analytics.

## Quick Setup & Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/online-complaint-registration-system-se-pbl.git
   cd online-complaint-registration-system-se-pbl
   ```
2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure environment variables:
   ```bash
   cp src/.env.example .env
   ```
4. Start the Flask server:
   ```bash
   python src/app.py
   ```

## AI-Assisted Implementation Notes
AI tools were used during the Construction and Testing phases to:
* Scaffold modular REST API endpoints for complaint registration, ticket lookup, officer updates, and SLA resolution reporting.
* Design normalized MySQL tables (`users`, `departments`, `categories`, `complaints`, `feedback`) with foreign key constraints.
* Structure API documentation, cURL test commands (`TC01`–`TC10`), and presentation slides aligned with the project report.
