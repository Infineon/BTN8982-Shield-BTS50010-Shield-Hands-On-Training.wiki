<a name="BTN8982"></a>
### BTN8982 Shield Project

<a name="MotorControl"></a>
#### Arduino Bi-directional Motor Control Demonstration

<a name="UISetup"></a>
##### Arduino UI Setup

* Install Arduino per Arduino Website instructions
* Install XMC for Arduino per XMC Github instructions 
* Install BTN8982 Shield .zip package per BTN8982 Github instructions
* Setup Arduino UI
  * Make sure XMC1100 Boot Kit is the target board
  * Look at Windows `Device Manager´ to find COM Port
  * Make sure you are targeting the correct COM Port
  * Compile and upload Sketch 
  
##### Arduino -> File -> Preferences

![Arduino File Preferences](https://github.com/Infineon/Assets/blob/master/Pictures/Arduino%20File%20Preferences.png)

##### Arduino -> Tools -> Board: “xyz” -> Boards Manager

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Arduino%20Boards%20Manager.2.png" width=500>

##### Arduino Board Manager -> “XMC” Search (Note: need network connection)

![Arduino Board Manager XMC search](https://github.com/Infineon/Assets/blob/master/Pictures/Arduino%20Board%20Manager%20XMC%20search.png)

##### Add BTN8982 Zip library

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Add%20BTN8982%20Zip%20Library.2.png" width=450>

##### Open the example Sketch

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Example%20Sketch.png" width=600>

##### Verify Board and COM “XMC1100 Boot Kit”

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Verify%20Board%20and%20COM%20XMC1100%20Boot%20Kit.png" width=450>

##### Upload Sketch (Auto Compiles)

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Upload%20Sketch.png" width=450>

* Motor should spin up then down then reverse up then down

##### Bi-directional Arduino Code

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Bi-directional%20Arduino%20Code.png" width=600>
