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

# Requirements
##1. Functional Requirements

###1.1. Sign-Up/Login Requirements
    1.1.1. A user shall be able to sign up to the system with a valid email and a password they choose.
    1.1.2. Members shall be able to log in to the system by providing their emails and their passwords.
    1.1.3. In the case of forgetting their passwords, members shall be able to recover their accounts by changing their passwords via their emails.
    1.1.4. A member shall be able to log off to protect account.

###1.2. User Requirements
    1.2.1. Guest User Requirements 
        1.2.1.1. A guest user shall be able to read questions and answers.
        1.2.1.2. A guest user shall be able to see links and multimedia.
        1.2.1.3. A guest user shall be able to choose default language to use in system.
    1.2.2. Member Requirements 
        1.2.2.1.  A member shall see trending topics based on language.
        1.2.2.2.  A user shall see trending topics based on language.
        1.2.2.3.  A member shall be able to report inappropriate posts.
        1.2.2.4.  A member shall be able to add the information about him/herself into the his/her user account.
        1.2.2.5.  A member shall be able to have profile photo.
        1.2.2.6.  A member shall be able to edit the information which has added into him/her user profile page before.
        1.2.2.7.  A member shall be able to delete his/her account.
        1.2.2.8.  System shall recommend the member questions whose subject / topic is semantically related to his contributions/questions. 
        1.2.2.9.  A member shall be able to open a survey so that s/he knows what other people think about his/her question.
        1.2.2.10. A member shall be able to login his/her social media account.
        1.2.2.11. A user shall be able to sort posts by their time (newer posts will be graphically bigger).
        1.2.2.12. A user shall be able to sort posts by their upvotes (posts with most upvotes will be graphically bigger).
        1.2.2.13. A member shall be able to upload images and videos with most commonly used image and video file extensions with given memory limit.
        1.2.2.14. A member shall be able to quickly get back to post he is reading if he signs in to system.
        1.2.2.15. A member shall be able to follow other members.
        1.2.2.16. A member shall be able to follow tags.
        1.2.2.17. A member shall be able to follow questions.
        1.2.2.18. A member shall be able to follow topics related to a question.


###1.3. Search Requirements
    1.3.1. Search with Tag Requirements 
        1.3.1.1. The member shall provide tags for content.
        1.3.1.2. The system shall recommend tags for member based on previously used tags by member.
        1.3.1.3. The system shall provide tags with specific color coding.
    1.3.2. Search with Keyword Requirements 
        1.3.2.1. The system shall suggest content with searched tag.
        1.3.2.2. The system shall be able to search with given keyword and give result for all familiar results to keyword ordered with rating calculated from upvotes and time.

###1.4. Rating System Requirements
    1.4.1. A system shall allow members to upvote/downvote a post.

###1.5. Help & Support Requirements
    1.5.1. A user shall be able to access FAQ page.

###1.6. Location Requirements
    1.6.1. The system shall provide a location filter based on countries.
    1.6.2. The system shall provide choosing multiple filters at a time.

###1.7. Feed Requirements
    1.7.1. A user shall be able to see posts related to trending topics.
    1.7.2. A member shall be able to see posts related to topics of interest.
    1.7.3. A member shall see trending posts in feed.
    1.7.4. A member shall be able to quickly go to specific topic from his feed.
    1.7.5. A member shall see posts of members he followed in his feed.
    1.7.6. A member shall see posts linked to tags he followed in his feed.

###1.8. Notification Requirements
    1.8.1. A member shall get notifications on phone when needed.
    1.8.2. A member shall receive periodical digest on mail about the topic of interest.
    1.8.3. A member shall be able to follow a topic and get push notifications whenever a new answer/followup discussion is posted. 

###1.9. System Requirements
    1.9.1.  The system shall provide members an Edit button so that they will able edit their questions.
    1.9.2.  The system shall provide that members can see the all of the edits of an answer.
    1.9.3.  The system shall provide that members can see how many upvotes each edit has.
    1.9.4.  The system shall provide that contents/topics/questions that a member has already encountered will be specified as duplicate.
    1.9.5.  The system will provide that posts have a share button for Facebook, Twitter and other social media platforms.
    1.9.6.  The system shall provide that a member will be able to ask a question anonymously if s/he wants to so that his/her username won't be seen.
    1.9.7.  System shall verify that a topic has a duplicate and will tag the duplicate as closed.
    1.9.8.  System shall provide reported posts have report tag.
    1.9.9.  System shall provide that members with high contribution to report tag can be viewable from a page.
    1.9.10. System shall provide a comment section for each topic.
    1.9.11. System shall provide a search field on top of the site page.
    1.9.12. System shall provide a button to change the sorting of a page.
    1.9.13. System shall provide that answers are sorted according to their most recent edit.
    1.9.14. System shall provide that member profiles have analytics button linked to analytics page.
    1.9.15. System shall provide that developer page have analytics link.
    1.9.16. The system shall provide a customizable list page for topics.
    1.9.17. The system shall be able to provide the suggestions which are related with a user interests for the user.
    1.9.18. The system shall enable the persons who have professional title to entitle themselves with their degrees so that when their profiles are visited, their titles appear below their names first. 
###1.10. Post Requirements
    1.10.1.  The system shall allow user to ask a question linking it to a tag.
    1.10.2.  The system shall allow user to post answer linking to a question with a topic that mediates question.
    1.10.3.  If Member doesn't provide a intermediate topic for his answer, his answer will be linked to another intermediate topic which has the same name as question.
    1.10.4.  Intermediate topics shall be locally stored within the tag and shall not be reached from another tag. 
    1.10.5.  The system shall show posts inside a shape depending on its content.
    1.10.6.  The system shall show posts bigger depending on its rating.
    1.10.7.  A member shall be able to answer a post with another question.
    1.10.8.  A member shall be able to answer a post with a writing.
    1.10.9.  A member shall be able to answer a post with a video.
    1.10.10.  A member shall be able to answer a post with a photo.
    1.10.11.  A member shall be able to answer a post with a survey.
    1.10.12. A member shall be able to answer a post with a secure link.
    1.10.13. The answers shall behave as posts and they can be linked with other answers.
    1.10.14. When viewing a post, system will show only linked answers and linked super posts to it.
        1.10.14.1. System shall show only a limited number of neighbors in one page and create a "see more" neighbor for the others. 
    1.10.15. A member shall be able to follow links from a post to answer to see them bigger and new links will be shown accordingly as selected answer will behave as current post.


##2. Non-Functional Requirements

###2.1. Language
    2.1.1. The system shall provide a language dropdown menu to select language.
    2.1.2. The system shall provide a language suggestion based on user's location.
    2.1.3. The system shall provide checkboxes for multiple languages. 

###2.2. Supportability and Maintainability
    2.2.1. Developers shall fix quickly whenever a bug/issue emerges.
    2.2.2. The system shall be available for web and android.

###2.3. Usability
    2.3.1. The system shall has a friendly user interface.
    2.3.2. The interface shall be simple so that user can search a topic or post a comment easily.

###2.4. Reliability
    2.4.1. The system shall be available %100 of time.
    2.4.2. The MTBF shall be more than one week.

###2.5. Scalability
    2.5.1. The system shall be able to serve 100.000 users on launch.

###2.6. Security
    2.6.1. The system shall be able to defend itself common attacks/injections, violating security.
    2.6.2. The system shall use https tag before the website url starts.