##  Bill of Materials (BOM)

This section contains the hardware components used and planned for the development of FloraSync. The components are divided according to their respective modules to make the system easier to understand and maintain.

### 1.  Smart Irrigation System

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | ESP32 Development Board | Wi-Fi and Bluetooth enabled | 1 |
| 2 | Soil Moisture Sensor | Analog output | 1 |
| 3 | DHT11 Sensor | Temperature and humidity | 1 |
| 4 | Relay Module | Pump control | 1 |
| 5 | Water Pump | DC pump | 1 |
| 6 | LCD Display | 16×2 character display | 1 |
| 7 | I2C Adapter | LCD communication | 1 |
| 8 | Jumper Wires | Male-to-male / male-to-female | As required |
| 9 | Power Supply | Suitable DC supply | 1 |

### 2.  AI-Based Plant Disease Detection

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | Agricultural Drone | Aerial image acquisition | TBD |
| 2 | Camera Module | Crop image capturing | 1 |
| 3 | Computing Device | AI model processing | TBD |
| 4 | Battery | Drone power supply | TBD |
| 5 | Storage | Dataset and image storage | TBD |

**Software and AI Resources:**
- Python
- TensorFlow
- YOLO
- OpenCV
- Roboflow

### 3.  Animal Intrusion Alert System

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | Raspberry Pi | Raspberry Pi 3 Model B | 1 |
| 2 | Camera | Image and video monitoring | 1 |
| 3 | GSM Module | SIM800A | 1 |
| 4 | Arduino Board | Arduino UNO for GSM integration | 1 |
| 5 | Power Supply | Compatible regulated supply | As required |
| 6 | Jumper Wires | Connecting components | As required |
| 7 | SIM Card | SMS communication | 1 |

**AI and Software Resources:**
- Python
- YOLOv8
- OpenCV
- Roboflow
- Custom-trained animal detection model

### 4.  AgriBot – Fertilizer Spraying Robot

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | Microcontroller | ESP32 DevKit | 1 |
| 2 | Motor Driver | L298N | 1 |
| 3 | DC Motors | 100 RPM | 2 |
| 4 | Water Pumps | R385 DC 6–12V diaphragm pump | 2 |
| 5 | Relay Module | 4-channel | 1 |
| 6 | Servo Motors | MG90S / compatible servo | 2 |
| 7 | Wireless Modules | NRF24L01+PA+LNA | 2 |
| 8 | Camera Module | ESP32-CAM | 1 |
| 9 | Battery | 18650 Li-ion, 3.7V, 2600mAh | 3 |
| 10 | Battery Holder | 3-cell series holder | 1 |
| 11 | Robot Chassis | Wooden robot base | 1 |
| 12 | Wheels | Compatible robot wheels | 2 |
| 13 | Caster Wheel | Support wheel | 1 |
| 14 | Fertilizer Tank | Liquid storage tank | 1 |
| 15 | Spray Pipes and Nozzles | Fertilizer distribution | As required |
| 16 | Buck Converter | LM2596 | As required |
| 17 | Jumper Wires | Electrical connections | As required |

### 5.  AquaSync – Smart Pond Safety System

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | Microcontroller | ESP32 | 1 |
| 2 | pH Sensor | Water pH monitoring | 1 |
| 3 | Turbidity Sensor | Water clarity monitoring | 1 |
| 4 | Temperature Sensor | DS18B20 waterproof | 1 |
| 5 | Ammonia Sensor | Ammonia monitoring | TBD |
| 6 | Resistors | 10kΩ | 2 |
| 7 | Dotted PCB | Circuit assembly | 1 |
| 8 | Buzzer | Alert indication | TBD |
| 9 | Jumper Wires | Sensor connections | As required |
| 10 | Power Supply | ESP32-compatible supply | 1 |

**Software and Communication:**
- ESP32 Firmware
- MQTT Communication
- React Dashboard
- Real-time sensor monitoring

---

### 6.  Common Power and Assembly Components

These components support the assembly, wiring, and power requirements of the different FloraSync modules.

| Sl. No. | Component | Specification | Quantity |
|---|---|---|---|
| 1 | Li-ion Batteries | DMEGC 18650, 3.7V, 2600mAh | 3 |
| 2 | Battery Holder | 3-cell 18650 series holder | 1 |
| 3 | Buck Converter | LM2596 | As required |
| 4 | Jumper Wires | Different configurations | As required |
| 5 | Cable Ties | 100mm white cable ties | 100 |
| 6 | Soldering Wires | Electrical connections | As required |
| 7 | Dotted PCB | Circuit prototyping | As required |
| 8 | Insulation Materials | Electrical protection | As required |
| 9 | Screws and Fasteners | Mechanical assembly | As required |

---

##  Recorded Component Purchase Costs

The following are previously recorded purchase amounts. They are not the complete development cost of FloraSync.

| Component | Quantity | Recorded Cost (₹) |
|---|---:|---:|
| R385 Diaphragm Water Pumps | 2 | 391.56 |
| Cable Ties (100 pieces) | 1 pack | 32.40 |
| 16×2 LCD Display | 1 | 175.00 |
| LCD I2C Adapter | 1 | 49.06 |
| 18650 Li-ion Batteries | 3 | 480.00 |
| 3-Cell Battery Holder | 1 | 35.21 |
| **Recorded Subtotal** | | **1,163.23** |

*Note: This subtotal only covers the six recorded purchase entries above. Other component costs, shipping, tools, and development expenses are not included.*

---

##  BOM Notes

- Quantities marked as TBD need to be finalized.
- Some components are shared between different modules.
- The BOM includes both prototype components and components planned for further development.
- Component specifications may change during testing and improvement.
- Final quantities and costs will be updated as development progresses.

