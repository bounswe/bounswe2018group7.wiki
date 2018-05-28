`version: 1`

## Glossary (_in alphabetical order_)
* **Account:** An entity which uniquely represents a _user_ in the _system_. It consists of a _username_, a real name, a profile picture, an email address and a password.
* **Annotation:** A note, comment or explanation attached to a specific part of a text or an image.
* **Comment Section:** A distinct area in a _memory post_ that contains comments of people about the _memory_ stated in the _memory post_.
* **Homepage:** The main web page of the _system_.
* **Main Map:** A world map which stores indicators of _memory posts_ over related _memory locations_.
* **Memory:** Something that is remembered from the past.
* **Memory Item:** A material that is related to a _memory_.
  * **Memory Location:** The location where a _memory_ took place or to which a _memory_ is related.
  * **Memory Media:** A collection of images, videos and audios that are related to a _memory_.
  * **Memory Story:** A text which contains some information and/or experience about a _memory_.
  * **Memory Time:** The time during which a _memory_ took place or to which a _memory_ is related.
  * **Memory Title:** A brief description about a _memory_.
* **Memory Map:** A map which displays the _memory location_ in a _memory post_.
* **Memory Post:** A post that contains the _memory items_ of a specific _memory_, a _memory map_, a _comment section_ and _tags_.
* **Profile:** A user-specific page which contains _account_ information of a _user_ as well as the _memory posts_ the user has created or liked.
* **Recommendation:** Displaying some _memory posts_, to a _user_ on _homepage_, which the _user_ might find interesting.
* **Registration:** Creating a unique _account_ on the _system_ for sign-in.
* **Search Bar:** A form which allows _users_ to search for _memory posts_ or _users_ in the _system_.
* **System:** The application on which people can create, view, search, comment, like, dislike and annotate _memory posts_.
* **Memory Tag:** A keyword that categorizes a _memory post_.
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
    * **1.1.3.1.1** Users shall be able to see real name of the other users on profile.
    * **1.1.3.1.2** Users shall be able to see username of the other users on profile.
    * **1.1.3.1.3** Users shall be able to see profile picture of the other users on profile.
    * **1.1.3.1.4** Users shall be able to see the memory posts created by the other users on profile.
  * **1.1.3.2** Users shall be able to update their account information on their profile.
    * **1.1.3.2.1** Users shall be able to update their username on their profile.
    * **1.1.3.2.2** Users shall be able to update their real name on their profile.
    * **1.1.3.2.3** Users shall be able to update their profile picture on their profile.
    * **1.1.3.2.4** Users shall be able to update their email address on their profile.
    * **1.1.3.2.5** Users shall be able to update their password on their profile.
  * **1.1.3.3** Users shall be able to delete their profile/account.

* **1.1.4 Memory Post**
  * **1.1.4.1** Users shall be able to view memory posts.
  * **1.1.4.2** Users shall be able to create memory posts.
    * **1.1.4.2.1** Users shall be able to add a memory title to the memory post on creation.
    * **1.1.4.2.2** Users shall be able to add a memory location to the memory post on creation.
    * **1.1.4.2.3** Users shall be able to add a memory time to the memory post on creation.
    * **1.1.4.2.4** Users shall be able to add a memory story to the memory post on creation.
    * **1.1.4.2.5** Users shall be able to add memory media items to the memory post on creation.
    * **1.1.4.2.6** Users shall be able to add tags to the memory post on creation.
  * **1.1.4.3** Users shall be able to update their memory posts.
    * **1.1.4.3.1** Users shall be able to update memory title of their memory posts.
    * **1.1.4.3.2** Users shall be able to update memory location of their memory posts.
    * **1.1.4.3.3** Users shall be able to update memory time of their memory posts.
    * **1.1.4.3.4** Users shall be able to update memory story of their memory posts.
    * **1.1.4.3.5** Users shall be able to update memory media of their memory posts.
    * **1.1.4.3.6** Users shall be able to update tags of their memory posts.
  * **1.1.4.4** Users shall be able to delete their memory posts.
  * **1.1.4.5** Users shall be able to like memory posts.
  * **1.1.4.6** Users shall be able to dislike memory posts.

* **1.1.5 Comment**
  * **1.1.5.1** Users shall be able to add comments to the comment section of a memory post.
  * **1.1.5.2** Users shall be able to delete their comments.
  * **1.1.5.3** Users shall be able to delete any comments in their memory posts.

