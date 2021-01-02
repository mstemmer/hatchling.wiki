# Overview
Go to:  
[Housing](#Housing)  
[Circuit](#Circuit)  
<br/><br/><br/>
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_6.jpg" width = 640 hight = 480>
My goal was to have the circuit as tidy as possible in a little box. This is what I came up with! The 7x5cm circuit board contains everything I need. A shift register that regulates the status LEDs and the buzzer; the heating circuit, which is driven by a IRLZ34N MOSFET to regulate the heater via PWM and the DRV8825 stepper driver. I took care to have all the wires, which leave the box, insulated well protected. I created another connector in the front to attach the RaspberryPi and the sensors. Also the stepper motor is connected via the front panel. 

<br/><br/>

<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_4.jpg" width = 640 hight = 480>
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_5.jpg" width = 640 hight = 480>
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_3.jpg" width = 640 hight = 480>
<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Housing
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_2.jpg" width = 640 hight = 480>
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/controller_7.jpg" width = 640 hight = 480>
Luckily I had access to a laser cutter, which is just great to make beautiful  boxes out of wood. Wherever needed, I cut little vents to allow better cooling of the devices. The MOSFET can get a bit warmer, so it is attached to a heat sink and a 12V fan in the back. The warm air can then flow out at the top of the box. The other top vent is just above the stepper driver, which also can heat up a bit. But since it is not running all the time. No extra cooling is needed and a little heat sink is just fine. The side vent is where the alarm buzzer is located.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Circuit
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/circuit.png" width = 640 hight = 480>
<img align="right" src="https://github.com/mstemmer/hatchling/blob/main/docs/images/circuit_orig.jpg" width = 640 hight = 480>

In the beginning I had some problems with the MOSFET. It overheated quickly until I realized that with the relatively high load the gate voltage also needs to be higher than the 3V from the Raspberry to fully trigger the switching. Therefore I added an amplifier circuit in front to trigger the MOSFET with 5V instead (see also the datasheet for gate voltage). Then the MOSFET fully switched even under load, drastically reducing the heat production (much safer!!). The MOSFET can burn up, if not connected correctly. It still heats up a little bit. To keep it chilled, I added a heat sink and a little 12V fan in the back. Just to be on the safe side.


