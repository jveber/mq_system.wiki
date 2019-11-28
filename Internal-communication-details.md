
# MQTT Message - Topic
There are two basic branches for communication:
* "status/#" - for sensors reporting data
* "set/#" - for sensors to set data

The content of "#" is the name of the sensor - for example, "home/kitchen/powerplug" topic in MQTT is used to report the value of this sensor.
This sensor is reported in MQTT like "status/home/kitchen/powerplug" and if you want to write some data to this sensor, the module using "set/home/kitchen/powerplug". 

There are also used some additional branches for special purposes:
* "app/#" - for special application functions (reserved for inter-module communication) with one reserved exception below. I recommend using "app/demon_name/command" for example "app/exe/reload" is used for reloading execution scripts by execution module.
* "app/log/message" - a special type of inter-module logging used by the basic module library.


# MQTT Message - Content
Status & Set messages are same.

Both are used for value communication. The JSON format is used for message exchange. It has some advantages because if you connect to the MQTT broker using some "sub" program, e.g., "mosquitto_sub -topic #" you can see the communication and eventually debug it.

Basic message content is:

JSON OBJECT (container) { JSON STRING (name), JSON NUMBER (value) or JSON ARRAY (container) [ JSON NUMBER (value),  JSON STRING (units)] }

Let's mention that **value** maybe also other types than JSON NUMBER - it may also be BOOL, STRING...

So the example of the message is:

Topic: "status/home/kitchen/thermostat" 

Message: { "Temperature", [ 24.5 , "°C"] }

Also the sensor may report more than one value at once for example:

Message: { "Temperature", [ 24.5 , "°C"], "Humidity", [45.5, "%" ] }

The message is bound to the time it is sent/received; thus, the time is not reported, and also it is not possible to send more values at once.

# MQTT Communication
All modules (servers) contain MQTT client that is connected from start to central MQTT server (broker). This is because of logging but also because module without connection to MQTT broker can't receive/send data from/to other modules and is useless.

MQ_System also contains programs without MQTT, but such are called tools and are used to help with network scanning and with the configuration of related network modules (servers).  