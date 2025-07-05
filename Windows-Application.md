# Windows Application
<a name="top"></a>

This section provides the instructions how to use the DLC application.

The DLC Windows application provides control over the servo, light panel, and heater. Cover control (open, close, halt) is available if COVER_INSTALLED is uncommented in the firmware. Light panel options (on/off, brightness adjustment, specific value input, and two preset settings) are enabled if LIGHT_INSTALLED is uncommented. Heater control (automatic start at connect or manual activation for the duration specified by heaterShutoff, default one hour) is accessible if HEATER_INSTALLED is uncommented.

---

## 🚀 DarkLight Initial Setup

<figure>
    <img src="./images/ascom/dlc_chooser.png?v_DATE" alt="DLC Initial Setup Menu View"/>
</figure>

Click on **[Choose]** and select the **DarkLight Cover Calibrator**.

Follow the [DarkLight Initial Setup Menu](./ASCOM-Integration.md) in [ASCOM Integration](./ASCOM-Integration.md) to set values and features.

After completing the **DarkLight Setup** and clicking **[OK]**, you should see **DarkLight Cover Calibrator** listed below the **[Choose]** and **[Connect]** buttons. The next step is to initiate contact by clicking **[Connect]**.

## 🖥️ Indication Lights

An indicator light is now included in the top right of each control feature.

| Light             | Status                                            |
|-------------------|---------------------------------------------------|
| No Light          | Control is OFF                                    |
| Blue (solid)      | Heater is set to turn ON at Close                 |
| Green (flashing)  | Heater sensors are being monitored                |
| Green (solid)     | Control is active, ON, and reporting a good state |
| Yellow (flashing) | Control is currently changing states              |
| Red (slow flash)  | Control in Unknown state                          |
| Red (fast flash)  | Control reporting Error, needs to be addressed    |

## 🛡️ Cover Control

<figure>
    <img src="./images/ascom/dlc_cover_control.png?v_DATE" alt="DLC Cover Control View"/>
</figure>

Within the Cover Control section, depending on the panel's position, which is reported under **Cover is:**, the button will display **[Open]** or **[Close]**. When clicked, the cover will move to that position. The **[Halt]** button can be clicked to stop the Servo's movement immediately. Once activated, the **Move to:** button will change to **[O]** and **[C]**, allowing you to either resume movement as previously started or move back to the previous position.

When moving from the **Closed** to **Open** position, if the light is **On**, the light will automatically be shut off. However, the light will not automatically be turned back on when the panel is closed unless you checked the Auto ON feature in the Setup Menu.

> ⚠️ **NOTE:** If `COVER_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Cover Control -----` section will become not visible. If you would like to use this feature you must uncomment and reupload the firmware.  

## 🔥 Heater Control

<figure>
    <img src="./images/ascom/dlc_heater_control.png?v_DATE" alt="DLC Heater Control View"/>
</figure>

In the initial DarkLight Setup menu, you can set the heater to **Auto** mode, which, once connected, will automatically control the heating based on environmental values and continue to work until either turned off or disconnected. The other option is to set **Heat on Close**; similar to Auto ON, when the cover moves from the open position to closed. If true, the heater will be activated for up to the predetermined time established in `heaterShutoff` [Heater Firmware Setup](./Firmware-Setup.md).

> ⚠️ **NOTE:** If `HEATER_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Heater Control -----` section will become not visible. Otherwise, if you would like to use this feature you must uncomment, update the necessary items, and reupload the firmware. 

<figure>
    <img src="./images/ascom/heater_graph.png?v_DATE" alt="DLC Heater Control View"/>
</figure>

The latest version of the DLC includes support to monitor and graph the various heater sensors; reporting the current air temperature, humidity level, calculate dew point, heater 1 temperature sensor and heating PMW, and heater 2 temperature sensor and heating PWM.  

**Refresh Heater Data** can be set to interval readings, which will be reported in the graph; which can be viewed by clicking **[>]** button to expand or hide the graph, and it's important to know that if the heater is "off", no data will be retrieved.

> ⚠️ **NOTE:** If at any point, a sensor is not detected, the system will immediately deactivate any heating and report an "Unknown" state while attempting to recover. However, if unable to recover and read the sensor(s), the system reports "Error", at which point, the heater(s) will remain turned off and become inoperable, for the safety of your equipment, until you resolve the connection or equipment failure.

## 💡 Light Control

<figure>
    <img src="./images/ascom/dlc_light_control.png?v_DATE" alt="DLC Light Control View"/>
</figure> 

If you have decided to include the feature, the **Turn Light:** button will either be **[ON]** or **[OFF]**. The light can also be activated by entering a value and clicking **[Go To]**, or by clicking the **[Broadband]** or **[Narrowband]** buttons.  
The current state of the panel is shown under **Light is**. Depending on the number of steps to reach maximum brightness that you selected when uploading the code to the Arduino, the highest number will be displayed (shown as XXX in the example). Clicking either the minus **[-]** or plus **[+]** button will decrease or increase the brightness value within the value limits. To go to a specific value, enter a value next to **[Go To]** within the brightness limits, then click **[Go To]**. If the value entered is outside of the range, you will be notified and required to reenter your selection.  

The **[Broadband]** and **[Narrowband]** buttons, when clicked, will move the brightness value to the predefined values that were saved when the **[Set BB]** and **[Set NB]** buttons have been clicked. To set the values for each button, go to the level you would like, and click the appropriate button.

> ⚠️ **NOTE:** If `LIGHT_INSTALLED` is commented out in the firmware, when you initially connect to the microcontroller, the  `----- Lighting Control -----` section will become not visible. If you would like to use this feature you must uncomment and reupload the firmware. 

---

<div align="center">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="ASCOM-Integration">ASCOM Integration</a> | <b>Next:</b> <a href="INDI-Integration">INDI Integration</a>
</div>

---