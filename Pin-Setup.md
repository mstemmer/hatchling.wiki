The pins of the RaspberryPie are set to input by default. 

To find out your pin configuration run this command in the terminal:

`gpio readall`

In order to avoid annoying hardware issues at system boot,
set your used pins to output and adjust their default status.  
I set all my used pins to putput (op) and pulled them low (dl).
Only the latch pin of the LED/Buzzer driver I pulled high (dh).

You can adjust these as you wish, depending on your setup.  
*Note: The pin numbering here is in BCM format.*

To change the configuration, go to `/boot/config.txt`
and add these lines:  
`gpio=17,22,5,6,13,19,26,18,23,24,25,12,16,20,21=op,dl`  
`gpio=27=op,dh`