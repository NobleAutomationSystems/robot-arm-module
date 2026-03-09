# 10 lb Payload Robotic Arm: Build Plan & Parts List

This document outlines the architecture and Bill of Materials (BOM) for building a high-performance, 4-Degree-of-Freedom (DOF) robotic arm capable of lifting a 10 lb (4.5 kg) payload. 

To achieve this lifting capacity while retaining smooth, fluid Factorio-like movement, this arm abandons cheap DC gear motors in favor of **Brushless DC (BLDC) Drone Motors**, **Cycloidal Gear Reducers**, and **Field-Oriented Control (FOC)**.

---

## The Architecture

### 1. Drivetrain: 3D-Printed Cycloidal Gearboxes
BLDC motors spin extremely fast but lack the raw, immediate torque to lift 10 lbs on a lever arm. Therefore, every joint must be routed through a **Cycloidal Gearbox**.
*   **Why Cycloidal?** A 3D-printed cycloidal drive can achieve massive gear reductions (e.g., 50:1) in a very flat, pancake-like shape that fits perfectly inside a robotic arm casing. Crucially, they have **zero backlash**, meaning the arm won't wiggle when it stops.
*   **Mechanism:** The BLDC motor spins an eccentric bearing, which wiggles a cycloidal disc against a ring of outer pins (made of standard 608zz skateboard bearings), transferring immense torque to the output shaft.

### 2. The Control Hierarchy (The Brains)
*   **The Orchestrator:** An **ESP32** sits at the base. It receives drag-and-drop coordinates from the network, calculates the inverse kinematics (the math of how to bend the joints to reach the target), and sends angle commands.
*   **The Muscle Drivers:** The ESP32 does *not* pulse the motors. It communicates via CAN-Bus or high-speed UART to **ODrive** and **SimpleFOC** driver boards. These boards read the absolute encoders 10,000 times a second and flawlessly pump high-current AC phases into the BLDC motors to hold them rigidly in place.

---

## Bill of Materials (BOM)

*Estimated Total Cost: ~$380 - $430 USD*

| Component | Quantity | Est. Unit Cost | Total Cost | Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **8108 BLDC Motor (100KV)** | 2 | $55 | $110 | Massive, high-torque pancake drone motors for the **Base (Yaw)** and **Shoulder (Pitch)** joints. These carry the entire weight of the arm + payload. |
| **5010 BLDC Motor (360KV)** | 2 | $30 | $60 | Medium drone motors for the **Elbow** and **Wrist** joints. Lighter, as they only lift the payload. |
| **ODrive v3.6 (Dual Channel)** | 1 | $100 | $100 | High-amperage FOC driver board. Mounts in the base. Solves the massive current draw of the two 8108 base/shoulder motors. |
| **SimpleFOC Mini / Shield** | 2 | $15 | $30 | Low-amperage FOC driver boards. Mounts near the elbow/wrist to drive the smaller 5010 motors. |
| **AS5048A Absolute Encoder** | 4 | $15 | $60 | 14-bit magnetic encoders (16,384 positions/rev). Mounted to the output shaft of *every* joint. Tells the ESP32 the exact angle immediately on boot. |
| **ESP32-WROOM-32 Dev Board** | 1 | $5 | $5 | The central orchestrator module. Handles WiFi network discovery and kinematic math. |
| **LM2596 DC-DC Buck Converter**| 1 | $2 | $2 | Steps down the 24V main bus power to a clean 3.3V feed purely for the ESP32. |
| **608zz Skateboard Bearings**| 50 | $0.30 | $15 | Used extensively inside the 3D-printed cycloidal gearboxes as low-friction outer ring pins. |
| **PETG / ABS Filament** | 1kg | $20 | $20 | For 3D printing the arm chassis and cycloidal gears. (Do not use PLA, it will warp under motor heat). |
| **Fasteners & Wiring** | Misc | $20 | $20 | M3/M4 bolt assorted kits, CAN-Bus transceiver chips (for ESP32 to ODrive communication), XT60 connectors. |

---

## Execution Plan & Setup

### 1. Power Supply
This arm requires serious juice. You cannot run this off a USB charger. The arm relies on a **24V DC Shared Power Bus** (standardizing from 12V to 24V halves the amperage required, keeping wires thinner and safer). You will need a standard 24V 15A+ switching power supply (like a MeanWell LRS-350-24).

### 2. Assembly & Calibration Sequence
1.  **Print & Assemble:** 3D print the cycloidal gearboxes. Press-fit the 608zz bearings. Mount the BLDC motors to the input plates and the AS5048A magnets to the output shafts.
2.  **Isolated Tuning:** Do not attach the arm segments yet. Connect the ODrive to your PC via USB and use the ODrive Python tool to run the `AXIS_STATE_FULL_CALIBRATION_SEQUENCE`. The ODrive will beep and spin the motors to map their electrical poles and encoder alignments.
3.  **ESP32 Integration:** Wire the ESP32's CAN-Bus TX/RX pins (with a CAN transceiver) to the ODrive. Program the ESP32 to send target angles to the ODrive over the CAN protocol.
4.  **Final Assembly:** Bolt the printed arm chassis together.

### 3. Safety Warning
An 8108 BLDC motor routed through a 50:1 cycloidal gear reduction generates enough torque to snap human fingers instantaneously. **Do not put your hands inside the joint gaps while the ODrive is engaged in CLOSED_LOOP_CONTROL mode.**
