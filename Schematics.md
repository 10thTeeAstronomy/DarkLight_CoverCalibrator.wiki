# Schematics
<a name="top"></a>

The DarkLight Cover/Calibrator (DLC) uses a modular schematic layout, allowing builders to implement only the components they need — either the cover, light panel, or both. And optionally a dew heater, and manual control.

---

## 🧩 Modular Design Overview

The system is composed of 5 primary schematic sections:

1. **Main Power and Controller Core**
2. **Servo Circuit**
3. **Light Circuit**
4. **Heater Circuit**
5. **Manual Control Circuit**

At its core, you need the Arduino schematic. From there, choose to add all or omit any components you do not need.

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/dlc_full_schem.png?v_DATE" alt="Image of the full DarkLight Cover/Calibrator Schematic"/>
    <figcaption>DarkLight Cover/Calibrator Full Schematic Build</figcaption>
</figure>

---

## 1️⃣ Main Power & Arduino Core

- Powered from a 12V DC source
- Includes a 10A10 reverse polarity diode
- Zener diode drops voltage to ~9.1V before entering VIN
- Optional reset pull-up circuit to disable auto-reset

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/arduino_schem.png?v_DATE" alt="Image of the Arduino Schematic"/>
    <figcaption>Arduino Schematic</figcaption>
</figure>

---

## 2️⃣ Servo Circuit

- LM1084IT-ADJ voltage regulator set to 6V
- Supplies high-torque servo(s)
- Servo signal wire connected to digital pin defined in firmware

Supports:
- Single or dual servo control
- Adjustable angle ranges via firmware

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/dlc_full_servo_schem.png?v_DATE" alt="Image of the Servo Schematic"/>
    <figcaption>Servo Schematic</figcaption>
</figure>

---

## 3️⃣ Light Circuit

- Accepts 12V source for EL panel or LED strips
- Uses NPN/PNP transistor switching
- Two 680µF capacitors smooth PWM signal
- Brightness controlled via analogWrite on assigned PWM pin

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/light_schem.png?v_DATE" alt="Image of the Light Schematic"/>
    <figcaption>Light Schematic</figcaption>
</figure>

---

## 4️⃣ Heater Circuit

- Supports up to two heater channels
- Each heater controlled via MOSFET
- Current limiting and heat-safe design recommended
- Environmental sensor (BME280 or DHT22) interfaces with Arduino

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/dlc_full_heater_schem.png?v_DATE" alt="Image of the Heater Schematic"/>
    <figcaption>Heater Schematic</figcaption>
</figure>

---

## 5️⃣ Manual Control Circuit

- Up to two pushbuttons:
  - Cover button
  - Light button
- Connected to Arduino digital inputs with internal pull-ups
- Firmware provides debounced toggle, dimming, and halt functionality

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/manual_light_btn_schem.png?v_DATE" alt="Image of the Light Button Schematic"/>
    <figcaption>Light Button Schematic</figcaption>
</figure>

<figure>
    <img src="https://github.com/iwannabswiss/DarkLight_CoverCalibrator/blob/master/schematics/THT/manual_servo_btn_schem.png?v_DATE" alt="Image of the Servo Button Schematic"/>
    <figcaption>Servo Button Schematic</figcaption>
</figure>

<span style="display: inline-flex; align-items: center;">
    
    
</span>

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Building the DLC">Building the DLC</a> | <b>Next:</b> <a href="Parts List and Hardware">Parts List and Hardware</a>
</div>

---
