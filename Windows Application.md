# Windows Application
<a name="top"></a>

This section provides the instructions how to use the DLC application.

The DLC Windows application allows control of the servo, light panel, and heater. Cover control (open, close, halt) is available if COVER_INSTALLED is uncommented in the firmware. Light panel options (on/off, brightness adjustment, specific value input, and two preset settings) are enabled if LIGHT_INSTALLED is uncommented. Heater control (automatic start at connect or manual activation for the duration specified by heaterShutoff, default one hour) is accessible if HEATER_INSTALLED is uncommented.

---

## DarkLight Initial Setup Menu

<figure>
    <img src="./images/ascom/dlc_setup_menu.png?v_DATE" alt="DLC Initial Setup Menu View"/>
</figure>

<span style="display: inline-flex; align-items: center;">
    
</span>

To begin, click **[Choose]** to open the DarkLight Setup menu and select the DarkLight Cover/Calibrator.  Select **[Properties]**, then from the Setup menu, you must at least select the correct COM port associated with Arduino Nano and click **[OK]**.  Other options to adjust are Baud Rate, Trace ON, Delay Start, Stabilize Light, Auto ON, Disable Light, Auto Heat, and Heat On at Close. 
-	**Baud Rate:** Set the serial baud rate.  The default value is 115200, but make sure to set the same value if you adjust it in the firmware.
-	**Trace ON:** When enabled, a debugging log of the driver is created.
-	**Delay Start:** Delays the initial microcontroller connection by 2 to 10 seconds.
-	**Stabilize Light:** Adds a 2 to 10 second delay after light activation or brightness change before reporting the light as stable.
-	**Auto ON at CLOSE:** Enables automatic light activation when the cover is closed.
-	**Disable light while OPEN:** Disables light activation when the cover is open.
-	**Auto Heat (always ON):** Enables continuous heating as needed.
-	**Heat ON at CLOSE:** Enables heater activation when the cover closes, for the duration defined by 'heaterShutoff' in the firmware (default: one hour).

## Cover Control

<figure>
    <img src="./images/ascom/dlc_cover_control.jpg?v_DATE" alt="DLC Cover Control View"/>
</figure>

If `COVER_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Cover Control -----` section will be removed and not visible.  If you would like to use this feature you must uncomment and reupload the firmware.  

Within the Cover Control section, depending on the panel's position, which is reported under Panel, the button will display **[Open]** or **[Close]**. When pushed, the cover will move to either location. The **[Halt]** button can be pressed to stop the Servo's movement immediately, but due to its quick speed, it’s likely the panel will have already finished moving to the other position.  Also, if the light is on when you activate the button to open, the light will automatically be shut off.  However, the light will not automatically be turned back on when the panel is closed unless you checked the Auto ON feature in the Setup Menu.

## Heater Control

<figure>
    <img src="./images/ascom/dlc_heater_control.png?v_DATE" alt="DLC Heater Control View"/>
</figure>

If `HEATER_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Heater Control -----` section should not be visible.  Otherwise, if you would like to use this feature you must uncomment and reupload the firmware.  

> ⚠️ **NOTE:** If at any point, a sensor is not detected, the system will immedialtey deactivate any heating and will report as a “Unknown” state while attempting to recover.  However, after a certain amount of time, if unable to recover and read the sensor(s), the system reports “Error” and at that point, the heater will remain turned off and become inoperable until you resolve the connection or equipment failure.

## Light Control

<figure>
    <img src="./images/ascom/dlc_light_control.jpg?v_DATE" alt="DLC Light Control View"/>
</figure>

If `LIGHT_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Lighting Control -----` section will be removed and not visible.  If you would like to use this feature you must uncomment and reupload the firmware.  

If you have decided to build with the EL Panel, the Turn panel button will either be **[ON]** or **[Off]** and pushed to trigger the EL Panel. The current state of the panel is shown under the Light is. Depending on the number of brightness levels you have selected when uploaded the code to the Arduino, the highest number will be displayed and replaced by the XX. Pushing either the minus **[-]** or plus **[+]** button will increase or decrease the brightness's value within the value limits. To go to a specific value, enter a number in the white box and within the brightness limit, then press the **[Go To]** button. If the value entered is outside of the range, you will be notified and required to reenter your selection.  

The **[Broadband]** and **[Narrowband]** buttons, when pushed, will move the brightness value to the predefined values that were saved when the **[Set BB]** and **[Set NB]** buttons have been pressed. To set the values for each button, go to the level you would like, and press the appropriate button.

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Firmware Setup">Firmware Setup</a> | <b>Next:</b> <a href="ASCOM Integration">ASCOM Integration</a>
</div>

---