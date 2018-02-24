`version: 1`

## Glossary
* **System:** The application on which people can create, view, search, comment, like and dislike **_memory posts_**.
* **Registration:** Creating a unique account on the system for sign-in.

<img align="right" width="30%" src="https://raw.githubusercontent.com/bounswe/bounswe2018group7/master/docs/requirements_glossary_person_roles.png">

* **Visitor:** A person who visits the _system_.
* **Guest:** A person who visits the _system_ and is not signed-in to the _system_.
* **Member:** A person who is registered to the _system_.
* **User:** A person who is signed-in to the _system_.
* **Admin:** A person who is signed-in to the _system_ and has the full control of the _system_.
* **Memory Post:** A post that contains the _memory items_ of a specific _memory_, a _memory map_, a _comment section_ and _tags_.
* **Memory:** A historic event or object which is described by some _memory items_ in a _memory post_.
* **Memory Item:** A material that is related to a _memory_.
  * **Description:** A brief sentence about a _memory_.
  * **Story:** A text which contains some information or a memory of a person about a _memory_.
  * **Memory Period:** The period during which a _memory_ took place or to which a _memory_ is related.
  * **Memory Location:** The location where a _memory_ took place or to which a _memory_ is related.
  * **Memory Media:** A collection of images, videos and audios that are related to a _memory_.
* **Memory Map:** A map which displays a _memory location_ in a _memory post_.
* **Main Map:** A world map which displays every _memory_'s description over the related _memory_'s location.
* **Homepage:** The main page of the _system_.
* **Username:** A sequence of alphanumeric characters which uniquely identifies a _member_ of the _system_.
* **Profile:** A user-specific page which contains available information (bio, username, email, etc.) about the _user_ and contains the _memory posts_ the user created, commented, annotated, liked and disliked.
* **Recommendation:** Displaying some _memory posts_, to a _visitor_ on homepage, in which the _visitor_ might be interested.
* **Annotation:** A content that is attached to a _memory item_ (except for video and audio) or to a _comment_.
* **Comment:** A content about a _memory_ written in the _comment section_ of a _memory post_.
* **Comment Section:** A distinct area in a _memory post_ that contains _comments_ about the _memory_ stated in the _memory post_.
* **Tag:** A keyword that categorizes a _memory post_.

***

## 1. Functional Requirements

### 1.1 Person Requirements

#### 1.1.1 Sign-Up (Registration)
*  **1.1.1.1** Guests shall be able to sign up by providing a username, a real name (optional), an email address and a password.
*  **1.1.1.2** Guests should be able to sign up via their Facebook account.

#### 1.1.2 Sign-In
*  **1.1.2.1** Members shall be able to sign in using their username and password.
*  **1.1.2.2** Members shall be able to sign in using their email address and password.
*  **1.1.2.3** Members should be able to sign in using their Facebook account.

#### 1.1.3 Sign-Out
*  **1.1.3.1** Users shall be able to sign out from the system.

#### 1.1.4 Profile
*  **1.1.4.1** Users shall be able to update all the information except username on their profile.
*  **1.1.4.2** Users shall be able to delete their profile (hence, their account).
*  **1.1.4.3** Users shall be able to view profiles of all members.

#### 1.1.5 Memory Post
*  **1.1.5.1** Visitors shall be able to view memory posts.
*  **1.1.5.2** Users shall be able to create memory posts.
*  **1.1.5.3** Users shall be able to update any parts of a memory post that are created by them.
*  **1.1.5.4** Users shall be able to delete any parts of a memory post that are created by them.
*  **1.1.5.5** Admins shall be able to delete any memory posts in the system.
*  **1.1.5.6** Users shall be able to add comments to the comment section of a memory post.
*  **1.1.5.7** Users shall be able to like a memory post.
*  **1.1.5.8** Users shall be able to dislike a memory post.

#### 1.1.6 Annotation
*  **1.1.6.1** Users shall be able to annotate memory items except videos and audios.
*  **1.1.6.2** Users shall be able to annotate text content of comments.
*  **1.1.6.3** Users shall be able to update annotations created by them.
*  **1.1.6.4** Users shall be able to delete annotations created by them.
*  **1.1.6.5** Admins shall be able to delete any annotations in the system.

#### 1.1.8 Search
*  **1.1.8.1** Visitors shall be able to search for memory posts using search bar.
    * **1.1.8.1.1** Visitors shall be able to search for memory posts with keywords.
    * **1.1.8.1.2** Visitors shall be able to search for memory posts with tags.
    * **1.1.8.1.3** Users shall be able to search for memory posts with usernames of members.
*  **1.1.8.2** Visitors shall be able to search for memory posts on main map.
*  **1.1.8.3** Users shall be able to search for members.
    * **1.1.8.3.1** Users shall be able to search for members with username.
    * **1.1.8.3.2** Users shall be able to search for members with real name.

### 1.2 System Requirements

#### 1.2.1 Sign-Up (Registration)
*  **1.2.1.1** Guests shall be required to verify their email address on sign-up.

#### 1.2.2 Sign-In
*  **1.2.2.1** Users should be redirected to the profile after sign-in.
*  **1.2.2.2** Members shall be blocked from sign-in for 10 minutes after 5 consecutive unsuccessful sign-in attempts.
    *  **1.2.2.2.1** An informative email should be sent to the member after the fifth unsuccessful sign-in attempt.

#### 1.2.3 Sign-Out
*  **1.2.3.1** Members shall be redirected to the homepage after sign-out.

