# Basic description
MQ System is a home automation system based on MQTT protocol communication. The basic idea is the use of a unified communication interface (MQTT) and the strategy of divide and conquer. Thus it's not a single application but a set of applications (modules or servers if you want).

# The Goal
I own little Raspberry Pi and also a lot of different devices connected to this piece of hardware. Of course there are a lot of home automation solutions using one "system" that handle everything but using such systems limit you (not all sensors are available) and also mostly sensors and controller are really expensive together. So I got lot of different sensors using heterogenous communication systems. But I need to make this all working together...

At a time when I was thinking about / choosing an open source home automation system I came across and tried some existing solutions (Domticz, HomeAssistant and some other). Often these are monolithic solutions of one relatively complicated program resolving everything. Unfortunately, if I tried to modify these solutions and add another sensor I needed, it was either very difficult, and/or it affected the rest of the functional solution by crash or stall.

I lacked a solution that would be very transparent, scalable, extensible and stable. And that would give me some controll over the system to see what the f**k is happening inside the system. That's why I have designed & developed the MQ System.

MQ System is supposed to be:
* transparent (you may track to some degree what is going on), 
* scalable (it is process based and it may be distributed over the network so there is pretty high potential for scalability if needed),
* extensible (it is easy to add another driver - anyone with some programming skill should be able to do it),
* universal (it is possible to add any functionality you need),
* stable (one unstable part does not affect the rest of the system).

The MQ System is composed of small narrowly focused programs that does only small fraction of fuctionality as best as it can. The approach is similar to the basic idea of unix programs/tools.

This means for contributing developers an advantage because they do not need to build additional part of complex system, that is ruled by another developer who sets the rules for coding and also sometimes forgets to metion some :). They simply can develop their code their way (in their language and comletly separately from the rest of the system. They just need to follow some basic rules to make it all working together. There is also minimal chance of affecting the rest of the system by unstable driver.
  
# Scheme
![Basic system scheme](https://github.com/jveber/mq_system/blob/master/mq_system_diagram.png)

# Basic Design 
Basic functionality of the solution is handled by standard widely used server - MQTT broker. You may choose broker you want - I use Mosquitto. Of course non-working MQTT broker is a big problem, because inter-module communication is not provided thus most of the modules are not able to fulfill it's purpose. So the MQTT broker is kind of stablity bottleneck and you need to pick some reliable broker. 

The rest of the MQ System is expandable. Of course every crashed part means problem, because you lack it's functionality, but the rest of the system works - there are no hard dependencies thus crashed driver means you can't work with devices of that module, but you may use other devices without problem.

# Target audience
MQ System is not for everyone. 

First of all if you are using one type of sensors for example Z-Wave, you shoud use some specialized system for this kind of sensors and you do not need something like this. MQ System is for people who got more sensor systems and they need to make them all work together.

It is highly configurable but the overall complexity and lack of working installer scripts makes the system kind of hard to install and configure. As I mentined above it is not one program that you just execute and you see everything working.

So the target adience is not (yet) BFU that install some software and just see everything working or click something in graphic interface to see everything working... 

Right now it is ready for skilled ideally Unix/Linux user who knows at least how to write something into comfiguration files and who is willing to spend sime time resolving issues: looking into wiki here, into system documentation and maybe even looking into code sometimes.

***

# Want to know more about it?
[[Internal communication details]]


# MQTT Message - Topic
There are two basic branches for communication:
* "status/#" - for sensors reporting data
* "set/#" - for sensors to set data

The content of "#" is the name of the sensor - for example "home/kitchen/powerplug" topic in MQTT is used to report value of this sensor.
this sensor is reported in MQTT like "status/home/kitchen/powerplug" and if you want to write some data to this sensor the module use "set/home/kitchen/powerplug". 

There are also additional branches for some special purposes:
* "app/#" - for special application functions (reserved for inter-module communication) with one reserved exception below.
* "app/log/message" - special type of inter-module logging.


# MQTT Message - Content
Status & Set messages are same. 