---
document_id: "university_robotics_and_autonomous_systems_en:introduction"
series_id: "university_robotics_and_autonomous_systems_en:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-26"
updated: "2026-11-26"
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

A robot is more than a motor attached to a moving mechanism. Its task emerges from the interaction of physical components, electrical energy, measurement, computation and motion. A transport robot, for example, is expected to deliver a package to a specified location. The system must not only be capable of moving but also determine where it is, which routes are available and when its movement needs to stop. Robotics studies how these individual functions combine into a technical system whose behaviour can be examined and tested.

The development of this discipline connects the history of mechanisation and industrial automation with the evolution of digital computers, sensors and control methods. In industrial manufacturing, repeatable motion became an important application. Today, researchers and engineers also investigate mobile platforms, grippers, assistive systems and robots for environments that are difficult to access. In many such tasks, the environment cannot be predicted completely. This makes information processing as important as the design of the mechanism itself.

## How a robot performs its task {#S2}

A sensor measures part of the state of a machine or its surroundings. A computer processes these measurements and determines commands for actuators. The actuators influence the mechanism, whose motion can then be measured again. This feedback makes it possible to account for differences between desired and observed behaviour. A robot arm, for example, requires different control objectives when following a path than when touching an object with a specified force. The textbook Modern Robotics describes these different objectives and the associated electromechanical block model.

Autonomy extends this perspective to the selection of appropriate actions within a defined assignment. It is not equivalent to general human judgement. An autonomous system might decide to choose another route when it detects an obstacle. Its decision nonetheless depends on the available information, permitted actions and assumed boundaries of the environment. Incomplete or delayed measurements can impair the quality of the decision.

## Applications and limitations {#S3}

In manufacturing facilities, repeatability, accuracy and reliable transfers are often priorities. Mobile robots in warehouses additionally need maps, orientation and coordination. Assistive robotics introduces particular requirements for interaction with people. Underwater and space systems must cope with difficult communication conditions and limited energy. In walking or flying robots, moreover, not every motion can be controlled directly through an individual actuator. MIT's Underactuated Robotics teaching materials illustrate why these physical constraints create distinctive modelling and control problems.

The central question is not simply whether a method works under ideal conditions. Its assumptions, measurement quality and response to disturbances also matter. A convincing simulation result, for example, does not establish that a physical machine is safe under all operating conditions. Technical responsibility requires identifying the boundaries of an investigation and connecting observations to criteria that can be tested.

## What this course teaches {#S4}

The course progresses from systems thinking through mathematics, mechanics and actuation to kinematics, dynamics and control. Building on these foundations, learners assess measurement data, estimate positions, plan motion and connect software components. Advanced topics include nonlinear methods, uncertainty and learning-based robotics. Elective profiles offer opportunities to compare specialised applications from a technical perspective.

The essential objective is to explain relationships and independently check models. Anyone creating a calculation or simulation should also be able to explain which quantities are measured, which assumptions apply and which conclusions can legitimately be drawn from the results. These skills matter in technical professions, scientific investigations and critical assessments of everyday automation.

[Course overview](20-Overview.md) · [Study path](50-Study-Path.md)

## Sources (external) {#S5}

- [Lynch and Park – Modern Robotics, 11.1 Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/) · Transcript: control objectives, measurement feedback and electromechanical block model · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [MIT – Underactuated Robotics](https://underactuated.mit.edu/) · Contents, chapters 1–5: actuation constraints and models for motion and control · Last accessed: 2026-11-22 · Content verified: 2026-11-26
