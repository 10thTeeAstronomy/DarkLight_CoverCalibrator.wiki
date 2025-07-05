# ASCOM Integration
<a name="top"></a>

This section provides the instructions how to setup for usage with ASCOM.

The ASCOM driver passes Conformance testing and implements all features, provided your automation program supports the ICoverCalibratorV2 driver and you’re using at least ASCOM v7 or newer.

---

## DarkLight Initial Setup Menu

<figure>
    <img src="./images/ascom/dlc_setup_menu.png?v_DATE" alt="DLC Initial Setup Menu View"/>
</figure>

- **Comm Port:** Select the correct port.
-	**Baud Rate:** Set the serial baud rate.  The default value is 115200, but set to the same value, if you changed it, in the firmware.
-	**Trace ON:** When enabled, a debugging log of the driver is created.
-	**Delay Start:** Delays the initial connection to the microcontroller between 2 to 10 seconds.
-	**Stabilize Light:** Adds a 2 to 10 second delay after light activation or brightness change before reporting the light as stable.
-	**Auto ON at CLOSE:** Enables automatic light activation when the cover moves to the **CLOSED** position.
-	**Disable light while OPEN:** Disables light from being activated while the cover is **OPEN**.
-	**Auto Heat (always ON):** Enables continuous heating as needed.
-	**Heat ON at CLOSE:** Enables heater activation when the cover closes, for the duration defined by 'heaterShutoff' in the firmware (default: one hour).

## Operating the DLC

> ⚠️ **NOTE:** Not all features may work.  This will depend on the program you're using.  If a feature is not support and you would like to have it include.  Please ask the developer(s) of your automation program to implement, and if needed, reach out for assistance implementing.

---

<div align="center">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Firmware-Setup">Firmware Setup</a> | <b>Next:</b> <a href="Windows-Application">Windows Application</a>
</div>

---