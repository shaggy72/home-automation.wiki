```
  - platform: history_stats
    name: aantal keer beweging gang (afgelopen uur)
    entity_id: binary_sensor.gang_beweging
    state: 'on'
    type: count
    start: "{{ (as_timestamp(now())-3600) }}"
    end: '{{ now() }}'
```