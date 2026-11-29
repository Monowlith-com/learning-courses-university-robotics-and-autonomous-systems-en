---
document_id: "university_robotics_and_autonomous_systems_en:introduction"
series_id: "university_robotics_and_autonomous_systems_en:_index"
series_part: 1
document_version: "0.1.1"
created: "2026-11-26"
updated: "2026-11-29"
title: "Introduction – Robotics and Autonomous Systems"
author: "Stephan Kühn"
document_type: "Companion material"
project_name: "Learning Courses"
course: "Robotics and Autonomous Systems"
language: "en"
group: "Companion materials"
study_level: "University"
study_role: "Subject introduction"
categories: ["Education/Learning Courses", "University/Robotics and Autonomous Systems"]
keywords: ["Robotics and Autonomous Systems", "Introduction", "Robotics and Autonomous Systems"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-robotics-and-autonomous-systems-en"
license: "CC BY-NC-SA 4.0 International"
---
# Introduction – Robotics and Autonomous Systems {#introduction}

## From machines to systems that act {#S1}

A robot is more than a motor attached to a moving mechanism. Its task emerges from the interaction of physical components, electrical energy, measurement, computation and motion. A transport robot, for example, is expected to deliver a package to a specified location. The system must not only be capable of moving but also determine where it is, which routes are available and when its movement needs to stop. Robotics studies how these individual functions combine into a technical system whose behaviour can be examined and tested. Autonomous systems select actions within assigned goals using available information; they need not be robots, as when a system controls purely digital processes. Conversely, a robot need not be autonomous.

## Why robotics and autonomy matter {#S6}

Robots can undertake physically demanding, hazardous or repetitive tasks. In research, they help investigate inaccessible environments. Autonomy matters particularly when a person cannot specify every individual movement. Reliability, energy demand and interaction with people help determine whether a deployment is actually useful.

## From industrial robots to mobile autonomy {#S7}

The development of this discipline connects the history of mechanisation and industrial automation with the evolution of digital computers, sensors and control methods. In industrial manufacturing, repeatable motion became an important application. Today, researchers and engineers also investigate mobile platforms, grippers, assistive systems and robots for environments that are difficult to access. In many such tasks, the environment cannot be predicted completely. This makes information processing as important as the design of the mechanism itself. The Unimate deployed at General Motors in 1961 illustrates early programmable industrial automation. SRI’s Shakey research project (1966–1972) combined mobile movement with perception and planning. These examples illustrate different directions of development: repeatable motion sequences and action adapted to circumstances.

## Central questions: perception, decisions and action {#S8}

Autonomy extends this perspective to the selection of appropriate actions within a defined assignment. It is not equivalent to general human judgement. An autonomous system might decide to choose another route when it detects an obstacle. Its decision nonetheless depends on the available information, permitted actions and assumed boundaries of the environment. Incomplete or delayed measurements can impair the quality of the decision. How can a system determine its position despite measurement errors? Which motions are physically possible, which can reach the goal without collision, and when should the system stop or request assistance?

## Foundations and subfields {#S9}

Kinematics describes geometric relationships between joints and tool pose; dynamics connects forces and motion. Perception and state estimation combine sensor data with a model of the system. Motion planning searches for feasible paths or time-dependent trajectories, while control influences actual motion. Task planning determines which constituent actions are required to complete an assignment. Interfaces connect these levels.

## How a robot performs its task {#S2}

A sensor measures part of the state of a machine or its surroundings. A computer processes these measurements and determines commands for actuators. The actuators influence the mechanism, whose motion can then be measured again. This feedback makes it possible to account for differences between desired and observed behaviour. A robot arm, for example, requires different control objectives when following a path than when touching an object with a specified force. The textbook Modern Robotics describes these different objectives and the associated electromechanical block model. Models, simulations and experiments complement one another: a planned path, for example, can be checked against real position measurements. Reproducible measurement conditions and documented deviations allow methods to be compared.

## Applications and limitations {#S3}

In manufacturing facilities, repeatability, accuracy and reliable transfers are often priorities. Mobile robots in warehouses additionally need maps, orientation and coordination. Assistive robotics introduces particular requirements for interaction with people. Underwater and space systems must cope with difficult communication conditions and limited energy. In walking or flying robots, moreover, not every motion can be controlled directly through an individual actuator. MIT's Underactuated Robotics teaching materials illustrate why these physical constraints create distinctive modelling and control problems.

## Connections with other disciplines {#S10}

Mechanical engineering contributes mechanical design and dynamics; electrical engineering and sensing enable actuation, measurement and energy supply. Computer science contributes algorithms, software architectures and data processing. Mathematics connects modelling, optimisation and probability. Human–technology interaction and safety engineering examine the use and risks of the complete system, not just individual algorithms.

## Current challenge: measurable reliability {#S11}

The central question is not simply whether a method works under ideal conditions. Its assumptions, measurement quality and response to disturbances also matter. A convincing simulation result, for example, does not establish that a physical machine is safe under all operating conditions. Technical responsibility requires identifying the boundaries of an investigation and connecting observations to criteria that can be tested. Mobile manipulators that must position a tool relative to a target while their platform moves are particularly challenging. NIST investigates measurement methods and standardised tests for this purpose under varying environmental conditions. A measured positioning error under defined conditions provides limited evidence of performance, not a general guarantee of safety.

## Outlook: testable autonomous systems {#S4}

The essential objective is to explain relationships and independently check models. Anyone creating a calculation or simulation should also be able to explain which quantities are measured, which assumptions apply and which conclusions can legitimately be drawn from the results. These skills matter in technical professions, scientific investigations and critical assessments of everyday automation. The [course overview](20-Overview.md) presents the learning path based on these ideas; the [study path](50-Study-Path.md) provides additional guidance.

## Sources (external) {#S5}

- [Lynch and Park – Modern Robotics, 11.1 Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/) · Transcript: control objectives, measurement feedback and electromechanical block model · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [MIT – Underactuated Robotics](https://underactuated.mit.edu/) · Contents, chapters 1–5: actuation constraints and models for motion and control · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [IFR – Robot History](https://ifr.org/robot-history) · 1961 and 1972 entries: industrial automation and mobile research robotics · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [NIST – Mobile Robotics Systems Research and Standard Test Methods](https://www.nist.gov/el/intelligent-systems-division-73500/mobile-robotics-systems-research-and-standard-test-methods) · Sections on mobile manipulators and A-UGVs: performance metrics and test conditions · Last accessed: 2026-11-29 · Content verified: 2026-11-29
