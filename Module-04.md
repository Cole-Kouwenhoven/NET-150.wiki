Module 04

## Tech Journal For Lab 4-1 Simple Routing Lab
### "How do you set the gateway address on a workstation in Packet Tracer?"
To set the gateway address on a workstation in Packet Tracer you need to first click on the workstation. Then you click on the tab titled Config. Next click on the settings subcategory under the Config tab. After that on the right you will see the input area with the name Gateway. This area is where you then enter the address and set the gateway for your workstation.
### "How do you set the IP and subnet mask on different interfaces of a multilayer switch?"
To set the IP and subnet mask on different interfaces of the multilayer switch you first need to click on the multilayer switch. Next you need to click on the interface FastEthernet0/1 or whatever one you connected your device to. Next it will pop up the menu that has an entry area for the IP Configuration. This holds the entry areas for the IP Address, and the Subnet Mask. Next you should enter in the IP Address of the device you want to connect. To do this you need to type in the IP address into the IP Address area in this IP Configuration section. After this the subnet mask is the only other thing that needs to be entered. It automatically will fill in, but you can change it if you would like to. (Note: each of the ip addresses should be different for every interface because they are all connected to different devices.)
### "How do you enter simulation mode in Packet Tracer?"
To enter the simulation mode on Packet Tracer you need to open up your packet tracer. Next you need to look in the bottom right corner of your screen on Packet Tracer. You will see the Realtime and Simulation buttons. You can click on the Simulation button and it will open the simulation mode.
### "How do you set which types of packets you want to see in Simulation Mode?"
To set the type of packet(s) you want to see in simulation mode you can click on the Show All / None button at the bottom of the simulation screen window. Next you click on the Edit Filters button right next to the Show All / None button. Next the window shows up that allows you to set the type of packets you want to see in the simulation. You can just click to select the type of packets you want. Then close the selection window and your selection will be there in the simulation window. 


## Tech journal for Lab 4-2 Observing ARP in Packet Tracer
### How to get into the Switch CLI command line interface? 
Click on the switch and then click on the tab titled CLI. After you click on CLI you will see the command line interface. You can type in the commands listed below to help find information like the mac address table of the switch.
### CISCO CLI / Console Commands learned so far:
```enable``` command allows you to switch to the administrator section of the switch.
```show mac-address-table``` command will display your switch’s MAC address table when typed into the console of your switch.
### Other interesting information:
An example of four different addresses on the same network could be 10.10.10.X. So you could have it be like 10.10.10.100 or 10.10.10.101 as an IP address. This could be useful in the future if you need to know what IP addresses on the same network could look like.


## Tech Journal Entry for Lab 4-3 Simple 2-Network Packet Tracer Lab
Tips and tricks: 
### Saving NVRAM:
To save the NVRAM on your router you can click your router and then click the Config tab and then go to the global settings. Next you can see the NVRAM section and you can click on the “Save” button. 
### Powering Off Router:
To power off a router you can click on the router and then click the “Physical” tab. Next you can click on the power button (the one that has the I / O on it and has a green dot). This will turn the router off.
### Finding PDU Info:
To find the PDU information in the simulation area you can click on the ICMP packet. Then you can click on the PDU Details for either the Inbound or Outbound information. In the PDU details you can see the sending and receiving MAC addresses. 

## Issues this week that might have been encountered and how they were solved:
I was having trouble connecting my router to the rest of the network so I clicked on the router and made sure that the configuration was correct for the IP's. I also looked to see if each of the ports actually were turned on. It turns out that you need to actually turn each port on for the router to work correctly.
