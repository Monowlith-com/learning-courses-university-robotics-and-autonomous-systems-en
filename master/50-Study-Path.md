---
document_id: university_robotics_and_autonomous_systems_en:study-path
series_id: university_robotics_and_autonomous_systems_en:_index
series_part: 134
document_version: 1.0.79
created: '2026-11-22'
updated: '2026-11-27'
title: Study path
author: Stephan Kühn
document_type: Supporting material
project_name: Learning Courses
course: Robotics and Autonomous Systems
language: en
group: Supporting material
study_level: University
study_role: Study path
categories:
- Education/Learning Courses
- University/Robotics and Autonomous Systems
keywords:
- Study path
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-robotics-and-autonomous-systems-en
license: CC BY-NC-SA 4.0 International
---

# Study path {#study-path}

## Path through the course {#S1}

Review the mathematical prerequisites in the existing mathematics course. Start with the system and sensing problem before combining mechanical and geometric models.

1. [Robots as systems](30-M01-L01.md#S1). Identify system boundaries and test a simulated task.
2. [Mathematical tools for robotics](30-M02-L01.md#S1). Work with sensing directions, time series, covariance and objective functions.
3. [Mechanics and robot design](30-M03-L01.md#S1). Model loads, chassis, joints, stiffness and tool mounting.
4. [Actuation, drives and energy](30-M04-L01.md#S1). Compare mechanisms, drive limits and energy use in learning models.
5. [Coordinate frames and rigid motion](30-M05-L01.md#S1). Relate coordinate frames and represent rigid motion mathematically.
6. [Kinematics of serial robots](30-M06-L01.md#S1). Calculate joint angles and tool poses using forward and inverse kinematics.
7. [Dynamics and multibody systems](30-M07-L01.md#S1). Analyse equations of motion, forces and contact in multibody models.
8. [Robot control and motion tracking](30-M08-L01.md#S1). Analyse plants, discrete-time stability and motion tracking.
9. [Measurement systems and calibration](30-M09-L01.md#S1). Distinguish sensor errors, timing and uncertainty.
10. [Robot vision](30-M10-L01.md#S1). Examine cameras, image features and depth reconstruction.
11. [State estimation and sensor fusion](30-M11-L01.md#S1). Analyse Bayesian estimates and sensor faults.
12. [Mobile platforms and motion models](30-M12-L01.md#S1). Compute drive kinematics and odometry.
13. [Localisation, mapping and SLAM](30-M13-L01.md#S1). Evaluate pose hypotheses and map evidence.
14. [Software architecture and integration](30-M14-L01.md#S1). Test messaging contracts, timing and repeatability.

15. [Motion planning and trajectories](30-M15-L01.md#S1). Examine configurations, graphs and trajectories.
16. [Autonomous navigation and obstacle avoidance](30-M16-L01.md#S1). Combine global navigation, local response and recovery.
17. [Manipulation, grasping and workcells](30-M17-L01.md#S1). Model grasping through contact, pose and failure signals.
18. [Task planning and decision-making](30-M18-L01.md#S1). Turn tasks into verifiable states and decisions.
19. [Human–robot interaction and safety reasoning](30-M19-L01.md#S1). Evaluate interfaces, risk and privacy in context.
20. [Verification, simulation and validation](30-M20-L01.md#S1). Link tests with requirements and bounded evidence.
21. [Bachelor-level simulation project](30-M21-L01.md#S1). Complete a simulation project with baseline and evaluation.
22. [Nonlinear and optimal robot control](30-M22-L01.md#S1). Study nonlinear dynamics and optimal control.
23. [Graph-based estimation and spatial maps](30-M23-L01.md#S1). Explore factor graphs and visual–inertial estimates.
24. [Robot learning and sim-to-real](30-M24-L01.md#S1). Critically test learned policies and sim-to-real transfer.
25. [Planning under uncertainty and multi-robot systems](30-M25-L01.md#S1). Decide under uncertainty and across multiple robots.
26. [Master-level research project](30-M26-L01.md#S1). Combine research questions, replication and reporting.

## How the modules and profiles fit together {#S2}

The course comprises 32 modules. M1–M21 form the Bachelor core and project. The optional Bachelor tracks M27–M32 can be studied after their prerequisites, before or after M21; M22–M25 remain Master electives followed by research project M26. The optional Bachelor profiles are not prerequisites for the Master electives.

## Bachelor elective profiles {#S3}

Identifiers M27–M32 were appended to preserve existing M/L links. Curricularly they belong to the Bachelor pathway once prerequisites are satisfied, not after the Master project. Every profile is optional.

- [Humanoid and bio-inspired robotics](30-M27-L01.md#S1) – Humanoid robotics is documented as a Bachelor elective at the University of Lübeck. These four lessons build on existing rigid-body dynamics with balance, gait and morphology questions.
- [Medical and assistive robotics](30-M28-L01.md#S1) – Medical applications are listed among electives in the UC3M Bachelor. The lessons cover use boundaries, interaction and methodological evaluation, not medical instructions.
- [Robotics cybersecurity and networked systems](30-M29-L01.md#S1) – The Robotics and AI Bachelor in Koblenz names networked systems and cybersecurity as focus areas. This module adds threats, trust boundaries and recovery models to the existing software architecture course.
- [Embedded robotics and microcontrollers](30-M30-L01.md#S1) – Microprocessor engineering is documented as a Bachelor elective at Koblenz University of Applied Sciences. Topics include timing, electrical interfaces, buffers and watchdog tests.
- [Soft robotics and continuum robots](30-M31-L01.md#S1) – UC3M explicitly mentions soft robotics in its Bachelor scope, and ETH Zurich documents advanced soft robotics teaching. This elective Bachelor profile is our own curricular grouping.
- [Aerial, underwater and space robotics](30-M32-L01.md#S1) – Space robotics is explicitly included among UC3M electives. Aerial and underwater vehicle models are added as related application domains for comparison.

## Dependencies and self-assessment {#S4}

M1–M4 establish the common foundation. For manipulation and workcells, complete M5–M8 before M17; for mobile robotics, complete M9–M13 before M15–M16. M14 and M18–M20 connect these routes to software, task planning, and explicit safety and validation limits. Use M21 as an integrating exercise before advanced modules M22–M26. Elective profiles M27–M32 are not a mandatory linear continuation: select them according to the intended goal and each module's prerequisites.

After M1, draw a signal flow with sensor, controller and actuator; after M6, independently test a calculated pose. After M11, compare estimates with and without measurement noise. After M20, document one passing and one failing test. Repeat incorrect calculations without solutions and record assumptions, units and uncertainty. Simulation evidence does not authorise the operation of real robotic systems.

[Introduction](10-Introduction.md) · [Course overview](20-Overview.md)
