# Purpose

This page contains the steps to quickly deploy the pre-compiled binaries to demonstrate pub-sub feature, and get up and running with the InstaMsg-Server.  
    


Please note the following ::

##a)
To see the pub-sub feature running end-to-end, one each of **publisher** and **subscriber** binaries must be installed on two independent dedicated machines.

##b)
The machines for **publisher** and **subscriber** need not be of the same type. For eg, **publisher** might be on a machine with Ubuntu, while **subscriber** might be on a Raspberry-Pi machine.

The important thing is that the devices must be created on the InstaMsg-Server in the same **Account** ==> **App** ==> **Tenant**. As long as this holds true, messaging would work in a device-type-agnostic manner.

##c)
The details for compiling the binaries for a new platform are [here](https://github.com/InstaMsg/instamsg-c/wiki).             
                     
                     
                      
                          
                                
# 32-bit Ubuntu on 32-bit Intel Processor

###1)
Provision the device on the InstaMsg-Server, as per

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please enter the MAC-Address of "eth0" interface in **Provisioning-Id** field, and **test** in **(Re-)Activate Provisioning** field.   

###2)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd instamsg-c/setups/ubuntu_32_bit_intel_processor_laptop/**      

###3)
For **publisher** binary, run the command

**sh setup.sh publisher**

Alternatively, for **subscriber** binary, run the command

**sh setup.sh subscriber**


###4)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###5)
Wait, about 3 minutes.  
Thereafter, the device must come online on the InstaMsg-Server.    

##6)
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device-terminal.




# Raspbian on Raspberry-Pi 2

###1)
Provision the device on the InstaMsg-Server, as per

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please enter the MAC-Address of "eth0" interface in **Provisioning-Id** field, and **test** in **(Re-)Activate Provisioning** field.   

###2)
Run the following commands ::

**git clone https://github.com/InstaMsg/instamsg-c.git**          
**cd instamsg-c/setups/raspberry_pi_2/**      

###3)
For **publisher** binary, run the command

**sh setup.sh publisher**

Alternatively, for **subscriber** binary, run the command

**sh setup.sh subscriber**


###4)
Add the following entries in cron for the root-user (if not already)

*/1   * * * * /home/sensegrow/monitor.sh      
*/30  * * * * echo > /home/sensegrow/instamsg.log

###5)
Device will restart at least once. Wait for about 5 minutes for the device to stablize.      
Thereafter, the device must come online on the InstaMsg-Server.    

##6)
Running logs may be seen at **/home/sensegrow/instamsg.log** on the device-terminal.

| Platform | Details | Network | Logging | GPS Availability | Media-Streaming Availability | 
| --- | --- | --- | --- | --- | --- |
| Linux-Desktop |  | Ethernet, Wifi | File-System | No | Yes |
| Maestro-M100-3G |  | GPRS (3G) | File-System | Yes | No |
| Raspberry-Pi |  | Ethernet, Wifi | File-System | No | Yes |
| AR501 |  | GPRS (2G/3G) | Serial | No | No |
| Lanner-PC |  | Ethernet, GPRS (2G/3G) | File-System | No | No |
| Maestro-E220 |  | Ethernet, Wifi, GPRS (2G/3G) | File-System | No | Yes |