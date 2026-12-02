---
title: "Device control"
version: "v4.2.7"
last_updated: "2026-12-02"
owner: "Product"
status: "stable"
---

# Device control

The **Control de dispositivos** (device control) trigger sends a command to a device when a [monitor](./monitoreos.md) enters the state you choose. Use it to automate simple actions, for example turning the air conditioner on when the temperature rises and off when it returns to normal.

It can control two kinds of equipment:

- **Sensibo air conditioners**: you choose power, mode, temperature and fan.
- **Gateways**: you type the register and the value the gateway must send to one of its devices.

:::info-yellow
The command reaches the real device without asking for confirmation. Review the monitor's rules before you enable the trigger.
:::

## Before you start

- You need permission to modify monitors in the account.
- The device must be registered in the account. A Sensibo must have the same identifier in Clickie as in Sensibo; if they differ, the command cannot find it.
- For a gateway you need the exact data of its configuration: the device name, the register, the communication type and the value. If you do not have them, ask the Clickie team.

## Add the trigger

:::steps
1. **Monitor**: open the monitor and go to **Triggers**.
2. **Type**: add a trigger and choose **Control de dispositivos**.
3. **States**: select the state that must send the command, for example **ALARM**.
4. **Device**: search for the device by its identifier or its model. Typing “Sensibo” lists every Sensibo in the account.
5. **Settings**: fill in the fields shown for that kind of device.
6. **Retry for**: choose how long to keep trying if the command does not get through.
7. **Save**: leave the trigger enabled so it acts.
:::

The **Device** list shows the account's gateways and Sensibo units, with their identifier and model. When you pick one, the form shows only the fields for that kind of device. If you then pick a device of the other kind, the previous fields are cleared.

The time pattern, time zone, start-of-window notification and repeat work as in any other trigger. See **Configure notifications** in [Monitoring](./monitoreos.md).

Triggers created earlier under the name **Control Gateway** keep working with their data.

## Sensibo settings

| Field | Options | What it does |
| --- | --- | --- |
| Power | No change, Turn on, Turn off | Turns the air conditioner on or off. |
| Mode | No change, Cool, Heat, Fan only, Dry, Auto | Changes the operating mode. |
| Temperature (°C) | A number, for example 23 or 22.5 | Sets the target temperature. Leave it empty to keep it as is. |
| Fan | No change, Auto, Quiet, Low, Medium low, Medium, Medium high, High, Maximum | Changes the fan speed. |

- Only the settings you change are sent. Those left at **No change** stay as they are on the device.
- Change at least one setting. If every setting is left at **No change**, the command fails each time the trigger acts.
- Choose values the device supports. If the air conditioner does not have that mode, fan speed or temperature, it rejects the command.
- If a mode change makes a setting you did not touch invalid, for example the fan speed, it is adjusted to a value the new mode supports.

## Gateway settings

| Field | What to type |
| --- | --- |
| Device name | The device's name in the gateway configuration. |
| Register name | The register to write, exactly as it appears in that configuration. |
| Communication type | How the gateway talks to the device, for example **rtu** or **tcp**. |
| Value to send | The value written to the register, for example **1** to turn on and **0** to turn off. |

The four values are typed by hand and must match the gateway configuration exactly. Clickie does not check them when you save: if one does not match, the device does not change.

## How it acts

:::steps
1. **It fires**: when the monitor enters one of the selected **States**, Clickie sends the command right away. Outside the time pattern, the trigger does not act.
2. **It repeats if you set it up**: with **Repeat**, the command is sent again while the state continues. Repeating the same command leaves the device unchanged, so it can restore a setting someone changed by hand.
3. **It retries if the command does not get through**: if the command fails, for example because the air conditioner is offline or the vendor's service does not answer, Clickie retries about every minute and a half.
4. **It stops when the period ends**: when the **Retry for** period is over, Clickie stops trying and discards the command. An expired command is never run late.
:::

**Retry for** offers 15 minutes (the default), 30 minutes, 1 hour, 2 hours, 6 hours, 12 hours and 24 hours. The period starts when the trigger acted. Use a short period if the action is only useful at that moment, and a long one if it must happen even when the device reconnects later.

What counts as a completed command depends on the device:

| Device | Completed command | When it is retried |
| --- | --- | --- |
| Sensibo | Sensibo confirmed the change. | The air conditioner is offline, or Sensibo does not answer or rejects the command. |
| Gateway | The command reached the gateway. Clickie does not check that the device changed. | Clickie could not deliver the command to the gateway. |

## Example: cooling the equipment room

The **Equipment room** has a Sensibo air conditioner and a **High temperature** monitor that goes to **ALARM** above 27 °C. These values illustrate the setup; use the ones for your site.

| Trigger | States | Sensibo settings | Retry for |
| --- | --- | --- | --- |
| Turn the air conditioner on | ALARM | Power: Turn on · Mode: Cool · Temperature: 22 | 1 hour |
| Turn the air conditioner off | OK | Power: Turn off | 30 minutes |

When the temperature goes over the limit, the first trigger turns the air conditioner on in cool mode at 22 °C. If it is offline, Clickie keeps trying for an hour. When the monitor returns to **OK**, the second trigger turns it off.

## Example: bringing the setpoint back into range

In the **Meeting room** the air conditioner must be set between 22 and 25 °C, but sometimes someone leaves it at 18 °C. This monitor detects a setpoint outside that range and sets it back to 24 °C. These values illustrate the setup; use the ones for your site.

:::steps
1. **Monitor**: create **Setpoint out of range**, with a **15 minute** window and a **5 minute** frequency.
2. **Metric**: in **Rules**, choose the Sensibo's setpoint. Its name ends in **target_temperature**, for example **Sensibo Sala de reuniones target_temperature**.
3. **Condition**: choose **Out of range**, lower limit **22**, upper limit **25** and threshold **100 %**. This way, a brief change that someone undoes on their own does not trigger the command.
4. **Trigger**: add **Control de dispositivos** for the **ALARM** state, choose the Sensibo and type **24** in **Temperature (°C)**. Leave **Power**, **Mode** and **Fan** at **No change**.
5. **Retry for**: choose **30 minutes**, in case the air conditioner is offline.
:::

When the setpoint stays outside the range for the whole window, the monitor changes to **ALARM** and the trigger sets it back to 24 °C. Because **Power** stays at **No change**, an air conditioner that is off stays off: only its set temperature changes.

The monitor sees the new setpoint when the Sensibo integration reads the device again, according to its reading interval, and returns to **OK** at the next evaluation. If someone takes it out of range again, the monitor goes back to **ALARM** and the trigger corrects it again.

With a thermostat connected to a gateway the example is the same, but the trigger writes the setpoint to its register. The value must be in the format that register expects; if you do not know it, ask the Clickie team.

## Troubleshooting

| Situation | What to check |
| --- | --- |
| The device is not in the **Device** list. | Only the account's gateways and Sensibo units are listed. Search by its identifier or type its model, for example “Sensibo”. |
| The Sensibo did not change. | Check that it is online, that you changed at least one setting and that the device supports the chosen values. If it was offline for longer than the period, the command was discarded. |
| The gateway's device did not change. | Check that the four values match the gateway configuration exactly. |
| The command is sent several times. | Check the trigger's **Repeat** setting. |
| The command was not sent at the expected time. | Check the time pattern and its time zone. |
