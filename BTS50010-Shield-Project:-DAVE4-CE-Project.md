<a name="BTS50010"></a>
### BTS50010 Shield Project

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
 
