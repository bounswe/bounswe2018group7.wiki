# Requirements

## Glossary

* **System:** The interaction platform of the whole Web and Android users.

* **User:** The registered members of our application.

* **Guest:** Unregistered visitors to the site / application.

* **Home Page:** The main page shown to a user after the user signs in.

* **Memory Item:** The main kind of post that contains description, time and location. 
 
* **Profile:** The users main page which contains the memory items user posted, liked, commented and annotated. 

* **Recommendation:** Displaying the memory items which are based on the memory items that user liked, shared, commented, posted and annotated.

* **Annotation:** Explanation attached to any point avaliable.

* **Story:** The description of a memory item.

* **Location:** The place of the described memory.

* **Comment:** The area which users can leave comments to the post.

* **Tag:** The titles that catagorizes the memory items according to the main subjects of the stories.


## 1. Functional Requirements

### 1.1 User Type Requirements

  * #### 1.1.1. Sign Up / Sign In
    > New users are expected to **_Sign Up_** by either providing their necessary information (phone, e-mail etc.).
    > Already registered users can **_Sign In_** by their given valid information (username, e-mail, phone etc.).

  * #### 1.1.2. Profile
    > Users should have profile pages so that they can see & manage their previously shared & liked memory items.

  * #### 1.1.3. Creating Memory Items
    > Memory Items will have **locations**, **publish times** and **stories**. Stories are often related to a given **time**, **people**, and **location**. 
    > The location of the memory items should be selected from Google Maps services.
    > Users should specify tags for each post.
    > Memory items can contain text, audio, image, video, link in any format.

  * #### 1.1.4. Comment on Memory Items
    > Users can comment to a memory item.
    > Comments can contain images, videos and links as well.

  * #### 1.1.5. Like Memory Items
    > Users shall be able to like memory items and store them in a favorite memory items section.
    > Users can also dislike a memory item, so that users' recommendations can be customized.

  * #### 1.1.6. Annotate Memory Items
    > The W3C Web Annotation Data Model shall be used. JSON-LD should be used for annotation representation as described in the W3C documentation. 

  * #### 1.1.7. Search Memory Items
    > Users shall be able to search and find the desired memory items.
    > Users can search memory items by descriptions and filter them by tags.

### 1.2. System Type Requirements
  * #### 1.2.1. Recommendation
    > The application shall provide recommendations to users. 
    > It can be based on users' likes, comments, memory items or location.
  * #### 1.2.2. Home Page Design
    > Users shall encounter with a map showing posted memory items' locations after logging in. 
    > Users shall see the recommended or top rated memory items under the map after logging in.

## 2. Non-functional Requirements

### 2.1 Security Requirements
  * #### 2.1.1. User Information Security
     > Users' passwords should be kept encrypted in the database.
     > Users' profile can be viewed only by users.

### 2.2. Compatibility
  * #### 2.2.1. Annotation
    > The W3C Web Annotation Data Model shall be used. JSON-LD should be used for annotation representation as described in the W3C documentation.  
  * #### 2.2.2. Environments
    > The application is expected to have a web client.

### 2.3. System Requirements
> The system language should be English.
