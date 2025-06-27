# FAQ
<a name="top"></a>

This section answers the most frequently asked questions.  

If any of these questions don't solve your problem or you have more questions, please post in the discussions.

---

### Q:	Is the driver or Arduino firmware backwards compatible? ### 

**A:**	Lucky for you, it’s not.  You get better operation, error handling, more control, and features in the new version than you did with the original.

---

### Q:	I’ve updated to the lastest driver, but why does it appear, according to the logs, an older version is still being used? ###

**A:**	Great question.  Sometimes, for some reason, the .dll file doesn’t get remove properly.  To resolve, uninstall the current driver, delete the DarkLight .dll located in > Program Files (x86) > Common Files > ASCOM > CoverCalibator, then reinstall the updated driver.

---

### Q:	Why does the DLC application change size and buttons disappear when I connect? ###

**A:**	If `COVER_INSTALLED`, `LIGHT_INSTALLED`, or `HEATER_INSTALLED` is commented out in the Arduino code, this indicates to the compilier that that feature is not required and the associated code will be omitted.  This serves two purposes, one, only include the relevant code necessary for operation, freeing up program space and increasing operating efficiency, and two, so the application will only display the appropriate controls necessary and free up valuable screen space.

---

### Q:	Why can I not connect to my Arduino? ###

**A:**	This is a multi-faceted question.  There are a few different things that could causing a problem, either an incorrect power supply, wrong baud rate, or microprocessor driver.

The first thing to check would be the power supply to ensure it is working, and ensure the polarity is correct.  Remember, we incorporated a diode to prevent reverse polarity from destroying our equipment.  If that all checks out OK, the next thing to check would be the USB cable and baud rate.  If you changed the baud rate in the Arduino firmware, select the corresponding value in the ASCOM setup menu or INDI Options tab.  

Another possibility may be caused by a delay in the Arduino setup during the attempt to connect.  Try adjusting the Delay Start value in the DarkLight Setup Menu to a higher value, up to 10 seconds. This can be avoided by adding the prevent bootloader jumper on the reset pins.  Refer to the schematic for adding to your design, and don’t forget to set the jumper properly.  

A new issue that has come up is the CH34# driver.  It has been reported to ensure you are using 3.5 with Windows 11.

---

### Q:	I know I’ve got a valid setup but I still can’t communicate with my Arduino. What’s going on? ###

**A:**	It is possible for Arduino to communicate up to a 2,000,000 baud rate.  However, this also depends on the board.  Most boards, clones included, should least be able to use a 9600, 19200, or 38400 baud rate. Try adjusting your baud rate in the Arduino IDE and try the Serial Monitor to see if you can establish commincation.  Send something as simple as `<V>` to see if you get a response that displays the current firmware version.

---

### Q:	I’ve set my open and close CoverAngle, so why is my cover not moving in the correct direction? ###

**A:**	Due to manufacture differences, you may have to invert the values for the open and close CoverAngle. For example the `CloseCoverAngle` may be 180 and the `OpenCoverAngle` is 0.

---

### Q:	Why is my panel not fully opening or closing? ###

A:	Not all servos are created equally, which means some manufactures have different pulse width ranges than others which will require you to fine-tune what the actual values are. Refer to Cover Configuration in [[Firmware Setup]] for where to update the values and refer to the section Pulse Width Range under Servo in [[Building the DLC]] for more detail about pulse width ranges.

---

### Q:	Why does my servo appear to be twitching or making a grinding/growling sound? ###

**A:**	This may be caused by having the incorrect min and max pulse widths in the firmware.  You will need to refer to your manufactures datasheet or specifications for the correct values.  Refer to the Cover Configuration section in the [[Firmware Setup]] for where to update the values and refer to the section Pulse Width Range under Servo in [[Building the DLC]] for more detail about pulse width ranges.

---

### Q:	Why does my servo move when power and/or USB is initially connected? ###

**A:**	There are a couple of reasons why this could be happening.  The original firmware attached the servo before writing the servos position, and by default the servo library set the default pulse width to 1500.  The latest version of the DLC writes the last known position before attaching the servo.  Provided it hasn’t been manually moved and `ENABLE_SAVING_TO_MEMORY` is uncommented in the firmware, the servo will start at the same location and shouldn’t jump.  However, even when storing the last known location, if that location is not in the open or closed position, the servo is expected to start in the closed position.  

It’s also important to note that the dlcServo library was altered by setting the `DEFAULT_MIN_PULSE_WIDTH = 500`, `DEFAULT_MAX_PULSE_WIDTH = 2500`, and `DEFAULT_PULSE_WIDTH = 0`, which should also prevent the servo from jumping.  The updated dlcServo library is located within the dlc_firware folder.

---

### Q:	Why does my light panel not turn on? ###

**A:**	It depends.  The first reason is because Disable Light is checked in the SetupDialog (ASCOM) or Options (INDI), this prevents the light from being activated while the cover is not reporting it is in the closed state.  This feature is especially useful if in a public setting, to prevent accidently light activation, potentially ruining your neighbors image. The second reason is because in the firmware `lightInstalled` is set to false, this indicates and reports that no light panel is installed. Lastly, it’s possible you have either have a bad transistor, they’re installed backwards, or flipped.

---

### Q:	I want to use something else besides an EL Panel, is there another option? ###

**A:**	Absolutely! The design is built to drive an inverter which powers an EL Panel, but regardless, it’s an adjustable 12V DC circuit.  Feel free to use anything else that accept 12V.

---

### Q:	Using INDI, it appears my device is connecting to something other than /dev/ttyUSB#. Why? ###

**A:**	Your system is detecting the device by its unique identifier path instead of the traditional /dev/ttyUSB#.  This is common in systems that use udev rules to create persistent device naming based on the device’s attributes, such as vendor and product IDs.

---

### Q:	Why do serial command responses appear to lag? ###

**A:**	Why does my DLC seem to be lagging to commands?  If using the heater, the lag is most likely caused by one of the heater sensors not resonding, forcing a heaterError which shuts down the heaters for saftey and the system attempting to recover and reestablish a connection with the sensors.

---

<div align="center">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Manual-Operation">Manual Operation</a> | <b>Next:</b> <a href="Firmware-Version-History">Firmware Version History</a>
</div>

---