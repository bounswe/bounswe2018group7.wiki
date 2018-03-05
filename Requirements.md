`version: 1`

## Glossary (_in alphabetical order_)
* **Account:** An entity which uniquely represents a _user_ in the _system_. It consists of a _username_, a real name, a profile picture, an email address and a password.
* **Annotation:** A content that is attached to a text or an image.
* **Comment:** A content about a _memory_ written in the _comment section_ of a _memory post_.
* **Comment Section:** A distinct area in a _memory post_ that contains _comments_ about the _memory_ stated in the _memory post_.
* **Homepage:** The main web page of the _system_.
* **Main Map:** A world map which stores indicators of _memory posts_ over related _memory locations_.
* **Memory:** Something that is remembered from the past.
* **Memory Item:** A material that is related to a _memory_.
  * **Memory Location:** The location where a _memory_ took place or to which a _memory_ is related.
  * **Memory Media:** A collection of images, videos and audios that are related to a _memory_.
  * **Memory Story:** A text which contains some information or experience about a _memory_.
  * **Memory Time:** The time during which a _memory_ took place or to which a _memory_ is related.
  * **Memory Title:** A brief description about a _memory_.
* **Memory Map:** A map which displays a _memory location_ in a _memory post_.
* **Memory Post:** A post that contains the _memory items_ of a specific _memory_, a _memory map_, a _comment section_ and _tags_.
* **Profile:** A user-specific page which contains account information of a _user_ as well as the _memory posts_ the user has created or liked.
* **Recommendation:** Displaying some _memory posts_, to a _user_ on _homepage_, which the _user_ might find interesting.
* **Registration:** Creating a unique account on the _system_ for sign-in.
* **Search Bar:** A form which allows _users_ to search for _memory posts_ or _users_ in the _system_.
* **System:** The application on which people can create, view, search, comment, like, dislike and annotate _memory posts_.
* **Tag:** A keyword that categorizes a _memory post_.
* **Username:** A sequence of alphanumeric characters which uniquely identifies a _user_ of the _system_.
* **Visitor:** A human being or a computer bot/program that visits the _system_ (is online on the _system_).
  * **Guest:** A _visitor_ who is not signed-in to the _system_.
  * **User:** A _visitor_ who is signed-in to the _system_.
    * **Admin:** A _user_ who has the full control of the _system_.

***

## 1. Functional Requirements

### 1.1 User Requirements
* **1.1.1 Sign-In**
  * **1.1.1.1** Users shall be able to sign in using their username and password.
  * **1.1.1.2** Users shall be able to sign in using their email address and password.
  * **1.1.1.3** Users should be able to sign in using their Facebook account.
  
* **1.1.2 Sign-Out**
  * **1.1.2.1** Users shall be able to sign out from the system.

* **1.1.3 Profile**
  * **1.1.3.1** Users shall be able to view profiles of other users.
    * **1.1.3.1.1** Users shall be able to see real name of the other user on profile.
    * **1.1.3.1.2** Users shall be able to see username of the other user on profile.
    * **1.1.3.1.3** Users shall be able to see profile picture of the other user on profile.
    * **1.1.3.1.4** Users shall be able to see the memory posts created by the other user on profile.
    * **1.1.3.1.5** Users shall be able to see the memory posts liked by the other user on profile.
  * **1.1.3.2** Users shall be able to update their account information on their profile.
    * **1.1.3.2.1** Users shall be able to update their username on their profile.
    * **1.1.3.2.2** Users shall be able to update their real name on their profile.
    * **1.1.3.2.3** Users shall be able to update their profile picture on their profile.
    * **1.1.3.2.4** Users shall be able to update their email address on their profile.
    * **1.1.3.2.5** Users shall be able to update their password on their profile.
  * **1.1.3.3** Users shall be able to delete their account (hence, their profile).

* **1.1.4 Memory Post**
  * **1.1.4.1** Users shall be able to view memory posts.
  * **1.1.4.2** Users shall be able to create memory posts.
    * **1.1.4.2.1** Users shall be able to add a memory title to the memory post.
    * **1.1.4.2.2** Users shall be able to add a memory location to the memory post.
    * **1.1.4.2.3** Users shall be able to add a memory time to the memory post.
    * **1.1.4.2.4** Users shall be able to add a memory story to the memory post.
    * **1.1.4.2.5** Users shall be able to add memory media items to the memory post.
    * **1.1.4.2.6** Users shall be able to add tags to the memory post.
  * **1.1.4.3** Users shall be able to update any parts of their memory posts.
    * **1.1.4.3.1** Users shall be able to update memory title of the memory post.
    * **1.1.4.3.2** Users shall be able to update memory location of the memory post.
    * **1.1.4.3.3** Users shall be able to update memory time of the memory post.
    * **1.1.4.3.4** Users shall be able to update memory story of the memory post.
    * **1.1.4.3.5** Users shall be able to update memory media of the memory post.
    * **1.1.4.3.6** Users shall be able to update tags of the memory post.
  * **1.1.4.5** Users shall be able to delete their memory posts.
  * **1.1.4.6** Users shall be able to add comments to the comment section of a memory post.
  * **1.1.4.6** Users shall be able to delete any comments from their memory posts.
  * **1.1.4.7** Users shall be able to like a memory post.
  * **1.1.4.8** Users shall be able to dislike a memory post.

