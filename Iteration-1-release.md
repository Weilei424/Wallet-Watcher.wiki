# Iteration 1 Release of Wallet Watcher

The iteration 1 release of Wallet Watcher is the first coded version of the Wallet Watcher App. It contains a login and expense page as well as backend that will be used for the entire project. It does not have databases implemented yet therefore stubs are currently used. 

## Graphical User Interface 

The graphical user interface for the app uses this Java Swing package. 
Three separate classes are implemented to create the GUI
- MainUI.java
- ExpensePage.java
- ExpensePageForm.java


> The MainUI.java file consists of the login screen that verifies whether the user has a account for the app, if So they are redirected to ExpensePage.java with a button. 

> The ExpensePage.java file consists of a table that contains all the purchases that the user has inputted, the date of these purchases, the cost and any notes the user has about them. You can click a button to be redirected to ExpensePageForm.java. 

> The ExpensePageForm.java file consists of 4 separate lines requiring text inputs each of which are properties of a purchase the user made. These properties being the name, cost of item, data of purchase and any notes about the purchase. Once the button is clicked, the information is inputted to the system and the user is redirected back to the ExpensePage.java file to see their purchases, in which they could add more purchases or leave them as is. 

## Ledger Items
Ledger items is a helper class that consists of one file: 
- LedgerItems.java 

> LedgerItems.java is class that is used in earnings and expenses, it consists of items that can be used in a list of expenses or earnings to keep track of whether the user gains or lost money. It lists the date at which the user bought/received the item, the item name, the cost of the item and notes about the item therefore, the main use is for the receipts that the user needs to generate.

## Cards Storage 
The Card Storage was done in one file: 
- CardData.java 

> CardData.java is a class that consists of a creditCard, bankingCard and pointsCard class. This is used to store information about how much money the user has in various cards. It is separated into 3 cards so user can store info about specific types of cards. It is further explained in the UML and CRC cards files but, expenses and earnings can be ported to cards and you can see where you are relevant to your spending limit. 

## Earnings
The earning class consisted of 4 separate files: 
- EarningInputData.java
- Earning.java
- Investment.java
- Stock_Fund.java

> EarningInputData.java and Earning.java are both the earnings containing a list of ledger items and a stub database respectively. They essentially function the same as ExpenseInputData.java

> Investment.java, Stock_Fund.java are all investment classes that allow the user to store investment type objects and cash out their investment when they need to (this is not actually affiliated with stock trade/the investments they are simply removing the object when they sell it). 

## Budget 
The budget class consisted of only the budgetData.java file. This file essentially just stores the users budget for now. It will be integrated with a static util class to produce more data.  

## Expenses
The Expenses consists of 2 separate files: 
- ExpenseInputData.java
- BillData.java

> ExpenseInputData.java is a file that stores a list of Ledger Items which are all expenses for the user. The extent of its use is adding expenses. It is simply a data structure to hold all the costs. 

> BillData.java is simply our stub database it will be removed for an actual implementation later. 

## Utility Classes
There are 3 different utility classes we utilize: 
- DateParser.java
- Recurrence.java
- Util.java

> DateParser.java is used to parse user inputted Strings into Dates so that they can get a Date of purchase. It is implemented using regular expressions to identify if it follows a specific format and then it is formatted into a proper date. 

> Recurrence.java is a utility class for recurring purchases and earnings so the user does not have to do continual input. It has the ability to determine if something is a recurring purchase or not and the ability to set times for recurrence ( "weekly", "monthly", "daily", etc.). 

> Util.java has two main uses. Firstly, it calculates a difference in time using units of weeks, months or years and also it the users password such that the app is secure since a lot personal information is being dumped into it. 

## Other packages We Utilize
- We utilize the localDate and Date package so that dates can be entered for purchases and earnings. 
- We utilize many swing packages to set up the GUI 
- Junit 5 for testing


## Testing

> Unit testing was done for all the Utility files as well as a lot of the other files to determine that the file were working as expected. This as well as testing with the GUI to make sure there weren't any errors. 


## UML Diagram
The UML is in the file below:

[UML.pdf](https://github.com/Weilei424/Wallet-Watcher/files/10763303/UML.pdf)

## CRC Cards
The CRC cards are stored in this folder in the repo:
 
[CRC Cards](https://github.com/Weilei424/Wallet-Watcher/tree/main/CRC%20cards)

They contain implementation level details of how each class functions and interact with one another