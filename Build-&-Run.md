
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
git clone https://github.com/yourusername/streambox.git
```

**2. Navigate to the Server Directory**

```
cd streambox/server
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