# Iteration 3 Release of Wallet Watcher
***
The iteration 3 release of Wallet Watcher is the final coded version of the Wallet Watcher app. It contains all the specifications within [Iteration 3 planning document](https://github.com/Weilei424/Wallet-Watcher/blob/8fd235c413cf221155718bff525dfe272e09301a/Planning_Documents/Planning_Document_itr3.pdf). The app is a fully functional financial manager that allows users to effectively manage their money with a myriad of features. 

## Graphical User Interface
***
When it comes to the GUI a lot additions have been made during this iteration: 
**Additions: **
- Infosheet
- GraphPage
- SetBudgetPage
- BudgetPage
- InvestmentPage
- InvestmentPageForm
- CardPursePage
- CardPursePageForm
- MiscPage
- MiscPageForm


### User analytics Page: 
> the "Infosheet" and "GraphPage" pages are user analytics Page. They show the user different statistics of their spendings, earnings, budgets, investments. The "Infosheet" does this by showing the user specific numeric statistics about the users spending and how much of their budget they've consumed. The "GraphPage" displays statistics using unique graphs for every page, including earnings, expenses, budgets, cards, investments and charts to compare them.

### Budget Pages
> The Budget Pages include "BudgetPage" and "SetBudgetPage". "BudgetPage", is used to modify the users current budget while the "SetBudgetPage" is a popup in the navigation page that occurs when no current budget has been set.

### Information Storage Pages
> The Information Storage Pages consist of "InvestmentPage", "InvestmentPageForm", "CardPursePage", "CardPursePageForm", "MiscPage" and "MiscPageForm" all these pages follow the same format storing similar information with the different categories. The form style pages are used to add entries, The normal pages are used to to update or delete entries. 

## Persistence 
***
For Persistence, major additions have been made with two different classes: 
- LedgerList 
- BudgetList 

### LedgerList
> This is a class used to parse the data that is a queried from the database, it can be used for expenses, earnings, investments and all other forms of data other than budgets. It is a storage medium for information, it is made such that we create methods to sort data and arrange it in a way such that it can be made into the graph.

### BudgetList
> This fills a similar function to LedgerList, it stores and parses data in a similar way. 

> Some minor changes were made to the user class such that it could store 6 separate static variables: 
> - currBudget (users current budget) 
> - allbudgets (all of the budget the user has had)
> - earnings   (all the earnings the user has had) 
> - expenses   (all the expenses the user has had) 
> - cards      (all the cards the user has had)
> - investments(all the investments the user has made)

## Database 
*** 
Only one database has been added to store budgets since the budget class has been modified. Otherwise, nothing has changed. 
The database follows the table: 

     `CREATE TABLE budgets(
      ref INT NOT NULL AUTO_INCREMENT,
      amount FLOAT,
      date_start DATE,
      date_end DATE,
      user VARCHAR(100));`

Different methods have been created in accordance to the creation of this new database table: 
- getBudgetTable       =  gets the budget table from the database
- addBudget            = adds a budget to the budget table in the database
- deleteBudget         = deletes a budget from the budget table within the database
- modifyBudgetAmount   = modify the amount that the budget currently has within the database
- modifyBudgetEndDate  = modify the endDate of the budget within the database

### Packages we utilize 
* Gradle
* [GitHub Workflow](https://github.com/Weilei424/Wallet-Watcher/actions)
* CircelCI
* JUnit 5
* MySQL
* JDBC
* Microsoft Azure Database for MySQL
* Java Swing
* Java awt
* [JFreeChart](https://www.jfree.org/jfreechart/)
* [Flatlaf](https://www.formdev.com/flatlaf/themes/)


### UML 
[UML link](https://github.com/Weilei424/Wallet-Watcher/blob/8fd235c413cf221155718bff525dfe272e09301a/uml.png)