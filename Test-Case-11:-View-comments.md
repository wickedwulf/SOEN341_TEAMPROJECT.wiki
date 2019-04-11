### Description: 
Testing the functionality of the view reading comments of a post. When a user clicks the "View comment" icon under each post, the replies of that post should be displayed. And on the second click, the replies of that post should collapse and be hidden.

| Test Case ID  |Tester's Name| Date Tested |Test Case State|
| :-----------: |:----------: |:----------: |:-------------:|
| TC-11         |William Cui  | 29-Mar-2019 |   Passed      |


#### Precondition:
- There is at least one post in the server
- Users can log in to their own account 
- Users can see at least one post
- The post(s) that users see has/have been replied


***

| ID  | GIVEN | TRIGGER | Expected Results| Actual Results|STATE|
| :-------------: |:------------- |:-------------|:-------------|:----|:----|
| TC-11.1 | The post is not displaying the replies| Clicking "View comment" icon in this post |All replies of this post should be displayed in the same block| As expected|Passed|
| TC-11.2 | The post is having the replies on display| Clicking "View comment" icon in this post |Replies of this post should be hidden| As expected|Passed|