* **1.1.6 Annotation**
  * **1.1.6.1** Users shall be able to view annotations.
  * **1.1.6.2** Users shall be able to create annotations.
    * **1.1.6.2.1** Users shall be able to annotate memory title.
    * **1.1.6.2.2** Users shall be able to annotate memory story.
    * **1.1.6.2.3** Users shall be able to annotate memory media (images only).
    * **1.1.6.2.4** Users shall be able to annotate comments.
  * **1.1.6.3** Users shall be able to update their annotations.
  * **1.1.6.4** Users shall be able to delete their annotations.
  * **1.1.6.5** Users shall be able to delete any annotations in their memory posts.

* **1.1.7 Search**
  * **1.1.7.1** Users shall be able to search for memory posts using search bar.
    * **1.1.7.1.1** Users shall be able to search for memory posts with keywords.
    * **1.1.7.1.2** Users shall be able to search for memory posts with tags.
  * **1.1.7.2** Users shall be able to search for memory posts on main map.
  * **1.1.7.3** Users shall be able to search for other users with keywords.

* **1.1.8 Admin**
  * **1.1.8.1** Admins shall have all the abilities users have.
  * **1.1.8.2** Admins shall have following privileges:
    * **1.1.8.2.1** Admins shall be able to ban any accounts in the system.
    * **1.1.8.2.2** Admins shall be able to delete any accounts (profiles) in the system.
    * **1.1.8.2.3** Admins shall be able to delete any memory posts in the system.
    * **1.1.8.2.4** Admins shall be able to delete any annotations in the system.
    * **1.1.8.2.5** Admins shall be able to delete any comments in the system.

