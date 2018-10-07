# Basic description
Mq_system is a home automation system based on MQTT protocol communication. The basic idea is the use of a unified communication interface (MQTT) and the strategy of divide and conquer. Thus it's not a single application but a set of applications (modules).
# The Goal
At a time when I was thinking about / choosing an open source home automation system I came across and tried some existing solutions. Often these are monolithic solutions of one relatively complicated program resolving everything. Unfortunately, if I tried to modify these solutions and add another sensor I needed, it was either very difficult, or it affected the rest of the functional solution by crash or stall.

I lacked a solution that would be very simple, scalable, extensible and stable. That's why I have designed & developed the MQ System.

# Scheme
![Basic system scheme](https://github.com/jveber/mq_system/blob/master/mq_system_diagram.svgz?raw=true)

# Basic Design 
Basic functionality of the solution is handled by standard widely used server - MQTT broker. You may choose what broker you want to use - I use Mosquitto. Of course non-working MQTT broker is a big problem, because inter-module communication is not provided thus most of the modules are not able to fulfill it's purpose. So it's necessary to pick stable MQTT broker.  

The rest of the MQ System is expandable. Of course every crashed part means problem, because you lack it's functionality, but the rest of the system works - there are no hard dependencies thus crashed driver means you can't work with devices of that module, but you may use other devices without problem.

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