<a name="BTS50010"></a>
### BTS50010 Shield Project

<a name="HardwareOverview2"></a>
#### Hardware Overview 

* XMC1100 Boot Kit
* BTS50010 Arduino Shield 
* 12V Power Supply 
* USB Cable 
* Automotive 12V Bulb 
* Power Sequence 
  * Connect Shield to Boot Kit
  * Connect Bulb to LOAD and GND
  * Power XMC Boot Kit through micro USB cable
  * Program XMC Boot Kit (through DAVE/Arduino)
  * Connect 12V GND to Shield GND 
  * Connect 12V Power to Shield VBAT 
  * Turn on supply (aka plug in supply)

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Hardware%20Overview%20BTS50010.png" width=500>

<a name="XMC11002"></a>
##### XMC1100 Boot Kit Pin Discriptions 

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/XMC1100%20Boot%20Kit%20Pin%20Descriptions.jpg" width=700>

<a name="BTS50010Shield"></a>
##### BTS50010 Shield Overview

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/BTS%2050010%20Shield%20Overview.png" width=500>

<a name="BTS50010Pin"></a>
##### BTS50010 Pin Descriptions 

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/BTS50010%20Pin%20Descriptions.png" width=600>

<a name="BlinkyBulb"></a>
#### Arduino Blinky Bulb Demonstration

<a name="BlinkyBulbDemo"></a>
##### Arduino Blinky Bulb Demo

* Open Blinky Bulb Demo Sketch 
  * [your path]\Avnet FAE Training 10-10-2018\Arduino Workspace\bts50010 Shield Sketches\BTS500010_Automotive_Bulb
* Connect Shield to Boot Kit
* Connect Shield to LOAD and GND
* Connect Bulb to LOAD and GND
* Power XMC Kit through micro-USB cable
* Program XMC Boot Kit (Arduino)
  * Make sure XMC1100 Boot Kit and COM set correctly 
* Upload sketch
* LED1 and LED2 should alternate
* Apply 12V Power (GND first) to Shield 
* Bulb should turn on and off 
* **WARNING: Bulb will get hot!!!**

##### Blinky Blub Code

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Blinky%20Bulb%20Code.png" weidth=300>

<a name="DAVE4CE"></a>
#### DAVE4 CE Project

<a name="BTS50010DAVE"></a>
##### BTS50010 Shield DAVE Project

<a name="Exercise1"></a>
* Exercise 1:

  * Create new DAVE CE Project 
  * Target XMC1100 Boot Kit w/BTS50010 Shield
  * Use DAVE Apps to turn on/off bulb with uC-Probe Switch
* Hint: Can create a switch variable, and then check if switch is high or low to call appropriate DAVE I/O app method; assign the switch   variable to a uc-Probe widget
* Advanced Exercise 2 & 3:
  * Make Bulb Blink like in Arduino Demo
* Hint 1: PROFET PWM max speed is 100Hz; for bulb, shoot for on/off time in seconds range 
* Hint 2: or use systimer 

<a name="Exercise1CS"></a>
##### Exercise 1 (Cheat Sheet)

* Create new DAVE CE Project 
* Drop DIGITAL_IO App
  * Configure as Output
  * Rename it to "IN_BTS50010"
  * Set initial level to 0
* Map Pin to correct I/O Pin
  * Hint: It is P0.3
* Create a volatile int called light_switch default = 0
  * volatile int32_t light_switch = 0;
* Create C-Code logic in the while{1U} loop
  * If (light_switch == 0) then {turn off bulb} else {turn on bulb}
* Call DIGITAL_IO Methods for turning on I/O
  * DIGITAL_IO_SetOutputHigh(&IN_BTS50010);
  * DIGITAL_IO_SetOutputLow(&IN_BTS50010);
* Generate  DAVE Code then compile your code then run debugger 
* Launch Probe; point to new .elf file 
  * Drop widget with values 1 or 0; (Toggle)
  * Drag light_switch variable to widget 
  * Should be good to go

<a name="Exercise2"></a>
##### Exercise 2 (Cheat Sheet)

* Create new DAVE CE Project 
* Drop PWM App
  * Configure as Output 
  * Rename it to "IN_BTS50010"
  * Set frequency to min 1Hz or something you can see
  * Set Duty Cycle to 50% (more or less to your preference)
  * Start on initialization
* Map Pin to correct I/O Pin
  * Hint: It is P0.3
* Should not need C-Code 
* Generate DAVE Code then compile your Code then run debugger 
* Bulb should be blinking; but fast

<a name="Exercise3"></a>
##### Exercise 3 (Cheat Sheet)

* Setup DIGIT_IO pin as in the other examples 
* Use SYSTIMER to create a 1 or 2 second timer
* See `usage´ from DAVE App Help for SYSTIMER for cheat codes 
 
