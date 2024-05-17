Welcome to the Pinball-Launcher wiki!

Created by Dana Clark.

## Launcher Operation
The launcher is an important tool used to play pinball, used to shoot the ball into the playfield to begin the game. For our machine, the player must launch the ball from the rotating shooter either up the ramp or directly onto the board by placing the ball in the launcher. The white button located on the front of the pinball machine triggers the launcher.  It has two different launching modes depending on how the user presses it. If the player presses the button hard the launcher will stay in the back position until the button is pressed again, launching the ball at a slow speed. If the player presses lightly on the button the ball will be launched harder and will not need to be pressed a second time. A video of the launcher operating can be found [here](https://youtu.be/4x5W2UMEh1o).

<p align="center">
<img src="https://github.com/danaeclark/Pinball-Launcher/blob/main/PinballMachine.jpg" width="500" height="600">
</p>

## Implementation
The launcher for our pinball machine rotates 75 degrees, allowing players to shoot the ball up a ramp or directly into the play field. In total the launcher setup required a solenoid, 12 V battery pack, push button, servo motor, Arduino, ramp, and a solenoid encasement. More information on specific components used can be found [here](https://github.com/danaeclark/Pinball-Launcher/wiki/Bill-of-Materials).
#### Hardware Assembly 
The solenoid wires were soldered directly to the 12 V battery pack and pushbutton. The servo motor was a separate system from the solenoid, connected to an Arduino Uno. The ramp and encasement was laser cut with white acrylic material and assembled with hot glue.

* _Wiring_
<p align="center"> <img src="https://github.com/danaeclark/Pinball-Launcher/blob/main/ServoWiring.jpg" width="300" height="400"> <img src="https://github.com/danaeclark/Pinball-Launcher/blob/main/SolenoidWiring.jpg" width="400" height="400"> </p>

* _Ramp and Case_
<p align="center"> <img src="https://github.com/danaeclark/Pinball-Launcher/blob/main/Ramp.jpg" width="300" height="450"> <img src="https://github.com/danaeclark/Pinball-Launcher/blob/main/Case.jpg" width="350" height="450"> </p>

#### Software Integration
The solenoid was directly connected to the battery pack and pushbutton, therefore there was no need for code to operate it. The servo motor was programmed with simple Arduino IDE [code](https://github.com/danaeclark/Pinball-Launcher/blob/main/servo.ino) to rotate the proper speed and degree.

//Pinball Machine Servo Motor Code
#include <Servo.h>

Servo myservo; 

int pos = 0;    

void setup() {
  // put your setup code here, to run once:
  myservo.attach(6);   
}

void loop() {
  // put your main code here, to run repeatedly:
  for (pos = 0; pos <= 75; pos += 1) {   // goes from 0 degrees to 75 degrees
    // in steps of 1 degree
    myservo.write(pos); 
    delay(15);
  }
  for (pos = 75; pos >= 0; pos -= 1) {  // goes from 75 degrees to 0 degrees
    myservo.write(pos);                  // tell servo to go to position in variable 'pos'
    delay(15);                       
  }
}


#### Challenges and Solutions
Testing different solenoids and circuits contributed to failed launcher attempts. Settling for a 12 V solenoid model, powered by a 12 V battery pack solved the issue of weak launching. Problems also occurred due to the weight of the solenoid on the servo motor. Securing the solenoid encasement to the servo motor with hot glue eliminated the problem.

#### Cost of the Project

| Component                 | Quantity | Unit Cost (USD) | Total Cost (USD) |
|---------------------------|----------|-----------------|------------------|
| Solenoid                  | 1        | $24.49           | $24.49
| Jumper Wires              | 1 Pack   | $1.43            | $1.43
| Arduino Uno               | 1        | $27.60           | $27.60 
| 12 V Battery Pack         | 2        | $5.99            | $11.98
| Push Button               | 1        | $2.50            | $2.50
| Servo Motor               | 1        | $1.90            | $1.90          
| **Total**                 |          |                  | **$69.91**       |
#### Time Management
| Task                              | Hours Spent |
|-----------------------------------|-------------|
| Design Planning                   | 3           |
| Research                          | 3           |
| Component Procurement             | 1           |
| Circuit Assembly                  | 2           |
| Mechanical Assembly               | 1           |
| Coding and Programming            | 1           |
| Testing and Troubleshooting       | 4           |
| Documentation and Reporting       | 7           |
| **Total Hours Spent**             | **22**   |


### Appendix
#### [Proposal](https://github.com/danaeclark/Pinball-Launcher/wiki/Proposal)
#### [Bill of Materials](https://github.com/danaeclark/Pinball-Launcher/wiki/Bill-of-Materials)

