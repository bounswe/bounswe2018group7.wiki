`version: 2`

## Glossary
* **Account:** An entity which uniquely represents a person in the _system_. It consists of a _username_, a real name (optional), a profile picture (optional), an email address and a password.
* **Annotation:** A note, comment or explanation attached to a specific part of a text or an image. It can contain plain text, link, image, video and audio.
* **Comment Section:** A distinct area in a _memory-post_ that contains comments of the people about the _memories_ stated in the _memory-post_.
* **Homepage:** The main entry page of the _system_.
* **Main-Map:** A world map which stores indicators of _memory-posts_ over related _memory-locations_.
* **Member:** A person who has an _account_ on the _system_.
  * **Admin:** A _member_ who has the full control of the _system_.
* **Memory:** Something that is remembered from the past.
* **Memory-Item:** A material that is related to a _memory_.
  * **Memory-Location:** The location where a _memory_ took place or to which a _memory_ is related. It can consists of any combinations of `point`s, `region`s, and `path`s. A _memory_ can have multiple locations.
  * **Memory-Media:** A collection of images, videos and audios that are attached to a _memory_.
  * **Memory-Story:** A plain text which contains some information and/or experience about a _memory_.
  * **Memory-Time:** The time during which a _memory_ took place or to which a _memory_ are related. It can consists of any combinations of `point`s and `interval`s (`day`, `month`, `year`, `decade`, etc.). A _memory_ can have multiple times.
  * **Memory-Title:** A plain text which contains a brief description about a _memory_.
* **Memory-Map:** A map which displays the _memory-locations_ in a _memory-post_.
* **Memory-Post:** A post that contains the _memory-items_ of some _memories_, a _memory-map_, a _comment section_ and _tags_. Only reqiured part is the _memory-title_.
* **Password:** A secret word of at least 8 characters a member has to provide for signing in.
* **Profile:** A member specific page which contains _account_ information of a _member_ as well as the _memory-posts_ the member has created or liked.
* **Recommendation:** Displaying some _memory-posts_, to a _user_ on _homepage_, based on the tags the user has created.
* **Signing Up:** Creating a unique _account_ on the _system_ for sign-in.
* **Search Bar:** A text input which allows _users_ to search for _memory-posts_ or _accounts_ in the _system_.
* **System:** The application on which people can create, view, search, comment, like, dislike and annotate _memory-posts_.
* **Tag:** An alphanumeric keyword that categorizes a _memory-post_.
* **Username:** A sequence of at least 2, at most 32 alphanumeric characters that uniquely identifies an _account_ of the _system_.
* **Visitor:** A human being or a computer bot/program that visits the _system_ (is online on the _system_).
  * **Guest:** A _visitor_ who is not signed-in to the _system_.
  * **User:** A _visitor_ who is signed-in to the _system_.

***

## 1. Functional Requirements

### 1.1 User Requirements  
* **1.1.1 Sign-Out**
  * **1.1.1.1** Users shall be able to sign out from the system.

* **1.1.2 Profile**
  * **1.1.2.1** Users shall be able to view the followings on the profile of other members.
    * Real name
    * Username
    * Profile picture
    * Created memory-posts
  * **1.1.2.2** Users shall be able to view the followings on their own profile:
    * All account information except password
    * Created memory-posts
    * Liked memory-posts
  * **1.1.2.3** Users shall be able to update their account on their profile.
    * **1.1.2.3.1** Users shall be able to update their username on their profile.
    * **1.1.2.3.2** Users shall be able to update their real name on their profile.
    * **1.1.2.3.3** Users shall be able to update their profile picture on their profile.
    * **1.1.2.3.4** Users shall be able to update their email address on their profile.
    * **1.1.2.3.5** Users shall be able to update their password on their profile.
  * **1.1.2.4** Users shall be able to delete their account on their profile.

* **1.1.3 Memory-Post**
  * **1.1.3.1** Users shall be able to view any memory-posts.
  * **1.1.3.2** Users shall be able to create memory-posts.
  * **1.1.3.3** Users shall be able to update the following items of their memory-posts:
    * Memory-Title
    * Memory-Location
    * Memory-Time
    * Memory-Story
    * Memory-Media
    * Tags
  * **1.1.3.4** Users shall be able to delete their memory-posts.
  * **1.1.3.5** Users shall be able to like or dislike any memory-posts.

* **1.1.4 Comment**
  * **1.1.4.1** Users shall be able to add comments to the comment section of any memory-posts.
  * **1.1.4.2** Users shall be able to delete their comments.

* **1.1.5 Annotation**
  * **1.1.5.1** Users shall be able to view any annotations.
  * **1.1.5.2** Users shall be able to create annotations for the following items:
    * Memory-Title
    * Memory-Story
    * Memory-Media (images only)
    * Comments
  * **1.1.5.3** Users shall be able to update their annotations.
  * **1.1.5.4** Users shall be able to delete their annotations.

* **1.1.6 Search**
  * **1.1.6.1** Users shall be able to search for any combinations of the following items of memory-posts via search bar:
    * Memory-Title
    * Memory-Story
    * Memory-Time
    * Memory-Location
    * Tags
  * **1.1.6.2** Users shall be able to search for annotations via search bar.
  * **1.1.6.3** Users shall be able to search for memory-posts on main-map.
  * **1.1.6.4** Users shall be able to search for any combinations of the following items of accounts via search bar:
    * Username
    * Real name

### 1.2 Admin Requirements
* **1.2.1** Admins shall have all the abilities users have.
* **1.2.2** Admins shall be able to ban any accounts in the system.
* **1.2.3** Admins shall be able to delete any of the followings from the system:
  * Accounts
  * Memory-Posts
  * Annotations
  * Comments

### 1.3 Guest Requirements
* **1.3.1 Sign-In**
  * **1.3.1.1** Guests shall be able to sign in (if they have an account) with one of the following combinations:
    * Username and password.
    * Email address and password.
  * **1.3.1.2** Guests should be able to sign in via their Facebook account.

* **1.3.2 Sign-Up**
  * **1.3.2.1** Guests shall be able to sign up on the system.
  * **1.3.2.2** Guests should be able to sign up via their Facebook account.

 * **1.3.3 Memory-Post**
   * **1.3.3.1** Guests shall be able to view only 10 most recently created memory-posts.
   * **1.3.3.2** Guests shall be able to view all parts of a memory-post.

* **1.3.4 Annotation**
  * **1.3.4.1** Guests shall be able to view all the annotations of a memory-post.

### 1.4 System Requirements
  * **1.4.1 Password**
    * **1.4.1.1** The system shall provide users with a password recovery mechanism.

  * **1.4.2 Recommendation**
    * **1.4.2.1** The system shall recommend memory-posts to users.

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
* **2.3.1** Passwords shall be kept encrypted in the database.
* **2.3.2** Members' email addresses should be hidden to other members.

### 2.4 Annotation
* **2.4.1** The annotations shall be compliant with The W3C Web Annotation Data Model.

### 2.5 Map
* **2.5.1** Google Maps services shall be used for main-map and memory-maps.