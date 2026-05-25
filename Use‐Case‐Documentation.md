# System Actors
* **Primary:** Manager, Client
* **Secondary:** Database, Calendar, Mail

# Use-Case UML
<img width="691" height="688" alt="UML עדכני FREE SPIRIT drawio" src="https://github.com/user-attachments/assets/39cb9707-b07a-487b-aa3d-44ff015265c7" />

## **Fixed:** 
<img width="691" height="688" alt="_עותק של UML עדכני FREE SPIRIT_ drawio (1)" src="https://github.com/user-attachments/assets/164f55b7-3a76-422f-b483-13f2945e718d" />

# Use-Case Templates

## 1. Login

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

## 2. Create a new interested customer

**Name:** Create a new interested customer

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

## 3. Creating and Managing Client (Registration Process)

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

## 2+3 Create and Manage a Customer Record

**Name:** Create and Manage a Customer Record

**Short Description:** This use case allows a customer to register as an interested party, and an administrator to create or update a customer record in the system. The administrator can create an initial profile for an "interested contact" (basic details) or complete a full registration to make them a "registered customer".

**Agents:** Administrator (primary), Customer, Database (secondary)

**Prerequisites:**
* For Administrator use - The administrator has successfully logged into the system.
* For Customer use - The customer can express interest without prior registration in the system.

### Basic Process (Full Registration):

**For Administrator use -**
1. Administrator requests to create an interested party / create a new customer record / convert an existing interested contact.
2. The system requests basic contact information (full name, phone, email).
3. The administrator enters the basic information.
4. The system displays a success confirmation message, and asks whether to save the contact as an "Interested Contact" or continue with "Full Registration".
5. If the administrator selects "Full Registration" then the system requests additional registration information (age, country, address, parent contact and program track).
6. The administrator enters the required information and submits the form.
7. The system validates the data and saves the complete record in the database with a status of "Registered Customer".
8. The system displays a success confirmation message.
9. The use case ends.

**For the Customer use case -**
1. The customer requests to register.
2. The system requests basic contact information (full name, phone, email).
3. The customer enters the basic information.
4. The system displays a success confirmation message,

### Alternative flows:

* **Save as Interested Contact:** In step 4, the manager chooses to save as just an "Interested Contact". The system skips step 5, saves the basic details in the database (as an interested target), and goes directly to step 8.
* **Convert Existing Interested Contact:** In step 1, instead of creating a new record, the manager selects an existing "Interested Contact" and asks to complete their registration. The system automatically fills in the existing data from the database (skipping steps 2-3) and goes directly to step 6.
* **Add to Alerts:** Before sending (in step 3 or step 6), the manager can choose to immediately add the contact to the automatic alerts schedule before saving.
* **Save as Draft (during registration):** In step 6, the manager can choose to save the card as a draft. The system saves the progress in the database without marking the full registration as complete.

### Exception Flow:

* **Missing/Incomplete Information:** In step 7, if required fields (relative to the selected status - Interested or Registered) are empty, the system displays an error or warning. The system allows the administrator to provide the missing data or save it as a draft (returning to the relevant input step).
* **Database Connection Error:** If the database fails in step 7, the system informs the administrator that the save failed and the use case ends.

### Publishing Terms:

* The customer record (whether as an Interested Contact, Draft, or Registered Customer) is successfully stored or updated in the database.
* The customer data is available for use in creating automated alerts, reminders, or scheduling programs, depending on their status.

#

## 4. Manage Programs

**Name:** Manage Programs

**Brief Description:** This use case allows managers to organize the programs offered by Free Spirit, ensuring data is available for registration and reports.

**Actors:** Manager , Database 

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

## 5. Create Events

**Name:** Create Events

**Short Description:** Admins will be able to schedule a meeting with registrants and it will be added to the calendar

**Factors:** Admin, Database, Calendar.

**Prerequisites:**
Admin and Client are registered

**Basic Process:**
1. Admin clicks "Schedule Meeting"
2. Fills in the meeting details in the text fields
3. Fills in the meeting time in the text fields
4. Admin clicks "Finish"
5. The meeting details are updated in the calendar and saved in the database

**Alternate flow:**
* High priority handling: If an event is marked as "high priority", the system increases the frequency of reminders.
* Schedule adjustment: If an event's date or priority changes, the system updates the calendar entries and recalculates the scheduled intervals for future reminders.

**Exception flow:**
* Message failure: If a reminder fails, the system retries and logs the event for the administrator.
* Missing contact details: If no valid email or calendar link is found, the system alerts the administrator to update the details and the use case ends.

**Publication Terms:**
* Stakeholders have updated the calendar entries and the database contains a full log of all reminders and priority changes.


## 6. Automatic  Notifications to Calender Mail & Site

**Name:** Automatic  Notifications to Calender Mail & Site

**Short Description:** This use case ensures that stakeholders are reminded of upcoming events. The system manages event data, synchronizes with personal calendars, and sends notifications at predefined intervals.

**Factors:** Administrator, Client, Database, Calendar, Email

**Prerequisites:**
* An event exists in the system (manually or automatically created).
* Notification intervals and priority levels are defined.

**Basic Process:**
1. The system identifies an upcoming event that requires follow-up.

2. The system retrieves the priority level assigned to the event from the database.

3. The system synchronizes the event details with the personal calendars of the relevant administrators and clients.

4. The system tracks the timeline and triggers notifications based on priority.

5. When the reminder threshold is reached, the system sends a message through the mail agent.

6. The system updates the database to record the reminder that was sent.

7. The use case ends.

**Alternate flow:**
* High priority handling: If an event is marked as "high priority", the system increases the frequency of reminders.
* Schedule adjustment: If an event's date or priority changes, the system updates the calendar entries and recalculates the scheduled intervals for future reminders.

**Exception flow:**
* Message failure: If a reminder fails, the system retries and logs the event for the administrator.
* Missing contact details: If no valid email or calendar link is found, the system alerts the administrator to update the details and the use case ends.

**Publication Terms:**
* Stakeholders have updated the calendar entries and the database contains a full log of all reminders and priority changes.

#

## 7. Statistics and Reports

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
