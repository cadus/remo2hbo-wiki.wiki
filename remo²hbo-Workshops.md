# Workshop How-To for Simple Temperature Sensor
This is a how-to for a workshop that was first held at the [re;publica 2019](https://19.re-publica.com/en/session/vitalparameter-monitoring-selbstgebaut-vom-sensor-bis-zur-anzeige-auf-dem-smartphone) in Berlin. The audience was expected to be tech newbies, and the implementation of a temperature sensor is a great way to depict the mix of electronic devices with software components on a low level  while addressing its potential complexity at the same time.

## Materials
1.  Raspberry Pi 3 or Raspberry Pi with Bluetooth 
2.  SD card with oktopus_boot image (available [here](http://remo2hbo-sim.f4.htw-berlin.de/)) -> if you have more than one phone and Raspberry Pi, i.e. you want several participants to connect each with a Oktopus computer, you should change the hostname of each SD-card image befohrehand on your laptop.
3.  4.7k ohm resistor
4.  3 jumper cable (ground (green), electricity (red), signal (yellow))
5.  Temperature sensor (LinkerKit LK-Temp2)
7.  Power supply
8.  Smartphone

![Raspberry Pi connected to temperature sensor](https://raw.githubusercontent.com/cadus/remo2hbo-wiki/master/raspi_tempsensor.jpg)

Put SD-card with image into the Raspberry Pi. Now, attach the jumper cables to the GPIO (general-purpose input/output) pins on the Raspberry Pi accordingly:

![Raspberry Pi GPIO Pinout](https://pinout.xyz/resources/raspberry-pi-pinout.png)

https://pinout.xyz/#

Now attach the 4.7k ohm resistor between the signal cable (yellow) and the electricity cable (red).

The power supply between Raspberry Pi and outlet can now be attached.

Finally, the participants can now connect their smartphone (one per Raspberry Pi) to the Raspberry Pi via Bluetooth:
1.  Disable Wifi on your phone!!!
2.  Enable Bluetooth (WATCH OUT: make sure that you have enabled Internet connectivity via Bluetooth. Some phones do this automatically, some require an extra selection to be made) and connect with Oktopus.
1.  Enter http://oktopus in your phone's browser.

The signal display will now appear on your phone. The temperature should appear and can be changed by grasping the sensor into your hand. The temperature