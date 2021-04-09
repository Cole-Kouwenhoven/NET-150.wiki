Module 11
## **Assignment 11-1: VLAN Homework**

## Notes About VLANS:
VLANS are based on Logical connections instead of the physical connections.
Without a router you can’t have devices communicate across different VLANS. 
Devices that are on the same VLAN can communicate with other devices on the same VLAN if they are connected with a switch or if the switch has a trunk port that reaches the other switch. 

A Trunk port is used for connecting switches together. Trunk ports can carry many different VLANs data at the same time. 

Access ports are used to connect the switches with the device that is going to be a part of the VLAN. They can only be assigned to one VLAN whereas the Trunk port can be assigned to many VLANS.

## Slide 12 “Intro to VLANS Lecture Slide Example”
This showed a picture of two different VLANS that were set up using two switches and then using a Trunk port to connect the two. There was no router so any of the devices from VLAN 10 could not communicate with any of the devices from VLAN 20. Only the devices on the same VLAN can communicate or ping each other without needing a router.

## Creating a VLAN on a switch: 
In order to create a VLAN on the switch you click on the config tab of the switch and then you click on the button titled “VLAN Database”. Then you can just enter the number and name of the new VLAN you want to create.


## Setting up the access ports:
In order to set up the access port you need to go into the config area of the switch and then click on the port that your end device is going to connect to. Then you need to select the VLAN and make sure that is not set to the default of 1 still. Then once that is done you can connect the device to the switch and it should be on that VLAN.

## Setting up Trunk ports: 
To configure the trunk port of the switch you just need to switch the port type from the default of access to trunk when clicking on the port in the config area of the router. Then it will have all of the different VLANs selected so it can carry all of their data to the next switch.

