By default the RaspberryPie runs on python2. 

Check by just writing `python` into your command line.  

Hatchling is written in python3 (3.7 and above) so every command should be `python3` instead of `python`.  

Since I personally find this annoying, I changed the default python to python3.  
[Here](https://linuxconfig.org/how-to-change-from-default-to-alternative-python-version-on-debian-linux) is a good instruction on how to do this on Linux machines  

Now whenever you type `python`, python3 is executed from `/usr/lib/python3/`  
The same is then also true for related tools like pip/pip3, since it is located in the same library.


