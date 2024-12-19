
***

### Prerequisites

Before installing and running Streambox, ensure you have the following installed:

* **For Web Version:**

    - Node.js (version 14.x or later)
    - npm (Node Package Manager)
    - A POSIX-compliant system (Linux, macOS) for the TCP server

* **For Android App Version:**

    - Android Studio
    - Android device or emulator running API level 21 (Lollipop) or higher

* **Database:**

    - MongoDB (ensure it's running and accessible)

***


### Installation Steps

**1. Clone the Repository**

```
git clone https://github.com/ZoharMashiah/Youtube-clone-project.git
```

**2. Navigate to the Server Directory**

```
cd Youtube-clone-project/server
```


***

### Building the TCP Server

The TCP server is responsible for managing user watch history and providing video recommendations.

**Navigate to the TCP Server Directory**

```
cd tcp-server
```

**Compile the TCP Server**

```
make
```

_Note: The TCP server must be built on a POSIX-compliant system._


***


### Running the TCP Server

**Start the TCP Server**

```
./tcpServer
```

_Ensure the server is running before starting the Node.js application._


***


### Running the Node.js Application

**Navigate Back to the Server Directory**

```
cd ..
```

**Install Dependencies**

```
npm install
```

**Start the Application**


```
npm start
```


***

### MongoDB Setup Instructions
In this section, you will learn how to connect MongoDB to your project using MongoDB Compass and import data into your collections for the Streambox platform.

**1. Install MongoDB and MongoDB Compass**

Make sure that MongoDB and MongoDB Compass are installed on your machine.

* Download MongoDB: [MongoDB Community Server](https://www.mongodb.com/try/download/community)

* Download MongoDB Compass: [MongoDB Compass](https://www.mongodb.com/products/compass)

**2. Open MongoDB Compass**

Launch MongoDB Compass.

In the main screen of MongoDB Compass, click Connect to connect to the default MongoDB server (localhost:27017) unless your server is hosted elsewhere.

**3. Start Your Server**
Before continuing, ensure that your MongoDB server is running:

Navigate to your project folder where the MongoDB server is configured.

**Run the following commands to start the server:**

```
cd server
npm start
```

Return to MongoDB Compass after the server is successfully running.

**4. View the Collections**

After connecting in MongoDB Compass, you will see the available databases.

Look for the api database in the list.

Inside the api database, you will see collections such as:

* comments
* users
* videos

**5. Import Data into Collections**

**To populate your collections with data, follow these steps:**

* Select one of the collections (e.g., comments, users, videos).

* In the collection view, click on Add Data at the top right, and select Import JSON or CSV.

* A dialog will appear, allowing you to import the data.

**Locate the Data Files:**

* Navigate to the project folder in your file explorer.

* Open the data folder.

* Select the appropriate .json or .csv file corresponding to the collection you're importing (e.g., comments.json, users.json, videos.json).

* Click Open to import the data into the collection.

**6. Verify the Data**

After importing the data, you should see the newly added records appear within the collections (comments, users, and videos).

You can now switch to your web or Android app and verify that the data has been updated accordingly.

***


### Accessing Streambox

* **Web Version:**

Open your web browser and navigate to `http://localhost:3000` to access the Streambox web application.

**Android App Version:**

1. Open Android Studio.
1. Import the Android project located in `streambox/android`.
1. Build and run the app on an emulator or connected device.


***

### Notes

* Ensure MongoDB is running and properly configured.
* Adjust firewall settings if necessary to allow network connections.
* For any issues during installation, refer to the [FAQ](https://github.com/ZoharMashiah/Youtube-clone-project/wiki/Build-%26-Run/FAQ) or contact the development team.

---
[< Previous](Screenshots) | [Home](Home) | [Next >](User-Guide)
---