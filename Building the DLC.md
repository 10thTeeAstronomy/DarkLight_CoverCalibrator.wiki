# Building the DarkLight Cover/Calibrator (DLC)
<a name="top"></a>

This page walks you through hardware, electronics, and microcontroller options for building your own DLC system.

The latest iteration of the DLC features a modular hardware design, offering flexibilty to build a device tailored to your specific imaging setup.

Control is supported via ASCOM (Windows) or INDI (Linux/macOS). Manual control is also supported using physical pushbuttons.

## 💡 DLC Variations

You can configure the DLC in the following ways:
- **Light Panel Only** – Wall-mounted calibration panel (no servo)  
- **Servo(s) Cover Only** – Flip cover for sky flats and darks  
- **Flip-Flat Combo** – Integrated servo and light panel system
- **+ Dew Heaters**: Two-channel dew heating

Compatible with:
- Takahashi FSQ-106N (approx. Ø146mm)
- Explore Scientific ED102 (approx. Ø156mm)
- RC12 (custom mounts included)
- Others (DIY adaptation may be required)

## 🔌 Power

### Powering the Nano from VIN

The DLC requires a minimum current of 3A and no more than 5A to power the control electronics and the servo motor to actuate the cover. It is also sufficient for the maximum intensity of the EL panel. These current levels require the use of an external 12V power source, which cannot currently be obtained using standard astronomical equipment and USB cable.
The Arduino chips have their own power management. If the voltage input to its VIN pin is higher than the 5V USB supply, it will use that power as a preference. Some Nano clones tend to fail if operated at 12V. To prevent damage to the Nano, the voltage fed to VIN should be 12VDC or less. This design uses a Zener diode circuit to protect the Nano controller by dropping the external power voltage level to 9.1V before being applied to VIN.

### Reverse Voltage Protection

A 10A10 diode, rated at 10A, protects against accidental reverse polarity power connection on the power input.  The design can work without this diode, but then the unintentional reversal of the input voltage to the controller will have catastrophic results.

### Regulating Servo Power

Most servos have an operating voltage in the range of 4.5 to 7.5 volts.  To prevent damage to the servo and operate within most manufacture specs, the voltage is regulated at 6V using the LM1084IT-ADJ Low Dropout Positive Regulators with a 1k and 3.6k Ohm resistor and supports up to 5 amps.

### Light Power and Smoothing

The light circuit provides a 12V output, enabling the use of 12V LEDs or an electroluminescent (EL) panel. Brightness control is achieved via Pulse Width Modulation (PWM), the modulated power is filtered through two 680µF capacitors to produce clean power to the light minimizing the potential for oscillations, banding, or frequency pulses in the lighting.

## 🧠 Microcontroller: Arduino Nano (CH340G Recommended)

The Arduino Nano can derive power from the mini-USB or VIN (pin 30). This project uses the “Mini USB Nano V3.0 ATmega328 16M 5V Micro-controller CH340G board for Arduino”. This board does NOT use an FTDI chip, so there will be no issue powering the board from 12VDC via the voltage regulator wired to VIN. The Nano will select the highest voltage source, which, in our case, will be VIN when the 12VDC is connected.
FTDI-based Arduino Nano Chip, such as those with the FT232RL chip are not recommended. These get power only if the board is powered over USB. As a result, when running on external (non-USB) power, the 3.3V output supplied by the FTDI chip is not available, and the RX and TX LEDs will flicker if digital pins 0 or 1 are high. If a Nano FTDI chip were used, VIN could not be connected to 12VDC without losing the RS232 connection, so it is best not to use a Nano chip with an FTDI driver.
The CH340G Nano ATMEGA328 board is recommended for this project. Other Nano boards may not work.

## Reset and Programming

The Arduino Nano is designed to reset the board and temporarily activate the bootloader when power is applied or the serial monitor is opened. To prevent automatic resets and only access the bootloader during code uploads, this is accomplished by adding a circuit that pulls the reset pin high. To upload your code, press the reset button or connect a jumper during the code upload process.

## ⚙️ Servo

### Degrees of Mobility

