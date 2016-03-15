# Summary
The system is a web and android crowdsourcing application to collect information about inter-related subjects across global users in . Users will be able to introduce topics, typed relationships between topics, and supporting resources and conversations surrounding these subjects. Users will effectively be able to weave meaningful (processable) relationships between tweets, news, blogs, and additional user posts in this application. Subjects will be driven by the interests of users.
# Glossary

* **System:** The software that we are developing.
* **User:** A person or a piece of code(i.e. web crawlers) that 'uses' this system.
* **Using this system:** Reading or grabbing the content provided by this system. Adding new content to the system. Commenting or voting in the system.
* **Member:** A user that is registered to the system.
* **Sign up:** Providing an e-mail and a password and in return being accepted by the system as a member. Members have privilage interfere with the content on the system.
* **Log in:** Entering the e-mail and the password previously provided in order to act as a member.
* **Content:** Text, audio or video related to a topic.
* **Topic:** Anything on earth.
* **Post:** The most basic form of a content.
* **Related Post:** Posts that are related to each other.
* **Owner:** The member that owns the post.
* **Answer/Comment:** Expessing an opinion or information related to a post under that post.
* **Upvote/Downvote:** Expressing a positive/negative feedback about a post or a comment/answer.
* **Graphical User Interface:** An interface provided to users which enables interaction with the system.
* **Unauthorized access:** Trying to log in via using false credentials.
* **Post Schema:** Collection of one or more comments,answers and related posts in a special GUI about a specific post.
* **Internet browsers:** A software application for retrieving, presenting and traversing information resources on the World Wide Web.
* **Web Server:** An information technology that distributes information on the World Wide Web.
* **Android OS:** [Android  (Operating System)](https://en.wikipedia.org/wiki/Android_(operating_system))
* **Android Device:** Device that runs Android OS.
* **Requirements:** Things that has to done in order to make sure that this system works.
* **MTBF:** Mean time between failure.

# Requirement

##1. Functional Requirements

###1. 1. Sign-Up/Login Requirements
    * A user shall be able to sign up to the system with a valid email and a password they choose.
    * Members shall be able to log in to the system by providing their emails and their passwords.
    * In the case of forgetting their passwords, members shall be able to receive this information via their emails.
    * A member shall be able to log off to protect account.
###1. 2. User Requirements

####1. 2. 1. Guest User Requirements
    * A guest user shall be able to read questions and answers.
    * A guest user shall be able to see links and multimedia.
    * A guest user shall choose the language every time she logs in.
####1. 2. 2. Member Requirements
    * A member shall see trending topics based on country.
    * A user shall see trending topics based on country.
    * A member shall get himself a unique username and change it only with consent of administration.
    * A member shall be able to report inappropriate posts.
    * A member shall be able to add the information about him/herself into the his/her user account.
    * A member shall be able to have profile photo.
    * A member shall be able to edit the information which has added into him/her user profile page before.
    * A member shall be able to delete his/her account.
    * A member shall see related questions to his/her questions. 
    * A member shall be able to add links to his/her questions in a way that link URL's appear as expected.
    * A member shall be able to open a survey so that s/he knows what other people think about his/her question.
    * A member shall be able to login his/her social media account successfully.
    * A user shall be able to select a custom sorting for posts.
    * A member shall be able to upload images and videos with most commonly used image and video file extensions with given memory limit.
    * A member shall be able to quickly get back to post he is reading if he signs in to system.
####1. 2. 3. Popular User Requirements
    * The system shall be able to approve official accounts of famous people. 

###1. 3. Search Requirements

####1. 3. 1. Search with Tag Requirements
    * The system shall provide tags for content.
    * The system shall provide categorization of content based on tags.
    * The system shall provide tags with specific color coding.
    * The system shall provide "duplicate" and "closed" tags.  
####1. 3. 2. Search with Keyword Requirements 
    * The system shall suggest tags resembling given keyword.
    * The system shall suggest tags with auto complete.
    * The system shall be able to search with given keyword and give result for all familiar results to keyword.
###1. 4. Subscription Requirements 
###1. 5. Rating System Requirements 
    * A system shall allow members to upvote/downvote a post.
###1. 6. Help & Support Requirements
    * A user shall be able to request new features.
    * A user shall be able to access FAQ page.

###1. 7. Location Requirements
    * Client shall be able to find location of user using API (e.g. Google) or from user's ISP automatically.
    * The system shall provide a location filter based on countries.
    * The system shall provide choosing multiple filters at a time.
    * The system shall provide location tags next to answerers.

###1. 8. Feed Requirements
    * A user shall be able to see posts related to trending topics.
    * A member shall be able to see posts related to topics of interest.  
    * A member shall see trending posts in feed.
    * A member shall be able to quickly go to specific topic from his feed.

###1. 9. Notification Requirements
    * A member shall get notifications on phone when needed.
    * A member shall receive periodical digest on mail about the topic of interest.
    * A member shall be able to follow a topic and get push notifications whenever a new answer/followup          discussion is posted. 

###1. 10. System Requirements
    * The system shall provide members an Edit button so that they will able edit their questions.
    * The system shall provide that members can see the all of the edits of an answer.
    * The system shall provide that members can see how many upvotes each edit has.
    * The system shall provide that contents/topics/questions that a member has already encountered will be specified as duplicate.
    * The system will provide that posts have a share button for Facebook, Twitter and other social media platforms.
    * The system shall provide that a member will be able to ask a question anonymously if s/he wants to so that his/her username won't be seen.
    * System shall verify that a topic has a duplicate and will tag the duplicate as closed.
    * System shall provide reported posts have report tag.
    * System shall provide that members with high contribution to report tag can be viewable from a page.
    * System shall provide a comment section for each topic.
    * System shall provide a search field on top of the site page.
    * System shall provide a button to change the sorting of a page.
    * System shall provide that answers are sorted according to their most recent edit.
    * System shall provide that member profiles have analytics button linked to analytics page.
    * System shall provide that developer page have analytics link.
    * The system shall provide a customizable list page for topics.
    * The system shall be able to provide the suggestions which are related with a user interests for the user.
    * The system shall enable the persons who have professional title to entitle themselves with their degrees so that when their profiles are visited, their titles appear below their names first. 
###1. 11. Post Requirements
    * The system shall allow user to ask spesific question with a tag.
    * The system shall allow user to post answer linking to a question.
    * The system shall show posts inside a shape depending on its content.
    * The system shall show posts bigger depending on its rating.
    * a member shall be able to answer a post with another question.
    * a member shall be able to answer a post with a writing.
    * a member shall be able to answer a post with a video.
    * a member shall be able to answer a post with a photo.
    * a member shall be able to answer a post with a survey.
    * a member shall be able to answer a post with a secure link.
    * The answers shall behave as posts and they can be linked with other answers.
    * When viewing a post, system will show only linked answers and linked super posts to it.
    * a user shall be able to follow links from a post to answer to see them bigger and new links will be shown accordingly as selected answer will behave as current post.

##2. Non-Functional Requirements

###2. 1. Language
    * The system shall provide a language dropdown menu to select language.
    * The system shall provide a language suggestion based on user's location.
    * The system shall provide checkboxes for multiple languages. 

###2. 2. Analytics
###2. 3. Supportability and Maintainability
    * Developers shall fix quickly whenever a bug/issue emerges.
    * The system shall be available for web and android.
###2. 4. Usability
    * The system shall has a friendly user interface.
    * The interface shall be simple so that user can search a topic or post a comment easily.
###2. 5. Reliability
    * The system shall be available %100 of time.
    * The MTBF shall be more than one week.
###2. 6. Effectiveness
###2. 7. Scalability
    * The system shall be able to serve 100.000 users on launch.
###2. 8. Security
    * The system shall be able to defend itself common attacks/injections, violating security.
    * The system shall use https tag before the website url starts.