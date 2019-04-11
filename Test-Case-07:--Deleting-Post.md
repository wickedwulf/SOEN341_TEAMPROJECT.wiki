### Description: 
Testing the functionality of deleting a post. There should be a little red cross icon for all the post made by the current, but not if the post does not below to the current user.  When the user clicks the red error icon in his/her own post, that post should be deleted.

| Test Case ID  |Tester's Name| Date Tested |Test Case State|
| :-----------: |:----------: |:----------: |:-------------:|
| TC-07         |William Cui  | 26-Mar-2019 |   Passed      |

#### Precondition:
- There are posts on the server and at least one of them is not posted by the current user
- User can log in to their own account 
- User can get into their home page
- User has at least one post

***

| ID  | GIVEN | TRIGGER | Expected Results| Actual Results|STATE|
| :-------------: |:------------- |:-------------|:-------------|:----|:----|
| TC-07.1 |There is at least one post made by the current user | When a post of the current user is displayed | That post should have a little red cross icon| As expected|Passed|
| TC-07.2 |There is at least one post made by the other users | When a post of the other users is displayed | That post should NOT have a little red cross icon| As expected|Passed|
| TC-07.3 |Seeing the post on site|Click the red cross in the current user's tweet|That post should be deleted| As expected|Passed|


