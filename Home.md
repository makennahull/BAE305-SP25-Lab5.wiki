# Laboratory Report for Lab 5 of BAE305 Spring 2025
# Lab 5– The Brain: Microcontrollers
* By: Makenna Hull and Leah Moylan
* Date Submitted: March __, 2025

# Summary
Lab goal; summary of work performed; summary of outcome

The goal of this lab is to understand the basics of microcontrollers using an Arduino. The Arduino IDE software was used alongside the microcontroller to connect our code to the RedBoard controller. The Arduino was used to turn an LED on and off. The intensity of the LED was determined by a PWM, a comparing circuit, and a timer. 


# Materials

* Two resistors: 330Ω, 10kΩ
* RedBoard
* Photoresistor
* An LED
* A momentary button
* 10kΩ potentiomer

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.
![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg)
Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
  <img src=https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg width=50%>
</p>

# Test Equipment
1. Computer running Arduino IDE
2. Oscilloscope Tektronix TS2012


# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.
If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    
    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();
        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```

# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.
**Table 1: Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|
|330|326|
|15|15.1|

**Table 2: Analog Values from Objects Blocking Light to Photoresistor**
|Item|Measured Value|
|----------|----------|
|Room|962|
|Resistor Chart|690|
|Finger|814||Bottom of Momentary Button|450|
|Phone Flashlight|1015|

# Discussion

By decreasing the delay in the code, the LED will stay illuminated even though it is still blinking. To accomplish this, we set the delay for both sections of the code to 10. This phenomenon, where the human eye maintains the impression of light even after removing the light source, is known as the persistence of vision. The persistence of vision plays a significant role in films to give the impression of motion. In movies, there are 35 frames per second. 


There are quite a few differences between analog and digital signals. One of the main differences is that analog signals are continuous, while digital signals are discrete. Analog signals represent an infinite number of values. Most real-world measures are analog, such as temperature, time, length, color, and brightness. Digital signals can represent two states: on and off, usually represented by a 0 or a 1. As you move the potentiometer to control the LED, the serial monitor refresh rate changes. When the potentiometer value is higher, the serial monitor refresh takes longer, as does the blinking of the LED. Similarly, when the potentiometer value is lower, the refresh takes less time, and the light flickers faster. 

Blocking the light from the photoresistor does not immediately result in the LED turning off. This is because there is a delay of SensorValue between the on and off of the LED after covering and uncovering.  

Once the oscilloscope is connected to the LED, you can observe what happens to the signal and LED brightness when the potentiometer is turned. The frequency on the oscilloscope is constant, the pulse width is the only thing that changes. When the potentiometer value increases, the pulse width, LED brightness, and sensor value all increase. As the potentiometer values decreased. the pulse width, sensor value, and LED brightness all decrease. 

# Conclusion
In summary, we used an Arduino to become familiar with microcontrollers. We used Arduinoi IDE software to connect our code to the Redboard. This allowed us to use the microcontroller to turn an LED on and off. Controlling this LED was done via a timer, a comparing circuit, and a PWM. We found that as the potentiometer value increased, the LED brightness, sensor value, and pulse width increased as well. When the potentiometer value decreased, the sensor value, pulse width, and LED brightness all decreased. The lab manual mentions that a momentary button was needed, but that can be omitted from the manual for future labs. We also would have liked to have pictures of each of the materials in the lab manual so we could select the right materials from the SparkFun Inventor's kit. 