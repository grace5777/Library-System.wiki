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
1. menu() | option selection | search book | call searchBook() | 
<img width="368" height="239" alt="image" src="https://github.com/user-attachments/assets/5c93eda5-217c-46cb-b35d-97b2216d3c20" />
<img width="261" height="227" alt="image" src="https://github.com/user-attachments/assets/b43716a3-9494-4786-8978-e2a5109a450d" /> <br>

2. borrowBook() | borrow an available book | bookID = 1 | output that the book has been borrowed and the status has changed to borrowed | 
<img width="699" height="201" alt="image" src="https://github.com/user-attachments/assets/24e114e6-52b7-4cd5-809d-b9bddaf61afb" />
<img width="681" height="253" alt="image" src="https://github.com/user-attachments/assets/4e09663f-daa2-48ca-9db8-219decee89fd" /> <br>2

  
3. borrowBook() | borrow an unavailable book | bookID = 1 | output that book is unavailable | 
<img width="639" height="73" alt="image" src="https://github.com/user-attachments/assets/b28ed694-992d-4ffa-a23c-616c1fd1b0e4" />
<img width="685" height="253" alt="image" src="https://github.com/user-attachments/assets/110a8fcd-eea5-493e-892d-50c7eadd44a5" /> <br>
  
 
4. returnBook() | return a borrowed book | bookID = 1 | output that the book has been returned and the book status changes to available | 
<img width="606" height="147" alt="image" src="https://github.com/user-attachments/assets/26e195f5-a520-42e9-aac5-6b45fe1a94e2" />
<img width="400" height="242" alt="image" src="https://github.com/user-attachments/assets/c13210a6-f055-4b13-8d1e-0207673b3fa9" /> <br>

5. reserveBook() | reserve a book | bookID = 1 | output that the book has been reserved and change the status to reserved | 
<img width="687" height="252" alt="image" src="https://github.com/user-attachments/assets/bf1f83de-8ab8-4eb6-9aee-d3d486d39869" />
 
6. searchBook() | search for a existing book | title = "testing" | call displayBook() to display the book info | 
<img width="582" height="561" alt="image" src="https://github.com/user-attachments/assets/4c7c9795-4a8a-4b18-a82a-18e1850f4ba7" />
<img width="584" height="274" alt="image" src="https://github.com/user-attachments/assets/0a6578ce-67eb-46f6-abac-37fbb025ce0f" /> <br>
  
7. searchBook() | search for a book that doesn't exist | "fish" | output that no books were found | 
<img width="340" height="76" alt="image" src="https://github.com/user-attachments/assets/2410100f-2e63-406b-9c85-397f26e64dba" />
<img width="560" height="270" alt="image" src="https://github.com/user-attachments/assets/bd915070-1253-49a2-bb79-d5a41031b8cc" /> <br>     


## Admin Class   
FUNCTION | TEST CASE | INPUT | EXPEXTED RESULTS | ACTUAL RESULTS   
1. createAccount() | add a new user | user info | creates a new login | ACTUAL RESULTS   
2. deleteAccount() | delete a user | deletes a user login and removes it | ACTUAL RESULTS   
3. changeBorrowLimit() | set a new borrowing limit | 8 | changes the borrow limit to 8 | ACTUAL RESULTS   
4. assignRole() | change user role | username and the new role | changes the users role | ACTUAL RESULTS   