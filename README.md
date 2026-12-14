# IoT-Based Underground Cable Fault Detection System

## 1. Project Overview

The IoT-Based Underground Cable Fault Detection System is designed to identify electrical faults in underground cables using Internet of Things (IoT) technology.

The system uses a NodeMCU ESP8266 microcontroller along with current and voltage sensors to monitor electrical conditions and identify different types of cable faults.

The main objective is to make underground cable fault monitoring easier and more efficient through IoT-based technology.

## 2. Problem Statement

Underground electrical cables are difficult to inspect because they are installed below the ground. Identifying faults manually can be time-consuming and challenging.

This project aims to provide an IoT-based approach to monitor cable conditions and detect different types of electrical faults.

## 3. Objectives

- To develop an IoT-based underground cable fault detection system.
- To monitor electrical parameters using current and voltage sensors.
- To detect open-circuit faults.
- To detect short-circuit faults.
- To detect earth faults.
- To enable remote monitoring using IoT technology.

## 4. Hardware Components

| Component | Purpose |
|---|---|
| NodeMCU ESP8266 | Main microcontroller with Wi-Fi connectivity |
| Current Sensor | Measures electrical current |
| Voltage Sensor | Measures electrical voltage |

## 5. Technologies Used

- Internet of Things (IoT)
- NodeMCU ESP8266
- C/C++ (embedded programming)
- Wi-Fi communication
- ThingSpeak (IoT monitoring platform)

## 6. Types of Faults Detected

### Open-Circuit Fault
Occurs when the electrical path is interrupted, preventing normal current flow.

### Short-Circuit Fault
Occurs when an unintended low-resistance connection creates an abnormal current path.

### Earth Fault
Occurs when an electrical conductor makes an unintended connection with earth or ground.

## 7. Working Principle

1. Current and voltage sensors monitor the electrical conditions of the cable system.
2. The sensor readings are provided to the NodeMCU ESP8266.
3. The microcontroller processes the received readings.
4. The system identifies abnormal conditions associated with cable faults.
5. IoT connectivity can be used to send monitoring information to the ThingSpeak platform.
6. The monitored information can be viewed remotely.

## 8. System Architecture

**Cable System → Current and Voltage Sensors → NodeMCU ESP8266 → Wi-Fi → ThingSpeak Monitoring**

## 9. Applications

- Underground electrical cable monitoring.
- Electrical distribution systems.
- Power system maintenance.
- Electrical fault monitoring.
- Smart infrastructure applications.

## 10. Future Enhancements

- Improved fault-location identification.
- Mobile application integration.
- Real-time notifications.
- Improved monitoring and analysis.
- Integration with advanced fault prediction techniques.

## 11. Project Domain

Internet of Things (IoT) / Embedded Systems

## 12. Conclusion

The IoT-Based Underground Cable Fault Detection System demonstrates how IoT technology can be applied to underground electrical cable monitoring. By using NodeMCU ESP8266 and current and voltage sensors, the project aims to identify open-circuit, short-circuit, and earth faults and improve the monitoring process.
