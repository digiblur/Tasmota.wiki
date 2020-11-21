
### All Dimmers

Run the following on the Tasmota console:  
`SetOption59 1` - Enable tele topic reporting after a light state change  

```yaml
- platform: mqtt
  name: "Sink Light"
  state_topic: "tele/SinkDimmer/STATE"
  state_value_template: "{{ value_json.POWER }}"
  command_topic: "cmnd/SinkDimmer/POWER"
  availability_topic: "tele/SinkDimmer/LWT"
  brightness_state_topic: "tele/SinkDimmer/STATE"
  brightness_command_topic: "cmnd/SinkDimmer/Dimmer"
  brightness_scale: 100
  brightness_value_template: "{{ value_json.Dimmer }}"
  qos: 2
  payload_on: "ON"
  payload_off: "OFF"
  payload_available: "Online"
  payload_not_available: "Offline"
```