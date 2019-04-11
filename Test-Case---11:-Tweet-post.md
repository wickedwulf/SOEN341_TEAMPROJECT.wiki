# Description:
Testing the function of the tweet feature in the navigation bar, if the user does not enter the content user could not post the tweet. If User has the content, click encrypted content but not provide the encrypted key, their content is emoji-only. The user can post and see the content if proper content input and not encrypted content.

|Test Case ID 	|Tester's Name 	|Date Tested 	|Test Case State |
|---------------|---------------|---------------|----------------|
|TC-11    	|Kimchheng heng |29-Mar-2019 	|Passed          |

***
|ID 	|GIVEN 	|TRIGGER 	|Expected Results 	|Actual Results 	|STATE|
|-------|-------|---------------|-----------------------|-----------------------|-----|
|TC11.01|User login and want to use Post Tweet |Click on the Tweet Button on the navigation bar|The toggle allows users to enter content or encrypted the content, if User does not enter the content|User cannot post the tweet|Pass|
|TC11.02|User login and want to use Post Tweet |Click on the Tweet Button on the navigation bar|The toggle allows users to enter content or encrypted the content, if User enters the content, click the encrypted content does not enter the key|User can post the tweet but other users see their content is emoji only|Pass|
|TC11.03|User login and want to use Post Tweet |Click on the Tweet Button on the navigation bar|The toggle allows users to enter content or encrypted the content. If User enter the content and not click the encrypted |User can post and see their content in the latest tweet and profile|Pass|
