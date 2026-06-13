# 🏠 Smart Home Control — Face-Recognition Door Access

**Python × OpenCV × self-trained recognizer × Arduino** · Computer Vision course project

A smart-home access system built end to end: we collected our own multi-person face dataset, trained the recognition model ourselves, wrapped it in a desktop GUI for user management, and wired it to a physical smart-home mockup — recognize the right face and the front door unlocks, then the appliances inside (fan, lights) switch on.

**Pipeline: data collection → training → inference → GUI → physical demo**

## Demo Videos

| Preview | Video | What it shows |
|---|---|---|
| ![Demo highlights](docs/gifs/demo-highlights.gif) | [▶ Full system demo (3:20)](videos/full-system-demo.mp4) | GUI walkthrough, live recognition, door unlock + appliance control |
| ![Multi-face](docs/gifs/multi-face-recognition.gif) | [▶ Multi-face recognition (0:16)](videos/multi-face-recognition.mp4) | Four people recognized simultaneously with identity labels |
| ![Dataset](docs/gifs/dataset-collection.gif) | [▶ Dataset collection (0:12)](videos/dataset-collection.mp4) | How we captured our own training dataset |

> GIFs are compressed previews — click the links for full-quality videos.

## Full Demo — Frame-by-Frame Walkthrough

### 0:05 — Control panel

![Main menu](docs/images/demo-01-main-menu.jpg)

The management GUI offers three actions: **Add Face** (新增人臉), **Delete Face** (刪除人臉), and **Start** (開始使用). In the background, the console streams real-time detector logs (processing 640×480 frames).

### 0:18 — Adding a new user

![Add face](docs/images/demo-02-add-face.jpg)

**Add Face** prompts for the new user's name before the camera captures their face samples. Duplicate names are caught and rejected — the error-handling path (`name already exists in the database`) is visible in the code behind the dialog.

### 0:40 — Removing a user

![Delete face](docs/images/demo-03-delete-face.jpg)

**Delete Face** lists all registered users in a dropdown (here: `wayne`). Confirming removes the identity and its samples from the database — the ID-to-name mapping is kept in a `ID_name.csv` file.

### 0:56 — Live recognition with a stability counter

![Live recognition](docs/images/demo-04-live-recognition.jpg)

**Start** opens the live camera view. The detected face is boxed in green and labeled `wayne count:91` — the counter accumulates consecutive successful matches, so a single lucky frame can't unlock anything. Once the identity is stable, the overlay prompts: *"Detected! Press 'Y' to start control or 'N' to re-detect."*

### 2:10 — Door unlocks on the physical mockup

![Door unlocked](docs/images/demo-05-door-unlocked.jpg)

After confirmation, the recognition result drives the hardware: a servo on the cardboard smart-home mockup swings the front door open. The USB webcam on the left acts as the door camera.

### 2:48 — Appliances switch on

![Appliances](docs/images/demo-06-appliances.jpg)

Inside the house, the upper floor hosts the "appliances" — a blower fan and lights wired to the microcontroller — which turn on once access is granted, completing the home-automation scenario.

### 3:05 — Cycle complete

![Door closed](docs/images/demo-07-door-closed.jpg)

The door closes again, ready for the next visitor.

## Multi-Face Recognition

![Multi-face labels](docs/images/multiface-labels.jpg)

The model recognizes several people in the same frame, each with an identity label and confidence score. The console behind shows the training workflow of our two main scripts — `main_face.py` (capture + training: *"enter 1 for new user, 2 to train"*, *"[INFO] Training faces… 3 faces trained"*) and `usr_detect.py` (live recognition).

## Dataset Collection

| | |
|---|---|
| ![Capture 1](docs/images/dataset-capture-1.jpg) | Each team member sat in front of the webcam while the capture script grabbed face samples, building a multi-person dataset from scratch. |
| ![Capture 2](docs/images/dataset-capture-2.jpg) | Production secret: a cardboard sheet doubles as a plain backdrop, keeping face crops clean and consistent across samples. |
