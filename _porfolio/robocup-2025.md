
---
title: "RoboCup Malaysia Open 2025"
excerpt: "Mechanical and electrical design and development of the MAR MK3 autonomous service robot."
layout: single
author_profile: true

cad_gallery:
  - url: /assets/images/projects/robocup_malaysia_open_2025/isoview.png
    image_path: /assets/images/projects/robocup_malaysia_open_2025/isoview.png
    title: "Isometric View"

  - url: /assets/images/projects/robocup_malaysia_open_2025/isoview(inner_component).png
    image_path: /assets/images/projects/robocup_malaysia_open_2025/isoview(inner_component).png
    title: "Internal View"

  - url: /assets/images/projects/robocup_malaysia_open_2025/isoview(swerve).png
    image_path: /assets/images/projects/robocup_malaysia_open_2025/isoview(swerve).png
    title: "Swerve Drive Mechanism"
---

## Project Overview

The MAR MK3 is a robotics project developed for the
RoboCup Malaysia Open 2025 competition under the
UTAR RoboCup Team.

The project focuses on the development of an autonomous
service robot capable of navigating and performing daily
tasks within a simulated domestic environment.

The robot consists of an omnidirectional mobile base
equipped with a swerve drive system and a custom
5-degree-of-freedom (5-DOF) robotic arm, enabling
both locomotion and object manipulation.

## Project Information

| Parameter | Description |
|---|---|
| Year | 2025 |
| Organisation | UTAR RoboCup Team |
| Role | Mechanical and Electrical Design |
| Robot | MAR MK3 |
| Technologies | Swerve Drive, Custom Robotic Arm |
| Category | Robotics and Mechatronics |
| Competition Category | RoboCup @Home |

## Design Objectives

- Develop a reliable autonomous service robot capable
  of operating within a simulated domestic environment.
- Develop an omnidirectional mobile base using a
  swerve drive system.
- Develop a custom robotic manipulator for object
  manipulation tasks.
- Optimise the mechanical design to accommodate all
  components within a 500 mm × 500 mm footprint.
- Ensure structural rigidity, mobility and ease
  of maintenance.
- Develop a reliable electrical power distribution
  system.
- Facilitate mechanical, electrical and software
  system integration.

## My Contributions

As part of the development team, I was responsible
for the mechanical and electrical development
of the MAR MK3.

### Mechanical Development

- Designed the robot's overall mechanical structure.
- Developed the omnidirectional mobile base and
  robotic manipulator.
- Created 3D CAD models and mechanical assemblies.
- Optimised the mechanical design to accommodate
  all components within a 500 mm × 500 mm footprint
  without introducing mechanical interference during
  locomotion.
- Selected suitable mechanical components and materials
  based on the robot's design requirements.
- Carried out prototype fabrication and mechanical
  assembly.
- Conducted mechanical testing and iterative design
  improvements.
- Collaborated with the software development team
  for system integration.

### Electrical Development

- Selected appropriate electrical components and
  sensors based on the agreed system requirements.
- Designed the robot's electrical power system.
- Developed and tested cable assemblies and PCB
  prototypes.
- Performed cable routing, wiring and electrical
  component installation.
- Conducted power system testing and verification.
- Collaborated with the software development team
  to facilitate hardware and software integration.

## Mechanical Design

### Overall Mechanical Assembly

{% include gallery id="cad_gallery" layout="half" caption="CAD models of the MAR MK3 mechanical assembly and its subsystems." %}

The mechanical assembly was designed with consideration
of structural rigidity, compactness, component
accessibility and ease of assembly.

The overall mechanical design was optimised to
accommodate the locomotion system, robotic manipulator,
electrical components and sensors within the specified
footprint.

![Overall Mechanical Assembly](/assets/images/projects/robocup_malaysia_open_2025/Fullrobot.jpg)

*Figure 1: Completed MAR MK3 mechanical assembly.*

### Internal Component Arrangement

![Internal CAD Assembly](/assets/images/projects/robocup_malaysia_open_2025/isoview(inner_component).png)

*Figure 2: Isometric view of the internal component arrangement.*

![Actual Internal Assembly](/assets/images/projects/robocup_malaysia_open_2025/innerComponent.jpg)

*Figure 3: Actual internal component assembly.*

### Swerve Drive Mechanism

The swerve drive system enables omnidirectional
locomotion by controlling the driving and steering
motion of each swerve module.

This configuration provides greater manoeuvrability
within confined domestic environments.

![Swerve Drive CAD](/assets/images/projects/robocup_malaysia_open_2025/isoview(swerve).png)

*Figure 4: Isometric view of the swerve drive mechanical assembly.*

