Module 03

## Tech Journal - Lab 3-1 - ARP Observation

## How to open an Admin Command Prompt:

In order to open the Admin Command Prompt you first need to go into the search bar on your start area. Next you need to search in that area and type in “Command Prompt”. The command prompt will pop up and you can right click on it. It will then open the little menu that says “Run as administrator”. You click on that button and then it will open the admin command prompt.

## How to dump your arp cache:
In order to dump your arp cache you need to first open the command prompt. Then you type the command “arp -d”. Then hit enter. This will work on Windows. For Mac you can type in the command “sudo arp -d” to get rid of your arp cache.

## How to see your arp cache: 
In order to see your arp cache you can type in the command "arp -a" into your command prompt once it is opened. It will then show all the saved addresses in your arp cache.

## ipconfig command:
To use the ipconfig command you open the command prompt and then you can type in “ipconfig” or “ipconfig /all” depending on how much information you want to see. Then just hit enter and then it will run the command.

## Any Wireshark info that is useful:
You can sort by the different protocols by clicking on the column titled “Protocol”. You can also sort for items by using the search area. Then you can hit the enter button to find what you need to find. You can click on each individual message to see more information about the source, destination, message, MAC address, IP addresses, and much more. 

## Any issues you ran into and how they were resolved:
I had to look for a new website to try and get an ARP request because the yahoo.com information was saved on my router so it did not need to send a request because I had been on that site before. I chose to just find a site that I had not been on before like “dhgate.com” and it fixed the problem I had.

## Make sure to reflect on this exercise as well:
In this exercise I was able to experiment with ARP broadcasts, requests, and replies. I was able to use Wireshark to capture these ARP protocol broadcasts, requests, and replies. I then looked at the information inside of both the request and reply to find the information like sender and receiver addresses and the actual messages sent in each. I used the Admin Command Prompt in this lab as well to do the ping, ipconfig /all, arp -a, and arp -d commands. The arp -a command is used to show your ARP cache and the arp -d command is used to delete your ARP cache. I had a lot of fun with experimenting with this lab and I was able to learn a lot about how to locate the ARP protocol in Wireshark.
