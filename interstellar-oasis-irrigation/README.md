# 🌱 Interstellar Oasis — IoT Plant Irrigation & Monitoring System

**ESP32 × MQTT × LINE Bot × JetBot (ROS + LiDAR + SLAM)** · AIoT course project · 2023

An end-to-end IoT system that watches over potted plants: an ESP32 collects environmental data and publishes it over MQTT, a LINE Bot lets you query conditions and pushes warnings to your phone, and when readings go abnormal a JetBot autonomously navigates to the plant and streams live video back — so you can see what's wrong without leaving your chair.

## System Architecture

```mermaid
flowchart LR
    subgraph Sensing
        S1[DHT-11<br>temp / humidity] --> E[ESP32]
        S2[Soil moisture sensor] --> E
        CAM[ESP32-CAM] --> E
    end
    E -- publish --> B((MQTT Broker))
    B -- subscribe --> GUI[Desktop GUI]
    B -- subscribe --> L[LINE Bot<br>Flask + ngrok webhook]
    B -- subscribe / commands --> J[JetBot<br>Jetson Nano + ROS]
    APP[Mobile App] -- movement commands --> B
    J -- live webcam stream --> APP
    J -- live webcam stream --> L
```

## Features

- **Environment sensing** — DHT-11 (temperature / humidity) and a soil-moisture probe wired to an ESP32; an ESP32-CAM captures the scene.
- **MQTT multi-client pub/sub** — one broker, multiple subscribers (desktop GUI, LINE Bot, JetBot) consuming the same sensor topics.
- **LINE Bot interface** — built with a Flask webhook tunneled through ngrok. Quick-reply buttons query current temperature, humidity, and soil status; threshold violations (e.g. temperature too high) are pushed as warnings automatically.
- **App-controlled robot** — movement commands are relayed to the JetBot over MQTT.
- **Autonomous navigation** — abnormal plant data triggers the JetBot to depart on its own: ROS + LiDAR perform SLAM mapping and localization against a pre-built room map, navigate to the registered plant location, and stream the onboard webcam back to the app / LINE Bot.

## Gallery

| | |
|---|---|
| ![LINE Bot](docs/images/linebot-implementation.jpg) | **LINE Bot in action** — the "Interstellar Oasis Control Center" official account. Quick-reply buttons fetch live temperature (28.5 °C), humidity (73 %), and soil status (moist); the bot pushes `Warning: temperature too high` alerts on its own. Right: the Flask webhook code and ngrok tunnel serving it. |
| ![ESP32 hardware](docs/images/esp32-hardware.jpg) | **ESP32 sensing node** — the dev board and power module on a breadboard during bring-up (left), then deployed with the soil-moisture probe planted in the pot (right). |
| ![JetBot](docs/images/jetbot-lidar.jpg) | **JetBot navigation testing** — Jetson Nano robot with a 360° LiDAR on top, running SLAM on the floor map used for navigation trials. |
| ![Integration](docs/images/team-integration.jpg) | **End-to-end integration session** — wiring sensors, broker, bot, and robot together. |
