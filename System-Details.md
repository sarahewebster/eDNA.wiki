## Sections

* [System Overview](https://github.com/sarahewebster/eDNA/wiki/System-Details#system-overview)
* [Sensors Overview](https://github.com/sarahewebster/eDNA/wiki/System-Details#sensors-overview)
* [LED](https://github.com/sarahewebster/eDNA/wiki/System-Details#LED)
* [Voltage Converters](https://github.com/sarahewebster/eDNA/wiki/System-Details#voltage-converters)
* [Directory Guide](https://github.com/sarahewebster/eDNA/wiki/System-Details#directory-guide)
* [Necessary Packages and Libraries](https://github.com/sarahewebster/eDNA/wiki/System-Details#necessary-packages-and-libraries)
* [Quick Lookup Links](https://github.com/sarahewebster/eDNA/wiki/System-Details#quick-lookup-links)
* [Phase 2 Wants/Needs](https://github.com/sarahewebster/eDNA/wiki/System-Details#phase-2-wantsneeds)
 
## System overview 
* Raspberry pi info: 
   * username: pi
   * password: contact APL-UW for password

![System overview](https://i.postimg.cc/XYkrnLYj/edna-Overview.png)

[Wiring Diagram ](https://ibb.co/k64XvLV)
* Prime 
   * run:
      * primeValve #valve(1,2,3)
      * primeAll
      * checkValve #valve(1,2,3,or 4)
      * checkMotor #motorType(water or ethanol)
      * systemCheck (check all valves and motors at once) 
   * process:
      1) flip valve open (make sure all other valves are closed) 
      2) turn motor on 
      3) check there's flow (visually & flow sensor)       

* Sample
   * run: 
      * runedna
   * process: 
      1) start checking depth 
      2) depth reached, flip valve 1 open 
      3) turn sample motor on 
      4) monitor flow, once flow is reached or max time is surpassed, turn motor off 
      5) flip valve closed 
      6) flip ethanol valve open 
      7) turn ethanol motor on 
      8) monitor flow, once flow is reached or max time is surpassed, turn motor off
      9) repeat 1-8 for next depth 