The design is intended for 270-degree servos, enabling greater cover opening. Most importantly, when selecting a servo, purchase a version with metal gears for long-term reliability. Also, verify two critical factors in the datasheet or specifications that must be considered during purchase. Ensure the operating voltage includes 6 volts, as this design requires it. Many servos operate between 4.8 and 7.5 volts, but ensure the servo can operate at 6 volts. Verify the pulse width range, as you will need to input these values into the firmware. Incorrect values can lead to the cover not opening or closing correctly. There is also a risk of permanent damage due to overheating, which can cause premature wear and tear on your servo.

### Pulse Width Range

<figure>
    <img src="./images/pulse_width_modulation.png?v_DATE" alt="PWM Visualization" />
    <figcaption>Pulse Width Modulation Visualization</figcaption>
</figure>

Figure 1 illustrates the pulse width range of a servo motor, which refers to the range of pulse widths it accepts to determine its position. Servos use pulse-width modulation (PWM) to control their position. The duration of the PWM signal's pulse, measured in microseconds (μs), determines the servo's output shaft position. These values can vary between servo manufacturers, especially between 180-degree and 270-degree servos.  
  
Here's a basic explanation of the pulse width range for both 180-degree and 270-degree servos:
- **180-Degree Servo:** These typically has a pulse width range from around 500μs to 2500μs. The servo's position corresponds to the pulse width it receives within this range. For example, a 1500μs pulse may indicate the servo to stay in its center position, while a 1000μs pulse could command it to turn to its full left position (0 degrees), and a 2000μs pulse might make it go to its full right position (180 degrees).
- **270-Degree Servo:** These may have an extended range, but typically operate from around 500μs to 2500μs or more. In this case, a 1500μs pulse may still command the servo to stay in its center position (135 degrees), but it can also interpret pulse widths to rotate between 0 and 270 degrees.  

Remember that the exact pulse width values vary depending on the specific servo model. Always check the servo's datasheet or manufacturer's specifications.  

Adjust these endpoint values as needed until the servo reaches its physical limits. Note, however, that driving a servo beyond its physical limits, often indicated by a growling sound, is a high-current state and can damage the servo.  

When interfacing with these servos, especially when configuring firmware or control systems, you'll need to send PWM signals within the specified pulse width range to accurately control the servo's position.

## 💡 Light

### Selecting a light source

The light circuit provides a 12V output, enabling the use of 12V LEDs or an electroluminescent (EL) panel. Brightness control is achieved via Pulse Width Modulation (PWM), the modulated power is filtered through two 680µF capacitors to produce clean power to the light minimizing the potential for oscillations, banding, or frequency pulses in the lighting. In the following documentation, our build uses an EL panel. However, if you use LEDs, be sure to verify the current draw of your chosen light source to ensure it stays within the circuit's limits. The light circuit is designed to handle a maximum current of 5 Amps. The current draw can be determined by the LED datasheet, or by using a multimeter.

## 🌡️ Heater

### Selecting the number of heaters

The DLC can automatically manage up to two dew heaters, expanding functionality and consolidating equipment. This allows for dew control on the cover/light panel, main scope, guide camera, or other user-defined configurations.

### Selecting an environmental sensor

- <b>BME280 <u>(5V version)</u></b> or **DHT22** are supported.
- Do <b><u>NOT</u></b> use BMP280 — it lacks a humidity sensor.


| Feature               | BME280         | DHT22            |
|-----------------------|----------------|------------------|
| Temperature Accuracy | ±0.5°C         | ±0.1°C           |
| Humidity Accuracy     | ±3% RH         | ±2–5% RH         |
| Response Time         | ~1 second      | ~2 seconds       |
| Range                 | -40–85°C, 0–100% | -40–80°C, 0–100% |
| Interface             | I²C/SPI        | Single-wire      |

- **DHT22:** Slightly Better humidity accuracy at the cost of slower responses and update rate.
- **BME280:** Offers faster sampling rates, better stability, and support for both I²C and SPI communication.

## Manual Mode (Optional Buttons)

Add one or two pushbuttons for:
- **Cover**: toggles open/close, halts, resumes, reverses
- **Light**: toggles power, adjusts brightness up/down

Buttons connect to the Nano's digital inputs with internal pull-ups enabled. A `debounceDelay` is included in firmware to reduce noise.

Refer to the [[Manual Operation]] section for detailed behavior.

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Overview">Overview</a> | <b>Next:</b> <a href="Schematics">Schematics</a>
</div>

---