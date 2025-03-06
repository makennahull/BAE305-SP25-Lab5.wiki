# Laboratory Report for Lab 5 of BAE305 Spring 2025
# Lab 5– The Brain: Microcontrollers
* By: Makenna Hull and Leah Moylan
* Date Submitted: March 5, 2025

# Summary

The goal of this lab is to understand the basics of microcontrollers using an Arduino. The Arduino IDE software was used alongside the microcontroller to connect our code to the RedBoard controller. The Arduino was used to turn an LED on and off. The intensity of the LED was determined by a PWM, a comparing circuit, and a timer. 


# Materials

* Two resistors: 330Ω, 10kΩ
* RedBoard
* Photoresistor
* An LED
* A momentary button
* 10kΩ potentiomer

# Assembly Procedures
### Part 1 - Blinking an LED
1. We screwed the RedBoard into the sparkfun base and stuck the breadboard onto the sparkfun base.

2. We plugged the RedBoard into our computer and connected it to Arduino IDE by selecting Tools>Board>Arduino Uno and Tools>Port>COM# (with # being the port number the RedBoard was connected to).

3. We opened the blink program by selecting File>Examples>Basics>Blink.

4. We added a 330Ω resistor and an LED to the breadboard in series and connected them to ground and pin 13 of the RedBoard. (Make sure to connected the anode [longer leg] to power and the cathode [shorter leg] to ground). Picture of the setup is shown below.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/circuit1off.jpg">
</p>
<p align="center">
  <em>Figure 1. RedBoard & Breadboard Setup for Part 1</em>
</p>

5. We ran the blink program and checked that the LED was blinking.

6. We decreased the delay by changing the value in parentheses in lines 34 and 36 until the LED no longer appeared to be blinking.

### Part 2 - Controlling an LED with a potentiometer
1. We opened the Analog Read Serial program by selecting File>Examples>Basics>AnalogReadSerial.

2. We added a 10kΩ potentiometer to our circuit from part 1 and connected it to power, ground, and A0.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/circuit2.jpg">
</p>
<p align="center">
  <em>Figure 2. RedBoard & Breadboard Setup for Part 2</em>
</p>

3. We ran the program and opened the serial monitor to check that it was working.

4. We added the Part 1 - Blinking an LED code to this program and set the delay value to the value read from the potentiometer.

### Part 3 - Controlling an LED with a photoresistor
1. We removed the potentiometer from our Part 2 circuit and added a photoresistor in series with a 10kΩ resistor. The photoresistor was connected to power and A0. The resistor was connected to ground. We used the same code as Part 2.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/circuit3.jpg">
</p>
<p align="center">
  <em>Figure 3. RedBoard & Breadboard Setup for Part 3</em>
</p>

2. We put objects of varying opacity/brightness (laminated resistor chart, bottom of momentary button, finger, flashlight) in front of the photoresistor and recorded the values output in the serial monitor.

3. We added an if else statement to the code to turn on the LED only when the photoresistor was sensing a value less than 600.

### Part 4 - LED dimmer using PWM
1. We used the circuit from Part 2 except for we changed the LED from pin A0 to pin 6 which is able to read PWM signals.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/circuit4.jpg">
</p>
<p align="center">
  <em>Figure 4. RedBoard & Breadboard Setup for Part 4</em>
</p>

2. We used the code from Part 2 but added code to map the 0-1023 value of the potentiometer to a 0-255 value of the LED.

3. We connected the oscilloscope to the LED and recorded what happened to the LED signal and brightness when we turned the potentiometer.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/finalcircuit.jpg">
</p>
<p align="center">
  <em>Figure 5. Oscilloscope Connection for Part 4</em>
</p>


# Test Equipment
1. Computer running Arduino IDE
2. Oscilloscope Tektronix TS2012


# Test Procedures
Code for each section was taken from Arduino IDE Examples and modified to fit the requirements of this lab. Descriptions of each code section and changes made are detailed in the Results section of this report.

### Part 1
```c++

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```

Part 2
```c++	
// the setup routine runs once when you press reset:
void setup() {

  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {

  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);

  // print out the value you read:
  Serial.println(sensorValue);
  digitalWrite(LED_BUILTIN, HIGH);     // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                  // wait for a second
  digitalWrite(LED_BUILTIN, LOW);      // turn the LED off by making the voltage LOW
  delay(sensorValue);  
}
```

### Part 3
```c++
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(sensorValue);  
  if(sensorValue<600){
//run if true
digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
}
else{
//run if false
 digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
}
}
```

