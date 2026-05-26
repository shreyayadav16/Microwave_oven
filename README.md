# Microwave_oven
PIC16F877A Microwave Simulator using CLCD, 4x3 keypad, Timer 2, DC Fan (magnetron), and a buzzer. Modes: Micro (900W), Grill, Convection (preheats if $\le\text{250}^\circ\text{C}$), and Quick Start (+30s). Safety feature: open door pauses timer, stops fan, and triggers alarm. Buzzer sounds for 2 s post-cooking.


# PIC16F877A Microwave Oven Simulator

A firmware-level simulation of a microwave oven developed for the PIC16F877A microcontroller utilizing MPLAB XC8 compiler. The system models a commercial microwave user interface, state machine logic, and safety interactions using embedded peripherals.

---

## 🛠️ Hardware Hardware Peripheral Mapping

The project maps specific hardware components onto the Microcontroller's ports as outlined below:

* **Microcontroller:** PIC16F877A ($F_{osc} = 20\text{ MHz}$)
* **CLCD (Character Liquid Crystal Display):** Operating in 4-bit mode.
    * Data Pins: `PORTD[7:4]`
    * Register Select (`RS`): `RE2`
    * Enable Pin (`EN`): `RE1`
* **Matrix Keypad (4x3):** * Rows (Outputs): `RD3`, `RD2`, `RD1`, `RD0`
    * Columns (Inputs with internal Pull-ups): `RB0`, `RB1`, `RB2`
* **Actuators & Sensors:**
    * **Fan (Magnetron Simulator):** `RC2` (Active High)
    * **Buzzer (Alerts):** `RC1` (Active High)
    * **Door Switch (Safety Sensor):** `RB3` (`0` = OPEN, `1` = CLOSED)

---

## 🚀 Key Features & Operational Modes

### 1. Power-On Screen
Upon boot-up, the system displays a loading sequence ("Powering ON / Microwave Oven") utilizing block characters for 1.5 seconds before transitioning to the Mode Selection Menu.

### 2. Operational Modes
* **Micro Mode (Key 1):** Displays operation power (900W) for 3 seconds, then redirects to the `SET TIME` screen.
* **Grill Mode (Key 2):** Transitions directly to the `SET TIME` screen for grilling configuration.
* **Convection Mode (Key 3):** Requests a temperature configuration. 
    * If temperature > 250°C, it triggers an "Invalid Temp" warning and sounds the buzzer.
    * If valid, it runs a 180-second **Pre-Heating** countdown loop.
* **Start / Quick Start (Key 4):** * If pressed on the main menu, it immediately triggers cooking for **30 seconds**.
    * If pressed during cooking, it adds **30 seconds** to the clock.
    * If pressed while paused, it resumes operation.

### 3. Time Setting Mechanics
* Uses a multi-press state machine where the first two key presses record the **Seconds** ($SS$), and the next two input the **Minutes** ($MM$).
* `*` Key: Clears inputs.
* `#` Key: Confirms time and starts cooking.
* Visual non-blocking blinking effect highlights whether the user is typing seconds or minutes.

### 4. Safety & Interrupts
* **Timer2 Interrupt:** Uses a 1:16 prescaler matched with a `PR2` value of 250. Generates an interrupt every 1.6 milliseconds. A counter up to 1250 compiles this into an accurate 1-second interval to decrement remaining cooking time.
* **Door Protection Switch:** If `DOOR == OPEN` (`RB3` pulled low), the system instantly forces the Fan `OFF`, cuts off `Timer2`, activates the buzzer, and displays an instruction to close the door.

---

### File Architecture
```yaml
├── main.c / main.h              # Finite State Machine logic, UI frames, and mode routers.
├── clcd.c / clcd.h              # 4-bit parallel display command structures and low-level drivers.
├── matrix_keypad.c / .h         # Non-blocking Row-grounding scanner and digital debounce filters.
├── timers.c / timers.h          # Prescaler/Postscaler definitions targeting Timer2 peripheral registers.
└── isr.c                        # Dedicated hardware interrupt service routine handling time counters.

## ⚙️ Compilation and Deployment

1. Open your **MPLAB X IDE**.
2. Create a new Standalone Project targeting the **PIC16F877A** device.
3. Select **XC8** as your compiler toolchain.
4. Add all `.c` files to your project's *Source Files* directory and all `.h` files to your *Header Files* directory.
5. Set Configuration bits inside your main module or check that `#pragma config WDTE = OFF` handles the watchdog timer properly to prevent unwanted loops.
6. Click **Clean and Build** to generate the target production `.hex` file.
7. Flash the hex file using a **PICkit** programmer or upload it directly into a virtual electronics simulator environment like **Proteus VSM**.
