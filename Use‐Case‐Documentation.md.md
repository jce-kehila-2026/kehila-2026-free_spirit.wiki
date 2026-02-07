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

**Name:** 
**Name:** Creating a New Contact (Interested)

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

**Name:** 

**Brief Description:** 

**Actors:** 

**Preconditions:**

**Basic Flow:** 

**Alternate Flow:** 

**Exception Flow:** 

**Post Conditions:** 
