# Interrupt Lab Report: Timer & Hardware Interrupts

**University:** Zagazig University, Faculty of Engineering  
**Department:** Computer and Systems Engineering  
**Lab:** CSE 3rd Year - Lab (8)

## **Team Members:**
* Mohammed Waseem Mohammed (4768)
* Mohamed Ali Abdel Fattah Shaltout (4759)

---
Video here : https://youtu.be/BoQ2desdlEM?si=ri4VkCyYmvhAvaf1
---
## 1. Timer-Based Interrupt (Internal Interrupt)

### Objective
To implement an internal timer interrupt that shifts an LED pattern across 8 LEDs every 0.25 seconds without using the `delay()` function, allowing the CPU to remain available for other tasks.

### System Components
* **Microcontroller:** Arduino Uno (ATmega328P)
* **Outputs:** 8 Blue LEDs
* **Resistors:** 8 x 330-ohm (Current limiting)

### Implementation Logic
* **Connections:** 8 LEDs were connected to **PORTD** (pins 0 to 7).
* **Mode Selection:** The timer was set to **CTC Mode** (Clear Timer on Compare Match) by adjusting the `TCCR0A` register.
* **Timing Calculation:** * To achieve an interrupt every 0.01 seconds, a **1024 prescaler** was applied via the `TCCR0B` register.
    * The `OCR0A` register was set to **155**.
* **Sequence Logic:** Since the interrupt triggers every 0.01s, a `count` variable was used to wait for 25 cycles to reach the desired **0.25s** delay. The code iterates through the LEDs from Pin 7 down to Pin 0.

---

## 2. Hardware-Based Interrupt (External Interrupt)

### Objective
To toggle a sequence of 5 LEDs one by one whenever a physical push button is pressed, utilizing the `INT0` hardware interrupt pin.

### System Components
* **Logic Gates:** 74HC14 (NOT gate) for Schmitt Trigger implementation
* **Capacitor:** 10uF (For hardware debouncing)
* **Input:** Push button (Pull-up configuration)
* **Outputs:** 5 Red LEDs connected to **PORTB** (pins 8-12)

### Implementation Logic
* **Debouncing:** A Schmitt trigger circuit was used to remove the "bouncing" effect of the physical button.
* **Interrupt Configuration:**
    * The interrupt `INT0` was enabled through the `EIMSK` register.
    * The trigger was set to the **Rising Edge** using the `EICRA` register (`ISC00` and `ISC01`).
* **Problem Solving:**
    * **The Issue:** The interrupt was triggering once automatically at startup without a button press, turning the first LED on prematurely.
    * **The Solution:** A software counter was added inside the ISR to ignore the first "false" call. The logic ensures that only subsequent triggers (where `counter >= 2`) execute the LED toggle and increment the `led_number`.
