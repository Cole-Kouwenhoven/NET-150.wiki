Module 12
## Lab 11-1: VLANs in Packet Tracer Part 1 - POP Quiz!
### Entry for creating VLANs on a switch:
In order to configure a switch to have VLANs is to click on the switch and then go to the config area by clicking on the "config" tab on the switch. Next you need to click on the "VLAN Database" area of this area. Then you need to manually enter in the VLANs to have their own number and name. If you have many VLAN's then you need to make numbers and names for each. Then when you connect your end devices to your switch you can make the port a Trunk or Access port and it will have the VLAN(s) that you just created there.
### Entry for configuring an interface as an Access port:
If you want to configure a port of a switch to be an access port you need to first click on your switch and then go to your "config" tab. Next you need to click on your port that you want to be the access port for your device on your VLAN. You are then able to choose if you want the port to be a "Trunk" or an "Access" port in the middle left of the port configuration area. You should select the "Access" so that it is now an access port. Then you can pick the individual VLAN that you want the device on by the area on the right of that same configuration area for that port. It can only have one VLAN selected because it is an access port and not a trunk port.
### Entry for configuring an interface as a Trunk port:
To configure a trunk port for the switch you need to start by clicking on the switch and then you click on the "config" tab. Next you need to click on the port that you would like to make a trunk port. Preferably you should use a Gigabit port or any other bigger port because their will be more data traveling on it. Next you can look to the left of that configuration area for the port and you will need to switch the type from "Access" to "Trunk". This will make it into a trunk port. Then it will automatically select all of the VLANs that you have on the switch. To make sure of this you can look in the area on the right for selecting the VLAN of the device and it should have all of them checked / selected. Then you are done.
### Any Troubles Encountered:
If you don't use the VLAN Database area of the config tab on the switch to set up your VLANs first, then you won't be able to set up the ports / end devices to be on the VLANs that you want them to be. The order does matter for this.

## Lab 11-2: VLANs in Packet Tracer Part 2
### How to configure a router for VLANs:
There are a few steps that are needed to configure the router for the VLANs. Step one is to connect the router to the switches and make that connection a trunk port so that all of the VLANS can use it. Next, just click on the port that you connected to the router and you will need to remember what one it is. Then you can go into the CLI and type in the following commands. You will need to do this per VLAN.

### Trouble Encountered:

## TCP/IP Lab
### In your own words describe how the TCP 3 way handshake works:
The TCP 3 way handshake works by using a TCP / IP network and it requires two different devices. First, the sender of the information sends a packet with the sequence number to connect with the other device. Next there is the acknowledgement number to let the sending device know that the other connected device has accepted the SYN flag. The synchronization flag is sent as a packet from the sender to the other connected device. The ACK flag or the acknowledgement flag is then sent back to the original sender of the SYN flag. Finally, the FIN flag is sent by the original sender of the first SYN flag to close the connection between the two devices. This finished packet is used so that the two connected devices can terminate the session / connection. 
