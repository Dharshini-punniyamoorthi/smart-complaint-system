# Smart Complaint Management System

## Overview
The Smart Complaint Management System is a web-based application designed to digitize and streamline the complaint handling process in institutions such as colleges, offices, and organizations. The system enables users to submit complaints, track their status, and interact through role-based dashboards, ensuring transparency and efficient resolution.

## Project Status
The frontend is complete and runs on its own. The backend is **not implemented yet**: every file in `backend/` is an empty placeholder, so the PHP/MySQL API described below does not exist. Until it does, the app runs entirely in the browser and keeps demo data in `localStorage` (see `frontend/script.js`).

## Objectives
- To provide a centralized platform for complaint registration and tracking  
- To implement role-based access for users, staff, and administrators  
- To improve efficiency, accountability, and transparency in complaint management  

## System Architecture
The application follows a modular architecture with clear separation of concerns:

- **Frontend**: Handles user interaction and client-side logic  
- **Backend**: Manages server-side processing and business logic  
- **Database**: Stores user details, complaints, and status information  

This structure ensures scalability, maintainability, and ease of future enhancements.

## Features
- Complaint registration with a title and detailed description
- Lifecycle-based complaint status tracking  
  - New  
  - In Progress  
  - On Hold  
  - Resolved  
- Role-based dashboards for:
  - Users
  - Staff
  - Administrators
- Modular and responsive frontend design  
- Clean and organized project structure  

## Tech Stack
### Frontend
- HTML5
- CSS3
- JavaScript (Vanilla)

### Backend
- PHP

### Database
- MySQL

## Project Structure
smart-complaint-system/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── complaint-form.html
│   ├── track-complaint.html
│   ├── user-dashboard.html
│   ├── admin-dashboard.html
│   ├── staff-dashboard.html
│   ├── styles.css
│   └── script.js
│
├── backend/            # empty placeholders - backend not implemented yet
│   ├── config.php
│   ├── db.sql
│   ├── add-complaint.php
│   ├── get-complaints.php
│   ├── update-status.php
│   ├── login.php
│   └── register.php
│
├── assets/
│   └── screenshots/
│
├── docs/
│   ├── abstract.md
│   ├── modules.md
│   └── diagrams.md
│
├── README.md
└── LICENSE


## Installation and Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Dharshini-punniyamoorthi/smart-complaint-system.git
   ```
2. Move the project folder into the `htdocs` directory (XAMPP).
3. Start Apache and MySQL from the XAMPP Control Panel.
4. Open `frontend/index.html` in your browser, or visit `http://localhost/smart-complaint-system/frontend/` once Apache is running.
5. There is no database step yet: `backend/db.sql` is an empty placeholder, so there is nothing to import until the backend is implemented.

## Use Cases
- Students or employees can submit complaints online
- Staff can view and update complaint statuses
- Administrators can monitor complaints and system activity

## Future Enhancements
- Secure authentication and authorization
- Automated complaint routing to departments
- Email/SMS notification system
- Admin analytics and reporting dashboard
- Feedback and rating system after resolution

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
