### User Accounts
1. The grocery store software system shall allow users to manage their accounts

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

2. The grocery store software system shall allow the owner to manage the store
<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/90522173/155142855-65d07631-2db7-48a5-b084-104e23153e1d.png">
</p>

### Store Items
3. The grocery store software system shall allow the owner to add/update the item’s information (i.e. name, price, quantity, description…)
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/90522173/155138426-7e402671-f27d-4c41-8ce0-7fe32d6780a9.png">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155139428-bb9b3ce2-4278-4af0-af38-38b55eeb401a.png">
</p>

**Detailed use case**
Employees managing schedule

Scenario: The owner is trying to add an item

Actors: Owner, Grocery Store System

Preconditions: 

	1.	N/A

Main Scenario:

	1.	Owner logins
	2.	Owner clicks on the add tab
	3.	Owner fills in the necessary information of that item (names, price, quantity, description etc.)
	4.	Owner confirms the information
	5.	The system adds the item
	6.	The system brings the owner to the inventory page


1a. The information entered contains the wrong credentials

1a.1. The system prompts the owner to enter the account information again

3a. Not all necessary information are filled in correctly

3a.1. The system highlights the information that contains errors

4a. The owner does not confirm the information

4a.1. The system brings the owner back to the adding page

5a. The item already exists and the system prompts the owner to change the item name

5a.1. --> back to step 3

### Working Hours
4. The grocery store software system shall allow employees to manage their hours in the company
<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/90522173/155142980-f3855883-3f9f-4da6-9a24-8e1b106860d5.png">
</p>

**Detailed use case**
Employees managing schedule

Scenario: The employee is trying to view their working schedule

Actors: Employee, Grocery Store System

Preconditions: 

	1.	The account is an employee’s account
	2.	The employment is not terminated

Main Scenario:

	1.	Employee logins
	2.	Employee clicks on the account tab
	3.	Employee selects the range of date which they want to know their working hours
	4.	The system finds the employee’s schedule
	5.	The system displays the employee’s schedule

1a. The information entered contains the wrong credentials

1a.1. The system prompts the user to enter the account information again

3a. The employee entered a later start date than the desired end date

4a. The schedule for the dates entered have not yet been set

4a.1 The system shows a grayed out column on the days that the schedule has not been set

### Transactions
5. The grocery store software system shall allow transactions between the store and customers
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155140407-b27d0285-ccad-4a7f-93e9-d2dc40a45780.png">
  <img width="600" src="https://user-images.githubusercontent.com/90522173/155140874-001bc0d1-154c-4e17-934f-ca276e3384a9.png">
</p>