# Knowing the Functions required by the Client
|Sl.No| Function from the Client Perspective| Function from the Designer Perspective|
|-----|-------------------------------------|---------------------------------------|
|1.| Self-Balancing Property| Robot should stand up and balance itself|
|||Robot should NOT fall down while moving|
| | | |
|2.| Should detect objects nearby | Robot should be able to change it's path depending on obstacles|
||| Robot should avoid hitting obstacles|
| | | | 
|3.| Should be able to carry a weight of <=1 kg| Robot should not get imbalanced when carrying weight|
| | | | 
|4.| Should be controllable by devices| Robot should have a remote connection, which can be operated by humans|
| | | | 
|5.| Should be able to move| Robot should have a part that allows it to move in directions commanded to|
||| Robot should have a receiver to receive signals|
| | | | 
|6.| Should be able to precisely move around| Robot should have motors that precisely help it to move around|
| | | | 
|7.| Should have a on / off switch| Robot needs to be equipped with a switch to control it|

# Function Tree
### A function tree is a diagram which showcases on how functions are _related_ to other functions in a system.
![image](https://user-images.githubusercontent.com/105152886/169437002-79dea900-b892-49be-9637-4be6a13f7cd1.png)

# Morphological Chart
### The morphological chart is a method to generate ideas in an analytical and systematic manner.
|Sl.No| Function / Subfunction| Means 1| Means 2| Means 3| 
|-----|-----------------------|--------|--------|--------|
|1.|Self-Balancing when disturbed|GY-521 and MPU 6050 ![GY-521 and MPU-6050](https://static.cytron.io/image/cache/catalog/products/SN-MPU6050/SN-MPU6050-150x150.jpg)| Force Detection Sensor ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSwzpkbNluz5ZFXlqNrOMY-a0RE4KuByi4uNw&usqp=CAU)| 
||||
|2.| Movement without imbalance| BO DC Motor ![image](https://user-images.githubusercontent.com/105152886/169509960-f2a3d0b4-d072-4029-915e-42f8bcf120ab.png) | Stepper Motor ![](https://m.media-amazon.com/images/I/61Kt8QZS2PL._SX466_.jpg)| |
||||
|3.| Object Detection | IR sensor ![](https://simg.nicepng.com/png/small/772-7727676_ir-sensor-infrared-sensor.png)| Proximity Sensor ![proximity-sensor-250x250](https://user-images.githubusercontent.com/105152886/169511732-8d3eeaee-6653-48ba-8362-f9cb5b36edec.jpg)| Ultrasonic Sensor ![](https://5.imimg.com/data5/RJ/LV/GJ/SELLER-5015976/ultra-sonic-sensor-hc-sr04-500x500.jpg)|
||||
|4.| Load carrying| Strong Acrylic Base ![](https://m.media-amazon.com/images/I/41dZuW4ZWbL._SX355_.jpg)| Strong top Mount ![](https://m.media-amazon.com/images/I/41dZuW4ZWbL._SX355_.jpg)||
||||
|5.| Easily Accessible / Controllable| DSM RC receiver ![](https://i.ebayimg.com/images/g/H1QAAOSwLG9gjuIV/s-l225.jpg)| Bluetooth Module (HC-05) ![](https://5.imimg.com/data5/RM/RT/IX/SELLER-5443814/motion-sensor-250x250.jpg)| Wi-fi-Module ![](https://image.made-in-china.com/43f34j00BhMYLAnGkVcy/2-4G-Rtl8723bu-USB-Bluetooth-WiFi-Chip-RF-Module-for-Internet-Radio.jpg)|
||||
|6.| Robot should be able to move for a distance| Conveyor Belts <img src="https://rodavigo.net/datos/fotos_categorias/95300-Kleinfoerderbaender-mit-innenliegendem-Antrieb.jpg" width="100" height="100">| Wheels  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTgVWcbOHJl15SQ0YDuk-obiGCfHCUMeaZIPbdXxw846CXjtmJ3cubVViXg3IuH4nn6GkU&usqp=CAU" width="100" height="100"> | Chain Conveyor <img src="http://kcm.co.jp/english/product/kogata/image/product02b.jpg" width="100" height="100">|

