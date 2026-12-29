# ![](/images/icons/Translate_Date_To_Hours.png) Translate Date To Hours - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Translate%20Date%20To%20Hours%22)

![](/images/components/Translate_Date_To_Hours-crop.png)

Translate a Ladybug analysis period to hours of the year.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Analysis Period | Period | Analysis period (Ladybug format), e.g. (2,2,2) and (11,11,11) for hours 2 to 11 of every day from February 2nd to November 11th. Dates and hours wrap when the start is later than the end. | `Text` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Hours of Year | HOY | 1-based hours of the year inside the analysis period. | `Integer` |