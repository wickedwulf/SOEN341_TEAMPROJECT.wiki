### Description: 
Testing the functionality of the view toggle button in the top middle of the user home page, right beneath the navigation bar. When the user is in the "Latest Tweets" view, the site should display the latest tweets of the entire server, and,if the user clicks the toggle button, the site should change to the "Following" view where it displays only the tweets posted by users who are followed by the current user. And vice versa.

| Test Case ID  |Tester's Name| Date Tested |Test Case State|
| :-----------: |:----------: |:----------: |:-------------:|
| TC-06         |Yanzhen Li  | 15-Mar-2019 |   Passed      |

#### Precondition:
- There are more than one user in the server
- There is at least one post which is now posted by the current user
- Users can log in to their own account 
- Users can get into their home page
- Users can see at least one post which is now posted by the current user

***

| ID  | GIVEN | TRIGGER | Expected Results| Actual Results|STATE|
| :-------------: |:------------- |:-------------|:-------------|:----|:----|
| TC-06.1 | There is a post| Click the button(a man with star)on a tweet|In the Following area, all the tweets that the author posted will appear.| As expected|Passed|
| TC-06.2 | There is a post| Click the button(a man with ‘x’) in the options of a tweet|The tweet in the Following area will disappear| As expected|Passed|


