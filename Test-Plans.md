## TC #01

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | High/Medium/Low |
| Module Name          | Authorization |
| Test Title           | Signing up with a valid email and password |
| Purpose              | To test if a user will be able to sign up with a valid email and password. |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.1. |

#### Preconditions
None

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the sign-up page.</ol> | | <ol><li>Registration form with an email and a password field should appear.<li>Form should be submittable.</ol> | | |
| 2 | <ol><li>Enter a random valid email address. May use the following: [Comparing E-mail Address Validating Regular Expressions](https://fightingforalostcause.net/content/misc/2006/compare-email-regex.php)<li>Enter a random valid password. Specifications are TBD.<li>Submit the form.</ol> | <ol><li>Email address<li>Password</ol>| <ol><li>Form should get accepted.<li>Account should get created and should be ready to get activated.</ol> | | |

## TC #02

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Logging in with credentials |
| Purpose              | To test if a member will be able to log in. |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.2. |

#### Preconditions
* There should be active accounts along with their associated emails and passwords.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the log-in page.</ol> | | <ol><li>Log-in form with an email and a password field should appear.<li>Form should be submittable.</ol> | | |
| 2 | <ol><li>Pick an account.<li>Enter its associated email to the email field.<li>Enter its associated password to the password field.<li>Submit the form.</ol> | <ol><li>Email address<li>Password (matching email)</ol> | <ol><li>Form should get accepted.<li>Application should now have elements indicating that the user is now logged in.</ol> | | |

## TC #03

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Recover account with forgotten password |
| Purpose              | To test if it is possible to recover an account with a forgotten password |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.3. |

#### Preconditions
* There should be active user accounts.
* Email accounts associated with the user accounts should be in reach.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the log-in page.</ol> | | <ol><li>A link should read "password recovery", "forgot my password" or something similar. Specifications are TBD.</ol> | | |
| 2 | <ol><li>Navigate to the password recovery form.</ol> | | <ol><li>A form with email field should appear.<li>Some text should inform the user about the recovery process.</ol> | | |
| 3 | <ol><li>Provide the email associated with the account and submit the form.</ol> | <ol>Email address</ol> | <ol><li>Application shall create a page with a form to change the password of the associated account.<li>Application shall send an email to the associated account with the link to this page.<li>Success message should appear.<li>User should be informed about how to proceed.</ol> | | |
| 4 | <ol><li>Follow the link on the email.</ol> | <ol><li>Link</ol> | <ol><li>A form to change the password of the associated account shall appear.</ol> | | |
| 5 | <ol><li>Put down a password, different than the previous one if possible, into the field.<li>Submit the form.</ol> | | <ol><li>Success message shall appear.</ol> | | |
| 6 | <ol><li>Navigate back to the log-in page and log in with the email and the new password.</ol> | | <ol><li>Log-in should be successful.</ol> | | |

## TC #04

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Log out |
| Purpose              | To test if it is possible to log out |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.1.4. |

#### Preconditions
* User should be logged in.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Log out.</ol> | | <ol><li>Application should now have less elements indicating that it is being viewed by a guest.</ol> | | |

## TC #05

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing questions and answers as a guest |
| Purpose              | To test if a guest user can view the questions and answers |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.1. |

#### Preconditions
* User should __not__ be logged in.
* There should be a question which is known to have an answer.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the question known to have an answer.</ol> | | <ol><li>Content related to the specific question should appear.<li>Question and its answer should be viewable.</ol> | | |

## TC #06

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing URLs as a guest |
| Purpose              | To test if a guest user can view the URL |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.2. |

#### Preconditions
* User should __not__ be logged in.
* There should be a post which is known to have a URL.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the post known to have a URL.</ol> | | <ol><li>The URL within the post should at least be viewable.</ol> | | |

 *  Postconditions:
   * 1: Navigate to the post known to have a URL.
     * The URL within the post should at least be viewable.

## TC #07

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing multimedia as a guest |
| Purpose              | To test if a guest user can view the multimedia content |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.2. |

#### Preconditions
* User should __not__ be logged in.
* There should be some posts A<sub>k</sub> which are known to have various types of multimedia content.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 (loop) | <ol><li>For k from 1 to n, navigate to the post A<sub>k</sub> known to have some multimedia content.</ol> | | <ol><li>The multimedia content within all of the posts should be viewable.</ol> | | |

## TC #08

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing the trending topics as a guest |
| Purpose              | To test if a guest user can view the trending topics |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.3. |

#### Preconditions
* User should __not__ be logged in.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the homepage.</ol> | | <ol><li>Trending topics should be viewable.</ol> | | |

## TC #09

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Reporting a post to be inappropriate as a member |
| Purpose              | To test if a member user can report a post to be inappropriate |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.1. |

#### Preconditions
* User should be logged in.
* There should be a post.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to any post.</ol> | | <ol><li>Post should be on the view with a report facility in the vicinity.</ol> | | |
| 2 | <ol><li>Activate the report facility.</ol> | | <ol><li>A form to provide inquiry details should appear.</ol> | | |
| 3 | <ol><li>Fill the form with some not-necessarily-correct information and submit the report.</ol> | | <ol><li>Success message should appear, possibly after a confirmation for the submission.</ol> | | |

## TC #10

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Providing personal information as a member |
| Purpose              | To test if a member user can provide their personal information on their profile page |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.2. and 1.2.2.4. |

#### Preconditions
* User should be logged in.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the user's profile page.</ol> | | <ol><li>The profile page of the user should appear.<li>There should be a facility to edit.</ol> | | |
| 2 | <ol><li>Activate the editing facility.</ol> | | <ol><li>The profile page should now be editable.<li>There should be a facility to submit changes.</ol> | | |
| 3 | <ol><li>Make some not-necessarily-meaningful changes, and submit.</ol> | | <ol><li>The profile page of the user should appear with the new information.</ol> | | |

## TC #11

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Providing a profile picture as a member |
| Purpose              | To test if a member user can provide a picture for their profile |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.3. |

#### Preconditions
* User should be logged in.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the user's profile page.</ol> | | <ol><li>The profile page of the user should appear.<li>There should be a facility to change the profile picture.</ol> | | |
| 2 | <ol><li>Activate the facility for changing the profile picture.</ol> | | <ol><li>There should be a dialog to provide a new profile picture.</ol> | | |
| 3 | <ol><li>Provide a new profile picture.</ol> | | <ol><li>The dialog form should now be submittable.</ol> | | |
| 4 | <ol><li>Submit the dialog form.</ol> | | <ol><li>The profile page of the user should appear with the new profile picture.</ol> | | |

## TC #12

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Member deleting their account |
| Purpose              | To test if a member user can delete their account |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.5. |

#### Preconditions
* User should be logged in.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the account's control panel.</ol> | | <ol><li>The control panel of the user's account should appear.<li>There should be a facility to delete the account.</ol> | | |
| 2 | <ol><li>Use the facility to delete the account.</ol> | | <ol><li>A dialog of confirmation should appear.</ol> | | |
| 3 | <ol><li>Confirm the deletion request.</ol> | | <ol><li>The user should now be logged out and redirected to the homepage.</ol> | | |

## TC #13

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Recommendations related to a member user's contributions |
| Purpose              | To see if the recommendations provided to a user are related with their contributions |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.6. |

#### Preconditions
* User should be logged in.
* The previous contributions of the user should be known.

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the recommended titles for the user.</ol> | | <ol><li>The recommended tags and questions for the user should be in view.<li>The recommended tags and questions should be related to the previous contributions of the user.</ol> | | |

## TC #14

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | High |
| Module Name          | Searching |
| Test Title           | Searching with tags. |
| Purpose              | To test that the website gives the appropriate results via searching. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 1.3.1.1. |

#### Preconditions
None

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Search a tag that has results within database.</ol> | <ol><li>A tag with results</ol> | <ol><li>Expected results show up according to the search algorithm.</ol> | | |
| 2 | <ol><li>Search a tag that does have results in database.</ol> | <ol><li>A tag without results</ol> | <ol><li>"No results found" shows up.</ol> | | |

## TC #15

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Low(For this course). |
| Module Name          | Relations. |
| Test Title           | Adding relations between topics. |
| Purpose              | To check that relations between topics are successfully added. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 1.2.2.17 |

#### Preconditions
* User should be registered to the system.
* User is on homepage.


| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Choose graph.</ol> | <ol><li>Trigger input (press on graph etc)</ol> | <ol><li>"Make relation input" shows up (button, page etc).</ol> | | |
| 2 | <ol><li>Create relation.</ol> | <ol><li>Trigger input (make relation button etc)</ol> | <ol><li>A form to fill about the relation comes up.</ol> | | |
| 3 | <ol><li>Fill the form with fields "topic", "link" and "relation" and submit.</ol> | <ol><li>A topic<li>A link to topic<li>A relation<li>Trigger input (submit button etc)</ol> | <ol><li>New relation is seen on graph.</ol> | | |

## TC #16

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Low(For this course). |
| Module Name          | Voting |
| Test Title           | Up/down voting topics. |
| Purpose              | To confirm that voting mechanism works. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 1.4.1 |

#### Preconditions
* User should be registered to the system.

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Upvote a question</ol> | <ol><li>A topic<li>Upvote count of topic<li>Downvote count of topic<li>Vote count of topic<li>Trigger input (button etc)</ol> | <ol><li>Upvote count and vote count are both incremented by one.<li>Downvote count stays the same.</ol> | | |
| 2 | <ol><li>Downvote a question</ol> | <ol><li>A topic<li>Upvote count of topic<li>Downvote count of topic<li>Vote count of topic<li>Trigger input (button etc)</ol> | <ol><li>Downvote count and vote count are both incremented by one.<li>Upvote count stays the same.</ol> | | |

## TC #17

### TC #17.1
#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Social media |
| Test Title           | Linking social media account when user is logged in |
| Purpose              | Successfully redirecting to the social media account |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 1.9.5 |

#### Preconditions
 * User should have a social media account.
 * User should be logged in to that social media account.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Choose the social media account to post and "connect".</ol> | <ol><li>Trigger input (button press etc)</ol> | <ol><li>The page redirects to social media account and main page opens.</ol> | | |

### TC #17.2
#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Social media |
| Test Title           | Linking social media account when user is logged in |
| Purpose              | Successfully redirecting to the social media account |
| Designer             | Ezgi Tekdemir |
| Design Date          | 19.05.2016 |
| Related Requirements | 1.9.5 |

#### Preconditions
  * User should have a social media account.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Choose the social media account to post and "connect".</ol> | <ol><li>Trigger input (button press etc)</ol> | <ol><li>The page redirects to login page of social media account.</ol> | | |
| 2 | <ol><li>Login to social media account and check if if it's linked.</ol> | <ol><li>Social media account</ol> | <ol><li>The page links to social media account.</ol> | | |


## TC #18

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Answers |
| Test Title           | Answering with materials other than sentences |
| Purpose              | To guarantee that user can answer with materials posted questions. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 1.10.7, 1.10.8, 1.10.9 and 1.10.10 |

#### Preconditions
* User must be logged in

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Give a reference of another question.</ol> | <ol><li>Two questions</ol> | <ol><li>Reference of another question appears on question page.</ol> | | |
| 2 | <ol><li>Give a video link within memory boundaries.</ol> | <ol><li>Video link</ol> | <ol><li>Video link appears on question page.</ol> | | |
| 3 | <ol><li>Upload video within memory boundaries.</ol> | <ol><li>Video</ol> | <ol><li>Video appears on question page.</ol> | | |
| 4 | <ol><li>Upload photo within memory boundaries.</ol> | <ol><li>Photo</ol> | <ol><li>Photo appears on question page.</ol> | | |
| 5 | <ol><li>Give a photo link within memory boundaries.</ol> | <ol><li>Photo link</ol> | <ol><li>Photo link appears on question page.</ol> | | |
| 6 | <ol><li>Give an article link.</ol> | <ol><li>Article link</ol> | <ol><li>Article link appears on question page.</ol> | | |

## TC #19

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Server |
| Test Title           | Server Reliability Check |
| Purpose              | To guarantee that server is up and MTBF is low. |
| Designer             | Ahmet Ercan Tekden |
| Design Date          | 27.04.2016 |
| Reviewer             | Ezgi Tekdemir |
| Review Date          | 19.05.2016 |
| Related Requirements | 2.4.1 and 2.4.2 |

#### Preconditions
* Server must be up.
* Server must have recorded downtimes, failure count and sum failure time.

#### Steps to take

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Server calculates MTBF by dividing failure time with failure count.<li>Server gets downtime from last server restart.<li>Server compares downtime if downtime is bigger than 0+ε.<li>Server compares MTBF with one week.</ol> | <ol><li>Failure time <li>Failure count <li>Downtime</ol> | <ol><li>If downtime>ε or MTBF>1week, server logs it, and sends error message to developers.</ol> | | |
