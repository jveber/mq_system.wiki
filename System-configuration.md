# How does configuration work
Right now we support only Unix paths thus the configuration for MQ_System is stored in directory _/etc/mq_system_. The formet of config files is... well not exactly standard. It is:
`structured, hierarchical configuration`. It allows pretty robust way to write configurations unlike standard Unix confugrations however it requires a study to understand how the configuration files are strucutred. The strucure is similar to JSON but it's not a JSON. It is just [libconfig++ format](https://www.hyperrealm.com/libconfig/libconfig_manual.html#Configuration-Files).

# System configuration file
System configuration file is located on _/etc/mq_system/system.conf_ (this is hardcodded location - if you need to change it edit file _mq_lib.cpp_).
 
If you make a mistake in system configuration file all modules will refuse to start! And the error will be visible only in the default logging location - system log (syslog), beacuse since the configuration is not loaded the additional logging intefaces are not (yet) connected.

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
There is also basic configuration for module logging interface.

<pre>
log_level = 3;	# trace = 0, debug = 1, info = 2, warn = 3, err = 4, critical = 5, off = 6
</pre>

Log level (log_level) sets the verbosity of logging used by default by all modules. Individual modules may also support this setting in its configuration file, to override system setting and set different logging level individually. But unless overriden, the modules will log according this setting.

<pre>
log_file = "";			# eg. /var/log/mq_system/mq_system.log
log_db = "/var/db/mq_log.db";	# eg. /var/db/mq_log.db
log_mqtt = true;		# eg. true / false
</pre>

This setting is used to set the logging outpout of all modules. Since the system has it's own web interface, it is recommended to use log_db (interface for database logging configuration - database logging uses SQLite and separate file used only for logging!) and log_mqtt realtime logging interface supported by web client.

log_file may also be used to get additional log, easy to view using standard OS text tools (less, grep...). 

System logger is removed (replaced), once you set any of these loggers.

# What about configuration of individual modules
It is reccomended to use individual configuration file for every module to store it's configuration, also the libconfig++ is available as a part of standard module interface provided by system. So the modules that are managed/developed by me in this repository are using it. But configuration settings are different for individual modules thus it's described at pages dedicated to individual modules. 

External developers may decide what configuration settings and tools are used in their own modules (based on language they use) so the configuration of external modules may even ignore system configuration described above. Yet it is recommended to support it to ease the system configuration.