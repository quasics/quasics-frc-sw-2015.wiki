# Sample wiring instructions for 12V LED strips

Addressable LEDs (like the WS2811) allow us to control every single light individually. This is perfect for signaling robot states—like changing color when a vision target is locked or flashing red if a motor temp is too high.

> [!CAUTION]
> **CRITICAL SAFETY:** We are using **12V** LEDs. The RoboRIO PWM ports are designed for **5V**. If 12V touches the RoboRIO signal or power pins, the RoboRIO will likely be destroyed. **Always have a mentor double-check your wiring before powering on.**

---

## 🛠️ Required Components
* **LED Strip:** 12V Addressable (WS2811 or equivalent).
* **Power Source:** REV Power Distribution Hub (PDH).
* **Controller:** RoboRIO 2.0 (Any open PWM port).
* **Fuse:** 5A or 10A ATO Fuse.
* **Connectors:** WAGO terminals (for PDH) and a sacrificed PWM cable.

---

## 🔌 Wiring Procedure

### 1. High-Power Circuit (PDH)
The LEDs get their power directly from the PDH because they draw more current (and voltage) than the RoboRIO can manage.

1. **Identify Polarity:** Find the **12V (+)** and **GND (-)** wires on your LED strip.
2. **PDH Connection:**
   * Connect the **12V (Red)** wire to a positive WAGO terminal on the PDH.
   * Connect the **GND (Black)** wire to the corresponding negative terminal.
3. **Fuse:** Insert a **5A or 10A fuse** into the slot corresponding to the WAGO terminal you used.

### 2. Data & Logic Circuit (RoboRIO)
To tell the LEDs what color to be, we use a PWM signal. This requires a "Common Ground" to work correctly.

1. **Prepare the PWM Cable:** Take a standard 3-wire PWM cable.
    * **White/Yellow:** Signal Wire.
    * **Black:** Ground Wire.
    * **Red:** 5V Power Wire (**DO NOT USE**).
2. **The "Safety Cut":** Cut the **Red wire** on the PWM cable and pull it back or cover it with heat shrink. **Never connect this to the 12V strip.**
3. **Splice the Data Line:**
   * Connect the **White/Yellow** PWM wire to the **DI (Data In)** wire on the LED strip.
4. **Establish Common Ground:**
   * Splice the **Black** PWM wire into the **GND** line of the LED strip. 
   * *Note: The LED strip GND is now connected to both the PDH and the RoboRIO. This is necessary (and safe) so the signal has a reference point.*

---

## 📌 Wiring Reference Table

| LED Strip Wire | Destination | Notes |
| :--- | :--- | :--- |
| **12V (V+)** | PDH Positive (+) | Main power source. |
| **GND (-)** | PDH Negative (-) **AND** PWM Black | Essential for a stable signal. |
| **Data (DI)** | RoboRIO PWM Signal (White/Yellow) | Controls the patterns. |
| **DO NOT CONNECT** | RoboRIO PWM 5V (Red) | **Keep this disconnected to prevent damage.** |

---

## ✅ Pre-Flight Checklist
* [ ] **Direction Check:** Is the PWM cable connected to the "Data In" end of the strip? (Look for the arrows pointing away from the wires).
* [ ] **Voltage Check:** Did you use a 12V PDH port and not a 5V/VRM port?
* [ ] **Isolation Check:** Is the Red PWM wire safely tucked away and not touching anything?
* [ ] **Secure Fit:** Give every wire a "tug test" to ensure they are seated firmly in the terminals.
