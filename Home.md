# Lab 5 - Microcontrollers

# By: Olivia Lohre and Chrissy Witt
# Summary
The goal of this lab is to explore and get to the functions associated with Arduino. Throughout the course of this lab, a variety of tasks are asked that will demonstrate coding and circuit building applications. The outcome of each task resulted in a functional board with the ability to either provide a set of output voltages or a physical demonstration shown by a LED.

# Materials
- Potentiometer (10k ohm)
- Arduino board
- Breadboard
- Op amp
- LED
- 220 ohm resistor
- 10k ohm resistor
- Circuit wires

# Assembly Procedures
### Blink
1) Using the breadboard and arduino, connect the negative (shorter) side of the LED to the GND and the positive (longer) side to the breadboard. 
2) Connect the 220 ohm resistor between the positive side of the LED and digital pin number 13. 

![lab5-blinkboard](https://user-images.githubusercontent.com/46691734/53383691-80a06500-3946-11e9-9a7b-1f377d9fd1cf.jpg)

### Analog Read Serial
1) Using the breadboard, connect the potentiomenter.
2) Run wires from the three pins on the potentiometer to the following pins on the arduino: 5V, A0 and GND.

![lab5-analogreadserialboard](https://user-images.githubusercontent.com/46691734/53383783-c2311000-3946-11e9-9c10-ce9dae4ba025.jpg)

### Analog Read Serial Modifications
#### Reading Volts
1) The same circuit will be used as the previous step.

![lab5-analogreadserialboard1](https://user-images.githubusercontent.com/46691734/53383887-0b815f80-3947-11e9-9e1f-c86ab71e1554.jpg)

#### Reading Pins A0 and A1
1) For this step, use two potentiometers and place them in parallel, connecting one to A0 and the other to A1.

![lab5-analogreadserialboard2](https://user-images.githubusercontent.com/46691734/53383948-42f00c00-3947-11e9-84b7-b12d6f6f45e8.jpg)⋅⋅

![lab5-analoginoutserial3](https://user-images.githubusercontent.com/46691734/53383950-45eafc80-3947-11e9-89ef-a0683e44ab25.jpg)

### Digital Read Serial
1) Connect a push button to pin D2 on the arduino and have the two prongs leading to a resistor and extra wire leading to 5V. The other end of the resistor should be connected to ground.

![lab5-digitalreadserialboard](https://user-images.githubusercontent.com/46691734/53384082-b2fe9200-3947-11e9-9e75-4221e3f06855.jpg)

### Digital Read Serial LED
1) Use the same circuit as the previous task except add a LED between the extra wire and ground while connecting the negative side to pin D13.

![lab5-digitalreadserialboardled](https://user-images.githubusercontent.com/46691734/53384108-c6116200-3947-11e9-8c69-4e3d3aded077.jpg)

### Analog In-Out Serial
1) This circuit includes both the potentiometer and the LED. The potentiometer pins are connected to the 5V, A0 and GND respectively. 
2) The resistor is then connected to the GND on the negative side and the 220 ohm resistor on the positive side. 
3) The resistor is then connected to the D9 pin on the arduino.

![lab5-analoginoutserialboard](https://user-images.githubusercontent.com/46691734/53384118-cf023380-3947-11e9-846e-beea50c86b47.jpg)

# Test Equipment
- Computer for Arduino code

# Test Procedures
### Blink
1) Run the following code in arduino. We opened the Blink program and downloaded it to the Arduino. When ran, this prompted the LED light to begin blinking. The two sections of this program were setup and loop. Setup initialized the variables, while loop created the endless cycle that cause the LED to flash on and off every other second.<img width="260" alt="lab5-blink2" src="https://user-images.githubusercontent.com/46691734/53383086-5e0d4c80-3944-11e9-8d7c-717768b1f2bc.PNG">

### Analog Read Serial
1) Run the following code in arduino. For this program, we had to add a potentiometer into our circuit. We began turning the switch on the potentiometer to adjust the resistance produced. <img width="444" alt="lab5-analogreadserial" src="https://user-images.githubusercontent.com/46691734/53383159-9b71da00-3944-11e9-9005-a99cad09562b.PNG">

### Analog Read Serial Modifications

#### Reading Volts

#### Reading Pins A0 and A1
Afterwards we edited the code so that it would be reading from A1 instead of A0, and then eventually reading from both. We achieved this by looking up code and how to manipulate it.
### Digital Read Serial
1) Run the following code in arduino. For this program, we got some control over the communication between our Arduino and the USB (computer). Our Arduino read a "0" when the attached button was pushed and "1" when it was not. Once read, it reported the information back to our computer as a decimal.

<img width="313" alt="lab5-digitalreadserial" src="https://user-images.githubusercontent.com/46691734/53382394-26050a00-3942-11e9-8cf7-8518830fddc3.PNG">

### Digital Read Serial LED
1) Run the following code in arduino. For this step, we added the LED back into our circuit. This time, we modified our code so it would read input from the Arduino where the LED was entered. Our LED light was then controlled by pushing the button.

<img width="364" alt="lab5-digitalreadserialled3" src="https://user-images.githubusercontent.com/46691734/53382661-0c17f700-3943-11e9-9362-fec4076ce3ba.PNG">⋅⋅

<img width="317" alt="lab5-digitalreadserialled2" src="https://user-images.githubusercontent.com/46691734/53382553-b17e9b00-3942-11e9-9a0c-b3b8ccb995dd.PNG">

### Analog In-Out Serial
1) Run the following code in arduino. For this last experiment, we observed the affect that turning the potentiometer switch had on the brightness of the LED light.

<img width="618" alt="lab5-analoginoutserial1" src="https://user-images.githubusercontent.com/46691734/53382940-e17a6e00-3943-11e9-813d-65d79242a361.PNG">⋅⋅

<img width="391" alt="lab5-analoginoutserial2" src="https://user-images.githubusercontent.com/46691734/53382971-0242c380-3944-11e9-9fe9-43b426e32658.PNG">

# Test Results
The result of each circuit is described above in the 'Test Procedure' section as each circuit did what it was intended to do. With the two circuits requiring output voltages, the numbers are shown in the provided pictures.
 
# Discussion
In the Arduino programs, there are different sections in each program. One section includes the declarations, which is a way of naming and storing values to be used later in the program. The setup of the program initializes the different variables so they can be used to receive output. The loop section tests a condition to see if the condition is true or not and then makes a decision on what to do next from there depending on the requirements of the program.
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?