### 1.2 Guest Requirements
  * **1.2.1 Sign-Up**
    * **1.2.1.1** Guests shall be able to sign up by providing a username, a real name (optional), a profile picture (optional), an email address and a password.
    * **1.2.1.2** Guests should be able to sign up via their Facebook account.

  * **1.2.2 Memory Post**
    * **1.2.2.1** Guests shall be able to view all parts of a memory post.
  
  * **1.2.3 Comment**
    * **1.2.3.1** Guests shall be able to view comments.

  * **1.2.4 Annotation**
    * **1.2.4.1** Guests shall be able to view annotations.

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
    * **1.3.4.2** Accounts shall have a real name (optional).
    * **1.3.4.3** Accounts shall have a profile picture (optional).
    * **1.3.4.4** Accounts shall have an email address.
    * **1.3.4.5** Accounts shall have a password.

  * **1.3.5 Username**
    * **1.3.5.1** Usernames shall contain letters and digits only.
    * **1.3.5.2** Usernames shall start with a letter.
    * **1.3.5.3** Usernames shall contain at least 2 characters.
    * **1.3.5.4** Usernames shall contain at most 32 characters.

  * **1.3.6 Password**
    * **1.3.6.1** Passwords shall contain at least 8 characters.
    * **1.3.6.2** Passwords shall contain at most 24 characters.
    * **1.3.6.3** The system shall provide users with a password recovery mechanism.

  * **1.3.7 Profile**
    * **1.3.7.1** The system shall provide users with a profile.
    * **1.3.7.2** Profiles shall store users' account information.
    * **1.3.7.3** Profiles shall store users' memory posts.
    * **1.3.7.4** Profiles shall store the memory posts user has liked.

  * **1.3.8 Homepage**
    * **1.3.8.1** Homepage shall contain main map.
    * **1.3.8.2** Homepage shall contain most recently created memory posts.
      * **1.3.8.2.1** The system shall allow users to see all the most recent memory posts.
      * **1.3.8.2.2** The system shall allow guests to see the most recent 10 memory posts only.
    * **1.3.8.3** Homepage shall contain recommended memory posts (for users only).

  * **1.3.9 Memory Post**
    * **1.3.9.1** Memory posts shall have a `created time` attribute.
    * **1.3.9.2** Memory posts shall have a `created by` attribute.
    * **1.3.9.3** Memory posts shall have a `like count` attribute.
    * **1.3.9.4** Memory posts shall have a `dislike count` attribute.
    * **1.3.9.5** Memory posts shall have a `comment count` attribute.
    * **1.3.9.6** Memory posts shall have a memory map.
    * **1.3.9.7** Memory posts shall be required to have a memory title.

  * **1.3.10 Memory Item**
    * **1.3.10.1 Memory Title**
      * **1.3.10.1.1** Memory Titles shall contain plain text only.
      
    * **1.3.10.2 Memory Location**
      * **1.3.10.2.1** Memory Locations should be selected from a map.
      * **1.3.10.2.2** Memory Locations should support `points`.
      * **1.3.10.2.3** Memory Locations should support `regions`.
      * **1.3.10.2.4** Memory Locations should support `paths`.
      * **1.3.10.2.5** Memory Locations should support `geolocation names`.
      
    * **1.3.10.3 Memory Time**
      * **1.3.10.3.1** Memory Times should be selected from a calendar.
      * **1.3.10.3.2** Memory Times should support basic temporal units.
        * **1.10.8.3.2.1** Basic temporal units should support `month` format.
        * **1.10.8.3.2.2** Basic temporal units should support `year` format.
        * **1.10.8.3.2.3** Basic temporal units should support `decade` format.
        * **1.10.8.3.2.4** Basic temporal units should support `day and month` format.
        * **1.10.8.3.2.5** Basic temporal units should support `month and year` format.
        * **1.10.8.3.2.6** Basic temporal units should support `day, month and year` format.
      * **1.3.10.3.3** Memory Times should support time intervals between basic time units.

    * **1.3.10.4 Memory Story**
      * **1.3.10.4.1** Memory Stories shall contain plain text only.

    * **1.3.10.5 Memory Media**
      * **1.3.10.5.1** Image files shall be supported.
      * **1.3.10.5.2** Video files shall be supported.
      * **1.3.10.5.3** Audio files shall be supported.

  * **1.3.11 Memory Map**
    * **1.3.11.1** Memory Maps shall not be editable by anyone.
    * **1.3.11.2** The system shall set the memory map of a memory post to the memory location of the memory post.

  * **1.3.12 Main Map**
    * **1.3.12.1** Main Map shall not be editable by anyone.
    * **1.3.12.2** Main Map shall contain indicator of memory posts in the system over related memory locations.

  * **1.3.13 Annotation**
    * **1.3.13.1** Annotations shall be stored in the system.
    * **1.3.13.2** Annotations should be tested for validity.
    * **1.3.13.3** Annotations shall contain plain text.
    * **1.3.13.4** Annotations should contain links.
    * **1.3.13.5** Annotations should contain images.
    * **1.3.13.6** Annotations should contain videos.
    * **1.3.13.7** Annotations should contain audios.

  * **1.3.14 Recommendation**
    * **1.3.14.1** The system shall recommend memory posts to users on homepage based on users' likes, dislikes, memory posts and tags.
    * **1.3.14.2** The system should recommend memory posts to users on homepage based on users' current location.

  * **1.3.15 Comment**
    * **1.3.15.1** Comments shall contain plain text.
    * **1.3.15.2** Comments should contain links.
    * **1.3.15.3** Comments shall not be editable.
    
  * **1.3.16 Tag**
    * **1.3.16.1** Tags shall contain alphanumeric characters only.
    
  * **1.3.17 Search**
    * **1.3.17.1** When users search for memory posts with keywords, the system shall retrieve memory posts which contain specified keywords in memory title, memory story or memory location.
    * **1.3.17.2** When users search for memory posts with tags, the system shall retrieve memory posts which have specified tags.
    * **1.3.17.3** When users search for other users with keywords, the system shall retrieve accounts (profiles) which contain specified keywords in username or real name.

## 2. Non-functional Requirements

### 2.1 Accessibility
* **2.1.1** The language of the system shall be English.

### 2.2 Availability
* **2.2.1** The system shall have a web application.
    * **2.2.1.1** 3 most recent main versions of Mozilla Firefox shall be supported.
    * **2.2.1.2** 3 most recent main versions of Google Chrome shall be supported.
    * **2.2.1.3** 3 most recent main versions of Opera shall be supported.
* **2.2.2** The system shall have an Android application.
    * **2.2.2.1** 3 most recent main versions of Android shall be supported.

### 2.3 Security
* **2.3.1** The system shall use SSL protocol.
* **2.3.2** Users' passwords shall be kept encrypted in the database.
* **2.3.3** Users' email addresses should be hidden to other users on their profile.

### 2.4 Performance
* **2.4.1** The system should respond to a request within at most 3 seconds.
* **2.4.2** The system should be able to support at most 1000 concurrent visitors.

### 2.5 Annotation
* **2.5.1** The W3C Web Annotation Data Model shall be used.
* **2.5.2** JSON-LD should be used for annotation representation as described in the W3C documentation. 

### 2.6 Map
* **2.6.1** Google Maps services shall be used for Main Map.
* **2.6.2** Google Maps services shall be used for Memory Map.