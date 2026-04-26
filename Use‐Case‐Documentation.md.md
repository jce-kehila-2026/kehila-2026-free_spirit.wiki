# System Actors
* **Primary:** Manager, Client
* **Secondary:** Database, Calendar, Mail

# Use-Case UML
<img width="691" height="688" alt="UML עדכני FREE SPIRIT drawio" src="https://github.com/user-attachments/assets/39cb9707-b07a-487b-aa3d-44ff015265c7" />

# Use-Case Templates

## 1. Manage Programs

**Name:** Manage Programs

**Brief Description:** This use case allows managers to organize the programs offered by Free Spirit, ensuring data is available for registration and reports.

**Actors:** Manager (Primary), Database (Secondary)

**Preconditions:** The manager is successfully logged into the system and has administrative permissions.

**Basic Flow:** 
1. Manager requests to view the list of programs.
2. System displays all existing active and archived programs.
3. Manager selects to duplicate/edit an existing program or create a new one.
4. Manager enters or modifies the program details, such as dates, titles, and descriptions.
5. Manager submits the changes to the system.
6. System validates the data and updates the database.
7. System displays a confirmation message that the program is saved.
8. The use case ends.

**Alternate Flow:** 
* **Saving as a Draft:** At step 5, the Manager can choose "Save as Draft" instead. The System saves the progress to the database but does not mark it as active.

**Exception Flow:** 
* **Missing Information:** If required fields are empty at step 6, the System shows an error and goes back to step 4.
* **Database Connection Error:** If the database fails at step 6, the System notifies the Manager that the save failed and the use case ends.

**Post Conditions:** 
* The program information is successfully stored in the Database.
* The updated program data is available for Client Registration and Reports.

#

## 2. Login

**Name:** Login

**Brief Description:** This use case allows a Manager or Client to verify their identity to gain access to system features based on their role.

**Actors:** Manager or Client (Primary), Database (Secondary)

**Preconditions:**
* The user has an active account in the system.
* The user is on the login page.

**Basic Flow:** 
1. User enters their credentials (email/username and password).
2. User submits credentials to the system. 
3. System validates the credentials against the Database.
4. System identifies the user role.
5. System displays the correct home page (Admin Dashboard for Managers or Personal Area for Clients).
6. The use case ends.

**Alternate Flow:** 
* Remember Me: At step 2, the user can select the "Remember Me" option to maintain an active session for future visits.
* Password Recovery: At step 1, the user can choose to reset their password. The system verifies their identity and allows them to set a new password before returning to the login screen.

**Exception Flow:** 
* Invalid Credentials: At step 3, if the credentials do not match, the system displays an error message and returns to step 1.
* Account Locked: If there are too many failed login attempts, the system informs the user that the account is locked and the use case ends.
* Database Connection Error: If the database fails at step 3, the system notifies the user that the service is unavailable.

**Post Conditions:** 
* The user is successfully authenticated and authorized to access specific system features based on their role.

#

## 3. Creating a New Contact (Interested)

**Name:** Create a New Contact

**Brief Description:** This use case allows a Manager to record the details of a potential client who is interested in Free Spirit programs but has not yet registered.

**Actors:** Manager (Primary), Database (Secondary)

**Preconditions:** The Manager is successfully logged into the system.

**Basic Flow:** 
1. Manager requests to add a new interested contact.
2. System prompts for contact details (Full Name, Phone, Email).
3. Manager enters the required information.
4. Manager submits the new contact record.
5. System validates the data and saves it to the Database.
6. System displays a success message.
7. The use case ends.

**Alternate Flow:** 
* **Add to Alerts:** At step 4, the Manager can choose to immediately add the contact to the automated alert schedule before saving.

**Exception Flow:** 
* **Missing Information:** If required fields are empty at step 5, the System displays an error and returns to step 2.
* **Database Connection Error:** If the database fails at step 5, the System notifies the Manager that the save failed and the use case ends.

**Post Conditions:** 
* The interested contact's information is successfully stored in the Data base.
* The data is available for use in creating a full Client Card or scheduling notifications.

#

## 4. Creating and Managing Client (Registration Process)

**Name:** Create and Manage Client

**Brief Description:** This use case allows a Manager to create a full client record, either by entering new information or by converting an existing "Interested Contact" into a registered participant.

