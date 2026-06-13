# IoT Side Projects

A collection of small IoT side projects I built during my undergraduate **AIoT** and **Computer Vision** courses. Each project folder contains its own README with architecture notes, photos, and demo videos with a frame-by-frame walkthrough.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [🌱 Interstellar Oasis — IoT Plant Irrigation & Monitoring](./interstellar-oasis-irrigation) | Plant environment monitoring with sensor-triggered alerts, a LINE Bot interface, and a LiDAR-SLAM robot that autonomously drives to the plant and streams live video | ESP32 · MQTT · Flask + ngrok (LINE Bot) · JetBot (Jetson Nano, ROS, LiDAR, SLAM) |
| [🏠 Smart Home Control — Face-Recognition Door Access](./smart-home-face-access) | Face-recognition door access on a physical smart-home mockup: self-collected dataset, self-trained model, desktop GUI for user management, and automated door + appliance control | Python · OpenCV · self-trained recognizer · Arduino-driven door servo & appliances |

## Highlights

<p>
  <img src="./interstellar-oasis-irrigation/docs/images/jetbot-lidar.jpg" height="220" alt="JetBot with LiDAR">
  <img src="./smart-home-face-access/docs/images/demo-04-live-recognition.jpg" height="220" alt="Live face recognition">
</p>

> Both projects were team course projects. Media here is extracted from my project portfolio; demo videos live inside each project folder.
