# Iteration 2 Release of Wallet Watcher
## User Interface Package
Additions: 
* Signup Page
* Login 
* Nav page
* Data viewing and adding forms

> ### Signup Page
> A signup page was made to allow the user to create an account assuming they entered a unique username not present in the database. It functions using multiple JTextFields, applying getText() on them and verifying the username is unique within the db.  This allows for account creation. 

> ### Login 
> Verification was added to the login so different users can login assuming their account has been created. This was done using the DBUtil.checkuser() method. 
 
> ### Nav Page
> This is a redirect page that allows you to go from page to page using different buttons. 

> ### Data viewing and adding forms
> Consisted of the ExpensePage, ExpensePageForm, BillPlanner, displayAllUsersThese. These data view and adding forms pages are all essentially the same files however, the sql queries to display the tables are different. These files display the expenses, bills and users respectively. These are all connected to db to display the user details. You can effectively add items as well to the db. 

> ### Implementation details
> All these pages were implemented with methods from the DBUtil class as well as a lot of action listeners to the buttons and components. The UI's were implemented with a variety of different layouts. 

> ### Problems encountered
> The main problem that was encountered in this phase was an stack overflow error with pages. If you instantiated references to other pages that were made in the constructor  a stack overflow error would occur assuming they were referring to each other. This was solved by putting them in action listeners (the constructors to the new objects) and disposing of old pages rather than making them invisible. This also made the app run alot better cause not as many pages needed to load. 

***
## Persistence Package
The database consisted of two separate tables in general: 
table of ledger items (each user account has its own ledger item table): 
> ```
>CREATE TABLE ledger_template(
>     ref INT NOT NULL AUTO_INCREMENT,
>     username VARCHAR(100),
>     item VARCHAR(20),
>     note VARCHAR(50),
>     tag ENUM('bill', 'expense', 'earning', 'investment', 'stock', 'misc', 'card'),
>     amount FLOAT,
>     interest_rate FLOAT,
>     interest FLOAT,
>     recur BOOL,
>     category VARCHAR(20),
>     date_start DATE,
>     PRIMARY KEY(ref)
>     );
table of users (storage of user account information):
> ```
> CREATE TABLE users(
>     ref INT AUTO_INCREMENT,
>     username VARCHAR(100),
>     hashcode VARCHAR(200),
>     salt VARCHAR(100),
>     firstname VARCHAR(20),
>     lastname VARCHAR(20),
>     acctype VARCHAR(10),
>     PRIMARY KEY(ref)
>     );

The table of users was single use however, the table of ledgeritems was created for each user that was made. 

### DBUtil static class
The DBUtil page consisted of a lot of static methods to modify the database: 
### createUser
> Check if username is unique first. If username is unique, store user's information (password encrypted) in the *users* table. Also creates a new *ledger item* table to store all the ledger items data.
### deleteUser
> Delete user information from *users* table, also delete user's *ledger item table*.
### validateUser
> Validation for the input password.
### insert
> Insert a row in an *ledger item* table using prepared statement, allows customized MySQL statement to minimize code duplication.
### delete
> Delete a row from an *ledger item* table.
### query
> Query from an *ledger item* table using prepared statement, allows customized MySQL statement to minimize code duplication. Return the result using Java Swing JTable.
### update
> Update a row from an *ledger item* table.

### Unit Testing
Automated testing using Gradle and CircleCI.

***
### Tools & APIs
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
[U_ML2.pdf](https://github.com/Weilei424/Wallet-Watcher/files/10944078/U_ML2.pdf)

