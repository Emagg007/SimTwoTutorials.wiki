# SIMTWO  Tutorial 2 -  Line Follower

## Tutorial Goal

### By the end of this tutorial you should have successfully:
* Implement a simple line follower;
* Implement line follower with decision blocks.

### Further questions?

For any improvements, suggestions and further enquiries please contact Prof. Paulo Costa (paco@fe.up.pt) or visit the SimTwo website.

### Pdf version
You can also download the Tutorial PDF version below.

[Tutorial_2_SIMTWO.pdf](https://github.com/RWTH-EBC/AixLib/files/2380896/Tutorial_2_SIMTWO.pdf)

## Tutorial

### 1. Line Follower Introduction

The sensors used on line follower robots are called IR Sensors (Infrared), which are  composed of an infrared transmitter and receiver (see figure below).

![tutorial2_1](https://user-images.githubusercontent.com/42267719/45514321-f64fb480-b79c-11e8-9e93-58a7c6be6d0d.png)
[Source](https://robu.in/product/ir-infrared-obstacle-avoidance-sensor-module/)

The Line Follower is a type of robot which usually follows a black line on a white background, but in SIMTWO, the robot follows a white line on a black background. The figures below show the logic principle implemented in SIMTWO (first two images) and commonly applied in real world robots (second two images).

![tutorial2_4](https://user-images.githubusercontent.com/42267719/45514837-6ca0e680-b79e-11e8-8d4b-2536412c361f.PNG)

![tutorial2_5](https://user-images.githubusercontent.com/42267719/45514856-7aef0280-b79e-11e8-96f3-e6abf8171da4.PNG)
[Source (top image)](https://www.electronicshub.org/arduino-line-follower-robot/)

The figure below shows the different linear and angular speeds which exist on the robot used for the line follower (AVG).
![tutorial2_6](https://user-images.githubusercontent.com/42267719/45515008-e2a54d80-b79e-11e8-8c1f-728d49770567.PNG)

The working logic of the Line Follower is captured in the figure below, for an example of a robot with only 2 pairs of IR sensors. For the robot to go forward both sensors are active. Once of the sensors is off (does not detect the line), the robot must turn to the left or right if, the right sensors is of or the left sensor is off, respectively. The same logic is applied to robots with a higher number of sensors, which is the case of the “AVG” robot used in SIMTWO.

![tutorial2_7](https://user-images.githubusercontent.com/42267719/45515011-e507a780-b79e-11e8-9593-ae4a06401a01.PNG)
[Source](http://www.ermicro.com/blog/?p=1908)

![tutorial2_8](https://user-images.githubusercontent.com/42267719/45515112-239d6200-b79f-11e8-9803-3ca4215ad7ff.PNG)

Before starting, just a few Pascal language syntax explanations (for further information refer to [Link](https://www.tutorialspoint.com/pascal/pascal_basic_syntax.htm))
* Procedure = Instructions with no return value
* Function = Procedure with return value    <img width="366" alt="tutorial2_9" src="https://user-images.githubusercontent.com/42267719/45515281-9c042300-b79f-11e8-94f5-800508d8cde0.png">
* Pascal statements = each statement defines a job for the program. For examples:
  - <img width="322" alt="tutorial2_10" src="https://user-images.githubusercontent.com/42267719/45515377-e2f21880-b79f-11e8-9a33-8a9fd9c9461d.png">
* Arrays - data structure to declare arrays: <img width="603" alt="tutorial2_11" src="https://user-images.githubusercontent.com/42267719/45515458-1fbe0f80-b7a0-11e8-8c19-dfd69efd7827.png">
* Reserved words in Pascal  (“result” is a reserved word in functions of Pascal) 
  - <img width="609" alt="tutorial2_12" src="https://user-images.githubusercontent.com/42267719/45515501-3bc1b100-b7a0-11e8-8749-c1228274d05e.png">

The motor characteristics are defined in the robot XML file (covered in step 3 in section 5
of Tutorial 1). This allows the user to change the motor to fit a specific characteristic of a
real piece of equipment.
The robot control is done in the “Code Editor” window and is written in Pascal. Some of
the variable values can be printed on the “Sheet” window, including buttons with
commands defined in the control editor.

### 2. Line Follower 1 (simple)


### 3. Line Follower 2


