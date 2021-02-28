Module 05 - Simple Routing Lab
## How did you connect to the edge router?
In order to connect the edge router you need to first drag and drop the PC’s and your router to the screen. Then to connect the PC to the router you can use the Copper Cross-Over cable to connect the PC to the router. You can find this cable in the Connections section. 
## How did you configure the interfaces on your edge router?
I configured the interfaces on the edge router by clicking on the router and then clicking on the physical tab and adding the right cards to it. I added three of the PT-ROUTER-NM-1AM cards and then clicked on the Config tab. Then I selected the FastEthernet7/0 to 9/0 and set up the IP addresses and subnet masks in those areas.
## How do you use a sniffer in Packet Tracer?
In order to use the sniffer in Packet Tracer you need to add in a sniffer device to your network that you would like to examine the information being passed on. In order to do this you need to click on the “End Devices” button in the lower left corner of Packet Tracer. Then you can look for the device named sniffer and you can drag it into the network building area. Next you need to delete a wire connection and then rewire your devices together with the sniffer along the wired path to the router. In order to connect the PC to the sniffer you can use a copper straight-through cable. And you can do the same to connect the sniffer to the router. This way, you can see everything sent and received to and from that PC.
## What troubles did you run into and how did you solve it?
My PC0 failed to ping my PC2 so I will need to troubleshoot by going through each layer.
steps:
Physical layer (1): I made sure to turn on all the ports and I connected the PC’s with the correct wire (Copper Cross-Over). 
Data Link Layer (2): Deals with the protocols.
Network Layer (3): I looked to make sure that the IP addresses are set up correctly. This is where I found that I had swapped PC1’s address with PC2’s address for the default gateway. I tried to ping PC2 again from PC0 and I was able to ping it successfully. 