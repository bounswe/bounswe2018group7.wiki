## Glossary

* `System` The application on which people can create, view, search, comment, like and dislike Memory Posts.
* `Registration` Creating an a unique account on the system for sign-in.
* `Visitor` A person who visits the system.
* `Member` A person who is registered to the system.
* `User` A person who is signed-in to the system.
* `Admin` A person who is signed-in to the system and has the full control of the system.
* `Guest` A person who visits the application and is not signed-in to the application.

_INSERT HERE A VENN DIAGRAM OF USER TYPES_

* `Memory Post` A post that contains the Memory Items of a specific Memory, a Comment Section and Tags.
* `Memory` A historic event or object which is described by some Memory Items in a Memory Post.
* `Memory Item` A memory item is a material that is related to a Memory.
  * `Description` A brief sentence about a Memory.
  * `Story` An entity which contains some information or a memory of a person about a Memory.
  * `Memory Time` The time during which a Memory took place.
  * `Memory Location` The location where a Memory took place.
  * `Memory Media` A collection of images, videos and audios that are related to a Memory.
  * `Memory Map` A map which displays a Memory Location in a Memory Post.
* `Homepage` The main page of the system
* `Profile` A user-specific page which contains available information (bio, username, email, etc.) about the user and contains the Memory Posts the user created, commented, annotated, liked and disliked.
* `Main Map` A world map which displays every memory' description over the related memory's location.
* `Recommendation` Displaying some Memory Posts, to a user on homepage, in which the user might be interested.
* `Annotation` A text content that is attached to a Memory Item (except for video and audio) or to a Comment.
* `Comment` A content about a Memory written in the Comment Section in a Memory Post.
* `Comment Section` An distinct area in a Memory Post that contains comments about the Memory stated in a Memory Post.
* `Tag` A keyword that categorizes a Memory Post.

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Sign-Up (Registration)
* **1.1.1.1** Guests shall be able to sign-up by providing a username, a real name (optional), an email address and a password.
* **1.1.1.2** Guests should be able to sign-up via their Facebook account.

#### 1.1.2 Sign-In
*  **1.1.2.1** Members shall be able to **_Sign In_** using their username and password.
*  **1.1.2.2** Members shall be able to **_Sign In_** using their email address and password.
*  **1.1.2.3** Members should be able to **_Sign In_** using their Facebook account.

#### 1.1.3 Sign-Out
*  **1.1.3.1** Users shall be able to **_Sign Out_** from the system.

#### 1.1.4 Profile
*  **1.1.4.1** Users shall be able to update all the information except username on their profile.
*  **1.1.4.2** Users shall be able to delete their profile (hence, their account).
*  **1.1.4.3** Users shall be able to view profiles of members.

#### 1.1.5 Memory Posts
*  **1.1.5.1** Visitors shall be able to view memory posts.
*  **1.1.5.2** Users shall be able to create memory posts.
  * *1.1.5.2.1* Users shall be able to add memory items to a memory post on creation.
  * *1.1.5.2.2* Users shall be able to add tags to a memory post on creation.
*  **1.1.5.3** Users shall be able to update any parts of a memory post that are created by them.
*  **1.1.5.4** Users shall be able to delete any parts of a memory post that are created by them.
*  **1.1.5.5** Admins shall be able to delete any memory post in the system.
*  **1.1.5.6** Users shall be able to add comments to the comment section of a memory item.
*  **1.1.5.7** Users shall be able to like a memory post.
*  **1.1.5.8** Users shall be able to dislike a memory post.

#### 1.1.6 Memory Items
*  **1.1.6.1** Description
*  **1.1.6.2** Story
*  **1.1.6.3** Memory Time
*  **1.1.6.4** Memory Location
*  **1.1.6.5** Memory Media
*  **1.1.6.6** Memory Map

#### 1.1.7 Annotation
*  **1.1.7.1** Users shall be able to annotate memory items except videos and audios.
*  **1.1.7.2** Users shall be able to annotate text content of comments.
*  **1.1.7.3** Users shall be able to update annotation created by them.
*  **1.1.7.4** Users shall be able to delete annotation created by them.
*  **1.1.7.5** Admins shall be able to delete any annotations in the system.

#### 1.1.8 Search
*  **1.1.8.1** Users shall be able to search memory posts.
  * *1.1.8.1.1* Users shall be able to search memory posts by keywords contained in description.
  * *1.1.8.1.2* Users shall be able to search memory posts by tags.
  * *1.1.8.1.3* Users shall be able to search memory posts by usernames of members.
*  **1.1.8.2** Users shall be able to search members.
  * *1.1.8.2.1* Users shall be able to search members by their username.
  * *1.1.8.2.2* Users shall be able to search members by their real name.
*  **1.1.8.3** Users shall be able to search memory posts on main map.
  * *1.1.8.3.1* Users shall be able to search memory posts on main map by keywords contained in description.
  * *1.1.8.3.2* Users shall be able to search memory posts on main map by tags.
  * *1.1.8.3.3* Users shall be able to search memory posts on main map by usernames of members.

### 1.2 System Requirements

#### 1.2.1 Sign-Up (Registration)

#### 1.2.2 Sign-In

#### 1.2.3 Sign-Out

#### 1.2.4 Profile
*  **1.2.4.1** The system shall provide members a profile.

#### 1.2.5 Memory Posts
*  **1.2.5.1** Memory posts shall have a _created time_ attribute.
*  **1.2.5.2** Memory posts shall have a _created by_ attribute.
*  **1.2.5.3** Memory post shall have a _like count_ attribute.
*  **1.2.5.4** Memory post shall have a _dislike count_ attribute.
*  **1.2.5.4** Memory post shall have a _comment count_ attribute.

#### 1.2.6 Memory Items
*  **1.2.6.1** Description
*  **1.2.6.2** Story
*  **1.2.6.3** Memory Time
*  **1.2.6.4** Memory Location
*  **1.2.6.5** Memory Media
*  **1.2.6.6** Memory Map

#### 1.2.7 Annotation
*  **1.2.7.1** Annotations shall be stored according to _W3C Web Annotation Data Model_.
*  **1.2.7.2** _JSON-LD_ should be used for annotation representation.
*  **1.2.7.3** _JSON-LD_ should be tested for validity.

#### 1.2.8 Search
*  **1.2.8.1** ???

#### 1.2.9 Recommendation
*  **1.2.9.1** The system should recommend memory posts to visitors on homepage based their current location.
*  **1.2.9.2** The system shall recommend memory posts to users on homepage based on their likes, dislikes, memory posts, tags.

## 2. Non-functional Requirements

### 2.1 Security Requirements

#### 2.1.1 User Information Security
*  **2.1.1.1** Users' passwords shall be kept encrypted in the database.
*  **2.1.1.2** Users' email should be hidden in Profile page to other users.

### 2.2 Compatibility

#### 2.2.1 Annotation
*  **2.2.1.1** The W3C Web Annotation Data Model shall be used.
*  **2.2.1.2** JSON-LD should be used for annotation representation as described in the W3C documentation.  

#### 2.2.2 Environments
*  **2.2.2.1** The application is expected to have a web client.
*  **2.2.2.2** <Browser support>

### 2.3. System Requirements
* **2.3.1** The system language should be English.

### 2.4 Comments
* **2.4.1** Comments shall contain images, videos and links.
