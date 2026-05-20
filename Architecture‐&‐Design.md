# 4-tier architecture
## 1. Presentation Layer
Key Components: 
* **Screens:** Manager Home Screen, Client Home Screen, LoginScreen, Reports Screen, Registration Screen, Program Management Screen, Calendar Screen, Message Inbox Screen
* **Widgets:** Participant Table Widget, Action Toolbar Widget, User Card Widget, Document Upload Widget, Notification Bell Widget, Navigation Menu Widget, Calendar Grid View
> The Presentation Layer manages all user interactions. It displays pages, captures user input, and shows feedback or errors.

## 2. Application Layer
Key Components: 

_To Be Fixed:_
* **Controllers:** DocumentController, LoginController, UserController, ReportController, ProgramController, EventReminderController, Notification Manager

_Fix:_
*  **Core Services:** ClientManagementService (handles users, logins, and documents), ProgramSchedulingService (handles programs, templates, and calendar events), NotificationService (handles automatic notifications and reminders).
* **Core Components:** InputValidator, API Gateway, ExceptionHandler

> The Application Layer acts as the communication bridge. It receives requests from the user interface, handles API routing, manages authentication, and coordinates the flow of information.

## 3. Business Rules Layer
Key Components: 
* **Rules and Logic:** AuthService, Calendar SyncService, Reporting Service, Compliance Service
> The Business Rules Layer contains the core logic of the system. It enforces operational policies, performs calculations, and ensures data is fully validated before it interacts with the database.

## 4. Data Layer
Key Components: 

_To Be Fixed:_
* **Collections:** program_templates, contacts, clients, accounts, financial_aid_applications, program, medical_profiles, client_documents, events_and_notification

_Fix_Option_1:_
* **Collections:** accounts, automatic_notifications, client_documents, clients, contacts, events, financial_aid_applications, medical_profiles, program_templates, programs

_Fix_Option_2:_
* **Collections:** accounts, automatic_notifications, events, programs, program_templates, clients
  * **Nested inside Clients:** financial_aid_applications, medical_profiles, contacts, client_documents

> The Data Layer stores and retrieves all system data and manages media uploads.
---
<img width="900" height="976" alt="diagram-export-5-20-2026-1_34_46-PM" src="https://github.com/user-attachments/assets/6ffe0c85-465e-42ba-8527-b0c131d8e415" />


# Free Spirit Database Schema (NoSQL)
<img width="1045" height="400" alt="DB Design Diagram" src="https://github.com/user-attachments/assets/e2704aac-84c7-4333-b052-afac906fcaa5" />