# FYP Portal: Smart Workflow Automation Platform

A comprehensive digital management solution designed to streamline the lifecycle of Final Year Projects (FYP). This platform automates the academic and administrative workflow, ensuring seamless coordination between students, faculty members, and university administration.

##  Project Description
The FYP Portal replaces traditional manual project tracking with a centralized, web-based ecosystem. It integrates all aspects of project management—from initial proposal submission to final degree clearance—providing a transparent and efficient environment for all stakeholders.

##  Technology Stack
*   **Frontend Library:** React.js
*   **Styling:** Tailwind CSS (Utility-first CSS framework)
*   **Language:** JavaScript (ES6+), HTML5
*   **Build Tool:** Vite
*   **State Management:** React Hooks

##  Key Features

### 1. Role-Based Access Control (RBAC)
The system offers customized dashboards for various user roles:
*   **Students:** Manage project submissions and track real-time progress.
*   **HOD & Dean:** Evaluate project ideas, assign marks, and provide feedback.
*   **Accounts Office:** Monitor fee clearances and verify financial records.
*   **ERP/Library Office:** Manage academic clearances and library record verification.

### 2. Automated Clearance System
A core feature of the portal is the administrative gatekeeping. Students gain access to project milestones only after being marked as "Cleared" by the Accounts and ERP departments, ensuring all university dues and records are up to date.

### 3. Real-Time Progress Visualization
*   **Dynamic Progress Bar:** A visual indicator reflecting the percentage of the project journey completed.
*   **Status Indicators:** Color-coded status cards (Approved, Pending, Rejected) for various project phases.

### 4. Document Management
Dedicated modules for sequential document uploads including:
*   Project Proposals
*   Software Requirements Specification (SRS)
*   Final Thesis

### 5. Notification & Feedback Loop
Integrated notification system that alerts students about faculty decisions, comments, and grading updates.

##  System Workflow
1.  **Registration:** Users create an account by selecting their specific role from a dropdown menu.
2.  **Administrative Approval:** Financial and academic clearance is verified by the Accounts and ERP modules.
3.  **Project Initiation:** Students submit project ideas for supervisor and HOD approval.
4.  **Submission Pipeline:** Sequential milestone tracking (Proposal -> SRS -> Evaluation -> Thesis).
5.  **Final Grading:** Faculty provides marks and feedback, completing the digital project lifecycle.

##  Installation and Setup
Follow these steps to run the project locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/FYP-Portal.git