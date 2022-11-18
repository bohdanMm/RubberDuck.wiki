## Overview
Each user will be identified based on user account, created and stored in the system. Thus, each user shall pass the registration procedure. 
When opening the web application in the browser, the "Registration" button will be available to the user when clicking on it, the transition to the registration form will take place. On this form, the user must enter an e-mail address and a password. He will then be redirected to a page where he will fill in his body metrics to calculate his BMI.
When opening the web application in the browser, the "Login" button will be available to the user. Clicking on it will take you to the login form. On this form, the user must enter an e-mail address and a password. After that, he will be redirected to a page where his menu will be displayed.
## Requirements:
1.	The password must be no shorter than 8 characters and must contain at least one number and at least one letter.
2.	The registration button is available only when all fields are filled.
3.	Upon the registration procedure, if user with e-mail address provided already exists, an error message will be displayed.
4.	The registration button is only visible when the user is not logged in.
5.	Every user must have his own ID in the system.
6.	Upon logging in to the system, if user with e-mail entered has not yet been registered, an error message will be displayed with an offer to register.

## Procedures:
1.	Registration in the system: it is necessary to fill in login data (e-mail address and password) and user metrics (height, weight, age and gender), based on which the human body mass index and the daily calorie norm will be calculated. Also, after completing the registration, the menu for the user twill be automatically selected.
2.	Logging into the system: it is needed to fill in user account data (e-mail and password), and if the user with such data was registered, then the login to the system will take place.

## Security requirements:
1.	Security will be provided by user authorization in the system. This will be implemented using a JWT token, the client side will attach this token to each request so that the server side knows exactly which user made the request.
