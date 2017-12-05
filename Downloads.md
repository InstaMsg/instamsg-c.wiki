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

| Platform | Development-Environment | Network-Medium(s) | Modem (for GPRS "native" cases) | Diagnostic-Logging-Medium | GPS |
| --- | --- | --- | --- | --- | --- |
| Linux-Desktop | Ubuntu | Ethernet, Wifi | - | File-System | No |
| Maestro-M100-3G | OpenAT (on Windows)| GPRS (2G/3G)  | - | Serial | Yes |
| Raspberry-Pi | Raspbian | Ethernet, Wifi | - | File-System | No |
| AR501 | Tivaware Toolchain (on Ubuntu) | GPRS (2G/3G) | Telit-GL868-Dual | Serial | Yes |
| Lanner-PC | Ubuntu | GPRS (2G/3G), Ethernet  | - | File-System | No |
| Maestro-E220 | OpenWRT (on Ubuntu) | GPRS (2G/3G), Ethernet, Wifi | - | File-System | No |
| Windows | Windows | Ethernet, Wifi | - | File-System | No |
| Proprietary SOC-1 | Keil (on Windows) | GPRS (2G/3G) | Simcom-800 | Serial | Yes |
| Proprietary SOC-2 | Native | GPRS (2G/3G) | Simcom-800C | Serial | Yes |
| Proprietary SOC-3 | Native | Ethernet | - | Serial | No |
| Proprietary SOC-3 | Atmel Studio (on Windows) | Ethernet, GPRS (2G/3G) | Simcom-5360 | Serial | Yes |

           
               
            
                    
# Deploying application-binaries on supported-devices

Kindly follow the document at link:    

https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit?usp=sharing