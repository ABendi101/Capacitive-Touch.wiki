## Overview:

In this project I interfaced a TTP223B capacitive touch chip with an Arduino Uno R3. I will be explaining the different areas of the journey in completing this project. As a quick overview, these are the main things I'll be talking about purpose, applications, construction of the System, and conclusion.

## Purpose. 

The general purpose of this project was to learn about how a specific type of capacitive touch chip worked. This way I could share the knoledge with my class who can then go on to use the chip with a little idea of what it does and it's uses. Other projects may incorperate the use of this device and therefore makes the purpose important.

## Applications:

The applications of the capacitive touch sensor are endless since it essentially works like a button. Reasons this outperforms other types of buttons is due to it's stability. For example, capacitive touch sensors dont need to be debounced. This is great because you don't need to worry about adding more code to debug bouncing. Furthermore, you don't have to worry about button mashing breaking the circuit or button. With normal buttons quick agressive pressing of the button can cause damage to the circuit due to the mechanical movement of the button, for capacitive touc sensors there is no mechanical movement to you mitigate this risk.

## Construction:

The set up of the wiring system is fairly straight forward. This is due to the fact that the TTP223B is an extremely easy chip to use. It only needed a 5v power source, a ground wire and then the signal wire to an input on the Arduino Uno.
![https://images.squarespace-cdn.com/content/v1/59b037304c0dbfb092fbe894/1537568778093-6EUD9J1R9FBR5UJDBLIP/arduino_capacitive_touch_wiring.png](https://images.squarespace-cdn.com/content/v1/59b037304c0dbfb092fbe894/1537568778093-6EUD9J1R9FBR5UJDBLIP/arduino_capacitive_touch_wiring.png)

As you can see the building of the coponents is fairly straight forward. The code is also fairly easy to understand.

The main() function constantly calls the button() function. This function just check the sensor's output. If the sensor is HIGH then there io someone touching the sensor. From here the main() function will call the Light() function. This function will activate or deactivate the LED light depending on the input it is given.


## Demo:

This link shows you what is to be expected from this set up with the code: https://youtube.com/shorts/AVN8_Hl2YfY
