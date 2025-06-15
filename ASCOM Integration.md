# ASCOM Integration
<a name="top"></a>

This section provides the instructions how to setup ASCOM options.

---

The ASCOM driver passes Conformance testing and implements all features, provided your automation program supports the iCoverCalibrator driver and you’re using at least ASCOM v6.5.

> ⚠️ **NOTE:** Not all features may work.  This will depend on the program you're using.  If a feature is not support and you would like to have it include.  Please ask the developer of you automation program to research or reach out for assistance implementing.

## DarkLight Initial Setup Menu

<figure>
    <img src="./images/ascom/dlc_setup_menu.png?v_DATE" alt="DLC Initial Setup Menu View"/>
</figure>

To begin, click **[Choose]** to open the DarkLight Setup menu and select the DarkLight Cover/Calibrator.  Select **[Properties]**, then from the Setup menu, you must at least select the correct COM port associated with Arduino Nano and click **[OK]**.  Other options to adjust are Baud Rate, Trace ON, Delay Start, Stabilize Light, Auto ON, Disable Light, Auto Heat, and Heat On at Close. 
-	**Baud Rate:** Set the serial baud rate.  The default value is 115200, but make sure to set the same value if you adjust it in the firmware.
-	**Trace ON:** When enabled, a debugging log of the driver is created.
-	**Delay Start:** Delays the initial microcontroller connection by 2 to 10 seconds.
-	**Stabilize Light:** Adds a 2 to 10 second delay after light activation or brightness change before reporting the light as stable.
-	**Auto ON at CLOSE:** Enables automatic light activation when the cover is closed.
-	**Disable light while OPEN:** Disables light activation when the cover is open.
-	**Auto Heat (always ON):** Enables continuous heating as needed.
-	**Heat ON at CLOSE:** Enables heater activation when the cover closes, for the duration defined by 'heaterShutoff' in the firmware (default: one hour).

## Operating the DLC

This is up to the automation software you are using.

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Windows Application">Windows Application</a> | <b>Next:</b> <a href="INDI Integration">INDI Integration</a>
</div>

---