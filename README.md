# 🎬 Custom Video Player (JavaScript Project)

A custom video player built using **HTML, CSS, and mostly JavaScript** that allows users to play **local video files** or stream videos via **YouTube URL** with custom controls.

---

## 🚀 Features

* 📂 Upload & play local video files
* 🔗 Play videos using YouTube URL
* ⏯️ Custom Play / Pause button
* 📊 Dynamic Progress Bar
* 🔊 Volume control
* ⛶ Fullscreen mode
* 🕒 Time display (current / total)
* 🎛️ Custom control bar (instead of default browser controls)

---

## 📁 Project Structure

```
js project improvement/
│
├── video-player.html   → Main UI structure
├── style.css           → Styling & layout
└── script.js           → Core JavaScript logic
```

---

## ⚙️ How It Works (JS Flow)

1. User uploads file or pastes YouTube URL
2. JS hides upload screen
3. Video element is created dynamically
4. Video is inserted into player container
5. Custom controls are enabled
6. Progress updates while video plays

---

## 🧩 Key Functions

* `loadFile(event)` → Loads local video
* `loadURL()` → Loads YouTube video
* `togglePlay()` → Play / Pause toggle
* `updateProgress()` → Updates progress bar
* Volume & fullscreen handlers

---

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (DOM + Media API)

---

## 📌 Use Case

Great for learning:

* DOM Manipulation
* Media Element API
* Event Handling
* Custom UI Controls

---

## ▶️ How to Run

1. Download / Clone repo
2. Open `video-player.html` in browser
3. Upload video or paste YouTube link

---

## 📜 License

Free to use for learning & academic projects.


