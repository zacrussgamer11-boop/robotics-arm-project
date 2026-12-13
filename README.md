# Robotics Arm Project

Built by **zacrussgamer11**

An Arduino-based robotics learning project focused on building and controlling a single robotic joint using infrared remote input.

This project was created as a hands-on introduction to embedded programming, electronics, circuit design, CAD, 3D printing, servo control, and version control.

The project is now considered **complete at Version 1 (V1)**.

---

## Project Overview

The goal of this project was to design and build a functional robotic joint that could be controlled wirelessly using a standard infrared remote.

The final V1 system uses an **Arduino UNO R4 WiFi**, an **IR receiver**, and a **servo motor**.

When a button is pressed on the remote, the IR receiver detects the signal and sends the command to the Arduino. The Arduino interprets the command, updates the stored servo angle, and moves the servo accordingly.

The final prototype allows the servo to move backwards and forwards using the remote's directional controls.

---

## Final Functionality

The completed V1 prototype can:

- Receive infrared commands from a television remote
- Identify individual remote button commands
- Move a servo motor forwards and backwards
- Store the servo's current commanded position
- Adjust the servo position in fixed increments
- Limit servo movement to a safe operating range
- Wirelessly control a physical robotic joint
- Operate as a complete standalone prototype

The remote commands used in the final version are:

- **UP:** Command `96`
- **DOWN:** Command `97`

Each button press changes the servo position by approximately 10 degrees.

---

## Hardware Used

- Arduino UNO R4 WiFi
- Breadboard
- 9g servo motor
- IR receiver
- Infrared television remote
- Jumper wires
- USB power connection
- 3D-printed mounting components

---

## Software and Tools Used

- Arduino IDE
- C++
- Arduino Servo library
- Arduino-IRremote library
- Tinkercad
- Git
- GitHub
- Bambu Labs P2S & Software

---

## How It Works

The system follows this basic control process:

```text
TV Remote
    |
    v
IR Receiver
    |
    v
Arduino UNO R4 WiFi
    |
    v
Command Detection
    |
    v
Servo Angle Updated
    |
    v
Servo Motor Moves
```

The Arduino continuously waits for a signal from the IR receiver.

When a valid command is detected:

1. The Arduino reads the IR command.
2. The command is compared against known remote button values.
3. Pressing UP decreases the stored servo angle.
4. Pressing DOWN increases the stored servo angle.
5. The angle is constrained to prevent excessive servo movement.
6. The new angle is sent to the servo motor.
7. The IR receiver resumes listening for another command.

---

## Final Code

The final program uses the Arduino Servo and IRremote libraries.

```cpp
#include <Servo.h>
#include <IRremote.hpp>

Servo myServo;

int angle = 90;

void setup() {
  Serial.begin(9600);

  myServo.attach(9);
  IrReceiver.begin(8);
}

void loop() {

  if (IrReceiver.decode()) {
    Serial.println(IrReceiver.decodedIRData.command);

    if (IrReceiver.decodedIRData.command == 96) {
      angle = angle - 10;
    }

    if (IrReceiver.decodedIRData.command == 97) {
      angle = angle + 10;
    }

    angle = constrain(angle, 20, 160);
    myServo.write(angle);

    IrReceiver.resume();
  }
}
```

---

## Pin Configuration

### IR Receiver

The physical IR receiver used in this project is labeled:

- **G** = Ground
- **R** = 5V power
- **Y** = Signal

Connections:

```text
IR Receiver G  -> Arduino GND
IR Receiver R  -> Arduino 5V
IR Receiver Y  -> Arduino Digital Pin 8
```

### Servo Motor

Connections:

```text
Servo Signal -> Arduino Digital Pin 9
Servo Power  -> Arduino 5V
Servo Ground -> Arduino GND
```

The exact wire colours and pin layouts may differ between components.

Always verify the pinout of your own hardware before connecting power.

---

## Mechanical Design

The mechanical components for the project were designed and iterated using CAD software.

Multiple versions of the base and joint were created before reaching the final prototype.

The design process included:

- Creating an Arduino mounting area
- Creating a breadboard mounting area
- Designing a servo mounting location
- Adjusting clearances
- Improving screw hole dimensions
- Correcting print and fit problems
- Designing a robotic joint connected to the servo horn
- Reprinting and revising components as problems were discovered

Rather than treating unsuccessful designs as failures, each version was used to identify problems and improve the next revision.

The repository contains the STL files for these revisions.

---

## Project Development

This project began with basic hardware experiments before progressing into the completed robotic joint.

Development included learning how to:

- Power and use an Arduino
- Use a breadboard
- Control LEDs
- Read pushbutton input
- Read potentiometer input
- Control a servo motor
- Use variables to store servo position
- Use conditional statements
- Work with Arduino libraries
- Read IR signals
- Identify individual remote commands
- Control hardware based on wireless input
- Design mechanical parts in CAD
- 3D print and revise mechanical components
- Organize a hardware/software project using Git and GitHub

An earlier proof-of-concept used a potentiometer to control a servo and an LED to indicate movement.

