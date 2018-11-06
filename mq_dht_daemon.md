DHT daemon is a module, that supports [DHT22](https://cdn-learn.adafruit.com/downloads/pdf/dht.pdf) sensors, that are really cheap & that measure temperature & humidity. Tehnically it should be able to support also DHT11 (with small change) but I was not able to test it, so only DHT22 is supported right now.

DHT is "one-wire" sensor. Unlike Dallas 1-Wire it is one wire per sensor so the sensor may be connected directly to RPi pin.
 