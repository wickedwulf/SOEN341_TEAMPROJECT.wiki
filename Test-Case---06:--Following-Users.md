### Description: 
Testing the functionality of the following users. When a user sees a post from another user, by clicking the "Follow" icon should be able to follow the owner of the post. And if the owner of the post has already been followed by the current user, clicking the "Unfollow" icon in the post should be able to unfollow the owner of the post.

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


