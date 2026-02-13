I am going to create a library system that will allow for 3 different users, the members, librarians and administrators. They will all have different abilities on what they can do. Below are the functional requirements for the members, librarians and administrators, and the non-functional requirements for everything:

Functions for members:
- Log in securely and view personal borrowing information
- Search for books by title or author 
- Check book availability 
- Borrow books (up to 5 at a time)
- Return books
- Reserve books that are currently on a loan 

Functions for librarians:
- Add books 
- Update book records 
- Remove books 
- Handle borrowing requests 
- Handle reservation requests 
- Generate reports (e.g. overdue book list)

Administrator functions: 
- Manage member accounts 
- Manage librarian accounts 
- Set borrowing time limits 
- Set late return penalties 

Non-functions:
- Members can borrow up to 5 books at once 
- Reservations expire after 3 days if the book hasn't been collected 
- Borrowing or reserving must be processed quickly 