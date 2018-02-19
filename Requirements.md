# Requirements

## Glossary

* **System:** The interaction platform of the whole Web and Android users.

* **User:** The registered members of our application.

* **Guest:** Unregistered visitors to the site / application.

* **Home Page:** The main page shown to a user when the user first open the applicaton.

* **Memory Item:** The main kind of post that contains description, time and location. 
 
* **Profile:** The users main page which contains the memory items user posted, liked, commented and annotated. 

* **Recommendation:** Displaying the memory items which are based on the memory items that user liked, commented, posted and annotated.

* **Annotation:** Explanation attached to any point avaliable.

* **Story:** The description of a memory item.

* **Location:** The place of the described memory.

* **Comment:** The area which users can leave comments to the post.

* **Tag:** The titles that catagorizes the memory items according to the main subjects of the stories.


## 1. Functional Requirements

### 1.1 User Type Requirements

  * #### 1.1.1 Sign Up
    * 1.1.1.1 New users are expected to **_Sign Up_** by either providing their necessary information (username, real name, e-mail, password).

  * #### 1.1.2 Sign In
    * 1.1.2.1 Already registered users shall **_Sign In_** by their given valid information (username, e-mail)
    * 1.1.2.2 Already registered users should **_Sign In_** via FaceBook.

  * #### 1.1.3 Sign Out
    * 1.1.3.1 Already signed in users can **_Sign Out_** from the Application.

  * #### 1.1.4 Profile
    * 1.1.4.1 Users should have profile pages so that they can see & manage their previously posted & liked memory items.

  * #### 1.1.5 Creating Memory Items
    * 1.1.5.1 Memory Items will have **locations**, **publish times** and **stories**. Stories are often related to a given **time**, **people**, and **location**. 
    * 1.1.5.2 The location of the memory items should be selected from Google Maps services.
    * 1.1.5.3 Users should specify tags for each post.
    * 1.1.5.4 Memory items can contain text, audio, image, video, link in any format.

  * #### 1.1.6 Memory Items (<Maybe Subtitles Here>)
    * 1.1.6.1 Users can comment to a memory item.
    * 1.1.6.2 Users Shall Like Memory Items
    * 1.1.6.3 Users Shall Dislike Memory Items
    * 1.1.6.4 Users Shall Store Memory Items
    * 1.1.6.5 Users Shall Annotate Memory Items (Split items)

  * #### 1.1.7. Search
    * 1.1.7.1 Users shall search Memory Items by tags in search bar
    * 1.1.7.2 Users shall search Memory Items on map
    * 1.1.7.3 Users should search others users by username

### 1.2. System Type Requirements
  * #### 1.2.1. Recommendation
     * 1.2.1.1 The application shall provide recommendations to users. 
     * 1.2.1.2 It should be based on users' likes, tags, memory items or location.

## 2. Non-functional Requirements

### 2.1 Security Requirements
  * #### 2.1.1 User Information Security
     * 2.1.1.1 Users' passwords shall be kept encrypted in the database.
     * 2.1.1.2 Users' email should be hidden in Profile page to other users.

### 2.2 Compatibility
  * #### 2.2.1 Annotation
    * 2.2.1.1 The W3C Web Annotation Data Model shall be used.
    * 2.2.1.2 JSON-LD should be used for annotation representation as described in the W3C documentation.  
  * #### 2.2.2 Environments
    * 2.2.2.1 The application is expected to have a web client.
    * 2.2.2.2 <Browser support>

### 2.3. System Requirements
* 2.3.1 The system language should be English.

### 2.4 Comment Requirements
2.4.1 Comments shall contain images, videos and links.
