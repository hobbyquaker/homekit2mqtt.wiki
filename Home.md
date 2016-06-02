# Getting Started

## Configuration

Before doing anything, you need to configure each MQTT device you want to expose via HomeKit.

You do this by creating a [homekit2mqtt.json](https://github.com/hobbyquaker/homekit2mqtt/blob/master/example-homekit2mqtt.json) file.

In this example, we're going to use a fake switch that will turn a fan on and off:

    "Fan": {
      "service": "Switch",
      "name": "Fan",
      "topic": {
        "statusOn": "fan/status",
        "setOn": "fan/set"
      },
      "payload": {
        "onTrue": 1,
        "onFalse": 0
      },
      "manufacturer": "Awesome Inc.",
      "model": "Switch"
    }
  
Let's walk through this.

We are telling homekit2mqtt to listen on the MQTT topic `fan/status` for a JSON object with a `val` attribute.

Using the `onTrue` and `onFalse` attributes, we have told homekit2mqtt that when the `fan/status` topic has a value of `{"val":"1"}` then the fan is "on" and if it has a value of `{"val":"0"}` then the fan is "off".

The `onTrue` and `onFalse` attributes are also used when homekit2mqtt passes messages from HomeKit. In this example, homekit2mqtt will publish `1` to `fan/set` when a HomeKit device marks the fan as "on" and `0` to `fan/set` when a HomeKit device marks the fan as "off".

After you are happy with your configuration file, start homekit2mqtt:

    homekit2mqtt -m /home/egranlund/homekit2mqtt.json -v debug

## Communicating MQTT to HomeKit

To push information to HomeKit from MQTT, use the following command:

    mosquitto_pub -h <IP_ADDRESS> -t <TOPIC> -m '{"val":"<VALUE>"}' -r
    
For example, if the fan is currently on:

    mosquitto_pub -h 192.168.1.200 -t fan/status -m '{"val":"1"}' -r
    
This also applies for accessories such as thermostats:

    mosquitto_pub -h 192.168.1.200 -t thermostat/status/CurrentTemperature -m '{"val":"32"}' -r

## Communicating HomeKit to MQTT
 
Going the other direction, we need to configure our MQTT device to listen on the `fan/set` topic, change the state of the fan, and the publish the state of the fan back to MQTT.

This looks something like this:

	# get status
    mosquitto_sub -h 192.168.1.200 -t fan/set
    
    # if set = 1
    <turn the fan on>
    mosquitto_pub -h 192.168.1.200 -t fan/status -m '{"val":"1"}' -r
    
    # if set = 0
    <turn the fan off>
    mosquitto_pub -h 192.168.1.200 -t fan/status -m '{"val":"0"}' -r