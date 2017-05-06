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

| Platform | Development Over OS/Native | Network-Medium(s) | Diagnostic-Logging-Medium | GPS | Media-Streaming | 
| --- | --- | --- | --- | --- | --- |
| Linux-Desktop | OS | Ethernet, Wifi | File-System | No | Yes |
| Maestro-M100-3G | OS | GPRS (2G/3G)  | Serial | Yes | No |
| Raspberry-Pi | OS | Ethernet, Wifi | File-System | No | Yes |
| AR501 | Native | GPRS (2G/3G) on Telit-Modem via native AT-commands | Serial | No | No |
| Lanner-PC | OS | Ethernet, GPRS (2G/3G) | File-System | No | No |
| Maestro-E220 | OS | Ethernet, Wifi, GPRS (2G/3G) | File-System | No | No |
| Windows | OS | Ethernet, Wifi | File-System | No | No |
| Proprietary SOCs | Native | GPRS (2G/3G) on Simcom-Modem via native AT-commands | Serial | No | No |

           
               
            
                    
# Deploying application-binaries on supported-devices

Kindly follow the document at link:    

https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit?usp=sharing