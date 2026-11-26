---
title: "Climate controls"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Climate controls

A [digital twin](./gemelos-digitales.md) can read and operate compatible thermostats. There are two overlays:

- **Thermostat Controller**: one thermostat.
- **Thermostat Group Controller**: several thermostats of the twin at once, including ClickieSmart automatic control.

:::info-yellow
Changes reach the real equipment. Use these controls only for equipment assigned to you.
:::

## Add a thermostat

:::steps
1. **New overlay**: in the twin's editor, choose the **Thermostat Controller** type.
2. **Climate equipment**: choose the thermostat. The list shows equipment with reading and control configured on its gateway.
3. **Title**: optional. If left empty, the equipment name is used.
4. **Save**: place the control on the equipment in the plan.
:::

If a thermostat is not listed, its gateway does not have reading and control configured yet. Ask the Clickie team for help.

## Read and change a thermostat

When viewing the twin, hover over the control to see the current temperature and humidity. Click it to open its settings:

1. **Power**: turn the equipment on or off.
2. **Scheduled temperature**: accepts 0 to 50 °C with one decimal. A value outside that range is set to the limit.
3. **Mode**: **Cold**, **Heat** or **Vent**. On equipment that chooses cold or heat by itself, you can only change vent.
4. **Fan**: **Auto**, **Low**, **Medium** or **High**.
5. **Key lock**: lock or unlock the equipment's keypad.

Only the settings the equipment supports are shown. Each change stays pending until you click **Send** and approve it in **Confirm submission**. Only the settings you changed are sent.

If a value could not be read, a notice says so once, for example “Could not read: Fan.”, and that control shows no value. You can still change it.

### Understand the result

| Status | Meaning |
| --- | --- |
| Applied | The gateway confirmed the change. |
| Unconfirmed | The gateway did not confirm the change in time. It may or may not have been applied: check the thermostat before repeating it. |
| Error | The gateway rejected the command or did not answer. Check its connection and try again. |

Once a change is confirmed, every control of that thermostat in the twin shows the new value right away.

## Operate several thermostats

The **Thermostat Group Controller** only asks for a title. It lists the visible **Thermostat Controllers** of the same twin by name. A thermostat hidden by default is not listed in the group.

:::steps
1. **Select**: search thermostats by name, check them or use **Select all**.
2. **Configure selected**: every setting starts at **No change**. Choose only what you want to change; click a selected option again to clear it.
3. **Send**: the progress shows how many thermostats were sent.
4. **Review**: the result shows the status of each thermostat or gateway.
:::

Besides the statuses above, the group can show **With warning**, when only part of the change was confirmed, and **Skipped**, when the thermostat is under ClickieSmart.

## ClickieSmart

ClickieSmart adjusts the climate of a gateway's thermostats automatically. It is switched on or off from the **Thermostat Group Controller**, for every gateway of the group's thermostats. The indicator shows how many gateways have it enabled, for example **2/3 enabled**. If they differ, choose an action to apply to all of them.

While ClickieSmart is enabled on a gateway:

- Its thermostats cannot be changed manually. The control says so and locks its settings.
- The group sends them no changes: they show as **Skipped**, and **Send** is disabled when every selected thermostat is under ClickieSmart.

When it is switched off, the gateway stops adjusting the thermostats and discards pending automatic tasks. The ClickieSmart state refreshes every minute and when a control opens. If it could not be confirmed, a notice warns that a manual change could be overridden.

## If something does not work

| Situation | What to check |
| --- | --- |
| The thermostat is not listed in **Climate equipment**. | Its gateway needs reading and control configured. Ask the Clickie team for help. |
| A setting is missing, for example the fan. | The equipment does not support it or its gateway does not have it configured. |
| The settings are locked. | ClickieSmart controls that thermostat. Switch it off from the group if you need to operate it manually. |
| A thermostat is not listed in the group. | Its control must be in the same twin and shown by default. |
| The result says **Unconfirmed**. | Wait a moment, check the thermostat and repeat the change only if it was not applied. |
