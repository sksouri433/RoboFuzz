# RoboFuzz

<p align="center">
  <img src="Pictures_and_Videos/RoboFuzz_Assembled.jpg" width="400"><br>
  <em>RoboFuzz</em>
</p>

<br>

## What is RoboFuzz
RoboFuzz, named in honor of the late, great Mr.Fuzz, our childhood hamster, is a type of autonomous maze solving robot called a Micromouse. Micromouse is an international robotics competition in which competitors compete to design and build the fastest autonomous maze-solving robot. 

To learn more about Micromouse, the competitions history, and the engineering challenges involved, I highly recommend this video (https://youtu.be/ZMQbHMgK2rw) from Veritasium. Although there is still much firmware development to be done to get RoboFuzz solving  mazes autonomously, the hardware is mostly complete and RoboFuzz is capable of maintaining his heading like a compass as the ground moves beneath him and acting like a clingy follower bot that eagerly follows any object in front of him.

## Features
- Battery Charging via USB-C
- 4 IR Transmitters and 4 IR Receivers (RoboFuzz's Eyes)
- 2 Magnetic Encoders to Sense Wheel Position
- Gyro and Accelerometer to Maintain Heading

## Assembled Boards
<table align="center">
  <tr>
    <td align="center">
      <img src="Pictures_and_Videos/Assembled_Main_Board_Front.jpg" width="300"><br>
      <em>Main Board Assembled (Top)</em>
    </td>
    <td align="center">
      <img src="Pictures_and_Videos/Assembled_Main_Board_Back.jpg" width="300"><br>
      <em>Main Board Assembled (Bottom)</em>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="Pictures_and_Videos/Assembled_Encoder_Board.jpg" width="300"><br>
      <em>Encoder Board Assembled</em>
    </td>
  </tr>
</table>

## Schematic
Note: PDF and KiCad schematics can be found in the project files
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Power.svg)
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Main%20MCU.svg)
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Peripherals.svg)

## Board Layout
The board is a 4-layer design with a Sig/Gnd/Pwr/Sig stack up. 
<table align="center">
  <tr>
    <td align="center">
      <img src="Pictures_and_Videos/Micromouse_V3-F_Cu.svg" width="400"><br>
      <em>Layer 1 - Signal/Power</em>
    </td>
    <td align="center">
      <img src="Pictures_and_Videos/Micromouse_V3-In1_Cu.svg" width="400"><br>
      <em>Layer 2 - Ground</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Pictures_and_Videos/Micromouse_V3-In2_Cu.svg" width="400"><br>
      <em>Layer 3 - Power</em>
    </td>
    <td align="center">
      <img src="Pictures_and_Videos/Micromouse_V3-B_Cu.svg" width="400"><br>
      <em>Layer 4 - Signal</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Pictures_and_Videos/Kicad_3D_Front.png" width="400"><br>
      <em>3D Front View</em>
    </td>
    <td align="center">
      <img src="Pictures_and_Videos/Kicad_3D_Back.png" width="400"><br>
      <em>3D Back View</em>
    </td>
  </tr>
</table>

## Compass Mode
In this mode, RoboFuzz uses his on-board gyroscope and accelerometer to lock on to a heading as the ground beneath him moves. Every millisecond, the robot is calculating its change in heading and commanding the motors to exactly counteract that change. This makes the robot look stationary even though the surface beneath it is moving.
<br>

[![Watch Compass Mode](Pictures_and_Videos/Compass_Mode_Thumbnail.png)](https://youtu.be/XTLIY2VgkJg)

## Follower Mode
In this mode, RoboFuzz locks on to the object in front of him using his IR sensors and tries to maintain both distance and angle to that object. As the object moves, RoboFuzz follows eagerly like a clingy follower bot.
<br>

[![Watch Follower Mode](Pictures_and_Videos/Follower_Mode_Thumbnail.png)](https://youtu.be/xNe1rKq-ihw)







