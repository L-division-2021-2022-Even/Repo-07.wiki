# Knowing the Functions required by the Client
|Sl.No| Function from the Client Perspective| Function from the Designer Perspective|
|-----|-------------------------------------|---------------------------------------|
|1.| Hopping like a frog.| Robot should be controlled to hop accordingly. |
|||Robot should NOT fall down while hopping.|
| | | |
|2.| Robot should detect objects nearby and hence, stop.| Robot should avoid hitting obstacles.|
||||
| | | | 
|3.| Should be able to balance itself while hopping.| Robot should not get imbalanced while jumping.|
| | | | 
|4.| Should be controllable by devices.| Robot should have a remote connection, which can be operated by humans.|
|||Robot should be equipped with a switch ON and OFF button.|
| | | | 
|5.| Robot should be able to tilt it's head like a frog| A motor which constantly allows for rotation of it's head|
||||
|6.| Robot should be equipped with a camera| A camera to help the robot go in small places, and spy|
||||


# Function Tree
### A function tree is a diagram which showcases on how functions are _related_ to other functions in a system.
![image](https://user-images.githubusercontent.com/105152886/171170035-4aacf980-4bec-4748-8beb-eb2ad93a9a56.png)



# Morphological Chart
### The morphological chart is a method to generate ideas in an analytical and systematic manner.
|Sl.No| Function / Subfunction| Means 1| Means 2| Means 3| 
|-----|-----------------------|--------|--------|--------|
|1.|Hopping like a Frog| DC Motor  <br /><img src="https://www.aspina-group.com/en/learning-zone/columns/img/mv-columns-what-is-001-01.jpg" width="100" height="100">| Servo Motor <br /><img src="https://circuitdigest.com/sites/default/files/field/image/Servo-Motor.jpg" width="100" height="100">| Stepper Motor <br/><img src="https://user-images.githubusercontent.com/105152886/171193766-b0e5c5ac-f290-4336-a4cc-c090b8db4d03.png" height=100 width=100>|
||||
|2.| Robot to not fall of imbalance| Motor Drivers <br /><img src="https://m.media-amazon.com/images/I/81lWSlTZr5L._AC_UL480_FMwebp_QL65_.jpg" width="100" height="100"> | Evenly Weighted body <br /><img src="https://www.researchgate.net/publication/332738314/figure/fig1/AS:753092941336576@1556562757562/Imitate-a-jumping-motion-of-the-frog-a-The-trunk-and-legs-contract-The-robot-prepares.png" width="100" height="100">| Stepper Motor Driver <br/> <img src= "https://user-images.githubusercontent.com/105152886/171194115-a1e9b9c6-a1e3-42d7-927b-ea7e99a62177.png" height=100 width=100>|
||||
|3.| Robot should detect obstacles and hence, stop| IR Sensor <br /><img src="https://simg.nicepng.com/png/small/772-7727676_ir-sensor-infrared-sensor.png" width="100" height="100">| Proximity Sensor <br /><img src="https://user-images.githubusercontent.com/105152886/169511732-8d3eeaee-6653-48ba-8362-f9cb5b36edec.jpg" width="100" height="100">| Ultrasonic Sensor <br /><img src="https://5.imimg.com/data5/RJ/LV/GJ/SELLER-5015976/ultra-sonic-sensor-hc-sr04-500x500.jpg" width="100" height="100">|
||||
|4.| Robot should be able to croak| Sound Buzzer <br /><img src="https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcRNoE3omIwU90aTzv8b-sKxH7j3QHHntHqNq3kI8zfImeyVW0s_YwJMcDnrTtQ4VLTHLGSS4Fkrvj_jog3xOCYcRs5PvLMWez1i7Y5arkk1WqfmYHWSb9woZw&usqp=CAE" width="100" height="100">| Speaker <br /><img src="https://user-images.githubusercontent.com/105152886/172277023-b45ff92f-f71e-41c8-827a-30b187cee664.png" width="100" height="100">|||
||||
|5.| Robot should be accessible remotely | RC Controller <br /><img src="https://i.ebayimg.com/images/g/H1QAAOSwLG9gjuIV/s-l225.jpg" width="100" height="100">| Bluetooth Module (HC-05) <br /><img src="https://5.imimg.com/data5/RM/RT/IX/SELLER-5443814/motion-sensor-250x250.jpg" width="100" height="100">| Wi-fi-Module <br /><img src="https://image.made-in-china.com/43f34j00BhMYLAnGkVcy/2-4G-Rtl8723bu-USB-Bluetooth-WiFi-Chip-RF-Module-for-Internet-Radio.jpg" width="100" height="100">|
||||
|6.| The robot should be able to **hop** and **land** with ease| Conveyor Belts <br /> <img src="https://rodavigo.net/datos/fotos_categorias/95300-Kleinfoerderbaender-mit-innenliegendem-Antrieb.jpg" width="100" height="100">| Legs <br /> <img src="https://callisto.ggsrv.com/imgsrv/FastFetch/UBER1/ZI-5EEE-2020-JUN30-IDSI-800-2" width="100" height="100"> | Chain Conveyor <br /><img src="http://kcm.co.jp/english/product/kogata/image/product02b.jpg" width="100" height="100">|
||||
|7.| Robot should be equipped with a camera| ESP-32 Camera <br /><img src="https://user-images.githubusercontent.com/105152886/172277189-d02e0559-3dfb-4043-bfd4-fae07b001301.png" width=100 height=100>| Rasp-pi with Cam <br /><img src="https://user-images.githubusercontent.com/105152886/172277321-2251e8d7-f0b0-48ce-a6a2-b24de8d5f631.png" width=100 height=100>|


# Design Prototypes
#### Design 1
<img src="https://user-images.githubusercontent.com/105152886/171063642-9c486fb4-9093-402e-9cfb-452307131f2e.jpg" width=700 height=700>


#### Design 2
<img src="https://user-images.githubusercontent.com/105152886/171190522-f6662c54-34b7-4d3f-a722-bb5f0c830c08.jpg" width=700 height=650>
<img src="https://user-images.githubusercontent.com/105152886/182027589-0e00d783-aa6f-4691-b752-810825f533ef.jpg" width=700 height=650>

#### Design 3
<img src="https://user-images.githubusercontent.com/105152886/171077106-2e829a04-c5e2-49b0-9063-2a91f41c356c.png" width=600 height=500>
<img src="https://user-images.githubusercontent.com/105152886/171192767-a39aeed1-f055-4a2e-807e-3c57b7c9c84d.jpg" width=500 height=500>


#### Design 4
<img src="https://user-images.githubusercontent.com/105152886/171064118-063ea6d8-f90d-4a1c-b1da-92a36fcf6cde.jpeg" width=700 height=650>


