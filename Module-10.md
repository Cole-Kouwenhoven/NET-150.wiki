# Module 10
## Lab 10-1 Packet Tracer - RIP Lab - Tech Journal

## Steps to add an entry for configuring RIPv2 on Cisco Packet Tracer
1. Click on the router
2. Click on the CLI tab
3. From the “Config” mode you need to type in the command “router rip”
4. Then type in the command “version 2”
5. Then type in the command “network network address here” so that it looks like this example: “network 10.10.20.0” and then hit enter. 
6. Repeat step 5 for each of the networks that are connected to the router.
   Then you can just exit the configuration by typing in the command “exit”.

## Include any troubleshooting steps you had to take
I had some trouble with enabling the RIPv2 for the R3 and R1 routers because I needed to go into the RIP area first in the configuration area of the router and then click on it a few times to get it to say “%SYS-5-CONFIG_I: Configured from console by console” in the command line. Then it worked just fine for me but it was a little weird that it was not working before. I think I just did it wrong the first time I tried it with the new router because in router 2 I had no problem setting up the RIPv2. I also ran into some trouble figuring out what networks to plug into the RIPv2 for each router. I read into it more and realized that all the networks that were connected to the router needed to be set up in the RIPv2. Also finding the RIP packet details in the last part of this lab had a small challenge for me because I saw the regular RIP area but then the RIPv2 is not titled as RIPv2. Instead it just is shown as address family: 2. And then it has many areas that list each of the network info that are sent to the PC2 from PC1. 

