## User:  
CLASS User  
username  
password  
name  
email  
role  

OUTPUT "Enter your username"  
INPUT username   
IF username DOES NOT EXIST THEN  
OUTPUT "Invalid username"  
ELSE   
OUTPUT "Enter your password"   
INPUT password   
IF password DOES NOT MATCH THEN   
OUTPUT "Invalid password"  
ELSE LOG IN  


