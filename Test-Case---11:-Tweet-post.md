# Description:
Testing the function of the tweet feature in the navigation bar, if the user does not enter the content user could not post the tweet. If User has the content, click encrypted content but not provide the encrypted key, their content is emoji-only. The user can post and see the content if proper content input and not encrypted content.

|Test Case ID 	|Tester's Name 	|Date Tested 	|Test Case State |
|---------------|---------------|---------------|----------------|
|TC-11    	|Kimchheng heng |29-Mar-2019 	|Passed          |

***

|ID        |   Given                   |    When                                   |     Then                               |
|----------|---------------------------|-------------------------------------------|------------------------------------|
|TC-01     |User login Using Post Tweet    |User Post the content                      |Click Post, success                     |
|TC-02     |User login Using Post Tweet    |User does not have content                 |Click Post, Not success                 |
|TC-03     |User login Using Post Tweet      |User Post the content, not encrypted key when click encrypt content  |Click Post, success but only emoji      |
