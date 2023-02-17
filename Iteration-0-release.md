# Iteration 0 Release of Wallet Watcher

The iteration 0 release of Wallet Watcher is the first coded version of the Wallet Watcher App. It contains a login and expense page as well as backend that will be used for the entire project. It does not have databases implemented yet therefore stubs are currently used. 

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

> LedgerItems.java is class that is used in earnings and expenses, it consists of items that earn or lose the user money and is a convenient way for the user to 

## Cards Storage 
The Card Storage was done in one file: 
- CardData.java 

## Earnings
The earning class consisted of 3 separate files: 
-



## Budget 



## Expenses
The Expenses consists of 2 separate files: 
- ExpenseInputData.java
- BillData.java

> ExpenseInputData.java is a file that stores a list of LedgerItems

## Testing


## UML Diagram


