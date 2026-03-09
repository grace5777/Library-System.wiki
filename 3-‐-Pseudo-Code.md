## User:   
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
