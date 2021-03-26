## Lab 9-1 -Packet Tracer: Static Routing
### Imagine a larger internet network with 25 different network segments (subnets). What would the challenge be with using "static routes"? 
The larger internet network would have many more routers to configure with many more possibilities for the routes. So you would need to spend a ton of time setting up all of the routers if you are using static routes. Also since you have many different subnets you will need to configure the static routes of each router and that will take a long time and you could make an error in one and then not see it until way later and it could be harder to find the error. One problem that I had with my router 2 was that I accidentally entered the wrong next hop address and that made it so even though I configured my third router right, I needed to go back through all of them to find the problem. I ended up finding the error when I looked through the router static routing in the config tab. I then just deleted it and added the right information for the static route.

### Create entry for configuring static routes so that you can use it as a reference for future labs.
In order to configure the static route tables you would need to follow the following steps:
First you need to click on the router that you want to configure.
Next you need to click on the CLI tab and then go into the command area.
Then you can type in the command “enable” and hit enter.
Then you type in the command “config terminal” and this will allow you to set your static routes. 
Then for typing in the static routes you need to put them in the following order/look into the command area.
Destination IP address for the network (single space) Subnet mask of network (single space) next hop path IP address (then hit enter)
Example:
192.168.30.0 255.255.255.0 10.10.20.2
Then you click enter and if there are no errors, then it will be entered into your router as a static route. Then you can just enter in another route in the same format / order that is seen above and hit the enter button to configure the router to have that static route as well.
This will help with doing static routing in the future because I will be able to look back at this example of what I need to do to configure the router’s static route(s).
