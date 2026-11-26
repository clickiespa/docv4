---
title: "Digital twins"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Digital twins

A digital twin is a plan, photo or diagram of your site with data on top. It shows each measurement on the place or equipment it belongs to and, for compatible equipment, lets you operate it from there.

A twin has three parts:

- **Background image**: the plan or diagram you work on.
- **Overlays**: the elements you place on top, such as texts, pointers, buttons, icons with values or equipment controls.
- **Variables**: the data shown in texts, for example the current temperature of a room.

## Find a twin

Open **Digital Twins** in the menu. The list shows each twin's image, name and description, whether it **is draft** and when it was created. The search box finds twins by name, description or tags, and the **is archived** filter shows archived twins.

Click a name to view the twin. Each row's menu offers, depending on your permissions:

1. **Settings**: change the name, description, tags, image and size.
2. **Design**: open the editor.
3. **Info**: show the twin's details in a table you can copy.

You can also reach a twin from an [asset](../organizacion/activos.md). On the asset page, **Asset Digital Twins** lists the linked twins and lets you link or unlink others. Unlinking a twin does not delete it.

## Create a twin

:::steps
1. **Name and description**: identify the place, for example **Sala de equipos**.
2. **Tags**: add words to find it with the search box.
3. **Image**: upload the plan or diagram used as the background.
4. **Size**: set the width and height in pixels. The default is 800 × 400. Use the image's proportions so it is not distorted.
5. **Fit to screen**: adapts the twin to the available space when viewing it.
6. **Is draft**: checked by default. Leave it checked until the design is finished.
:::

You can change these details later from **Settings**.

## Design a twin

Open the twin with **Design**. The top bar has these controls:

1. **Reload**: reload the editor.
2. **Settings** (gear): change the twin's details.
3. **New overlay**: add an element.
4. **Variables**: create and edit variables, and copy their reference to use it in a text.
5. **Overlays**: list the twin's elements to find and edit them.
6. **View**: open the twin in another tab as others will see it.
7. **Publish**: only shown on drafts. Makes the twin available according to its assigned access.

Hovering over an overlay shows its toolbar:

