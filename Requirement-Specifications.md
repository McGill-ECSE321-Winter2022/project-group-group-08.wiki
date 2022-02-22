### User Accounts

**Detailed use case:**
Lifecycle of an Customer Account

Actors: Employee, Customer

Preconditions: 

	1.	N/A

Main Scenario:

	1.	Employee logins to their account
	2.	Employee creates account for a customer
	3.	Customer logins to their account
	4.	Customer deletes their account

Alternatives:\
1a: Employee's account is not valid\
&emsp;1a1: Employee cannot create account for customer\
2b: Customer account is already created\
3a: Customer account is banned\
&emsp;3a1: Customer cannot login

***

### Store Hours
**Detailed use case:**
Store owner changing store hours

Scenario: The store owner is trying to change the store's hours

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

Alternatives:\
1a: The information entered contains the wrong credentials\
&emsp;1a1: The system prompts the owner to enter the account information again\
3a: The employee entered a later start date than the desired end date\
4a: The schedule for the dates entered have not yet been set\
&emsp;4a1: The system shows a grayed out column on the days that the schedule has not been set
***

### Store Items

**Detailed use case:**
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

Alternatives:\
1a: The information entered contains the wrong credentials\
&emsp;1a1: The system prompts the owner to enter the account information again\
3a: Not all necessary information are filled in correctly\
&emsp;3a1: The system highlights the information that contains errors
4a: The owner does not confirm the information\
&emsp;4a1: The system brings the owner back to the adding page
5a: The item already exists and the system prompts the owner to change the item name\
&emsp;5a1: back to step 3

***

### Working Hours

**Detailed use case:**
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

Alternatives:\
1a: The information entered contains the wrong credentials\
&emsp;1a1: The system prompts the owner to enter the account information again\
3a: The employee entered a later start date than the desired end date\
4a: The schedule for the dates entered have not yet been set\
&emsp;4a1: The system shows a grayed out column on the days that the schedule has not been set

***

### Transactions