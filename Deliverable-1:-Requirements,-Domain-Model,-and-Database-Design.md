# # 1. Requirements Model
## Functional System Requirements
1. The grocery store software system shall allow users to manage their accounts\
1.1 The grocery store software system shall allow the owner/employees/users to manage their own account’s settings\
1.2 The grocery store software system shall allow the owner/employees to create/delete/ban a user’s account\
1.3  The grocery store software system shall allow the owner to create/delete/ban an employee’s account

2. The grocery store software system shall allow the owner to manage the store\
2.1 The grocery store software system shall allow the owner to decide what days and when are the opening/closing hours of the store\
2.2 The grocery store software system shall allow the owner to assign/remove employees’ shifts

3. The grocery store software system shall allow the owner to add/update the item’s information (i.e. name, price, quantity, description…)

4. The grocery store software system shall allow employees to manage their hours in the company\
4.1 The grocery store software system shall allow employees to view their working hours\
4.2 The grocery store software system shall allow employees to book time off in advance

5. The grocery store software system shall allow transactions between the store and customers\
5.1 The grocery store software system shall allow the customers to browse through the items available in the store and online\
5.2 The grocery store software system shall allow the customers to order online for either delivery or pickup\
5.3 The grocery store software system shall apply a delivery fee to the customers living outside the town borders\
5.4 The grocery store software system shall keep track of the items which have been sold

## Non-functional System Requirements

6. The grocery store software system shall return relevant products given user's input in under two seconds.
7. The grocery store software system shall allow users to login in under 2 seconds after pressing the login button.
8. The grocery store software system's website shall load in under 2 seconds.

# ## Use Case Diagrams
### User Accounts
1. The grocery store software system shall allow users to manage their accounts
2. The grocery store software system shall allow the owner to manage the store
<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/90522173/155142855-65d07631-2db7-48a5-b084-104e23153e1d.png">
</p>

**Detailed use case**\
**Title:** Lifecycle of an Customer Account\
**Actor(s):** Employee, Customer\
**Requirements:** R1.1, R1.3\
**Main Scenario:**\
1: Employee logins to their account\
2: Employee creates account for a customer\
3: Customer logins to their account\
4: Customer deletes their account\
**Alternatives:**\
1a: Employee's account is not valid\
&emsp;1a1: Employee cannot create account for customer\
2b: Customer account is already created\
3a: Customer account is banned\
&emsp;3a1: Customer cannot login

### Store Items
3. The grocery store software system shall allow the owner to add/update the item’s information (i.e. name, price, quantity, description…)
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/90522173/155138426-7e402671-f27d-4c41-8ce0-7fe32d6780a9.png">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155139428-bb9b3ce2-4278-4af0-af38-38b55eeb401a.png">
</p>

**Detailed use case**\

### Working Hours
4. The grocery store software system shall allow employees to manage their hours in the company
<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/90522173/155142980-f3855883-3f9f-4da6-9a24-8e1b106860d5.png">
</p>

**Detailed use case**\

### Transactions
5. The grocery store software system shall allow transactions between the store and customers
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155140407-b27d0285-ccad-4a7f-93e9-d2dc40a45780.png">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155140874-001bc0d1-154c-4e17-934f-ca276e3384a9.png">
</p>

**Detailed use case**\

# 2. Domain Model
## UML class diagram
<p align="center">
  <img width="1200" src="https://user-images.githubusercontent.com/90522173/155060929-e0c2e3e4-c674-46a6-b7c7-d21a159be6b4.png">
</p>

## Key Decisions

# 3. Meeting Minutes
## February 10th 2022 (7pm - 9pm)
### Agenda
* Group Introduction
* Discussed expectations for each other
* Go through the project overview
* Go through deliverable 1's overview
* Start Domain Model
* Start Requirements
### Attendees
Aigiarn Cheuk, Mihail Calitoiu, Selina Gao, Joey Koay, Joey Liu, Kevin Liu 
### Meeting Minutes
* Understanding during exam season
* Be available through text
* Created a domain model
* Came up with a list of requirements
### Action Items
* Review domain model on own time, and think of ways to improve it/simplify it
* Double check with professor between function & non-functional requirements
* Set up the project (Spring, Heroku, File Structure)


## February 13th 2022 (2pm - 9pm)
### Agenda
* Go through Domain Model
* Discuss Requirements
* Make Use Case Diagrams
* Convert Requirements into Issues
* Start turning the Domain Model into Models in the code
### Attendees
Aigiarn Cheuk, Selina Gao, Joey Koay, Joey Liu, Kevin Liu 
### Meeting Minutes
* Switched up domain models according to self reflection and feedback received from TA and the professor
* Decided on the 5 most important use cases and made the diagrams 
* Turned requirements into issues
* Started converting domain models into code
* Split up the DAO and test cases
### Action Items
* Review domain model on own time, and think of ways to improve it/simplify it
* Double check with professor about our requirement's hierarchy
* Code the models
* Code the DAO
* Code the test cases

## February 16th 2022 (1pm - 6pm)
### Agenda
* Debug model (JPA tags)
### Attendees
Mihail Calitoiu, Joey Koay, Joey Liu
### Meeting Minutes
* Figured out the proper way to include JPA tags
### Action Items
* Code the Models
* Code the DAO
* Code the Test Cases
# 4. Design Decisions