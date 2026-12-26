---
title: "U-Rock2024 - Rope Climbing"
excerpt: "Mechanical and electrical design and development of the rope climbing robot"
layout: single
author_profile: true

cad_gallery:
  - url: /assets/images/projects/rope2024/isoview.png
    image_path: /assets/images/projects/rope204/isoview.png
    alt: "Full Rope Climbing Robot"
    title: "Isometric View"

  - url: /assets/images/projects/rope2024/Electronincs.png
    image_path: /assets/images/projects/rope2024/Electronics.png
    alt: "Electronics"
    title: "Electronics"
---

## Project Overview

The U-Rock 2024 Rope Climbing robot is a robotics project developed for the U-Rock 2024 competition under the UTAR Robotic Society.

The project focuses on the development of an that capable of clibing up a 120 degrees slope of rope and transition into horizintal rope and drop a dart on to a target without human assist.

The robot consists of a pairs of grippers, a motor powered flexy body and a dropping mechanism. everything is powered by Raspberry Pi5. 

## Project Information

| Parameter | Description |
|---|---|
| Year | 2024 |
| Organisation | UTAR Robotic Society |
| Role | Mechanical and Electrical Design |
| Robot | Rope Climbing Robot |
| Technologies | Custome Gripper |
| Category | Robotics and Mechatronics |
| Competition Category | U-ROOCK 2024 - Rope Climbing |


## Design Objectives

- Develop a prototype of robot thaty able to complete the mission.
- Design gripper that able to hold and support the robot on the way climb up.
- Design a small compute unit to crntrol the actuaors used in the robot.
- Control the robot within 300mm x 300mm and 3kg limit.

## My Contributions

As part of the development team, I was responsible for the mechanical and electrical development of the robot.

### Mechanical Development

- Designed a robot within 300mm x 300mm and 3kg
- Designed gripper that able to hold and pull the robot up the slope.

### Electrical Development

- Design a controller around Raspberry Pi5 to controll all motor and read sensors.
- Design Power system for the robot
- Performed cable routing, wiring and electrical component installation.
- Conducted power system testing and verification.

## Mechanical Design

### Overall Mechanical Assembly

{% include gallery id="cad_gallery" caption="CAD models of the Rope Climbing mechanical assembly and its subsystems." %}

The mechanical assembly was designed with consideration
of structural rigidity, compactness, component
accessibility and ease of assembly.

The design had to accommodate the size limit, electronics and sensors while keeping overall weight light.

![Overall Mechanical Assembly](/assets/images/projects/rope2024/isoview.png)

*Figure 1: CAD model of the robot mechanical assembly.*

### Internal Component Arrangement

![Internal CAD Assembly](/assets/images/projects/rope2024/full_CAD.png)

*Figure 2: Isometric view of the full robot in full extend position*


### Custom gripper

We designed a custom gripper that is simple and reliable.


![Gripper CAD](/assets/images/projects/rope2024/gripper.png)

*Figure 3: Isometric view of the Gripper.*

![Gripper-Open CAD](/assets/images/projects/rope2024/grip_open.png)

*Figure 4: Isometric view of the Gripeer (Open).*

![Actual Gripper](/assets/images/projects/repe2024/act_gripper.png)

*Figure 5: Actual Gripper.*


## Electrical Design

### Electrical Component Integration

![Actual Power Distribution System and Electronics ](/assets/images/projects/rope2024/Electronics.png)

*Figure 6: Implemented Electronics CAD.*



## Engineering Challenges

### Weight Issue

**Problem:**

This is the first clibing robot we ttried to build in the team, we have no idea what will be the major constraint in this competition. The main target is getting the robot up and ready for the game. Turns out, the major issue we face is the length of the robot was not sufficient enough for the transition motion to be completed.

**Solution:**

The body length is extended in the newer version of robot, but did not implimented in this robot due to time constraint. Thus, this robot serves as the path findings robot. 

**Outcome:**

The robot able to climb up the slope within the time limit, but can not completed the transition from the slope to the horizontal.


## Final Results

### Completed Prototype

![Completed Rope Climbing Robot](/assets/images/projects/rope2024/full.png)

*Figure 10: Completed Sky Kapsul container.*


## Lessons Learned

### Technical Development

- Improved my understanding of mechanical design and structural optimisation.
- Strengthened my CAD modelling and mechanical assembly skills.
- Gained experience in iterative prototyping, fabrication and mechanical troubleshooting.
- Developed a better understanding of design for manufacturing and assembly.
- Strengthened my knowledge of electrical power system design and component integration.
- Developed a better understanding of the interaction between mechanical, electrical and software systems.

### Professional Development

- Strengthened engineering problem-solving and decision-making skills.
- Developed better time, budget and resource management skills.
- Developed a better understanding of engineering trade-offs involving cost, development time
  and system reliability.

### Future Improvements

- Increase the length of the robot.
- Futher reduced the weight of the robot.
