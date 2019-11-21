
### Dimmer using the digiDIM firmware

```yaml
- platform: mqtt
  name: "TuyaTest"
  state_topic: "stat/TuyaTest/POWER"
  command_topic: "cmnd/TuyaTest/POWER"
  availability_topic: "tele/TuyaTest/LWT"
  brightness_state_topic: "stat/TuyaTest/RESULT"
  brightness_command_topic: "cmnd/TuyaTest/Dimmer"
  brightness_scale: 100
  brightness_value_template: "{{ value_json.Dimmer }}"
  qos: 1
  payload_on: "ON"
  payload_off: "OFF"
  payload_available: "Online"
  payload_not_available: "Offline"
  retain: false
```

### Dimmer using the TuyaMCU Command Setup

```yaml
- platform: mqtt
  name: "Sink Light"
  state_topic: "stat/SinkDimmer/RESULT"
  value_template: "{{ value_json.POWER }}"
  command_topic: "cmnd/SinkDimmer/POWER"
  availability_topic: "tele/SinkDimmer/LWT"
  brightness_state_topic: "stat/SinkDimmer/RESULT"
  brightness_command_topic: "cmnd/SinkDimmer/Dimmer"
  brightness_scale: 100
  brightness_value_template: "{{ value_json.Dimmer }}"
  qos: 2
  payload_on: "ON"
  payload_off: "OFF"
  payload_available: "Online"
  payload_not_available: "Offline"
```