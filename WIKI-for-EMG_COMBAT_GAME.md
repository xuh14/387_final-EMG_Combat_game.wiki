## **Acknowledgement**

As we know, improving muscle strength is one of the goals people go to gym, and doing exercises can encourage muscle growth by breaking muscle tissues and through regeneration, muscle size can increase. However, muscle strength is not solely depended only on muscle size, but also related to EMG signal that sent from the brain down the spiral to the muscle tissues, which represents muscle control. It is basically the "will" that triggers muscle contraction or release. The more "will" people put in to move a muscle, more muscle tissues will be triggered and thus increase strength. 

![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/Motor-Neuron-Blog.png)

We can increase muscle size through exercises, but what about practicing EMG signal? Because it is hard to visualize or feel the electricity sent from brain, the project proposed a way to practice the "will" to move a muscle by designing a game uses muscle sensors to collect EMG signals for which to play the game requires uses of muscle EMG activities. The game is called "COMBAT 101".


## Description

First of all, the game is designed for 2 players to play or one player uses two different muscles to practice EMG signal management in brain. For the game, each player has 100 life, and has a corresponding combat zone used to display EMG signal level from muscle sensors. 100% EMG level will fill the zone and the zone will be empty for 0% EMG level. In the combat zone, there will be another zone represents desired muscle level. Its location and width will be randomly assigned at each turn. At the start of each turn, there also will be a general count-down counter that has time randomized in range from 2s to 5s. When it reaches 0, the current turn ends. Another hold counter will record how long each player maintains within the desired EMG range in each turn. As been said, the player goal, thus is to reach certain muscle level displayed as the inner bar and maintain that level with muscle for as long as possible until the next turn starts.
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/description.jpg)

### To play:

* Turn on UNO and Mega
* Calibrate with LEDs
* After reading rules from Welcome Page, press screen to proceed
* Muscle up or down to reaches the desired position 
* Maintain at that position until timer ends
* Press screen to restart when finish

### Win rules:

* If the player didn't reach the desired location before the count-down counter reaches 0, 10 life will be deducted. 
* If player1 hold time is greater than player2 hold time, player2 will lose 5 life and vise versa.
* Who stands while the other loses all life wins the game.

## Equipment and preparation

### Equipment:
* Arduino Mega 2560
* Arduino Uno
* Two Olimex Arduino EMG shield
* Uno 2.8 TFT TouchScreen
* two EMG lead cables
* six 3M electrodes
* three LEDS

![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/IMG_3412.jpg)

### Wiring:
* Install Touchscreen on Arduino Mega
* Install EMG shields on Arduino Uno
* Connect pin D7, D8, D9 from Uno to LED positive lead
* UNO GND to Led GND, UNO GND to Mega GND
* UNO D6 to Mega D44, UNO D5 to Mega D46

### Connect leads:
EMG signal can be recorded by measuring voltage difference between the beginning and end of a muscle. Connect the black lead to ground, such as elbow that does not have EMG signal passed through. Red lead attaches at the beginning of the muscle, and white lead attaches at the end of the muscle as shown in the figure.
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/attach_lead.JPG)

### Calibration:
Calibration can be done following the LED sequence. RYB lighting sequence represents calibration started. Red LED flashes for rest state calibration, Blue LED flashes for full strength calibration. Muscle up or rest only when Yellow LED lights up and ends when it turns off. BYR lighting sequence represents calibration finished.

## Implementation

### Collect EMG signal:

muscle_emg_process.ino

Two EMG shield will be stacked on each other on the Arduino Uno. It outputs voltage level to A0 and A1 and has embedded differential & instrumental amplifier for data processing. The program, muscle_emg_process.ino, will do post processing with calibration, finding power and doing averaging filter. 
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/cal_high.png)
Using power instead of voltage is essential for success of the game because the raw data is an alternating voltage up and down around 300 mV. The offset(-300) is added in the program to make sure the low muscle level is around 0 V. With pow(voltage, 2), power can be found and calibration process will collect the low muscle level EMG signal and max muscle level EMG signal for which players need to rest or muscle up at full strength. Cheating in this process will result into less effect of game for training brain EMG management. 

For both the loop voltage reading and calibration, the output power is the average power from 50 samples read from A0 and A1. Besides, another circular averaging filter is used for smoothing the power output from the last stage. Larger array size introduces more latency but make it easier to maintain muscle level and thus make the game less difficult. Here, CIRARR_SIZE = 10 is used. 

![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/averaging.png)

### Game Design:

Combat 101.ino

The game UI is implemented using Touchscreen with an Arduino Mega. Libraries, <MCUFRIEND_kbv.h>, <TouchScreen.h>, are used to draw objects and sense touches on the screen. It contains a welcome page, a main game page, and a game over page. At setup, the general still frame will be drawn using fillRect() function and text is displayed using print() function. In main loop, frame will be updated at maximum processing speed of Arduino Mega in each loop and will make uses of many methods to update muscle level, life, or timers. 
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/welcome_page.JPG)
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/main_page.JPG)
![](https://github.com/xuh14/387_final-EMG_Combat_game/blob/master/end_page.JPG)

### Communication:

Arduino Mega communicates with Uno uses PWM functions. pulseIn() will return pulse length received from pin 44 and 46 on mega and thus muscle level can be sent with analogWrite() on D5 and D6 and received by Mega, which the pulse length maps to muscle strength percentage from 0 to 100. 

## Achievement

By playing, several people have said the game is not easy as it seems. People get tired and the reason is not to maintain the strength but to maintain certain strength acceleration level. EMG signal, controls how much strength will be triggered from the muscle but will not stay unchanged even strength level is fixed. It will decay down 

Therefore, through one way of playing, maintain muscle level within the desired position requires constant trigger of the muscle that will practice muscle trigger speed sent to the muscle, which can practice muscle responses. Another way of playing requires proportional increase of "will" of strength to maintain in the desired position. EMG signal can be viewed as the acceleration of muscle strength, and through this way, muscle endurance and strength control can increase.

## Cost & Power Consumption
* Arduino Uno: 8.5$
* Arduino Mega: 15$
* Olimex shield * 2 : 100$
* Uno touchscreen: 18$

Total: 141.5$

* Arduino Uno: 46 mA
* Arduino Mega: 200 mA
* Olimex shields: 8.9 mA
* Arduino touchscreen: 80 mA

Total: 334.9 mA


## Demo Video:
[![DEMO](https://img.youtube.com/vi/YPe3arsAANY/0.jpg)](https://www.youtube.com/watch?v=YPe3arsAANY)
