# Purpose

This page lists down the steps to integrate a new device with InstaMsg-Library in C.

# Overview of the code-architecture

InstaMsg code is divided into two categories ::

* **Common** code, which is completely device-agnostic. The device-implementors must not worry of this section.

* **Device-Specific** code, which needs to be implemented per-device.

Ultimately, a single-binary would be built, by compiling-and-linking the code of both the **Common** and **Device-Specific** sections together.


### Important things to know

* **Common** code is **100% bare-metal C**.

 This means that this section of code is compilable on any device with a bare-metal-C compiler, and does not require any fancy OS-libraries.

 This inherently means that above code is compilable on ***any*** C-compiler (since every C-compiler, however small or advanced, has to support bare-metal-C rules).

* **Common** code is **100% Single-Threaded Code**. 

 This is in keeping with the mantra of sticking to bare-metal-C (because multi-threading libraries are very device-specific, with some devices not having the luxury of multi-threading at all).

* **Device-Specific** code-implementors are free to choose whatever libraries they desire.

 The only thing that should be remembered is that the entry- and exit-points of every device-specific code-method must be wrapped in a pseudo-synchronous context. 

 For example, a device might choose to implement a method *get_modem_serial_number* through a AT-command which responds in an (asynchronous) interrupt-driven manner. This is fine, as long as the **Common** driver/callee code receives the result of *get_modem_serial_number* in a pseudo-synchronous manner.

# Steps

1)  
Clone the repository

`git clone git@github.com:InstaMsg/instamsg-c.git`  
`cd instamsg-c`

2)  
Create a folder for the new-device, in which the **Device-Specific** code will be implemented.  

`cp -r device/stub/ device/test_device`


