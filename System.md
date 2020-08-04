* How software interacts hardware
* Add GPIO lines to motors and valves 
* Add test code to the repository 
* Run tests before changing the highest level on repo

## Sensors
### Depth pressure sensor
https://www.digikey.com/products/en?keywords=mlh03kpsb01a

### Differential pressure sensor 
https://www.digikey.com/product-detail/en/te-connectivity-measurement-specialties/D5154-000005-015PD/223-1513-ND/5277303

* Analog to Digital Converter is needed to talk to both pressure sensors from pi
   * I2C ADC 12-bit, 4 channel: https://www.adafruit.com/product/1083?&main_page=product_info&cPath=166&products_id=1083 ----> have not gotten this one to work so far 
   * SPI ADC 10-bit, 8 channel: https://www.adafruit.com/product/856 ----> have gotten this one to work so far 
      * Enable i2c and SPI:
      * `sudo raspi-config`
      * go to **5 Interfacing Options** then choose I2C and then SPI and choose **yes** on each 

### Flow meter
* https://www.digikey.com/product-detail/en/seeed-technology-co-ltd/314150001/1597-1615-ND/5488169 - SeeedStudio Hall Effect Water Flow Sensor G1/8"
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

### Pump
* Motor control: * https://www.maxongroup.com/medias/sys_master/root/8834313125918/380200-Operating-Instruction-En.pdf
  * wiring on page 20
* Motor: https://www.maxongroup.us/maxon/view/service_search?query=403639

* 12V, 500L/H = ~8.33L/min = ~0.14L/sec 
* with no filter: 
    * current draw: .68A

### Clock
* (https://www.adafruit.com/product/255?gclid=EAIaIQobChMI_6iz35zl5QIV2SCtBh0m0w9lEAQYASABEgLA2vD_BwE) - Adafruit ChronoDot Ultra-precise Real Time Clock v2.1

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

-----------
