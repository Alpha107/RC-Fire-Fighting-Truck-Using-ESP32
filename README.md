# RC Fire Fighting Truck Using ESP32

An autonomous and remote-controlled robot designed to detect fires and extinguish them using sensors and a water pump. This project demonstrates robotics, sensor integration, and actuator control.

---

## Introduction
The RC Fire Fighting Truck is a robotic vehicle that navigates its environment, detects fires using flame sensors, and extinguishes them with a water pump. Ultrasonic and IR sensors help the robot avoid obstacles while moving. The ESP32 microcontroller processes all sensor inputs and controls motors, servo mechanisms, LEDs, and the water pump.

This project combines autonomous navigation, sensor-based decision making, and actuator control. Firefighting robots are practical in hazardous scenarios where human intervention is risky, such as industrial fires or disaster zones.

---

## Components Used

| Component | Description | Purpose |
|-----------|------------|--------|
| ESP32 | Microcontroller with Wi-Fi & Bluetooth | Central controller |
| Ultrasonic Sensors | Distance measurement sensors | Obstacle detection |
| Flame Sensors | Infrared sensors | Detect fire presence |
| IR Sensors | Detect obstacles or aid navigation | Assist navigation |
| Jumper Wires | Electrical connections | Circuit wiring |
| LEDs | Indicator lights | Status indication |
| Resistors | Current limiting | Protect LEDs and circuits |
| Servo Motors | Micro servo motors | Control water pump direction |
| Water Pump | DC submersible pump | Extinguish fire |
| 4-Wheel Chassis | Robot frame | Base structure |
| BO Motors (4) | DC geared motors | Drive the vehicle |
| Motor Driver | L298N Dual H-Bridge | Motor control |

---

## System Diagrams

### Block Diagram
![Block Diagram](images/block_diagram.png)  
*Flame and ultrasonic sensors detect fire and obstacles. ESP32 processes data and controls motors, servo, water pump, and LEDs.*

### Circuit Diagram
![Circuit Diagram](images/circuit_diagram.png)  
*Sensors are connected to ESP32 digital pins. Motors are controlled via L298N driver. Servo motors and water pump operate through PWM and relay circuits. LEDs indicate status.*

---

## Problems Faced
- Flame sensors triggered false positives from ambient light  
- Water pump required stable voltage and overheated on long runs  
- Coordinating navigation while aiming the pump  
- Managing power for multiple motors and sensors  
- Servo motor jitter affecting pump aiming  

---

## Future Improvements
- Implement PID-based navigation for smoother movement  
- Add camera module for visual fire detection  
- Integrate Wi-Fi mobile app control for remote firefighting  
- Upgrade water pump for higher efficiency  
- Autonomous route planning  
- Battery monitoring and fail-safe mechanisms  

---

## Conclusion
The RC Fire Fighting Truck using ESP32 successfully demonstrates autonomous navigation, fire detection, and firefighting capability. The project strengthened skills in sensor integration, actuator control, and real-time decision-making. Despite challenges with power management and sensor sensitivity, the robot effectively detected and extinguished fires, providing a foundation for practical firefighting robotics.

---

## Images
*(Replace the placeholders with your actual images)*  
![Fire Truck Front](images/fire_truck_front.png)  
![Fire Truck Top](images/fire_truck_top.png)
