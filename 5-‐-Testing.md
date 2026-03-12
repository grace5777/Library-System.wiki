## User Class  
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. getUsername() | retrieve username | "Grace" | "Grace" | ACTUAL RESULTS  
2. checkPassword() | incorrect password | "123" | 0 | ACTUAL RESULTS 
3. checkPassword() | correct password | "password" | 1 | ACTUAL RESULTS 
4. Get name  
5. Get email  
6. Get userID  


## Librarian Class  
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. addBook() | adds a new book into the system | book details | book is added | ACTUAL RESULTS   
2. updateBook() | updates a books deatils | details that will be changed | details are updated | ACTUAL RESULTS    
3. removeBook() |  removes a book from the system | bookID | the book will be deleted | ACTUAL RESULTS  
4. updateBookStatus() | update the status of a book | new status | changes what the status of the book was | ACTUAL RESULTS   
5. generateReport() | generate a report of overdue books | select the option | makes a list of overdue books | provides a list of all overdue books | ACTUAL RESULTS    