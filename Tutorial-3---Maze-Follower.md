# SIMTWO  Tutorial 3 -  Maze Follower

## Tutorial Goal

### By the end of this tutorial you should have successfully:
* Implement a maze follower.
* Understand next challenges.


### Further questions?

For any improvements, suggestions and further enquiries please contact Prof. Paulo Costa (paco@fe.up.pt) or visit the SimTwo website.

### Pdf version
You can also download the Tutorial PDF version below.
[Tutorial_3_SIMTWO.pdf](https://github.com/RWTH-EBC/AixLib/files/2381140/Tutorial_3_SIMTWO.pdf)

## Tutorial

### 1.Maze follower introduction

The sensors used on maze follower robot are commonly ultrasonic sensors, which consist on sending a chirp and measuring its echo, from the time it takes to detect the echo it is possible to determine the distance to the object (this case the wall in the maze).
![tutorial3_p1_1](https://user-images.githubusercontent.com/42267719/45519821-bb567c80-b7ae-11e8-97c2-7ae31b5996d4.PNG)
[Image source](http://pubs.sciepub.com/automation/3/3/6/)

The logic for controlling the robot, based on following the wall, consists in defining a set distance from the way (see figure below). The distances mentioned below are measure based on the robot sensor’s angle, which its how the robot detects the wall.
![tutorial3_p1_2](https://user-images.githubusercontent.com/42267719/45519868-e9d45780-b7ae-11e8-8e9f-965000d0e609.PNG)


### 2. Maze Follower

This section will show how to implement a maze follower with the following functions :
* Follow wall;
* Rotate (90 or 180 degrees);
* Run forward in maze;
* Build maze map.

**Step 1:** Load the desired robot and the track “micromouse”.

**Step 2:** Decide wether the robot will follow the left or the right wall - This tutorial will show the example for **left** wall.

**Step 3:** Define the distance which the robot should keep from the wall. The 3 sensors used for the maze follower are set at 90 degrees apart (left image). Note: _The way the distance is defined will depend on the position of the sensors (right figure below)._

![tutorial3_p1_3](https://user-images.githubusercontent.com/42267719/45520271-7af7fe00-b7b0-11e8-9410-9fdb7cce9688.PNG)

**Step 4:** 
In order for the robot to successfully navigate through the maze it was necessary to define states for the robot control code to switch between, including the condition for switching. This stops the robot, for example, from getting stuck in a dead end or intersection. The figure below shows the state machine defined and the steps are explained in further detail in steps 6 to 11.
<img width="727" alt="tutorial3_p1_4" src="https://user-images.githubusercontent.com/42267719/45520305-a549bb80-b7b0-11e8-86f6-55bd3b854251.png">

**Step 5:** Declare all variables used in the code.

![tutorial3_p1_5](https://user-images.githubusercontent.com/42267719/45520324-bd213f80-b7b0-11e8-852c-2b8b1ba5bbb8.PNG)

**Step 6:** State 1 - Follow wall (left wall)
This state sets the robot to follow the left wall, focusing mainly on the measurement of the left sensor. Unlike the line follower (Tutorial 1), the sensors are only 3 set 90 degrees

![tutorial3_p1_6](https://user-images.githubusercontent.com/42267719/45520393-18ebc880-b7b1-11e8-913e-bb2bf614889d.png)

**Step 7:** State 2 - Forward line
This state is for allowing the robot to adjust its actual distance (d) to the specified distance to the wall (see figure below).
This state is for allowing the robot to adjust its actual distance (d) to the specified distance to the wall (see figure below).

![tutorial3_p1_7](https://user-images.githubusercontent.com/42267719/45520868-45084900-b7b3-11e8-9adb-b6fc66dd0df5.PNG)

**Step 8:** State 3 - Rotate
The rotation state is supported by the Orientation function (Step 12), which defines which way the robot will rotate in relation to the orientation and obstacles (wall) detected.
![tutorial3_p1_8](https://user-images.githubusercontent.com/42267719/45520446-62d4ae80-b7b1-11e8-9585-58a11adf4a74.png)

**Step 9:** State 4 - Single frame
This state was created for making sure the robot does not get stuck after a rotations (see figure below). For this reason it is connected to the state 3 (see state machine in Step 4).

<img width="410" alt="tutorial3_p1_9" src="https://user-images.githubusercontent.com/42267719/45520481-78e26f00-b7b1-11e8-8db2-c71cc9367313.png">

![tutorial3_p1_10](https://user-images.githubusercontent.com/42267719/45520487-7d0e8c80-b7b1-11e8-8638-07ce429a35f8.png)

**Step 10:** State 5 - Rotate 180 deg
This state is meant for getting the robot out of dead ends (see figure on the right).

![tutorial3_p1_11](https://user-images.githubusercontent.com/42267719/45520560-d080da80-b7b1-11e8-8d8c-b445f97d6f7d.PNG)

**Step 11:** State 6 - Manual Stop
When the button in the sheet window is selected to stop the robot.

![tutorial3_p1_12](https://user-images.githubusercontent.com/42267719/45520597-f312f380-b7b1-11e8-9566-ea218da6d0dd.png)

**Step 12:** Robot orientation function - This function is used:  1) As the basis for building the map; 2) Support for the rotation function. **Note:** _As mentioned in Tutorial 1, the XY axis of the simulation environment is used as the basis for the robot orientation (see figure below)._
The maze walls for each cell are assigned a number, according to the orientation, as demonstrated in the figure below. These numbers were assigned to ensure that there is an unique sum of the numbers for each wall structure.

<img width="507" alt="tutorial3_p1_13" src="https://user-images.githubusercontent.com/42267719/45520639-2ce3fa00-b7b2-11e8-84e0-9f493a771723.png">

![tutorial3_p1_14](https://user-images.githubusercontent.com/42267719/45520640-30778100-b7b2-11e8-8ca6-63b4bdba63e8.PNG)

**Step 13:** Building the maze map 
The principle for this step is based on 3 facts: 
* 1) The maze can be thought of as a sheet (see figure below)
* 2) The dimensions of the maze are known (16x16 squares - positions 0 to 15); 
* 3)The robot starting point and maze layout are known (0,0).

<img width="306" alt="tutorial3_p1_15" src="https://user-images.githubusercontent.com/42267719/45520690-6fa5d200-b7b2-11e8-98d2-bc400732bc12.png">

Knowing the dimensions it is possible to save the information about the maze in the form of a table with corresponding values to where walls are as shown in step 12.

![tutorial3_p1_16](https://user-images.githubusercontent.com/42267719/45520692-73395900-b7b2-11e8-88c4-d30ef75a4af9.png)

**Step 14:** Control function - generic. Following the same principles explained in Tutorial 2 (including increasing the speed in a stretch).
![tutorial3_p1_17](https://user-images.githubusercontent.com/42267719/45520733-a845ab80-b7b2-11e8-8517-d78ca4200d38.png)

**Step 15:** “Printing” the code status and information on the Sheet Window.
Below is an overview of the information sent to the Sheet window, which similar to previous tutorials ( tutorial 2) is meant to help debugging but also to simplify the information output from the running code.

![tutorial3_p1_18](https://user-images.githubusercontent.com/42267719/45520753-c1e6f300-b7b2-11e8-9104-f75e623395ed.PNG)

This is done following the same logic explained in Tutorial 2 (Line Follower). For setting the starting
position of the robot in the maze, see the code below.

![tutorial3_p1_19](https://user-images.githubusercontent.com/42267719/45520780-d88d4a00-b7b2-11e8-98d7-38523ea8ffaf.png)

**Step 16:** Reset values once robot is stopped (pressing Sheet window push button).
![tutorial3_p1_20](https://user-images.githubusercontent.com/42267719/45520810-fb1f6300-b7b2-11e8-944c-4728bf961056.PNG)



