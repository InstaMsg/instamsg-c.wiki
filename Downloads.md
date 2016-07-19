# Purpose

This page contains the steps to quickly deploy the pre-compiled binaries, and get up and running with the InstaMsg-Server. (The details for compiling the binaries for a new platform are at [Home](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing))

# 32-bit Ubuntu, on 32-bit Intel Processor

## Publisher

###1)
Provision the device on the InstaMsg-Server, as per

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please enter the MAC-Address of "wlan0" interface in **Provisioning-Id** field, and **test** in **(Re-)Activate Provisioning** field.
###2)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd setups/ubuntu_32_bit_intel_processor_laptop/**      
**sh setup.sh publisher**

###3)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###4)
Wait, about a minute.  

Thereafter, the device must come online on the InstaMsg-Server.    
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device.


## Subscriber

###1)
Provision the device on the InstaMsg-Server, as per

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please enter the MAC-Address of "wlan0" interface in **Provisioning-Id** field, and **test** in **(Re-)Activate Provisioning** field.

###2)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd setups/ubuntu_32_bit_intel_processor_laptop/**      
**sh setup.sh subscriber**

###3)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###4)
Wait, about a minute.  

Thereafter, the device must come online on the InstaMsg-Server.    
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device.