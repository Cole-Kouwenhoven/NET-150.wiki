# This is for labs 12.2 and 12.1

## Lab 12.1 Analyze a Wireless Network Tech Journal:
I was able to access my router configuration web page. I was able to use this configuration area to find the MAC address, IP address, encryption type, and more. I could see all of the devices that were connected to the wireless router and I could see the router’s SSID and password. I had not seen this configuration area in the past, so it was cool to get to see it and look through all of the settings. I did not know that there were so many devices connected to the routers. I guess that a lot of devices are wireless and need to rely on the wireless router in order to connect to the rest of the network. I also got to look at information about not only the wireless router, but also the network and also the settings for that as well. I accessed all of this information by getting a link and then entering in a username and password into the website. I did not know that you could just look at all of the information about your router and all of the connected devices through this site. I think it is extremely cool that I am able to look through and see all of this information. I do want to note that there are different wireless routers so I think that I got the correct information for the default gateway and MAC address of the wireless router that my computer uses. I used commands like ‘ipconfig/all’ and also ‘netsh wlan show profiles’ to find what some of the different wlans are named. 

## LAB 12-2- Building a WLAN in Packet Tracer Tech Journal: (Images / Screenshots For Some Notes Did Not Load So They are In Lab Still)
### Challenges During Lab
### Laptop Setup for wireless: 
Configuring the laptops was one issue that I ran into because I did not change out the default module with the wireless Linksys-WPC300N module for each of the three laptops. I first needed to turn the laptop off, and then I was able to remove the default module and select and add the new module that allowed me to then connect wirelessly. 

Above is a screenshot of me having changed the laptop to have a WPC300 module instead of the default one. This had to be done on all three of the laptops. (Did not load - On document though)

### Setting up the wireless connections:
In order to configure the connection between the wireless router and the laptop, I first needed to click on the laptop and go to the desktop menu. Then, when I clicked on the desktop I went to the “PC Wireless” button. I then went and clicked on the “Profiles” tab. From the profiles area I then clicked on the “new” button to create a new entry. I then went through the setup and configuration progress of the connection of the adapter by clicking on “Advanced Settings”. I needed to know the router’s SSID, and also the password phrase that I set up in the wireless router. I also had previously set the wireless security to be WPA2-Personal. I also used DHCP for getting the network settings. After configuring this adapter, I then clicked on the save button and clicked the “Connect to network” button. I learned that sometimes you might need to go through this same process a couple of times even if you enter the right information just because there is some sort of glitch with a packet tracer. Also if it does not work then you can just click the edit button that is right next to the New button and go back through all of your choices to find the problem.
(Images Did not load - On document though)
### Finding Wireless Router:
I did have some trouble finding the wireless router in the lab. I figured out with some help that it is located under the “Wireless Devices” section and not the “Routers” area of the different devices that you are able to add into the packet tracer. 
Image of where to find router:

### Notes From Wireless Router Configuration:
The wireless router was configured by having Internet, LAN, and Wireless that were being used. First the Internet was configured to have an IP of 192.168.1.100. The default gateway was 192.168.1.1. The other port was a LAN port and was using the IP of 192.168.0.100. The default gateway for the LAN was 192.168.0.1

### Notes About Setting up IP addresses and also DHCP(Dynamic Host Configuration Protocol):
For this lab I set up the IP addresses using the provided chart. The network was the IP 192.168.0.0/24 and the Laptops were set up as DHCP so that they could be assigned their own IP addresses. All of the laptops had the same default gateway of 192.168.0.1. Also the server needed to be configured so that it had an IP address of 192.168.30.15 and it also had a default gateway of 192.168.30.1. This was the regular router. This regular router was 192.168.1.1 for the Fa 0/1 and then 192.168.30.1 for the Fa 0/0 interface.

(Images did not load - On document though)
This shows the configuration for Wireless on laptop 3. You can check here to make sure that the SSID is correct, the PSK Pass Phrase is correct, the Authentication type and also you can see the encryption type that you have selected and also if you selected DHCP you can see the Laptop’s IP address and Subnet mask as well here.
