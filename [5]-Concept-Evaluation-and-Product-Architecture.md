# Task-1: Assigning weights to the desired functions.
|Objectives |Weights|
|-----------|-------|
|The robot should be able to jump. |9|
|The robot should be controllable via devices. |4|
|The weight should be evenly distributed. |10|
|The robot should detect objects, and change it's path. |7|

# Task-2: PUGH Chart
|Design Objectives| Weights| Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|         
|**The robot should be able to jump.**|**9**|Datum | ++|--|0|
|**The robot should be controllable via devices.**|**4**|Datum |0|++|-|
|**The weight should be evenly distributed.**|**10**|Datum |+|++|-|
|**The robot should detect objects, and change it's path.**|**7**|Datum |++|+|0|
|Score(+)||0|42|35|0|
|Score (-)||0|0|-9|-14|
|**Total**||**0**|**42**|**26**|**-14**|

# Task-3: Justification of the scores given.
### Why did we give the scores for the designs as follows?
|Design No.| Objectives| Score Allocated| Why? |
|----------|-----------|----------------|----------------------------|
|**1**|The robot should be able to jump.|0| DATUM |
||The robot should be controllable via devices.|0| DATUM |
||The weight should be evenly distributed.|0| DATUM |
||The robot should detect objects, and change it's path.|0| DATUM|
|||||
|**2**|The robot should be able to jump.|18| Due to it's lesser weight, if we can manage to maintain the Center Of Gravity, it will be able to hop easily.|
||The robot should be controllable via devices.|0|Not a lot of room available if we restrict to a small size.|
||The weight should be evenly distributed.|10| Lesser size robot, so it is easier to manage the weight. |
||The robot should detect objects, and change it's path.|14| Small size makes the robot respond to the environment efficiently. |
|||||
|**3**|The robot should be able to jump.|-18| It can only walk due to it's vertical height being large.|
||The robot should be controllable via devices. |8|Has a lot of housing for sensors to be placed.|
||The weight should be evenly distributed.|20| Not a problem here, as we do not aim to perfectly jump the robot.|
||The robot should detect objects, and change it's path.|7|Have a lot of room available for sensor placement.|
|||||
|**4**|The robot should be able to jump.|0|The weight distribution is uneven, more weight on the top body.|
||The robot should be controllable via devices.|-4|Not a lot of space, and also the shape of the robot blocks a lot of reactions to sensors.|
||The weight should be evenly distributed.|-10|Weight distribution is uneven.|
||The robot should detect objects, and change it's path.|0|Sensor placement is possible in the middle part of the bot.|

# Function Clustering
![image](https://user-images.githubusercontent.com/105152886/171186877-d4d25577-74b7-445e-8d60-0402b7a33c40.png)

# Interaction between Sub-Systems
|Sl.No |Sub-System|
|-----|----------|
|1| Jumping of the Robot like a frog (Hopping) |
|2| Object Detection capability|
|3| Controllability| 

**SUBSYSTEM INTERACTIONS**
|Hopping| Object Detection| Controllability| 
|-----------------|-----------------|-------------|
|Spatial Interaction |_Yes_ | _Yes_ |
|Data Interaction |_Yes_ | _Yes_ | 
|Material Interaction| _No_ | _No_ |


|Object Detection| Hopping| Controllability|
|----------------|--------|----------------|
|Spatial Interaction |_Yes_ | _Yes_ | _Yes_| 
|Data Interaction |_Yes_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |


|Controllability| Object Detection| Hopping|
|---------------|-----------------|--------|
|Spatial Interaction |_No_ | _Yes_ | No_| 
|Data Interaction |_Yes_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |

### Selected Design

Now based on the PUGH chart, the evaluation leads us to select the **Design 2** as our course project. It is sleek, solid and also very practical in size as compared to a frog.

<img src="https://user-images.githubusercontent.com/105152886/182918908-ec32fce5-7852-4b01-bcd3-cfff780243f8.png" width=500 height=300>
<img src="https://user-images.githubusercontent.com/105152886/182919207-d5377ac1-2bc7-4790-af3c-1e0062925e0f.png" width=500 height=300>



### Great, but how does the Bot work?
#### The mechanism of the robot is as follows:
**1)** The motor is connected to the Motor Drivers with the help of an Arduino.

**2)** This motor is connected to a spring load, which pushes the spring, and when released will hop onto forward.

**3)** The motor drivers are necessary to give information as to **when to hop**.

**4)** The IR sensor if detects an obstacle, sends the data to the Arduino. This data is sent to the Motor Drivers, and hence the rotation is stopped.

**5)** The Buzzer is hence activated.

## Equipments required
|Subsystems|Parts|
|----------|-----|
|Jumping| Motor (BO DC), Acrylic casing, Nuts and bolts|


