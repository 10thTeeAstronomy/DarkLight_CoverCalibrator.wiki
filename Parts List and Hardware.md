# Parts List and Hardware
<a name="top"></a>

This section provides a full list of electrical components, 3D parts, and harware required to build the DLC. Optional modules are marked accordingly.  
Refer to the next section for assembly instructions.

---

## 📦 Base Components

| Qty | Component               | Notes                                           |
|-----|-------------------------|-------------------------------------------------|
| 1   | Arduino Nano (CH340G)   | Recommended; do not use FTDI-based variants     |
| 1   | 10A10 Diode             | Reverse polarity protection                     |
| 1   | 1N5346B Zener Diode     | (9.1V) Voltage drop for VIN                     |
| 1   | 5.5×2.1mm Barrel Jack   | DC power input                                  |
| 2   | Female Header Strip     | For socketing Arduino Nano                      |
| 1   | 100Ω Resistor           | 1/4 or 1/2 watt                                 |
| 1   | 1kΩ Resistor            | 1/4 or 1/2 watt                                 |
| 1   | 3-pin header or button  | Controls Arduino resets                         |

---

## ⚙️ Servo (Optional)

| Qty | Component               | Notes                                           |
|-----|-------------------------|-------------------------------------------------|
| 1   | 20kg Metal Gear Servo   | up to 270°; must support 6V                     |
| 1   | LM1084IT-ADJ Regulator  | Voltage regulation to 6V                        |
| 1   | 1kΩ Resistor            | 1/4 or 1/2 watt                                 |
| 1   | 3.6kΩ Resistor          | 1/4 or 1/2 watt                                 |
| 1   | 10kΩ Resistor           | 1/4 or 1/2 watt                                 |
| 1   | 3-pin header            | Connection to servo                             |
| 1   | 10µF Capacitors         | Input/output smoothing for servo power          |
| 1   | 10µF Tantalum Capacitors| Input/output smoothing for servo power          |
---

## 💡 Light Module (Optional)

| Qty | Component              | Notes                                           |
|-----|------------------------|-------------------------------------------------|
| 1   | EL Panel or LED Strip  | 12V; EL preferred for uniformity                |
| 1   | 2N3904 NPN Transistor  | Switching component                             |
| 1   | 2N3906 PNP Transistor  | Switching component                             |
| 2   | 680µF Capacitors       | Smoothing PWM signal to light                   |
| 1   | 3-pin JST Connector    | Optional for modular panel connection           |
| 1   | 1kΩ Resistor           | 1/4 or 1/2 watt                                 |
| 1   | 3.6kΩ Resistor         | 1/4 or 1/2 watt                                 |
| 1   | 470Ω Resistor          | 1/4 or 1/2 watt                                 |

---

## 🌡 Heater (Optional)

| Qty | Component              | Notes                                                                          |
|-----|------------------------------------|--------------------------------------------------------------------|
| 1–2 | Dew Heater Elements                | 12V resistive heaters for OTA, panel, etc., One per heater channel |
| 1–2 | DS18B20 Temperature Sensors        | Temperature monitor sensors, One per heater channel                |
| 1-2 | IRLZ44N MOSFET                     | One per heater channel                                             |
| 1-2 | 100Ω Resistor                      | 1/4 or 1/2 watt, One per heater channel                            |
| 1-2 | 10kΩ Resistor                      | 1/4 or 1/2 watt, One per heater channel                            |
| 1-2 | 4.7kΩ Resistor                     | 1/4 or 1/2 watt, One per heater channel                            |
| 1   | BME280 (5v module) or DHT22 Sensor | For humidity/dew point sensing                                     |
| 1*   | 10kΩ Resistor                     | 1/4 or 1/2 watt *if using DHT22/AM2302 sensor                      |

---

## 🔘 Manual Control (Optional)

| Qty | Component               | Notes                         |
|-----|-------------------------|-------------------------------|
| 1-2 | Momentary Pushbuttons   | Normally open (NO)            |

---

## 🧱 3D Printed Parts

> STL files are available on <a href="https://www.thingiverse.com/thing:4571029">Thingiverse</a> and <a href="https://www.printables.com/model/345900-ascom-darklight-covercalibrator">Printables</a>. Print in PETG or ABS if possible.  
All files for the FSQ-106 and ED102 are designed to print on beds up to 200 mm.   


### FSQ-106
| Part Name               | Description                         |
|-------------------------|-------------------------------------|
| Ring                    | fsq106_ring.stl                     |
| Container               | fsq106_container.stl                |
| Container Cover         | fsq106_cover.stl                    |
| Servo Arm Bracket       | fsq106_servo_arm.stl                |
| EL Front Cover*         | fsq106_el_cover.stl *print twice    |
| EL Back Panel w/ notch  | universal_back_panel_notched.stl    |
| EL Back Panel w/o notch | universal_back_panel.stl            |
| Servo Mounts            | universal_servo_mounts.stl          |

### ED102
| Part Name               | Description                         |
|-------------------------|-------------------------------------|
| Ring                    | ed102_ring.stl                      |
| Container               | ed102_container.stl                 |
| Container Cover         | ed102_cover.stl                     |
| Servo Arm Bracket       | ed102_servo_arm.stl                 |
| Arm Base                | ed102_arm_base.stl                  |
| EL Front Cover*         | ed102_el_cover.stl *print twice     |
| EL Back Panel w/ notch  | universal_back_panel_notched.stl    |
| EL Back Panel w/o notch | universal_back_panel.stl            |
| Servo Mounts            | universal_servo_mounts.stl          |

### RC12

The instructions and recommended settings, provided by Nial, are available in the PDF with his .stl parts.

---

### Printer Settings
- All Parts:
  - Layer Height: 0.2mm
  - Wall Thickness: 1.2mm
  - Wall Line Count: 3
  - Top/Bottom Thickness: 0.8mm
  - Z-Seam Alignment: Shortest
  - Infill: 20%
  - Infill Pattern: Cubic Subdivision

---

## 🔩 Hardware and Assembly Supplies

| Qty     | Component                             | Notes                      |
|---------|---------------------------------------|----------------------------|
| 2       | M3x8 Pan Head Machine Screws          | Attach the arm to Servo    |
| 3       | 2-56 or 3/16" Pan Head Machine Screws | Secure cover and mount PCB |
| 2       | M3x10 .5 pitch Pan Head Screws        | Attach USB port            |
| 2       | 6-32 x 1" Flat Head Machine Screws    | Attach base to ring        |
| 2       | 6-32 Hex Nuts                         | Attach base to ring        |
| 2       | 6-32 x 3/4" Pan Head Machine Screws   | Clamp ring to telescope    |
| 2       | 6-32 Nylon Stop nuts                  | Clamp ring to telescope    |
| 2       | 2-56 x 3/8" Pan Head Machine Screws   | Mount Transformer          |
| 2       | 2-56 Hex Nuts                         | Mount Transformer          |

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Schematics">Schematics</a> | <b>Next:</b> <a href="Assembly Instructions">Assembly Instructions</a>
</div>

---