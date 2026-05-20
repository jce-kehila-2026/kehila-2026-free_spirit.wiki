# 4-tier architecture
## 1. Presentation Layer
Key Components: 
* **Screens:** Manager Home Screen, Client Home Screen, LoginScreen, Reports Screen, Registration Screen, Program Management Screen, Calendar Screen, Message Inbox Screen
* **Widgets:** Participant Table Widget, Action Toolbar Widget, Client Card Widget, Document Upload Widget, Notification Bell Widget, Navigation Menu Widget, Calendar Grid View
> The Presentation Layer manages all user interactions. It displays pages, captures user input, and shows feedback or errors.

## 2. Application Layer
Key Components: 

* **Application Services:**
    * `ClientManagementService` (handles users, logins, and client documents)
    * `ProgramManagementService` (handles programs templates)
    * `ReportingAnalyticsService` (handles data processing, report generation, and Monday.com sync)
    * `NotificationService` (handles automatic notifications, periodic reminders, and calendar events)
* **Core Components:** InputValidator, API Gateway, ExceptionHandler

> The Application Layer acts as the communication bridge. It receives requests from the user interface, handles API routing, manages authentication, and coordinates the flow of information.

## 3. Business Rules Layer
Key Components: 
* **Rules and Logic:** AuthService, Calendar SyncService, Reporting Service, Compliance Service
> The Business Rules Layer contains the core logic of the system. It enforces operational policies, performs calculations, and ensures data is fully validated before it interacts with the database.

## 4. Data Layer
Key Components: 

* **Collections:** accounts, automatic_notifications, events, programs, program_templates, clients
  * **Nested inside Clients:** financial_aid_applications, medical_profiles, contacts, client_documents

> The Data Layer stores and retrieves all system data and manages media uploads.
---
<img width="850" height="1056" alt="diagram-export-5-20-2026-2_52_33-PM" src="https://github.com/user-attachments/assets/7e5e79e0-47b0-4e83-851a-ed12d3b4eb5c" />


# Free Spirit Database Schema (NoSQL)
<img width="1045" height="400" alt="DB Design Diagram" src="https://github.com/user-attachments/assets/e2704aac-84c7-4333-b052-afac906fcaa5" />

# Free Spirit collections Relationships(NoSQL)
<img width="775" height="949" alt="Screenshot 2026-05-20 192719" src="https://github.com/user-attachments/assets/3f61c7ca-a528-418b-8bed-5baad69c69cd" />

