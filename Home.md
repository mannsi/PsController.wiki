# Ps Controller

## API

Using the local web API you can control the DPS201 any which way you like. Below are the available operations and examples.

### All values

A single call will return all the values available from the device. 

`curl "localhost:8080/all_values"`

{"current_limit_mA": 20.0, "output_voltage_V": 2.0, "target_voltage_V": 2.0, "output_on": 1, "connected": 1, "output_current_mA": 7.0}

### Voltage

Calling without parameters returns the output voltage of the device in [V]. Calling with the parameter 'target_voltage_V' sets the devices target voltage. 

`curl "localhost:8080/voltage"`

2.0

`curl "localhost:8080/voltage?target_voltage_V=3"` 

### Current

Calling without parameters returns the output current of the device in [mA]. Calling with the parameter 'current_limit_mA' sets the devices current limit. 

`curl "localhost:8080/current"`

19.0

`curl "localhost:8080/current?current_limit_mA=100"`

### Output on

Calling without parameters returns if the devices outputs are on. Calling with the parameter 'on' sets the output switch to on or off

`curl "localhost:8080/output_on"`

1

`curl "localhost:8080/output_on?on=0"`

### Device detected

Calling without parameters returns if a device is detected at all and if there are any possible authentication issues 

`curl "localhost:8080/device_connected"`

{"connected": 1, "authentication_error": 0}

