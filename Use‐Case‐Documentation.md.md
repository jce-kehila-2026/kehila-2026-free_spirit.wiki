# System Actors
* **Primary:** Manager, Client
* **Secondary:** Database, Calendar, Mail

# Use-Case UML
<img width="448" height="380" alt="image" src="https://github.com/user-attachments/assets/09fd18e3-c3ea-47a8-af6f-2d6c5e9cb5e8" />

# Use-Case Templates

## 1. Manage Programs

**Name:** Manage Programs

**Brief Description:** This use case allows managers to organize the programs offered by Free Spirit, ensuring data is available for registration and reports.

**Actors:** Manager, Database 

**Preconditions:** The manager is logged in with administrative permissions.

**Basic Flow:** 
1. Manager requests to view the list of programs.
2. System displays all existing active and archived programs.
3. Manager selects an existing program to duplicate and edit or chooses to create a new one.
4. Manager enters or modifies the program details, such as dates, titles, and descriptions.
5. Manager submits the changes to the system.
6. System validates the data and updates the database.
7. System displays a confirmation message that the program is saved.

**Alternate Flow:** 
* **Saving as a Draft:** At step 5, the Manager can choose to save as a draft instead. The System saves the progress to the database but doesn't mark it as active yet.

**Exception Flow:** 
* **Missing Information:** If required fields are empty at step 6, the System shows an error and goes back to step.
* **Database Connection Error:** If the database fails at step 6, the System tells the Manager the save failed and the use case ends.

**Post Conditions:** 
* The program information (new or updated) is successfully stored in the Database.
* The updated program data is available for use in other system functions, such as Client Registration or Statistics and Reports.

#

## 2. Login

**Name:** Login

**Brief Description:** This use case describes how a user (Manager or Client) authenticates themselves to the system to gain access to their respective features and data.

**Actors:** Manager, Client, Database

**Preconditions:**
* The user has an active account in the system.
* The user is on the login page.

**Basic Flow:** 
1. User enters their credentials (email/username and password).
2. User clicks the "Login" button. 
3. System sends the credentials to the Database for validation. 
4. Database validates the credentials and returns the user's role (Manager or Client). 
5. System identifies the user role.
6. System redirects the user to the appropriate interface (Admin Dashboard for Managers or Personal Area for Clients).

**Alternate Flow:** 
* Remember Me: At step 2, the user can select the "Remember Me" option to maintain an active session for future visits.
* Password Recovery: At step 1, the user can select "Forgot Password" to initiate a reset process via the Mail actor.

**Exception Flow:** 
* Invalid Credentials: At step 4, if the credentials do not match, the system displays an error message and prompts the user to try again.
* Account Locked: If there are too many failed login attempts, the System informs the user that the account is temporarily locked for security reasons.
* Database Connection Error: If the database fails at step 3, the System notifies the user that the service is temporarily unavailable.

**Post Conditions:** 
* The user is successfully authenticated and authorized to access specific system features based on their role.

## 3. Creating a New Contact (Interested)

**Name:** Create a New Contact (Interested)

**Brief Description:** This use case allows administrators to create potential customers who are only interested in Free Spirit programs but are not yet registered.

**Actors:**  Manager, Database

**Preconditions:**  This use case allows administrators to create potential customers who are only interested in Free Spirit's programs but are not yet registered, and add them to the alert schedule


**Basic Flow:** 
1.The administrator clicks "Add Interested"
2.The system opens fields to fill in:
- Full name
- Phone
- Email
3.The administrator clicks on "Finish"
4.The system saves the details in the database
5.The system displays a success message
6.The system returns to the main screen

**Alternate Flow:** 

**Exception Flow:** 
In step 3, if there are empty fields, the system displays a warning message and the admin is required to confirm to allow the save.
Database Connection Error: If the database fails at step 6, the System tells the Manager the save failed and the use case ends.

**Post Conditions:** 
The interested customer information is successfully stored in the database.
Interested customer data is available in creating a customer card and scheduling alerts

#

## 4. Creating and Managing Client (Registration Process)

**Name:** Creating and Managing Client (Registration Process)

**Brief Description:** This use case allows managers to create a ticket with the details of the customer who is interested in the Free Spirit program.

**Actors:** Manager, Database

**Preconditions:** The manager is logged in with administrative 

**Basic Flow:** 
1. The administrator requests to create a new customer card
2. The system displays two options:
Add a new customer
Transfer interested to the customer
3. If the administrator chooses to transfer interested to the customer, the system will fill in the interested person's details in the appropriate fields
4. The system displays fields to fill in for the customer details:
- Full name
- Phone number
- Email
- Age
- Country of residence
- Address
- Parents' phone number
- The program to which he is associated
- Additional details that will be revealed with FREE SPIRIT...
5. The administrator clicks "Finish"
6. The system adds the customer and their details to the database
7. The system displays a confirmation message that the customer has been successfully added

**Alternate Flow:** 
* **Saving as a Draft:** In step 5, the administrator can choose to save the card as a draft
The system will save the data in the database and display the card in red

**Exception Flow:**
 In step 5, if there are empty mandatory fields, the system displays a warning message and requires the manager's approval to save the card
Database Connection Error: If the database fails at step 6, the System tells the Manager the save failed and the use case ends.

**Post Conditions:**
 The customer card has been successfully updated in the database in the conditions
#

## 5. Notifications and Events to Calendar and Mail

**Name:** Notifications and Events to Calendar and Mail

**Brief Description:** This use case ensures that all stakeholders are consistently reminded of upcoming events. The system manages events (created manually or automatically), synchronizes them with personal calendars, and sends recurring notifications at predefined intervals. The system also handles priority levels to determine notification frequency and urgency.

**Actors:** Manager, Client, Database, Calendar, Mail

**Preconditions:**
* An event exists in the system (created manually or automatically).
* Notification intervals and priority levels are defined in the system settings.

**Basic Flow:** 
1. The System identifies an upcoming event that requires tracking. 
2. The System retrieves the Priority Level assigned to the event (e.g., High, Medium, Low). 
3. The System synchronizes the event details with the personal Calendars of the relevant Managers and Clients. 
4. The System’s scheduler monitors the timeline and triggers notifications based on the event's priority. 
5. When a reminder threshold is reached, the System sends a notification via Mail or SMS .
6. The System updates the Database to log the specific reminder sent.

**Alternate Flow:** 
* High-Priority Handling: If an event is marked as "High Priority," the System increases the frequency of reminders (e.g., daily reminders during the final week) and prevents the user from silencing these specific notifications.
* Schedule Adjustment: If an event date or priority is modified, the System updates the Calendar entries and recalculates the scheduled intervals for future reminders.

**Exception Flow:** 
* Notification Failure: If a reminder fails to send, the System attempts an immediate retry for High-Priority events and logs the incident for the Manager.
* Missing Contact Data: If the System cannot find a valid email/calendar link, it generates an internal alert for the Manager to update the contact details.

**Post Conditions:** 
* Stakeholders receive timely and recurring reminders tailored to the event's urgency.
* Personal calendars remain synchronized with the most up-to-date event information.
* A complete history of reminders and priority changes is maintained in the system.
