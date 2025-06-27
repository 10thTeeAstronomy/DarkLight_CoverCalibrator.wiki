# Firmware Setup
<a name="top"></a>

This section covers the 10 user-adjustable sections, identified by the (UA) prefix. These sections contain settings for the COVER, LIGHT, DEW HEATER, and MANUAL CONTROL features, which may require user configuration.

---

## Required Libraries

Depending on the features selected for your DLC, several libraries may be required to successfully compile and upload the firmware. Place the library folders in your designated Arduino libraries folder, typically located at `C:\Users\{username}\Documents\Arduino\libraries\`.

## Enabling Options

```Arduino
//----- (UA) USER-ADJUSTABLE OPTIONS ------
#define COVER_INSTALLED //uncomment if installed
#define LIGHT_INSTALLED //uncomment if installed
#define HEATER_INSTALLED //uncomment if installed
#define ENABLE_SERIAL_CONTROL //uncomment to use serial interface
#define ENABLE_MANUAL_CONTROL //uncomment to use physical buttons
#define ENABLE_SAVING_TO_MEMORY //uncomment to save current states
#define SHOW_HEARTBEAT //for debugging purposes only. to show loop is active, uncomment to flash builtin led
const unsigned int serialSpeed = 115200; //values are: (9600, 19200, 38400, 57600, (default 115200), 230400)
```

The Cover, Light, Serial, and Memory Saving features are enabled by default. To customize the firmware, enable or disable features by uncommenting or commenting out the corresponding lines of code. Enabled features will be included in the firmware during compilation. Commenting out unused features removes their code, resulting in optimized memory usage and faster compilation and processing.

## ⚙️ Cover (Servo) Configuration <a name="cover_configuration"></a>

```Arduino
//----- (UA) (COVER) -----
const unsigned long timeToMoveCover = 5000;  //(ms) time it takes to move between open/close positions
(set between 1000(fast)-10000(slow) ms, recommend (5000 ms))
```

Enter a value in milliseconds (ms) to set the time to move the cover between the open and close position.

> ⚠️ **NOTE:** If using a movement style other than linear, refer to SELECTING A MOVEMENT. 

```Arduino
//----- (UA) (COVER) PRIMARY SERVO PARAMETERS -----
const unsigned int primaryServoMinPulseWidth = 500; //refer to servo manufacture for usec pulses and set accordingly
const unsigned int primaryServoMaxPulseWidth = 2500; //refer to servo manufacture for usec pulses and set accordingly
const int primaryServoOpenCoverAngle = 0; //position angle servo opens to, value between (0-180), 
const int primaryServoCloseCoverAngle = 180; //position angle servo closes to, value between (0-180), 

