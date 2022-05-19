# Knowing the Functions required by the Client
|Sl.No| Function from the Client Perspective| Function from the Designer Perspective|
|-----|-------------------------------------|---------------------------------------|
|1.| Self-Balancing Property| Robot should stand up and balance itself|
|||Robot should NOT fall down while moving|
| | | |
|2.| Should detect objects nearby | Robot should be able to change it's path depending on obstacles|
||| Robot should avoid hitting obstacles|
| | | | 
|3.| Should be able to carry a weight of <2 kg| Robot should not get imbalanced when carrying weight|
| | | | 
|4.| Should be controllable by devices| Robot should have a remote connection, which can be operated by humans|
| | | | 
|5.| Should be able to move| Robot should have a part that allows it to move in directions commanded to|
||| Robot should have a receiver to receive signals|
| | | | 
|6.| Should be able to precisely move around| Robot should have motors that precisely help it to move around|

#   Morphological Chart
|Sl.No| Subfuntions| Means 1|Means 2|Means 3|
|-----|------------|--------|-------|-------|
|1|Self-Balancing when disturbed from it's normal position.| To provide reverse torque when it gets imbalanced via the motors.| Gyroscope| Force detecting sensor.| 
|2|Robot should move without getting itself imbalanced.| Programming the arduino, which when combined with motor does the job.| Motors to help balance.|-|
|3| Robot should detect obstacles and change it's path.| Adding a Proximity sensor | Generating a 3D view of the surroundings via AI mapping.|-|
|4| The robot should be able to carry a load of <2 kgs.| The base of the robot will be made stiff enough to carry the weight installed on it.| Aluminium | High grade ABS Filament|
|5|The robot should be accessible by devices.| Bluetooth Module| RC Controller| Wi-fi Module|
|6| The robot should be able to move.| Wheels| Belt Conveyor| Chain Conveyor|
