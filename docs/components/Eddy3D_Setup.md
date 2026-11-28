# ![](/images/icons/Eddy3D_Setup.png) Eddy3D Setup - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Eddy3D%20Setup%22)

![](/images/components/Eddy3D_Setup-crop.png)

Opens the Eddy3D setup window: what each simulation capability needs, what is missing on this machine, and how to install it. Replaces the Install Engines components.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Open |  | Flip true (or click Open Setup) to open the setup window. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Status |  | Live summary of detected simulation engines on this machine, or why setup could not open. | `Text` |