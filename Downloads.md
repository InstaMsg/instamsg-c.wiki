# Applications (so far)

## Publisher

This application allows a client/device to publish messages, to all the clients/devices present in the same tenant-roof.

## Subsriber

This application allows a client/device to listen to messages, being published by client(s)/device(s) running "publisher" application in the same tenant-roof.

## Energy-Meter

This application is an IoEye-based application, which fires Modbus-commands on serial port, listens for the response, and then sends the data in ioeye-wrapped-packet to InstaMsg-Server.

## Streaming

This application does not add any "additional application" logic, and is used primarily to use the media-streaming functionality of InstaMsg-framework.

          
                 
             
               
# Supported Devices (so far)

| Target-Platform | Development-Environment | Connectivity-Interface(s) on Target-Platform | Modem (for GPRS "native" cases) on Target-Platform | 
| --- | --- | --- | --- |
| Linux-Desktop | Ubuntu | Ethernet, Wifi | - |
| Maestro-M100-3G | OpenAT (on Windows)| GPRS (2G/3G)  | - |
| Raspberry-Pi | Raspbian | Ethernet, Wifi | - | 
| AR501 | Tivaware Toolchain (on Ubuntu) | GPRS (2G/3G) | Telit-GL868-Dual | 
| Lanner-PC | Ubuntu | GPRS (2G/3G), Ethernet  | - | 
| Maestro-E220 | OpenWRT (on Ubuntu) | GPRS (2G/3G), Ethernet, Wifi | - | 
| Windows | Visual Studio (on Windows) | Ethernet, Wifi | - | 
| Proprietary SOC-1 | uVision (on Windows) | GPRS (2G/3G) | Simcom-800 | 
| Proprietary SOC-2 | IAR Embedded Workbench (on Windows) | GPRS (2G/3G) | Simcom-800C | 
| Proprietary SOC-3 | MPLAB-X (on Windows) | Ethernet | - | Serial | No |
| Proprietary SOC-4 | Atmel Studio (on Windows) | Ethernet, GPRS (2G/3G) | Simcom-5360 |

           
               
            
                    
# Deploying application-binaries on supported-devices

Kindly follow the document at link:    

https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit?usp=sharing