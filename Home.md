Welcome to the I2C-Pi-ADC wiki!
# DESCRIPTION
The Raspberry Pi is an excellent small board computer that you can use to control digital inputs & outputs.  However what do you do when you want to read an analog signal, like what you might get from a thermistor, potentiometer, or many other types of sensors?  Don't give up!  By connecting a small analog to digital converter (ADC) chip to the Pi you can open up the world of analog signals to your Raspberry Pi programs!<br>
So we designed a ADS1115 Pi ADC module to helper you read the analog signal. The ADS1115 provides 16-bit precision at 860 samples/second over I2C. The chip can be configured as 4 single-ended input channels, or two differential channels. As a nice bonus, it even includes a programmable gain amplifier, up to x16, to help boost up smaller single/differential signals to the full range. It is a great general purpose 16 bit converter.
Works perfectly with any Raspberry Pi including the Pi 1, Pi 2, Pi 3, Pi Zero, A+, B+ etc.
# Hardware
1.Any Raspberry pi you have<br>
2.I2C Pi ADC

# Hardware connection
Just plug your IIC Pi OLED on your pi will ok. 
![](https://github.com/IOT-MCU/I2C-Pi-ADC/blob/master/picture/I2C%20Pi%20ADC%20v1.0.JPG)
# usage
## Enable I2C Interface
You can refer [here](https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/).
## Library Install
Note that before you install the library your Raspberry Pi must be connected to the internet through a wired or wireless network connection.<br>
`sudo apt-get update`<br>
`sudo apt-get install git build-essential python-dev`<br>
`git clone https://github.com/adafruit/Adafruit_Python_ADS1x15.git`<br>
`cd Adafruit_Python_ADS1x15`<br>
`sudo python setup.py install`<br>
`cd ~/Adafruit_Python_ADS1x15/examples`<br>
 Run the simpletest.py code by executing at the terminal:<br>
`sudo python simpletest.py`<br>
The example will print out a table with all of the ADC channels and their values.  Every half second a new row will be printed with the latest channel values.  For example you might see output like:<br>
![](https://github.com/IOT-MCU/I2C-Pi-ADC/blob/master/picture/I2C%20Pi%20ADC%20v1.0-1.png)
