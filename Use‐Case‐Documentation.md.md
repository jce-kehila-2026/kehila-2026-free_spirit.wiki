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

**Name:** 

**Brief Description:** 

**Actors:** 

**Preconditions:**

**Basic Flow:** 

**Alternate Flow:** 

**Exception Flow:** 

**Post Conditions:** 
#

## 3. Creating a New Contact (Interested)

**Name:** 

**Brief Description:** 

**Actors:** 

**Preconditions:**

**Basic Flow:** 

**Alternate Flow:** 

**Exception Flow:** 

**Post Conditions:** 
#

## 4. Creating and Managing Client (Registration Process)

**Name:** 

**Brief Description:** 

**Actors:** 

**Preconditions:**

**Basic Flow:** 

**Alternate Flow:** 

**Exception Flow:** 

**Post Conditions:** 
#

## 5. Notifications and Events to Calendar and Mail

**Name:** 

**Brief Description:** 

**Actors:** 

**Preconditions:**

**Basic Flow:** 

**Alternate Flow:** 

**Exception Flow:** 

**Post Conditions:** 
