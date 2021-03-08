Module 06
# Class Activity 6.1 - Useful information 
IP address: 192.168.0.145
Subnet Mask: 255.255.255.0
## The binary representation of your IP Address:
11000000 10100100 00000000 10010001
## The binary representation of your Network Mask:
11111111 11111111 11111111 00000000
## The CIDR/Slash Representation of your Network Mask:
It would be 192.168.0.145/24
## The Network ID
11000000 10100100 00000000 00000000
So it is 192.168.0.0
## The Host ID:
The host ID would be 10010001 or 145
## The First Usable Host IP in my Network:
192.168.0.1
## The Last Usable Host IP in my Network:
192.168.0.254
## The Broadcast IP:
192.168.0.255

# Lab 6-1 - Subnetting Charts
## My Competed Chart: 
https://docs.google.com/spreadsheets/d/1ReqBO1JsAzXoTPVp1950CjGcRGu7kJnWPoK4egkkh7s/edit#gid=0
- Note: This chart is on my other school account.
## Lab Notes:
I think that this lab went really well. I was able to follow the video and create my own chart. I think that by having the knowledge of how to make a chart, I can be prepared when I need to do more Classful subnetting. I did not have any real difficulties with this lab.

# Lab 6-2 - Classful Subnetting - Packet Tracer
## Difficulties encountered:
I encountered some difficulty during this lab because I could not figure out what was causing the error message when I was making the connection from Foster to Skiff networks. I checked the layers of the OSI model to make sure that I was not missing anything, but I was still not able to figure out what the issue was. I looked up the error message online and I learned that the overlapping means that it thinks that the IP addresses are on the same network. I went back through every single IP address to make sure that it was correct and I also made sure that the subnet masks for each were set to 255.255.255.192. I also re-watched the video that was provided for us explaining how to set up a similar bunch of networks. I could not find out why everything else worked fine except for this one connection.
New Items Covered:
## RIP:
One of the new items covered was the RIP routing information. You need to have a set IP address because this will allow the router to know what networks are reachable. That is why I used it for the Joyce to Skiff and the Foster to Skiff networks. How you can find the RIP configuration area in the router is the tab “RIP” in the config area of the router.
## Serial Connections:
In this lab I learned about serial connections. The type that I used in this lab was the Serial DCE connection. I connected my routers with it and that formed my 192.25.10.96 and 192.25.10.128 networks. The serial connections need to be configured on each router. The way to configure them is to look on your router for the tab “Serial0/1/0” or “Serial0/1/1” in the config tab. One important thing to do is to set the clock rate of each connection to be the same. In this lab I used a clock rate of 64000. Then you need to set the IP address and subnet mask of that Serial0/1/0 or Serial0/1/1. The last thing you need to do in this area is to turn on the Serial0/1/0 or Serial0/1/1. 
## Other useful information:
Installing the NIM-2T serial NIM (2-ports) to your router could be useful in the future. In order to install this you first need to click on your router and then click on the physical tab of your router. The next thing you need to do is turn off the router by clicking on the “I/O” button on the far right of the router. Then you can select the NIM-2T from the list of addable items on the left of the screen. Finally you can drag the selected NIM-2T from the bottom right corner onto the blank open area on the router.
