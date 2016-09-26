# Summary
The system is a web and android crowdsourcing application to collect information about inter-related subjects from users all across the world. Users will be able to introduce topics, typed relationships between topics, and supporting resources and conversations surrounding these subjects. Users will effectively be able to weave meaningful (processable) relationships between tweets, news, blogs, and additional user posts in this application. Subjects will be driven by the interests of users.

# Glossary
* **Android Device:** Device that runs Android OS.
* **Android OS:** [Android  (Operating System)](https://en.wikipedia.org/wiki/Android_(operating_system))
* **Comment:** An opinion or information written under a topic.
* **Content:** Text and links to audio or video related to a topic.
* **Contribution:** A topic, a comment or a relationship between topics that is introduced by a user.
* **Graphical User Interface:** An interface provided to users which enables interaction with the system.
* **Internet browsers:** A software application for retrieving, presenting and traversing information resources on the World Wide Web.
* **Log in:** Entering the e-mail and the password previously provided in order to act as a member.
* **Member:** A user that is registered to the system.
* **MTBF:** Acronym for "mean time between failure".
* **Owner:** The member that owns the post.
* **Post:** The most basic form of a content.
* **Post Schema:** Collection of one or more comments, answers and related posts in a special GUI about a specific post.
* **Related Post:** Posts that are related to each other.
* **Relevant:** Closely related in semantics.
* **Relevancy:** An abstract measure for being relevant.
* **Requirements:** Things that has to done in order to make sure that this system works.
* **Sign up:** Providing an e-mail and a password and in return being accepted by the system as a member. Members have privilege interfere with the content on the system.
* **System:** The software that we are developing.
* **Tag:** A title for the relationship between two distinct topics.
* **TBD:** Acronym for "to be discussed" or "to be determined".
* **Topic:** A title for a semantic entity.
* **Unauthorized access:** Trying to log in via using false credentials.
* **Upvote/Downvote:** Expressing a positive/negative feedback about a contribution.
* **User:** A person or a piece of code (i.e. web crawlers) that 'uses' this system.
* **Using this system:** Reading or grabbing the content provided by this system. Adding new content to the system. Commenting or voting in the system.
* **Web Server:** An information technology that distributes information on the World Wide Web.

# Requirements
##1. Functional Requirements

###1.1. Sign-Up/Login Requirements
    1.1.1. A user shall be able to sign up to the system with a valid email and a password they choose.
    1.1.2. Members shall be able to log in to the system by providing their emails and their passwords.
    1.1.3. A member shall be able to login with his/her social media account.
    1.1.4. In the case of forgetting their passwords, members shall be able to recover their accounts by changing their passwords via their emails.
    1.1.5. A member shall be able to log off to protect account.

###1.2. User Requirements
    1.2.1. Guest User Requirements 
        1.2.1.1. A guest user shall be able to read topics and comments.
        1.2.1.2. A guest user shall be able to view content based on language.
    1.2.2. Member Requirements
        1.2.2.1. A member shall have a profile.
            1.2.2.1.1. A member shall be able to add information about him/herself into the his/her user profile.
            1.2.2.1.2. A member shall be able to have profile photo with a size limit.
            1.2.2.1.3. A member shall be able to edit information on his/her user profile page.
            1.2.2.1.4. A member shall be able to entitle himself/herself with one of their professions/degrees they have.
        1.2.2.2.  A member shall be able to delete his/her account.
        1.2.2.3.  A member shall be able to report inappropriate posts.
        00000001.2.2.4.  System shall recommend the member topics that are semantically related to his contributions. 
        00000001.2.2.4.  A member shall be able to open a survey so that s/he knows what other people think about his/her topic mı acaba.
        00000001.2.2.9.  A user shall be able to sort posts by their time (newer posts will be graphically bigger).
        00000001.2.2.10. A user shall be able to sort posts by their upvotes (posts with most upvotes will be graphically bigger).
        1.2.2.4. A member shall be able to follow other members.
        ???????1.2.2.5. A member shall be able to follow tags.
        1.2.2.6. A member shall be able to follow topics.
        1.2.2.7. A member shall be able to add relations between topics.

###1.3. Search Requirements
    1.3.1. The system shall provide a search box.
    1.3.2. User shall be able to search among topics or tags.
    1.3.3. Search results shall include semantically relevant results.
    1.3.4. Search results shall be sorted according to relevancy.

###1.4. Rating System Requirements
    1.4.1. The system shall allow members to upvote/downvote a post.

###1.5. Help & Support Requirements
    ???????1.5.1. A user shall be able to access to the FAQ page.

###1.6. Language Requirements
    1.6.1. The system shall have a different subdomain for each language.

###1.7. Viewing Requirements
    1.7.1.  A member shall be able to view topics.
    1.7.2.  A member shall be able to identify which topics are trending.
    1.7.3.  A member shall be able to view the topics related to the topics and the tags of relations.
    1.7.4.  A member shall be able to change the sorting criteria of the topics in view.
    1.7.5.  A member shall be able to view comments under topics.
    1.7.6.  A member shall be able to view the previous versions of any comment which has been edited.
    1.7.7.  A member shall be able to view the amount of upvotes/downvotes for a comment.
    1.7.8.  A member shall be able to change the sorting criteria of the comments.
    1.7.9.  A member shall see trending posts in feed.
    1.7.10. A member shall be able to navigate to a specific topic on his/her feed.
    1.7.11. A member shall see the recent contributions of the members he/she followed in his feed.
    1.7.12. A member shall see the recent relations that bear the tags he/she followed in his feed.

###1.8. Notification Requirements
    1.8.1. A member shall be able to get notifications on phone for updates on his/her feed.
    1.8.2. A member shall be able to receive periodical digest on mail about the topic of interest.
    1.8.3. A member shall be able to follow a topic and get push notifications for it.
    1.8.4. A member shall be able to automatically follow the topic he/she introduced.
    1.8.5. A member shall be able to automatically follow the topic he/she commented in.
    1.8.6. A member shall be able to turn on and off any particular notification mentioned above.

###1.9. System Requirements
    1.9.1. The system shall provide members the ability to edit their comments.
    1.9.2. The system shall provide members the ability to offer changes on topics' titles.
    1.9.3. The system shall provide members the ability to vote for the offered changes on topics' titles.
    1.9.4. The system shall replace the title of a topic with an offered one, under circumstances TBD.
    1.9.5. The system shall provide a URL for every topic and comment.
    1.9.6. The system shall provide a facility to share a topic or a comment via Facebook, Twitter and other social media platforms using its URL.
    1.9.7. The system shall provide suggestions to a user according to the user's activity.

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
    1.10.10. A member shall be able to answer a post with a photo.
    1.10.11. A member shall be able to answer a post with a survey.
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