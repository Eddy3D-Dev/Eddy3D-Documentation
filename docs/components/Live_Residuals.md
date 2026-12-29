# ![](/images/icons/Live_Residuals.png) Live Residuals - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Live%20Residuals%22)

![](/images/components/Live_Residuals-crop.png)

Draws a case's residual convergence directly on the Grasshopper canvas, with lightweight timed updates. Wire the case and toggle 'Live' to monitor a running simulation without an external plotter window. When a warm-up ramp is enabled the solver restarts mid-run and writes a separate residual file per phase; all phases are stitched into one continuous curve so you see the full history (warm-up + main), not just the latest phase. An Outdoor+ (UMF) case solves its air region to convergence inside each time step, so its curve counts fluid iterations and the strip reads 'step 3/24 · iter 51'. 'Web Plot' opens the same history in the web plotter.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Case |  | Case to monitor: a wind case (from the wind case component or Load Wind Case), an Outdoor+ case or an indoor case. | `Generic Data` |
| Live |  | Set to true to enable timed live updates. | `Boolean` |
| Web Plot |  | Opens the plotted residuals in the web plotter (residuals.eddy3d.com) in your browser: click the round button, or wire a boolean and set it to true. The button works while a wire is connected too. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| File | F | Residuals file being monitored. | `Text` |