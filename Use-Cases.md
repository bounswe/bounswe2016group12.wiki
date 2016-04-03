![Use Cases](https://github.com/bounswe/bounswe2016group12/blob/master/images/useCaseDiagram.png)


## UC #1: Sign Up

* _Actors_: Unregistered users (Guests).

* _Purpose_: Creating an account successfully.

* _Preconditions_: User shall not have an account before.

* _Steps_: 
 * Guest will enter the website.
 * Guest will press sign-up button.
 * Guest will fill required fields(account name, e-mail,country etc).
 * Guest will check password and user name format.
 * System will check user name is not registered before.
 * Guest will press create account button.

* _Postconditions_:
 * Either password or user name format has incorrect format, account creation cannot be completed until correct format appears.
 * If username exists in the system, creation cannot be completed.
 * After these steps are completed, a verification mail will be sent to user e-mail. After verification, creating the account will be completed.

## UC #2: Login

 * _Actors_: Registered users.

 * _Goal_: Successfully logging in into user account.

 * _Preconditions_: User shall have an account.

 * _Steps_:
  * User will open the website.
  * User will press log-in part.
  * User will type username/e-mail and password.
  * System will check the (e-mail/username - password) tuple.

 * _Postconditions_:

  * If the tuple matches, then user will be able to get in his/her account.
  * Either password or e-mail/username does not match, the system will notify the user that "Username/password does not match".

## UC #3: Forgot Password

* _Actors_: Registered users.

* _Purpose_: Enabling user to reaccess his/her account.

* _Preconditions_: User's username/password combination does not match.

* _Steps_:
 * User will click on "Forgot password" tab.
 * User will type the e-mail in the tab.
 * System will send the temporary password and current username to user's e-mail.
 * User will login with it if combination matches.
 * System will check the password format.

* _Postconditions_:
 * If user/password combination matches, then user will change his/her own password.
 * Either password or e-mail/username does not match, the system will notify the user that "Username/password does not match".

## UC #4: Search

* _Actors_: Registered users and guests.

* _Purpose_: Searching successfully with tag or keyword.

* _Preconditions_: User shall enter the website.

* _Steps_:

 * Users will type the keyword or tag in the search tab.
 * System will check for possible duplicates and will give appropriate results to users.

* _Postconditions_:
 * Users and guests should see the results related to keywords.

## UC #5: Changing Profile

* _Actors_: Registered users.

* _Purpose_: Successfully changing the information about the profile.

* _Preconditions_:
 * User shall register the system.
 * User shall be logged into account.

* _Steps_:
 * User will click on the profile tab.
 * In the profile page, user will edit information about himself/herself.
 * User will save them by clicking on save button.

* _Postconditions_:
 * System will save the changes.

## View Posts

* _Actors_: Registered users and guests.

* _Purpose_: Viewing comments,tags, videos etc about the post successfully.

* _Preconditions_: User shall enter the website.

* _Steps_:
 * Users will be able to see all videos, comments, photos etc. about the post.

* _Postcondition_: No postcondition.

## UC #6: Create Posts

* _Actors_: Registered users.

* _Purpose_: Creating a post with or without adding videos, photos etc. successfully.

* _Preconditions_: User shall log in the account.

* _Steps_:
 * User will write comments.
 * Optionally user can add videos, pictures, other comments or tags etc.
 * User will click on create post button.
 * System will check video, picture limits in terms of memory.

* _Postconditions_:
 * If optional elements are under bounds, post will be successfully created otherwise the system will notify user that "The memory of video or music is X MB".

## UC #7: Edit Posts

* _Actors_: Registered users.

* _Purpose_: Editing a post successfully.

* _Preconditions_:
 * User shall log in the account.

* _Steps_:
 * User will click on "Edit" tab for which post will be changed.
 * User will add/remove comments, materials, etc.
 * System will check the limits.

* _Postconditions_:
 * It has the same postcondition with Create Post.

## UC #8: Edit Comments

* _Actors_: Registered users.

* _Purpose_: Editing a comment successfully.

* _Preconditions_:
 * User shall log in the account.

* _Steps_:
 * User will click on "Edit" tab for which comment will be changed.
 * User will add/remove links,sentences, etc. to the comment.
 * System will check the limits.

* _Postconditions_:
 * It has the same postcondition with Edit Post.

## UC #9: Report Posts

* _Actors_: Registered users.

* _Purpose_: Reporting posts violating ethical issues, etc.

* _Preconditions_:
 * User shall log in the account.

* _Steps_:
 * User will see the post.
 * User will click on "Report post" button.
 * User can write a reason as optional.
 * User will click on "Send" button.

* _Postconditions_:
 * The system admin will check the request.
 * Admin will remove the post if it has a violation issue.

## UC #10: Report Comments

* _Actors_: Registered users.

* _Purpose_: Reporting comments violating ethical issues, etc.

* _Preconditions_:
 * User shall log in the account.

* _Steps_:
 * User will see the post.
 * User will click on "Report comment" button.
 * User can write a reason as optional.
 * User will click on "Send" button.

* _Postconditions_:
 * The system admin will check the request.
 * Admin will remove the comment if it has a violation issue.

## UC #11: Delete posts

 * _Actors_:Admins of the system.

 * _Goals_: Deleting post/posts have violation issues.

 * _Preconditions_:
  * The post must be reported.
  * Admin shall find the post inappropriate.
 
 * _Steps_:
  * Admin will click on the post.
  * Admin will check the delete option.
  * Admin will approve that.
 
 * _Postconditions_:
  * Admin removed the post and it becomes invisible for users.

## UC #12: Delete comments

 * _Actors_:Admins of the system.

 * _Goals_: Deleting comment/comments have violation issues.

 * _Preconditions_:
  * The comment must be reported.
  * Admin shall find the comment inappropriate.
 
 * _Steps_:
  * Admin will click on the comment.
  * Admin will check the delete option.
  * Admin will approve that.
 
 * _Postconditions_:
  * Admin removed the comment and it becomes invisible for users.

## UC #13: Ban user
 
 * _Actors_: Admins.
 
 * _Goals_: Removing an user violating rules.

 * _Preconditions_:

  * The user must be reported by another user.
  * Admin shall agree that user has inappropriate issues.

* _Steps_:

 * Admin will see the report.
 * Admin will use ban button.

* _Postconditions_:
 
 * The user will be banned and the user will not be visible anymore.
 * His account details put into a blacklist in the system.

## UC #14: Up/Down vote for a post/comment

* _Actors_: Registered users.

* _Goal_: Voting the post/comment successfully.

* _Precondition_: User shall be logged in.

* _Steps_:

 * User will see the post/comment.
 * User will click on either up or down button for a post/comment.
 * System will save the changes.

* _Postconditions_: There is no postcondition.

## UC #15: Sorting comments

* _Actors_: Registered users.

* _Goal_: Sorting comments based on either voting or time based in a post successfully.

* _Precondition_: User shall be logged in.

* _Steps_:

 * User will be able to see the post.
 * User will click on the sort button.
 * User will choose either time or vote base option.
 * System will implement the sorting algorithm in behind.

* _Postconditions_: 

 * System will show the new results to the user.

## UC #16: Follow User

* _Actors_: Registered users.

* _Goal_: Following a user successfully.

* _Precondition_: User shall be logged in.

* _Steps_: 
 
 * User will click on the user's profile page link which will be followed.

 * On the profile page, user will click on the follow button.
 
 * The system will inform that "Following completed".

* _Postconditions_: All things about the user will appear when posted.