1. Explain about Use case Testing with example
**answer:**
Use Case Testing is a testing technique where test cases are designed based on user actions (use cases) to verify the complete flow of the system.
->**It focuses on:**
           .End-to-end user scenarios
           .Real-time usage of the system
           .Business functionality
           .It is mainly based on Use Case Diagram from requirements.
-> **Use Case Testing for:**
            .To validate complete business flow
            .To ensure system works as expected from user perspective
            .To check interaction between modules
->**Example:**
   suppose we take a use case of user login where the user is already being registered
   user open the login page he enters username, password and clicks login
   system will validate his credentials and user is redirected to the dashboard

   if the credentials were invalid it would give an error message

->**Use Case Test Cases**
**TC ID	         Scenario	                     Expected Result**
TC01	   Login with valid credentials	     Redirect to dashboard
TC02	   Login with invalid password	     Show error message
TC03	    Login with empty fields	      Show required field message
   
