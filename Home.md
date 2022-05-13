# Autonomous, Localization and Navigation Delivery Robot
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSgb-r8u9_fyyPjAZPc4CXNRENRE09zGK2Qpw&usqp=CAU) ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCmZ77vvwANlVX3xA2artkkU6lng3J5Zg1xw&usqp=CAU)
### REASON
The objective of the project is to design and control a robot that combines a wheeled mobile robot and a robotic arm. The designed robot should be able to localize itself in an unknown environment, generate a path and move to the destination while avoiding stationary obstacles, then pick or place objects there. Robotic arms are often seen as "steppingstones" and have been applied broadly in industry, but most of them can only perform tasks in stationary work space. Mobile robots, on the other hand, are capable of moving around their environment. Such a combination can dramatically broaden the work space of a rohotic arm and increase the variety of tasks it can perform. As the acronym ALANDR outlines, the designed robot should be able to localize itself in an unknown environment, generate a path and move to the destination while avoiding stationary obstacles, then pick or place objects there.

### METHODOLOGY
Utilizing V-REP the team was able to choose the systems in real time by placing components on the model and seeing how they reacted. This meant the design process was a prototype based process. The team's goal is to control ALANDR to deliver a block from one position to another. Travel to the destination

### ASSUMPTION
1. The initial position of the robot is within a predefined region and its pose is known
1. The block is within a predefined region and its approximate position is known
1. The drop-off destination for block is known
![](https://thumbs.gfycat.com/AmazingReflectingAtlanticridleyturtle-size_restricted.gif)

### MAIN COMPONENTS
|SL.no|Name|Type|Picture|
|-----|----|----|-------|
|1.|IR Sensors|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlVrxo7gQqpaeyLfCEcPM_U8y-Vuqpfjb6Pw&usqp=CAU)|
|2.|Microcontroller|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSc3KLwb8TPoP-ayHqPdcCplcRbVCEBHO1fgw&usqp=CAU)| |2.|Developer Board|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQTEeFsL_bYTlIDded1Ex1pytQ1qrJDtmoM4g&usqp=CAU)|
|3.|Developer Board|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlv1I7DdDARLkHVlvPcyfxPM_WjGF98MhzzA&usqp=CAU)|
|4.|Cameras|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQsIY49RfZ-OhzyqtkCry3C9f5YFk7x4DLrKw&usqp=CAU)|
|5.|Chassis and wheel|Mechanical|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvLVgO-ikaJonzGzNPyY5om6AeKP8ap5nWug&usqp=CAU)|

### INITIALISATION
The Initialization module takes two steps, creating the map and generating the path. An occupied grid map can be created based on Lidar point cloud with black indicating obstacles and white indicating free space. With the occupied grid, the team can conduct path planningand navigation.
Then, the robot tracks the trajectory to the goal and finish the followingoperations.
1. Create the map using Hector SLAM
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ-EA25XbmszAMVYPYY5CSECznbchPIxUgjUABXBPrPb4Sw-Ac8)
2. Generate a path with the navigation package

### TRAVEL TO BLOCK
The Travel to Block module assumes that the robot's position, orientation, the block's position and a path to the block is known. Since there were issues with the localiza tion and navigation packages implemented in Section 3.1, the positions are found querying V-REP and the path is mostly predefined.
The module proceeds by carrying out the follow ing steps:
1. Move through path waypoints to reach block location
2. Reorient base for block pickup

### GRASP BLOCK
The Grasp Block module requires that the robot base is situated with an appropriate orien tation and distance with respect to the block. Figure 5 illustrates the region that the block can be in for the Grasp Block module to correctly operate. Once these conditions are met,
the module proceeds by carrying out the following steps:
1. Roughly position camera over block
2. Update block location estimate
3. Position gripper on block
4. Actuate gripper
5. Return to transit configuration

### TRAVEL TO DROP OFF
The method implemented in this module is same , but with a different path. The module proceeds according to the following the steps
1. Move through path waypoints to reach deposit location
2. Reorient base for block deposit

### RELEASE BLOCK
The Release Block module requires that the deposit location is within 0.Xm and that the robot's right side is facing the deposit location. The process for is carried out in the following steps:
1. Position the block over the deposit location
2. Actuate the gripper

### CONCLUSION
ALANDR has the ability to map a room in real time using Hector SLAM while being controlled by a user. The team is hopeful that full implementation would have been possible with a bit more time. The project also included learning how to utilize publishers and subscribers to allow communication between python scripts and V-REP. Due to it being a simulation the UR3 robotic arm would on occasion perform maneuvers that are not physically possible, therefore, to keep with the idea of this being possible in the real world the team had to consider further physical constraints for ALANDRA

### REFERENCE
* Kui-Hong Park, Yong-Jae Kim, and long-Hwan Kim. Modular q-learning based multi agent cooperation for robot soccer. Robotics and Autonomous Systems, 35(2):109-122, 2001.