**Actors:** Manager (Primary), Database (Secondary)

**Preconditions:** The Manager is successfully logged into the system.

**Basic Flow:** 
1. Manager requests to create a new client card.
2. System prompts to either add a new client or transfer data from an existing "Interested Contact."
3. If transferring, the System fills in the contact info from the Database automatically.
4. System prompts for additional registration details (Age, Country, Address, Parent Contact, and Program Track).
5. Manager enters the required information and submits the form.
6. System validates the data and updates the Database.
7. System displays a confirmation message that the client has been successfully added.
8. The use case ends.

**Alternate Flow:** 
* **Saving as a Draft:** In step 5, the Manager can choose to save the card as a draft. The System saves the progress to the Database without marking the registration as complete.

**Exception Flow:**
* **Incomplete Information:** At step 6, if mandatory fields are empty, the System displays a warning and allows the Manager to either provide the data or save it as a draft (returning to step 4).
* **Database Connection Error:** If the Database fails at step 6, the System notifies the Manager that the save failed and the use case ends.

**Post Conditions:**
* The client record is successfully stored in the Database.
* The client is now available for program scheduling and automated reminders.

#

## 5. Notifications and Events to Calendar and Mail

**Name:** Notifications and Events

**Brief Description:** This use case ensures that stakeholders are reminded of upcoming events. The System manages event data, syncs with personal calendars, and sends notifications at predefined intervals.

**Actors:** Manager, Client, Database, Calendar, Mail

**Preconditions:**
* An event exists in the System (created manually or automatically).
* Notification intervals and priority levels are defined.

**Basic Flow:** 
1. System identifies an upcoming event that requires tracking. 
2. System retrieves the Priority Level assigned to the event from the Database. 
3. System synchronizes the event details with the personal Calendars of the relevant Managers and Clients. 
4. System monitors the timeline and triggers notifications based on priority.
5. When a reminder threshold is reached, the System sends a notification via the Mail actor.
6. System updates the Database to log the reminder sent.
7. The use case ends.

**Alternate Flow:** 
* High-Priority Handling: If an event is marked as "High Priority," the System increases the frequency of reminders.
* Schedule Adjustment: If an event date or priority is modified, the System updates the Calendar entries and recalculates the scheduled intervals for future reminders.

**Exception Flow:** 
* Notification Failure: If a reminder fails to send, the System attempts a retry and logs the incident for the Manager.
* Missing Contact Data: If a valid email or calendar link isn't found, the System alerts the Manager to update details and the use case ends.

**Post Conditions:** 
* Stakeholders have updated calendar entries and the Database contains a complete log of all reminders and priority changes.

#

## 6. Statistics and Reports

**Name:** Statistics and Reports

**Brief Description:** This use case allows the Manager to generate visual reports and statistical summaries based on program registrations, client demographics, and lead conversion rates to support data-driven decision-making.

**Actors:** Manager (Primary), Database (Secondary)

**Preconditions:** The Manager is successfully logged into the system and has administrative permissions.

**Basic Flow:** 
1. Manager navigates to the "Reports & Analytics" section.
2. System displays a dashboard with preset summary statistics (e.g., total active clients, most popular programs).
3. Manager selects a specific report type (e.g., Registration Trends, Demographic Breakdown, or Lead Conversion).
4. Manager defines filters for the report (e.g., date range, specific program, or geographic location).
5. Manager requests to generate the report.
6. System retrieves the relevant data from the Database.
7. System processes the data and displays it in a visual format (charts, tables, or graphs).
8. The use case ends.

**Alternate Flow:** 
* **Export Data:** At step 7, the Manager can choose to "Export as PDF/CSV." The System generates a downloadable file containing the report data.
* **Print Report:** At step 7, the Manager can select "Print," and the System formats the dashboard for a physical printout.

**Exception Flow:** 
* **No Data Found:** At step 6, if no records match the selected filters, the System displays a message: "No data available for the selected criteria" and returns to step 4.
* **Database Timeout:** If the query is too complex or the database fails at step 6, the System notifies the Manager that the report generation failed and suggests narrowing the date range.

**Post Conditions:** 
* The Manager views the requested analytical data.
* The system logs the generation of the report for audit purposes.

#
