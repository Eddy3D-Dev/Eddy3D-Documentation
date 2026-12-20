# ![](/images/icons/Calendar.png) Calendar - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Calendar%22)

![](/images/components/Calendar-crop.png)

Interactively select a month, day, and hour for annual analysis. Click the controls on the component to change the date and time. Right-click to select a key date such as an equinox, a key hour, a season or a whole month.

#### Input

*None*

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Hour of Year | HOY | Selected hour of year [1-8760], or every hour of the selected season or month. | `Integer` |
| Date |  | Selected date and hour as text, e.g. "Jun 21 · 14:00", or the season or month. Wire it to a legend title or label. | `Text` |