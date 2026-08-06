# Stepper Motor Speed and Direction Control System Using 8086 Microprocessor

## Overview

This project presents the design and implementation of a **stepper motor control system** using the **8086 microprocessor**. The system allows users to control both the **speed** and **direction** (clockwise and anticlockwise) of the motor through an interface circuit.

The project demonstrates the application of microprocessor-based motor control systems commonly used in industrial automation and embedded systems.

---

## Features

* Clockwise and anticlockwise rotation
* Variable-speed motor control
* Accurate step control
* Real-time operation
* Reliable and efficient performance
* User-controlled input mechanism
* Easy integration with industrial applications

---

## Objectives

* To understand the working principles of an 8086 microprocessor.
* To interface a stepper motor with an external driver circuit.
* To implement speed control using software delay techniques.
* To control motor rotation in both directions.
* To analyze the performance of the motor control system.

---

## Hardware Requirements

| Component                                    | Quantity |
| -------------------------------------------- | -------- |
| 8086 Microprocessor Kit                      | 1        |
| 8255 Programmable Peripheral Interface (PPI) | 1        |
| Stepper Motor                                | 1        |
| ULN2003 Driver Circuit                       | 1        |
| Power Supply                                 | 1        |
| Connecting Wires                             | Multiple |

---

## Software Requirements

* Proteus Design Suite
* Assembly Language
* 8086 Assembler
* Microprocessor Emulator

---

## Working Principle

1. The 8086 microprocessor generates control signals.
2. The 8255 PPI transfers signals to the motor driver circuit.
3. The ULN2003 driver amplifies the signals.
4. The stepper motor receives pulse sequences.
5. The motor rotates according to the programmed sequence.
6. Delay functions are used to control the rotational speed.

---

## Step Sequence

```text
Step 1 → 1000
Step 2 → 0100
Step 3 → 0010
Step 4 → 0001
```

### Clockwise Rotation

```text
1000 → 0100 → 0010 → 0001
```

### Anticlockwise Rotation

```text
0001 → 0010 → 0100 → 1000
```

---

## Project Structure

```text
Stepper-Motor-Speed-and-Direction-Control-System-Using-8086-Microprocessor/
│
├── Source_Code/
├── Circuit_Diagram/
├── Proteus_Simulation/
├── Images/
└── README.md
```

---

## Applications

* Robotics
* Conveyor belt systems
* Industrial automation
* CNC machines
* Position control systems
* Medical equipment

---

## Advantages

* Precise position control
* High reliability
* Simple control mechanism
* Low maintenance requirements
* Easy implementation

---

## Future Improvements

* Wireless control system
* LCD-based status display
* IoT integration
* Closed-loop feedback control
* Mobile application support

---

## Results

The project successfully demonstrates speed and direction control of a stepper motor using an 8086 microprocessor and an interface circuit.

---

## Author

**Devam Gajera**

B.Tech in Electronics and Communication Engineering (ECE)

Pandit Deendayal Energy University (PDEU)

---

## License

This project is intended solely for educational and research purposes.
