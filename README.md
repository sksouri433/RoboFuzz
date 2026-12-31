# RoboFuzz

<p align="center">
  <img src="Pictures_and_Videos/RoboFuzz_Assembled.jpg" width="400"><br>
  <em>RoboFuzz</em>
</p>

<br>

## What is RoboFuzz
RoboFuzz is a type of autonomous maze-solving robot called a Micromouse. Micromouse is an international robotics competition in which competitors work to design, build, and program the fastest maze-solving robot. The competition is rich with engineering challenges in the domains of electrical, mechanical, software, and robotics engineering. At the same time, the project can be built and tested in your living room without the need for any extravagant equipment or components. This makes Micromouse the perfect project for exercising the engineering muscles while also building something fun and interesting. 

Although there is still a significant firmware effort until RoboFuzz is solving mazes autonomously, the hardware is complete and the micromouse is capable of maintaining its heading like a compass as the ground moves beneath it and acting like a clingy follower bot that eagerly follows the object in front of it.

## Features
- LiPo Battery Charging via USB-C
- 4 IR Transmitters and 4 IR Receivers for Wall Detection
- 2 Magnetic Encoders to Sense Wheel Rotation
- Gyro and Accelerometer to Sense Changes in Heading
- Differential DC Motor Drive

## Assembled Boards
<table align="center">
  <tr>
    <td align="center">
      <img src="Pictures_and_Videos/Assembled_Main_Board_Front.jpg" width="300"><br>
      <em>Assembled Main Board (Top)</em>
    </td>
    <td align="center">
      <img src="Pictures_and_Videos/Assembled_Main_Board_Back.jpg" width="300"><br>
      <em>Assembled Main Board (Bottom)</em>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="Pictures_and_Videos/Assembled_Encoder_Board.jpg" width="300"><br>
      <em>Assembled Encoder Board</em>
    </td>
  </tr>
</table>

## Schematic
View PDF Schematic: [Micromouse Schematic](Schematic_PDF/Micromouse_V3.pdf)
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Power.svg)
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Main%20MCU.svg)
![Circuit Diagram](Pictures_and_Videos/Micromouse_V3-Peripherals.svg)

## Board Layout
The board is a 4-layer design with a Sig/Gnd/Pwr/Sig stack up. This stack up is optimal for signal and power integrity even though the interfaces on the board are relatively low speed. Additionally, this stack up significantly improves routability compared to a 2-layer PCB as power and ground can be distributed using vias instead of traces and the cost differential is negligible when compared to a 2-layer design.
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
In this mode, the micromouse uses its on-board gyroscope and accelerometer to lock on to a heading as the ground beneath it moves. Every millisecond, the robot calculates its change in heading and commands the motors to exactly counteract that change. This makes the robot look stationary even though the surface beneath it is moving.
<br>

[![Watch Compass Mode](Pictures_and_Videos/Compass_Mode_Thumbnail.png)](https://youtu.be/XTLIY2VgkJg)

## Follower Mode
In this mode, the micromouse locks on to the object in front of it using its IR sensors and tries to maintain both distance and angle to that object. As the object moves, the micromouse follows along eagerly.
<br>

[![Watch Follower Mode](Pictures_and_Videos/Follower_Mode_Thumbnail.png)](https://youtu.be/xNe1rKq-ihw)







