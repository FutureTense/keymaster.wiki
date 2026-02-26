# keymaster

Home Assistant keymaster integration for Z-Wave enabled locks. This integration allows you to control one (or more) Z-Wave enabled locks that have been added to your Z-Wave network. Besides being able to control your lock with lock/unlock commands, you can also control who may lock/unlock the device using the lock's front facing keypad. With the integration you may create multiple users or slots and each slot (the number depends upon the lock model) has its own PIN code.

Setting up a lock for the entire family can be accomplished in a matter of seconds. Did you just leave town and forgot to turn the stove off? Through the Home Assistant interface you can create a new PIN instantly and give it to a neighbor and delete it later. Do you have house cleaners that come at specific times? With the advanced PIN settings you can create a slot that only unlocks on specific date and time ranges. You may also create slots that allow a number of entries, after which the lock won't respond to the PIN.

## Lovelace Dashboard

Keymaster can automatically generate dashboards for managing your locks using Lovelace strategies. Create a complete Keymaster dashboard with a single line of YAML, or add individual lock views to existing dashboards, you have complete flexibility over how much of the UI you want to adopt. To learn more, review the docs on [Lovelace Configuration (Automatic)](Lovelace-Configuration-Automatic).

## Supported lock integration

Current Keymaster setup supports lock entities from [`zwave_js`](https://www.home-assistant.io/integrations/zwave_js/).

Before installing Keymaster, make sure your lock is already included and working in Z-Wave JS.

Also note: as of keymaster **v0.1.0**, the `packages` directory structure is no longer used and can be deleted.
