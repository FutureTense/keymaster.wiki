# Before installing

As of keymaster **v0.1.0**, the `packages` directory structure is no longer used and can be deleted.

Before adding the integration, make sure you have:

1. A working [`zwave_js`](https://www.home-assistant.io/integrations/zwave_js/) setup
2. Your lock already included in Z-Wave and visible in Home Assistant as a `lock.*` entity
3. HACS installed (recommended installation method)

Optional but recommended:

- A door contact sensor (`binary_sensor.*`) for door-open/door-closed aware features
- Lock event sensors (`user_code`/`alarm_level` and `access_control`/`alarm_type`) if your lock exposes them
