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

| Platform | Development Over OS/Native | Network-Medium(s) | Modem (for GPRS "native" cases) | Diagnostic-Logging-Medium | GPS |
| --- | --- | --- | --- | --- | --- |
| Linux-Desktop | OS | Ethernet, Wifi | - | File-System | No |
| Maestro-M100-3G | OS | GPRS (2G/3G)  | - | Serial | Yes |
| Raspberry-Pi | OS | Ethernet, Wifi | - | File-System | No |
| AR501 | Native | GPRS (2G/3G) | Telit (GL868-Dual) | Serial | Yes |
| Lanner-PC | OS | GPRS (2G/3G), Ethernet  | - | File-System | No |
| Maestro-E220 | OS | GPRS (2G/3G), Ethernet, Wifi | - | File-System | No |
| Windows | OS | Ethernet, Wifi | - | File-System | No |
| Proprietary SOC-1 | Native | GPRS (2G/3G) | Simcom (SIM800) | Serial | Yes |
| Proprietary SOC-2 | Native | GPRS (2G/3G) | Simcom (SIM800C) | Serial | Yes |
| Proprietary SOC-3 | Native | Ethernet | - | Serial | No |

           
               
            
                    
# Deploying application-binaries on supported-devices

Kindly follow the document at link:    

https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit?usp=sharing