1. **Move** (arrows): drag to reposition it.
2. **Settings** (gear): open its settings.
3. **Click action** (chart): assign a widget that opens when it is clicked. See [Open a detail on click](#open-a-detail-on-click).
4. **Menu**: **Duplicate** or **Delete**.

Drag its edges to resize it (minimum width 50 px) and use the rotation handle to rotate it.

:::info
The editor does not request data. Variables appear as tags and values as `n/d`. Check the result with **View**.
:::

## Overlays

Every overlay has these settings:

- **Identifier**: the name used to recognize it in lists and in other overlays, for example in the button that shows it.
- **Overlay type**: defines what it is and which settings it has.
- **Default visibility**: *is shown by default* or *is hidden by default*. A hidden overlay can be shown with a **Clickable Action**.
- **Container**: places it inside another overlay. It moves and is shown or hidden together with it.

### Choose the type

| Type | Use |
| --- | --- |
| Background Layer | Add another background image, for example a second floor. |
| Container | Group elements to move, show or hide them together. Supports a background color or image, border, shadow and padding. |
| Rich Text | Show names, variable values and short explanations. |
| Pointer | Mark equipment or a measurement point. |
| Clickable Action | Button, link or shape that shows or hides other overlays. |
| Metric Values | Small icon that shows the latest value of several metrics on hover. |
| Thermostat Controller | Read and operate a thermostat. See [Climate controls](./controles-de-climatizacion.md). |
| Thermostat Group Controller | Operate the twin's thermostats together and switch ClickieSmart. See [Climate controls](./controles-de-climatizacion.md). |
| Gateway Controller and PLC Controller | Technical controls configured with gateway or PLC identifiers. Ask the Clickie team for help setting them up. |

### Rich Text

- **Overlay Content**: the text shown. To include data, paste a variable reference, for example `{{temperatura_ambiente}}`.
- **Hover content**: a different text shown in a popover on hover.
- **Content bounds**: *Clip to layer* hides what extends beyond the box. *Allow overflow* keeps it visible, useful for long labels.
- **Overlay Style**: background, border, shadow and padding of the box.
- **Button Pointers Target**: overlays a line is drawn to when hovering over the text.

To change the text color based on the value, see [Dynamic variables](./variables-dinamicas-en-superposiciones.md).

### Pointer

Choose **Pointer Size** and **Pointer Color**. In **Pointer Target**, select the overlays it connects to: hovering over the pointer draws a line to them. Use it to relate a point on the plan to the text that describes it.

### Clickable Action

- **Text** and **Button Icon**: what it shows.
- **Button Type**: link, button or shape. **Button Size** and **Button Style** change its appearance.
- **Button Action**: *toggle*, *show* or *hide* overlays.
- **Button Target Overlay**: the overlays the action applies to.

A common use is a container hidden by default with more information and a **See details** button that toggles it.

### Metric Values

Shows a square icon. On hover, a popover lists the title and, for each metric, its name, latest value and unit.

- **Title**, **Icon** and **Metrics**: required. The form limits how many metrics you can choose.
- **Icon color** and **Background Color**: optional.

When viewing it:

- The latest recorded value of each metric is shown. The selector's resolution and aggregation do not apply.
- A metric without data shows `n/d`.
- A metric's name opens its page in a new tab if you can view metrics. Formulas and tags have no page.
- **Copy** copies the title and one `name: value unit` line per metric.
- The icon only opens a detail if you assign one.

### Open a detail on click

Any overlay except a Background Layer can open a widget when clicked, for example the temperature chart for the last 24 hours.

:::steps
1. **Click action**: in the editor, click the overlay's chart button.
2. **Widget**: choose its type and configure it as in a [dashboard](../analisis/widgets.md).
3. **Save**: return to the editor.
:::

When viewing the twin, click the overlay to open the detail. To remove it, choose **No action** and save. The overlay keeps its text, position and variables.

## Variables

A variable brings data to show in the twin's texts. Create it from **Variables**:

1. **Name**: the reference used in the text. Use a short name without spaces, for example `temperatura_ambiente`.
2. **Description**: say what it measures.
3. **Data Origin**: a **metric**, a **formula** or a **tag**. With a tag, **Merge Tags By** chooses whether the metrics sharing it are averaged or added.
4. **Fetch Type**:
   - **Last Value**: the most recent measurement.
   - **Value from interval**: a value calculated over a period, for example the day's consumption. Fill in **Interval**, **Aggregated By** (last, first, maximum, minimum, average or sum) and **Interval Offset**: *Current to now* includes the current period and *Latest Closed* the last complete one.
   - **Value from Time Pattern**: like the previous one, but only with data inside a time pattern, for example weekdays from 8:00 to 18:00.
5. **Calculation Resolution**: the granularity of the data used. Applies to formulas and tags.
6. **Number Format** and **Value Presentation**: decimals and unit position. If the variable already shows the unit, do not type it again in the text.

In the variable list, the copy button puts the `{{name}}` reference on the clipboard so you can paste it into a text.

While the twin is open, values refresh on their own. Last-value variables refresh about every minute and interval variables when the next period starts. Without data, the value shows `n/a` and is retried after a minute.

## Publish

A draft stays outside general access until it is published. When it is ready, click **Publish** in the editor. Options to create, edit or delete twins depend on your permissions.

## Example: Sala de equipos

At **Planta de demostración**, the **Sala de equipos** in **Edificio principal** has a temperature sensor and an energy meter. The names are illustrative; use your own.

:::steps
1. **Create**: create **Sala de equipos** with its plan as the image and a size with the same proportions.
2. **Variable**: in **Variables**, add `temperatura_ambiente` with the **Temperatura ambiente** metric, **Last Value**, one decimal and the unit on the right.
3. **Text**: add a **Rich Text** next to the sensor with `Temperature: {{temperatura_ambiente}}`.
4. **Pointer**: add a **Pointer** on the sensor and choose the text as its target.
5. **Metric values**: add **Metric Values** on the electrical panel with the meter's power and energy.
6. **Detail**: on the temperature text, use **Click action** to open the chart for the last 24 hours.
7. **Check**: open **View** and check each value in its place.
8. **Publish**: publish it when it is ready to share.
:::

## If something does not look right

| Situation | What to check |
| --- | --- |
| A text shows the variable reference instead of the value. | The name in the text must match the variable's name exactly. Check the result with **View**, not in the editor. |
| A value shows `n/a` or `n/d`. | The metric has no data in the chosen period. Check it in the [data viewer](../analisis/visor-datos.md). |
| The image looks distorted. | Set the twin's width and height to the image's proportions. |
| An element does not appear when viewing. | Check its **Default visibility** and whether it is inside a hidden container. |
| Someone else cannot see the twin. | Check that it is published and that the person has access to digital twins. |