* **1.1.5 Annotation**
  * **1.1.5.1** Users shall be able to view annotations.
  * **1.1.5.2** Users shall be able to create annotations.
    * **1.1.5.2.1** Users shall be able to annotate memory titles.
    * **1.1.5.2.2** Users shall be able to annotate memory stories.
    * **1.1.5.2.3** Users shall be able to annotate memory media (images only).
    * **1.1.5.2.4** Users shall be able to annotate text content of comments.
  * **1.1.5.3** Users shall be able to update their annotations.
  * **1.1.5.4** Users shall be able to delete their annotations.

* **1.1.6 Search**
  * **1.1.6.1** Users shall be able to search for memory posts using search bar.
    * **1.1.6.1.1** Users shall be able to search for memory posts with keywords.
    * **1.1.6.1.2** Users shall be able to search for memory posts with tags.
  * **1.1.6.2** Users shall be able to search for memory posts on main map.
  * **1.1.6.3** Users shall be able to search for users.
    * **1.1.6.3.1** Users shall be able to search for users with usernames.
    * **1.1.6.3.2** Users shall be able to search for users with real names.

* **1.1.7 Admin**
  * **1.1.7.1** Admins shall have all the abilities users have.
  * **1.1.7.2** Admins shall have following privileges:
    * **1.1.7.2.1** Admins shall be able to delete any accounts (profiles) in the system.
    * **1.1.7.2.2** Admins shall be able to delete any memory posts in the system.
    * **1.1.7.2.3** Admins shall be able to delete any annotations in the system.
    * **1.1.7.2.4** Admins shall be able to delete any comments in the system.

### 1.2 Guest Requirements
  * **1.2.1 Sign-Up**
    * **1.2.1.1** Guests shall be able to sign up by providing a username, a real name (optional), a profile picture (optional), an email address and a password.
    * **1.2.1.2** Guests should be able to sign up via their Facebook account.

  * **1.2.2 Memory Post**
    * **1.2.2.1** Guests shall be able to view all parts of a memory post.

  * **1.2.3 Annotation**
    * **1.2.3.1** Guests shall be able to view annotations.

  * **1.2.4 Search**
    * **1.2.4.1** Guests shall be able to search for memory posts using search bar.
      * **1.2.4.1.1** Guests shall be able to search for memory posts with keywords.
      * **1.2.4.1.2** Guests shall be able to search for memory posts with tags.
    * **1.2.4.2** Guests shall be able to search for memory posts on main map.

