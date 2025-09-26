
#Freezing Desalination (STM32)

## 📌 Overview

This project demonstrates how to control a **water pump** using an STM32 microcontroller and display the system state on an **LCD screen**.
The pump is switched **ON/OFF** using a button, and the LCD shows the current status (`Pump ON` / `Pump OFF`).

It is designed as a simple **embedded systems project** combining:

* **GPIO output control** (for pump relay)
* **GPIO input** (button press)
* **LCD interface** (via I2C or 4-bit parallel mode)

---

## ⚙️ Features

* Toggle pump ON/OFF using a push button.
* Real-time LCD update: `"Pump ON"` or `"Pump OFF"`.
* Debounce handling to avoid false triggering.
* Modular code with separate LCD driver.

---

## 🛠️ Hardware Requirements

* **STM32 board** (e.g., STM32F103C8T6 "Blue Pill" or STM32 Nucleo board).
* **Relay module** (to drive the pump safely from GPIO pin).
* **Water pump** (or LED for testing).
* **Push button** (to control state).
* **LCD Display** (16x2 HD44780 based):

  * I2C interface (recommended, via PCF8574).
  * OR 4-bit parallel GPIO connection.
* **Power supply** (depends on pump and relay module).

---

## 🔌 Pin Connections

Example (can be adjusted in `main.c`):

| STM32 Pin | Component   | Description               |
| --------- | ----------- | ------------------------- |
| PA0       | Relay IN    | Controls pump ON/OFF      |
| PA1       | Push Button | User input (toggle state) |
| I2C1 SDA  | LCD SDA     | LCD data line (if I2C)    |
| I2C1 SCL  | LCD SCL     | LCD clock line (if I2C)   |

---

## 🖥️ Software Details

* **IDE**: STM32CubeIDE (with HAL drivers).
* **Language**: C.
* **LCD Driver**: Custom library for HD44780.

Main Code Flow:

1. Initialize GPIO, LCD, and system clock.
2. Show welcome message `"Pump Control"`.
3. Wait for button press.
4. On press → Toggle pump state.
5. Update relay output and LCD message.
6. Debounce logic prevents multiple triggers.

---

## 📂 Project Structure

```
PumpControl_Project/
│── Core/
│   ├── Src/
│   │   ├── main.c        # Main application code
│   │   ├── lcd.c         # LCD driver functions
│   ├── Inc/
│   │   ├── main.h
│   │   ├── lcd.h         # LCD header file
│── Drivers/              # HAL libraries (auto-generated)
│── README.md             # Project description
```

---

## 📊 State Machine

```
[Idle → Pump OFF] --(Button Press)--> [Pump ON]
[Pump ON] --------(Button Press)--> [Pump OFF]
```

LCD Display Updates:

* Pump OFF → `"Pump State: OFF"`
* Pump ON  → `"Pump State: ON"`

---

## 🚀 How to Run

1. Flash code to STM32 using STM32CubeIDE or ST-Link.
2. Connect hardware as per wiring table.
3. Power the system.
4. Press button → Pump turns ON, LCD shows `"Pump ON"`.
5. Press again → Pump turns OFF, LCD shows `"Pump OFF"`.



Would you like me to also make a **block diagram / schematic drawing** for this README (so it’s visually clear for GitHub)?
