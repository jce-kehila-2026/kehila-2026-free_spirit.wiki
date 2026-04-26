# 4-tier architecture
## 1. Presentation Layer
Key Components: 
* **Screens:** Manager Home Screen, Client Home Screen, LoginScreen, Reports Screen, Registration Screen, Program Management Screen, Calendar Screen, Message Inbox Screen
* **Widgets:** Participant Table Widget, Action Toolbar Widget, User Card Widget, Document Upload Widget, Notification Bell Widget, Navigation Menu Widget, Calendar Grid View
> The Presentation Layer manages all user interactions. It displays pages, captures user input, and shows feedback or errors.

## 2. Application Layer
Key Components: 
* **Controllers:** DocumentController, LoginController, UserController, ReportController, ProgramController, EventReminderController, Notification Manager
* **Core Components:** InputValidator, API Gateway, ExceptionHandler
> The Application Layer acts as the communication bridge. It receives requests from the user interface, handles API routing, manages authentication, and coordinates the flow of information.

## 3. Business Rules Layer
Key Components: 
* **Rules and Logic:** AuthService, Calendar SyncService, Reporting Service, Compliance Service
> The Business Rules Layer contains the core logic of the system. It enforces operational policies, performs calculations, and ensures data is fully validated before it interacts with the database.

## 4. Data Layer
Key Components: 
* **Collections:** program_templates, contacts, clients, accounts, financial_aid_applications, program, medical_profiles, client_documents, time_line, audit_logs, scheduled_actions, events_and_notification
> The Data Layer stores and retrieves all system data and manages media uploads.
---
<img width="800" height="813" alt="Architecture" src="https://github.com/user-attachments/assets/e95c36b2-5b77-41f2-97ca-2173ba20e49c" />






---

# Free Spirit Database Schema (NoSQL)
<img width="1758" height="1028" alt="DB Design" src="https://github.com/user-attachments/assets/da42eaa4-4701-4158-959d-570fc4fa5e0d" />