### Part 4
```c++
// the setup routine runs once when you press reset:
  void setup() {
    // initialize serial communication at 9600 bits per second:
    Serial.begin(9600);
  }
  
  // the loop routine runs over and over again forever:
  void loop() {
    // read the input on analog pin 0:
    int sensorValue = analogRead(A0);
    // print out the value you read:
    Serial.println(sensorValue);
    int mappedValue = map(sensorValue, 0, 1023, 0, 255);
    analogWrite(6, mappedValue);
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

## Code
•	Description of the Arduino program's main sections (declarations, setup, & loop) and what each section does.
•	Provide code snippets showing the program modifications you performed. Describe how these modifications worked. If the modifications affected the circuits, include updated schematics.

### Part 1
Code Sections:
- Setup: Initializes the LED as an output.
- Loop: Turns the LED on, pauses, turns the LED off, pauses. Runs forever.

Changes Made:
Blink plus
- None

### Part 2
Code Sections:
- Setup: Initializes serial communication at 9600 bits per second.
- Loop: Reads the input of the potentiometer at A0, turns on the LED, pauses for the length of the input of the potentiometer, turns off the LED, pauses for the length of the input of the potentiometer. Runs forever.

Changes Made:
AnalogReadSerial plus
- Added "digitalWrite" commands to turn on and off the LED.
- Changed the argument of "delay" from "1" to "sensorValue" to read value from potentiometer.

### Part 3
Code Sections:
- Setup: Initializes serial communication at 9600 bits per second.
- Loop: Reads the input of the photoresistor at A0, turns on the LED if the photoresistor reads less than 600, else keeps the LED off. Runs forever.

Changes Made:
AnalogReadSerial plus
- Added if else statement.
- Changed argument of "delay" from "1" to "sensorValue" to read value from photoresistor.

### Part 4
Code Sections:
- Setup: Initializes serial communication at 9600 bits per second.
- Loop: Reads the input of the photoresistor at A0, turns on the LED if the photoresistor reads less than 600, else keeps the LED off. Runs forever.

Changes Made:
AnalogReadSerial plus
- Added a mappedValue variable to change sensorValue of photoresistor from a 0-1023 value to a 0-255 value readable by the LED.
- Used analogWrite to write the mappedValue to the LED.

## Oscope Images for Part 4
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/oscope.jpg">
</p>
<p align="center">
  <em>Figure 6. Oscilloscope Results for Part 4</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab5/blob/main/oscope2.jpg">
</p>
<p align="center">
  <em>Figure 7. Additional Oscilloscope Results for Part 4</em>
</p>

# Discussion

By decreasing the delay in the code, the LED will stay illuminated even though it is still blinking. To accomplish this, we set the delay for both sections of the code to 10. This phenomenon, where the human eye maintains the impression of light even after removing the light source, is known as the persistence of vision. The persistence of vision plays a significant role in films to give the impression of motion. In movies, there are 35 frames per second. 


There are quite a few differences between analog and digital signals. One of the main differences is that analog signals are continuous, while digital signals are discrete. Analog signals represent an infinite number of values. Most real-world measures are analog, such as temperature, time, length, color, and brightness. Digital signals can represent two states: on and off, usually represented by a 0 or a 1. As you move the potentiometer to control the LED, the serial monitor refresh rate changes. When the potentiometer value is higher, the serial monitor refresh takes longer, as does the blinking of the LED. Similarly, when the potentiometer value is lower, the refresh takes less time, and the light flickers faster. 

Blocking the light from the photoresistor does not immediately result in the LED turning off. This is because there is a delay of SensorValue between the on and off of the LED after covering and uncovering.  

Once the oscilloscope is connected to the LED, you can observe what happens to the signal and LED brightness when the potentiometer is turned. The frequency on the oscilloscope is constant, the pulse width is the only thing that changes. When the potentiometer value increases, the pulse width, LED brightness, and sensor value all increase. As the potentiometer values decreased. the pulse width, sensor value, and LED brightness all decrease. 

# Conclusion
In summary, we used an Arduino to become familiar with microcontrollers. We used Arduinoi IDE software to connect our code to the Redboard. This allowed us to use the microcontroller to turn an LED on and off. Controlling this LED was done via a timer, a comparing circuit, and a PWM. We found that as the potentiometer value increased, the LED brightness, sensor value, and pulse width increased as well. When the potentiometer value decreased, the sensor value, pulse width, and LED brightness all decreased. The lab manual mentions that a momentary button was needed, but that can be omitted from the manual for future labs. We also would have liked to have pictures of each of the materials in the lab manual so we could select the right materials from the SparkFun Inventor's kit. 