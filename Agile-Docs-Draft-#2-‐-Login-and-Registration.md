_**User Login:**_

_**Initiatives:**_

* Our initiative is to let users access their own personalized content and accounts, to ultimately keep them connected to the platform and returning. 


**_Acceptance Criteria:_**

* Is the content that shows up after login the same as the previous session? If the user logged in before, do we see a session in progress with content already when they login again?
* Is the user able to access and modify their own personalized content on the screen after entering credentials and hitting the login button?
* User should be able to access only their account and nobody else’s and have an indication of a successful login with an appropriate username displayed on the top left or right after login.

_**Epics:**_

* Create a login form/page that will let users access content anytime
* Validate credentials and grant access upon matching credentials
* Let users reset forgotten credentials with authentication.

_**Acceptance Criteria:**_

* There needs to be an accessible form for login processes; have something like a link to the login form page. 
* The credentials submitted need to match the credentials logged in a database from registration in order to authenticate the user. Check the database to verify
* There needs to be a button/link option that redirects to another form to reset forgotten credentials through authentication

_**Stories: (Persona + need + purpose)**_

* “As George, I need to access my account by logging in credentials on a form so that I can view, manage, and save content”
* “As Sam, I need to return to my activity at another time so that I can incrementally complete my task”
* “As Bob, I want to be able to recover my account through authentication by submitting a request in a form so that I can keep my data secure”

_**Acceptance Criteria:**_

* In the user interface, there needs to be a page/redirect or section or place that enables the user to login labeled something like "login" or "login page"
* There should be input fields for the user to enter valid credentials(username & password) to login
* Upon login, the user should be able to view desired content belonging to their account on screen after a successful redirect. 

_**User Registration:**_

_**Initiatives:**_

* Let users create & have their own accounts to access personalized content, uniquely identify themselves, & become part of the system as an authorized user to enjoy the benefits of membership

_**Acceptance Criteria:**_

* Upon registration, user should have the ability to login using such credentials and access unique content presented on screen.
* There should be an indication that the user was successfully registered and part of the system. Such as a popup message upon successful registration

_**Epics:**_

* Create a registration form/page that lets users create accounts.
* Add user registration details to database

_**Acceptance Criteria:**_

* Users should be able to type in the registration form fields and submit custom but unique credentials to the database for registration.
* There needs to be a check for an existing user. If user exists, user cannot create the account. If user doesn’t exist, they can create the account. Query the database for this. 

_**Stories: (Persona + need + purpose)**_

* “As Max, I need to create an account by entering and submitting my information on a form so that I can access, manage, and save content with a login later.”
* “As Carly, I need access to a personalized directory through creating an account so that I can have control of whatever i come across”

_**Acceptance Criteria:**_

* In the user interface, there should be a page or section or place  labeled something along the lines of "Register", "Register Account", etc. that enables the user to register an account
* User should be able to easily find/navigate to that register place with a hyperlink or by scrolling and finding it.
* There should be fields for the user, along with a submit button to enter data to register 
* Upon submitting registration form, user should be able to then login right after and access what is desired with a valid account
