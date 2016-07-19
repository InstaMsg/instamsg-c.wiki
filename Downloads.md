# Purpose

This page contains the steps to quickly deploy the pre-compiled binaries, and get up and running with the InstaMsg-Server.

# 32-bit Ubuntu, on 32-bit Intel Processor

## Publisher

###1)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd setups/ubuntu_32_bit_intel_processor_laptop/**      
**sh setup.sh publisher**

###2)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###3)
Wait, about a minute.  

Thereafter, the device must come online on the InstaMsg-Server.    
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device.


## Subscriber

###1)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd setups/ubuntu_32_bit_intel_processor_laptop/**      
**sh setup.sh subscriber**

###2)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###3)
Wait, about a minute.  

Thereafter, the device must come online on the InstaMsg-Server.    
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device.