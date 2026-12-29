# ![](/images/icons/Parse_Case_Logs.png) Parse Case Logs - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Parse%20Case%20Logs%22)

![](/images/components/Parse_Case_Logs-crop.png)

Parses log files in a case folder and reports any FOAM errors. For a wind or indoor case it also reads the meshing progress (blockMesh, surfaceFeatures, snappyHexMesh); toggle 'Live' to follow it. OutdoorPlus

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Case |  | Case to parse logs from. | `Generic Data` |
| Live |  | Set to true to re-read the meshing progress once a second. Optional; default is false. | `Boolean` |
| Run |  | Parse log files when true. Optional; default is false. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Log Summary | Summary | Summary of log parsing results. | `Text` |
| Errors |  | Errors found in log files. | `Text` |
| Warnings |  | Warnings found in log files. | `Text` |
| Mesh Progress | Progress | Estimated meshing progress from 0 to 1. Empty for an Outdoor+ case. | `Number` |
| Mesh Phase | Phase | Current meshing phase. | `Text` |
| Mesh Done | Done | True when meshing has finished. | `Boolean` |
| Mesh Status | Status | Meshing status text (errors, remaining time). | `Text` |