![Led chart](https://i.postimg.cc/cHQjzvcb/led.png) 

## I2C Addresses and GPIO’s
* I2C addresses: 
   * ACD – 0x48
   * Battery – 0x0b
* GPIO Pins (16 total): 
   * Sea water motor (Top) – 12 
   * Ethanol motor (Bottom) – 13 
   * LED – 21 
   * Flow sensor – 20 

   BOARD ONE 
   * Enable valves 1 (PWMA)- 27
   * Valve1 open (V)–  24 
   * Valve1 close (GND)- 25

   * Enable valve 2 (PWMB) - 23
   * Valve2 open (V) – 18
   * Valve2 close (GND) - 22

   BOARD 2
   * Enable valves 3 (PWMA) - 17
   * Valve3 open (V) – 16
   * Valve3 close (GND) - 19

   * Enable Valve4 (PWMB)- 6
   * Valve4(ethanol) open (V) – 5
   * Valve4 close (GND) - 4

## Sensors Overview 
### [Depth pressure sensor ](https://www.digikey.com/products/en?keywords=mlh03kpsb01a)

### [Differential pressure sensor](https://www.digikey.com/product-detail/en/te-connectivity-measurement-specialties/D5154-000005-015PD/223-1513-ND/5277303) 
A0 - Depth 
A1 - differential 

* Analog to Digital Converter is needed to talk to both pressure sensors from pi
   * [I2C ADC 16-bit, 4 channel](https://www.adafruit.com/product/1085) (CURRENTLY BEING USED)
      * [Example code](https://www.rototron.info/raspberry-pi-analog-water-sensor-tutorial/)

![Wire pressure](https://i.postimg.cc/hGMQ1rky/wire-Pressure.png)

   * [I2C ADC 12-bit, 4 channel](https://www.adafruit.com/product/1083?&main_page=product_info&cPath=166&products_id=1083)
   * [SPI ADC 12-bit, 8 channel](https://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf)

      * Enable i2c and SPI:  
      * `sudo raspi-config`
      * go to **5 Interfacing Options** then choose I2C and then SPI and choose **yes** on each 

### Flow meter
* [SeeedStudio Hall Effect Water Flow Sensor G1/8"](https://www.digikey.com/product-detail/en/seeed-technology-co-ltd/314150001/1597-1615-ND/5488169)
* pulse train 
* with no filter: 
     * After testing, equation for constant (pulses to liters logic): 
        * constant = 0.007075 
        * ~ 62 sec to pump 500mL 
        * current draw: .8-.9A

     * OLD FLOW: After testing, equation for constant(pulses to liters logic): 
         * y=6008.8x+0.005 where x=constant, y=L/min
             * constant = 0.0001323 ~34 sec to pump 500mL current draw with pi: .58A
![Wire Flow](https://i.postimg.cc/5y4PknyX/wireFlow.png)

## LED
![Wire LED](https://i.postimg.cc/htRSZcGY/wireled.png)

### Pump
* [Motor controller](https://www.maxongroup.com/medias/sys_master/root/8834313125918/380200-Operating-Instruction-En.pdf)
  * wiring on page 20

![Wire pump ](https://i.postimg.cc/MH1QVSqR/wirePump.png)
![Wire pump info](https://i.postimg.cc/T3ztXRhM/diode-Fuse.png)

* [Motor](https://www.maxongroup.us/maxon/view/service_search?query=403639)]
   * original motor @ 18V 
   * with no filter: 
      * current draw: .8-.9A
      * 10V ~ 130RPM
      * 18V ~ 330RPM
      * 24V ~ 500RPM
         * see excel sheet for more in depth testing results
   * 12V motor 
      * current draw: ~.27A - no load , .~6-.7A - load 
      * 12V ~ 305RPM
## Voltage converters 
* [18Vin-5Vout](https://www.digikey.com/product-detail/en/abb-power-electronics-inc/SHHD003A0A41Z/555-1311-ND/3878315?utm_adgroup=Converters&utm_source=google&utm_medium=cpc&utm_campaign=Dynamic%20Search_RLSA_Cart&utm_term=&utm_content=Converters&gclid=Cj0KCQjwvvj5BRDkARIsAGD9vlLuBIX4qt5srKW8FxoNZVC-eGFMQzm159wBXTn0hQ9He8BmKXIUZ_QaAmdYEALw_wcB)

![5V converter](https://i.postimg.cc/VsBNJbZG/5-Vconverter.png)

### Clock
* [Adafruit Clock](https://www.adafruit.com/product/255?gclid=EAIaIQobChMI_6iz35zl5QIV2SCtBh0m0w9lEAQYASABEgLA2vD_BwE)

**How to set up**

* Enable i2c on raspi-config
* see if this file exists:
   * sudo i2cdetect -y 1
   * 0xUU - h/w clock and it's recognized as such.  
   * 0x68 - clock as a device but not yet recognized as a clock.
 
* Discipline the system clock on a regular basis with cron.
      sudo crontab -e

   * Add this line to the cron table:
      * * * * * sudo hwclock --hctosys

* Remove the "fake hardware clock".  

      sudo apt-get remove fake-hwclock

      sudo rm /etc/cron.hourly/fake-hwclock

      sudo update-rc.d -f fake-hwclock remove

      sudo rm /etc/init.d/fake-hwclock

      sudo dpkg --purge fake-hwclock

* Edit /lib/udev/hwclock-set and comment out these lines:

      if [ -e /run/systemd/system ] ; then
        exit 0
      fi

* Edit /etc/init.d/hwclock.sh and add the following AFTER "unset TZ" and BEFORE "hwclocksh()"
--

init_rtc_device()

{

  [ -e /dev/rtc0 ] && return 0;

  #load i2c and RTC kernel modules
    
  modprobe i2c-dev
  modprobe rtc-ds1307

  #iterate over every i2c bus as we're supporting Raspberry Pi rev. 1 and 2

  #(different I2C busses on GPIO header!)

  for bus in $(ls -d /sys/bus/i2c/devices/i2c-*);

  do

  echo ds3231 0x68 >> $bus/new_device;

    if [ -e /dev/HCTOSYS_DEVICE ];

    then

      log_action_msg "RTC found on bus `cat $bus/name`";

      break; # RTC found, bail out of the loop

    else

      echo 0x68 >> $bus/delete_device

    fi

  done

}

--
* Then add this line:

      init_rtc_device

* Just before this one;

      if [ -d /run/udev ] || [ -d /dev/.udev ]; then

* Comment out the lines right after the one you just added:

      if [ -d /run/udev ] || [ -d /dev/.udev ]; then
        return 0
      fi

* Enable the hwclock.sh script:
      sudo update-rc.d hwclock.sh enable

--------------------------------------------------
## Directory guide 
* Run sampling app and priming app:
   * /home/pi/eDNA
      * ./runeDNA
      * ./runPrime
* Run test apps:
   * /home/pi/eDNA/testApps
      * folders: 
          * battery
          * LED 
          * motor 
          * testAll (flow, motor and valves) 
          * valve 

## Necessary packages and libraries: 
* > sudo apt-get install build-essential python-pip python-dev python-smbus git
* > git clone https://github.com/adafruit/Adafruit_Python_GPIO.git
   * > cd Adafruit_Python_GPIO
   * > sudo python setup.py install
* > git clone https://github.com/adafruit/Adafruit_Python_ADS1x15.git
   * > cd Adafruit_Python_ADS1x15
   * > sudo python setup.py install

## Quick lookup Links: 
* ADS1115 - https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/ads1015-slash-ads1115
* Clock - https://www.adafruit.com/product/4282
   * Adding to raspberry pi - https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi
* H-Bridge driver board - https://www.adafruit.com/product/2448
* Voltage converter boards - https://www.mouser.com/ProductDetail/SparkFun/BOB-12009?qs=WyAARYrbSnb%252BGYLWggQnjQ%3D%3D&gclid=CjwKCAjwiaX8BRBZEiwAQQxGx-IuvQsThTm9zsthY6QvcTS2nBN7PHSxhhA_fAecUBfS-xKcvG_wKBoC_84QAvD_BwE
* 12V motor - 
* 24V motor - https://www.maxongroup.us/maxon/view/service_search?query=403639
* Motor Controller - https://www.maxongroup.com/medias/sys_master/root/8834313125918/380200-Operating-Instruction-En.pdf
* Valves - https://www.electricsolenoidvalves.com/1-2-4-5-9-volt-dc-latching-electric-solenoid-valve/
* Diff pressure - https://www.digikey.com/en/products/detail/te-connectivity-measurement-specialties/D5154-000005-015PD/5277303
* Depth pressure - https://www.digikey.com/en/products/detail/honeywell-sensing-and-productivity-solutions/MLH03KPSB01A/1248872?s=N4IgTCBcDaILYBsAWAGAzAawA4GcBGKAjAIYgC6AvkA
* Flow sensor - https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/314150001/5488169
* Raspberry Pi - https://www.adafruit.com/product/4292
* 18-75V to 12V out converter - https://www.digikey.com/en/products/detail/abb-power-electronics-inc/KHHD002A5B41Z/4477537
* 18-75V to 5V out converter - https://www.digikey.com/en/products/detail/abb-power-electronics-inc/SHHD003A0A41Z/3878315?s=N4IgTCBcDaIMoAkEBEAMqDMBBVWAsAjAFogC6AvkA
-----------
## Phase 2 wants/needs
* Standalone ethanol filling 
* Battery charging system
* GUI interface
* Valve manifold 
* Multiple LED colors
* Current monitoring 
* Shipping case
* Shrink system
