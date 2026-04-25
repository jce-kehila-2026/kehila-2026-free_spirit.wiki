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
<img width="1368" height="800" alt="DB Design" src="https://github.com/user-attachments/assets/6678a877-f205-45a1-b778-a6a5f627986a" />

## 1. Core User Data

### `accounts`
```json
{
  "account_id": "string",
  "email": "string",
  "role": "string",
  "password_hash": "string",
  "last_login": "timestamp",
  "created_at": "timestamp"
}
```

### clients
```JSON
{
  "client_id": "string",
  "account_id": "string (nullable)",
  "passport_id": "string",
  "email": "string",
  "phone": "string",
  "first_name": "string",
  "last_name": "string",
  "gender": "string",
  "address": "string",
  "dob": "timestamp",
  "referrer": "string",
  "education_status": "string",
  "program_ids": ["array of strings"], 
  "diagnosis": "string",
  "personal_notes": "string",
  "medical_profile": {
    "physician_name": "string",
    "physician_phone": "string",
    "allergies": "string",
    "medications": "string",
    "dietary_restrictions": "string",
    "insurance_company": "string",
    "policy_number": "string",
    "medical_clearance_status": "boolean"
  },
  "contacts": [
    {
      "first_name": "string",
      "last_name": "string",
      "relationship": "string",
      "phone": "string",
      "email": "string",
      "is_emergency_contact": "boolean"
    }
  ]
}
```

## 2. Program Management
### program_templates
```JSON
{
  "template_id": "string",
  "template_name": "string",
  "category": "string",
  "base_description": "string"
}
```

### programs
```JSON
{
  "program_id": "string",
  "template_id": "string",
  "name": "string",
  "start_date": "timestamp",
  "end_date": "timestamp",
  "location": "string",
  "participant_count": "number",
  "status": "string"
}
```

## 3. Client Attachments & Finances
### client_documents
```JSON
{
  "document_id": "string",
  "client_id": "string",
  "document_type": "string",
  "file_url": "string",
  "status": "string",
  "mandatory": "boolean",
  "upload_date": "timestamp",
  "expiration_date": "timestamp (nullable)",
  "reviewed_by": "string",
  "manager_notes": "string"
}
```

### financial_aid_applications
```JSON
{
  "application_id": "string",
  "client_id": "string",
  "status": "string",
  "requested_amount": "number",
  "awarded_amount": "number",
  "application_date": "timestamp",
  "review_notes": "string"
}
```

## 4. Tracking, Logs & Timelines
### time_line
```JSON
{
  "timeline_id": "string",
  "client_id": "string",
  "event_title": "string",
  "description": "string",
  "event_date": "timestamp",
  "created_by_account_id": "string"
}
```

### scheduled_actions
```JSON
{
  "action_id": "string",
  "client_id": "string",
  "manager_account_id": "string",
  "action_type": "string",
  "title": "string",
  "start_time": "timestamp",
  "end_time": "timestamp",
  "status": "string",
  "google_event_id": "string (nullable)",
  "sync_status": "string"
}
```

### events_and_notifications
```JSON
{
  "notification_id": "string",
  "recipient_account_id": "string",
  "type": "string",
  "message_body": "string",
  "status": "string",
  "created_at": "timestamp"
}
```

audit_logs
```JSON
{
  "log_id": "string",
  "account_id": "string",
  "action_type": "string",
  "target_collection": "string",
  "target_id": "string",
  "timestamp": "timestamp"
}
```