//----- (UA) (COVER) SECONDARY SERVO PARAMETERS -----
//#define SECONDARY_SERVO_INSTALLED //uncomment if also using servo on pin 10
const unsigned int secondaryServoMinPulseWidth = 500; //refer to servo manufacture for usec pulses and set accordingly
const unsigned int secondaryServoMaxPulseWidth = 2500; //refer to servo manufacture for usec pulses and set accordingly
const int secondaryServoOpenCoverAngle = 0; //position angle servo opens to, value between (0-180),
const int secondaryServoCloseCoverAngle = 180; //position angle servo closes to, value between (0-180),
```

The DLC supports multiple servo and can be built using the same power and signal line provided both servos will open and close to the same angles.  However, if you need to operate multiple servos with different angles, you can utilize the secondary servo option by uncommenting #define SECONDARY_SERVO_INSTALLED and setting it up with different values.  

> ⚠️ **NOTE:** When using a 270-degree servo, the ‘OpenCoverAngle’ and ‘CloseCoverAngle’ will not be greater than 180.

### Selecting a Movement

```Arduino
//----- (UA) (COVER) SELECT A MOVEMENT -----
//----- UNCOMMENT ONLY ONE OPTION, SEE MANUAL FOR DETAILS -----
#define USE_LINEAR
//#define USE_CIRCULAR
//#define USE_CUBIC
//#define USE_EXPO
//#define USE_QUAD
//#define USE_QUART
//#define USE_QUINT
//#define USE_SINE
```

The DLC offers a total of eight (8) options for controlling the movment style between opening and closing of the cover. In addition a linear option, which moves the servo in even increments based on the ‘timeToMoveCover’ variable, you can now choose from several easing functions: Circular, Cubic, Exponential, Quadratic, Quartic, Quintic, and Sine. These easing functions provide a gradual start and finish by easing in and out.

<figure>
    <img src="./images/easing_options.jpg?v_DATE" alt="Easing Options Visualization"/>
</figure>

-	**Circ:** An easing function based on a circular curve, similar to EaseInOutSine, but following the arc of a circle. It starts slowly, accelerates through the middle, and then decelerates towards the end.
-	**Cubic:** An easing function based on a cubic (third-degree polynomial) curve, providing a more pronounced acceleration or deceleration compared to linear motion.
-	**Expo:** An easing function based on an exponential curve, which starts very slowly, accelerates sharply in the middle, and then slows down rapidly towards the end.
-	**Quad:** An easing function based on a quadratic (second-degree polynomial) curve, providing moderate acceleration or deceleration compared to linear motion, offering smoother transitions.
-	**Quart:** An easing function based on a quartic (fourth-degree polynomial) curve, providing a more pronounced acceleration or deceleration compared to quadratic easing functions.
-	**Quint:** An easing function based on a quintic (fifth-degree polynomial) curve, offering a more distinct acceleration or deceleration effect compared to cubic or quadratic easing functions.
-	**Sine:** A smooth easing function that starts slowly, accelerates through the middle, and then slows down towards the end, following a sine wave curve.

> ⚠️ **NOTE:** When using any of the easing options, if the cover is halted and resumed with less than 50% of the total movement remaining, the final motion will complete using a linear approach.  

## 💡 Light Configuration

```Arduino
//----- (UA) (LIGHT) -----
byte maxBrightness = 255; //choose one of the following max number of steps: (max # of levels:steps between each value)
bool autoON = false; //adjust only if using manual-only mode. if true turns panel on after closing from open position.
```

While there are 255 'levels' of brightness, due to the servos connected to pins 9 and 10, the DLC, on a Nano, is unable to support 16-bit PWM, resulting in non-linear brightness level changes. Therefore, adjusting brightness in increments of one results in minimal or no visible change, although it is still an option and the default. To overcome the non-linear brightness, the steps can be condensed. There are 6 options for maxBrightness: 1:255, 5:51, 17:15, 51:5, 85:3, or 255:1. Setting maxBrightness to 1 means the light will be exclusively on or off. Each option represents the number of brightness steps and the corresponding increment value. For example, with the 17:15 option, 17 represents full brightness. It will still report a value of 255, but there will be only 17 steps, with the light intensity being adjusted in increments of 15.

## 🌡 Heater Configuration

The August-Roche-Magnus formula is an empirical equation used to calculate the dew point based on temperature and relative humidity. It is given as:

$$T_d=\frac{b*a (T,RH)}{a-a(T,RH)}$$

Where $T_d$ is the dew point in °C, T is the air temperature in °C, RH is the relative humidity (as a percentage), and $α(T,RH) = \frac{aT}{b+T} + ln(RH/100)$. The constants $a$ and $b$ vary slightly depending on the application but are typically around 17.62 and 243.12, respectively. Compared to simpler linear approximations, this formula provides higher accuracy, especially for a broad range of temperatures. More complex models, such as the Clausius-Clapeyron equation, are theoretically more rigorous but computationally heavier, making the August-Roche-Magnus formula a widely used balance between accuracy and efficiency.

```Arduino
//----- (UA) (HEATER) -----
const unsigned long heaterShutoff = 3600000; //(ms) max time for manual heating (3600000 = one hour)
const float deltaPoint = 5.0;  //(degrees) target temperature difference above ambient temp for dew control
```

You can adjust the total length the heater will stay on in manual mode and the delta point over the calculated dew point.

```Arduino
//----- (UA) (HEATER) NUMBER OF HEATING MODULES -----
//----- UNCOMMENT UP TO TWO (2) HEATERS, SEE MANUAL FOR DETAILS -----
#define HEATER_ONE_INSTALLED
#define HEATER_TWO_INSTALLED
```

> ⚠️ **NOTE:** Uncomment one or two lines, depending on the number of heaters used.  For example, if you plan to use two heaters, uncomment 

```Arduino
//----- (UA) (HEATER) TEMPERATURE & HUMIDTY SENSOR -----
//----- UNCOMMENT ONLY ONE OPTION, SEE MANUAL FOR DETAILS -----
#define ENABLE_BME280
#define ENABLE_DHT22
```

As mentioned previously under Environment Sensor Choices, there are two options to monitor the humidity and ambient temperature, used to calculate the dew point.  Uncomment only one of the two available options.  

> ⚠️ **NOTE:** If at any point, a sensor is not detected, the system will immedialtey deactivate any heating and will report as a “Unknown” state while attempting to recover.  However, after a certain amount of time, if unable to recover and read the sensor(s), the system reports “Error” and at that point, the heater will remain turned off and become inoperable until you resolve the connection or equipment failure.

## 🎛️ Manual Mode Configuration

```Arduino
//----- (UA) (BUTTONS) -----
unsigned long debounceDelay = 150; //(ms) debounce time for the buttons *may need adjusting
```

No configuration should be nessessary, however smalls tweaks depending on the button may be required.  
A debounce delay has been added to prevent unintended multiple detections of a single button press. While no adjustments should be necessary, variations in button quality and electrical noise may require fine-tuning this delay when using physical buttons to control the servo and/or light panel.

## ⬆️ Uploading the Firmware

After you’ve configured everything:

1. Click the ✅ **Verify** button to compile the sketch.
2. Click the → **Upload** button to flash it to your board.
3. Open the **Serial Monitor** (set to 115200 baud) and type `<V>` and press enter to confirm the firmware is running.
4. You should receive a response of `<version #>`.

🧪 *Troubleshooting Tip:* If nothing appears in the Serial Monitor, recheck the serial baud rate.  Also, don't forget to set the same baud rate in the DarkLight Setup menu or in INDI to communicate with the controller.

---

<div align="center">

[Back to Top](#top)

</div>

<div align="center">
  <b>Previous:</b> <a href="Assembly Instructions">Assembly Instructions</a> | <b>Next:</b> <a href="Windows Application">Windows Application</a>
</div>

---