# Description:

Testing the functionality of the search, in the top right of the navigation bar. When the user login, they are able to find another user by ID. The user ID has to start with @.

***

|Test Case ID 	|Tester's Name 	|Date Tested 	|Test Case State|
|---------------|---------------|---------------|---------------|
|TC-12          |Kimchheng heng |28-Mar-2019    |	Passed  |

***

|ID 	|GIVEN 	|TRIGGER 	|Expected Results 	|Actual Results 	|STATE|
|-------|-------|---------------|-----------------------|-----------------------|-----|
|TC-12.1|User login and Using Search|Clicking search button with userID type in the textbox|Show the user information whom match the userID type in textbox|	As expected 	|Passed|
|TC-12.2|User login and Using Search|Clicking search button with userID or userID not start with @|Display User Not Found| 	As expected 	|Passed|