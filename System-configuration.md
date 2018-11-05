# How does configuration work
Right now we support only Unix paths thus the configuration for MQ_System is stored in directory _/etc/mq_system_. The formet of config files is... well not exactly standard. It is:
`structured, hierarchical configuration`. It allows pretty robust way to write configurations unlike standard Unix confugrations however it requires a study to understand how the configuration files are strucutred. The strucure is similar to JSON but it's not a JSON. It is just [libconfig++ format](https://www.hyperrealm.com/libconfig/libconfig_manual.html#Configuration-Files).

# System configuration file
System configuration file is located on _/etc/mq_system/system.conf_. 
If you make a mistake in system configuration file all modules will refuse to start. And the error will be visible only in the default logging location (system log), beacuse since the configuration is not loaded the additional logging intefaces are not (yet) connected.

This file contain only basic configuration used by all modules.
## Connection
There are MQTT connection settings:

<pre>
connection:	{
	host = "127.0.0.1"; # MQTT host (default on localhost)
	port = 1883;      # MQTT port (default 1833)
};
</pre>

As you can see it is pretty simple and it is also possible to use remote MQTT broker. So the system may be distributed - if you have more devices that collect sensor data you may use MQ_System and collect all the data over the network.

Right now the basic library (mq_lib) does not support secured (TLS) connection. It won't be probably problem to add it but right now since I'm using it only locally I did now require it and I got some problems to compile Mosquitto with LibreSSL thus I decided not to add this feature yet.

## Logging