### 1.3 System Requirements
  * **1.3.1 Sign-Up**
    * **1.3.1.1** Guests shall be required to verify their email address on sign-up.

  * **1.3.2 Sign-In**
    * **1.3.2.1** Users should be redirected to homepage after sign-in.
    * **1.3.2.2** Users shall be blocked from sign-in for 10 minutes after 5 consecutive unsuccessful sign-in attempts.
      * **1.3.2.2.1** An informative email should be sent to the users after the fifth unsuccessful sign-in attempt.

  * **1.3.3 Sign-Out**
    * **1.3.3.1** Users shall be redirected to homepage after sign-out.

  * **1.3.4 Account**
    * **1.3.4.1** Accounts shall have a username.
    * **1.3.4.1** Accounts shall have a real name (optional).
    * **1.3.4.1** Accounts shall have a profile picture (optional).
    * **1.3.4.1** Accounts shall have an email address.
    * **1.3.4.1** Accounts shall have a password.

  * **1.3.5 Username**
    * **1.3.5.1** Usernames shall contain letters and digits only.
    * **1.3.5.2** Usernames shall start with a letter.
    * **1.3.5.3** Usernames should contain at least 2 characters.
    * **1.3.5.4** Usernames should contain at most 20 characters.

  * **1.3.6 Password**
    * **1.3.6.1** Passwords should contain at least 8 characters.
    * **1.3.6.2** Passwords should contain at most 24 characters.
    * **1.3.6.3** The system shall provide users with a password recovery mechanism.

  * **1.3.7 Profile**
    * **1.3.7.1** The system shall provide users with a profile.
    * **1.3.7.2** Profiles shall store users' account information.
    * **1.3.7.3** Profiles shall store users' memory posts.
    * **1.3.7.4** Profiles shall store the memory posts that the user has liked.

  * **1.3.8 Memory Post**
    * **1.3.8.1** Memory posts shall have a `created time` attribute.
    * **1.3.8.2** Memory posts shall have a `created by` attribute.
    * **1.3.8.3** Memory posts shall have a `like count` attribute.
    * **1.3.8.4** Memory posts shall have a `dislike count` attribute.
    * **1.3.8.5** Memory posts shall have a `comment count` attribute.
    * **1.3.8.6** Memory posts shall have memory items.
      * **1.3.8.6.1** Memory posts shall have a memory title.
      * **1.3.8.6.2** Memory posts shall have a memory location.
      * **1.3.8.6.3** Memory posts shall have a memory time.
      * **1.3.8.6.4** Memory posts shall have a memory story.
      * **1.3.8.6.5** Memory posts shall have memory media.
    * **1.3.8.7** Memory posts shall have a memory map.
    * **1.3.8.8** Memory posts shall have a comment section.
    * **1.3.8.9** Memory posts shall have tags.

  * **1.3.8 Memory Item**
    * **1.3.8.1 Memory Title**
      * **1.3.8.1.1** Memory Titles shall contain plain text only.
      * **1.3.8.1.2** Memory Titles shall have at most 200 characters.
      
  	* **1.3.8.2 Memory Location**
      * **1.3.8.2.1** Memory Locations should be selected from a map.
      
    * **1.3.8.3 Memory Time**
      * **1.3.8.3.1** Memory Times should be selected from a calendar.

    * **1.3.8.4 Memory Story**
      * **1.3.8.4.1** Memory Stories shall contain plain text only.
      * **1.3.8.4.2** Memory Stories shall have at most 3000 characters.

    * **1.3.8.5 Memory Media**
      * **1.3.8.5.1** Image files shall be supported.
      * **1.3.8.5.2** Video files shall be supported.
      * **1.3.8.5.3** Audio files shall be supported.

  * **1.3.9 Memory Map**
    * **1.3.9.1** Memory Maps shall not be editable by anyone.
    * **1.3.9.2** The system shall set the memory map of a memory post to the memory location of the memory post.

  * **1.3.10 Annotation**
    * **1.3.10.1** Annotations shall be stored in the system.
    * **1.3.10.2** Annotations should be tested for validity.
    * **1.3.10.3** Annotations shall contain plain text.
    * **1.3.10.4** Annotations should contain links.
    * **1.3.10.5** Annotations should contain images.
    * **1.3.10.6** Annotations should contain videos.
    * **1.3.10.7** Annotations should contain audios.

  * **1.3.11 Recommendation**
    * **1.3.11.1** The system shall recommend memory posts to users on homepage based on users' likes, dislikes, memory posts and tags.
    * **1.3.11.2** The system should recommend memory posts to users on homepage based on users' current location.

  * **1.3.12 Comment**
    * **1.3.12.1** Comments shall contain plain text.
    * **1.3.12.2** Comments shall contain links.
    * **1.3.12.3** Comments shall not be editable.
    
  * **1.3.13 Tag**
    * **1.3.13.1** Tags shall contain plain text.
    * **1.3.13.2** Tags shall not contain space.

## 2. Non-functional Requirements

### 2.1 Accessibility
* **2.1.1** The language of the system shall be English.

### 2.2 Availability
* **2.2.1** The system shall have a web application.
    * **2.2.1.1** Last 3 main versions of Mozilla Firefox shall be supported.
    * **2.2.1.1** Last 3 main versions of Google Chrome shall be supported.
    * **2.2.1.1** Last 3 main versions of Opera shall be supported.
* **2.2.2** The system shall have an Android application.
    * **2.2.2.1** Last 3 main versions of Android shall be supported.

### 2.3 Security
* **2.3.1** The system shall use SSL protocol.
* **2.3.2** Users' passwords shall be kept encrypted in the database.
* **2.3.3** Users' email addresses should be hidden to other users.

### 2.4 Performance
* **2.4.1** The system should respond to a request within at most 3 seconds.
* **2.4.2** The system should be able to support at most 1000 concurrent visitors.

### 2.5 Annotation
* **2.5.1** The W3C Web Annotation Data Model shall be used.
* **2.5.2** JSON-LD should be used for annotation representation as described in the W3C documentation. 

### 2.6 Map
* **2.6.1** Google Maps services shall be used for Main Map.
* **2.6.2** Google Maps services shall be used for Memory Map.