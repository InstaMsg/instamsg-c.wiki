# Assumptions

It is assumed that the reader is familiar with the working of maestro-e220 in general, and the main purpose of landing here is to identifiy how to install the ioeye-binary.

If starting from absolute scratch on maestro-e220, please consult [this](https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit#heading=h.2jxsxqh).

# Terminologies

* _device_ is the maestro-e220 unit.
* _base-machine_ is the machine through which the _device_ is connected via ethernet-wire. A typical example is when the maestro-e225 device is connected to a windows-laptop via ethernet-wire.


# Steps to install IoEye-binary

* Ensure that the _device_ has [this](https://github.com/InstaMsg/instamsg-c/blob/master/setups/maestro-e220/maestro-e220-v220RC10-G-13042017.bin) image installed.     

* On the _base-machine_, run the following commands
                      
  * **git clone https://github.com/InstaMsg/instamsg-c.git**         
  * **cd instamsg-c/setups/maestro-e220**
  * **ls -lrth energy-meter_maestro-e220_***

* The last command would display the latest binary to be installed. At the time of writing this, the file name is **energy-meter_maestro-e220_11.9.0_11.9.0**

* Finally, run the following command (on the _base-machine_)

  * **sh rc10-setup.sh energy-meter_maestro-e220_11.9.0_11.9.0**

* Reboot the _device_.