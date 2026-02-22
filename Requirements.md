## Functional Requirements 

### User login: 
Information: 
* Members, librarians and admins should be able to log in <br>

Scope: 
* Have a username and password 
* Access will be grated to the different roles based on the login information <br>

Assumption: 
* Users will have already registered and have an account <br>

<br>
### Book search:
Information:
* Members can search for books off of their title or author and see the availability status <br>

Scope:
* Displays the availability status (available, borrowed, reserved)
* Search is limited to the book name and author <br>
 
Assumption:
* All the book records are up to date <br>

### Book borrowing:
Information:
* Members are able to borrow books <br>
 
Scope: 
* Members are able to borrow up to 5 books at once <br>

Assumption:
* The members account hasn't reached the 5 book limit <br>

### Book returning:
Information:
* Members can return books they have borrowed <br>

Scope: 
* Allow the members to return the books they have borrowed <br> 

Assumption: 
* The system is correctly keeping tack of borrowed books <br>

### Book reservations:
Information:
* Members are able to reserve unavailable books <br> 
 
Scope: 
* Reservations are only possible if a book is currently unavailable <br>
 
Assumption:
* All reservations are entered into the system correctly <br> 

### Book management:
*Information: Librarians are able to add, update and remove books <br>

Scope:
* Librarians manage the book information and its availability status <br>
 
Assumption: 
* All books are labelled and saved properly <br>

### Overdue report:
Information:
* Librarians will have a generated list of overdue books <br>

Scope: 
* Generating a list of overdue books with all necessary information (member and book title) <br>

Assumption:
* All books were returned properly <br>

### Account management:
Information: 
* Admins can manage the accounts (create, edit and delete) member and librarian accounts <br> 

Scope:
* Admins will manage all of the accounts <br>

Assumption:
* All account changes are recorded accurately <br>

### Rule configuration:
Information: 
* Admins are able to set borrowing limits and late penalties <br>

Scope:
* Allows configuration for borrowing and penalties <br>

Assumption: 
* The system correctly saves and enforces updated rules <br>

### Automatic status update:
Information:
* The books status will automatically change based off of user actions <br>
 
Scope: 
* Updates the books status on if it has been borrowed, returned or reserved <br>

Assumption: 
* All borrowed and returned books are done correctly <br>

### Notification system:
Information:
* Sends notifications for due dates, reservation availably and overdue books <br> 

Scope: 
* Sends generated notifications to the users about due dates, reservation availability and overdue books <br>

Assumption:
* Users information is accurate and up to date <br> 


Non-functional: 
Performance 

Security 

Usability 

Testability 
