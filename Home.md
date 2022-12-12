## Welcome to our ME133a project wiki!

This portion of the report serves to give more detail about the code structure from an objective/documentation perspective. For more analysis and discussion, see the report.

Intended order (sidebar only orders alphabetically)
* Theory - [Trajectories and Path Planning Algorithms](https://github.com/harnett1/me133a/wiki/Trajectories-and-Path-Planning-Algorithms)
* Meat of tracking/hitting - [trackgui Package](https://github.com/harnett1/me133a/wiki/trackgui-Package)
* Subset motion of tracking - [drivemotion Package](https://github.com/harnett1/me133a/wiki/drivemotion-Package)
* Additional nodes - [bounce Package](https://github.com/harnett1/me133a/wiki/bounce-Package)
* Executable - [gazebo_bounce.launch.py Launch File](https://github.com/harnett1/me133a/wiki/gazebo_bounce.launch.py-Launch-File)
* CAD - [XACRO and URDF Files](https://github.com/harnett1/me133a/wiki/XACRO-URDF-Files)

## Introduction

### Our GOURD-geous robot: An Overview of the Design of and Challenges with Creating a Squash-Playing Robot

Everyone on our team (except for Sravani and Shwetha) is a student athlete. From lifting weights to making baskets, we sportspersons are surrounded by examples of human actions that can be translated into robot actions. As we got further into our 133 coursework, we started unconsciously noticing the parallels between the actions of athletes and the actions we were forcing our robot arms to perform in class. From the parabolic motion of hands releasing a basketball to the fast underhanded swing of a squash racket, we were seeing cubic splines everywhere!

As generally athletic people, we wanted to apply our knowledge of kinematics, trajectories and DOFs we learned in class to a project of interest to our daily lives. Specifically, we chose to simulate a single-player game of squash. Our robot is intended to be able to hit a ball and track the movement of the ball so that it can hit the ball after it bounces off the wall. The robot should be able to play indefinitely and strategically select when to attempt hitting the ball based on. One of the most difficult parts of our project was figuring out when the robot should hit the ball or let it go, from both a distance perspective (can our robot actually reach the ball?) and a timing perspective (how can we get the most accurate information about the ball’s position?). Our features of polynomial interpolation and the outer+inner sphere tracking method are some of our outstanding features.

Using Solidworks, we designed a 7 DOF robotic arm with a paddle on the end to simulate a squash racket. We converted this CAD model into an URDF and loaded it into Gazebo, which we partly chose over RVIZ to add another layer of complexity to our project. We also wanted to use Gazebo because we wanted to have some of the more complicated physics, such as the effects of gravity and bouncing, pre-calculated for us so that we could focus on the math involved with planning our trajectories and have a more realistic simulation.