![Actual Swerve Drive](/assets/images/projects/robocup_malaysia_open_2025/swerve.jpg)

*Figure 5: Fabricated swerve drive mechanical assembly.*

### Robotic Manipulator

The MAR MK3 is equipped with a custom 5-DOF robotic
arm designed to perform object manipulation tasks
within a domestic environment.

![Manipulator CAD Assembly](/assets/images/projects/robocup_malaysia_open_2025/act(arm).jpg)

*Figure 6: Isometric view of the manipulator mechanical assembly.*



## Electrical Design

### Electrical Component Integration

![Power Distribution System](/assets/images/projects/robocup_malaysia_open_2025/PowerDistribution.jpg)

*Figure 7: Implemented power distribution system.*

### Cable Management

![Before Cable Management](/assets/images/projects/robocup_malaysia_open_2025/before.jpg)

*Figure 8: Wiring arrangement before cable management.*

![After Cable Management](/assets/images/projects/robocup_malaysia_open_2025/after.jpg)

*Figure 9: Wiring arrangement after cable management.*

## Engineering Challenges

### Cable Tangling in the Swerve Drive System

**Problem:**

The swerve drive system experienced cable tangling
during steering operations, resulting in damage to
sensors, cables and 3D-printed components.

The issue arose when a swerve module attempted to
rotate beyond 360°. The drive motor cables became
entangled, exerting mechanical stress on the
3D-printed structure supporting the sensors and
signal cables.

In severe cases, the entangled cables damaged the
supporting structure and associated electrical
components.

**Solution:**

An initial hardware-based solution was to incorporate
a slip ring into each swerve module, allowing continuous
rotation while maintaining electrical connectivity.

However, implementing slip rings introduced additional
costs and development time, making this approach less
feasible within the available project constraints.

As an alternative, the software development team
proposed limiting the steering rotation to a maximum
of 380° and implementing an automatic cable unwinding
sequence.

The unwinding sequence rotates the affected swerve
module in the opposite direction when the robot
comes to a stop or whenever unwinding is necessary.

**Outcome:**

The software-based solution significantly reduced
the occurrence of cable-related damage without
requiring major hardware modifications.

However, routine inspections remained necessary
to ensure that the cables, sensors and supporting
structures were not damaged during operation.

This solution served as a practical compromise
between system reliability, development time
and implementation cost.


## Final Results

### Final Robot Performance

The MAR MK3 successfully demonstrated its intended
locomotion and manipulation capabilities.

The robot successfully navigated the competition
environment, while the robotic manipulator operated
as expected during testing.

The overall performance demonstrated the feasibility
of the proposed mechanical and electrical design
concepts.

### Competition Achievement

| Parameter | Result |
|---|---|
| Competition | RoboCup Malaysia Open 2025 |
| Category | RoboCup @Home |
| Organisation | UTAR RoboCup Team |
| Competition Ranking | 4th Place |
| Award | Best Paper Award |

### Final Robot

![Final Robot](/assets/images/projects/robocup_malaysia_open_2025/final.jpg)

*Figure 10: Completed MAR MK3 autonomous service robot.*

## Lessons Learned

### Technical Development

- Improved my understanding of mechanical design
  and structural optimisation.
- Developed practical experience in designing
  robotic systems under strict dimensional constraints.
- Strengthened my CAD modelling and mechanical
  assembly skills.
- Gained experience in iterative prototyping,
  fabrication and mechanical troubleshooting.
- Developed a better understanding of design
  for manufacturing and assembly.
- Strengthened my knowledge of electrical power
  system design and component integration.
- Gained practical experience in cable management
  for rotating mechanical systems.
- Developed a better understanding of the interaction
  between mechanical, electrical and software systems.

### Professional Development

- Improved collaboration across mechanical,
  electrical and software development teams.
- Strengthened engineering problem-solving
  and decision-making skills.
- Developed better time and resource
  management skills.
- Learned the importance of balancing theoretical
  design with practical manufacturing limitations.
- Developed a better understanding of engineering
  trade-offs involving cost, development time
  and system reliability.

### Future Improvements

#### Swerve Drive System

Incorporate appropriately rated slip rings into
each swerve module to address cable tangling and
enable continuous steering rotation without
damaging the electrical connections.

#### Robotic Manipulator

Upgrade the existing 5-DOF robotic manipulator
to a minimum of 6 DOF to improve its dexterity
and flexibility when performing manipulation tasks.

#### Software Integration

Integrate MoveIt 2 into the ROS 2 control
architecture to facilitate motion planning,
collision avoidance and robotic arm control.

These improvements aim to enhance the overall
reliability, flexibility and maintainability
of the robotic system.
