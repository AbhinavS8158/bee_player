# 🎵 Bee Player

Bee Player is a Flutter-based multimedia application designed to play both audio and video files stored on a user's device. The app focuses on performance, clean UI, and efficient local media management.

---

## 🚀 Features

### 🎧 Audio Player

* Fetch and display all local audio files
 
* Play, pause, skip, and seek functionality
  
* Mark songs as favorites
  
* Recently played tracks

### 🎬 Video Player

* Display local video files
  
* Smooth playback using Flick Video Player
  
* Generate and show video thumbnails

### 📂 Playlist Management

* Create custom playlists

* Add/remove songs and videos
  
* Separate playlists for audio and video

### 🔍 Search

* Search audio and video files easily

### 💾 Local Storage

* Uses Hive database for storing:

  * Songs
    
  * Videos
    
  * Favorites
    
  * Playlists

---

## 🛠️ Tech Stack

* **Flutter** – UI framework
  
* **Dart** – Programming language
  
* **Hive** – Lightweight NoSQL database
  
* **OnAudioQuery** – Fetch audio files
  
* **ListAllVideos** – Fetch video files
  
* **Flick Video Player** – Video playback

---

## 📦 Project Structure

```
lib/

 ├── models/        # Hive models (Song, Video, Playlist)

 ├── controllers/   # Business logic

 ├── views/         # UI screens

 ├── widgets/       # Reusable components

 └── main.dart      # Entry point

```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/AbhinavS8158/bee_player
cd bee_player
```

### 2. Install Dependencies

```
flutter pub get
```

### 3. Run the App

```
flutter run
```

---

## 🔑 Permissions Required

* Storage permission (to access media files)
  
* Manage external storage (for Android 11+)

---

## 📱 Build APK

```
flutter build apk --release
```

---

## 🧠 Key Concepts Used

* State Management (basic setState)
  
* Local Database (Hive)
  
* Media Querying (OnAudioQuery)
  
* MVC-like architecture

---

## 🚧 Challenges Faced

* Video thumbnail generation
  
* Managing large media files efficiently
  
* Handling permissions across Android versions

---


## 👨‍💻 Author

**Abhinav S**

Flutter Developer

---

## 📜 License

This project is for learning purposes and not intended for commercial use.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
