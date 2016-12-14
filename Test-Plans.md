# WEB TESTS

## W-TC #01

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Viewing topics and tags as a guest |
| Purpose              | To test if a guest user can view topics and relations |

#### Preconditions
* User should __not__ be logged in.
* There should be at least two topics in db with at least one relation (with name).

#### Steps to take
| Step Nr. | Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>1</ol> | <ol><li>Navigate to website.</ol> | <ol><li>URL = http://46.101.253.73:8000/ </ol> | <ol><li>User sees at least two topics on main page and is able to tell their names.<li>User is able to state a relation between two topics, its direction and its name.</ol> | | |

## W-TC #02

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Registering, logging in to and logging out of the system |
| Purpose              | To test if a new user can register, login and logout |

#### Preconditions
* User should __not__ exist already.
* User should have a valid e-mail.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Press Sign Up button on top right. <li>Enter related username, email, password, password confirmation fields. <li>Press signup. <li>In the preceding page, enter username and password. <li>Press login. <li>Press logout. </ol> | User e-mail | <ol><li>While signing up, if two password fields do not match or username does not fit conditions, there must be an error message. <li>After login, user must be able to see topics and relations again and "create topic" and "add relation" buttons should appear on sidebar. <li>After logout, those buttons should disappear. </ol> | | |

 *  Postconditions:
   * User should be able to login to system with newly created account. 

## W-TC #03

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Creating a topic |
| Purpose              | To test if a user can create a topic |


#### Preconditions
* User should be logged in.

#### Steps to take
 | Description | Data | Expected Result | Actual Result | Pass? |
 | ----------- | ---- | --------------- | ------------- | :---: |
 | <ol><li>Choose create topic on home page. <li>On the popup displayed, enter topic name and search tag <li>Pick a tag among searched tags. <li>Submit. </ol> | | <ol><li>User should see "pick a tag" if they try to submit topic without a tag. <li>User should see newly added topic on homepage.</ol> | | |

## W-TC #04

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Adding relation |
| Purpose              | To test if a user can add relation |


#### Preconditions
* User should be logged in.
* There must be at least two topics in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Choose add relation on home page. <li>On the popup displayed, write first and second topic names and a relation name.</ol> | two topic names | <ol><li>User should see a relation from first topic to second topic (first --> second) with the relation name. </ol> | | |


## W-TC #05

| Property             | Value |
| -------------------- | ----- |
| Test Title           | See tags and comments of a topic |
| Purpose              | To test if a user can see details of a topic |


#### Preconditions
* There must be at least one topic, one comment and one tag.


#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Double click on a topic<li>Navigate back (or press Meanco on navbar)<li>For the same topic, double click on one of relations that is pointing IN to it.</ol> | A topic (with at least one tag, one relation and one comment) | <ol><li>In the first page, comments should appear.<li>In the second page, tags and relations should appear.</ol> | | |

## W-TC #06a

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Add comment to a topic|
| Purpose              | To test if a user can add comment |

#### Preconditions
* User should be logged in.
* There must be at least one topic in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Double click on the topic.<li>Enter content and submit</ol> | A topic | <ol><li>User should see comment on topic's page with his/her username and contribution time. </ol> | | |

## W-TC #06b

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Edit comment of a topic|
| Purpose              | To test if a user can edit comment |

#### Preconditions
* User should be logged in.
* User should have added a comment before.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Navigate to comment.<li>Edit content and submit</ol> | A comment (of user) | <ol><li>User should see changed content and contribution time of the comment. </ol> | | |

## W-TC #07

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Add tag to a topic|
| Purpose              | To test if a user can add tag |

#### Preconditions
* User should be logged in.
* There must be at least one topic in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Navigate to topic.<li>Fill in required spaces and submit.</ol> | A topic | <ol><li>User should see added tag on topic detail page. </ol> | | |

## W-TC #08a

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Searching among existing topics. |
| Purpose              | To test that the website gives the appropriate results via searching. |


#### Preconditions
* At least one topic should exist in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Search an existing topic.</ol> | <ol><li>A topic</ol> | <ol><li>Expected results show up according to the search algorithm.</ol> | | |

## W-TC #08b

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Searching among non-existing topics. |
| Purpose              | To test that the website gives the appropriate results via searching. |


#### Preconditions
None

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Search a non existing topic.</ol> | | <ol><li>No results found shows up.</ol> | | |

## W-TC #09

#### Metadata

| Property             | Value |
| -------------------- | ----- |
| Test Title           | See profile page. |
| Purpose              | To check that user can see profile page. |


#### Preconditions
* User should be registered to the system.


| Description | Data | Expected Result | Actual Result | Pass? |
| :------: | ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Navigate to profile page.</ol> |  | <ol><li>User's info (e-mail, username) should appear on system.</ol> | | |



## W-TC #10

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Upvote a comment. |
| Purpose              | To test if a user can upvote |

#### Preconditions
* User should be logged in.
* There must be at least one comment in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Navigate to comment.<li>Press upvote button.</ol> | A comment | <ol><li>User should see incremented vote count next to comment. </ol> | | |


## W-TC #11

| Property             | Value |
| -------------------- | ----- |
| Test Title           | Follow a topic|
| Purpose              | To test if a user can follow a topic |

#### Preconditions
* User should be logged in.
* There must be at least one topic in the system.

#### Steps to take
| Description | Data | Expected Result | Actual Result | Pass? |
| ----------- | ---- | --------------- | ------------- | :---: |
| <ol><li>Navigate to topic.<li>Press follow button.<li>Navigate to profile page.</ol> | A topic | <ol><li>User should see followed topic on profile page. </ol> | | |
