# Lab Report 5: Microcontrollers

* Benjamin Lin
* Avis Chen

  03/05/2025

# Lab Summary

This lab experiments with fundamental concepts in microcontroller programming and circuit design. We focused on understanding digital and analog signals, coding in C++, and integrating hardware components to produce controllable LED light outputs. We began the lab by making a simple blinking LED, moved on to control the blinking speed with a potentiometer, then a photoresistor, and ended by controlling the intensity with a potentiometer. During each section, we directly applied core concepts like refresh rate, signal limitations, and instrumental analysis to relate the theory of our work to observable outcomes. The knowledge gained through this lab will be useful in future experiments to develop more complex systems and improve our coding proficiency.

# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

* A 330Ω resistor
* An oscilloscope
* A Computer running Arduino IDE
* SparkFun Inventor’s kit including:
    * RedBoard
    * Photoresistor
    * An LED
    * A 10 kΩ potentiometers
    * Resistors: 10 kΩ

**Note:** all final codes will be uploaded under [https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/main/](https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/main/)

## Part 1: Blink LED

### Step 1) Build the circuit

Our circuit is a simple linear circuit going from a digital pin -> 330 ohm resistor -> LED -> Ground. This follows the schematic provided.

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/0eb534beeecd5d1ba92d85b96afb013b3313da20/Circuit%201.png width=75%>
</p>

_Image 1: Part 1 circuit diagram with Arduino controlled LED._

### Step 2) Write code

For our initial part, we will utilize several base codes from ArduinoIDE to control an LED and read analog pinouts.

The circuit is controlled with the following code.

```c++

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
### Step 3) Alter delay

During this step, try altering the delay values to the highest value where LED blinking is not observed. This helps represent the maximum time required for the human eye to "refresh."

## Part 2: Control LED with a Potentiometer

### Step 1) Potentiometer circuit

In this step we will add on to our circuit from Part 1 by introducing a potentiometer. This will allow us to further control the LED. Build the following circuit.

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/0eb534beeecd5d1ba92d85b96afb013b3313da20/Circuit%202.png width=75%>
</p>

_Image 2: Arduino controlled LED with potentiometer input._

### Step 2) Updated code

For this step, we will update the following code to our code from Step 1 to utilize the new analog pin and potentiometer introduced. The final code will be recorded in results section.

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
  delay(1);        // delay in between reads for stability
}
```
## Part 3: Control LED with a Photoresistor

### Step 1) Photoresistor circuit

In Part 3 we will swap the potentiometer from Part 2 with a Photoresistor in series with another resistor. We will then read the varying voltage with a voltage divider to analog pin. This will serve as our input for the system.

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/0eb534beeecd5d1ba92d85b96afb013b3313da20/Circuit%203.png width=75%>
</p>

_Image 3: Photoresistor controlled circuit._

### Step 2) Updated code

In addition to the circuit, the code from Part 2 was modified to toggle the LED on or off depending on the lighting conditions monitored by the photoresistor. If the photoresistor was in a dark environment (low voltage at pin 0, high resistance) the LED would be turned on. Otherwise, it would not be powered. See the code block below for the exact implementation.

```c++
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
  
  // Turns on the LED only when it is dark
  if (sensorValue < 750)
    digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  else
    digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
```

## Part 4: LED Dimmer Using PWM

### Step 1) Final Circuit

For our last section, we will use the same circuit from Part 2 **EXCEPT** we will switch the digital pin input from pin 13 to pin 6. This is to utilize the PWM feature of the pin which will allow LED dimming. 

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/39c247978f83e258e1f081851a40809e77ef32e9/Circuit%204.png width=75%>
</p>

_Image 4: Arduino controlled LED with potentiometer input and PWM output._

### Step 2) Final code

Since the range of possible pin readings (0-1023, 1 byte and 2 bits) was much larger than the range of valid PWM values (0-255, 1 byte), we scaled down the pin reading with a map to avoid overflow.

```c++
  // Illuminates the LED based on the (scaled) sensor input
  sensorValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(6, sensorValue);
```

# Results: 

## Equipment Precheck: 

_Table 1. Real Values of the Resistors as Measured with DMM_
| Resistor Nominal Value (Ω) | Measured Value (Ω) | In tolerance? (+-5%) |
| :-----: | :-----: | :-----: |
| 330 | 325.2 | Y |
| 10,000 | 10,050 | Y |

## Part 1: Blink LED

In the initial setup of the lab, we used the blink code from Arduino IDE listed in the methods section. Then, we adjusted the code manually to make less delay between blinks. We continued to lower this code until our delay value was 12ms. At this point, we were unable to tell if the LED was blinking or continuous because human eyes do not "refresh" images that quickly. Interestingly, looking at the LED through a phone camera displayed the LED blinking at a much slower frequency. The shortest delay code edited is copied below.

```c++
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(12);                       // wait for a moment
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(12);                       // wait for a moment
```

## Part 2: Control LED with a Potentiometer

In this part, we appended our analog serial read code into the original blinking code in a loop. This allowed us to change the blink speed by turning the potentiometer and adjusting the voltage divider reading.

```c++
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // 1ms delay in between reads for stability
  
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait
```

## Part 3: Control LED with a Photoresistor

For this section, the minimum analog value that we measured was 258, and the maximum was 930.

