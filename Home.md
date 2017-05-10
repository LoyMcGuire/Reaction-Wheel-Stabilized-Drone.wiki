Welcome to the Reaction-Wheel-Stabilized-Drone wiki!


## Inspiration

A reaction wheel, or momentum wheel, uses the angular momentum generated when the motor spins the wheel mass in order to generate a reaction momentum on the frame so that it can change it's angular velocity. A device called the Cubli, created at ETH Zurich[\[1\]](http://www.idsc.ethz.ch/research-dandrea/research-projects/cubli.html), utilizes 3 of these within a cube that allows it to stabilize on an edge and even a corner, even after experiencing an excitation force or when the floor it stands on changes dynamically. It's 3 mass wheels are parallel to one plane, either the X, Y, or Z plane. By spinning these masses in accordance to it's position and the excitation it experiences it is able to balance itself in 3 dimensions. I have built an electronic assembly that can become a drone with two rotors for thrust and one reaction wheel for stabilization about it's roll axis. Once fitted to mechanical components such as a frame, rotors, and the mass wheel, it will become a fully functional, self-stabilizing drone.

![Assembly](https://github.com/LoyMcGuire/Reaction-Wheel-Stabilized-Drone/blob/master/1494436407411667168581.jpg)
 
## The Sensors

Main sensor used was the 10DOF GY-89, which consists of the LSM303D 6DOF accelerometer and magnetometer, the L3GD20 3DOF gyroscope, and the BMP180 barometer. Also, the HC SRO4 ultrasonic sensor is used to obtain accurate measurements of how high off the ground the drone will be. 

## What I Did

#### Stabilization

Using the accelerometer data I was able to determine which axis gravity affected the most, letting the drone know where down is. From there I calibrated it so whenever the drone leaned towards one side the motor on that side would speed up and the motor on the opposite side would slow down. If the accelerometer sensed the drone rolled over too far on one side it would spin so that the reaction would roll in the opposite direction, stabilizing it. If the rotors become too fast or too slow, the drone keeps them on the upper or lower limits needed to keep the motors spinning.

#### Ultrasonic Sensor

In order to make this an autonomous drone, an ultrasonic sensor was included to determine its height. Currently, I have programmed it so that it takes off and hovers at a certain height above the ground, I set this to 1 meter. If the drone senses it is below this point it speeds up both of its motors. If it senses it is too high, it slows both of them down. After a set amount of time, which in this case I set as 10 seconds, it begins a 5 second landing sequence so that it doesn't land too harshly. After it is on the ground, it stays there until it is restarted.

#### ESCs

The hardest part of the project was working with the ESCs. The two controlling the rotors were easy to configure, but in order to make the third ESC bi-directional so that it could stabilize itself from both directions of roll, I had to flash new firmware onto it. This was a hefty task, as none of the programs I used were working as all the online instructions I found told me they would.

To begin with, there are two main ESC firmwares today, BLHeli and SimonK. BLHeli has it's own program called the BLHeli Suite that has a GUI that can be used to configure ESCs and flash new firmware onto it. The most popular SimonK flash tool is called kkMulticopter Flash Tool, where you can pick a .hex file to flash onto your ESC. I also used another SimonK flash tool called RapidFlash, a chrome app that is similar to the program CleanFlight, which is used to configure flight controllers. 

On top of that there are several interfaces you can use to flash firmware onto an ESC. There are USB linkers from several different companies, you can flash it through Arduino using multiple methods, and you can configure it through a flight controller. After not having any luck using the 1-wire Arduino method for several hours, and lacking the equipment to try most other methods, I used a flight controller, the Afroflight Naze32. I flashed the latest firmware onto it, then connected the ESC into it and connected to BLHeli Suite. After going through several different ESCs to find one that had BLHeli on it so that it would be compatible with the program, I finally was able to flash firmware onto the ESC to make it reversible.


![BLHeli Suite](https://github.com/LoyMcGuire/Reaction-Wheel-Stabilized-Drone/blob/master/BLHeli_Suite.jpg)
![kkMulticopter Flash Tool](https://github.com/LoyMcGuire/Reaction-Wheel-Stabilized-Drone/blob/master/kkMulticopter_Flash.jpg)

##Video Demo

<https://youtu.be/CNhMOqxAShY>

## Time Breakdowns

Soldering: 7 hours

Searching for Libraries: 4 hours

Integrating Libraries: 2 hour

Putting Circuit Together: 30 min

Flashing ESC Firmware: 6 hours

Writing Code: 2 hours

## The Future

The biggest thing that can improve this is having a physical frame for it and a mass wheel. After those are acquired the stabilization could be more accurate using a PID controller. Also if the barometer on the GY-89 proves very accurate the ultrasonic sensor could be taken off and the pressure could be used to determine the height of the drone. 

### Annotated References

This resource gave me the Cubli which inspired my project, as well as provided me videos and publications which gave me more details about how to make and test my project.

[1] <http://www.idsc.ethz.ch/research-dandrea/research-projects/cubli.html>   2/8/17

