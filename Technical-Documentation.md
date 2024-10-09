### Architecture Overview

***

### System Architecture Diagram

(Include a visual diagram here illustrating the system architecture, showing how the web client, Android app, web server, TCP server, and database interact.)

***

### Components Description
* **Client Applications:**

    - Web Application: Built with React.js for the frontend and Node.js for the backend.
    - Android App: Developed using Android SDK, following the MVVM (Model-View-ViewModel) architecture.

* **Web Server:**

    - Handles HTTP requests from clients.
    - Manages user authentication, video uploads, and data retrieval.
    - Built using Express.js.

* **TCP Server:**

    - Manages user watch history.
    - Provides video recommendations based on viewing patterns.
    - Written in C++ with multithreading capabilities.

* **Database:**

    - MongoDB: Used for data storage.
    - Stores user information, video metadata, comments, and watch history.