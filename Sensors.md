[Pressure sensor ](https://www.bluerobotics.com/store/electronics/bar30-sensor-r1/) - BAR30 Ultra High Resolution 300m Depth/Pressure sensor
* [MS5837 Arduino Library](https://github.com/bluerobotics/ms5837-python)
* Enable i2c:
   * `sudo raspi-config`
   * go to **5 Interfacing Options** and choose **yes**

[Flow meter](https://www.robotshop.com/en/seeedstudio-water-flow-sensor-1-4.html) - SeeedStudio Water Flow Sensor (1/4")
- mislabled - actual product - http://microcontrollershop.com/product_info.php?products_id=6803
* pulse train 
* with no filter: 
     * After testing, equation for constant(pulses to liters logic): 
         * y=6008.8x+0.005 where x=constant, y=L/min x=constant
             * constant = 0.0001323
     *~34 sec to pump 500mL
     *current draw with pi: .58A
* wiring to pi: 
     * red (power) --> pin2 ot pin4 
     * black (ground) --> pin6
     * yellow (sensor) --> pin11(GPIO17) 10kohm resistor to power

Pump - 
* 12V, 500L/H = ~8.33L/min = ~0.14L/sec 
* with no filter: 
    * current draw: .68A