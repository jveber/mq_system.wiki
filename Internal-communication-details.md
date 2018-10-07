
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