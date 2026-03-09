## User      
### Login  
INPUT username  
INPUT password  
START IF  
IF username is saved in userFile THEN CONTINUE   
ELSE OUTPUT "Invalid username"  
END IF  
START IF IF password matches the password associated with the username THEN LOGIN   
ELSE OUTPUT "Invalid password"  
END IF   

### Logout   
LOGOUT AND RETURN TO THE LOGIN   

### View profile   
OUTPUT name*   
OUTPUT username*  
OUTPUT userID*  
OUTPUT email*  
OUTPUT role*  

### Update profile   
OUTPUT select option to edit   
OUTPUT name   
OUTPUT email   
INPUT new value*  
START IF   
IF new value* = NOT VALID THEN   
OUTPUT "It's not valid"  
ELSE IF new value* = EMPTY THEN  
OUTPUT "Can't be empty"  
ELSE UPDATE CHOSEN OPTION WITH new value*  
END IF  


## Librarian   
### Update book record  
CHOICE:
* Add book   
* Edit book status    

START IF   
IF choice* = "Add book" THEN   
INPUT book details*  
ELSE SELECT book* FROM selected users list*  
INPUT new book status*  

### Add book   
INPUT title*  
INPUT author*  
INPUT bookID*  
INPUT genre*  
INPUT status*  
INPUT dateAdded*    
CREATE A BOOK OBJECT* WITH THIS INFO  

### Update book  
INPUT new book status*  
UPDATE book status* TO new book status*  

### Remove book  
REMOVE book* object pointer   
SET book object to NULL  
DESTROY BOOK* OBJECT   

### View book record  
INPUT userID*  
OUTPUT list of books borrowed* BY THIS USER  

### View borrow requests   
OUTPUT list of borrow requests*  

### Reservation requests  
OUTPUT list of reservation requests*  

### Generate report   
OUTPUT list of currently overdue books*  
