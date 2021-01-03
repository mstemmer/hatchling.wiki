## Overview
The idea of the software was to keep it as modular as possible for future extensions and keep it as basic as possible, since it is an ongoing Python learning project.  
For this reason I decided to spawn distinct processes:  
1. The Controller (controller.py); only dedicated to measure Temperature & Humidity, adjusting the heater with a software PID controller to the set points and adjusting the status LEDs and buzzer.
2. The Brood Lord (brood_lord.py); reads the incubation program and schedules the set point changes; it also schedules the egg turning
3. The Output (output.py); collects all the data from the controller via a process queue and writes it into a csv file.
<br/><br/>
I also wanted to be able to resume the incubation program, in case the incubator has to be switched off in between or some problems arise. Therefore the `--init` flag writes the start time into time_init.json. When the flag is not used, the program resumes from that time point.


## PID control
This was probably the most tricky part. It took me quite long the implement the PID controller, because I didn't just want to buy a hardware solution. I tried a few different packages, but then found [simple-pid](https://github.com/m-lundberg/simple-pid). It works nicely and comes with great options. Check out their [page](https://github.com/m-lundberg/simple-pid)!

### PID Tuning
This is the actual difficult and bit annoying part. I had no idea how a PID actually works and what values I need for my box, but then stumbled over Emile's Home Brewing Project. He has great documentation and the idea is not too far away from what I was building. So have a look at that [page](http://www.vandelogt.nl/uk_regelen_pid.php)!

To start off, you should start warming up the incubator without any PID control and just let it settle (no more heating up due to cooling from outside). This can take a while depending on your system. Since my heater is actually too powerful, I let it run at 25% power. It then settles at around 40°C. You find a little python script under docs/ to help you with calculating the PID values from your data. These values worked pretty well for me, but these are for sure very system related. Still, there is room of improvement. E.g: the temperature fluctuates around the set point by +-0.2°C. I think that's pretty good, but bothers me that it is not perfect...However this might also be coupled to the relatively slow sensor reading (1Hz). The PID controller would work much better with a higher sampling rate. Using faster temperature sensors could do the trick in the future.

## Status LEDs
The LEDs and buzzer are controlled via a 74HC595 shift register. The update of the shift register uses a decimal system, which encodes the different modes. Find the encoding table under the docs/ and [here](https://github.com/mstemmer/hatchling/blob/main/docs/LED_config.tsv).

