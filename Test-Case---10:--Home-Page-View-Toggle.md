### Description: 
Testing the functionality of the view toggle button in the top middle of the user home page, right beneath the navigation bar. When the user is in the "Latest Tweets" view, the site should display the latest tweets of the entire server, and,if the user clicks the toggle button, the site should change to the "Following" view where it displays only the tweets posted by users who are followed by the current user. And vice versa.

| Test Case ID  |Tester's Name| Date Tested |Test Case State|
| :-----------: |:----------: |:----------: |:-------------:|
| TC-10         |William Cui  | 27-Mar-2019 |   Passed      |

#### Precondition:
- Users can log in to their own account 
- Users can get into their home page

***

| ID  | GIVEN | TRIGGER | Expected Results| Actual Results|STATE|
| :-------------: |:------------- |:-------------|:-------------|:----|:----|
| TC-10.1 | User in the home page using "Latest Tweets" view| Clicking toggle button "Following"|Website goes to "Following" view| As expected|Passed|
| TC-10.2 | User in the home page using "Following" view| Clicking toggle button "Latest Tweets"|Website goes to "Latest Tweets" view| As expected|Passed|


