### Architecture Overview

***

### System Architecture Diagram

![ארכיטקטורה](https://github.com/user-attachments/assets/5283e8ef-0057-42f2-a5c8-af9f2e0dcbe6)

***

### Components Description
* **Client Applications:**

    - Web Application: Built with React.js for the frontend and Node.js for the backend.
    - Android App: Developed using Android SDK, following the MVVM (Model-View-ViewModel) architecture.

* **Web Server:**

    - Handles HTTP requests from clients.
    - Manages user authentication, video uploads, and data retrieval.
    - Built using Express.js in Node.js.

* **TCP Server:**

    - Manages user watch history.
    - Provides video recommendations based on viewing patterns.
    - Written in C++ with multithreading capabilities.

* **Database:**

    - MongoDB: Used for data storage.
    - Stores user information, video metadata, comments, and watch history.

***

### Technologies Used

***

**Frontend Technologies**

* **React.js:** For building dynamic user interfaces.
* **Context API:** For state management across components.
* **CSS Modules:** For styling components.
* **React Router:** For handling routing in the web application.
* **Android SDK:** For developing the Android application.
* **Material Components:** For consistent UI elements on Android.


***

**Backend Technologies**

* **Node.js:** Server-side JavaScript runtime.
* **Express.js:** Web framework for building APIs.
* **C++:** For the TCP server, handling low-level operations and multithreading.

***

**Database**

* **MongoDB:** NoSQL database for storing application data.
* **Mongoose:** ODM (Object Data Modeling) library for MongoDB and Node.js.

***

**Authentication Mechanisms**

* JWT (JSON Web Tokens): For secure user authentication and authorization.

***
### TCP Server Details

***

**Role in the Application**
* Manages user watch history and provides personalized video recommendations.
* Communicates with the web server and database to update user data.

**How it Manages User Watch History**
* Receives data on videos watched by users.
* Updates the MongoDB database with watch history information.
* Analyzes data to recommend videos that other users with similar watch patterns have enjoyed.

**Communication Protocols**
* **Sockets:** Uses TCP sockets for communication between clients and the server.
* **Multithreading:** Handles multiple client connections simultaneously using C++ threads.
* **Graceful Shutdown:** Implements signal handling to shut down the server gracefully upon receiving a termination signal.

***

## API Documentation

### Comments API

**Endpoint:** `/comments`
**Methods:**
* `GET /:` Retrieve all comments.

* `GET /:commentId:` Retrieve a specific comment by its ID.

* `POST /:` Post a new comment.

* `POST /:`commentId: Post a reply to a specific comment.

* `PATCH /:`commentId: Update a specific comment.

* `DELETE /:` Delete all comments.

* `DELETE /:`commentId: Delete a specific comment.

**Purpose:** Manages comments and replies within the system.

**Request Parameters:**

**commentId:** The ID of the comment to interact with.

**Response Format:** JSON object containing comment details​(commentRoutes).

### Feed API

**Endpoint:** `/api/videos`

**Methods:**

* `GET /:` Retrieve the video feed for the user.

* `POST /filter:` Filter videos based on provided criteria.

**Purpose:** Provides a feed of videos for users and allows filtering by specific parameters.

### Request Parameters:

Video filtering criteria.

**Response Format:** JSON object containing a list of videos​(feedRoutes).

### Token API

**Endpoint:** `/token`

### Methods:

* `POST /:` Login a user and return a token.

* `GET /:` Verify the validity of a token.

**Purpose:** Manages user login and token validation for authentication purposes.

**Request Parameters:**

**token:** The token for authentication.

**Response Format:** JSON object with token or verification status​(tokenRoutes).

### User API

**Endpoint:** `/users`

**Methods:**

* `GET /:id:` Retrieve a specific user by ID.

* `POST /:` Create a new user.

* `PATCH /:id:` Update user details.

* `DELETE /:id:` Delete a user.

**Purpose:** Handles user creation, retrieval, update, and deletion.

**Request Parameters:**

**id:** The ID of the user.

**Response Format:** JSON object with user details​(userRoutes).

### Video API

**Endpoint:** `/videos`

**Methods:**

* `GET /:` Retrieve the list of videos uploaded by a user.

* `POST /:` Upload a new video.

* `GET /:pid:` Retrieve details of a specific video.

* `PATCH /:pid:` Update a specific video.

* `DELETE /:pid:` Delete a specific video.

* `POST /:pid/action:` Like or dislike a video.

**Purpose:** Manages video uploads, retrieval, and interactions (like/dislike).

**Request Parameters:**

**pid:** The ID of the video.

**Response Format:** JSON object with video details​(videoRoutes).

---
[< Previous](User-Guide) | [Home](Home) | [Next >](Development-Team)
---
