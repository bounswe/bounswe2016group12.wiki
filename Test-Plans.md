## TC #01

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | High/Medium/Low |
| Module Name          | Authorization |
| Test Title           | Signing up with a valid email and password |
| Purpose              | To test if a user will be able to sign up with a valid email and password. |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.1. |

### Preconditions
None

- Steps to take:

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| -------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the sign-up page.</ol> | | <ol><li>Registration form with an email and a password field should appear.<li>Form should be submittable.</ol> | | |
| 2 | <ol><li>Enter a random valid email address. May use the following: [Comparing E-mail Address Validating Regular Expressions](https://fightingforalostcause.net/content/misc/2006/compare-email-regex.php)<li>Enter a random valid password. Specifications are TBD.<li>Submit the form.</ol> | | <ol><li>Form should get accepted.<li>Account should get created and should be ready to get activated.</ol> | | |

## TC #02

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Logging in with credentials |
| Purpose              | To test if a member will be able to log in. |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.2. |

### Preconditions
* There should be active accounts along with their associated emails and passwords.

- Steps to take:

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| -------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the log-in page.</ol> | | <ol><li>Log-in form with an email and a password field should appear.<li>Form should be submittable.</ol> | | |
| 2 | <ol><li>Pick an account.<li>Enter its associated email to the email field.<li>Enter its associated password to the password field.<li>Submit the form.</ol> | | <ol><li>Form should get accepted.<li>Application should now have elements indicating that the user is now logged in.</ol> | | |

## TC #03

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Recover account with forgotten password |
| Purpose              | To test if it is possible to recover an account with a forgotten password |
| Designer             | Utkan Gezer |
| Design Date          | 23.03.2016 |
| Related Requirements | 1.1.3. |

### Preconditions
* There should be active user accounts.
* Email accounts associated with the user accounts should be in reach.

- Steps to take:

| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| -------: | ----------- | ---- | --------------- | ------------- | :---: |
| 1 | <ol><li>Navigate to the log-in page.</ol> | | <ol><li>A link should read "password recovery", "forgot my password" or something similar. Specifications are TBD.</ol> | | |
| 2 | <ol><li>Navigate to the password recovery form.</ol> | | <ol><li>A form with email field should appear.<li>Some text should inform the user about the recovery process.</ol> | | |
| 3 | <ol><li>Provide the email associated with the account and submit the form.</ol> | | <ol><li>Application shall create a page with a form to change the password of the associated account.<li>Application shall send an email to the associated account with the link to this page.<li>Success message should appear.<li>User should be informed about how to proceed.</ol> | | |
| 4 | <ol><li>Follow the link on the email.</ol> | | <ol><li>A form to change the password of the associated account shall appear.</ol> | | |
| 5 | <ol><li>Put down a password, different than the previous one if possible, into the field.<li>Submit the form.</ol> | | <ol><li>Success message shall appear.</ol> | | |
| 6 | <ol><li>Navigate back to the log-in page and log in with the email and the new password.</ol> | | <ol><li>Log-in should be successful.</ol> | | |

## TC #04

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Authorization |
| Test Title           | Log out |
| Purpose              | To test if it is possible to log out |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.1.4. |

### Preconditions
* User should be logged in.

- Steps to take:
 *  Postconditions:

   * 1: Log out.
     * Application should now have less elements indicating that it is being viewed by a guest.

## TC #05

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing questions and answers as a guest |
| Purpose              | To test if a guest user can view the questions and answers |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.1. |

### Preconditions
* User should NOT be logged in.
* There should be a question which is known to have an answer.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the question known to have an answer.
     * Content related to the specific question should appear.
      *  Question and its answer should be viewable.

## TC #06

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing URLs as a guest |
| Purpose              | To test if a guest user can view the URL |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.2. |

### Preconditions
* User should NOT be logged in.
* There should be a post which is known to have a URL.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the post known to have a URL.
     * The URL within the post should at least be viewable.

## TC #07

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing multimedia as a guest |
| Purpose              | To test if a guest user can view the multimedia content |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.2. |

### Preconditions
* User should NOT be logged in.
* There should be some posts A_n which are known to have various types of multimedia content.

- Steps to take:
 *  Postconditions:
   * 1 (loop): For k from 1 to n, navigate to the post A_k known to have some multimedia content.
      *  The multimedia content within the post should be viewable.

##TC #08

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Viewing the trending topics as a guest |
| Purpose              | To test if a guest user can view the trending topics |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.1.3. |

### Preconditions
* User should NOT be logged in.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the homepage.
      * Trending topics should be viewable.

##TC #09

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Reporting a post to be inappropriate as a member |
| Purpose              | To test if a member user can report a post to be inappropriate |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.1. |

### Preconditions
* User should be logged in.
* There should be a post.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to any post.
      * Post should be on the view with a report facility in the vicinity.

    * 2: Activate the report facility.
      * A form to provide inquiry details should appear.

    * 3: Fill the form with some not-necessarily-correct information and submit the report.
      * Success message should appear, possibly after a confirmation for the submission.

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

### Preconditions
* User should be logged in.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the user's profile page.
      * The profile page of the user should appear.
      * There should be a facility to edit.

    * 2: Activate the editing facility.
      * The profile page should now be editable.
      * There should be a facility to submit changes. 

    * 3: Make some not-necessarily-meaningful changes, and submit.
      * The profile page of the user should appear with the new information.

##TC #11

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Providing a profile picture as a member |
| Purpose              | To test if a member user can provide a picture for their profile |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.3. |

### Preconditions
* User should be logged in.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the user's profile page.
      * The profile page of the user should appear.
      * There should be a facility to change the profile picture.

    * 2: Activate the facility for changing the profile picture.
      * There should be a dialog to provide a new profile picture..
      
    * 3: Provide a new profile picture.
      * The dialog form should now be submittable.

    * 4: Submit the dialog form.
      * The profile page of the user should appear with the new profile picture.

##TC #12

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Member deleting their account |
| Purpose              | To test if a member user can delete their account |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.5. |

### Preconditions
* User should be logged in.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the account's control panel.
      * The control panel of the user's account should appear.
      * There should be a facility to delete the account.

    * 2: Use the facility to delete the account.
      * A dialog of confirmation should appear.
      
    * 3: Confirm the deletion request.
      * The user should now be logged out and redirected to the homepage.

## TC #13

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | ... |
| Module Name          | Privileges |
| Test Title           | Recommendations related to a member user's contributions |
| Purpose              | To see if the recommendations provided to a user are related with their contributions |
| Designer             | Utkan Gezer |
| Design Date          | 24.03.2016 |
| Related Requirements | 1.2.2.6. |

### Preconditions
* User should be logged in.
* The previous contributions of the user should be known.

- Steps to take:
 *  Postconditions:
   * 1: Navigate to the recommended titles for the user.
      * The recommended tags and questions for the user should be in view.
      * The recommended tags and questions should be related to the previous contributions of the user.

## TC #14

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | High |
| Module Name          | Searching |
| Test Title           | Searching with tags. |
| Purpose              | To test that the website gives the appropriate results via searching. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Related Requirements | 1.3.1.1. |

### Preconditions
None

- Steps to take:
 *  Any user writes a tag in search field such as @papasmurf
 *  The website navigates user to the results page.
- Postconditions:
   * The website gives results related to the tag if exists. Otherwise, gives "No results found".

## TC#15

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Low(For this course). |
| Module Name          | Relations. |
| Test Title           | Adding relations between topics. |
| Purpose              | To check that relations between topics are successfully added. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Related Requirements | 1.2.2.17 |

### Preconditions
* User should be registered to the system.

- Steps to take:
 *  In user homepage, user sees a relation graph.
 *  The user presses make relation button.
 *  User fills topic, link and relation areas (For example: When will the new elder scrolls game release?, the elder scrolls, game releases with respect to topic, link and relation).
 * User submits.

- Postconditions:
   * If successfull, the new relation will be seen on the graph.

## TC #16

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Low(For this course). |
| Module Name          | Voting |
| Test Title           | Up/down voting topics. |
| Purpose              | To confirm that voting mechanism works. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Related Requirements | 1.4.1 |

### Preconditions
* User should be registered to the system.

- Steps to take:
 *  User searches for a topic/question
 *  Results emerge with its votes.
 * User presses cross or click buttons for up/down votes.

- Postconditions:
   * Changed votes will be shown on the webpage.

## TC #17

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Social media |
| Test Title           | Linking social media account |
| Purpose              | Successfully redirecting to the social media account |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Related Requirements | 1.9.5 |

### Preconditions
None

- Steps to take:
 *  Pressing social media button which to post.
 *  Redirects to social media account.

- Postconditions:
   * If social media account not connected, logged in manually and post. Otherwise, normal social media account main page appears and posts.

## TC #18

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Answers |
| Test Title           | Answering with materials other than sentences |
| Purpose              | To guarantee that user can answer with materials posted questions. |
| Designer             | Kayahan Tasyaran |
| Design Date          | 26.04.2016 |
| Related Requirements | 1.10.7-1.10.8-1.10.9-1.10.10 |

### Preconditions
* User must be logged in

- Steps to take:
 * In a question, user can 
  * give a reference of another question (related or unrelated)
  * give a video link or upload video within memory boundaries.
  * upload within memory boundaries or give photo link.
  * copy the writing or give the link.

- Postconditions:
   * If successfull, new answer will appear on the question page.

## TC #19

### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Priority        | Medium |
| Module Name          | Server |
| Test Title           | Server Reliability Check |
| Purpose              | To guarantee that server is up and MTBF is low. |
| Designer             | Ahmet Ercan Tekden |
| Design Date          | 27.04.2016 |
| Related Requirements | 2.4.1-2.4.2 |

### Preconditions
* Server must be up.
* Server must have recorded downtimes, failure count and sum failure time.

- Steps to take:

 * Server calculates MTBF by dividing failure time with failure count.
 * Server gets downtime from last server restart.
 * Server compares downtime if downtime is bigger than 0+ε.
 * Server compares MTBF with one week.

- Postconditions:

  * If downtime>ε or MTBF>1week, server logs it, and sends error message to developers. 