#### 1.2.4 Username
*  **1.2.4.1** Usernames shall contain letters and digits only.
*  **1.2.4.2** Usernames shall start with a letter.
*  **1.2.4.3** Usernames should contain at least 2 characters.
*  **1.2.4.4** Usernames should contain at most 20 characters.

#### 1.2.5 Password
* **1.2.5.1** Passwords should contain at least 8 characters.
* **1.2.5.2** Passwords should contain at most 24 characters.
* **1.2.5.3** The system shall provide members with a password recovery mechanism.

#### 1.2.6 Profile
*  **1.2.6.1** The system shall provide members with a profile.
*  **1.2.6.2** Profiles shall store users' sign-up information.
*  **1.2.6.3** Profiles should store a bio text.
*  **1.2.6.4** Profiles should store memory posts the member has created.
*  **1.2.6.5** Profiles should store the likes of the member.
*  **1.2.6.6** Profiles should store the dislikes of the member.
*  **1.2.6.7** Profiles should store the comments of the member.
*  **1.2.6.8** Profiles should store the annotations of the member.

#### 1.2.7 Memory Post
*  **1.2.7.1** Memory posts shall have a `created time` attribute.
*  **1.2.7.2** Memory posts shall have a `created by` attribute.
*  **1.2.7.3** Memory posts shall have a `like count` attribute.
*  **1.2.7.4** Memory posts shall have a `dislike count` attribute.
*  **1.2.7.4** Memory posts shall have a `comment count` attribute.
*  **1.2.7.5** Memory posts shall have memory items.
*  **1.2.7.6** Memory posts shall have a memory map.
*  **1.2.7.7** Memory posts shall have tags.
  *  **1.2.7.7.1** The system shall allow users to create new tags in the system.
  *  **1.2.7.7.2** The system should provide users with existing tags in the system.
*  **1.2.7.8** The system shall provide users with distinct input sections (a section for a memory item and a section for tags) on memory post creation.
*  **1.2.7.9** The system shall provide users with distinct input sections (a section for a memory item and a section for tags) on memory post update.

#### 1.2.8 Memory Item
*  **1.2.8.1** Description
    * **1.2.8.1.1** Descriptions shall contain plain text only.
    * **1.2.8.1.2** Descriptions shall have at most 300 characters.
*  **1.2.8.2** Story
    * **1.2.8.2.1** Stories shall contain plain text only.
    * **1.2.8.2.2** Stories shall have at most 3000 characters.
*  **1.2.8.3** Memory Period
    * **1.2.8.3.1** Memory Periods should be selected from a calender.
*  **1.2.8.4** Memory Location
    * **1.2.8.4.1** Memory Locations should be selected from a map.
*  **1.2.8.5** Memory Media
    * **1.2.8.5.1** Image files shall be supported.
    * **1.2.8.5.2** Video files shall be supported.
    * **1.2.8.5.3** Audio files shall be supported.

#### 1.2.9 Memory Map
*  **1.2.9.1** Memory Maps shall not be editable by anyone.
*  **1.2.9.2** The system shall set the memory map of a memory post to the memory location of the memory post.

#### 1.2.10 Annotation
*  **1.2.10.1** Annotations shall be stored in the system.
*  **1.2.10.2** Annotations should be tested for validity.
*  **1.2.10.3** Annotations shall contain text.
*  **1.2.10.4** Annotations should contain links.
*  **1.2.10.5** Annotations should contain images.
*  **1.2.10.6** Annotations should contain videos.
*  **1.2.10.7** Annotations should contain audios.

#### 1.2.11 Recommendation
*  **1.2.11.1** The system should recommend memory posts to visitors on homepage based on visitors' current location.
*  **1.2.11.2** The system shall recommend memory posts to users on homepage based on users' likes, dislikes, memory posts and tags.

#### 1.2.12 Comment
*  **1.2.12.1** Comments shall contain text.
*  **1.2.12.2** Comments shall contain links.
*  **1.2.12.3** Comments shall contain images.
*  **1.2.12.4** Comments shall contain videos.
*  **1.2.12.5** Comments shall not be editable.
*  **1.2.12.6** Only admins shall be allowed to delete a comment.


## 2. Non-functional Requirements

### 2.1 Accessibility
* **2.1.1** The language of the system shall be English.

### 2.2 Availability
* **2.2.1** The system shall have a web application.
    * **2.2.1.1** Last 3 main versions of Mozilla Firefox shall be supported.
    * **2.2.1.1** Last 3 main versions of Google Chrome shall be supported.
    * **2.2.1.1** Last 3 main versions of Opera shall be supported.
* **2.2.2** The system shall have a Android application.
    * **2.2.2.1** Last 3 main versions of Android shall be supported.

### 2.3 Security
* **2.3.1** The system shall use SSL protocol.
* **2.3.2** Members' passwords shall be kept encrypted in the database.
* **2.3.3** Members' email addresses should be hidden to other users.

### 2.4 Performance
* **2.4.1** The system should respond to a request within at most 3 seconds.
* **2.4.2** The system should be able to support at most 1000 concurrent visitors.

### 2.5 Annotation
* **2.5.1** The W3C Web Annotation Data Model shall be used.
* **2.5.2** JSON-LD should be used for annotation representation as described in the W3C documentation. 

### 2.6 Map
* **2.6.1** Google Maps services shall be used for Main Map.
* **2.6.2** Google Maps services shall be used for Memory Map.