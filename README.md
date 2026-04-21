# Smart Public Toilet Monitoring System

## Aim
The aim of this project is to design and implement a Smart Public Toilet Monitoring System using IoT technology to monitor occupancy and air quality in real time.



## Overview
This project uses IoT sensors to monitor the usage and cleanliness of public toilets. It helps authorities maintain hygiene by providing real-time data and alerts for cleaning and maintenance.



## Components Used
- ESP32 Microcontroller  
- PIR Sensor (Motion Detection)  
- MQ-135 Gas Sensor (Air Quality Monitoring)  
- LED Indicators (Red & Green)  
- Jumper Wires & Breadboard  
- Blynk App  



## Software Used
- Arduino IDE  
- Blynk Application  



## Working Principle
- The **PIR Sensor** detects human presence and determines whether the toilet is occupied or vacant.  
- The **MQ-135 Gas Sensor** measures air quality and detects harmful gases or bad odor.  
- The **ESP32** processes sensor data and sends updates to the Blynk app.  
- LED indicators show status:
  -  Green LED → Vacant  
  -  Red LED → Occupied  
- If air quality crosses a threshold, the system sends alerts for cleaning.



##  Circuit Connections

###  ESP32 Connections
- **VIN** → Power Supply (+5V)  
- **GND** → Ground  
- **D34** → PIR Sensor OUT pin  
- **D27** → MQ-135 Gas Sensor (Analog Output)  
- **D25** → Green LED (Vacant Indicator)  
- **D32** → Red LED (Occupied Indicator)  


###  PIR Sensor Connections
- **VCC** → ESP32 5V  
- **GND** → ESP32 GND  
- **OUT** → ESP32 D34  


###  MQ-135 Gas Sensor Connections
- **VCC** → ESP32 5V  
- **GND** → ESP32 GND  
- **A0** → ESP32 D27 (Analog Pin)  


###  LED Connections
- **Green LED (Vacant)**  
  - Positive → ESP32 D25  
  - Negative → GND  

- **Red LED (Occupied)**  
  - Positive → ESP32 D32  
  - Negative → GND  


##  Features
- Real-time occupancy monitoring  
- Air quality detection  
- Automatic alerts for maintenance  
- Visual indication using LEDs  
- Remote monitoring via Blynk App  


##  Output
- Displays occupancy status (Vacant/Occupied)  
- Shows air quality levels  
- Alerts when cleaning is required  


##  Project Images

### Hardware Setup

<img width="1249" height="575" alt="image" src="https://github.com/user-attachments/assets/eb5669be-cadf-47c9-8751-99ab6d1188dd" />


### Working Model - 1

<img width="166" height="221" alt="image" src="https://github.com/user-attachments/assets/499e997d-12fe-4f17-879b-90b28c640809" />

### Working Model - 2

<img width="226" height="152" alt="image" src="https://github.com/user-attachments/assets/329fb55a-a06c-4698-b5ff-eeb2d7cf365e" />


##  Conclusion
The Smart Public Toilet Monitoring System effectively uses IoT technology to improve hygiene and maintenance of public restrooms. It provides real-time monitoring, reduces manual effort, and ensures a cleaner and healthier environment.
