# Summary
The system is a web and android crowdsourcing application to collect information about inter-related subjects from users all across the world. Users will be able to introduce topics, typed relationships between topics, and supporting resources and conversations surrounding these subjects. Users will effectively be able to weave meaningful (processable) relationships between tweets, news, blogs, and additional user posts in this application. Subjects will be driven by the interests of users.

# Glossary
* **Android device:** Device that runs Android OS.
* **Android OS:** [Android  (Operating System)](https://en.wikipedia.org/wiki/Android_(operating_system))
* **Comment:** An opinion or information written under a topic.
* **Content:** Text and links to audio or video related to a topic.
* **Contribution:** A topic, a comment or a relationship between topics that is introduced by a member.
* **Downvote/Upvote:** Expressing a negative/positive feedback about a contribution.
* **Graphical User Interface:** An interface provided to users which enables interaction with the system.
* **GUI:** Acronym for "Graphical User Interface".
* **Internet browser:** A software that retrieves and presents a website, allowing its user to navigate through hyperlinks across the World Wide Web.
* **Log in:** Act of providing member credentials to get authenticated as a member.
* **Member:** A user that is registered to the system.
* **MTBF:** Acronym for "Mean Time Between Failure".
* **Owner:** The member that introduced the contribution.
* **Post:** The content which has been submitted.
* **Post schema:** Collection of one or more comments, answers and related posts in a special GUI about a specific post.
* **Relevant:** Closely related in semantics.
* **Relevancy:** An abstract measure for being relevant.
* **Requirements:** Testable and verifiable assets of a software, which are necessary for the software to be minimally complete.
* **Sign up:** Act of providing and submitting the requested information for getting registered as a member.
* **System:** A complex with multiple interacting parts, e.g. a software product with multiple components.
* **Tag:** A title for the relationship between two distinct topics.
* **TBD:** Acronym for "To Be Discussed" or "To Be Determined".
* **Topic:** A title for a semantic entity.
* **Upvote/Downvote:** Expressing a positive/negative feedback about a contribution.
* **User:** A person or a piece of code (i.e. web crawlers) that interacts this system.
* **Web server:** A computer which accepts HTTP/HTTPS requests and replies to them with HTML documents, etc.

# Requirements
## 1. Functional Requirements

### 1.1. Sign-Up/Login Requirements
    1.1.1. A user shall be able to sign up to the system with a valid email and a password they choose.
    1.1.2. Members shall be able to log in to the system by providing their emails and their passwords.
    1.1.3. A member shall be able to login with his/her social media account.
    1.1.4. In the case of forgetting their passwords, members shall be able to recover their accounts by changing their passwords via their emails.
    1.1.5. A member shall be able to log off to protect account.

### 1.2. User Requirements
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

### 1.3. Search Requirements
    1.3.1. The system shall provide a search box.
    1.3.2. User shall be able to search among topics or tags.
    1.3.3. Search results shall include semantically relevant results.
    1.3.4. Search results shall be sorted according to relevancy.

### 1.4. Rating System Requirements
    1.4.1. The system shall allow members to upvote/downvote a post.

### 1.5. Help & Support Requirements
    ???????1.5.1. A user shall be able to access to the FAQ page.

### 1.6. Language Requirements
    1.6.1. The system shall have a different subdomain for each language.

### 1.7. Viewing Requirements
    1.7.1. A user shall be able to view topics.
        1.7.1.1. The topics shall be depicted with possibly connected geometric objects.
        1.7.1.2. A user shall be able to identify which topics are trending.
        1.7.1.3. A user shall be able to view the topics related to the topics and the tags of relations in between.
            1.7.1.3.1. There shall be a limit to the amount of related topics shown, rest being hidden.
            1.7.1.3.2. Hidden related topics shall reside on a dummy topic.
                1.7.1.3.2.1. Dummy topic shall have the name "..." and have no tag for its connection.
                1.7.1.3.2.2. Dummy topic shall reveal the topics it contains in a list, when activated.
        1.7.1.4. A user shall be able to change the sorting criteria of the topics in view.
        1.7.1.5. The priority of a topic according to the sorting criteria should be depicted with an increase in size.
    1.7.2. A user shall be able to view comments under topics.
        1.7.2.1. A user shall be able to view the previous versions of any comment which has been edited.
        1.7.2.3. A user shall be able to view the amount of upvotes/downvotes for a comment.
        1.7.2.4. A user shall be able to change the sorting criteria of the comments.
    1.7.3. A member shall have a feed to view.
        1.7.3.1. A member shall see trending posts in feed.
        1.7.3.2. A member shall be able to navigate to a specific topic on his/her feed.
        1.7.3.3. A member shall see the recent contributions of the members he/she followed in his feed.
        1.7.3.4. A member shall see the recent relations that bear the tags he/she followed in his feed.

### 1.8. Notification Requirements
    1.8.1. A member shall be able to get notifications on phone for updates on his/her feed.
    1.8.2. A member shall be able to receive periodical digest on mail about the topic of interest.
    1.8.3. A member shall be able to follow a topic and get push notifications for it.
    1.8.4. A member shall be able to automatically follow the topic he/she introduced.
    1.8.5. A member shall be able to automatically follow the topic he/she commented in.
    1.8.6. A member shall be able to turn on and off any particular notification mentioned above.

### 1.9. System Requirements
    1.9.1. The system shall provide members the ability to edit their comments.
    1.9.2. The system shall provide members the ability to offer changes on topics' titles.
    1.9.3. The system shall provide members the ability to vote for the offered changes on topics' titles.
    1.9.4. The system shall replace the title of a topic with an offered one, under circumstances TBD.
    1.9.5. The system shall provide a URL for every topic and comment.
    1.9.6. The system shall provide a facility to share a topic or a comment via Facebook, Twitter and other social media platforms using its URL.
    1.9.7. The system shall provide suggestions to a member according to the member's activity.

### 1.10. Post Requirements

#### Nested List

* `1.10.1.` The system shall allow a member to create a topic.
* `1.10.2.` The system shall allow a member to make a comment under a topic with a content.
* `1.10.3.` The system shall allow a member to relate a topic with another topic.
  * `1.10.3.1.` The system shall require the member to specify whether the relation is symmetric or not.
  * `1.10.3.2.` The system shall require the member to specify a tag for the relation if it's symmetric, specify a tag for each direction if it's not.
  * `1.10.3.3.` The system shall allow the member to introduce multiple relationships between the same pair of topics.

#### Code Blocks with Manual Indentation

    1.10.1. The system shall allow a member to create a topic.
    1.10.2. The system shall allow a member to make a comment under a topic with a content.
    1.10.3. The system shall allow a member to relate a topic with another topic.
        1.10.3.1. The system shall require the member to specify whether the relation is symmetric or not.
        1.10.3.2. The system shall require the member to specify a tag for the relation if it's symmetric, specify a tag for each direction if it's not.
        1.10.3.3. The system shall allow the member to introduce multiple relationships between the same pair of topics.

## 2. Non-Functional Requirements

### 2.1. Language
    2.1.1. The system shall provide a language dropdown menu to select language.
    2.1.2. The system shall provide a language suggestion based on user's location.
    2.1.3. The system shall provide checkboxes for multiple languages.

### 2.2. Supportability and Maintainability
    2.2.1. Developers shall fix quickly whenever a bug/issue emerges.
    2.2.2. The system shall be available for web and android.

### 2.3. Usability
    2.3.1. The system shall have a friendly user interface.
    2.3.2. The interface shall be simple so that user can search a topic or post a comment easily.

### 2.4. Reliability
    2.4.1. The system shall be available 100% of time.
    2.4.2. The MTBF shall be more than one week.

###2.5. Scalability
    2.5.1. The system shall be able to serve 100k users on launch.

###2.6. Security
    2.6.1. The system shall be able to defend itself common attacks/injections and similar security violations.
    2.6.2. The system shall use the HTTPS protocol for its web interface.