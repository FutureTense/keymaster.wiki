# Create your own automations based on lock state changes (Advanced)

Are you interested in creating automations when your lock state changes?  
Use an `event` trigger for `keymaster_lock_state_changed`.

Example unlock event payload:

```json
{
  "notification_source": "event",
  "lockname": "frontdoor",
  "entity_id": "lock.front_door_lock",
  "state": "unlocked",
  "action_code": 6,
  "action_text": "Keypad Unlock",
  "code_slot_num": 1,
  "code_slot_name": "Jack"
}
```

`code_slot_num` / `code_slot_name` are primarily present on unlock/keypad-style events and may be empty or omitted for some lock actions.

You can access event values in automation templates (see [trigger templates](https://www.home-assistant.io/docs/automation/templating/#event)).  
Example: `{{ trigger.event.data.code_slot_name }}`.
