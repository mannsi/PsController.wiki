# Ps Controller

## API

Using the local web API you can control the DPS201 any which way you like. Below are the available operations and examples.

### All device values
**Get:**  `curl "localhost:8080/all_values"`

```json
{
    "current_limit_mA": 500.0,
    "output_current_mA": 480.0,
    "target_voltage_V": 2.0,
    "output_voltage_V": 2.0,
    "output_on": 1,
    "connected": 1,
    "authentication_error": 0
}
```

### Voltage (V)
**Get:**  `curl "localhost:8080/voltage"`

**Set:**  `curl --data "target_voltage_V=3" "localhost:8080/voltage"` 

### Current (mA)
**Get:**  `curl "localhost:8080/current"`

**Set:**  `curl --data "current_limit_mA=500" "localhost:8080/current"` 

### Output on
**Get:**  `curl "localhost:8080/output_on"`

**Set:**  `curl --data "on=0" "localhost:8080/output_on"` 