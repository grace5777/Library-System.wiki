## Functional Requirements 

### User login 
Information: 
* Members, librarians and admins should be able to log in <br>

Scope: 
* Have a username and password 
* Access will be grated to the different roles based on the login information <br>

Assumption: 
* Users will have already registered and have an account <br>

### Book search
Information:
* Members can search for books off of their title or author and see the availability status <br>

Scope:
* Displays the availability status (available, borrowed, reserved)
* Search is limited to the book name and author <br>
 
Assumption:
* All the book records are up to date <br>

### Book borrowing
Information:
* Members are able to borrow books <br>
 
Scope: 
* Members are able to borrow up to 5 books at once unless the admin has changed their personal limit <br>

Assumption:
* The members account hasn't reached the book limit <br>

### Book returning
Information:
* Members can return books they have borrowed <br>

Scope: 
* Allow the members to return the books they have borrowed <br> 

Assumption: 
* The system is correctly keeping tack of borrowed books <br>

### Book reservations
Information:
* Members are able to reserve unavailable books <br> 
 
Scope: 
* Reservations are only possible if a book is currently unavailable <br>
 
Assumption:
* All reservations are entered into the system correctly <br> 

### Book management
* Information: Librarians are able to add, update and remove books <br>

Scope:
* Librarians manage the book information ( add, update and remove books) and its availability status <br>
 
Assumption: 
* All books are labelled and saved properly <br>

### Overdue report
Information:
* Librarians will have a generated list of overdue books <br>

Scope: 
* Generating a list of overdue books with all necessary information (member and book title) <br>

Assumption:
* List will include every overdue book <br>

### Account management
Information: 
* Admins can manage the accounts (create, edit and delete) member and librarian accounts <br> 

Scope:
* Admins will manage all of the accounts <br>

Assumption:
* All account changes are recorded accurately <br>

### Rule configuration
Information: 
* Admins are able to set borrowing limits and late penalties <br>

Scope:
* Allows configuration for borrowing and penalties <br>

Assumption: 
* The system correctly saves and enforces updated rules <br>

### Automatic status update
Information:
* The books status will automatically change based off of user actions <br>
 
Scope: 
* Updates the books status on if it has been borrowed, returned or reserved <br>

Assumption: 
* All borrowed and returned books are done correctly <br>

### Notification system
Information:
* Sends notifications for due dates, reservation availably and overdue books <br> 

Scope: 
* Sends generated notifications to the users about due dates, reservation availability and overdue books <br>

Assumption:
* Users information is accurate and up to date <br> 


## Non-functional 
### Performance 
Information:
* The borrowing and reserving actions should be completed quickly so that members get a short response time 
* Updating books features for librarians should have a quick response time as well, so that necessary information about the books is updated as soon as it can be 
* Admins should have a quick response time to deal with any issues with the system <br>

Scope: 
* Applies to all the actions and features related to a role <br>

Assumption:
* The hardware is able to handle the expected user traffic <br>

### Security
Information:
* Users passwords will be stored securely to protect their data <br>

Scope:
* Passwords are stored with an encryption method <br>

Assumption: 
* Hashing algorithms are used <br>

### Usability 
Information:
* Clear interfaces are used to make sure easy access for everyone <br>

Scope:
* There are role specific interfaces that have clear navigation <br>

Assumption: 
* Layout is consistent across the different roles (member, librarian, admin) <br>


### Testability 
Information: 
* How much the system supports testing <br>

Scope:
* The system supports integration and unit testing <br>

Assumption:
* Testing environments are available <br>