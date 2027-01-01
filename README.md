#  FloraSync

### Bringing Technology Closer to Agriculture.

FloraSync is a smart agriculture project built with one simple idea: **How can we use technology to make farming easier, safer, and more efficient?**

Farmers face many challenges every day, from managing water and identifying plant diseases to protecting their fields from wild animals. We wanted to bring some practical solutions to these problems using technologies like Artificial Intelligence, IoT, and Robotics.

That's how FloraSync started.

Instead of building separate solutions for individual problems, we are working on bringing five different systems together into one smart agriculture ecosystem.

##  What is FloraSync?

FloraSync is an integrated smart farming system with five main components. Each component focuses on a different agricultural challenge, and together they aim to make farm management smarter and more convenient.

### 1.  Smart Irrigation System

Water management is one of the most important parts of farming. Our smart irrigation system uses an ESP32 and soil moisture sensors to monitor the condition of the soil and automatically control water supply when needed.

**What it does:**
- Monitors soil moisture in real time.
- Automatically controls the water pump.
- Monitors temperature and humidity.
- Helps avoid unnecessary watering.
- Displays sensor readings through an LCD.

**Technologies:** ESP32, Soil Moisture Sensor, DHT11, Relay Module, Water Pump, LCD.

![Smart Irrigation](Assets/Images/irrigation.jpg)

### 2.  AI-Based Plant Disease Detection

Plant diseases can affect crop health and agricultural productivity. We are developing a system that uses drone-based images and AI to identify possible plant diseases.

The idea is to make crop monitoring easier, especially when farmers need to cover larger agricultural areas.

**What it does:**
- Captures crop images using a drone.
- Uses AI to analyse plant images.
- Identifies possible plant diseases.
- Supports early identification of crop health problems.

**Technologies:** Python, TensorFlow, YOLO, OpenCV, Computer Vision, Drone Technology.
![Plant Disease Detection](Assets/Images/plant-disease.jpg)

### 3.  Animal Intrusion Alert System

Wild animal intrusion is a serious concern for many farmers. Our animal intrusion alert system is designed to monitor agricultural areas and identify animals that enter them.

Using a camera and an AI-based detection model, the system identifies animals and sends alerts to farmers through a GSM module.

**What it does:**
- Monitors agricultural areas using a camera.
- Detects elephants, tigers, and wild boars.
- Uses AI for animal identification.
- Sends SMS alerts to farmers.
- Uses a Raspberry Pi-based monitoring system.

**Technologies:** Raspberry Pi, Python, YOLOv8, OpenCV, Roboflow, SIM800A GSM Module.

![Animal Intrusion](Assets/Images/animal-intrusion.jpg)
### 4.  AgriBot – Fertilizer Spraying Robot

AgriBot is our attempt to bring robotics into everyday agricultural activities.

It is a remotely controlled robotic system designed to move through agricultural areas and spray fertilizers using an integrated spraying mechanism. Our goal is to reduce repetitive manual work and explore how affordable robotics can support farmers.

**What it does:**
- Moves using a motorized chassis.
- Uses a pump-based spraying mechanism.
- Has a servo-controlled spraying setup.
- Supports wireless control.
- Includes camera-based monitoring.

**Technologies:** ESP32, DC Motors, Motor Driver, Servo Motors, NRF24L01, Water Pump, Camera Module.
![AgriBot](Assets/Images/agribot.jpg)
![AgriBot](Assets/Images/1agribot.jpg)

### 5.  AquaSync – Smart Pond Safety System

Water quality plays an important role in maintaining a healthy environment for fish. AquaSync is designed to help farmers monitor pond conditions and identify changes that may affect aquatic life.

It uses multiple sensors to collect water-quality information and provides real-time monitoring and alerts.

**What it does:**
- Monitors pH levels.
- Measures water turbidity.
- Tracks water temperature.
- Supports ammonia-level analysis.
- Provides alerts when monitored conditions require attention.
- Sends sensor data to an IoT dashboard.

**Technologies:** ESP32, pH Sensor, Turbidity Sensor, DS18B20, Ammonia Sensor, MQTT.
![AquaSync](Assets/Images/aquasync.jpg)
---

##  How FloraSync Works

Each system has its own purpose, but they all contribute to the same goal: making agricultural activities smarter through technology.

```text
                  FLORASYNC
                      |
       +--------------+--------------+
       |              |              |
   SMART FARM      AI & ROBOTICS   POND SAFETY
       |              |              |
       |              |              |
  Irrigation      Plant Disease     AquaSync
       |          Detection
       |
  Animal Intrusion
       |
  Alert System

                  AgriBot
                     |
             Fertilizer Spraying
```

*An overview of the different components of FloraSync.*

##  Technologies We Use

We use a combination of hardware and software technologies to develop and connect the different systems.

| Area | Technologies |
|---|---|
| Microcontrollers | ESP32, ESP8266, Arduino |
| Computing | Raspberry Pi |
| Programming | Python, C++, JavaScript |
| AI & Machine Learning | YOLOv8, TensorFlow |
| Computer Vision | OpenCV |
| AI Dataset Development | Roboflow |
| Frontend | React, Vite |
| Backend | Python, Django |
| Communication | MQTT, GSM, NRF24L01 |
| Robotics | Motors, Servos, Pumps |

##  Why We Started FloraSync

We believe technology should solve real problems, not just look impressive.

With FloraSync, we want to explore how affordable electronic components, AI models, sensors, and robotics can be used to address some of the everyday difficulties faced by farmers.

Our main objectives are:

- Make irrigation more efficient.
- Help identify plant diseases.
- Improve awareness of wildlife intrusion.
- Reduce repetitive manual agricultural activities.
- Monitor pond water quality.
- Explore affordable and practical smart farming solutions.

##  Current Development

FloraSync is currently under development. We are building and testing each component individually before moving towards better integration.

Our work involves designing circuits, assembling hardware, developing software, training AI models, and testing the systems in practical conditions.

Some features are already being prototyped, while others are still being improved.

##  What's Next?

We have many ideas for improving FloraSync in the future.

Some of our planned developments include:

- Bringing all five systems into one monitoring dashboard.
- Improving AI detection accuracy.
- Making the hardware more reliable.
- Adding better agricultural data analysis.
- Exploring solar-powered operation.
- Improving wireless communication between systems.
- Testing the ecosystem in real agricultural environments.

## Our Approach

FloraSync is an ongoing learning and development journey. We are constantly experimenting, learning from mistakes, improving our designs, and finding better ways to make each system work.

We believe that even small technological improvements can make a meaningful difference when applied to real agricultural problems.

##  Our Vision

We don't see FloraSync as just a collection of electronic projects.

We see it as a step towards an agricultural ecosystem where farmers can use technology to make better decisions, save resources, and protect their farms.

**Built with curiosity, developed through experimentation, and inspired by the future of agriculture.**

---

<div align="center">

###  FloraSync

**Smart Agriculture Starts With Smart Ideas.**

*AI • IoT • Robotics • Sustainable Agriculture*

</div>
