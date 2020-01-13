configuration.yaml
```
input_datetime:
  alarm_off_time:
    name: alarm afzetten op bepaalde tijd
    has_date: false
    has_time: true
    initial: '09:00:00'
```

automations.yaml
```
- alias: Turn off alarm at selected time in frontend
  trigger:
    platform: template
    value_template: '{{ states.input_datetime.alarm_off_time.state[0:5] == states.sensor.time.state }}' #[0:5] --> 1e 5 karakters
  condition: #enkel indien alarm in armed_home mode staat, zoniet zijn we niet thuis en moet alarm aan blijven
    condition: state
    entity_id: alarm_control_panel.ha_alarm
    state: armed_home
  action:
    service: alarm_control_panel.alarm_disarm
    entity_id: alarm_control_panel.ha_alarm
```
sensors.yaml
```
  - platform: time_date
    display_options:
      - 'time'
      - 'date_time'
  - platform: template
    sensors:
      uur_geleden:
        value_template: "{{ strptime(states.sensor.time.state, '%H:%M') - strptime('01:00', '%H:%M') }}"
  - platform: template
    sensors:
      uur_geleden_v2:
        value_template: "{{ (as_timestamp(now())-3600) | timestamp_custom('%Y-%m-%d %H:%M:%S+01:00') }}"
```