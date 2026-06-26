# Before installing

As of keymaster **v0.1.0**, the `packages` directory structure is no longer used and can be deleted.

Before adding the integration, make sure you have:

1. A working setup for one of the supported lock provider integrations (e.g., Z-Wave JS, ZHA, Zigbee2MQTT, Schlage, Local Akuvox).
2. Your lock already configured and working in Home Assistant as a `lock.*` entity.
3. HACS installed (recommended installation method).

### Provider-Specific Prerequisites
* **Zigbee2MQTT**: Ensure `expose_pin` is set to `true` in your Zigbee2MQTT configuration for the lock (e.g., under `devices` -> `expose_pin: true`). Without this, Keymaster cannot retrieve or set user codes on the lock.
* **Z-Wave JS**: Ensure the Z-Wave JS network is ready and the lock is fully interviewed.

Optional but recommended:

- A door contact sensor (`binary_sensor.*`) for door-open/door-closed aware features
- Lock event sensors (`user_code`/`alarm_level` and `access_control`/`alarm_type`) if your lock exposes them