Using this, we constructed an if-else statement to only turn on the LED when the light was below a certain point. We set this value to be 750 so it would reliably trigger the LED on when photoresistor is obscured from the lights, but turn off when ambient light is sensed. For context, this sensitivity value would reliably activate the LED when the photosensor was shaded by an object 1 foot above it but not fully obscured on the sides. We also experimented with a value of 500 but it was unreliable. Under different lighting conditions, the range of values would differ and the threshold for dim light would need to be adjusted.

```c++
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
  
  // Turns on the LED only when it is dark
  if (sensorValue < 750)
    digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  else
    digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
```

## Part 4: LED Dimmer Using PWM

For this final section, we adapted a PWM to supply the LED with power and read the duty cycle and period with an oscilloscope. At a moderate light intensity, our period cycle was 1.02ms and our duty cycle was 40% with an "ON" time of 0.404ms or 404us.

```c++
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability

  // Illuminates the LED based on the (scaled) sensor input
  sensorValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(6, sensorValue);
```

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/abf56d8504133a639544aaa8770a3b9f0727e985/Period.jpg width=75%>
</p>

_Image 5: PWM Period Time._

<p align="center">
  <img src=https://github.com/AvisOfTheStars/BAE305-SP25-Lab5/blob/abf56d8504133a639544aaa8770a3b9f0727e985/Duty%20Cycle.jpg width=75%>
</p>

_Image 6: PWM Duty Cycle._

# Discussion: 
## Discussion Question 1:
**Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.**

### a. What is the value of your delay now?

The highest value of our delay where we could not notice the blinking was a value of 12. The delay function uses ms, so the lowest value is 12ms. Since there are two delays in each blink, the time per blink is 24ms. This works out to be approximately 42 blinks per second. $f = \frac{1000ms}{24\frac{ms}{blink}} = 41.67 \frac{blinks}{s}$

### b. What field may this “persistence of vision” play a greater role in?

"Persistence of vision" plays a significant role in fields related to entertainment. Cinema, light shows, and firework displays all take advantage of this phenomenon (think of how a performer can "write" or "draw" on the air using a sparkler or flashlight). Entertainment is not the only field that the persistence of vision is relevant for, however. Even fields like ballistics testing or automotive crash testing have to take persistence of vision into account. The only way to observe high speed impacts is to use a high speed camera that records at a higher framerate and fidelity than the human eye. To eliminate the effects of persistence of vision, these high speed cameras record at a speed hundreds of times faster than we can process. 

### c. Discuss this further in your lab report.

In our experiment, persistence of vision played a direct role in combining core concepts from **Discussion Questions 1a and 1b.** This was done through highlighting the limitations of human eye refresh rate with a quantifiable value. Through our experimentation, we observed that 42fps is the max refresh rate of our eyes, which is the same as 42hz. This means that a smooth visual experience for things like videos or games should be above 42fps to be difficult to notice. Additionally, we could create different effects by lowering the refresh rate of the LED to a perceivable value, introducing a discontinuous light cycle. This highlights how core concepts like persistence of vision can be directly applied to bench-top work such as small circuit system designs.

## Discussion Question 2:
### a. What is the difference between an analog and a digital signal?

An analog signal encapsulates an infinite range of values whereas a digital signal only communicates a binary state, on or off. The difference can be likened that digital represents the numbers zero and one whereas an analog signal is the space on the number line between zero and one inclusive. 

### b. In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?

Real life examples of measurements that would best be described by an analog signal include temperature, position, color, or anything else with fractional or continuous values. Digital signals are best used for anything that resembles a switch, either on or off. 

### c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?

As the length of each blink increases, the refresh rate of the program decreases. This is because the program is single-threaded, the program cannot progress to the next cycle of the loop until the current one finishes, which means waiting for a delay equal to the sensor value twice (LED on and LED off). Moving the potentiometer while the LED is currently blinking does not impact the refresh rate until the next cycle of the loop. When the potentiometer is set to a high resistance at the start of the loop, measured pin reads a low voltage, resulting in a quick cycle. Thus. lowering the the resistance of the potentiometer increases the cycle time, decreasing the refresh rate and vice versa.   
    
## Discussion Question 3: 

**Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?**

The LED responds to changes in lighting conditions effectively immediately. While there is a delay of at least 1 millisecond due to the structure of the loop, physical constraints of the circuit board/components, and computation time, we were not able to notice the delay. For the intents of human perception, the response was instant. 

## Discussion Question 4: 

**Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.**

Rotating the potentiometer changed the width of the signal on the oscilloscope and increased the brightness of the LED proportionally, with longer on times corresponding to a brighter LED. Our range for the PWM output was 255, meaning the duty cycle could be split into 256 steps (including 0) between 0-100%. 

# Conclusion: 

This lab explored key principles of circuit design and microcontroller programming, focusing on digital and analog signal processing, C++ coding, and integrating external components. We combined these components to create controllable LED systems and gained hands-on experience in signal processing, including analog input readings, PWM duty cycles, variable updates in looped code, and real-time LED control using sensors.

In programming, we worked with core functions such as setup(), loop(), and if-else statements, applying them to practical scenarios like LED refresh rates and potentiometer-controlled voltage dividers. We also analyzed PWM signals using an oscilloscope, observing how duty cycles influence LED brightness by averaging output voltages.

This experience provides a foundation for developing more complex microcontroller-based systems with greater interactivity. Overall, the lab strengthened our understanding of microcontroller interfaces, sensor integration, PWM control, and signal analysis, preparing us for future embedded system applications.