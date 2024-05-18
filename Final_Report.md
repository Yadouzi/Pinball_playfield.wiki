### Playfield Layout
<p align= "left">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/4d0d2eac036cabb72b98ba5c974a3de.jpg" width="200">
</p>
  For players, playfield is one of the most interesting part of pinball machines. It is the main part players interact with the machine. The arrangement of obstacles and positions of ball drop on the playfield affect the difficulty of the game and influence the strategies players use to score points. In our design, there are three holes attached with 3 IR sensors on the backside of the playfield board for ball drop, and each of them worth 5, 20, and 50 points respectively. At the left bottom part on the playfield under a pink arch, there's a photoresistor and a white LED. Player will receive 10 points every time they make the ball slide across the photoresistor. The LED will be on to indicate that photoresistor has been successfully triggered. The upper side of the playfield is embedded with one servo motor, which rotates from 0 degree to 180 degrees, covered by flower-shaped cardboard. This servo motor flower has enough power to change either current direction or speed of the marble when marble hits it. Additionally, the servo motor will slow down if any ball drop detected or the photoresistor being triggered.   


---

### Design Process and Difficulty Encountered
Ultrasonic sensor, photoresistor and tilt sensor are the first three choices I planned for marble detection. However, ultrasonic sensor is not ideal for pinball motion detection because the noise and vibrations can interfere with the ultrasonic sensor's operation, leading to inaccurate readings. Then I focused on photoresistors and tilt sensors. Tilt sensors are working accurately, yet it's hard to place it into the field due to its working principle. If we use spring or rubber band to move tilt sensor back to original place after marble falls, it'll be crowded underneath the cardboard which would make marbles stuck inside. Even though I still believe there's some way to work out with tilt sensors, we switched to IR sensors as recommended by our classmates due to limited time remaining. IR sensors are ideal to detect ball drop at holes, however it's difficult for it to detect the middle drop behind flippers, since there are too much noises created by surrounding cardboard, detection angles and possible movement around. So -we eventually decided to use time constraints instead of detecting ball drop at the very bottom as suggested by our classmates. Photoresistor, the last choice on my list, works very ideally and precisely in this project whenever marble cross through. Hence, I firmly believe there are more ways of utilizing photoresistors in this project.
</p>
To better support the power system on the playfield, I tried 9 volt battery pack. Yet the brightness of LEDs were still very small if I meant to wiring more than 1 LED to the photoresistor. As we only needed one Arduino for the playfield part, we then used a personal computer as source power.

---

### Components in Game Field

- **Arduino Uno Rev3:** provide power to sensors and collect information from the field.

- **Photoresistor:** detects marble when it passes by a specific point on the field.

- **IR Sensors:** detect marble when it drops underneath the surface of the play field.

- **Servo Motor:** rotates the flower-shaped cardboard to change marble's trajectory when marble heats it.

- **LED Light:** a signal of indicating the marble passes through the specific spot rewarded with extra point on the field. If it's on, the marble has slid across the photoresistor.

- **330 ohm resistor:** to help photoresistor create voltage divider so the difference in resistance is big enough to be distinguished.

- **Male to Female Wires:** connect electrical components with the Arduino board over the play field.


---

### Components Images
<p align = "center">
  <img src= "https://github.com/Yadouzi/Pinball_playfield/blob/main/a6465b56ea49ace48fd9f1fcaeaba93.jpg" alt="Arduino Uno" width = "300">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/2-light-dependent-resistor-science-photo-library.jpg" alt="Photoresistor" width="300">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/IR_sensor.jpg" alt="IR Sensor" width="300">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/Servo_motor.jpg" alt="Servo Motor" width="250">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/wires.jpg" alt="Male to Female wires" width="300">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/Screenshot%202024-05-17%20161210.png" alt="LED" width="260">
  <img src="https://github.com/Yadouzi/Pinball_playfield/blob/main/Screenshot%202024-05-17%20161442.png" alt="330 ohm Resistor" width="70">
</p>

---

### Arduino Code
  <img src= "https://github.com/Yadouzi/Pinball_playfield/blob/main/Screenshot%202024-05-17%20203718.png" width = "300">
  <img src= "https://github.com/Yadouzi/Pinball_playfield/blob/main/Screenshot%202024-05-17%20203912.png" width = "400">

---

### Cost of the Project

| Component                 | Quantity | Unit Cost (USD) | Total Cost (USD) |
|---------------------------|----------|------------------|------------------| 
| Arduino Uno               | 1        | $27.60           | $27.6            |  
| photoresistor             | 1        | $0.3             | $0.3             |
| IR sensor                 | 3        | $5               | $15              |
| Servo Motor               | 1        | $1.9             | $1.9             |
| LED                       | 1        | $0.06            | $0.06            |
| 330 ohm Resistor          | 1        | $0.06            | $0.06            |
| Male to Female Wire       | 18       | $0.1             | $1.8             |
| **Total**                 |          |                  | **$46.72**       |
### Time Management
| Task                              | Hours Spent |
|-----------------------------------|-------------|
| Design Planning                   | 5           |
| Research                          | 1           |
| Component Procurement             | 1           |
| Circuit Assembly                  | 1           |
| Mechanical Assembly               | 3           |
| Coding and Programming            | 0.5         |
| Testing and Troubleshooting       | 5           |
| Documentation and Reporting       | 5.5         |
| **Total Hours Spent**             | **22**   |