That version was used for hardware validation before development moved toward the final IR-controlled V1 system.

---

## Repository Structure

The repository contains separate sections for hardware, software, notes, photographs, and design files.

Example structure:

```text
Robotics-Arm-Project/
│
├── README.md
├── LICENSE
│
├── project_info/
│   │
│   ├── Notes/
│   │   ├── BuildNotes.md
│   │   ├── CircuitNotes.md
│   │   └── CodeNotes.md
│   │
│   └── V1 Complete/
│       │
│       ├── HARDWARE/
│       │   ├── Circuit Schematics/
│       │   └── Mechanical/
│       │
│       ├── PHOTOS/
│       │
│       └── SOFTWARE/
│           └── servo_controller/
│               └── servo_controller.ino
```

The exact structure may change as the repository is cleaned up or reorganized.

---

## Design Philosophy

This project was primarily created for learning.

The goal was not to create a production-ready robotic arm, but to understand the relationship between:

- Software
- Electronics
- Sensors
- Actuators
- Mechanical design

The project was deliberately developed in small stages so that each part of the system could be understood individually before being combined into the final prototype.

---

## Generative AI Usage

Generative AI was used throughout the project as a **debugging tool, tutor, and technical reference** while also assisting in the formatting of this readme file.

It was used to help:

- Explain programming concepts
- Explain Arduino and electronics concepts
- Debug code
- Understand libraries and syntax
- Troubleshoot hardware problems
- Discuss design considerations

All physical construction, CAD design, circuit schematics, hardware assembly, testing, and final implementation were completed by me.

The code was developed while learning C++ and Arduino programming, with AI being used as an interactive educational resource rather than as a replacement for understanding the system.

---

## Limitations

This is an educational prototype and should not be treated as production hardware.

Known limitations include:

- Only one servo-controlled joint
- Servo powered directly from the Arduino for this small prototype
- No dedicated external servo power system
- No feedback sensor for determining the true physical joint position
- No emergency stop system
- No load-bearing mechanical design
- No advanced autonomous control
- Remote command values may differ when using another IR remote

This system should only be used for lightweight experimentation.

---

## Future Possibilities

Although V1 is considered complete, the project could theoretically be expanded in the future.

Possible improvements could include:

- Additional robotic joints
- Multiple servo motors
- External regulated servo power
- PCA9685 servo controller
- Multiple robotic arms
- Stronger actuators
- Bearings and stronger mechanical joints
- Position feedback
- Bluetooth or wireless control
- Computer control
- Sensor-based movement
- Autonomous or AI-assisted control
- Wearable robotic systems

These are possible future directions only.

**V1 itself is complete and is not dependent on future development.**

---

## Project Status

### V1 — Complete

The project's intended V1 goals have been achieved:

- Functional robotic joint
- Wireless IR control
- Servo movement in both directions
- Working Arduino program
- Completed CAD components
- Completed circuit design
- Physical prototype
- Project documentation
- Version-controlled GitHub repository

This repository therefore represents a **completed robotics prototype**, not an abandoned or unfinished project.

---

## Open Source

This project is open source.

You are welcome to:

- Study the project
- Use the designs as a reference
- Modify the code
- Modify the CAD files
- Build your own version
- Expand on the concepts demonstrated here

Everything necessary to understand the project will be included in the repository where possible.

There is no guarantee that the hardware, code, schematics, or designs will work exactly as intended with different components or configurations.

Always verify wiring and component specifications before powering a circuit.

---

## License

This project is released under the **MIT License**.

See the `LICENSE` file for additional information.

---

## Files Needed to Recreate V1

To recreate the completed V1 prototype, the main project files are:

### Software

- `project_info/V1 Complete/SOFTWARE/servo_controller/servo_controller.ino`
  - Final Arduino program used to control the servo with an IR remote.

### Circuit

- `project_info/V1 Complete/HARDWARE/Circuit Schematics/Arm V1 Circuit Schematic.pdf`
  - Wiring reference for the Arduino, IR receiver, and servo motor. **Make sure your hardware is configured to its specific ports**

### Mechanical Parts

Located in:

`project_info/V1 Complete/HARDWARE/Mechanical/`

This folder contains the 3D-printable STL files used to build the base and robotic joint.

For the completed V1 build, use the latest revision of each component rather than the earlier prototype revisions.

Joint V1.2
Base Mount V1.3
Arm V1 Circuit Schematic
Software: servo_controller.ino


### Additional Documentation

- `project_info/Notes/BuildNotes.md`
  - Documents mechanical revisions, printing issues, and design changes.

- `project_info/Notes/CircuitNotes.md`
  - Contains additional wiring information and notes about differences between the schematic and physical components.

- `project_info/Notes/CodeNotes.md`
  - Contains software development notes.

Earlier STL revisions are included to document the development and iteration process and are not compatible to reproduce the final V1 prototype.

---

## Final Note

This project represents my first complete robotic joint system and served as a practical introduction to robotics, embedded programming, electronics, CAD, 3D printing, and hardware/software integration.

V1 started as a basic learning project and progressed into a functioning remote-controlled robotic prototype.

**Project Status: Complete**