# Robot Arm Hardware Architecture

This directory outlines the mechanical and electrical components chosen for the modular robotic arm ecosystem.

Because a robotic arm needs to hold a rigid position in mid-air against gravity (unlike a conveyor belt which just rolls continuously), the motor architecture differs significantly. Standard DC gear motors suffer from "dithering" (micro-vibrating while trying to hold a position via software PID) and waste massive amounts of power fighting gravity.

To solve this, we have three tiers of architecture depending on the size/cost of the arm being built.

---

## 1. The Motor Tiers

### Tier 1: The "Factorio MVP" (Stepper Motors)
For a cheap, precise, and rigid desktop arm that matches the "inserter" aesthetic perfectly.
*   **The Motor:** NEMA 17 or NEMA 23 Stepper Motors.
*   **Why:** Steppers have massive natural "holding torque." When you tell them to stop, they lock their magnetic coils and freeze the arm flawlessly in mid-air without hunting or dithering. They are incredibly easy to program (`step(100)` means move exactly 100 steps).
*   **Drawbacks:** They draw maximum power 100% of the time (even when standing still) and get very warm. If the arm crashes into an object, the stepper "skips" magnetically and the program loses track of the arm's true position until re-homed.
*   **Cost:** ~$15 per joint.

### Tier 2: The "Heavy Lifter" (DC Motor + Worm Gearbox)
For an arm that needs to lift heavy payloads (e.g., 5-10 lbs) but must remain cheap.
*   **The Motor:** A 12V DC Motor attached to a mechanical **Worm Gearbox** (e.g., 5840-31ZY series), plus a magnetic encoder on the back.
*   **Why:** A worm gear physically *cannot be back-driven*. The motor can turn the gear to lift the arm, but gravity cannot pull the gear backward. The gear mechanically locks the arm in place, meaning the DC motor draws zero power to hold a heavy payload.
*   **Drawbacks:** Worm gears have "backlash" (mechanical slop/wiggle room) which reduces precise millimeter accuracy. High friction.
*   **Cost:** ~$25 per joint.

### Tier 3: The "Modern Industrial" (Hobbyist BLDC + FOC)
For a silky-smooth, silent, high-performance arm mimicking a real $30,000 industrial robot.
*   **The Motor:** Repurposed Camera Gimbal or Drone Brushless DC (BLDC) motors (e.g., 4008 or 5010 series).
*   **The Driver:** A dedicated Field-Oriented Control (FOC) board like **SimpleFOC** or **ODrive**.
*   **Why:** This is the pinnacle of modern robotics. Silent, incredibly fast, and dynamically rigid.
*   **Drawbacks:** Expensive and requires complex software tuning.
*   **Cost:** $40 to $130+ per joint depending on the driver quality.

---

## 2. The Encoder Selection
For Tiers 2 and 3 (and advanced Tier 1), the central ESP32 brain needs to know the *exact* angle of every joint the millisecond you plug the robot into the wall, without having to do a slow "homing calibration dance" where the arm bumps into limit switches.

To achieve this, we use **Absolute Magnetic Encoders** mounted directly to the pivot axis of the joint.

*   **Standard Option:** `AS5600`. A 12-bit magnetic encoder. It costs ~$2 on a breakout board and provides 4,096 distinct positions per 360-degree rotation. Perfect for general joints.
*   **High-Precision Option:** `AS5048A`. A 14-bit magnetic encoder. Costs ~$12. It provides 16,384 distinct positions per rotation. Used for massive arms where a 1-degree error at the shoulder equals a 2-foot error at the hand.

---

## 3. Power Architecture
Just like the Conveyor Module, the arm adheres to the Factorio-style shared power grid:

1.  **Main Bus:** 12V or 24V DC passed through XT60 or Wago connectors.
2.  **Motor Power:** Fed directly from the dirty 12V/24V bus to the Stepper Drivers or FOC boards.
3.  **ESP32 Logic:** Every arm module must have its own $1 DC-DC Buck Converter (e.g., LM2596) branching off the main bus to provide an isolated, clean 3.3V feed to the microcontroller.
