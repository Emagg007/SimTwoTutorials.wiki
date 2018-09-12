# SIMTWO  Tutorial 1 -  Getting started


## Tutorial Goal

### By the end of this tutorial you should have successfully:

* Installed SIMTWO;
* Know how to organise the files in the SIMTWO structure;
* Understand the content in the different windows in SIMTWO;
* Understand the basic overview behind the robot editor and scene editor.

### Further questions?

For any improvements, suggestions and further enquiries please contact Prof. Paulo Costa (paco@fe.up.pt) or visit the SimTwo website (Link SimTwo on page 2).


### Pdf version
You can also download the Tutorial PDF version below.

[Tutorial_1_SIMTWO.pdf](https://github.com/RWTH-EBC/AixLib/files/2374994/Tutorial_1_SIMTWO.pdf)


## Tutorial
### 1. Installing SIMTWO
SIMTWO can de downloaded from the link below, by selecting “SimTwo.zip”. It does not required any installation, just unzipping the files and running the SimTwo application file.

This version (03/09/2015) does not support MAC operating system, so to be able to run this Tool it is necessary to run it on a Windows virtual machine. There are various available, but one free option is “Virtual Box” by Oracle (link below).

Link SimTwo: https://paginas.fe.up.pt/~paco/wiki/index.php?n=Main.SimTwo
Link Virtual Box: https://www.virtualbox.org/

![tutorial1_1](https://user-images.githubusercontent.com/42267719/45423936-d5983980-b68c-11e8-9f8e-88caa19630ca.PNG)

### 2. SIMTWO Overview

The SimTwo link above contains a more overview, which is partially covered in this document but with a more tutorial/how to perspective.
After launching the SimTwo application, there are several windows which open. Thedifferent windown functions are explained below. Details on how to edit are covered in the following sections.

![tutorial1_2](https://user-images.githubusercontent.com/42267719/45424065-3f184800-b68d-11e8-9dda-7bb9624798ee.PNG)

Each scene is contained in a folder, with the robot being used. Whenever creating a new track, it is good practice to make a copy of the base robot and track combo, in case any mistakes are made. It is enough to copy the folder and then re-load it to make changes.

![tutorial1_3](https://user-images.githubusercontent.com/42267719/45424083-4e979100-b68d-11e8-8250-477bec839b3b.PNG)

It is also possible to have multiple tracks and robots in the same folder, in which case you should make sure in each of the editors the correct name is being called - this is explained in section 3.

### 3. Scene editor

Link to XML structure explanation: https://www.w3schools.com/xml/default.asp

Before editing a scene or track its important to take into account the following information.
A scene is a combination of the robot, track, things and obstacles defined for it, as demonstrated in the figure below.

![tutorial1_4](https://user-images.githubusercontent.com/42267719/45425520-84d70f80-b691-11e8-81f3-849c847aad48.PNG)

For each object it is necessary to define the following properties:
 * ID (Identifier)
 * size (in x, y and z, units in meters)
 * pod (Position of the centre of mass in x, y and z, unit in meters)
 * rot_deg (orientation for each axis x, y and z, in degrees)
 * color_rgb (color based on the rgb system, for each R, G and B in 8 bit)
 * mass (object mass in Kg)

The basic types of objects are:
 * cuboid (parallelepiped)
 * cylinder (cylinder)
 * sphere
 * belt
 * sensor (e.g. infra-red distance sensor)

![tutorial1_5](https://user-images.githubusercontent.com/42267719/45425603-c36cca00-b691-11e8-9c95-6d86692bdb5a.PNG)


### 4. Track editor

Editing a track follows a cyclical order:

![tutorial1_6](https://user-images.githubusercontent.com/42267719/45425681-fe6efd80-b691-11e8-9d6d-825132fb617b.PNG)

**Step 1:** Make sure you have a copy of the base track you want to edit (unless starting one from scratch). You can edit the name after copying.
As mentioned in section 2.
![tutorial1_7](https://user-images.githubusercontent.com/42267719/45425738-2a8a7e80-b692-11e8-94fd-6f7b21539baf.PNG)

**Step 2:** Launch SimTwo. This will open the last used Scene.
![tutorial1_8](https://user-images.githubusercontent.com/42267719/45425764-3a09c780-b692-11e8-86a5-6b6b0287fd69.PNG)

**Step 3:** On the “Scene” editor window select “change”, which will open a new window (“Choose scene”) and then select the scene (in this example is the copy).

![tutorial1_9](https://user-images.githubusercontent.com/42267719/45425805-5443a580-b692-11e8-8747-d6d41c32db65.PNG)

**Step 4:** Creating a circle.

_Note:_ The track and objects are located along the y and x axis coordinates. While the z axis give the hight of objects (used for example, for defining robot sections or objects hight). Each square on the plane is 1 unit (1 meter).

![tutorial1_10](https://user-images.githubusercontent.com/42267719/45425838-66254880-b692-11e8-9302-d5bdf4474358.PNG)

The circle is made out of 2 arcs centred in (0,0) and out of angle 180 degrees (See figure above on the left). Parameters of the arc are the line, which requires you to define the inner and outer radius so the track can be seen. The track is defined between the `track>` and `/track>`.

![tutorial1_11](https://user-images.githubusercontent.com/42267719/45426001-d59b3800-b692-11e8-893f-835e2d56bf35.PNG)

**Step 5:**  Every time changes are made, to see it is necessary “Rebuild scene” and SmTwo will close and reload with the changes. This will however overwrite the opened file (hence the reference in step 1 to make a copy).

![tutorial1_12](https://user-images.githubusercontent.com/42267719/45426078-1430f280-b693-11e8-9c6c-4183b3015d30.PNG)


**Step 6:** Creating more complex tracks like. 
On the same folder you can save various tracks. To load a specific one, you must know what you called it and define it in the “scene.xml” page in the XML Scene editor window. Every time this is change you are required to “rebuild” (step 5).

![tutorial1_13](https://user-images.githubusercontent.com/42267719/45426161-5e19d880-b693-11e8-9e77-a8ec74eb2ac1.PNG)


### 5. Robot editor overview
A robot in SimTwo is composed by a system of rigid bodies, electric motors and propellers. The dynamics related to each of the components is simulated based on their physical properties like:
* Shape
* Mass and moment of inertia 
* Forces from friction between the bodies
* Elasticity

Certain typical articulations (axis, universal joints and rail) are explicitly defined and can be linked to an actuator and sensors.

SimTwo is a realistic simulation environment where it is possible to implement the following types of robots:
* Mobile robots with different combinations
  - Differential 
  - With omnidirectional wheels
 * Manipulators
 * Quadrupeds
 * Humanoids
 * Other types of terrestrial robot which can be described by a combination of rotating articulations and classical wheels/omnidirectional
 * Vehicles lighter than air or without propellers for propulsion 

There are various layers in SimTwo which allow to define the robot and are available in the Robot tab (as shown on the figure below).

![tutorial1_14](https://user-images.githubusercontent.com/42267719/45426595-90780580-b694-11e8-992d-307b8a465f8e.PNG)

**AVG Robot used in Tutorials 2 and 3**

**Step 1:** Robot shapes - This is made out of combining basic shapes together, as illustrated below. The “AVG” robot is a combination between cylinders and parallelepipeds. 

![tutorial1_15](https://user-images.githubusercontent.com/42267719/45426652-ba312c80-b694-11e8-85c1-8b321bf4be3b.PNG)

![tutorial1_16](https://user-images.githubusercontent.com/42267719/45426669-c9b07580-b694-11e8-91c5-2f8d37370bdc.PNG)

These robot shapes is defined under the '<Solids>' section of the code (Refer to Annex I)

**Step 2:** The robot dimensions are defined separately by variables, inside the “<defines>” section
of the code. To make it easier to edit the robot (Refer to Annex I).

**Step 3:** Shells - Define where the robot servo is and in the special case of this robot, a special
“slide pad” for the caster pole, this will give this shape almost no resistance as it is supposed to
only be for balancing the robot shape (as mentioned above).

**Step 4:** Joints & articulations - These are defined in the '<articulations>' section of the code (Refer to Annex I), and include the motor position, which is inside the wheels.
The black joint below keeps the wheels together, preventing them from falling to the side of the body. The motors are inside the wheels (as defined in the code).
There is a hinge which connects the Caster pole to the grey base plate.

![tutorial1_17](https://user-images.githubusercontent.com/42267719/45426776-0f6d3e00-b695-11e8-9f5a-f2424c99503c.PNG)

**Step 5:** Sensors - The type of sensor used on this robot are “floorline” sensors. This section of the code defines the type of sensors, how many and what their layout is. This example there are 2 rows of 6 sensors (as show in the figure below). Their parameters are set as variables which are defined in the code for section 2.

![tutorial1_18](https://user-images.githubusercontent.com/42267719/45426836-37f53800-b695-11e8-85b6-585c5a366dbc.PNG)


### Annex I
![tutorial1_a1](https://user-images.githubusercontent.com/42267719/45427096-f44efe00-b695-11e8-83bb-614a409f51f1.PNG)
![tutorial1_a2](https://user-images.githubusercontent.com/42267719/45427102-fa44df00-b695-11e8-8572-82263b8d7293.PNG)
![tutorial1_a3](https://user-images.githubusercontent.com/42267719/45427110-fe70fc80-b695-11e8-8345-9ce36b338720.PNG)
![tutorial1_a4](https://user-images.githubusercontent.com/42267719/45427115-00d35680-b696-11e8-80ab-e9e78af64d99.PNG)
![tutorial1_a5](https://user-images.githubusercontent.com/42267719/45427124-0630a100-b696-11e8-8fa4-9831caa843b1.PNG)
![tutorial1_a6](https://user-images.githubusercontent.com/42267719/45427133-0af55500-b696-11e8-93bb-79eecdefebaf.PNG)
![tutorial1_a7](https://user-images.githubusercontent.com/42267719/45427162-15175380-b696-11e8-8f67-3c495d417ec0.PNG)