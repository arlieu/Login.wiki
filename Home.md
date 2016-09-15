# Login/Registration Application

### Dependencies: 
* bcrypt
* django.core.mail
* mysql.connector
* re
* Tkinter
* tkMessageBox

## Summary

### Registration

Accepts user information (last name, first name, email, username, password, confirmation password) in text fields. The application has a few requirements to decrease the likelihood of fake users or bots registering and enforce secure practices. 
* Username and email must be unique
* Username must be between 6-30 characters
* Password must be between 8-30 characters
* Password must contain both numbers and symbols
* Passwords entered in 'Password' and 'Confirm Password' must match
* Email validation (work in progress)

Once all requirements are fulfilled, the user's password is hashed and salted. Then the user's info and password are stored in the local database and can be compared for log ins. 

### Login (Work in Progress)
Accepts username or email and password. Verifies that username/email is in local database. Runs password through same hash and salt and verifies the user's identity. 

### Additional Requirements
Requires local mySQL database named 'Login' to be set up with table called 'reg'. Reg must have the following columns: 'lastName', 'firstName', 'userName', 'email', 'password'. The listed order must be preserved. 