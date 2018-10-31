
# MQTT Message - Topic
There are two basic branches for communication:
* "status/#" - for sensors reporting data
* "set/#" - for sensors to set data

The content of "#" is the name of the sensor - for example "home/kitchen/powerplug" topic in MQTT is used to report value of this sensor.
this sensor is reported in MQTT like "status/home/kitchen/powerplug" and if you want to write some data to this sensor the module use "set/home/kitchen/powerplug". 

There are also used some additional branches for special purposes:
* "app/#" - for special application functions (reserved for inter-module communication) with one reserved exception below. I recommend using "app/demon_name/command" for example "app/exe/reload" is used for reloading execution scripts by execution module.
* "app/log/message" - special type of inter-module logging used by basic module library.


# MQTT Message - Content
Status & Set messages are same.

Both are used for value communication. The JSON format is used for message exchange. It has some advantages because if you connect to the MQTT broker using some "sub" program eg. "mosquitto_sub -topic #" you can see the communication and eventually debug it.

Basic message content is:
JSON OBJECT (container) { JSON STRING (name), JSON NUMBER (value) or JSON ARRAY (container) [ JSON NUMBER (value),  JSON STRING (units)] }
