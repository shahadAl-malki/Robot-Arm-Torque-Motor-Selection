# Robot Arm Torque Calculation & Motor Selection

## Overview

This project calculates the required torque for each joint of a robot arm based on the load and selects suitable servo motors accordingly. It also evaluates the feasibility of increasing the payload from 1 kg to 2 kg by using the same motors combined with gearboxes, discusses the drawbacks of this approach, and proposes alternative solutions.

---

## Torque Calculation Method

Torque is calculated using the formula:

$$
\text{Torque (N·m)} = \text{Weight (kg)} \times 9.81 \times \text{Distance (m)}
$$

Where:

* Weight is the load carried by the joint,
* Distance is the length from the joint to the load.

### Calculated Torques for 1 kg Payload:

* Joint 3 (Gripper): \~0.4 N·m
* Joint 2 (Mid Arm): \~1.4 N·m
* Joint 1 (Base): \~8.5 N·m

---

## Selected Motors

* Joint 3:

  * Model: GoolRC 80 kg High Torque Digital Servo
  * Stall Torque: \~105 kg-cm (≈10.5 N·m)
  * Purchase Link: [Amazon](https://amzn.eu/d/jlFenfY)

* Joint 2:

  * Model: DS3235 35 kg High Torque Servo
  * Stall Torque: \~35 kg-cm (≈3.5 N·m)
  * Purchase Link: [Amazon](https://amzn.eu/d/fiXFH5Q)

* Joint 1:

  * Model: High Torque Servo Motor 10 N·m (Continuous Torque)
  * Stall Torque: 10 N·m
  * Purchase Link: [Amazon](https://amzn.eu/d/0jYi9Sq)

---

## Payload Increase to 2 kg

When increasing the payload to 2 kg, the required torques double approximately:

* Joint 3: \~0.8 N·m
* Joint 2: \~2.8 N·m
* Joint 1: \~11.4 N·m

### Feasibility with Existing Motors and Gearboxes

* The current motors can handle the increased load if combined with planetary gearboxes to increase torque.
* Gearboxes allow increasing torque output while sacrificing speed.

---

## Drawbacks of Increased Load Using Same Motors

* Reduced movement speed
* Higher power consumption
* Risk of motor overheating
* Increased mechanical stress on arm structure

---

## Alternative Solutions

* Use lighter materials for arm construction
* Reduce arm length to decrease torque demand
* Upgrade to industrial-grade motors with higher torque ratings
* Incorporate planetary gearboxes designed for higher torque

---

## Notes

* All calculations are based on standard gravity (9.81 m/s²).
* Motor selections include a safety margin over calculated torque requirements.
* Purchase links are provided for each motor for reference and procurement.
