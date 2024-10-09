**_User Login:_**

_Initiatives:_
* Let users access their own personalized content and accounts
* Give people a means to return to a task they were working on.
* Keep users connected to the platform 



_Acceptance Criteria:_
* Is the content that shows up after login the same as the previous session? If the user logged in before, do we see a session in progress with content already when they login again?
* Is the user able to access and modify their own personalized content after login?
* User should be able to access only their account and nobody else’s and have an indication of that with an appropriate username shown after login. 


_Epics:_
*  Create a login form/page that will let users access content anytime
* Validate credentials and grant access upon matching credentials
* Let users reset forgotten credentials with authentication.

_Acceptance Criteria:_
* There needs to be an accessible form for login processes
* The credentials submitted need to match the credentials logged in a database from registration in order to authenticate the user. Check the database to verify
* There needs to be a button/link option to reset forgotten credentials by filling out another form for authentication

_Stories: (Persona + need + purpose)_
* “As George, I need to access my account so that I can view, manage, and save  content”
* “As Sam, I need to return to my activity at another time so that I can incrementally complete my task”
* “As Bob, I want to be able to recover my account so that I can keep my data secure”

_Acceptance Criteria:_

* In the user interface, there needs to be a page or section or place that enables the user to login
* User should be able to easily find/navigate to that login place
* There should be fields for the user to enter valid credentials to login
* Upon login, the user should be able to view desired content belonging to their account


**_User Registration:_**

_Initiatives:_
* Let users create & have their own accounts and means to access personalized content.
* There should be a means where people can become part of the system as an authorized user.
* Need to ensure users can uniquely identify themselves and use the system.

_Acceptance Criteria:_
* Upon registration, user should have access to the system and its unique content presented on screen.
* There should be an indication that the user was successfully registered and part of the system. Such as a popup message upon successful registration

_Epics:_
* Create a registration form/page that lets users create accounts.
* Add user registration details to database

_Acceptance Criteria:_
* Users should be able to type and submit custom but unique credentials to the database for registration .
* There needs to be a check for an existing user. If user exists, user cannot create the account. If user doesn’t exist, they can create the account. Query the database for this

_Stories: (Persona + need + purpose)_

* “As Max, I need an account so that I can access, manage, and save content”
* “As Carly, I need a personalized directory so that I can have control of whatever i come across”

_Acceptance Criteria:_

* In the user interface, there should be a page or section or place that enables the user to register an account
* User should be able to easily find/navigate to that register place
* There should be fields for the user to enter data to register
* Upon submitting registration form, user should be able to then login right after and access what is desired with a valid account
