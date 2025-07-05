**📘 HackerSenpai – Secure Course Delivery Platform**
=====================================================

**HackerSenpai** is a two-part application suite built using **Flutter + Firebase** for secure course content delivery and management.

*   **HackerSenpaiAdmin**: Admin app for teachers to manage students and courses.
    
*   **HackerSenpai**: Student app for accessing assigned content securely.
    

**🚀 Features**
---------------

### **✅** 

### **Common Features**

*   🔐 **Firebase Authentication** (Email/Password)
    
*   ⚡ **Firestore-based Data Management**
    

*   *   Root detection: Blocks rooted devices
        
    *   Screenshot and screen recording protection
        
    *   One-device login binding (unique device ID lock)
        

**🛠 HackerSenpaiAdmin (Admin App)**
------------------------------------

> Manage students, courses, chapters, and videos.

### **🧑‍🎓 Student Management**

*   Add students: Name, Email, Student ID, Password, Subjects
    
*   Auto-registers students in Firebase Auth
    
*   Store additional metadata in Firestore:
    

*   Edit or delete students
    

### **📚 Course Management**

*   Create courses (stored under /courses/{courseName})
    
*   Add chapters to courses (with name and description)
    
*   Add videos under chapters (video name, description, Google Drive link)
    
*   Edit and delete courses, chapters, and videos
    

### **🔒 Security**

*   Checks and blocks rooted devices
    
*   Prevents screen recording/screenshots on admin UI (where sensitive info is shown)
    

**📱 HackerSenpai (Student App)**
---------------------------------

> Securely access assigned courses and videos.

### **🔐 Login & Device Lock**

*   Students log in using credentials given by admin
    
*   On **first login**: unique device ID is generated and stored in Firestore
    
*   On **subsequent logins**: app validates device ID before allowing access
    
*   Prevents account sharing across devices
    

### **🏠 Dashboard**

*   Displays student name, ID, and assigned subjects
    
*   Lists courses assigned to the student
    

### **📘 Course Content**

*   *   Course → Chapter → Videos
        
*   GDrive video links streamed using embedded player
    
*   Playlist-style UI to switch between chapters/videos
    

### **🎬 Video Features**

*   Dynamic watermark overlay (shows student’s name/email on video)
    
*   Block screen recording + screenshot
    
*   Mark video as completed (stored in Firestore or locally for progress tracking)
    

### **🔒 Security**

*   Root detection → exits app if rooted
    
*   Block emulators (most common types)
    
*   Privacy-focused playback environment
    

**💻 Tech Stack**
-----------------

*   **Flutter (Android, Web, Windows Ready)**
    
*   **Firebase Auth**
    
*   **Cloud Firestore**
    
*   **Provider (state management)**
    
*   **Device Info Plus (for device ID)**
    
*   **SimBuild Video Player (or similar)**
    

**⚠️ Notes**
------------

*   ⚠️ _Admin app cannot be shared publicly as it’s connected to my personal Firebase instance._
    
*   ✅ _Feel free to explore and use the HackerSenpai (Student App)._
    

**🏗️ Future Enhancements**
---------------------------

*   In-app quizzes and assignments
    
*   Completion certificates
    
*   Offline video support (encrypted storage)
    
*   Admin dashboard analytics
    
*   Notifications for new uploads
    

**🧑‍💻 Author**
----------------

**Rahul Babu M P**

Cybersecurity Enthusiast | Flutter Developer

[Portfolio](https://rahulbabump.online) | [GitHub](https://github.com/rahulthewhitehat) | [LinkedIn](https://linkedin.com/in/rahulthewhitehat)