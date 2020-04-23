![use case diagram](https://i.imgur.com/6NeD8JL.jpg)

# Use case template
### Name: searching by value 
* Brief Description: search for an entry using various search filters
* Actors: guest and database
* Preconditions: none
* Basic Flow: user goes to the search section, enters the name of the persona and clicks 'Search' 
* Alternative Flow: user goes to the search section, chooses a search filter and clicks 'Search'
* Post Conditions: none

### Name: logging into management platform
* Brief Description: entry to management platform by username and password
* Actors: administrator and database
* Preconditions: the user is a registered administrator
* Basic Flow: user goes to sign in section, enters correct username and password, and clicks ‘Sign In’
* Alternative Flow: user will be redirected to a google account log in
* Post Conditions: administrator will be logged in

### Name: add new entry
* Brief Description: adding a new entry to the database 
* Actors: administrator and database 
* Preconditions: administrator is logged in to the system
* Basic Flow: administrator clicks ‘Add Entry’ in order to create a new entry in the database and clicks ‘Submit’
* Alternative Flow: none
* Post Conditions: none

### Name: edit entry 
* Brief Description: ability to edit an existing entry in the database
* Actors: administrator and database
* Preconditions: administrator is logged in to the system
* Basic Flow: administrator finds an entry to alter then clicks ‘Edit Entry’ in order to edit or delete the entry in the database and clicks ‘Submit’
* Alternative Flow: none
* Post Conditions: none

### Name: add manager
* Brief Description: ability to add a new manager to the application
* Actors: administrator and database
* Preconditions: administrator is logged in to the system
* Basic Flow: administrator clicks ‘Add Manager’ and adds user name and mail of a new manager to the application
* Alternative Flow: none
* Post Conditions: a mail is sent to the new manager that will have administrator permissions after creating a password

### Name: log out
* Brief Description: logging out from the management platform
* Actors: administrator and database
* Preconditions: administrator is logged in to the system
* Basic Flow: administrator clicks ‘Log Out’
* Alternative Flow: The administrator closes the browser tab 
* Post Conditions: administrator is logged out




