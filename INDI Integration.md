# INDI Integration
<a name="top"></a>

This section provides the instructions how to setup and use INDI options.

---

The INDI platform is supported and provides a similar interface. The driver is organized into three tabs: Main Control, Connection, and Options.

## Main Control Tab

<figure>
    <img src="./images/indi/dlc_main_control.jpg?v_DATE" alt="DLC Main Menu View in INDI"/>
</figure>

The Main Control tab provides access to the primary functions. Here, you can control the cover using the **[Open]**, **[Close]**, and **[Halt]** buttons, and control the light panel with the **[On]** and **[Off]** buttons. You can monitor the cover's current position and, if halted, resume movement in the desired direction. For the light panel, you can monitor its current state and brightness level. Brightness can be adjusted using a slider, by entering a numerical value and clicking **[Set]**, or incrementally with the **[-]** and **[+]** buttons. Additionally, you can save and recall two brightness values for broadband and narrowband calibration. The light panel automatically turns off when the cover is opened, unless the "Disable light when cover is open" option is unchecked, in which case the light can remain on. If the "AutoOn" option is enabled in the Options menu, the light will automatically turn on to the last set brightness value after the cover closes.

> ⚠️ **NOTE:** The availability of these features is dependent on the microcontroller firmware configuration. Refer to the user manual for further details.

## Connection Tab:

<figure>
    <img src="./images/indi/dlc_connection.jpg?v_DATE" alt="DLC Connection Tab View in INDI"/>
</figure>

This tab allows you to manage and configure the connection settings for your device. The default serial port is `/dev/ttyUSB0`, with a baud rate of 115200.

> ⚠️ **NOTE:** If you change the default port or baud rate, save your changes in the Options tab by clicking [Save] before attempting to **[Connect]**..

## Options Tab:

<figure>
    <img src="./images/indi/dlc_options.jpg?v_DATE" alt="DLC Options Tab View in INDI"/>
</figure>

This tab allows you to configure various settings and preferences for your setup, including AutoOn and other behaviors related to the cover and light panel. After connecting to the DLC, you can set the Stabilize Time (the duration before the light reports readiness after activation or value changes), enable Auto On (automatic light activation upon cover closure), and enable Disable Light (preventing the light from turning on when the cover is open). Changes to these settings are automatically saved for the next session.

---

<div style="text-align: center;">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="ASCOM Integration">ASCOM Integration</a> | <b>Next:</b> <a href="Manual Operation">Manual Operation</a>
</div>

---