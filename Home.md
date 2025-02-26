
# Lab Report 3: Transistors as Switches

* Benjamin Lin
* Avis Chen

  03/05/2025

# Lab Summary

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
    * A momentary button
    * Resistors: 10 kΩ

## Part 1: 


### Step 1) 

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

### Step 2) 


![]()

_Figure 1:_



### Step 3) 

### Step 4) 



## Part 2: 

### Step 1) 

### Step 2)

### Step 3) 


### Step 4)


# Results: 

## Section 1: 

### Resistor Values
_Table 1. Real Values of the Resistors as Measured with DMM_
| Resistor Nominal Value (Ω) | Measured Value (Ω) | In tolerance? (+-5%) |
| :-----: | :-----: | :-----: |
| 330 | 325.2 | Y |
| 10,000 | 10,050 | Y |

### Part 1

In the initial setup of the lab, we used the blink code from Arduino IDE listed in the methods section. Then, we adjusted the code manually to make less delay between blinks. We continued to lower this code until our delay value was Xms. The shortest delay code we used is copied below.

```c++
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(12);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(12);                       // wait for a second
```

# Discussion: 
## Discussion Question 1:
**Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.

    a. What is the value of your delay now?

    b. What field may this “persistence of vision” play a greater role in?

    c. Discuss this further in your lab report.**

## **Discussion Question 2:
    a. What is the difference between an analog and a digital signal?
    b. In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?
    c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**
    
    
## **Discussion Question 3: Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?**



## **Discussion Question 4: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.**


# Conclusion: 
