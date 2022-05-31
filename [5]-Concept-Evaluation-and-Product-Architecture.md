# Task-1: Assigning weights to the desired functions.
|Objectives |Weights|
|-----------|-------|
|The robot should be able to jump. |9|
|The robot should be controllable via devices. |4|
|The weight should be evenly distributed. |8|
|The robot should be able to croak.|5|
|The robot should detect objects, and change it's path. |7|

# Task-2: PUGH Chart
|Design Objectives| Weights| Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|         
|**The robot should be able to jump.**|**9**|-|Datum|-|0|
|**The robot should be controllable via devices.**|**4**|++|Datum|+|-|
|**The weight should be evenly distributed.**|**10**|+|Datum|+|-|
|**The robot should be able to croak / buzz.**|**5**|+|Datum|+|+|
|**The robot should detect objects, and change it's path.**|**7**|+|Datum|+|+|
|Score(+)||30|0|26|12|
|Score (-)||9|0|-9|-14|
|**Total**||**21**|**0**|**17**|**-2**|

# Task-3: Justification of the scores given.
### Why did we give the scores for the designs as follows?
|Design No.| Objectives| Score Allocated| Why? |
|----------|-----------|----------------|----------------------------|
|**1**|The robot should be able to jump.|-9|The robot cannot really jump here because of the large weight it has|
||The robot should be controllable via devices.|8| There is a lot of space to put in the required sensors to achieve the desired result|
||The weight should be evenly distributed.|10| There is no chance of imbalance here, as the robot does not exactly jump with it's weight|
||The robot should be able to croak / buzz.|5| There is a lot of room available to put in the sensor|
||The robot should detect objects, and change it's path.|7| Due to it's large size, the amount of data loss is huge|
|||||
|**2**|The robot should be able to jump.|0| DATUM|
||The robot should be controllable via devices.|0|DATUM|
||The weight should be evenly distributed.|0| DATUM|
||The robot should be able to croak / buzz.|0| DATUM|
||The robot should detect objects, and change it's path.|0|DATUM|
|||||
|**3**|The robot should be able to jump.|-9| It can only walk due to it's vertical height being large|
||The robot should be controllable via devices. |4|Has a lot of housing for sensors to be placed|
||The weight should be evenly distributed.|10| Not a problem here, as we do not aim to perfectly jump the robot|
||The robot should be able to croak / buzz. |5|Have a lot of room available for buzzer placement|
||The robot should detect objects, and change it's path.|7|Have a lot of room available for sensor placement|
|||||
|**4**|The robot should be able to jump.|0|The weight distribution is uneven, more weight on the top body.|
||The robot should be controllable via devices.|-4|Not a lot of space, and also the shape of the robot blocks a lot of reactions to sensors.|
||The weight should be evenly distributed.|-10|Weight distribution is uneven.|
||The robot should be able to croak / buzz.|5|There is a space in the middle to house sensors.|
||The robot should detect objects, and change it's path.|7|Sensor placement is possible in the middle part of the bot.|

# Function Clustering
![image](https://user-images.githubusercontent.com/105152886/171068790-e289c268-c92b-4870-873f-8eaafb562721.png)

# Interaction between Sub-Systems
|Sl.No|Sub-System|
|-----|----------|
|1| Jumping / Walking|
|2| Object Detection|
|3| Controllable| 
|4| Precision|

**SUBSYSTEM INTERACTIONS**
|Jumping / Walking| Object Detection| Controllable| Precision|
|-----------------|-----------------|-------------|----------|
|Spatial Interaction |_Yes_ | _Yes_ | _Yes_| 
|Data Interaction |_Yes_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |


|Object Detection| Jumping / Walking| Controllable| Precision|
|----------------|------------------|-------------|----------|
|Spatial Interaction |_Yes_ | _Yes_ | _Yes_| 
|Data Interaction |_Yes_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |

|Controllable| Object Detection| Jumping / Walking| Precision|
|------------|-----------------|------------------|----------|
|Spatial Interaction |No_ | _Yes_ | No_| 
|Data Interaction |_Yes_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |

|Precision| Object Detection| Controllable| Jumping / Walking|
|---------|-----------------|-------------|------------------|
|Spatial Interaction |_Yes_ | _No_ | _Yes_| 
|Data Interaction | _No_ | _Yes_ | _No_ |
|Material Interaction| _No_ | _No_ | _No_ |


