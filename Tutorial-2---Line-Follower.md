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
* Function = Procedure with return value   
  - <img width="366" alt="tutorial2_9" src="https://user-images.githubusercontent.com/42267719/45515281-9c042300-b79f-11e8-94f5-800508d8cde0.png">
* Pascal statements = each statement defines a job for the program. For examples:
  - <img width="322" alt="tutorial2_10" src="https://user-images.githubusercontent.com/42267719/45515377-e2f21880-b79f-11e8-9a33-8a9fd9c9461d.png">
* Arrays - data structure to declare arrays: 
  - <img width="603" alt="tutorial2_11" src="https://user-images.githubusercontent.com/42267719/45515458-1fbe0f80-b7a0-11e8-8c19-dfd69efd7827.png">
* Reserved words in Pascal  (“result” is a reserved word in functions of Pascal) 
  - <img width="609" alt="tutorial2_12" src="https://user-images.githubusercontent.com/42267719/45515501-3bc1b100-b7a0-11e8-8749-c1228274d05e.png">

The motor characteristics are defined in the robot XML file (covered in step 3 in section 5
of Tutorial 1). This allows the user to change the motor to fit a specific characteristic of a
real piece of equipment.
The robot control is done in the “Code Editor” window and is written in Pascal. Some of
the variable values can be printed on the “Sheet” window, including buttons with
commands defined in the control editor.

![tutorial2_13](https://user-images.githubusercontent.com/42267719/45515864-521c3c80-b7a1-11e8-8876-78e62a280aa3.PNG)


### 2. Line Follower 1 (simple)

This is an example of implementation of a simple line follower, to just be able to follow the line during straights and bends.

**Step 1:** Create new folder or, select the robot and track (for further info please refer to Tutorial 1 for this step).

**Step 2:** Define the main robot control structure -“TControl”
![tutorial2_14](https://user-images.githubusercontent.com/42267719/45516848-572ebb00-b7a4-11e8-9832-c0273d0300ba.png)

**Step 3:** Declare the global variables used (if known. otherwise wile writing the code, fill in this section with the defined variables)
![tutorial2_15](https://user-images.githubusercontent.com/42267719/45516910-72012f80-b7a4-11e8-820b-dcd6d74f6fbe.png)

**Step 4:** Defining the startRun and Stop Functions. As mentioned in the previous section, in Pascal “Procedure” is a function without a return value.
![tutorial2_16](https://user-images.githubusercontent.com/42267719/45516993-b8ef2500-b7a4-11e8-95ac-3d66363b179a.png)

“RC” stands for RobotControls (defined in step 1), which is called to set the values for V1 and V2 as zero.

**Step 5:** Interpreting the sensor values, which will be used for the control function.
Note: For this scenario, although the robot contains 2 rows of 6 sensors, only 1 row is being considered

<img width="542" alt="tutorial2_17" src="https://user-images.githubusercontent.com/42267719/45517028-d45a3000-b7a4-11e8-97f5-a9a9bd5172be.png">

The robot wheel speeds are defined by the RC.V1 and RC.V2 functions at the end of the code. These will set the speed values for V1 and V2, allowing the robot to go straight, rotate or follow a curve, based on the mean value of the sensors (as shown in the figure above).

![tutorial2_18](https://user-images.githubusercontent.com/42267719/45517106-07042880-b7a5-11e8-9e01-9b067adbfb2d.png)

V = 150 and W=-75 are set as standard and are changed by the sensor values, which are calculated as a percentage of these values based on which sensors are active.

**Step 6:** Control function.
![tutorial2_19](https://user-images.githubusercontent.com/42267719/45517179-36b33080-b7a5-11e8-9a09-f27a85ae4fae.png)

**Step 7:** Instructions
![tutorial2_20](https://user-images.githubusercontent.com/42267719/45517212-4d598780-b7a5-11e8-8261-bd743d8dbae2.png)

**Step 8:** Defining pressed buttons and printed values on the window sheet.
![tutorial2_21](https://user-images.githubusercontent.com/42267719/45517246-6b26ec80-b7a5-11e8-8a16-b86ca6969cf5.png)

**Step 9:** Initialisation functions.
These functions definite the starting conditions for the robot functions, which is “cmStop” and the windows sheet value as “standby”. As described in the comments this is the first function to run. The software allows for more than one robot, but for this example we are only using one robot with number “0” (following the same numbering logic as the sensors).

![tutorial2_22](https://user-images.githubusercontent.com/42267719/45517271-7ed25300-b7a5-11e8-8b99-19c4cb79fb5c.png)

Note: The function “Tcontrols” is defined in such a way that the same “V1” and “V2” variables are changed throughout the whole control code.


### 3. Line Follower 2

The difference from the line Follower 1, are: 
* 1) Curve tackling improvement/optimisation; 
* 2) acceleration for straight sections on tracks.
* 3) 2 Lines of sensors being used (2 x 6)

**Step 1:** Create new folder or, select the robot and track (for further info please refer to Tutorial 1 for this step).

**Setp 2:** Follow the steps in section 2.

**Step 3:** Adapt the sensor information, to use the layout of the 2 lines (2 lines x 6 sensors) - Import both sensor lines information.

![tutorial2_23](https://user-images.githubusercontent.com/42267719/45517380-e25c8080-b7a5-11e8-8f2a-f177ece4d510.png)

**Step 4:** Adapt the sensor information, to use the layout of the 2 lines (2 lines x 6 sensors) - Calculating a new mean value for the sensors and V1 and V2 speed.

<img width="556" alt="tutorial2_24" src="https://user-images.githubusercontent.com/42267719/45517383-e6889e00-b7a5-11e8-96f9-9d90e55426bb.png">
![tutorial2_25](https://user-images.githubusercontent.com/42267719/45517433-061fc680-b7a6-11e8-91fa-b3f9323c3347.png)

 **Step 5:** Improved curve tackle - once a rotation has started the robot will complete it.
![tutorial2_26](https://user-images.githubusercontent.com/42267719/45517533-5e56c880-b7a6-11e8-8609-c5021b127a24.png)

 **Step 6:** Create a running condition which allows the robot to identify and run faster in stretches.
![tutorial2_27](https://user-images.githubusercontent.com/42267719/45517536-6151b900-b7a6-11e8-9eb7-7b9e082cd631.png)