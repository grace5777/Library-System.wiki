## User Class  
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. getUsername() | retrieve username | "Grace5777" | "Grace5777" | 
<img width="395" height="57" alt="image" src="https://github.com/user-attachments/assets/ef2f5702-c338-4621-b3ff-24f307a0d4a8" />    
<img width="463" height="106" alt="image" src="https://github.com/user-attachments/assets/cc4fe930-9dc1-4d5d-9984-c167921d963c" />     
     
2. checkPassword() | incorrect password | "123" | 0 | ACTUAL RESULTS <br> 

3. checkPassword() | correct password | "password" | 1 | ACTUAL RESULTS <br>

4. getName() | retrieve name | "Grace" | "Grace" | 
<img width="385" height="55" alt="image" src="https://github.com/user-attachments/assets/076ef801-08ee-4092-af52-fd1ec776d265" />  
<img width="382" height="244" alt="image" src="https://github.com/user-attachments/assets/7fb66966-5e10-4414-ac26-c94aa857f301" />   <br>      
5. getUserID() | retrieve user ID | "22" | "22" | 
<img width="366" height="57" alt="image" src="https://github.com/user-attachments/assets/799a5bdd-fbe9-48a1-b6c4-ff1ad0c3f451" />   
<img width="463" height="106" alt="image" src="https://github.com/user-attachments/assets/7f138e11-ad47-4591-87c9-a8fb8f8662d3" />       <br>  
6. viewProfile() | display all the user info | user object with user ID, name, email | ID, name, email | 
<img width="530" height="177" alt="image" src="https://github.com/user-attachments/assets/0707920c-4843-43b5-bd11-364fd7a46aae" />   
<img width="323" height="343" alt="image" src="https://github.com/user-attachments/assets/1ccb6886-c442-464d-82a3-3997729fbf1b" />    <br>

    


## Librarian Class  
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. addBook() | adds a new book into the system | book details | book is added | ACTUAL RESULTS   
2. updateBook() | updates a books details | details that will be changed | details are updated | ACTUAL RESULTS    
3. removeBook() |  removes a book from the system | bookID | the book will be deleted | ACTUAL RESULTS  
4. updateBookStatus() | update the status of a book | new status | changes what the status of the book was | ACTUAL RESULTS   
5. generateReport() | generate a report of overdue books | select the option | makes a list of overdue books | provides a list of all overdue books | ACTUAL RESULTS    


## Member Class   
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. menu() | option selection | search book | call searchBook() | EXPECTED RESULTS   
2. borrowBook() | borrow an available book | bookID = 1 | output that the book has been borrowed and the status has changed to borrowed | ACTUAL RESULTS   
3. borrowBook() | borrow an unavailable book | bookID = 1 | output that book is unavailable | ACTUAL RESULTS   
4. returnBook() | return a borrowed book | bookID = 1 | output that the book has been returned and the book status changes to available | ACTUAL RESULT   
5. reserveBook() | reserve a book | bookID = 1 | output that the book has been reserved and change the status to reserved | ACTUAL RESULT  
6. searchBook() | search for a existing book | title = "testing" | call displayBook() to display the book info | ACTUAL RESULT   
7. searchBook() | search for a book that doesn't exist | "fish" | output that no books were found | ACTUAL RESULT      


## Admin Class   
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. createAccount() | add a new user | user info | creates a new login | ACTUAL RESULTS   
2. deleteAccount() | delete a user | deletes a user login and removes it | ACTUAL RESULTS   
3. changeBorrowLimit() | set a new borrowing limit | 8 | changes the borrow limit to 8 | ACTUAL RESULTS   
4. assignRole() | change user role | username and the new role | changes the users role | ACTUAL RESULTS   